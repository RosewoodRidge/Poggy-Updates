# Poggy Markets

Player-owned stores for RedM, with living prices and a frontier commodities
exchange.

Players buy a storefront or found their own shop, stock it, price it, hire
staff and read a dashboard that tells them what actually sells. NPC stores
across the map trade from item lists you control. Three optional modules add
supply-and-demand pricing, a commodities exchange and simulated customers.

Runs on **VORP**, **RSG** and **QBR** through poggy_core.

---

## What you get

**Stores that belong to players.** Buy a storefront from the config list, or
found one anywhere with a deed item. Set prices per item, choose what the shop
buys from the public, keep back-stock in the storeroom, upgrade storage, rename
it, move it, and put it on the map or keep it off.

**Help with prices.** Beside every price the owner sees what the NPC stores ask
or pay for the same goods, and a new item's price starts filled in from that.
It warns when a price would lose the shop money, and never changes one itself.

**A dashboard worth opening.** Today's takings, the week's, best sellers by
volume and by revenue, low-stock warnings, and a full transaction history with
filters.

**Staff with real permissions.** Hire anyone online as a manager or an
employee. Employees restock and take deposits. Managers do everything except
change the shop's settings. You can rewrite the permission table.

**Staff who get paid.** Optional wages: staff clock in at the shop and are paid
from its ledger. Owners set each person's hourly wage and daily limit, and can
hire Clerks who never see the back office.

**No second NPC file.** A store's clerk is part of the store. Delete the store
and the clerk goes too. Clerks spawn when a player is near and are removed when
they leave.

**Nothing to hand-write.** Stand where you want a store, run
`/pmhere gunsmith Valentine Gunsmith`, and paste the block it prints.

**Optional economy modules.** Dynamic pricing, a commodities exchange and ghost
buyers. See [Optional modules](#optional-modules).

---

## Requirements

| | |
|---|---|
| **poggy_core** | 0.27.0 or newer. Install it first. |
| **oxmysql** | For shops, sales and prices. |
| **Framework** | VORP, RSG or QBR. |

poggy_core talks to the framework and draws the notifications. There is
nothing to set.

---

## Install

1. Put `poggy_markets` in your resources folder.
2. Add `ensure poggy_markets` to `server.cfg`, **after** `poggy_core`.
3. Copy `docs/shoptoken.png` into your inventory's item image folder.
4. Start the server and read the console.

### Database

The tables are created when the script starts (`sql/install.sql`). You import
nothing. To import it yourself instead, set
`PoggyCoreConfig.Sql.AutoInstall = false` in `poggy_core/config.lua`.

`sql/install.sql` also adds the shop deed item (`shoptoken`). On a framework
without an `items` table (RSG), that row is skipped: add `shoptoken` to the
framework's item list by hand (RSG: `rsg-core/shared/items.lua`). The script
warns at start while it is missing.

### First start

The console says which framework it found, how many stores it loaded, and every
catalog item that does not exist on your server. **Expect that list to be
long.** Every server names items differently. See
[Make the catalog yours](#make-the-catalog-yours).

### Coming from syn_stores

There is nothing to migrate. poggy_markets uses the same `playershops` and
`shop_sales_log` tables, so shops, ledgers, stock and sales history are already
where it expects them. `sql/install.sql` only adds missing columns and widens
one enum. It drops nothing.

To keep your storefronts purchasable at the same places and prices, give each
store in `config/stores.lua` a `shopId` pointing at its `playershops` row.

---

## Commands

| Command | Who | What it does |
|---|---|---|
| `/pmhere <type> <name>` | Admins | Prints a ready-to-paste store block for where you stand. In game only. |
| `/pmdiag` | Admins, console | Reports what loaded: framework, stores, catalog lists, modules, tracked markets. |
| `/pmshops` | Admins, console | Lists every shop with its ID, owner and ledger. |
| `/pmreload` | Admins, console | Rebuilds the store index and reloads shops from the database. Config changes still need a restart. |
| `/pmmanage [shopId]` | Admins | Opens any shop's manager. No ID means the shop you are in. |
| `/pmadmin` | Admins | The shop admin panel: find any shop, route to it, open its manager, transfer, repossess or restore, give its owner leave, adjust the ledger, remove staff, set its job. See [Managing shops](#managing-shops). |
| `/pmmarket` | Admins | Start a boom or a crash, or put prices back to normal: `/pmmarket <market|all|rand|item> <bull|bear|reset> [min%] [max%]`. Needs dynamic pricing. See [Dynamic pricing](#dynamic-pricing). |
| `/pmgiveshop <serverId>` | Admins, console | Founds a shop at a player's feet. No deed needed. |
| `/pmdelshop <shopId>` | Admins, console | Deletes a shop permanently. |
| `/pmmoveshop <shopId> [x y z]` | Admins, console | Moves a shop. No coordinates means where you stand. |
| `/pmreposhop <shopId>` | Admins, console | Hides a shop from players and keeps all its data. |
| `/pmunreposhop <shopId>` | Admins, console | Restores a repossessed shop. |
| `/pmabandoned` | Admins, console | How many days every owned shop has been empty and its owner away. Takes nothing. |
| `/pmshopjob <shopId> <job\|none\|reset>` | Admins, console | Sets the job a shop gives its owner and staff. Optional: the Shop jobs panel in `/poggy` does the same (see [Shop jobs](#shop-jobs)). No job shows the current one. |
| `/openstore` | Everyone | Opens the "name your store" prompt where the deed cannot be used from the inventory. The deed is still used up. |

**Admins** are characters whose framework group is in `Config.Admin.groups`
(`admin`, `superadmin`, `god`, `owner` by default). `/pmadmin` also opens for
anyone granted the ACE in `Config.Admin.ace` (`poggy_markets.admin`).

The ten commands in `Config.Admin.commands` can be renamed, or removed by
setting them to `false`. `/pmdiag`, `/pmshops`, `/pmreload`, `/pmmanage` and
`/openstore` have fixed names.

---

## Configuration

**Every setting can be changed in game.** Type `/poggy`, open
**Poggy Markets**, change what you need, save, and restart the script. You can still edit the files by hand.

**Live data in /poggy.** Four tables edit the script's own data directly
and apply at once, with no restart. Every change is checked by the script,
logged to the console and the admin webhook with who made it, and shows in
the hub's history. They need the hub's edit permission.

| Panel | Tab | What you can do |
|---|---|---|
| **Shop jobs** | Player shops | Set or clear the job each shop gives its staff (see [Shop jobs](#shop-jobs)). |
| **Player shops** | Player shops | See every shop's owner, stock, ledger, staff and repossession. Transfer ownership (type the shop id to confirm), repossess or restore, adjust the ledger with a reason. Open a shop for its staff (remove someone) and its shelf stock (change a price). |
| **Market prices** | Economy & prices | Nudge an item's current price or reset it to base; open it for the last week's price points. Needs dynamic pricing. |
| **Exchange accounts** | Economy & prices | Correct a balance with a reason; open an account to close a position at the live price. Needs the exchange. |

Each uses the same code as the game: a transfer behaves like a storefront
purchase (shop jobs follow the new owner), removing staff like the manager's
Remove button, a closed position settles as the player's own close would.

| File | What it holds |
|---|---|
| `config/config.lua` | Module switches, player shops, tax, staff roles, admin, interface skin |
| `config/stores.lua` | Where the stores are, and the store types |
| `config/catalog_default.lua` | What each kind of store sells and buys |
| `config/keys.lua` | Key names, so you can write `"G"` instead of a control hash |
| `config/pricing.lua` | Dynamic pricing |
| `config/exchange.lua` | The commodities exchange |
| `config/ghostbuyer.lua` | Ghost buyers |
| `translations.lua` | Every message players see |

### Highlights

| Setting | Default | What it does |
|---|---|---|
| `Config.openKey` | `"G"` | Key that opens a store, shop or exchange desk. |
| `Config.purchaseKey` | `"B"` | Key that buys a storefront. It asks for a second press before paying. |
| `Config.currency` | `"$"` | Symbol shown before every price. |
| `Config.blacklistedItems` | empty | Items no shop may ever trade. |
| `Config.PlayerShops.creationItem` | `"shoptoken"` | Deed item that founds a shop. `false` stops player-founded shops. |
| `Config.PlayerShops.maxPerPlayer` | `2` | Shops one character may own. |
| `Config.PlayerShops.basePrice` | `0` | The least any storefront sells for. 0 = no floor. |
| `Config.PlayerShops.saleBlips` | `true` | Mark shops that are for sale on the map. |
| `Config.PlayerShops.saleBlipSprite` | `false` | Icon of those markers. `false` = the shop's own icon. |
| `Config.Tax.amount` | `75` | Tax taken from each shop's ledger on collection day. |
| `Config.UI.skin` | `"leather"` | `"default"` dark theme, or `"leather"`. |

### Make the catalog yours

`catalog_default.lua` ships with plausible item names. Plausible is not the
same as correct. Compare it with your item list and fix the names. The start-up
warning names every wrong one.

A store type points at a catalog list, so one edit changes every store of that
type. Nine general stores, one edit.

### Stock and limits at NPC stores

NPC stores are unlimited unless a catalog entry says otherwise:

```lua
sell = { { name = "lantern",    label = "Lantern",   price = 4.00, stock = 10 } },  -- 10 to sell, then sold out
buy  = { { name = "pelt_deer",  label = "Deer Hide", price = 1.50, stock = 100 } }, -- takes 100, then full
```

Players see the count on the Buy tab, and "Takes N more" or "Full for now" on
the Sell tab. Counts refill by themselves (`Config.NpcStock`: every
`refillMinutes = 30`, `refillPercent = 10` of the entry's stock, or the entry's
own `restock = n`). `perStore = true` gives each store its own count; `false`
shares one count across every store using that catalog. Counts are not saved:
a restart starts every store full. In `/poggy`: Catalogs, *Stock and limits at
NPC stores*, and each item's Stock / Limit and Restock.

### Selling limits at NPC stores

`Config.SellLimits` (off by default) sets how much **money** the NPC stores
pay one player for a kind of goods at the full price: `full` dollars, with
`refill` coming back every `refillMinutes`. Past it they go on buying at
`afterPercent` of the price (50 = half; 0 = they stop buying until some has
come back), so a long session always earns something. It is counted per player account and shared by every
store using the group's catalogs, so neither another town nor a second character
gets round it, and nobody uses up anyone else's. What is left is saved through a restart. A player only
sees it once they reach it: the Sell tab shows the lower price and "Pays less
for now", and its totals already count it. Player shops are never limited.

### Adding a store

```lua
{ type = "blacksmith", name = "Valentine Blacksmith",
  coords = vector3(-127.44, 632.21, 114.02), heading = 88.0 },
```

The type supplies the item lists, the map blip and the clerk. Any of them can be
overridden per store. The commented example at the bottom of
`config/stores.lua` shows every field.

Blacksmiths, saloons and horse supply stores ship as types without locations,
because the right spot depends on your interiors and map edits. Use `/pmhere`
to place them.

### Three locations, not one

| Field | What it is |
|---|---|
| `coords` | Where the **player** stands to get the prompt. |
| `npc.coords` | Where the **clerk** stands: behind the counter, through a window, across a stall. Absolute, not an offset. |
| `purchaseCoords` | Where the **FOR SALE** prompt appears. |

Leave `npc.coords` out and the clerk spawns on the prompt, which is wrong
almost everywhere. `npc.offset` works as a relative alternative.

The FOR SALE point resolves as `purchaseCoords`, then the `playershops` row's
own coordinates, then the prompt. A store with a `shopId` may leave `coords`
out and take its position from that row.

### Selling a storefront

A storefront is for sale when it has `purchasable = true` and either a
`shopId` pointing at a `playershops` row that is unowned or repossessed, or no
row yet and a price. A store with no row has it made when somebody buys it,
and the two stay joined after a restart (renaming the store later breaks that:
give it `key = "<old key>"`, which the server console names). None of the
shipped stores are for sale: which ones to sell, and for how much, is yours to
decide.

`Config.PlayerShops.basePrice` is the least any storefront sells for: one
priced lower, or with no price, sells for the base price (0 = no floor; a shop
a bank bought back keeps the bank's price). Every shop for sale is marked on
the map as `For Sale: <shop> (<price>)` where its prompt is;
`Config.PlayerShops.saleBlips = false` switches the markers off and
`saleBlipSprite` picks their icon.

`purchaseJobs = { "valstables" }` sells it only to characters holding one of
those jobs: the job they wear, or any job on their poggy_multijob list. Anyone
else who tries is told which job they need. Admins are never refused.

`onlyItems = { "oil" }` lets the owner stock and buy nothing but those goods.
`jobLabels = { owner = "Oil Tycoon", manager = "Field Boss", employee = "Roughneck" }` names the three ranks of its `job`.

### Interface skin

`Config.UI.skin` sets the look of the shop, the store manager and the exchange.
`"default"` is the dark theme. `"leather"` is stitched leather and parchment,
like the game's own satchel.

A skin is a stylesheet plus images in `ui/css`: `skin-<name>.css` and
`skin-<name>-*.png`. To make your own, copy `skin-leather.css` under a new
name, change the image names in it, and set `skin` to that name. Every image is
optional; a missing one leaves that piece in plain colour. Image sizes are
listed at the top of `skin-leather.css`.

---

## Optional modules

All three ship switched **on** in `Config.Modules`. Turn off any you do not
want. A module that is off costs nothing: its files return straight away.

### Dynamic pricing

Prices move with supply and demand. Every tracked item has a multiplier.
Players flooding the market push it down; scarcity lets it recover. The quoted
price is the catalog price times that multiplier, held inside a band you set.

You choose which items are tracked, grouped into markets. Each item moves on
its own; `spillover` makes items in one market move together, and is 0 by
default because in a large market it sinks every price. Pelts and fish
ship as examples; ore is there, commented out.

**This changes the economy of your whole server.** Start with one market and
watch it for a week.

An admin can start a boom or a crash with `/pmmarket <market|all|rand|item>
<bull|bear|reset> [min%] [max%]`, for example `/pmmarket pelts bull 10 25`.
Each item moves its own random amount, then drifts back to normal.

Settings: `config/pricing.lua`.

### Commodities exchange

Trading desks where players speculate on those same markets. They hold
positions, not goods: long if they think pelts are cheap, short if they expect
a crash. Positions settle in cash against the live price.

Each desk in `Config.Exchange.desks` has a `coords` for the clerk. Add
`prompt = vector3(...)` when players cannot reach the clerk: the Open Exchange
prompt then appears there instead.

It needs dynamic pricing. Short selling ships **off**, because a short can lose
more than it staked.

Settings: `config/exchange.lua`.

### Ghost buyers

On a quiet server a shop can sit untouched for days. Ghost buyers are unseen
customers who now and then buy a few items: stock goes down, the ledger goes up.

The defaults are stingy on purpose: a few dollars a day. Price caps, stock
minimums and a per-sale ceiling stop anyone farming one absurdly priced item.

They also compare with the NPC stores (1.20.0): as usual up to `fairPricePercent`
(110) of the store price, fewer and fewer above it, nobody from `maxPricePercent`
(150). Goods the stores only buy are measured by that payout plus a quarter. Goods
no store trades in are skipped above `maxPriceNoStore` ($5, 0 = no such limit). Real customers are not affected.

Settings: `config/ghostbuyer.lua`.

---

## Staff, jobs and permissions

**Staff roles.** `Config.Roles` sets what an owner, a manager and an employee
can do in the manager. Admins can do everything in every shop.

**Items that give a job.** `Config.ItemJobs` lists items whose purchase from a
store sets a job, such as a licence. Selling the item back to that store ends
the job if the character is still doing it. Player shops never do this.

**Shop wages.** Set `Config.Wages.enabled = true`. Hired staff clock in at the
shop and are paid from its ledger every `payEveryMinutes` and at clock-out; no
money is created. Each owner sets a person's hourly wage and optional daily
limit in the Employees tab. The daily total is read from the wage rows in
`shop_sales_log` against the database's date, so a restart cannot reset it.
`stayWithin`, `awayGraceMinutes` and `idleMinutes` clock out people who leave
or stand idle, and `keepTaxInLedger` stops wages before the ledger falls below
one tax payment. It also adds the Clerk role (`Config.Roles.clerk`): every
permission off, so a clerk gets a clock card instead of the manager.

### Inspections by the law

Off by default (`Config.Inspection.enabled`). On, a character holding one of
`Config.Inspection.jobs` at `minGrade`, or an admin, sees **Inspect the
books** on a player shop's storefront. It opens that shop's back office to
look at: the stock, the sold items, the ledger balance, every transaction and
the figures. Nothing can be added, priced, paid in or out, hired or changed.

With `removeStock = true` an inspector can take stock and sold items away;
they land in the inspector's own inventory. Each removal is written to the
shop's transactions as **seized**, with the inspector's name, so the owner
can see what was taken and by whom. Every inspection goes to the admin
webhook. Only one person can be in a shop's back office at a time, so an
inspector waits if the owner is in there.

**poggy_markets does not touch anyone's job unless you tell it to.** With
`Config.ShopJobs.enabled = false` (the default), shop access comes only from
ownership and the staff list, and nothing fights another jobs script.

### Shop jobs

Turn on `Config.ShopJobs.enabled` and a shop that has a job gives it to its
owner and everyone the owner hires, so job-locked content elsewhere (crafting
recipes, doors, boss menus) works for shop staff. No admin has to hand out
jobs.

**Only server staff set a shop's job.** No player can, owner included. It
comes from, first match wins:

1. Server staff, saved in the database (`playershops.job`), so it survives
   restarts:
   - **The main way:** `/poggy` → **Poggy Markets** (Player shops tab) or
     **Poggy Multijob** (Shop jobs tab) → **Shop jobs**. One table lists every
     shop (buyable storefronts and player-founded shops) with its owner, job,
     where the job came from and staff count; a shop with staff but no job is
     flagged. Edit the **Shop job** cell and it applies at once: staff get or
     lose the job straight away, no restart. Clearing the cell means no job.
     Needs the hub's edit permission.
   - **Optional, the command** (admins and the server console):
     `/pmshopjob <shopId> <job>` sets it, `none` means no job even if the
     config names one, `reset` goes back to the config, and with no job it
     shows the current one.
2. The store's `job` field in `config/stores.lua`, the file default.

A buyable storefront with no `playershops` row yet (no `shopId`, never sold)
is listed in the panel but uses its `stores.lua` job until it has a row.

The staff tab shows the job to everyone who can open it (owner, managers,
admins) as a locked title: *Shop job: General Store 🔒 Set by staff*, with the
tooltip "Only server staff can change this, in /poggy (Shop jobs) or with
/pmshopjob 7." A shop without
one shows *No shop job — ask server staff to set one.* There is nothing to
click. `/pmshops` lists each shop's job too.

**Grades.** Each role has a job grade:

```lua
Config.ShopJobs.grades = { employee = 1, manager = 2, owner = 3 }
```

The owner gets `grades.owner`, unless the older `ownerGrade` setting holds a
number (it is `false` in a new config and still honoured in an old one).
Promoting or demoting someone in the staff tab moves their grade with them.

**When it happens.**

| Event | Result |
|---|---|
| Hire | Gets the job at their role's grade |
| Promote / demote (staff tab role + Save) | Grade changes |
| Let go | Loses the job |
| Storefront bought | New owner gets it; the previous owner loses it |
| Shop repossessed or deleted | Owner and staff lose it (restored: they get it back) |
| Shop's job changed | Old job taken, new job given |

**With poggy_multijob** (1.7.3 or newer) running, the job is *added to the
character's job list* and their current job is left alone; they switch with
`/multijob`. It works for offline characters too. Without poggy_multijob the
job is set directly with poggy_core (it replaces the current job), online
players only; a firing that happens while someone is offline is applied when
they next load in, moving them to `fallbackJob` if they still wear it.

**poggy_markets only takes away jobs it gave.** Every job it hands out is
recorded in the `poggy_markets_job_grants` table. Someone who already had the
job before being hired keeps it, at their own grade, when they leave. If they
lose it while they still work there, the next check gives it back. Someone
on the staff of two shops with the same job keeps it while either employs
them, at the higher grade.

**It checks itself.** On every start, on `/pmreload`, when poggy_multijob
starts, and for one character whenever they load in, every shop's owner and
staff are compared with what has been given: missing jobs are given, wrong
grades fixed, and jobs of people no longer on the staff taken away. The start
prints one line:

```
[poggy_markets] shop jobs (start, via poggy_multijob): 4 shop(s) with a job, 11 holder(s) checked; 0 given, 1 grade(s) fixed, 2 taken away, 0 waiting, 0 failed
```

Running it again changes nothing. Turning `enabled` off freezes everything as
it is: nothing is given or taken while it is off.

**Access by job.** With `grantAccessByJob`, a character whose job matches the
shop's job gets in without being hired, by grade: `grades.owner` and up as
owner, `grades.manager` as manager, `grades.employee` as employee. Because
only staff set shop jobs, it reaches exactly as far as staff make it: give two
shops the same job and that job's holders (including the other shop's staff)
get into both, owner-grade holders with ledger access. Give each shop its own
job, or set `grantAccessByJob = false`, if that is not what you want.

**Job names** must be real jobs. On RSG and QBR the job has to exist in the
core's shared jobs (an unknown name is refused); on VORP jobs are free text.

---

## Managing shops

**Price help** (`Config.PriceHelp`, 1.19.0). In the manager's **Stock**,
**Buying** and **Storeroom** tabs each price has a line under it: what the NPC
stores ask or pay for that item. Clicking it puts the suggested price in the box.

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | `false` shows no store prices and suggests nothing. |
| `fillIn` | `true` | A price box with no price yet starts with the suggestion. `false`: only the line underneath. |
| `shelfPercent` | `100` | Suggested shelf price, as a percentage of the cheapest NPC store. |
| `abovePayout` | `25` | For goods the stores only buy: this many percent above what they pay. |
| `buyPercent` | `100` | Suggested price to pay customers, as a percentage of what the best store pays. |
| `buyShare` | `50` | For goods the stores only sell: this percentage of what they ask. |

A box starts with the price on the shelf, else what the shop last sold the item
for, else the suggestion. A shelf suggestion is never below what a store pays,
and a buying suggestion never above what a store asks. The figures come from
your catalog, times the treasury index and any rate another script set, without
the ups and downs of dynamic pricing. Left out: storefronts a player owns,
job-locked stores, and hidden or free entries.

**Owners hand shops over.** In the manager's **Settings** tab the owner picks a
player standing near them, types the shop's name to confirm, and the other
player gets an Accept / Decline box. Stock, ledger and staff go with the shop.
A storefront reserved for a job (`purchaseJobs`) only goes to someone holding
that job, and nobody gets more shops than `Config.PlayerShops.maxPerPlayer`.
Settings: `Config.Transfers` (`enabled`, `distance`, `offerSeconds`).

**`/pmadmin` is the shop admin panel** for staff who do not use `/poggy`: every
shop in one table, searched by shop ID, name, owner or job. Pick one to set a
GPS route to it, open its manager, transfer it (search every character,
online or not, by name or id, then type the shop ID to confirm; the job and
shop limits do not apply), repossess or restore it, set its ledger balance
with a reason, remove staff or set its job. The `/poggy` Player shops panel runs the same code, and every
change is logged to the console and the admin webhook with who made it.

## Tax and repossession

Shops pay tax from their ledger on a schedule you set, by the server's clock.
A shop that cannot pay is repossessed: it leaves the map and the owner loses
access.

**Nothing is deleted.** Stock, ledger and staff list all survive, and
`/pmunreposhop` puts it back. A storefront marked `purchasable` goes back up
for sale, and whoever buys it gets the stock, ledger and staff still in it.
With `Config.PlayerShops.tillGoesWithShop = false` the money in the ledger is
cleared instead.
`Config.Tax.enabled = false` switches the whole
thing off.

## Abandoned shops

`Config.Abandoned` (off by default) repossesses shops nobody looks after, the
same way as one that cannot pay its tax. A shop is taken when:

- its owner has not logged in at all, with any character, for `ownerAwayDays`
  (21), stocked or not; or
- its owner still plays, but has not played the character that owns the shop for
  `characterAwayDays` (30); or
- its shelves have been empty for `emptyDays` (14), even if the owner plays every
  day. A shop that still buys from customers, or that another script sells for,
  counts from its last trade. Goods in the storeroom are not on the shelves.

From `warnDays` (7) before an empty shop is taken its owner is told at every
login, and whoever lost a shop is told why the next time. Days empty count from
the first check that sees the shop empty; a new owner, or a restored shop, starts
over. Shops put up against a bank loan and the IDs in `neverTake` are left alone.

Give an owner leave: pick the shop in `/pmadmin` (or `/poggy`, Player shops) and
enter a number of days, 1 to 365, from today. Until then neither rule takes it.
Empty days count again from the end of the leave; an owner who has been away too
long by then loses the shop at the next check. A new number replaces the old one,
**End leave** stops it, and it does not pass to a new owner. Tax is still due.

`/pmabandoned` lists how every owned shop stands and marks the ones that are due.
Run it before switching this on: owners who are already away long enough lose
their shop at the first check, about five minutes after the start.

## Sales tax

`Config.SalesTax` (off by default) keeps back `percent` of every sale at a
player's shop. Customers pay the shelf price; the owner's ledger gets the rest
and their transactions show one "Sales tax" line a day. Parts of a cent carry
over to the next sale. It goes to the treasury when there is one, is on top of
the flat tax, and never repossesses a shop. `ghostSales = false` leaves ghost
buyers' sales untaxed.

---

## The treasury

With Poggy Banking's treasury module running, poggy_markets joins the server's
economy:

- the shop tax is paid to the treasury instead of being deleted;
- every sale and purchase, every ghost sale and each market's average price
  multiplier are reported to it, so it can learn what normal trade looks like;
- the treasury's **price index** scales every config store's prices, buying
  and selling. Player shops set their own prices and are never touched.

Without a treasury nothing changes: the index is 1.0 and the reports go
nowhere.

---

## Exports

Available while dynamic pricing is on.

```lua
-- Server
exports.poggy_markets:GetPrice(itemName, basePrice, "sell")  -- live price, or nil
exports.poggy_markets:GetMarket("pelts")                     -- every item in a market
exports.poggy_markets:IsTracked(itemName)                    -- boolean

-- Always available: repossess a player shop (true) or give it back (false)
exports.poggy_markets:SetShopRepossessed(shopId, true)       -- true, or false and why

-- For a bank that buys shops back (Poggy Banking does)
exports.poggy_markets:OwnedShops(charId)                     -- { { id, name, repo } }
exports.poggy_markets:ShopFacts(shopId, { windowDays = 30 }) -- price paid, days owned, sales, stock, ledger
exports.poggy_markets:SellShopToBank(shopId, charId, price)  -- true, or false and why

-- After another script changed a shop's row in the database itself
exports.poggy_markets:ReloadShop(shopId)                     -- reads the row again, tells every player

-- A discount from another script at the NPC stores (a coupon, a perk)
exports.poggy_markets:RegisterDiscount(id, quote, redeem, opts)
--   quote(src, item)  -> nil, or { percent = 50, label = "Coupon", units = 1, token = anything }
--   redeem(src, item, token, saved)  -- once, after a purchase that used it
--   opts = { shops = true }  -- also ask when a player buys a shop that is for sale; item.type is "shop" (1.12.0)
```


```lua
-- Nudge what NPC stores charge and pay, by catalog list (1.15.0). 1.0 = normal.
exports.poggy_markets:SetPriceRates({ sell = { GeneralStore = 1.02 }, buy = { Blacksmith = 0.98 } })
exports.poggy_markets:GetResaleLoops()  -- items one NPC store sells for less than another pays
exports.poggy_markets:GetPriceLists()   -- { [list] = { sell = how many items, buy = how many } }
-- Every item's price at the NPC stores right now (1.18.0): the least one asks, the most one pays.
exports.poggy_markets:GetStorePrices()  -- { [item] = { label, type, sell = 2.80, buy = 1.10 } }
-- What a player's shop might ask and pay for an item (1.19.0), by Config.PriceHelp.
exports.poggy_markets:GetSuggestedPrice(item)  -- { sell, buy, ask, pay }, or nil when no store trades in it

-- Run what is sold inside a player's shop, while poggy_markets keeps the shop:
-- its sale, job, staff, till and taxes (1.16.0). The storefront is an entry in
-- config/stores.lua with a `key`, `purchasable = true`, and nothing to buy or sell.
exports.poggy_markets:GetStoreShop("my_tailor")      -- { id, name, ownerId, tax = 5 }, or nil when nobody owns it
exports.poggy_markets:MoveStoreShop("my_tailor", vector3(x, y, z))   -- the owned shop stands there from now on
exports.poggy_markets:TakeFromStorage(shopId, "cloth", 5)            -- all of them or none: true, or false and why
exports.poggy_markets:GetShopAccess(src, shopId)     -- { role, admin, can = { setPrices = true, ... } }, or nil
exports.poggy_markets:RecordShopSale(shopId, { src = src, item = "outfit", label = "Sunday Best", total = 12.50 })
--   true, or false and why. Call it after the customer paid and has the goods: it charges nobody.
--   (1.17.0) cost = 2.10 : what the goods cost the shop; taken from the till with the sale, never more than it brings in.
exports.poggy_markets:RecordShopIncome(shopId, { item = "commission", label = "Commission", total = 2.50 })
exports.poggy_markets:PayStaff(shopId, src, 1.25, "Raw oil")   -- pays a hired worker from the till; answers what they got
exports.poggy_markets:TakeFromTill(shopId, 5.00, "A fine")     -- takes a bill or a fine out of the till; answers what it took, one tax payment stays
exports.poggy_markets:GiveStoreShop(storeKey, src, paid)       -- a new owner without a purchase; answers the shop id, or false and why
exports.poggy_markets:HoldStoreSale(storeKey, true)            -- (1.22.0) not for sale at the counter while your script sells it; false lets go
exports.poggy_markets:ReleaseStoreShop(storeKey, ownerCharId)  -- (1.22.0) takes the shop from its owner and empties it; answers { charId, identifier, paid, ledger, goods }, or false and why. Give the money and goods back yourself
--   (1.17.0) income that is not a purchase: taxed like a sale, one line a day in the books. true and the tax, or false and why.
exports.poggy_markets:KeepFrontForStaff({ "my_tailor" })   -- (1.17.0) customers get no prompt at these shops' fronts once owned
exports.poggy_markets:ShopTest("begin", src, "my_tailor")  -- (1.17.0) an admin may now buy it as a test; { price, name }, or false and why
exports.poggy_markets:ShopTest("look", src, "my_tailor")   --   how it stands; ShopTest("finish", ...) puts it back as it was

-- Every finished trade, on the server (1.15.0)
AddEventHandler("poggy_markets:trade", function(t)
    -- t.kind: store_sale | store_buy (NPC stores), shop_sale | shop_buy (player shops)
    -- t.src, t.charId, t.item, t.label, t.qty, t.unitPrice, t.total, t.place, t.list, t.store, t.shopId, t.tax, t.cost
end)
```

`SetPriceRates` replaces the calling script's earlier rates, moves the shown and
the charged price together, and is undone when that script stops. A rate on what
stores pay is held back wherever it would let players buy an item at one counter
and sell it at another for more. Player shops keep their owners' prices.

A discount shows on the storefront as the old price struck through, the new
price and its label, and the counter charges it on the first `units` units.
The best one wins when several scripts offer one. Player shops never take
discounts: their prices are their owners' money.

With `{ shops = true }` the same discount can come off the price of a shop that
is for sale. `quote` then also gets `item.type == "shop"`, with the shop's name
and full price. The buyer pays the lower price and is told what they saved; the
prompt and the map marker keep showing the full price, because everyone sees
those. Scripts that do not ask for shops are never asked about them.

`ShopFacts` reads sales only from the day the present owner got the shop and
leaves out what the owner and staff bought. Stock is valued at the best price
a store in your catalog buys the item for, or half the lowest price one sells
it for; an item no store trades is worth nothing.

`SellShopToBank` pays nobody: the caller does. A storefront from
`config/stores.lua` goes back on sale at `price` (its config price when 0)
with its shelf stock kept; sold items, staff and ledger are cleared. A shop
founded with a deed is kept the same way and is for sale where it stands, so
it must be given a `price`.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| A store shows no items | Run `/pmdiag`. The store type's list name must match a catalog list, and the item names must exist on your server. |
| "Item not available on this server" | The item name is not in your framework's item list. Fix it in the catalog. |
| Nobody can found a shop | The deed item is missing from your item list (the console says so), or `Config.PlayerShops.enabled` is off. |
| The FOR SALE prompt never appears | The store needs `purchasable = true`. With a `shopId`, its `playershops` row must be unowned or repossessed (`/pmadmin` shows the owner). Without a row it needs a `price` or a base price. The prompt is at `purchaseCoords`, then the row's coordinates, then the counter: the For Sale marker on the map shows where. |
| The clerk stands on the prompt | Give the store an `npc.coords` behind the counter. |
| A clerk model is wrong | A missing model is replaced by `Config.fallbackClerkModel` and reported once in the client console. |
| The exchange is empty | `Config.Exchange.tradableMarkets` must name markets in `Config.Pricing.markets`, and those markets must match catalog items. `/pmdiag` shows both. |
| A config change did nothing | Restart `poggy_markets`. `/pmreload` reloads shops, not config files. |

---

## Notes on behaviour

- **The server owns every price.** A price from the client is never charged; it
  only shows that the displayed price went stale.
- **Capacity is checked before money.** A full satchel is not a paid mistake.
- **Ledgers are debited before payouts.** A duplicated event cannot withdraw
  the same balance twice.
- **Roles are re-checked on every privileged action.** What the interface
  believes about a player's role is never trusted.
- **Owners cannot trade with their own shops.** It would move money in a circle
  and spoil the analytics.
- **Webhook URLs must be Discord.** Otherwise the field could make your server
  post to any host.
- **A missing item is skipped, not fatal.** It is reported at start and ignored
  at trade time.
- **A missing clerk model is skipped, not fatal.** It is reported once and
  replaced with a generic clerk.

---

## Changelog

- **1.6.1** — The manager's ledger shows money in as well as money out: every entry is signed and coloured, and ghost sales count as income (on the dashboard, in revenue, the chart and the best sellers). The ledger filter gains Ghost Sales and Tax, and its date range now works.
- **1.6.0** — Shop owners can hand their shop to a player standing near them from the manager's Settings tab; the other player has to accept, and a storefront reserved for a job only goes to someone with that job (`Config.Transfers`). New `/pmadmin` panel for admins who do not use `/poggy`: every shop in a searchable table, with route, open manager, transfer to any character (searched by name or id, online or not), repossess / restore, the ledger balance edited in place with a reason, staff removal and shop job. Opens for `Config.Admin.groups` or the ACE `poggy_markets.admin`. The `/poggy` Player shops panel now uses the same code, and a new owner who was on the shop's staff is taken off it.
- **1.5.0** — A storefront can be reserved for the holders of certain jobs: `purchaseJobs = { "valstables" }` in `config/stores.lua` (**Buyers' jobs** in `/poggy`). The job the buyer is wearing counts, and with poggy_multijob so does every job on their list, so a stable owner does not have to switch jobs to buy the stable. Anyone else is told which job they need and nothing is charged. Admins are never refused. Left out, a storefront sells to anyone, as before. Two fixes to the shop prompt: when two shops are within reach, the nearest one owns the prompt (before, one keypress opened both), and a storefront with nothing to trade shows only its FOR SALE prompt instead of an "open" prompt that led to an empty shop. A player shop's blip sprite may also be a hash written as a number (`playershops.blipsprite = "623069873"`), for sprites that have no known name.
- **1.4.1** — A refused visit no longer traps the player. Pressing the prompt at a shop someone else is managing (or one the job lock keeps you out of) left you frozen with a cursor and no panel to close: the client had taken focus before the server answered, and the refusal only sent a notification. Every refusal now releases the player, and the client lets go by itself if no panel arrives within eight seconds.
- **1.4.0** — Shop jobs (`Config.ShopJobs`, off by default). A shop with a job gives it to its owner and staff at the grade for their role (`grades = { employee = 1, manager = 2, owner = 3 }`) and takes it back when they are let go or the shop is sold, repossessed or deleted; promotions and demotions move the grade. With poggy_multijob 1.7.3 running the job is added to the character's job list (online or offline) instead of replacing their current job. Only server staff set a shop's job, saved in the database: the new **Shop jobs** panel in `/poggy` (on the Poggy Markets and Poggy Multijob pages, applies at once, exported as `HubPanel`), the optional `/pmshopjob <shopId> <job|none|reset>` (admins and console), or the store's `job` in `config/stores.lua`; the staff tab shows it to everyone as a locked title. Grants are recorded in the new `poggy_markets_job_grants` table, only jobs poggy_markets gave are ever taken, and every start and every character load checks and repairs them (one summary line in the console). Access by job now uses the configured grades. Three more `/poggy` data panels: **Player shops** (owner, stock, ledger, staff, repossession; transfer, repossess/restore, ledger adjustment, staff removal, shelf prices), **Market prices** (nudge or reset a live price, price history) and **Exchange accounts** (balance correction, close a position). The staff tab keeps RSG/QBR character ids as text, so hiring, role changes and letting go work there.
- **1.3.1** — Ready for the Poggy Hub: every setting, store, catalog list and message can be edited in game with `/poggy` (poggy_core 0.18.0), with help pages for adding stores, the catalog and the economy modules. Store types name their blip (`blipSprite = "shop"`) instead of pointing at `Config.BlipSprites.shop`; a sprite hash still works. The config files and `/pmhere` now write `vector3(...)`. No change in game.
- **1.3.0** — Interface skins. `Config.UI.skin = "leather"` restyles the shop, store manager, exchange and naming prompt: a stitched leather frame and header flap, satchel-style item slots with the stock count in the corner, parchment tooltips and a pocket of coins and letters under the shop. `"default"` (the shipped setting) looks exactly as before. A server can add its own skin as `ui/css/skin-<name>.css` without touching any code. The Max button now offers what you can actually buy: the store's stock, capped by how many more you can carry, as poggy_core reports it for your framework (VORP's item limit, RSG's and QBR's weight and slots). It used to offer 999 at every unlimited store. Needs poggy_core 0.16.0.
- **1.2.2** — Buying a weapon on RSG works: poggy_core's RSG adapter now maps the catalog's `WEAPON_...` names to rsg-core's lower-case weapon items (needs poggy_core 0.14.0). When a hand-over is refused the console names the item and the reason, and the player is told "not available on this server" for an item the framework does not know, instead of a vague "could not be completed". The start-up item check now covers weapons on frameworks that list them as items (RSG), and shelving a gun from your loadout matches its name regardless of case.
- **1.2.1** — Runs on frameworks without an `items` table (RSG): the shop deed row in `sql/install.sql` moved to the end of the file and is skipped there instead of stopping the install (which left `poggy_markets_prices` and the other tables uncreated); the start-up check now also names the deed item when your framework's item list lacks it.
