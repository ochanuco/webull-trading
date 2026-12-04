# 運用 runbook

「アラート受領 → 一次対応」の最短手順。critical = 即対応 (trading 停止確認が先)、warning = 頻度確認後 follow-up、info = 状態遷移ログ (確認だけ)。

## アラート通知の流れ

1. cron と route handler は `Notifier.notify({ type, message, cause, severity })` を fire-and-forget で呼ぶ (`src/infrastructure/notification/Notifier.ts`)。
2. 1 回の `notify()` で次の 2 つが起きる。
   - Slack / Discord webhook に POST する (env: `SLACK_WEBHOOK_URL` / `DISCORD_WEBHOOK_URL`、未設定なら送らない)
   - D1 `notification_emit_log` に 1 行 INSERT する
3. `event_type` は `'TRADE'` / `'ERROR'` / `'STATE_CHANGE'` の 3 種、`severity` は `'critical'` / `'warning'` / `'info'`。
4. webhook と D1 INSERT は互いの失敗に左右されない。webhook が失敗しても D1 行は audit trail として残る。

ダッシュボード / D1 から「直近に push したアラート」を見る:

- **dashboard**: `/dashboard/alerts?severity=critical&eventType=ERROR` (severity / eventType はそれぞれ AND で組む)
- **D1**:
  ```sql
  SELECT timestamp, severity, event_type, cause, symbol, message
  FROM notification_emit_log
  ORDER BY timestamp DESC, id DESC
  LIMIT 50;
  ```

## 一次対応の優先順位 (severity 別)

| severity | 最初に見る | 「まず確認」 |
|---|---|---|
| `critical` | `/dashboard/alerts?severity=critical` → `/dashboard/portfolio` | trading が止まっているか / global_config が想定値か |
| `warning`  | `/dashboard/alerts?severity=warning` | 同 cause が短時間に連発していないか (頻度) |
| `info`     | `/dashboard/alerts?severity=info`    | STATE_CHANGE の `from`/`to` が意図したものか |

実発注 (`dry_run=0 && trading_enabled=1`) を即時止めたい場合の break-glass:

```sql
UPDATE global_config
SET trading_enabled = 0,
    updated_at = strftime('%Y-%m-%dT%H:%M:%fZ', 'now')
WHERE id = 'default';
```

詳しい SQL は [db-operations.md](db-operations.md) の「global_config 運用」の節にある。

## 各アラートイベントの runbook

emit 箇所は `cause` (ERROR) / `field` (STATE_CHANGE) で識別する。`event_type` は `notification_emit_log.event_type` 列。

### `cause = 'strategy_cron'` (severity: critical)

**何が起きたか**: 15 分の Pullback 戦略 cron (`runStrategyCron`) が global throw した (D1 失敗 / unexpected exception)。`src/index.ts` の scheduled handler が catch して 1 回通知する。

**確認手順**:

1. dashboard `/dashboard/alerts?severity=critical&eventType=ERROR` で `cause='strategy_cron'` 行の `message` を読む。
2. workers logs:
   ```sh
   wrangler tail --format=pretty --search '"event":"strategy_cron_error"'
   ```
   `request_id` で前後の `strategy_cron_run` (= 正常完了行) と挟み込んで「いつから落ち始めたか」を特定。
3. cron 単位の判定詳細は `/dashboard/cron?requestId=<request_id>` で 1 fire 全銘柄分の decision を見る。

**対応**:

- 直近 deploy がある → revert を検討 (戦略本体が落ちている = 全銘柄の decision が出ていない = entry/exit が止まっている)。
- D1 / DO 起因 (binding 切れ等) → wrangler dashboard で binding 状態を確認、`pnpm wrangler d1 info webull-trading-production` で疎通確認。
- 同 message が連続発火 → kill-switch を打つ:
  ```sql
  UPDATE global_config SET trading_enabled = 0, updated_at = strftime('%Y-%m-%dT%H:%M:%fZ', 'now') WHERE id = 'default';
  ```

### `cause = 'reconcile_fills'` (severity: critical)

**何が起きたか**: 5 分 cron の `reconcileFills` 全体が throw した。split-brain 修復 (D1 FILLED 行を DO に流し込む) の経路が止まっているので、放置すると `state_applied_at IS NULL` の積み残しが増える。

**確認手順**:

1. dashboard `/dashboard/alerts?severity=critical&eventType=ERROR` の `message` 列。
2. workers logs:
   ```sh
   wrangler tail --format=pretty --search '"event":"reconcile_fills_error"'
   ```
3. 積み残し件数を D1 で確認:
   ```sql
   SELECT COUNT(*) AS pending_apply
   FROM trade_journal
   WHERE trade_event_type = 'post_submit'
     AND broker_status = 'FILLED'
     AND state_applied_at IS NULL;
   ```
   または HTTP で `GET /admin/orders/repair-status` (同じ count を返す)。

**対応**:

- 5 分後の次 cron で自然に再走するので、まずは 2-3 tick 待って収まるか観察。
- 収まらない / 件数が増え続ける → 手動 sweep:
  ```sh
  cloudflared access curl -X POST \
    "$WORKER_URL/admin/orders/reconcile?retryStateApply=1"
  ```
  `retryStateApply=1` は cron lookback を抜けた古い行も含めて拾う。

### `cause = 'reconcile_fills_partial'` (severity: warning)

**何が起きたか**: reconcile 全体は走ったが、内部で per-row エラー (`reconcile_fill_update_error` / `reconcile_state_apply_error`) が発生して summary に積まれた。1 row 1 通知だと連発するので summary 単位で 1 件にまとめている。

**確認手順**:

1. dashboard で `cause='reconcile_fills_partial'` の `message` ("reconcile fills had N error(s) across M row(s)") を見る。
2. 詳細は workers logs に per-row で出る:
   ```sh
   wrangler tail --format=pretty --search '"event":"reconcile_fill_update_error"'
   wrangler tail --format=pretty --search '"event":"reconcile_state_apply_error"'
   ```
3. D1 で `state_apply_error` が non-NULL な row を直接見る:
   ```sql
   SELECT id, timestamp, client_order_id, symbol, side, broker_status,
          state_applied_at, state_apply_attempts, state_apply_error
   FROM trade_journal
   WHERE state_apply_error IS NOT NULL
     AND state_applied_at IS NULL
   ORDER BY id DESC
   LIMIT 50;
   ```

**対応**:

- 同じ `client_order_id` が `state_apply_attempts >> 1` で詰まっていれば、原因 (DO binding / position 不整合) を読み解いて手動修正後に `?retryStateApply=1` を叩く。
- 一過性 (DO 一時 throw 等) → 次 cron tick で `state_apply_attempts` が 1 増えて成功する場合あり。

### `cause = 'quote_feed'` (severity: warning)

**何が起きたか**: 5 分 cron の `runQuoteFeed` が global throw した (Yahoo / Webull endpoint の DNS / 429 等)。per-symbol skip (= `summary.errors` に積む) ではなく、scheduler 自体が落ちたケース。

**確認手順**:

1. dashboard `/dashboard/alerts?severity=warning&eventType=ERROR` で `cause='quote_feed'` の `message`。
2. workers logs で連続発火を確認:
   ```sh
   wrangler tail --format=pretty --search '"event":"quote_feed_error"'
   ```
3. 直近の quote が D1 / DO に書けているか確認:
   ```sh
   cloudflared access curl "$WORKER_URL/dashboard/positions"
   ```
   `lastQuote` の updatedAt が止まっていれば quote feed の連続失敗確定。

**対応**:

- 1-2 tick (5-10 分) で復旧することが多い。連続発火 (10 分以上連続) のときだけ Yahoo / Webull の status を見に行く。
- 戦略 cron は `lastQuote ?? avgPrice` で進めるので即停止には繋がらないが、長時間止まると bucket gate が古い値で判定するので注意。

### `cause = 'bar fetch'` (severity: warning, symbol あり)

**何が起きたか**: 戦略 cron 中、ある `symbol` の daily/intraday bar 取得 (`barClient.getDailyBars` / `getIntradayBars`) で例外。当該銘柄だけ ERROR / continue して他は通常進行する (`pullbackScheduler.ts`)。

**確認手順**:

1. dashboard `/dashboard/alerts?eventType=ERROR` の `symbol` 列で銘柄絞り込み。
2. D1 の strategy_decision_log で同 symbol の ERROR 連続を確認:
   ```sql
   SELECT timestamp, decision, reason
   FROM strategy_decision_log
   WHERE symbol = ?
   ORDER BY id DESC
   LIMIT 20;
   ```

**対応**:

- 単発なら無視 (Yahoo の rate limit / network blip)。
- 連続 → `symbol_config.active = 0` で一時 universe から外す:
  ```sql
  UPDATE symbol_config SET active = 0,
    updated_at = strftime('%Y-%m-%dT%H:%M:%fZ', 'now')
  WHERE symbol = ?;
  ```

### `cause = 'broker submit'` (severity: warning, symbol あり)

**何が起きたか**: 戦略 cron が `tradingService.executeIntent()` を叩いた時の例外 (broker 4xx/5xx、credential、rate limit 等)。当該銘柄のみ ERROR で続行。

**確認手順**:

1. dashboard `/dashboard/alerts?eventType=ERROR` の `cause='broker submit'` 行。
2. 該当 cron fire の判定詳細:
   `/dashboard/cron?requestId=<request_id>` で BUY/SELL の intent / pre_submit が記録されているはず。
3. workers logs (cron 経路の post_submit ログ):
   ```sh
   wrangler tail --format=pretty --search '"event":"cron_log_post_submit_failed"'
   ```

**対応**:

- 単発 + dry_run=true → 無視で良い (記録のみ)。
- 連続 + dry_run=false → 即 `trading_enabled=0` で止める。Webull credential / IP allowlist を確認。
- broker order id が D1 に残っているなら次 reconcile cron で status patch される (idempotent)。

### `cause = 'portfolio_halted'` (severity: critical)

**何が起きたか**: 戦略 cron が以下のいずれかで全 entry を skip した (`emitSkipReasonNotify` from `runStrategyCron.ts`):

- `PORTFOLIO_STATE` binding が無い
- `PortfolioStateClient.getPortfolio()` が throw
- portfolio 側の risk gate (drawdown 以外) で halt 判定

**確認手順**:

1. dashboard `/dashboard/portfolio` で `kill-switch` / `dailyStartEquity` / `lastRolledAt` を確認。
2. D1 で global_config:
   ```sql
   SELECT dry_run, trading_enabled, drawdown_kill_threshold
   FROM global_config WHERE id = 'default';
   ```

**対応**:

- 意図した halt (drawdown / kill-switch ON) なら通知だけ受け取って継続。
- 意図しない halt (binding 切れ等) → wrangler dashboard で `PORTFOLIO_STATE` DO binding を確認。

### `cause = 'drawdown_kill'` (severity: critical)

**何が起きたか**: portfolio drawdown が `global_config.drawdown_kill_threshold` (default -2%) を下回り、cron が新規 entry を全 skip した。

**確認手順**:

1. `/dashboard/portfolio` で `dailyRealizedPnl` / `dailyStartEquity` から drawdown を計算。
2. D1:
   ```sql
   SELECT drawdown_kill_threshold,
          risk_dd_half_threshold,
          risk_dd_halt_threshold
   FROM global_config WHERE id = 'default';
   ```

**対応**:

- 想定内の防御発動。EOD `runPortfolioRoll` (22:00 UTC、`/admin/portfolio/roll-daily`) が走るまで「今日の」分は止まったまま。break-glass で即時 reset したい場合のみ手動で `/admin/portfolio/seed-equity` (notional を渡して `dailyStartEquity` を上書き、`dailyRealizedPnl=0` クリア)。
- 閾値が厳しすぎる → 検証のうえ:
  ```sql
  UPDATE global_config SET drawdown_kill_threshold = -0.03,
    updated_at = strftime('%Y-%m-%dT%H:%M:%fZ', 'now') WHERE id = 'default';
  ```
  (緩める方向は `STATE_CHANGE` で critical 通知される。意図確認の意味で対 0 が条件。)

### `cause = 'no_bridge_state'` (severity: critical)

**何が起きたか**: 戦略 cron が `SYMBOL_STATE` (Durable Object) binding を取れず、全 skip した。position state を読めない状態で判定するのは fail-closed 違反なので即 halt する (`runStrategyCron`)。

ラベルの `bridge` は以前の gRPC bridge 構成の名残で、今の意味は DO binding の不在である。

**確認手順**:

1. `wrangler.jsonc` の該当 env に `SYMBOL_STATE` binding があるか (deploy 事故 / env 追加漏れ)。
2. workers logs:
   ```sh
   wrangler tail --format=pretty --search '"skipReason":"no_bridge_state"'
   ```

**対応**:

- binding を復旧して再 deploy。次 cron で自動的に判定が再開する。
- dashboard `/dashboard/positions` が同時に 500 / 空なら binding 不在で確定。

### `event_type = 'STATE_CHANGE'` (severity: critical / info)

**何が起きたか**: `global_config` の watched 4 field (`dry_run` / `trading_enabled` / `market_hours_check` / `drawdown_kill_threshold`) が cron tick 間で変化した (`detectAndNotifyConfigStateChanges`)。

- `dry_run: true → false` / `trading_enabled: false → true` / `market_hours_check: true → false` → critical (実発注に近づく)
- `drawdown_kill_threshold` が緩む方向 → critical
- 上記の逆方向 (停止に近づく) → info
- 上記以外の遷移 → warning

**確認手順**:

1. dashboard `/dashboard/alerts?eventType=STATE_CHANGE` で `cause` (= field 名) と `message` (from→to) を確認。
2. 現状値 (snapshot vs current):
   ```sql
   SELECT key, value, snapshot_at FROM config_state_snapshot;
   SELECT dry_run, trading_enabled, market_hours_check, drawdown_kill_threshold
   FROM global_config WHERE id = 'default';
   ```

**対応**:

- 意図した変更なら通知だけ確認して継続。
- 想定外 (誰かが誤 UPDATE) → 即元に戻す (例: `UPDATE global_config SET trading_enabled = 0 ...`)、 git log / 認証ログで誰が叩いたかを追う。

### `event_type = 'TRADE'` (severity: info)

**何が起きたか**: cron / `/trade/execute` が DRY_RUN / LIVE で BUY または SELL を出した。`side` / `qty` / `price` (+ SELL なら `realizedPnl`) / `mode` を webhook と D1 に流す。

**確認手順**:

1. dashboard `/dashboard/alerts?eventType=TRADE` で時系列。
2. `/dashboard/trades?limit=50` で trade_journal 直近。
3. 1 注文の lifecycle 詳細:
   ```sql
   SELECT timestamp, trade_event_type, broker_status, filled_qty, filled_price, realized_pnl, error_class
   FROM trade_journal
   WHERE client_order_id = ?
   ORDER BY id ASC;
   ```

**対応**: 通知のみ — 監視。`mode='LIVE'` が出始めたら毎件確認。
