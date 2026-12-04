# Trade journal ログの調べ方

Worker は trade journal の記録を NDJSON (1 行 1 JSON) で `console.log` に出し、同じ記録を D1 の `trade_journal` にも書く。HTTP リクエストの記録 (`src/infrastructure/logger/AuditLogger.ts`) も同じ出力先に出るので、Cloudflare Workers Logs で両方をまとめて検索できる。記録の型は `src/infrastructure/logger/tradeJournal.ts` の `TradeJournalRecord` にある。

## 記録の形

どの行にも次の項目がある。

- `timestamp`: ISO 8601 (UTC)
- `trade_event_type`: 記録の種類
- `symbol`: 大文字の ticker (銘柄に紐づく記録のとき)
- `request_id`: 1 回の HTTP 呼び出しを表し、`AuditLogger` の記録と突き合わせられる
- `client_order_id`: 1 つの注文を `pre_submit` から `post_submit` まで追える

実際にログへ出る `trade_event_type` は次の 4 種類である。

- `decision` と `intent`: `/trade/execute` の経路 (`TradingService`) で出る。戦略 cron の経路では出ない
- `pre_submit` と `post_submit`: `/trade/execute` と戦略 cron の両方で出る

型には `fill` と `exit` もあるが、呼び出し元が無いのでログには出ない。約定状態は reconcile が D1 `trade_journal` の `broker_status` を更新して記録し、実現損益は D1 の SELL 行の `realized_pnl` に入る。損益の集計は [operator-recipes.md の D1 query レシピ集](operator-recipes.md#d1-query-レシピ集) を使う。

## Workers Logs のフィルタ

Workers Logs は JSON path でフィルタできる。

### Risk-reject breakdown

```
trade_event_type = "decision" AND risk_allowed = false
(group by) risk_reasons[0]
(count) *
```

### Broker latency

```
trade_event_type = "post_submit"
(avg, p95) latency_ms
```

## 手元での絞り込み

```
wrangler tail --format=json | jq 'select(.trade_event_type=="post_submit")'
wrangler tail --format=json | jq 'select(.client_order_id=="<id>")'
```

Workers Logs の保持期間 (Logpush なしの既定は 3 日) を過ぎたログは、下の R2 アーカイブにだけ残る。

## R2 Logpush archive queries

Workers Logs older than the in-product retention are mirrored to R2 by a Logpush job that Cloudflare provisions automatically when "R2 (automatic setup)" is chosen in the dashboard. The destination bucket name is **`cloudflare-managed-b3e9122f`**. A 90-day lifecycle rule (`logpush-90d`) is attached so shards expire on their own.

### Bucket / object layout

- Bucket: `cloudflare-managed-b3e9122f`
- Top-level prefix: `YYYYMMDD/` (one per UTC date — e.g. `20260527/`)
  - The `00010101/` prefix that may show up is Cloudflare's "epoch sentinel" placeholder; it has no real events.
- Each day folder contains gzipped NDJSON shards (`*.json.gz`).

Set the bucket name in a shell variable for the recipes below:

```sh
export BUCKET=cloudflare-managed-b3e9122f
```

### Listing day folders

```sh
wrangler r2 bucket info "$BUCKET"             # bucket-level metadata (size, object_count)
# Cloudflare R2 doesn't have a bare-`r2 object list` CLI; use the dashboard or
# the S3-compatible endpoint via aws-cli + r2 credentials when programmatic
# listing is needed. The dashboard's "browse" tab is enough for ad-hoc forensics.
```

### Pull a shard and filter for `strategy_cron_error`

```sh
# Cloudflare ships gzipped NDJSON. Stream-decompress and pipe to jq.
# Replace <shard>.json.gz with an actual key from the dashboard's day folder.
wrangler r2 object get "$BUCKET/20260115/<shard>.json.gz" \
  | gunzip \
  | jq -c 'select((.Logs[]?.Message[0] | tostring) | contains("strategy_cron_error"))'
```

### Pin a single `request_id` across the archive

```sh
# When dashboard / D1 references a request_id older than Workers Logs retention,
# the full per-request trace can still be reconstructed from R2.
wrangler r2 object get "$BUCKET/20260115/<shard>.json.gz" \
  | gunzip \
  | jq -c 'select((.Logs[]?.Message[0] | tostring) | contains("<request_id>"))'
```

### Caveats specific to R2 archive

- Logpush emits the **raw Workers Logs envelope**, not the parsed `event` payload. NDJSON lines are `{ "TimestampMs": ..., "Logs": [{ "Message": [...] }] }` shaped — the original `event` / `cause` / `message` fields appear as the string inside `.Logs[].Message[0]`. The `jq` filters above grep against that string; for typed access, parse it with `fromjson?` after extracting.
- Cloudflare's default sample rate is 100%; the automatic setup keeps it at 100% so low-volume events (`strategy_cron_error` is intentionally rare) are not dropped.
- The bucket has a 90-day lifecycle rule (`logpush-90d`). Older shards are auto-deleted by Cloudflare R2; no recovery path.
- Programmatic full-bucket scans need the S3-compatible R2 endpoint + an R2 API token (the Logpush automatic setup already issued one — find it under R2 → Manage R2 API Tokens). Day-folder browsing in the dashboard is sufficient for ad-hoc forensics.
