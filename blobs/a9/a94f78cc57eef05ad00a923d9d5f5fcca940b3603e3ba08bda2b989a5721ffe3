# poggy_banking

A bank in every town, wires that take time, and loans against what players
own.

Every branch holds its own account. Money in Valentine is not money in Saint
Denis. Players deposit, withdraw, transfer, send wires and rent safe deposit
boxes. They borrow against collateral: a horse, a wagon, a house, a shop, or
cash the bank holds. Payments and interest are taken automatically, and what
they put up is taken if they stop paying. Runs on VORP Core, RSG Core and
QBCore RedM through poggy_core.

You decide what counts as collateral, in game, from the bank menu. The bank
looks through your database, offers the tables that look like property, and
can read prices straight out of another script's config. See
[Collateral](#collateral) below.

Every fee and all loan interest lands in one ledger an admin can read.

---

## Requirements

| Resource | Why |
|---|---|
| **poggy_core** 0.28.0 or newer | Required. Talks to your framework. |
| **oxmysql** | Required. The database. |

## Installation

1. Put `poggy_banking` in your `resources` folder.
2. Add `ensure poggy_banking` to `server.cfg`, after `poggy_core`.
3. Start the server. The tables are created automatically.

**Coming from poggy_banking 1.x?** The first start moves your balances, safe
box sizes and loans across (`sql/migrations/001.sql`). `bank_users` is renamed
`bank_users_migrated`, never dropped. Safe box container ids are unchanged, so
the items inside are where players left them.

---

## What players get

- **An account at each branch.** Deposits and withdrawals happen at the
  counter you are standing at. The first visit opens the account.
- **Wires.** Send money to another of your branches, or to another holder's
  account elsewhere. It costs a fee and arrives after `Config.Wires.hours` of
  real time (an hour by default). Until then it is in transit and cannot be
  spent.
- **Transfers.** To another holder at the same branch. Immediate, with a fee.
- **A statement.** Every movement, by branch and kind, with the balance after
  it.
- **A safe deposit box** at each branch that offers one, in your framework's
  own inventory. Extra slots are bought with cash.
- **Loans.** At the counter, Loans tab: choose what to put up, see how much
  it covers, pick the payments, take the loan. Each payment is taken from the
  account at that branch by itself when due. They can pay extra at any time.
- **A warning before anything is taken.** A payment that cannot be taken
  starts the grace period. A banner on the bank screen says how many days are
  left and names what will be taken, with a button to pay now. They are also
  told when they log in.
- **Cash as collateral.** Put up part of your own balance beside something you
  own. The cash stays yours but the bank locks it until the loan is paid, so it
  never adds to what you gain. The application shows the real gain before
  signing, and a loan no larger than the cash locked for it is refused.
- **Opening hours.** A branch can close at night. The clerk goes home and the
  prompt says closed.

## The treasury and job accounts

A job account is one account for a job, such as a newspaper or a saloon. Its members use it on the **Job Accounts** tab at any counter: rank `view` or above sees it and may deposit cash; rank `withdraw` or above may take cash out, up to `dailyLimit` for each member in 24 hours (0 = no limit); rank `noLimit` or above has no limit. Every entry shows who moved the money.

Admins, and the jobs in `Config.Jobs.treasurer` (empty by default), run them from the **Treasury** tab:

- The top shows what the treasury holds, what the job accounts hold, and the two together. The list below has the treasury and every job account with its balance and share.
- **Move money** between the treasury and a job account, with a reason. It comes out of the treasury, never out of the treasurer's pocket, and both balances change in one step.
- **Open a job account** and set its rules, change them (its name, its job, its ranks and limit), or close it. Changing the job code gives the account, its money and its entries to the new job; a job that already has an account or money in the bank cannot take another. A closed account keeps its money and stays listed until the money is sent back to the treasury.
- A treasurer who is not an admin cannot correct the treasury's balance, cannot act on a job they hold themselves, and can move at most `Config.JobAccounts.treasurerDailyLimit` out of the treasury in 24 hours (0 = no limit).

Accounts can also be listed in `Config.JobAccounts.accounts`; one opened in the bank is kept in the database and is used over a config row for the same job:

```lua
{ job = "newspaper", label = "The Tribune", view = 0, withdraw = 2, dailyLimit = 100, noLimit = 3 },
```

With the ledger off (`Config.Modules.treasury = false`) there is no treasury to move money from; job accounts still work.

## Banks pay into the home branch

Other scripts pay wages and prices into "the bank" without naming a branch.
poggy_banking registers with poggy_core as the **bank provider**, so every
`money.add` / `money.remove` with `currency = 'bank'` lands in, or comes from,
the character's **home branch**:

| `Config.HomeBranch` | Home branch |
|---|---|
| `"last"` (default) | The account they last used at a counter |
| `"first"` | The account they opened first |

A charge the home branch cannot cover is taken across branches, largest first,
all or nothing.

On RSG Core and QBCore RedM the framework's own bank balance is kept equal to
the character's total, so anything reading it directly sees the right number.
A direct write by a script that does not use poggy_core shows up as a
difference on the character's next load. It is applied to the home branch and
logged as `framework_adjustment`, never silently.
`Config.MirrorFrameworkBank = false` switches the mirror off.

---

## Loans

| Setting (`config/loans.lua`) | What it does |
|---|---|
| `interest` | `"periodic"`: on every payment day the rate is applied to what is still owed and added to that payment. `"flat"`: the rate is applied once to the whole loan. |
| `maxAmount` | The largest single loan (100,000 as shipped). |
| `baseRatePct`, `minRatePct`, `maxRatePct` | The rate a player with the starting credit score gets, and the range staff may offer. |
| `credit.*` | The credit score: where it starts and ends, the points for each event, and the rate at the best and worst score. |
| `schedules`, `termOptions` | How often, and how many payments. |
| `graceDays` | Days a missed payment is retried, with the warning showing, before the loan defaults. |
| `selfService.enabled` | Players apply at the counter by themselves. |
| `selfService.maxUnsecured` | How much they may borrow with nothing put up (0 = never). |
| `staff.enabled` | The Loans Desk tab: staff issue loans by hand, with or without collateral. |
| `commissionPct` | Share of the interest paid to the staff member who issued the loan. |

**What happens when a loan is not paid.** The payment is retried every few
minutes through the grace period. Then the loan defaults, and
`Config.Collateral.onDefault` decides the rest:

- `"confirm"` (default): the loan waits at the Loans Desk. Staff press
  **Seize collateral**, or the borrower pays what is due and the loan carries on.
- `"auto"`: the bank takes what was put up at once.

Taking the collateral closes the loan; nothing more is owed. Held cash covers
what is owed and the rest goes back to the borrower. A seized item can be
given back from the Loans Desk (**Return to owner**).

**The credit score.** Every character has a standing with the bank, shown
as a dial on the Loans tab. It starts at `credit.startScore` and moves when:

| Event | Points as shipped |
|---|---|
| A payment is taken on its day | +10 |
| A loan is paid in full (after it has run `minLoanDays`) | +40 |
| A payment is missed | -30 |
| A loan defaults | -120 |

A better score lowers the rate at the counter (from `baseRatePct` towards
`credit.bestRatePct`) and raises the share of a thing's worth the bank lends,
inside the range each collateral type sets. A worse score does the opposite.
Collateral must always cover the whole loan, whatever the score. Loans
smaller than `credit.minLoanAmount` never change a score.

**Applying.** Bank, **Loans**, **Apply for a loan** opens the application in
its own window: choose what to put up (a card for each thing, grouped by
kind, and cash), set the amount and the payments, then read the contract,
sign it and press the seal.

## Collateral

Bank menu → **Collateral** (admins only) → **Add a type**. Five steps, all by
clicking:

1. **Where they are kept.** The bank lists the tables in your database that
   have an owner column, the likeliest first ("Looks like: Horse"). Pick one,
   or press *Show every table*.
2. **Which column is which.** The owner, the id, and optionally its name and
   what it is (the model or breed). The bank fills in its best guess. If one
   table holds several kinds (horses and wagons together), pick the column
   and the value that tells them apart and make one type for each. Under *Leave out
   when* add rules for what the bank should not lend on: a column, a
   comparison and a value (`deaths is at least 5`, `deathdate is a date that
   has passed`). A row is left out when any rule is true.
3. **What one is worth.** A set amount; a price column in the table; or a
   **price list in the script's config**: name the script, pick its config
   file, click down to the list of prices, and say which field is the price.
   Prices can also come from **another table** in the database, alone or as a
   second place beside the config: a housing script that prices some houses
   in its config and the ones made in game in a table is still one type.
4. **How much to lend.** A percent of its worth, and the name players see.
   Optionally a range: up to a higher percent for the best credit score and
   down to a lower one for a poor score.
   **Poggy Markets shops need none of this**: when both scripts run the
   bank makes a Shop type by itself (`Config.Collateral.connectMarkets`).
5. **How the bank takes one.** Change the owner to the bank (works with almost
   everything), set a marker column (for a script with its own "repossessed"
   flag, such as Poggy Markets shops: `repo`, 1, 0), or only record it.

**Test it** shows real rows with the value and loan value the bank would
give, before you save.

Good to know:

- The bank never deletes a row in another script's table. Taking is one
  UPDATE of one column; returning is the same UPDATE backwards.
- An encrypted config cannot be read. Use a set amount or a price column.
- Some scripts keep ownership in memory. After a seizure the borrower may
  still have the thing until they relog or that script restarts.
- The owner column must hold the character's id (the same id poggy_core
  uses). A table that stores only the Steam or licence identifier will not
  match.
- A borrower can still sell or transfer something they have put up, because
  that is the other script's business. If it is no longer theirs when the
  bank comes for it, it is marked "no longer theirs" and staff are told.
- A type with things put up under it is switched off rather than removed.

### When what was put up is traded away

The bank cannot stop another script's trade, so the debt follows the thing
(`Config.Collateral.lien`). Every sweep the bank checks that what was put up
still belongs to the borrower. When it does not, the loan is called in: the
borrower has `graceDays` to pay it off or get the thing back, and meanwhile
can pay in but not take money out. The new holder is told, and may pay the
lien off to keep the thing. If nobody settles, the loan defaults and the
bank takes it from whoever holds it (`takeFromHolder`). A Poggy Markets shop
cannot be handed over at all while it is put up.

### Selling a shop to the bank

Off by default (`Config.ShopBuyback.enabled`), and needs Poggy Markets 1.9.0.
On, a character who owns a Poggy Markets shop gets a **Sell a Shop** tab at
every counter. They ask; the bank takes `waitHours` to answer; its offer stays
open for `offerDays`. The offer is made of:

- what they paid for the shop, less `earlyCutPercent` (the shop's price in
  Poggy Markets when nothing was recorded; `deedPrice` for a shop founded with
  a deed), plus what they spent on extra storage slots, and never less than
  `minShopValue`;
- `weeksOfSales` weeks of its average sales, once it has been owned for
  `minDays` and sold on at least `minSaleDays` separate days of the last
  `windowDays`. What the owner and staff buy never counts, no one customer
  counts for more than `customerSharePercent` of the trade, and this part is
  never more than `capPercent` of the price paid;
- `stockPercent` of what Poggy Markets' stores pay for the stock left in the
  shop (items no store trades are worth nothing);
- the cash in the shop's ledger.

The first two are fixed when the offer is made. Stock and ledger are counted
when the owner accepts, as they stand then. The money goes into the owner's
account at that branch, out of the ledger when the ledger is on.

A storefront then goes back on sale with the stock on its shelves still in
it; the sold items in its back room, its staff and its ledger are cleared.
With `setResalePrice` on its new price is what the bank gave for the shop and
that shelf stock, plus `resaleMarkupPercent`. A shop founded with a deed is
kept too, and is for sale where it stands at that price. A shop put up
against a loan, or repossessed, cannot be sold.

#### A daily rate instead of an offer

`Config.ShopBuyback.dailyRate.enabled` (off by default) replaces the offer. The
owner sees today's price and sells on the spot. The government pays a share of
what the shop cost, drawn once a day between `min` and `max` percent (50 and 70)
and the same for every shop, plus `stockPercent` of the stock and the cash in
the ledger. The draw is kept in the database, so a restart does not change it.
Sales do not count, and there is no `minShopValue` floor except for a
storefront with no price on record. The shop goes back on sale at its full cost
plus what was paid for the stock. An offer already made stays good until it
lapses; a request still waiting is dropped.

### Selling things outright

Off by default (`Config.CollateralSale.enabled`). On, every counter has a
**Sell** tab where players sell what the bank takes as collateral for money in
their account at that branch, with no loan.

| Setting | Default | What it does |
|---|---|---|
| `percentOfLoan` | `100` | What is paid, as a share of what the bank would lend this player against the same thing. Below 100, taking the loan and never paying it back leaves a player with more than selling does. Never more than the thing is worth. |
| `maxPerDay` | `3` | The most one character may sell in 24 hours. 0 = no limit. |
| `sameThingDays` | `30` | The same thing is not bought from the same character again for this many days. |

The bank takes the thing the way its collateral type takes it on a default, and
tells the other script if the type names one. Each sale is a row in
`bank_thing_sales`. There is no button to give a sold thing back.

Not for sale this way: anything put up against a loan, a type set to only
record a seizure (the player would keep the thing), cash, and Poggy Markets
shops. With the ledger on, the money comes out of it, and a sale it cannot
cover is refused.

Before switching it on, check that each collateral type's prices are no higher
than what the thing costs to buy, and test one sale of each type: a script that
keeps ownership in memory may let the player go on using a sold thing until
they relog or it restarts.

## The ledger

`Config.Modules.treasury` (on by default). Every fee and levy the bank takes,
all loan interest, and every tax and fee Poggy Markets and the Auction House
collect, lands in one account instead of leaving the game. Each is a line with
its kind, amount and who paid.

- Read it in the bank menu, **Treasury** tab (admins and the treasurer job), or in `/poggy`.
- Add to it or take from it with a reason: the same tab, or `/bankledger`.
- `Config.Treasury.lendFromLedger = true` pays loans out of the ledger and
  back into it, so the bank can only lend what it holds.
- `Config.Treasury.Collect` chooses which kinds are kept.

---

## Commands

| Command | Who | What it does |
|---|---|---|
| `/bankadjust <serverId> <branch> <amount> [reason]` | Admins, console | Adds to or takes from one account, with a reason. The player is told; it is logged. |
| `/bankwires` | Admins, console | Counts the wires in transit and prints them to the server console. |
| `/bankwires recall <id>` | Admins, console | Returns a wire to its sender. |
| `/bankledger [amount] [reason]` | Admins, console | Shows the ledger's balance, or adds to it (a minus takes from it) with a reason. |

## Accounts, loans and the ledger in /poggy

`/poggy` → **Banking** shows the bank's live data as tables, for staff who can
edit in `/poggy`. Changes apply at once and appear in the hub's History.

| Panel | Tab | Shows | Actions |
|---|---|---|---|
| **Accounts** | Accounts & boxes | Every account: owner, char id, branch, balance, opened, last used. A row opens its transactions (newest 200). | **Adjust balance** (amount, reason; typed confirm) = `/bankadjust` |
| **Safe deposit boxes** | Accounts & boxes | Bought-up boxes and every account holder's box at branches with boxes. | **Contents**: see, add, remove, empty (poggy_core) |
| **Loans** | Wires & loans | Every loan: borrower, principal, outstanding, rate, schedule, next due, status. A row opens its payments and what was put up. | **Cancel loan**, **Seize collateral**, **Write off**, **Return to owner**, **Collect due payments now** |
| **Ledger** | Ledger | The balance, and income by kind over 7 and 30 days. A row opens that kind's lines. | **Adjust the ledger** = `/bankledger` |
| **Ledger lines** | Ledger | The latest 200 lines. | Read-only |

Collateral types are set up in the bank menu, not in `/poggy`.

## Permissions

The bank has no ACEs of its own. Access comes from poggy_core and your jobs:

| Who | Can |
|---|---|
| **Admins** (poggy_core's admin groups) | Everything, including the Treasury and Collateral tabs and the commands above. |
| **Treasurer** (`Config.Jobs.treasurer`, empty by default) | The Treasury tab: balances, moving money between the treasury and job accounts, opening job accounts and setting their rules. Not for a job they hold; no correcting the treasury's balance. |
| **Banker** (`Config.Jobs.banker`) | The Loans Desk: issue loans by hand, look up borrowers, cancel a loan with no payments yet. |
| Banker at `Config.Collateral.minGrade` | Seize and return collateral, write a loan off. |
| **Manager** (`Config.Jobs.manager`) | The Customer Accounts tab: every holder on one row with their total; open a row for their account at each branch and adjust one with a reason. |
| **Records** (`Config.Jobs.records`, meant for the law) | The Records tab: look a person up and read their loans, what they put up and who holds it now. Read only; every look-up goes to the loans webhook. Bankers and admins see it too. |
| Staff who can edit in `/poggy` (admins, or poggy_core's `poggy.settings` ACE) | The `/poggy` panels above. |

---

## Configuration

**Every setting can be changed in game with `/poggy`**, with a description of
each one. Changes need a restart of the script, which the hub offers.

| File | What it holds |
|---|---|
| `config/config.lua` | Modules, branches, wires and transfer fees, the withdrawal levy, jobs, webhooks |
| `config/loans.lua` | Loan limits, interest, schedules, grace, who may lend, the collateral rules |
| `config/treasury.lua` | The ledger: its name, whether loans come out of it, what it collects |
| `translations.lua` | Every player-facing message |

**Branches.** Each key in `Config.Branches` is a branch id. **Never change a
key once players hold accounts there**: accounts, safe boxes, wires and held
cash are keyed on it. The label can change. `hours` closes a branch by game
time (`false` = always open). `safebox` per branch: enabled, starting slots,
the largest box, the price per slot, and whether weapons are allowed.

**Fees.** `Config.Wires` and `Config.Transfers` set the fee percent, the
smallest fee and the smallest amount. `Config.Withdrawals.levyPct` takes a
percent on withdrawals.

**Webhooks.** `Config.Webhooks`: transactions, admin, loans. Discord webhook
URLs only; anything else is ignored.

---

## Coming from 2.x

- The treasurer, sittings, petitioners, the Gazette, the price index, booms
  and busts, department accounts, distribution and wages are gone. The
  Treasury account's balance and ledger carry on as the ledger. Balances left
  in department accounts stay in the database but nothing uses them: move
  them across with `/bankledger` if you want them counted.
- `Config.Repossession` is gone. Make a collateral type instead (for Poggy
  Markets shops: table `playershops`, marker column `repo`, 1 and 0).
  Property repossessed under 2.x is still marked in that script; return it
  with that script's own command.
- Loans issued under 2.x keep their flat interest and carry on.
- `/treasury`, `/treasurer` and `/treasurydistribute` are gone.
- `config/policy.lua`, `config/events.lua` and `config/cast.lua` are no longer
  read; delete them.

## For developers

Other scripts use poggy_core for money. One export is the bank's own:

```lua
-- Is this thing put up against a loan right now? `table` is the database
-- table its collateral type reads. Ask before letting a player trade it.
local pledged, loanId = exports.poggy_banking:IsPledged("horses", horseId)
```

```lua
-- Job accounts: pay in, take out, or ask whether a job has one.
local ok, why = exports.poggy_banking:JobCredit("newspaper", 25, "Advertising rent")
local ok, why = exports.poggy_banking:JobDebit("newspaper", 25, "Paper bought")   -- why = 'no_funds' when short
local has     = exports.poggy_banking:JobAccount("newspaper")

-- A skill or perk: 5% off the rate of this character's new loans. 0 takes it away.
-- Forgotten when the bank restarts.
exports.poggy_banking:SetRateDiscount(charId, 5)
```

- `money.get` / `add` / `remove` / `set` with `currency = 'bank'` reach the
  accounts (the home branch).
- `treasury.collect`, `treasury.disburse` and `treasury.balance` reach the
  ledger. `treasury.rates`, `treasury.index` and `treasury.state` still answer,
  with the config's fees, an index of 1.0 and a steady state;
  `treasury.report` is accepted and ignored. All answer `unsupported` when
  the ledger is off.

## How it behaves

- **Every balance change is one atomic statement** with the guard in the WHERE
  clause. The script never reads a balance and writes a computed one.
- **A wire is debited at send and credited at arrival.** The money exists in
  exactly one place at every moment; a restart in between loses nothing.
- **Held cash is debited when the loan is made and credited when it ends.**
  It is recorded against the loan the whole time.
- **The client decides nothing.** Balances, fees, values, roles and whether
  you are standing at the counter are all checked on the server.
- **Money is DECIMAL** in the database and rounded to cents in the script.

## Database

Tables are created on start by poggy_core (`sql/install.sql`): `bank_accounts`,
`bank_transactions`, `bank_wires`, `bank_safeboxes`, `bank_loans`,
`bank_collateral_types`, `bank_loan_collateral`, `treasury_accounts` and
`treasury_ledger`. To manage it yourself, set
`PoggyCoreConfig.Sql.AutoInstall = false` and import the file.

---

## Troubleshooting

**The Collateral tab is missing.**
It is for admins in poggy_core's admin groups, and the loans module must be on.

**"Add a type" does not list my housing script's table.**
Press *Show every table*. The first list only shows tables with a column
named like an owner (`charidentifier`, `charid`, `citizenid`, `owner`...).

**Test it says "no price" on every row.**
"What it is" must hold the same text the price list is keyed by (usually the
model). If the list's entries carry the model in a field, pick that field
under *It matches "what it is" by*.

**A player has nothing to put up.**
The type must be on, the owner column must hold their character id, and the
thing must have a price.

**Something was seized but the player still has it.**
That script keeps ownership in memory. It will be gone after they relog or
the script restarts.

**The bank prompt says "Bank Closed".**
The branch has `hours` and it is outside them in game time. Set `hours = false`
to keep it open.

**No safe deposit box at a branch.**
`Config.Modules.safebox` must be on, and the branch's `safebox.enabled` too.

**Webhook messages never arrive.**
Only `discord.com` webhook URLs are accepted.
