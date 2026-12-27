# Prices and collector's pieces

For server owners. Everything here is on the tabs of this page and in `config.lua`.

## What an item is worth

- **With Poggy Markets** (1.18.0 or newer): the lowest price it has in your stores right now.
- **Everything else**: the `worth` on its own line under **Goods**. Items of other scripts, such as furniture from a
  housing script, always need a line there.

The shop takes only what has a line under **Goods**. One line can stand for many items: `jewelry_*`.

## What the shop pays

A share of the worth, by kind. Three things can lower it:

- `most` on the item's line. Weapons use it to stay below what a fence pays.
- What a store pays for it outright: never more than 80% of that.
- The price in the stores: always less, so nobody can buy something at a store and pawn it for more.

## Collector's pieces

Add a line under **Collectors** with the item, its price when new, and the day it stopped being sold. From that day:

| | With the usual settings, for a piece that cost $100 |
|---|---|
| First day | The shop pays $110 |
| Every 7 days | $5 more |
| Each one pawned | 3% less |
| Never less, never more | $100 and $500 |
| Buying one | 50% on top of what the shop pays |

**Take the item out of your stores too.** While a Poggy Markets store sells it, the shop treats it like anything else and
the server console says so. Otherwise players could buy it there and pawn it here for more.
