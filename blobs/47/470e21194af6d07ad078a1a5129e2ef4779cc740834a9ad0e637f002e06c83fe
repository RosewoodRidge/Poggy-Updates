# Accounts, loans and the ledger in /poggy

`/poggy` → **Banking** shows the bank's live data as tables. Changes made here
apply at once; there is nothing to save and no restart. Every change goes
through the same path as the command or desk button that already does it, so
the player is told, the account's history and the ledger are
written, and the webhooks fire as usual. Each change is also listed in the
hub's **History** with who made it.

Only staff who can edit in `/poggy` (admins, or the `poggy.settings` ACE) see
the buttons. Anything that moves money asks you to type the row's number
(or `CONFIRM`) first.

## Accounts & boxes

**Accounts.** Every account at every branch: owner and character id,
branch, balance, when it was opened and last used.

- Click a row to see its **transactions**, newest first (the last 200).
- **Adjust balance**: an amount (`250` adds, `-50` takes) and a reason. This
  is exactly `/bankadjust`: the player is told the amount and the reason, it
  is written to the account's history as an admin transaction and posted to
  the admin webhook. A take the account cannot cover is refused.
- Accounts cannot be frozen in this version.

**Safe deposit boxes.** The boxes bought up at the counter, and the box of
every account holder at a branch with boxes. **Contents** on a row shows what
is inside and lets you add or remove items or empty the box.

## Wires & loans

**Loans.** Every loan, newest first: borrower, branch, principal, what is
still owed, rate, schedule, payments left, next due date and status.
Defaulted loans are red; a loan with a missed payment is amber.

- Click a row to see its **payments** and **what was put up** against it.
- **Cancel loan**: only an active loan with no payments taken yet. The
  principal is taken back from the borrower's account at that branch and
  anything put up is freed.
- **Seize collateral**: only a defaulted loan. Takes everything put up and
  closes the loan.
- **Write off**: forgives what is owed and frees what was put up.
- **Return to owner** (on a seized item, inside a loan): gives it back.
- **Collect due payments now**: runs the payment check that normally runs
  every few minutes.

Collateral types are set up in the bank menu (Collateral tab), not here.

## Ledger

**Ledger.** The balance, and what came in by kind over the last 7 and 30
days. Click a row for that kind's lines. **Adjust the ledger** is
`/bankledger`.

**Ledger lines.** The latest 200 lines. Lines are never edited: a
correction is another line.

Both are empty while the ledger module is off.
