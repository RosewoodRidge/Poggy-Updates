# The still

Spirits are made at a still, not at a crafting bench. Everything about it is in
`config/still.lua`, and in the hub it is the **Still** tab.

A still is any copper still standing in the world, plus any fixed still you list
yourself. Each player gets their own cellar at each still, and up to three runs
that carry on while they are away and across a restart.

## Which recipes are made there

**Still → Recipes made at a still** holds the category idents whose recipes move
to the still: `moonshine` and `distillery` to begin with. A recipe in one of them
cannot be made at a bench, a prop or a campfire any more; the recipe browser shows
it greyed out as **Made at a still**.

Add a category ident to the list and every recipe in it moves to the still. Take
one out and they go back to the benches. Nothing else about a recipe changes: its
ingredients, reward, craft time, job and skillcheck fields all work the same. A
recipe's **Where** is ignored at a still.

Leave money recipes and weapon recipes on the bench.

## Stills in the world

**Still models** lists the models that count. Every one of them, wherever it
stands, is a still: the game's own stills and any a custom map places. The
damaged versions are left out on purpose.

If a map adds a still with a model of its own, add that model to the list and it
works at once. But most custom maps place their props as fixed scenery, and the
game does not report those as objects at all: no prompt appears however close you
stand. Add each such still as a fixed still instead (below). The same goes for a
still built into a building.

Turn **Any still in the world** off and only the fixed stills below work.

## Adding a fixed still

1. Stand at the still.
2. Open `/poggy`, then **Poggy Crafting**, then **Still** → **Fixed stills**.
3. Click **Add still** and fill it in:

| Field | What to put |
|---|---|
| ID | A short unique id, for example `still_valentine`. |
| Name | Shown on the prompt and at the top of the screen. |
| Position | **Use my position** takes where you stand; **Paste coordinates** takes a copied `vector3(...)` or `x, y, z`. |

4. Save, then restart the script.

**Never change or reuse an ID.** Each player's cellar and their orders are kept
under it. Change it and the cellar that was there is left behind, with whatever
was in it.

A still in the world standing within a few metres of a fixed still is treated as
that fixed still, with its name and its cellars. So listing a map's still twice,
once as a model and once as a place, does no harm.

**Show fixed stills on the map** puts a marker on every fixed still. It is off to begin with, and
stills in the world never get one. **Only for these jobs** keeps the markers to characters with
one of the jobs listed, for example `distiller`; left empty, everyone sees them.

## How close, and how often

**Reach** (2.2 metres) is how close a player must stand, measured flat; the
height may differ by up to 3 metres. **Look for stills every** (3 seconds) is how
often the game is looked through for stills near a player. Raise it on a busy server, lower it if
the prompt feels slow to appear.

## The cellar and the orders

| Setting | What it does |
|---|---|
| Room in a cellar, Weight a cellar holds | How much one cellar holds. On VORP it is the number of items; on RSG and QBCore RedM it is slots, and the weight applies too. |
| Orders at once | How many runs one character may have queued at one still. They run one after another. |
| Batches per order | The most batches one order may ask for. |
| Time per batch | Seconds a batch takes when the recipe sets no craft time of its own. |

Ingredients leave the cellar when the order is placed. An order that has not
started yet can be cancelled and gives them back. Finished spirit lands in the
cellar, and waits there if the cellar is full.

## Tuning the work

A player who stays at the screen can work the run: keep the fire in the green
band, and swing the spout between the slop pail and the keeping jug.

| Setting | What it does |
|---|---|
| Hand working on | Off: every run goes at normal speed, with no fire, no spout and no bonus. |
| Top speed | How much faster a run goes with the fire in the band. 1.75 is three quarters faster. |
| Before the first stoke | Seconds the fire waits on the lower mark at the start of a run. |
| Stoke step, Cools by, Cools by at the end | How much one stoke raises the fire, and how fast it falls at the start and at the end of a run. Bigger falls make it harder. |
| Lower mark, Upper mark, Upper mark at the end | Where the green band sits. Below it the run is slow; above it the pot scorches. The band narrows as the run goes on. |
| Gust of wind, Seconds between gusts | How far a gust throws the fire, and how often one comes. 0 turns them off. |
| Not your trade | How much narrower the band is for a player without the recipe's job. |

A job-locked recipe that also has **Untrained rounds** (`jobSkillcheck`) may be
run by anyone at a still, with the narrower band. One without it stays locked and
is shown greyed out.

**Make it easier:** raise the top speed, raise the stoke step, lower the two
"cools by" numbers, widen the gap between the marks, set the gust of wind to 0. **Make it
harder:** the other way about.

## Tuning the purity bonus

Purity is the share of the whole order that was worked well: the fire in the band
*and* the spout in the right place. Time away counts against it, so walking off
never earns a bonus.

| Setting | What it does |
|---|---|
| Bonus on | Off: the work still speeds a run up, but gives nothing extra. |
| Bonus starts at | Purity below this gives nothing. |
| Full bonus at | Purity at or above this gives the whole bonus. |
| Most extra | The biggest bonus, as a share of the order. 0.5 is half as much again. Whole items only. |
| Scorching costs, Bad cut costs | Seconds of good work lost for each second the pot scorches, and for each second of first or last runnings that goes into the jug. |

The run itself gives the first runnings, then the heart of the run, then the last
runnings. **First runnings** and **Last runnings** say where those parts may begin
and end, as shares of the run, and each order picks its own boundaries at random
inside them. Widen the ranges and players cannot learn the timings; narrow them
and the cut becomes a habit. The screen never shows the parts by name: only the
look of the drip and the thermometer say what is running.

## The sounds

The still has its own sounds: the fire following the heat, a tick for each drop,
a clunk when the spout swings, a hiss when the pot scorches, items moving, and an
order finishing. **Sounds on**, turned off, silences them all, and **Volume** (0 to 1) sets
how loud they are.

## Turning the still off

Set **Stills on** off. Every recipe goes back to the crafting benches and props
exactly as before, the prompts stop appearing, and nothing scans for still models.
Cellars and orders already in the database are left alone, so turning it on again
brings them back.
