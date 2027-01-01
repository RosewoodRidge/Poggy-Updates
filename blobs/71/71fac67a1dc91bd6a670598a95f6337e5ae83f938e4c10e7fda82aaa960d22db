# Forges, recipes and repairs

## Using a forge

At a forge, the prompt opens the forge screen. It is the player's own bench: their name is
on it, and with **Private forge storage** on nobody else can see or take what is in their
store at that forge.

- **Your store** (left): what is kept at this forge, ore first, then fuel, bars and
  tools. Click an item to take some into your bags. The number at the top is everything in
  it against what it can hold (**Store holds**, 5000 things).
- **Your bags** (below it): what the player carries that the forge can use. Click to put
  it in the store, or drag it across for the whole stack. **Put all in** moves everything the
  forge uses. Only ore from the mines and items a recipe or a repair uses can go in.
- **How many**: type a number, hold an arrow (it gathers speed), turn the mouse wheel over
  it, or press **Half**, **All** or **Most**.
- **Make** (right): **Bars**, **Tools** and **Repair**. A recipe shows what it takes
  against what is in the store. Choose how many, then press **Into the fire**: the ingredients leave the store at once.
- **The fire** (middle) shows the ore going into the crucible, melting and pouring into
  its mould. **Your fire** (bottom) has a place for each order, up to **Orders in the
  fire**; they run one after another.
- The finished bars or tools go into the store, even if the player has left or the server
  restarted. Walking away closes the screen.

**The bellows.** Beside the fire is a heat gauge. Each pump of the bellows (click it, or
press Space) heats the fire at once; it holds that heat for a moment (**Heat holds for**,
1 second) and then cools on its own, so a steady pump-and-breathe keeps it white. Above the hot mark the running
order smelts faster, up to twice as fast at white heat (**Top speed**). This works only
while the player stands at the forge with the screen open; away from it, orders run at
their normal speed, so nobody is punished for leaving. Turn **Bellows** off to keep every
order at its normal speed.

**Fuel shelf** lists the items shown under Fuel (coal and wood by default).

## Recipes

Each recipe has a page (bars or tools), what it makes, its ingredients and its time per
batch. Several batches run one after another. **Needs a licence** keeps a recipe to the
jobs or the item under **Who may forge tools**. **Only for these jobs** keeps one recipe to
the jobs you list, such as the best pickaxes to blacksmiths. Others still see it, with a
padlock that says who makes it. Repairs do not change.

## With Poggy Workshop

Where Poggy Workshop runs, bars and tools are made there: the forge's prompt opens it, and **Store and
repairs** beside it opens this script's screen for what is stored, what is still in the fire, and repairs.

## Only the prompts

Turn **Put forges down** off when your map has its own smithies: no forge, anvil or bellows is
placed, and the listed forges still work where they are. Repairs are hammered on the spot.

## Moving a forge

A store belongs to the place its forge stands. After moving a forge, fill in **Keeps the store
of** with the old place, or players start with an empty store there: `forge_x_y_z`, each number
rounded, like `forge_-862_-1399_43`.

## Repairs

The **Repair** tab lists the worn pickaxes the player carries, each with a gauge of its
wear. A repair takes its cost
from the store first. **Repairs** sets the cost for each pickaxe; a pickaxe with
no entry cannot be repaired.

Then the player goes to the **anvil** beside the forge and hammers the pickaxe back into
shape. The panel shows the head on the anvil, glowing with its heat, with its wear as dents
along the edge (more dents the more worn it is). A line at the top of the panel says where
things stand (hot, cooling, too cold, at the coals, repaired), each blow says what it did, and
the keys are listed at the bottom. The key names on the panel are words in `translations.lua`
(`anvil_key_...` and `anvil_reheat_do`): if you change the reheat key, change them to match.

- The character hammers by themselves. Each blow knocks out a dent and puts back a share of
  the pickaxe; the last dent puts it back to full, and they stop.
- The metal **cools** as they work. Hot metal takes every blow; warm metal only some; cold
  metal none. When it goes cold the character walks to the coals by themselves, shovels until
  it glows again and carries on (**Reheat by itself**). Hold the **reheat key** (R) to do it
  sooner, while it is only warm, so every blow lands. With **Reheat by itself** off, the
  player must reheat by hand.
- **Skill checks** come up now and then (with Poggy Skillcheck): a hit knocks out an extra
  dent. Enough **great** hits in one repair **temper** the pickaxe: it lasts 10% longer, for
  good. Each pickaxe can be tempered once.
- Clicking, sprinting or walking off stops. Nothing is lost: the pickaxe keeps what was
  hammered back, and the bars are already paid.

Change all of it under **Repairing** and **Tempering**. Turn **Repair at the anvil** off to
have paying repair the pickaxe at once.

## The workshop

Every forge with a **Model** gets an anvil, bellows and a coal pile beside it, placed by the
script. **Workshop** in each forge turns that off for one forge (repairs then happen at the
forge itself). The positions are under **Workshop**, from the forge: x to its right, y in
front of it, z up, in metres. If the hammering does not line up with the anvil on your
server, move **Where the smith stands** a little.

**Anvil position** in a forge gives that one forge its own place for the anvil, when the usual
place is blocked. A forge already in the world (no **Model**) gets an anvil only when this is
set, and never the bellows or coal pile. Valentine is set up this way.

## Adding a forge

1. Stand where you want it. In **Forges**, add one and use **my position**.
2. **Model** places a forge there (`p_forge01x`), or leave it empty to use one already in
   the world. Its workshop is placed with it, turned the way the forge faces.
3. Save and restart.

**Use the map's forges** lets players use every forge model already on the map, such as
the blacksmiths' in town.
