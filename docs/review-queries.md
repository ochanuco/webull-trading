# 障害調査と振り返り

障害の調査と取引の振り返りに使う手順とクエリを、用途ごとに次の文書へ分けている。

| 文書 | 内容 |
|---|---|
| [alert-runbook.md](alert-runbook.md) | アラートを受けてからの一次対応。severity 別の優先順位と、`cause` / `event_type` ごとの確認手順と対応 |
| [operator-recipes.md](operator-recipes.md) | D1 の調査クエリ、`wrangler tail` の絞り込み、手動オペレーション用の admin endpoint、dashboard の索引 |
| [log-queries.md](log-queries.md) | trade journal の記録の形、Workers Logs のフィルタ、R2 Logpush アーカイブからの取り出し |

D1 を直接編集するレシピは [db-operations.md](db-operations.md) にある。
