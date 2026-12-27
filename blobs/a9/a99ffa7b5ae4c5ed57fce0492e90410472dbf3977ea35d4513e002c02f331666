# Poggy Pawn Shop

A pawnbroker who pays quick money for jewelry, watches, gems, gold, silver, weapons, tools and more. Players have some
real days to buy their things back. What nobody comes back for is put up for sale.

## Needs

- `poggy_core` 0.34.0 or newer
- `oxmysql`
- Poggy Markets 1.18.0 or newer, if prices should follow your stores. The shop also works without it.

## Install

1. Put `poggy_pawnshop` in your resources folder.
2. Add `ensure poggy_pawnshop` to server.cfg, after `poggy_core` and `poggy_markets`.

The database tables are made on the first start. There is no item to add.

## Prices

| | How it is worked out |
|---|---|
| What an item is worth | The lowest price in Poggy Markets' stores right now, else `worth` on its line in `Config.Goods` |
| What the shop pays | That, times the share of its kind (`Config.Pays`). Never more than `most` on its line, never more than 80% of what a store pays for it outright, and always below the store price |
| Buying back | What the player was paid plus `Config.Fee` (10%), within `Config.Days` (7 real days) |
| Off the shelf | What the shop paid plus 50%, between 50% and 85% of what it is worth |

`Config.Prices = "list"` leaves Poggy Markets out of it.

The shop only finds Poggy Markets by itself. **Items of any other script**, such as furniture, get a line in
`Config.Goods`, with a name (`*` stands for anything), a kind and a `worth`.

Weapons have a `most` that keeps them below what a fence usually pays. If your fence pays less, lower it.

## Collector's pieces

Things you stopped selling. Add them to `Config.Collectors`:

```lua
{ item = "pocket_watch_special", label = "Special Edition Pocket Watch", price = 100, from = "2027-01-01" },
```

From that day the shop pays 110% of the price when new, 5% of that price more every week, and 3% less after each one it
takes in. It never pays less than the price when new, nor more than five times that. Buying one costs 50% on top, also for the player who
pawned it. All of that is in `Config.Collector`, and any of it can be set on one piece's own line (`grows = 10`).

Take the item out of your stores as well. While a Poggy Markets store sells it, it is not a collector's piece and the
server console says so. Time the server was off counts too.

## More shops

Each line in `Config.Shops` needs an `id`, a `label`, `man` (where he stands and faces) and `prompt` (where players
stand). Do not change an `id` later: pledges are kept under it.

## For other scripts

A server event for every finished trade:

```lua
AddEventHandler("poggy_pawnshop:trade", function(t)
    -- t.kind: "pawn", "back" (bought back) or "buy" (off the shelf)
    -- t.src, t.charId, t.shop, t.item, t.label, t.qty, t.total
end)
```

## Good to know

- Weapons come back with their serial number, name, description and customization. Ammunition is not kept with them.
- If something fails half way, goods or money go back. When goods cannot be given back because the bags are full, they
  wait under **Buy back** and cost nothing.
- Goods nobody buys leave the shelf after 30 days (`Config.Shelf.Days`). Collector's pieces stay.
