# Managing shops and owners

Shops change hands in three ways: an owner hands theirs over, an admin moves
it with `/pmadmin`, or an admin moves it here in **Player shops**. All three
keep the shop's stock, ledger and staff.

## Pricing goods

In the manager's **Stock** tab, your bag is on the right and the shelf on the
left. Under each price stands what the town's stores ask or pay for the same
goods.

- A price box starts with the price already on the shelf, else what the shop
  last sold the item for, else the suggested price. A suggestion has a dashed
  edge until you change it or use it.
- Click the line under a price to put the suggested price in the box.
- A yellow line is a warning: customers could buy it from you and sell it to a
  store for more, or you would pay more than a store asks.
- Nothing is changed by itself. **Save** appears on a row once its price is
  different, and **Save all prices** once several are.

The suggestion is the cheapest store's price. For goods the stores only buy,
it is what they pay plus a quarter. Change that, stop the boxes from starting
filled in, or switch it off under **Price help** (Player shops tab). The
figures are the stores' normal prices, without the ups and downs of dynamic
pricing. Storefronts a player owns and stores only some jobs may use are left
out.

## The storeroom

What customers sell to the shop lands in the **Storeroom**. **Shelve** puts it
on the shelf at the price beside it, **Take** puts it in your bag. Goods you do
not want to sell yet can be kept there. The shelf and the storeroom share the
shop's slots.

## Owners handing a shop over

In the shop's manager, **Settings** tab, the owner sees **Hand Over Shop**.

1. **Find players nearby** lists everyone standing close by.
2. Pick one. Anyone greyed out cannot take it, and the list says why.
3. Type the shop's name to confirm, then **Offer shop**.
4. The other player gets an **Accept / Decline** box. Nothing changes until
   they accept.

Who can receive a shop:

- They must be standing near the owner (**Handover distance**).
- They cannot already own as many shops as **Shops per character** allows.
- A storefront reserved for a job (its **Buyers' jobs**) only goes to
  someone holding that job.

Turn **Owners can hand shops over** off (Player shops tab) and only admins
can move shops.

## The shop admin panel (/pmadmin)

For staff who do not use `/poggy`. Anyone in **Admin groups** can open it,
and so can anyone granted the **Admin ACE** in `server.cfg`:

```
add_ace group.moderator poggy_markets.admin allow
```

The table lists every shop. Search by shop ID, name, owner or job, or filter
to owned, no-owner or repossessed shops. Click a shop to:

| Action | What it does |
|---|---|
| **Route to shop** | Sets a GPS route to it. |
| **Open manager** | Opens its manager as the owner would see it. |
| **Transfer** | Search every character, online or not, by name or character id, pick one, and type the shop ID to confirm. The job and shop limits do not apply here. |
| **Repossess / Restore** | Hides the shop from its owner and staff, or brings it back. Nothing is deleted. A purchasable storefront goes back up for sale, with its stock and staff, and its ledger unless **Buyer gets the till** is off. Repossess asks for a second click. |
| **Ledger** | Shows the balance. Change it and say why; the difference shows in the shop's ledger as an admin adjustment. |
| **Shop job** | The job the owner and staff are given. Empty = none, `reset` = the job in config. |
| **Staff** | Removes someone from the shop's staff. |

Every change is written to the server console and the admin webhook with
who made it.

## Abandoned shops

**Player shops** -> **Abandoned shops**. Off until you switch it on.

A shop is repossessed by itself when its owner has not logged in with any
character for 21 days, when they still play but not on the character that owns
it for 30 days, or when its shelves have been empty for 14 days even though the owner still plays.
Nothing is deleted: restore it from `/pmadmin` and its days start over. A
purchasable storefront goes back up for sale.

- Run `/pmabandoned` first. It lists every owned shop in the server console and
  marks the ones that would go.
- Owners of an empty shop are warned at login during the last 7 days.
- **Never take these shops** keeps chosen shops out of it.
- A shop put up against a bank loan is left to the bank.

### An owner who goes away for a while

Give an owner leave: pick the shop in `/pmadmin` (or `/poggy`, Player shops) and
enter a number of days, 1 to 365, from today. Until then neither rule takes it.
Empty days count again from the end of the leave; an owner who has been away too
long by then loses the shop at the next check. A new number replaces the old one,
**End leave** stops it, and it does not pass to a new owner. Tax is still due.

## Shop wages

Turn on **Shop wages on** (Player shops tab). Hired staff can then clock in
at the shop and are paid from that shop's ledger. No money is created.

In the manager's **Employees** tab, the owner fills in **Per hour** and, if
they want a limit, **Max/day**, then presses **Save**. Someone with no wage
cannot clock in.

- **Staff with a back office** clock in from the strip at the top of the
  manager.
- **Clerks** have no back office. Pressing the shop's key gives them a small
  card to clock in or out, or to browse the shop as a customer.
- **Owners are not paid**, and neither is anyone who reaches a shop only
  through their job.

Pay arrives every **Pay every** minutes and when someone clocks out. It shows
in the ledger as **Wages**.

The daily limit is per person, per shop. It comes from the wages recorded
today by the database's clock, so a server restart does not reset it.

Someone is clocked out when they reach their limit, stay too far from the
shop, stop moving past the **Idle limit**, are let go, or the shop cannot pay.
With **Keep tax money in the ledger** on, wages stop before the ledger falls
below one tax payment.

Logging out or a server restart ends the shift. Only the unpaid part of the
current pay period is lost.

## Inspections by the law

Off until you switch on **Shops → Inspections by the law**. Then the jobs you
name there, and admins, see **Inspect the books** on a player shop's
storefront. It opens the back office to look at: stock, sold items, the
ledger balance and every transaction. An inspector cannot add stock, set a
price, move money, hire or change anything.

With **Inspectors can take stock** on, they can take stock and sold items
away as evidence. It goes into their own inventory, and the shop's
transactions show it as **seized** with their name. Every inspection is sent
to the admin webhook.
