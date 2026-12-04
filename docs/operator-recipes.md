# 運用レシピ

D1 の調査クエリ、`wrangler tail` の絞り込み、手動オペレーション用の admin endpoint、dashboard の索引をまとめる。アラートを受けたときの手順は [alert-runbook.md](alert-runbook.md) にある。

## D1 query レシピ集

```sql
-- 直近 24h の TRADE alert (BUY/SELL 別件数)
SELECT
  CASE WHEN message LIKE '%BUY%' THEN 'BUY' ELSE 'SELL' END AS side,
  COUNT(*) AS n
FROM notification_emit_log
WHERE event_type = 'TRADE'
  AND timestamp >= strftime('%Y-%m-%dT%H:%M:%fZ', 'now', '-24 hours')
GROUP BY side;

-- 直近 7 日 strategy_decision_log の breakdown (BUY/SELL/HOLD/REJECT/ERROR)
SELECT
  date(timestamp) AS d,
  decision,
  COUNT(*) AS n
FROM strategy_decision_log
WHERE timestamp >= strftime('%Y-%m-%dT%H:%M:%fZ', 'now', '-7 days')
GROUP BY d, decision
ORDER BY d DESC, decision;

-- 銘柄ごとの cumulative realized PnL (post_submit の SELL 集計)
SELECT
  symbol,
  COUNT(*) AS n_sells,
  SUM(realized_pnl) AS sum_pnl,
  AVG(realized_pnl) AS avg_pnl
FROM trade_journal
WHERE trade_event_type = 'post_submit'
  AND side = 'SELL'
  AND realized_pnl IS NOT NULL
GROUP BY symbol
ORDER BY sum_pnl DESC;

-- 未約定 (broker_status NULL の post_submit。reconcile が次 tick で patch する想定)
SELECT id, timestamp, client_order_id, symbol, side, quantity, limit_price
FROM trade_journal
WHERE trade_event_type = 'post_submit'
  AND broker_status IS NULL
ORDER BY id DESC
LIMIT 50;

-- split-brain 候補 (FILLED だが DO に未反映、issue #142 / #203)
SELECT id, timestamp, client_order_id, symbol, side,
       broker_status, state_applied_at, state_apply_attempts, state_apply_error
FROM trade_journal
WHERE trade_event_type = 'post_submit'
  AND broker_status = 'FILLED'
  AND state_applied_at IS NULL
ORDER BY id DESC;

-- 直近 100 件の critical / warning アラート (dashboard と同等 SELECT)
SELECT timestamp, severity, event_type, cause, symbol, message
FROM notification_emit_log
WHERE severity IN ('critical', 'warning')
ORDER BY timestamp DESC, id DESC
LIMIT 100;

-- 直近 5 分の ERROR を cause 別に集計 (broker 連続失敗のスポット用)
SELECT cause, COUNT(*) AS n
FROM notification_emit_log
WHERE event_type = 'ERROR'
  AND timestamp >= strftime('%Y-%m-%dT%H:%M:%fZ', 'now', '-5 minutes')
GROUP BY cause
ORDER BY n DESC;

-- earnings_calendar の next 14 営業日 (BUY 凍結窓の前確認)
SELECT symbol, earnings_date, notes
FROM earnings_calendar
WHERE earnings_date >= date('now')
  AND earnings_date <= date('now', '+14 days')
ORDER BY earnings_date ASC, symbol ASC;

-- macro_event_calendar の next 30 日
SELECT event_type, event_date, event_time, notes
FROM macro_event_calendar
WHERE event_date >= date('now')
  AND event_date <= date('now', '+30 days')
ORDER BY event_date ASC, event_type ASC;

-- config snapshot vs 現在値 (STATE_CHANGE の追跡)
SELECT
  s.key, s.value AS snapshot_value, s.snapshot_at
FROM config_state_snapshot s
ORDER BY s.key;
```

## Debug 手順

### `wrangler tail` 絞り込み

```sh
# 1 cron fire の全銘柄判定 (request_id を URL から拾って渡す)
wrangler tail --format=pretty --search '"requestId":"<id>"'

# trade lifecycle (1 client_order_id を端から端まで)
wrangler tail --format=json | jq 'select(.client_order_id=="<coid>")'

# 通知関連の失敗 (webhook / D1 INSERT)
wrangler tail --format=pretty --search '"event":"notifier_webhook_failed"'
wrangler tail --format=pretty --search '"event":"logging_notifier_db_failed"'

# reconcile の per-row 失敗 (summary では潰される詳細)
wrangler tail --format=pretty --search '"event":"reconcile_state_apply_error"'

# state change 検知の内部失敗
wrangler tail --format=pretty --search '"event":"config_state_snapshot_load_failed"'
wrangler tail --format=pretty --search '"event":"config_state_change_notify_failed"'
```

### Admin endpoint (手動オペレーション)

認証と `cloudflared access curl` の使い方は [endpoints.md](endpoints.md) にある。ここでは手動オペレーションに使うものを挙げ、`POST` は idempotent なものに限る。

| endpoint | 用途 | 主な参照 issue |
|---|---|---|
| `POST /admin/strategy/run` | 戦略 cron を 1 回手動 fire (`runStrategyCron`)。bar fetch / skip reason 確認用。`global_config.dry_run` を尊重。 | #128 |
| `POST /admin/orders/reconcile` | 5 分 reconcile cron の手動再走。`?retryStateApply=1` で lookback を抜けた split-brain 行も拾う。 | #142 / #203 |
| `GET  /admin/orders/repair-status` | `pendingApply` 件数だけ返す軽量 query。dashboard / monitor から scrape 可。 | #142 |
| `GET  /admin/orders/:clientOrderId` | Webull side で当該 coid を直接 lookup (recent history 50 件のみ、超過は 404)。 | — |
| `POST /admin/portfolio/roll-daily` | EOD 手動 rollover (`dailyRealizedPnl → dailyStartEquity`)。22:00 UTC cron が落ちた時の break-glass。 | #140 / #205 |
| `POST /admin/portfolio/seed-equity` | `dailyStartEquity` 上書き + `dailyRealizedPnl=0`。drawdown kill から強制復帰させる時のみ。 | — |
| `POST /admin/symbols/:symbol/seed-cash` | per-symbol `settledCash` を初期化。新しく銘柄を追加した直後に seed する。 | — |
| `POST /admin/symbols/:symbol/clear-cooldown` | `cooldownUntil` を epoch に戻して即失効 (staging で連続テストする時)。 | — |
| `GET  /admin/backtest` | offline backtest harness。Yahoo daily bars + 戦略 rule で計算のみ (実発注なし)。 | #200 |
| `POST /admin/earnings/seed`  + `GET /admin/earnings?symbol=` + `DELETE /admin/earnings/:id` | `earnings_calendar` 編集 (BUY 凍結窓のソース)。 | #196 1/3 / #211 |
| `POST /admin/macro-events/seed` + `GET /admin/macro-events?from=&to=&type=` + `DELETE /admin/macro-events/:id` | `macro_event_calendar` 編集 (FOMC/CPI/NFP 凍結ソース)。 | #196 2/3 / #212 |

cURL 例:

```sh
# 戦略 cron を即実行 (dry_run 中の動作確認)
cloudflared access curl -X POST "$WORKER_URL/admin/strategy/run"

# split-brain 修復 sweep (lookback 外も)
cloudflared access curl -X POST \
  "$WORKER_URL/admin/orders/reconcile?retryStateApply=1"

# repair backlog 件数だけ
cloudflared access curl "$WORKER_URL/admin/orders/repair-status"

# AAPL の 2026 Q2 earnings を 1 件 seed
cloudflared access curl -X POST \
  -H 'content-type: application/json' \
  -d '[{"symbol":"AAPL","earnings_date":"2026-04-30","notes":"Q2"}]' \
  "$WORKER_URL/admin/earnings/seed"

# 6 月 FOMC を seed
cloudflared access curl -X POST \
  -H 'content-type: application/json' \
  -d '[{"event_type":"FOMC","event_date":"2026-06-17","event_time":"14:00","notes":"June FOMC"}]' \
  "$WORKER_URL/admin/macro-events/seed"

# offline backtest (1 銘柄分、計算のみ)
cloudflared access curl \
  "$WORKER_URL/admin/backtest?symbol=SOXL&from=2025-01-01&to=2025-12-31"
```

## Dashboard 索引

すべて Cloudflare Access 認証 (operator、#29)。

| URL | 主に何が見えるか |
|---|---|
| `/dashboard` | ホーム (資産サマリ帯 / KPI / エクイティ / 保有 / 直近取引。表示パネルは `global_config.overview_panels` で切替) |
| `/dashboard/positions` | 全銘柄の SymbolStateDO (保有 / 平均取得単価 / 未約定 / cooldown) と直近 strategy 価格 |
| `/dashboard/portfolio` | PortfolioStateDO (`dailyStartEquity` / `dailyRealizedPnl` / drawdown / `lastRolledAt` / kill-switch) |
| `/dashboard/trades?limit=N` | `trade_journal` 直近 (default 50、最大 200) |
| `/dashboard/config` | `global_config` 1 行 + `symbol_config` (有効銘柄 + advisory 詳細) |
| `/dashboard/cron` | `strategy_decision_log` (最新 cron fire 全銘柄)。`?symbol=` / `?requestId=` / `?decisionId=` で絞り込み |
| `/dashboard/cron/json?requestId=` | 同データを JSON で export (CodeRabbit 共有 / 解析用) |
| `/dashboard/charts` (`?tab=overview`) | エクイティカーブ + drawdown + trade marker + QQQ ベンチマーク |
| `/dashboard/charts?tab=quality` | PnL 分布 + 統計 + Decision breakdown (BUY/SELL/HOLD/REJECT/ERROR) |
| `/dashboard/charts?tab=symbol&symbol=` | 個別銘柄: candle + SMA50 + 線形回帰 trend + entry/exit pin + position lines (TP/stop/avg)。`/dashboard/charts/symbol/json` で同データを JSON export |
| `/dashboard/alerts` | `notification_emit_log` 直近。`?severity=critical,warning` / `?eventType=ERROR` / `?limit=N` で絞り込み (severity と eventType は AND で組む) |
| `/dashboard/symbols` | `symbol_config` 一覧 + 追加 / 編集 (inverse pair / pair regime / tradable allowlist 照合込み)。`/symbols/map` で関係マップ |
| `/dashboard/events` | `earnings_calendar` / `macro_event_calendar` の参照と投入 (entry gate の入力) |
| `/dashboard/audit` | `config_audit_log` (設定変更の before/after と actor) |
| `/dashboard/broker-probe` | Webull API の疎通診断 (`?symbol=` / `?category=`) |
| `/dashboard/webull-token` | `x-access-token` の状態確認 / seed / refresh |
| `/mcp` | 同じ packet を read-only MCP tool として公開 (Access service token、#553) |

`positions` / `trades` / `cron` は末尾に `/json` を付けると JSON 版が取れる。

## 関連リンク

- `docs/db-operations.md` — D1 直編集 (`global_config` / `symbol_config` / `inverse_pairs` / 通貨別 cap) のレシピ。
- 通知 spec: `src/infrastructure/notification/Notifier.ts` (`NotificationEvent` / `NotificationSeverity` の定義)。
- 通知ログ schema: `src/infrastructure/db/schema.ts` の `notificationEmitLog` (table 名 `notification_emit_log`)。
