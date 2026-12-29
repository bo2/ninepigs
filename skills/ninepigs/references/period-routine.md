# The period routine

Once per period, per household. Each step names its tool and what to read in the answer. The
direct-API equivalent of every tool is in [api.md](api.md).

## 0. Orient

`get_context` → the current period's dates, the members, your scope. `read_notes` → the
household's conventions. `list_accounts` → each member's accounts (`is_credit`, `is_cash`) and
the notes' mapping of each to its bank accounts.

A period's last day is also the next one's first, so a row dated that day belongs to whichever
period was open when it was recorded. Find a period's rows by its id (`find_transactions` with
the period), never by date.

Stop here if the token is `read`: the routine writes.

## 1. Get the exports

One CSV per bank account per member, covering the current period from its first day (rows before
it are dropped as out of period; a row the bank posted after the period's end is next period's).
The bank's own download, unchanged — [banks.md](banks.md) says which banks and how. With a
browser you fetch them from online banking once the member signs in; otherwise the member hands
you the files, or you fetch them where the notes say they are kept.

Export them on the period's last day, just before closing: the close reads a card payment the
card's file does not show as still on its way (step 5), which holds only when every file is that
day's.

## 2. Stage

`stage_statement` with `member` and the member's files as `{name, content, account}`, `account`
naming the member's account the file is from. It may be left out when the member has one account
of the file's kind (card or not); a file the app cannot place fails the call, naming it. `include_pending`
when the member wants pending card rows recorded now (they come back as `(pending)` in the bank
text). One batch per member; a batch is scoped to one member.

Read the answer:

- `statements[]` — each file's detected format and row count. A file the parser refused is not
  staged: see banks.md § When a file is refused.
- `dropped.out_of_period` — rows before the period; expected. A row dated in the days just before
  the period that the household holds nowhere is staged instead, its `guess_reason` saying so: the
  bank posted it after the last close, under the day it was made. It belongs to this period; record
  it like any other row. `dropped.after_period` — rows after
  the end of a period that has ended (a household building its past periods). The app keeps them:
  once the next period opens, call `stage_statement` with the `member` and no `files`. Never send
  the same file again.
- Rows set aside in an earlier batch stage `ignored` again (`guess_source: set_aside`), with that
  batch's comment. Undo one only when the member says it is a transaction after all.
- Rows the app settled: `duplicate` (already in the ledger by hand), a `transfer` pair (two
  rows moving the same money between the member's own accounts), a bill match
  (`occurrence_id` set). These need nothing from you.
- `review_count` — what step 3 is about.

## 3. Review

`review_import` with the batch → every row a person must decide: date, amount, direction, bank
text, and `precedents` (the household's past transactions for the same merchant, this member
first, newest first, up to three, each with its date, amount, kind, category or fund, and member)
with a `precedent_summary` counting where up to ten went, by category and schedule, such as
`Home · Groceries 5, Home · unplanned 2, fund Kids 3`. A page holds 20 rows: call again with
`meta.next_cursor` as `cursor` until `next_cursor` is null, so no row is left out.

A destination for a `spend` row is a category **and** its plan: the budget it draws on
(`schedule_id`), the bill it pays (`occurrence_id`), or `unplanned: true`. `approve_import` skips a
spend row that names none of the three. Precedents agree only when they agree on both; the plan
each went to is in `precedent_summary` (`schedule_id`, null for unplanned spend).

Decide each row in this order; the first rule that applies wins:

| The row is… | Do |
|---|---|
| a move the notes say is not a transaction here — to or from an account the member chose to leave untracked, a card payment from chequing, the deposit side of a member-to-member transfer, a row the member enters by hand | `map_import_rows` with `status: ignored` and a comment naming the reason |
| a payment of a bill the app did not match (amount differs from the plan, or paid late) — check `list_bills` with `status: overdue` (or `due`) | map it with the bill's `occurrence_id`; the plan adjusts |
| a row whose precedents agree (two or more, one destination and plan, this member) | map it to that destination and plan; list it under "recorded from precedent" in your summary so the member can glance |
| a counterparty or merchant the notes settle (e.g. "e-transfers to J. Smith are rent") | map it as the notes say |
| a recurring charge with no schedule (a subscription, a new bill) | map it, and record it with `schedule_create` on the approve (`mode: bill`, `frequency`, `interval`, `amount`, and `schedule_item_id` naming the row when the approve records several) so the next period expects it |
| a transfer between accounts whose other side is on none of the files (a card payment the card's export does not show yet) | map it `kind: transfer` with `to_member`, and `to_account` naming the account the money went to when that member has more than one other account; step 5 lists it as in transit |
| anything else — precedents split (between categories, or between budgets or unplanned in one category), none, an unknown counterparty, an amount that matches nothing | a question for the member (SKILL.md § Asking the household), the choices naming the budget or unplanned |

Never choose from merchant text alone: the same store is Home one day and a child's fund the
next, and the app's `guess_source` stays `none` for a reason.

A `dedup_possible` row (a near match in the ledger outside the three-day window) is a question
only if the dates differ by more than a few days; otherwise confirm it as `status: duplicate`.
A row the app matched to nothing can still be an entry's bank copy: a hand entry dated at purchase
and posted days later, an amount the bank changed (exchange rate, a hold settling lower), one part
of a split entry. Confirm it with `status: duplicate` and `matched_transaction_id` naming the entry
(any part of a split), then correct the entry's amount to the bank's with `update_transaction`.
Never set such a row aside instead: only a confirmed duplicate tells the close the entry is backed.
A pair the app proposed but the notes contradict: `not_a_transfer` on the row splits it.

Dedup compares one bank row with one ledger entry. A member's single hand entry for a purchase the
bank split into two charges (same merchant, same day, amounts summing to the entry) is not caught:
both rows come to review. Record the bank rows with the hand entry's comment and destination, then
`delete_transaction` the hand entry — with the member's yes, since it is their entry.

Send the questions. Apply the answers with `map_import_rows`; an answer you cannot map ("that was
for Mom") is a comment on the row, with the member's chosen destination.

## 4. Record

`approve_import` with the batch and the row ids (`row_ids`, or the mappings riding along as `rows`)
and `preview` first. Rows the app would record on its own are not in `review_import`; list them with
`include_ready` to check each one, or set it aside by its id, before the real write. Read `effects` per transaction: the period it lands in, the bill it settles and what
remains of it, and an `overspent_amount`: the part its budget's balance could not cover (bills and Unplanned are never marked). Mapping a row can attach a bill to it; check
every row's `occurrence_id` against what the row is (a restaurant charge does not pay a streaming
bill) and clear a wrong one with `occurrence_id: null` — its schedule goes with it — before
approving. A `skipped` spend row named no plan: map its budget or `unplanned: true`. An effect the
member did not expect (a bill settled twice, a different period) is a question before the real
write.

Then the same call with a `request_id`. Rows that now match the ledger (the member entered them
meanwhile) are skipped, not duplicated.

`complete_import` when `review_count` is 0; it refuses while rows are pending, which is the
check. A batch you cannot finish stays open in the app's review screen for the member.

## 5. Check what is unrecorded

`check_period` with the period's dates and every account's closing balance as the bank shows it
on the period's last day (a credit account's balance is what is owed; cash accounts as the notes
say, usually 0). Balances come from the member or from the bank's account page, never worked out from
the rows: the check would compare the rows with themselves. Say a period matches the bank only for
the accounts whose balance came that way. They open the next
period and are not corrected after the close (`correct_opening_balance` refuses them): read each
from the bank, not from memory. A wrong one shows as unaccounted at the next close, unless the
close is undone first (step 6).

- **Pending card charges.** When pending rows were recorded (`include_pending`), the card balance
  you enter is the bank's current balance **plus its pending total**: the bank leaves pending out,
  the ledger already has it. Otherwise the check is off by exactly the pending total, and a later
  error can hide it.
- **Payments in transit.** Enter every balance as the bank shows it; never lower or raise one to
  make up for a payment on its way. `in_transit` lists the transfers from the period's last 7 days
  that left one account and have not reached the other's statement — a card payment made days
  before the close. Show them to the member and pass the ones they confirm as
  `pending_transaction_ids`, on this check and on `open_period`. The card's late row in the next
  period is then set aside as already recorded.
- **A payment that never arrived.** `still_in_transit` lists the payments the previous close took
  as pending that no row has matched since. Ask the member about each: still on its way → pass it
  in `pending_transaction_ids` again; came back → record the return (the bank's row for the money
  coming back, mapped `kind: transfer` from that account) and leave it out.
- **No statement for the account.** `unchecked_transfers` lists transfers of the period's last
  days to an account with no rows this period, so no statement could show them arriving (often a
  savings account with no export). Ask the member whether each has arrived; pass the ones still on
  their way as pending.
- **A tracked account with no export** (a savings account whose bank gives no CSV): its moves are
  recorded from the other account's rows, mapped `kind: transfer` with `to_account` naming it, and its
  balance is entered from the bank's account page. Interest it earned is on no file, so it shows
  as a small unaccounted figure for that member; say so when you report it.
- **Running balances in an export** are not a closing balance: rows sharing a date can be printed
  in any order, so the last row's balance may be from before another row that day. Take the
  closing balance from the account page.

The answer is `unaccounted` per member: what their accounts moved that the records do not show.
Near zero for everyone → the period is ready. Otherwise start from `without_bank_row`: the period's
entries no statement or bank-feed row stands behind, signed, for members whose banks are imported.
The gap is usually a sum of some of them. Then, in this order:

1. The notes' balance convention — a Ninepigs account that stands for two bank accounts needs
   both balances folded in (the commonest cause).
2. A pending card row the bank has since posted, or a row posted after the export was taken:
   `find_transactions` for the amount. A gap equal to the card's pending total is a balance
   entered without pending (see Pending card charges above).
3. A hand entry with a typo (amount, direction, member), or a hand entry duplicating a bank row
   recorded by the import: `find_transactions` with the period and the member;
   `update_transaction` fixes it, `delete_transaction` removes a duplicate.
4. A gap equal to a card payment from the period's last days that `in_transit` does not list:
   it was recorded without `to_account`, so the close cannot place it. Tell the member which
   payment it is; the gap closes as unaccounted. A gap equal to a `still_in_transit` payment is
   that payment: ask the member whether it is still on its way or came back.
5. A cash expense nobody recorded: the member's call.

An entry in `without_bank_row` that the card shows neither posted nor pending — a phone capture, an
entry from a bank feed — is not proof the charge never happened: banks post some charges days after
the close, under the day they were made. Ask the member; unless they say it was cancelled or paid
another way, pass it as pending (`pending_transaction_ids`) rather than deleting it. It joins the next
period, where its bank row confirms it when it posts.

Report the figure per member and what explains it; do not open the period on a figure the member
has not accepted.

## 6. Close and open

`open_period` with the next period's dates (the boundaries are in the notes; the new period starts
the day the current one ends), the balances and confirmed `pending_transaction_ids` from step 5,
`end_schedule_ids` for schedules the member said to end, and a `request_id`. It refuses (`conflict`, naming each batch
and its count) while rows staged in the closing period wait for review: review them, or pass
`discard_unreviewed` when the member says to drop them. Run `check_period` once more when
anything changed since step 5: the real write answers only the new period, so the figures you
report come from that last check. With `preview` it changes nothing and answers what
`check_period` would.

**A close made on a wrong figure** — a balance misread, a pending payment missed — is taken back
with `undo_close` while nothing is recorded in the new period: the closed period is open again, with
its corrections and fund distributions removed, and you close it again from step 5. Confirm with
the member first, naming what goes back. Once anything is recorded in the new period it refuses,
and the difference lands in the next close as unaccounted.

Report: the closed period's net, the distributions into funds, and the new period's dates. Under
custody, add the settlement the close leaves — `check_period`'s `settlement`: its `transfers`
("Alice → Sam 120.00") — so the period ends with who pays whom.

Custody or not, a `drift` in `check_period`'s `settlement` that is not `0.00` means the funds and the
accounts disagree by that much: money no fund holds yet, or a loss no fund could cover. Name it, and
once the new period is open the owner can put it into a fund with `absorb_drift`
([onboarding.md](onboarding.md), stage 2 step 6).

## 7. Write back

`update_notes` with what the period taught and the member confirmed: a new counterparty, a
merchant whose destination is now settled, a balance convention, a bank quirk. Keep the
template's sections; replace an entry rather than appending a contradiction.

## The run's numbers

End with one table — it is the household's own measure of whether the routine is getting cheaper:

| Measure | This period |
|---|---|
| Rows staged | |
| Settled by the app (duplicates, pairs, bills) | |
| Rows reviewed | |
| Questions to members (of which multiple choice) | |
| Recorded | |
| Set aside | |
| Unaccounted per member at close | |
