# How mining works

## The rock face

Take a pickaxe out by using it from the inventory. A panel shows on the right of the
screen with the pickaxe and how worn it is. Walk up to a rock and the panel shows its
**face**: stone under a lantern, with a few **marks** on it.

- **Mouse wheel, arrow keys or d-pad** move the ring between the marks.
- **Click** to start working the rock. Your character keeps swinging by themselves, the
  ring moves on to the nearest mark when one breaks, and they stop when the rock is worked
  out. Click again, or walk away, to stop early. You can change mark while working.
- Each strike cracks the mark, a piece of the stone breaks off, and what you found rises
  from the mark, with the sound of the pick and the stone. The panel
  speaks up only when it has to: why a strike was refused, or that a pickaxe broke.
- New to it? Press **H** ("Show me how") at a rock and an old miner explains, out loud and in
  words. After a dozen rocks that prompt goes away; he is still in the mining journal, and
  another tells about the forge and the anvil at the forge.

## Skill checks

Now and then while you work, a ring with a turning needle comes up (the warning tone
comes first). Press **Space** while the needle is in the white zone for more ore from your
next strike; the gold part of the zone gives more still. A miss costs nothing but the
bonus.

| Result | Next strike gives |
|---|---|
| Great (gold) | three quarters more |
| Good (white) | a third more |
| Miss | the normal amount |

Better pickaxes have easier checks: a slower needle, a bigger zone and more gold. Change
how often they come and what they give under **General → Skill checks**, and each
pickaxe's difficulty under **Pickaxes**. Skill checks need **Poggy Skillcheck** on the
server; without it there are none and everyone gets the normal amount.

## Finds

A strike that digs ore may also turn up something else: loose rock, salt, sulfur, lead ore,
nitrite, and now and then an uncut gem (ruby, sapphire, emerald, diamond). A gem flashes on
the rock and plays a chime. Each find has its own chance per strike and the weakest pickaxe
that can find it; a strike never gives more than one find, and a find that does not fit in
the bags is left in the rock. Change the list, or turn finds off, under **General → Finds**.
Every item in the list must exist in your inventory's items. Sulfur and nitrite also have
sites of their own, where they are the main thing a rock gives: see **Adding mines and rocks**.

## The license bonus

A player who carries a miner's license gets more out of the rock: on one strike in four
that digs ore, one more of that ore. The panel shows it under the ore, with the license's
name. It comes on top of the job bonus. The license must be in the player's own bags: one in
a chest does nothing. If the extra does not fit in the bags it is left in the rock.

Set the item, the chance and how much extra under **General → License bonus**. The item is
`miners_license` to begin with. Mining does not add it: if your server has no such item, add
one and sell it (the supply counter can), or pick an item you already have. Empty the item
to turn the bonus off.

## The marks

| Mark | Looks like | What it does |
|---|---|---|
| Crack | a dark zig-zag | Any ore this pickaxe can dig, by the mine's weights. |
| Vein | a dark seam with glinting crystals | Always gives the ore it shows, and a quarter more of it, more again with a better pickaxe. Uses 2 of the rock's life. |
| Weak point | a dent with cracks running out of it | Splits off a slab: half as much again, but uses 3 of the rock's life. Only iron pickaxes and better see them. |

Each mark takes a strike or two before it breaks. When all of a face's marks are broken,
the next layer shows new ones. The panel's **Rock** bar shows the rock's life; at zero the
rock is worked out and rests for **Rock rest time**, then shows a new face. Every rock
has a shape of its own.

Change all of this in **Rock face**. Turn **Rock face** off for plain mode: no marks, a
click works the rock as a whole.

## Wear

A strike may wear the pickaxe by one, and only a strike does: one strike in five by default (**General → Mining → Pickaxe wear**; 100 wears it on every strike). A strike that would not fit
in your bags is refused before it costs anything. The panel shows the pickaxe as a handle
that drains, with a percentage. At zero it breaks and is gone; repair it at a forge first.

| Tier | Item | Lasts | Digs | From veins | Skill checks |
|---|---|---|---|---|---|
| 1 | Pickaxe (bought) | 20–25 strikes | coal, iron, zinc, nickel, sulfur, nitrite | normal | hardest |
| 2 | Iron | 40–60 | the above x1.5, copper | +10% | hard |
| 3 | Copper | 60–80 | all common ore x1.75 | +20% | medium |
| 4 | Steel | 90–120 | common ore x2, silver and gold | +35% | easier |
| 5 | Black steel | 150–200 | common ore x2.5, silver and gold x1.5, platinum | +50% | easiest |

A vein of an ore the pickaxe cannot dig shows on the face, but striking it is refused
(and costs nothing). A stronger pickaxe can.

## Who may mine

**Who may mine** empty: everyone. Add jobs to keep it to them. **Job bonus** gives a job
more ore per strike.
