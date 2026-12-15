---
name: manage-keywords
description: Inspect and manage the keywords a Pushrank project targets. Use when the user asks which keywords they track, their volume, difficulty or intent, which ones lack an article, or wants to add, prioritise, or archive keywords.
---

# Manage keywords with Pushrank

Answer in the user's language.

## Read

- `list_keywords` returns metrics, status, priority, intent and article coverage. Highlight keywords
  with high priority and no article: they feed the `generate-article` skill.
- `get_keyword_metrics` returns stored metrics for up to 20 terms. It never calls a data provider; a
  `missing` or `stale` state means Pushrank has no fresh data, so say so instead of guessing.

## Change (writes)

- `add_keywords` adds up to 100 keywords. They are enriched like a keyword added from the dashboard;
  when the plan or the rate limit does not allow it now, the nightly pass enriches them.
- `update_keyword` changes the intent, status or priority score of one keyword.
- `set_keyword_statuses` sets one status (`candidate`, `covered` or `ignored`) on up to 100 keywords.

Each one works in two steps:

1. Call it with `mode: preview` and show exactly what will change.
2. After the user confirms, call it again with `mode: apply`, `confirmed: true`, the same payload and
   one idempotency key reused from the preview.

Adding keywords never spends provider credits. A missing `mcp:keywords:write` scope means the user must
reconnect Pushrank and grant it.
