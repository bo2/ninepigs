# The API directly

For an agent with no MCP client — a headless job, a cron run. `scripts/ninepigs.py` calls
`/api/v1` with the token from `NINEPIGS_API_TOKEN` (or the file `~/.config/ninepigs/token`);
Python 3, no dependencies. Every field and error code is at ninepigs.com/docs/api; read the one
endpoint you need there rather than the whole document.

```bash
scripts/ninepigs.py GET /me
scripts/ninepigs.py GET '/transactions?date_from=2026-09-01&kind=spend&limit=50'
scripts/ninepigs.py --dry-run POST /transactions '{"kind":"spend","amount":"42.10","date":"2026-09-14","comment":"groceries","category_id":3,"user_id":1}'
scripts/ninepigs.py --key groceries-2026-09-14-a POST /transactions '{…the same body…}'
scripts/ninepigs.py --form POST /import-batches user_id=2 include_pending=1 'files[]=@chequing.csv' 'files[]=@card.csv'
```

Conventions: `snake_case`; money as decimal strings in the household's currency, a transaction
`amount` positive with `kind` carrying the direction; dates `YYYY-MM-DD`; lists page by `cursor`
(`limit` up to 100); errors as `{"error": {"code", "message", "fields"?, "hint"?}}`; 60 calls a
minute per token (the script waits once on a 429). `--dry-run` adds `dry_run=true`, which runs the
write and rolls it back, answering `meta.effects`. `--key` sends an `Idempotency-Key`: the same
key and body within 24 hours replays the first answer instead of writing again.

## Each tool's call

| Tool | Call |
|---|---|
| `get_context` | `GET /me` — `user.id` is your `user_id`; `members`, `categories`, `funds`, open `debts` by id and name; `current_period`; `token.scope` |
| `read_notes`, `update_notes` | `GET /notes`, `PUT /notes` `{"content": "…"}` |
| `list_accounts` | `GET /accounts` |
| `update_household` | `PATCH /household` `{"name"?, "currency"?}` — owner only; the currency only while no money is recorded |
| `create_account`, `update_account`, `delete_account` | `POST /accounts` `{"name", "user_id", "is_credit", "opening_balance"?}`, `PATCH /accounts/{id}`, `DELETE /accounts/{id}` |
| `update_member` | `GET /members?include_read_only=true`, `PATCH /members/{id}` `{"role"}` — owner only |
| `invite_member`, `list_invites`, `revoke_invite` | `POST /household/invites` `{"email", "role"?}`, `GET /household/invites`, `DELETE /household/invites/{id}` — owner only |
| `stage_statement` | `--form POST /import-batches` with `user_id`, `include_pending`, `source=agent`, `files[]=@…`, and `accounts[i]=<account_id>` for file `i`; without files, `kept=1` stages the rows kept from the member's earlier files |
| `review_import` | `GET /import-batches/{id}/items?needs=review&limit=20` — each row with `precedents` and `precedent_summary`; page with `cursor` until `next_cursor` is null |
| `map_import_rows` | `PATCH /import-batches/{id}/items` `{"items": [{"id", "kind"?, "category_id"?, "fund_id"?, "to_user_id"?, "bank_account_id"?, "to_bank_account_id"?, "schedule_id"?, "occurrence_id"?, "unplanned"?, "comment"?, "status"?}]}` — a spend names its budget (`schedule_id`), its bill (`occurrence_id`, which brings its schedule) or `unplanned: true` (`write` scope) — or let the mappings ride along on the approve, which `record` allows |
| `approve_import` | `POST /import-batches/{id}/approve` `{"items": [...]}` or `{"item_ids": [...]}`, plus `schedule_create` / `schedule_patch` with `schedule_item_id` naming its row when several are approved, `force`; `--dry-run` first, then `--key` |
| `complete_import`, `discard_import` | `POST /import-batches/{id}/complete`, `DELETE /import-batches/{id}` |
| `list_imports` | `GET /import-batches`, `?status=reviewed` for finished ones |
| `not_a_transfer` | `POST /import-batches/{id}/items/{item}/not-a-transfer` |
| `check_period` | `--dry-run POST /periods` `{"start_date", "end_date", "balances": [{"account_id", "amount"}, …every account]}` → `meta.effects.unaccounted` per member, `meta.effects.in_transit`, `still_in_transit`, `unchecked_transfers`, and `meta.effects.settlement` under custody; `pending_transaction_ids` as on `open_period` |
| `open_period` | the same body with `--key`, plus `pending_transaction_ids`, `end_schedule_ids`, and `discard_unreviewed` when the member says to drop the closing period's unreviewed rows (without it, `conflict` while any wait) |
| `list_bills` | `GET /occurrences?status=due` and `status=overdue`; `GET /occurrences/matches?amount=…&date=…&text=…` ranks the bills a payment could settle |
| `settle_bill` | `POST /occurrences/{id}/settle` (`amount`, `date`, `comment`, `user_id` optional) |
| `record_transaction` | `POST /transactions`; several at once `POST /transactions/batch` `{"transactions": [...]}` up to 50 |
| `update_transaction`, `delete_transaction` | `PATCH /transactions/{id}`, `DELETE /transactions/{id}` |
| `find_transactions` | `GET /transactions?search=…&date_from=…&user_id=…&kind=…&status=unplanned\|overspent` |
| `summarize_spending` | `GET /transactions/summary?date_from=…&date_to=…&group_by=category\|member\|month\|kind` |
| `get_budget_status` | `GET /periods/current/budget` — "how much is left" is each budget's `left` in `budgets` (`totals.spending.remaining` across them all); `bills` are paid or to pay, `bills_net` the paid ones against plan; `set_aside` is bills due and not paid |
| `list_schedules`, `create_schedule`, `update_schedule` | `GET /schedules`, `POST /schedules`, `PATCH /schedules/{id}` (`end_date` ends one; a new `amount` needs `effective_from`) |
| `amount_change_options` | `GET /schedules/{id}/amount-change-options` |
| `update_schedule` with `undo_amount_change` | `DELETE /schedules/{id}/amount-change` |
| `correct_opening_balance` | `PATCH /periods/{id}/opening-balances` `{"balances": [{"account_id", "amount"}]}`, `preview` |
| `undo_close` | `DELETE /periods/{id}` on the current period, `--dry-run` first → `data.period`, the period open again |
| `get_fund_status`, `create_fund`, `update_fund`, `close_fund`, `transfer_between_funds` | `GET /funds`, `POST /funds`, `PATCH /funds/{id}` (`keeper_id` under custody), `POST /funds/{id}/close` `{"move_to_fund_id"}`, `POST /funds/transfers` |
| `get_fund_statement` | `GET /funds/{id}/statement?period_id=…&limit=…` — per period, newest first: `opening_balance`, `rows`, `closing_balance` |
| `get_settlement` | `GET /settlement` — `custody`, `members` (`should_hold`, `holds`, `gap`), `transfers`, `drift`, `unattributed` |
| `absorb_drift` | `--dry-run`, then `--key`, `POST /funds/{id}/absorb-drift` `{"comment"?}` — owner only |
| custody (no tool) | `GET` / `PATCH /household` `{"custody": "pooled"\|"by_keeper", "default_keeper_id"}` — owner only |
| `create_category` | `POST /categories` |
| `list_debts`, `create_debt` | `GET /debts` (`closed=true` for the closed), `POST /debts` `{"name", "opening_amount"?}`, `PATCH /debts/{id}`; a loan names one with `debt_id`, and `GET /transactions?debt_id=…` (or `none`) lists its loans |
| `delete_category` | `--dry-run DELETE /categories/{id}` first: a category its live schedules still plan bills in needs each one ended (`end_schedule_ids`) or moved (`moves`: `[{"schedule_id", "category_id"}]`, each to its own category); ask the person per schedule, then send them all at once: one left out changes nothing. Other cannot be archived. One anything is filed under is archived (its transactions keep it), an empty one is deleted for good; `result` says which. Transactions never move. `GET /categories/{id}/references` lists the live schedules |
| `restore_category` | `GET /categories?archived=true`, then `POST /categories/{id}/restore` — back in the pickers, last in the order; ended or moved schedules stay as they are |
| what changed | `GET /activity?since=…&api_token_id=…` |

## Errors worth knowing

| Code | Meaning | Do |
|---|---|---|
| `unauthenticated` 401 | token revoked or expired | a new token from the app |
| `token_read_only`, `token_record_only` 403 | the scope does not reach this call | say which scope it needs |
| `token_forbidden_route` 403 | the path is outside `/api/v1` | fix the path |
| `household_required` 409 | the account has no household | onboarding stage 1 |
| `conflict` 409 | the records refuse the write; the message names what to resolve (a batch with pending rows, a fund with a balance) | resolve it first |
| `validation_failed` 422 | `error.fields` names each bad field | fix the body |
| `idempotency_conflict` 422 | the key was used with a different body | a new key for a new write |
| `rate_limited` 429 | over 60 a minute | the script waits once; slow a loop down |
