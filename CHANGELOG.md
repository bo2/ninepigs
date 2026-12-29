# Changelog

The skill and the `/api/v1` and MCP surface it runs on, by skill version. The API itself changes in place
with no compatibility window; a version here names the app build the skill was tested against.

## 0.1.26 — 2026-12-29

- Advice is worked out from complete months, keeps one-off costs and extra paydays apart, and names an
  amount to put aside, or how long the money lasts for a household living on savings.
- What the household turned down goes in the notes and is not proposed again.
- A cash withdrawal is a transfer to the member's cash account, never a purchase.

## 0.1.25 — 2026-12-29

- Every balance comes from the member or the bank's page, past periods included; none is worked back
  from today's. The agent asks for them in one table.
- The main income is the one that pays most per month: a pay every two weeks counts × 26 ÷ 12.
- Calendar months end on their last day. A history starts on the statements' first day when they begin
  just after a payday.
- Setup asks at most five questions first, then the balances, then the rest as it comes up. It asks
  what each insurance payment covers.
- A bank file is sent once. The app keeps its rows from after an ended period, and `stage_statement`
  without `files` stages them once the next period opens.
- Setup ends with the money the accounts already held: the agent asks which fund it belongs in and
  puts it there with `absorb_drift`. After a close it names any `drift` left.
- A recorded row the bank showed coming in stays money in when `update_transaction` makes it a
  `transfer`.

## 0.1.24 — 2026-12-26

- A preview's answer opens with `preview: true` and gives no `id` for what it did not write.
  `approve_import` counts a preview's rows under `would_create` and answers the batch as it stands;
  `record_transaction` says in `would_refuse` whether the same call without `preview` would be
  refused as a `possible_duplicate`.
- Every list tool answers its rows under `data` with `next_cursor`: `review_import`,
  `list_waiting_rows`, `list_imports`, `list_bank_connections`, `list_accounts`, `list_debts` and
  `list_invites` as `find_transactions` already did.
- `get_context` answers `skill.minimum_version`, the oldest skill the app works with, beside
  `skill.version`, the one it was tested with. A skill stops only below the minimum; a scheduled
  run below it updates the skill itself or stops and says so.
- A call past the rate limit is refused as `rate_limited` with `retry_after` seconds, as a tool
  error instead of a failed connection.
- A scheduled run starts with `list_waiting_rows`. `find_transactions` finds an amount through
  `search`.

## 0.1.23 — 2026-12-17

- A fund takes `tops_up_earlier_funds`, on `create_fund` and `update_fund`, savings included: at a
  period close, the funds before it that got less than their amount limit take the rest from it. It
  replaces `contribution_source`, which the app refuses, and is off for every fund until a member
  turns it on. `contribution_amount` needs only its frequency and interval.

## 0.1.22 — 2026-12-16

- A tool refuses an argument it does not take, naming the ones it does, instead of running as if it
  were absent. A number sent where a decimal string is expected is taken as that string.
- `open_period` takes `preview`. `review_import` with `include_ready` also lists the rows
  `approve_import` would record on its own.
- A row the app matched to nothing is confirmed as an entry's bank copy with `status: duplicate` and
  `matched_transaction_id`; a row matched to one part of a split clears the whole split from
  `still_in_transit`, and a card payment whose card row was confirmed this way is not `in_transit`.
- `check_period` lists `without_bank_row`: the period's entries no statement or bank-feed row stands
  behind. An unaccounted gap is usually a sum of some of them; one the card shows neither posted nor
  pending is carried as pending, not deleted.
- A row dated in the days just before the period that the household holds nowhere is staged for
  review instead of dropped: a charge the bank posted after the last close.

## 0.1.21 — 2026-12-14

- Budgets hold the money; categories group budgets and bills. `get_budget_status` answers per budget
  (`budgets[].left`), with `bills` (paid or to pay) and `bills_net`; categories no longer carry `remaining`.
- Unplanned spending is on the household's Unplanned budget and keeps its category. Every household has
  Other and Unplanned, which cannot be removed.
- `overspent_amount` is the part of a purchase its budget's balance could not cover; bills and Unplanned
  are never marked.
- `delete_category` moves each live schedule to its own category (`moves`); Other cannot be archived.

## 0.1.20 — 2026-12-01

- A budget has one `remaining`, read by the household's own setting, and `set_aside` for bills due and
  not paid.
- `overspent_amount` is the part of a purchase its category's balance could not cover.

## 0.1.19 — 2026-11-18

- `undo_close` takes back the latest close while nothing is recorded in the period it opened;
  the agent confirms with the member first. `correct_opening_balance`'s refusal of a carried
  balance names it while it would succeed.
- `check_period` lists `still_in_transit` — payments the previous close took as pending that no
  row has matched since — and `unchecked_transfers` — transfers to an account with no statement
  rows in the period. The agent asks the member whether each is still on its way (pass it as
  pending) or came back (record the return).

## 0.1.18 — 2026-11-18

- Debts: `list_debts` and `create_debt`; `record_transaction`, `update_transaction`,
  `map_import_rows` and `find_transactions` take `debt` for a loan. A debt's balance is its
  opening amount less its loans. A loan need not be a debt. A settled debt stays open
  until a member closes it (`closed`); a change to a closed debt's loans reopens it.
- A split's parts may be `loan_out` / `loan_in`, each with its own `debt`.

## 0.1.17 — 2026-11-17

- The agent sets the period boundaries from the household's main income: each period ends on a
  posted payday (calendar months with no regular income), and onboarding confirms the choice
  instead of asking for a length.
- A household whose exports reach back past today's period starts with its last two or three
  complete periods built from them, one month at a time: stage, review and approve, `check_period`,
  `open_period`. Schedules and funds come after the first month.
- Staging into a period that has ended keeps only its rows (`dropped.after_period` counts the rest);
  `open_period` refuses while the closing period has unreviewed rows unless `discard_unreviewed`.
- `review_import` pages 20 rows at a time with up to three compact precedents per row; the agent
  follows `next_cursor` until it is null.

## 0.1.16 — 2026-11-17

- Onboarding asks which other bank accounts receive regular moves or hold fund money and proposes
  adding each as an account, created only on the member's yes; only an account with no moves, or
  one the member declines, stays untracked.
- A tracked account with no export (a savings account) is recorded from the other account's
  transfer rows; its interest shows as a small unaccounted figure at the close.

## 0.1.15 — 2026-11-17

- `get_context` → `setup` lists `currency` until the owner has chosen it; the agent asks even when
  the default looks right.
- `create_fund` requires a cap (an amount or a percent); there is no 100% default.
- Each member's cash account is named after them ("Petr cash"); an ambiguous account name answers
  with each candidate's member.
- Mapping an imported row to a kind against its bank line's direction is refused.
- The default categories have Housing in place of Rent.

## 0.1.14 — 2026-11-16

- The close says its balances open the next period and are not corrected afterwards; a wrong one
  shows as unaccounted at the next close.

## 0.1.13 — 2026-11-16

- A schedule's new amount starts at a payment or date the member picks (`amount_change_options`,
  `update_schedule` with `effective_from`); earlier payments keep the old amount, and the change can
  be undone until the first payment at the new amount (`undo_amount_change`).
- `correct_opening_balance` fixes an account's opening balance in the open period where it was first
  given.
- Statements are staged with the account each file is from, and a transfer row names the account it
  went to (`to_account`). `check_period` lists card payments still `in_transit`; the close passes
  the confirmed ones as pending instead of adjusting a balance by hand. Statements are exported on
  the period's last day.
- Archiving a category ends or moves its schedules, and an archived category can be restored.

## 0.1.12 — 2026-11-11

- Setting a household up moves from the app to the agent. The member signs up, starts the connection
  and creates or joins the household on the consent screen; the agent then sets the currency
  (`update_household`), adds each member's accounts (`create_account`), invites members
  (`invite_member`, only an address the owner gives), and opens the first period. `get_context` →
  `setup` says what is left.

## 0.1.11 — 2026-11-06

- "How did this fund get to its balance?" reads `get_fund_statement`: per period, the opening and
  closing balance and every row that moved the fund, including what a close paid in and money moved
  between funds.

## 0.1.10 — 2026-10-14

- Recording by hand no longer searches for duplicates first: the app refuses a likely match as
  `possible_duplicate`, with the rows waiting in review and the recorded transactions it may be.
  The skill records the waiting row, or updates the recorded one, instead.

## 0.1.9 — 2026-10-11

- The overview names the three kinds of schedule: bills, budgets and income.

## 0.1.8 — 2026-10-11

- "Who owes whom" reads `get_settlement` instead of computing it by hand: the app's money custody
  (`custody: by_keeper`, a keeper per fund) gives the transfers, and `drift` says when the funds and
  the accounts disagree; `absorb_drift` books it. Under `pooled` the skill offers custody.
- A period close reports the settlement it leaves (`check_period`'s `settlement`).

## 0.1.7 — 2026-10-11

- A schedule's `mode` is `bill` or `budget` (formerly `fixed` and `spread`; `flexible` is gone),
  on every tool and in the period routine.

## 0.1.6 — 2026-10-11

- An agent that drives a browser fetches the bank exports itself once the member signs in;
  `references/banks.md` names each bank's online banking and the BMO card's missing pending rows.
- `get_context`'s `skill.version` is read as the oldest skill the app works with: a newer skill
  runs without a warning, so a skill-only release needs no app change.

## 0.1.5 — 2026-10-08

- A row set aside in an earlier batch stages set aside again, with its comment
  (`guess_source: set_aside`), instead of returning to review.
- `approve_import` takes `schedule_item_id`, the row `schedule_create` or `schedule_patch` belongs
  to, so a new schedule can start from one row of an approve that records several.

## 0.1.4 — 2026-10-08

- Import review: a spend row is recorded only once it names its budget (`schedule_id`), its bill
  (`occurrence_id`) or `unplanned: true`; precedents and their summary show the schedule each one
  drew on, and the member's choices name the budget or unplanned.
- `map_import_rows` and `approve_import` take `unplanned`; clearing a wrong bill's
  `occurrence_id` clears its schedule too. `record_transaction` and `update_transaction` take
  `schedule_id` for a budget.

## 0.1.3 — 2026-10-05

- The period routine: a row on the boundary day belongs to the period open when it was recorded,
  so rows are found by period, not date; a hand entry for a purchase the bank split in two is not
  deduplicated and is resolved by hand; every mapped row's bill is checked before approving.
- The check: a card balance includes its pending total when pending rows were recorded; closing
  balances come from the account page, not an export's running balance.
- Writing: look for an imported row before recording spending by hand.
- Money questions: working out who owes whom when members keep personal funds.

## 0.1.2 — 2026-10-03

- `agents/openai.yaml`: Codex shows the skill under its own name and offers to connect the
  Ninepigs MCP server when it is missing.

## 0.1.1 — 2026-10-01

- A real `open_period` answers only the new period; the routine reports the figures from the last
  `check_period`. A refused statement file fails the `stage_statement` call naming the file.

## 0.1.0 — 2026-10-01

First release.

- The skill: the period routine (export, stage, review, record, check, close), the triage policy,
  how to ask the household, money questions, keeping schedules, budgets and funds current, onboarding
  a household from nothing, household notes.
- MCP tools it is written against: `get_context`, `read_notes`, `update_notes`, `list_accounts`,
  `stage_statement`, `review_import`, `map_import_rows`, `approve_import`, `complete_import`,
  `discard_import`, `list_imports`, `not_a_transfer`, `check_period`, `open_period`, plus the
  existing transaction, bill, budget, fund and schedule tools.
- `scripts/ninepigs.py`, the dependency-free client for agents without an MCP connection.
