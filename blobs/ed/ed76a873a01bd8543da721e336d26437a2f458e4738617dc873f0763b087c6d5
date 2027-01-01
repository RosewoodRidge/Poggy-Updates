# Poggy Crafting

A crafting system for RedM, built on [poggy_core](https://github.com/RosewoodRidge/-Poggy-Scripts-).
Benches, campfires and world props open a recipe browser that shows the whole
tree behind an item: what it takes, what makes those, what they are used in,
and where in the world each ingredient comes from.

Runs on **VORP**, **RSG** and **QBR**. Every framework call goes through
poggy_core, so there is one copy of this script and it does not care which one
you run.

---

## What it does

**A recipe browser, not a list.** Categories down the side, a search that
matches recipe names, ingredients and rewards, and two filters: *materials
only* (what you can make right now) and *only accessible* (hide what your job
cannot touch). A recipe you have not unlocked still appears, greyed out under
**Requires Access**, so people can see what a job would open up.

**Recipe chains.** Open a recipe and the browser draws the tree beneath it:
each ingredient, whether it can itself be crafted, and how far you are from
having enough. **Used In** shows the other way: what this item feeds into.

**Where do I get this?** Hover any ingredient and a card says how it is
obtained, from `config/item_sources.lua`. Fill that in once and your Discord
stops getting asked where sulfur comes from.

**A shopping list and a gathering tracker.** Add a recipe's ingredients to a
per-character list. Tick one off, or pin the list to a small draggable window
that stays on screen while you collect them. The counts fill in as items land
in your inventory.

**Skillchecks, optionally.** A recipe can ask for timed rounds instead of a
progress bar (needs [poggy_skillcheck](https://rosewoodridge.xyz/store/poggy-skillcheck), free).
Pass them all for the full reward, pass some for a share, hit the clean band
for a bonus. A recipe can be dangerous: miss a round on dynamite and it goes off
in your hands; miss one on a moonshine run and you catch fire.

**Craft what you were never taught.** A recipe locked to a job can stay open to
everyone through `jobSkillcheck`. The tradesman crafts it straight away; anyone
else has to earn it on a much harder skillcheck.

**Alternative ingredients.** One slot can accept a list of items ("any fish",
"any pelt"), and `AltRewards` pays out by which one was actually used.

**Currency recipes.** A recipe can charge money, pay money, or both, in cash,
gold or role tokens.

**A placeable campfire.** The `campfire` item builds a campfire in front of the
player. `/extinguish` puts it out.

**A still.** Spirits are not made at a bench. Walk up to any copper still in the
world and a station of its own opens: your own cellar at that still, the still's
recipes, and up to three runs that carry on while you are away and across a
restart. Work a run by hand and it goes faster and gives more. See
**[The still](#the-still)**.

---

## Requirements

| | |
|---|---|
| **poggy_core** | 0.31.1 or newer. Install it first. (0.18.0 or newer adds the in-game settings editor; 0.27.0 or newer shows the screens; 0.31.1 is what the still needs.) |
| **Framework** | VORP, RSG or QBR. |
| **oxmysql** | For the shopping list and the still's orders. |
| **poggy_skillcheck** | Optional, free. Only needed if your recipes use `skillcheck` or `jobSkillcheck`. |

No progress bar resource. No `uiprompt`. No menu resource. The script draws its
own.

---

## Install

1. Put `poggy_crafting` in your resources folder.
2. Add `ensure poggy_crafting` to `server.cfg`, **after** `poggy_core`.
3. Copy `docs/item_images/campfire.png` into your inventory's item image folder
   (`vorp_inventory/html/img/items/`, or your framework's equivalent).

There is no SQL to import. poggy_core creates the tables the first time the
script starts, and on VORP it adds the campfire item too. On RSG and QBR, whose
items live in a Lua file rather than the database, add a `campfire` item there
yourself (or set `Config.CampfireItem = false`). To manage the database yourself, set
`PoggyCoreConfig.Sql.AutoInstall = false` in poggy_core's config and import
`sql/install.sql`.

Then write your recipes. The thirteen that ship are examples, each showing one
feature with stock item names. They are meant to be deleted.

---

## Commands

| Command | Who | What it does |
|---|---|---|
| `/craft` | Everyone | Opens the browser anywhere. Recipes that need a bench or prop are still out of reach. |
| `/gt` | Everyone | Lends the mouse to the gathering tracker so you can drag it somewhere else. |
| `/gthide` | Everyone | Hides or shows the tracker. |
| `/extinguish` | Everyone | Puts out the campfire you placed. |
| `/campfire` | Staff | Places a campfire without the item. **Off by default**; for testing. Admins only. |
| `poggycrafting_icons` | Server console | Runs the hidden-recipe check again and prints the result. |

Every command name is set in `Config.Commands`. Set one to `false` to remove it.

---

## Configuration

**Every setting can be changed in game.** Type `/poggy`, open
**Poggy Crafting**, change what you need, save, and restart the script. The
editor needs poggy_core 0.18.0 or newer. You can still edit the files by hand.

| File | What is in it |
|---|---|
| `config/config.lua` | Benches, world props, campfires, timing, categories, animations, skillcheck difficulty, the progress bar. |
| `config/recipes.lua` | `Config.Crafting`: every recipe, with the full field reference at the top. |
| `config/still.lua` | `Config.Still`: the still — which recipes are made there, which models count, fixed stills, the cellar, the work and the purity bonus. |
| `config/item_sources.lua` | The "where do I get this?" tooltip. |
| `translations.lua` | Every string a player can see, including the browser and the still. |

All five are readable, and the updater merges them forward: your values survive
an update and new settings appear alongside them.

### Highlights

| Setting | Default | What it does |
|---|---|---|
| `Config.CraftTime` | `5000` | How long a craft takes, in milliseconds. A recipe can override it. |
| `Config.CraftingPropsEnabled` | `true` | Craft at world campfires and ovens. Off if you only use benches. |
| `Config.CampfireItem` | `'campfire'` | The item that places a campfire. `false` for none. |
| `Config.Still.Enabled` | `true` | The still. Off, and spirits go back on the benches as before. |
| `Config.ShoppingList.enabled` | `true` | The shopping list and gathering tracker. |
| `Config.Skillcheck.enabled` | `true` | `false` turns every skillcheck into a progress bar. |
| `Config.Webhook` | `''` | Discord webhook for a log of every craft. Blank = no log. |
| `Config.HideRecipesWithoutIcons` | `false` | Hide recipes whose items have no icon, so the browser never shows placeholders. See below. |

### Hiding recipes with no item icon

An item with no icon draws a placeholder in the browser. Turn on
`Config.HideRecipesWithoutIcons` and the server checks every item each recipe
uses, once when it starts, and hides the recipes it cannot draw. They cannot be
crafted either, even by name.

- With `Config.HideBrokenChains` (on by default) it then hides recipes that can no
  longer be made: every recipe for one of their ingredients is hidden. Raw
  materials (anything no recipe makes) never cause this.
- **`/poggy` shows why.** Open Poggy Crafting's recipes: each hidden recipe is
  marked with the reason and the exact icon file to add.
- Poggy Core finds the icons for your framework (VORP, RSG or QBR). If yours live
  in another resource, set `Config.IconResource` and `Config.IconPath`.
- Add the missing icon and restart the server, and the recipe comes back.

### Where people craft

Three things can open the browser, and a recipe can require any of them:

- **Benches** in `Config.Locations`: a fixed point with a name, an optional
  blip, an optional job lock, and optionally only certain categories.
- **World props** in `Config.CraftingProps`: every campfire, oven and forge the
  game already places. Walk up to one and the prompt appears.
- **A placed campfire**: the `campfire` item, used from the inventory.

`Config.CraftingPropsEnabled = false` turns the prop scan off. It is the most
expensive thing this script does.

### Recipe fields

Documented in full at the top of `config/recipes.lua`. The short version:
`Items` in, `Reward` out, `Job` and `Location` decide who and where, `Category`
decides where it appears, and the skillcheck fields decide how hard it is.

The hub's Help tab has step-by-step guides: writing a recipe, adding a bench,
and skillcheck recipes.

---

## The still

Spirits are made at a still, not at a bench. Everything about it is in
`config/still.lua` (`Config.Still`), and in `/poggy` → **Poggy Crafting** →
**Still**. `Config.Still.Enabled = false` turns the whole thing off and puts
those recipes back on the benches, exactly as in 2.1.0.

### Where it works

- **Any copper still in the world.** Every model in `Config.Still.Models` counts,
  wherever it stands, when the game reports it as an object. A moonshine shack
  works without being listed anywhere. Most custom maps place their stills as
  fixed scenery, which the game does not report: list those under `Places`. `AnyWorldStill = false`
  if you only want the stills you list yourself.
- **Fixed stills** in `Config.Still.Places`: an `id`, a `label` for the prompt,
  and the position. Use one for a still that is part of a building, or one the
  game does not report as an object. **The `id` is where that still's cellars and
  orders are kept: never change it and never use it twice.** A still in the world
  within a few metres of a place is that place. One ships as an example, the
  `Moonshine Still` in Lemoyne.
- `Radius` (2.2 m, measured flat, up to 3 m of height difference) is how close a
  player must stand. `Scan` (3000 ms) is how often the game is looked through for
  stills near a player.
- `Set` (a trial, off by default) shows a real room behind the screen instead of
  the drawn still: a fixed camera, a copy of the player working at the fire, and a
  firelight that follows the heat. If the room has not loaded within `LoadMs`,
  the drawing is shown as before.
- `Blip` puts a map marker on every fixed still. Off by default; stills in the
  world never get one. `Blip.Jobs = { 'distiller' }` shows the markers only to
  characters with one of those jobs; empty, everyone sees them.

### How a run goes

1. Walk up, press the prompt, and the still's screen opens: **the cellar** on the
   left, **the recipe book** on the right, the still itself in the middle and
   **orders** below.
2. The cellar is your own store at that still — one per character per still.
   **Stock the cellar** moves every ingredient the still's recipes use out of your
   bags in one go. `Slots` and `MaxWeight` say how much it holds.
3. Pick a recipe and how many batches (up to `MaxBatches`). The ingredients leave
   the cellar there and then; an order that has not started yet can be cancelled
   for them back. Up to `MaxOrders` orders wait in line and run one after another,
   **while you are away and across a restart**. What they make lands in the cellar
   (and waits there if the cellar is full). A recipe with no craft time of its own
   runs for `Seconds` a batch.
4. Working a run by hand is optional and is what the station is for:
   - **The fire.** One key stokes it; it cools on its own. Hold it inside the
     green band and the run goes `Work.MaxSpeed` times as fast (1.75 by default).
     Below the band it runs at normal speed. Above it the pot **scorches**: normal
     speed, smoke, and it costs purity. The fire waits `Work.Grace` seconds on the
     lower mark before the first stoke, and the run gets harder as it goes on: it
     cools faster, the band narrows, and a gust of wind can knock the fire.
   - **The cut.** Every run gives the first runnings, then the heart of the run,
     then the last runnings, and one key swings the spout between the slop pail
     and the keeping jug. Only the look of the drip says which part is running —
     the screen never shows where one ends and the next begins, and each order's
     boundaries are picked at random inside `Work.Heads` and `Work.Tails`.
   - **Purity** is the share of the whole order that was worked well: fire in the
     band and the spout in the right place. Time away counts against it, so
     walking off never earns a bonus. From `Purity.From` up to `Purity.Full` the
     bonus grows to `Purity.MostExtra` of the order — half as much again by
     default, in whole items, shown on the order card. Each second of scorching
     costs `Purity.Scorch` of good time, and each second of first or last runnings
     that goes into the jug costs `Purity.BadCut`.
   - A recipe locked to a job can still be run by anyone when it also has a
     `jobSkillcheck`: a player without the trade works it with the band
     `Work.Stranger` narrower at each end. A job recipe with no `jobSkillcheck`
     is shown, greyed out, to everyone else.
   - `Work.Enabled = false` leaves every order running at normal speed, with no
     fire, no spout and no bonus. `Purity.Enabled = false` keeps the work and
     drops the bonus.

### Still recipes leave the bench

A recipe whose `Category` is in `Config.Still.Categories` (`moonshine` and
`distillery` by default) can only be made at a still. The recipe browser shows it
greyed out as **Made at a still**, and the server refuses it at a bench, a prop or
a campfire even by name. Put a category in or out of that list and the recipes in
it move with it. A recipe that pays out money or makes a weapon is better left at
the bench.

### Sounds

The still has its own sounds: the fire following the heat, a tick for each drop at
the spout, a clunk when the spout swings, a hiss when the pot scorches, items
moving, and an order finishing. `Sound.Enabled = false` silences them, and `Sound.Volume`
(0 to 1) sets how loud they are.

---

## Permissions

No ACEs. The one staff command is `/campfire` (off by default), which only
admins can use. Everything else is decided by jobs and places:

| Field | Where | Effect |
|---|---|---|
| `Job` | a category | Only these jobs can craft in it. |
| `Job` | a recipe | Only these jobs can craft it, unless it has a `jobSkillcheck`. |
| `Job` | a bench | Only these jobs can use the bench. |
| `Config.CampfireJobLock` | all props and campfires | Only these jobs can craft at them. |
| `Location` | a category or recipe | Only at these benches or props. |
| `Job` | a still recipe | Only these jobs, unless the recipe also has a `jobSkillcheck`: then anyone may run it at a still, with a narrower green band. |

`0` means anyone, or anywhere. Otherwise, give a list: `{ 'blacksmith' }`.

The server checks these itself on every craft, not just the menu: the recipe
and category jobs, that the player is really at the bench they crafted at, that
the bench's job lock and categories allow it, and `Config.CampfireJobLock` at
props and campfires. (The server cannot see world props, so it cannot check
that a player is standing at one.)

---

## Troubleshooting

| Problem | What to check |
|---|---|
| "That recipe needs poggy_skillcheck" | Start poggy_skillcheck, or set `Config.Skillcheck.enabled = false`. |
| No prompt at a campfire | `Config.CraftingPropsEnabled` is on, the prop is in `Config.CraftingProps`, and `Config.CampfireJobLock` allows your job. |
| A recipe is greyed out | The badge says why: **Requires:** a job, or **Craft at:** the places where it works. `/craft` never reaches recipes that need a place; go to the bench or prop. |
| The console prints `config: recipe "X": Job = 8 matches nothing` | A `Job`, `Location` or `Categories` field holds a number other than 0. It must be `0` (anyone / anywhere) or a list of names. In `/poggy` the field shows a warning; pick **Anyone** or **Only these**. |
| An ingredient shows its raw name | The item has no label in your inventory. Add it to `Config.ItemLabelOverrides`. |
| An ingredient says "Unknown" | Add it to `config/item_sources.lua`. |
| Shopping list entries vanished | A recipe's `Text` was renamed. `Text` is the recipe's id. |
| "That is made at a still" | The recipe's category is in `Config.Still.Categories`. Go to a still, or take the category out of that list. |
| No prompt at a still | The still's model is in `Config.Still.Models`, `Config.Still.Enabled` is on, and you are within `Radius`. A still a map adds with a model of its own needs that model adding to the list. A map's still placed as fixed scenery (most custom maps) is never reported by the game: add the spot to `Places`. |
| A still's cellar looks empty | Cellars are per character and per still, and a fixed still's `id` is what keeps them. A changed `id` leaves the old cellar behind. |
| A config change did nothing | Restart `poggy_crafting`. |
| A recipe is missing from the browser | `Config.HideRecipesWithoutIcons` is on and one of its items has no icon. `/poggy` names the item and the file; or run `poggycrafting_icons` in the console. |

---

## Notes

**`canUseDecay` is VORP-only.** It refuses an ingredient below a condition
threshold. VORP tracks item condition; RSG and QBR do not, so there the check
passes and the item is accepted. Also, the *acceptance* is per stack but the
*removal* is by item name: on a mixed inventory the game may take a different
stack of the same item than the one that passed the check.

**Recipe names are identities.** The server matches a craft request on a
recipe's `Text`, and the shopping list stores it. Renaming a recipe orphans
anything already on a list. Treat it as an id.

**Nothing the browser sends is trusted.** The page sends a recipe name and a
quantity. The server looks the recipe up in its own config, reads the job
again, counts the real inventory, and only then takes anything.

**Materials are taken before a skillcheck.** That is deliberate: a failed craft
has to cost something, or there is no reason to aim.

**One craft is at most 100 at once.** Larger requests are ignored.

---

## Credits and licence

The original `vorp_crafting` was written by the VORP team (@blue) and is
distributed under the **GNU General Public License v2**; see `LICENSE`. This is
a fork of it: the interface, the shopping list, the gathering tracker, the
skillcheck system, the chain view and the poggy_core layer are new, and the
licence carries over to the whole of it.

Redesign and rework by **Poggy** / [Rosewood Ridge](https://rosewoodridge.xyz).

## For other scripts

After something is made, the server gets this event (server side only, players cannot send it):

```lua
AddEventHandler('poggy_crafting:crafted', function(d)
    -- d.src, d.recipe (its Text), d.quantity
    -- d.used = { { item = 'wood', qty = 2 }, ... }: what was used up
end)
```
