# Poggy Mining

Mining for RedM: dig ore from rocks in the mines, smelt it into bars at a forge, and forge
stronger pickaxes.

- **Five pickaxe tiers.** A plain pickaxe from the supply counter, then iron, copper, steel
  and black steel ones forged from bars. Each tier digs more per swing and reaches rarer ore:
  copper from iron up, silver and gold from steel up, platinum only with black steel.
- **Read the rock.** At a rock, a panel shows its face with cracks, glinting veins and weak
  points. Choose one and strike it: veins give the ore they show, weak points split off a
  slab. One click works the rock until it is spent; every strike breaks the stone a little
  more, with the sound of it.
- **Skill checks.** Now and then while working, a ring comes up: hit it for more ore from
  the next strike. Better pickaxes have easier checks and get more out of veins. Uses Poggy
  Skillcheck when it is on the server.
- **Rocks in the mines.** 62 rocks in 14 mines across the map, placed by the script itself.
  A rock gives so much, then rests, so players move around.
- **Sulfur and nitrite.** Sites of their own, for gunpowder, medicine and whatever else your
  recipes need: sulfur at Annesburg and Gaptooth, nitrite at Annesburg and Tumbleweed. Any
  pickaxe digs them.
- **The mining journal.** Carry one, and every rock you dig is marked on its map with the
  ores it gave. Pick a mineral to see where you have found it, and get a route there.
- **Forges.** Each player has their own store at each forge, which nobody else can open.
  The forge opens a full screen of its own: the store, your bags, what the forge makes and
  your fire. Move ore, coal and wood in, pick a recipe and seal the order; the bars or
  tools are waiting in your store when they are done, even if you left or the server
  restarted.
- **Wear and repairs.** Pickaxes wear as they strike, and only then (one strike in five by default), and break at zero. Pay a bar
  or two at a forge, then hammer the dents out at its anvil: it goes back to the coals by
  itself when the metal cools, and hit the skill checks to temper the pickaxe so it lasts longer.
- **Owner's choice of who may do what.** Mining for everyone or certain jobs, a bonus for
  miners, tool forging for a job or a licence item.

Store and documentation: [poggy.app/documentation/poggy-mining](https://poggy.app/documentation/poggy-mining)

---

## Requirements

| Resource | Why |
|---|---|
| `poggy_core` 0.29.0 or newer | Required by every Poggy script. Must start first. |
| `oxmysql` | The pickaxe wear, the forge orders and the journals are kept in the database. |
| `poggy_skillcheck` (optional) | The skill checks while mining. Without it there are none. |

Runs on VORP, RSG and QBR through poggy_core.

---

## Installation

1. Put the `poggy_mining` folder in your `resources` folder.
2. Add this line to `server.cfg`, **after** `ensure poggy_core`:
   ```
   ensure poggy_mining
   ```
3. Copy the pictures in `docs/item_images` into your inventory's item image folder
   (VORP: `vorp_inventory/html/img/items`).
4. Restart the server.

The database tables are created when the script starts. On VORP the items are added to
your items table too. On RSG and QBR the console names any item you still have to add
to your items file.

---

## How players use it

1. Buy a **Pickaxe** at the Mining Supplies counter (Annesburg Mine by default).
2. **Use** the pickaxe from the inventory to take it out. A panel on the right shows how
   worn it is.
3. Walk up to a rock in a mine. The panel shows the rock's face. Choose a mark with the
   **mouse wheel or arrow keys**, then **click** to work the rock. Your character keeps
   swinging until the rock is spent; click again or walk away to stop. When a ring comes
   up, press **Space** while the needle is in the zone for more ore.
4. At a **forge**, the forge screen opens. Click what you carry under **Your bags** to put
   it in **Your store**. Under **Make**, pick a recipe, choose how many, and press
   **Into the fire**.
5. **Repair** (the third tab) mends a worn pickaxe you carry: pay, then hammer it at the
   anvil beside the forge. Reheating at the coals is automatic; hold **R** to reheat early for surer blows. A broken pickaxe is gone.
6. Use the pickaxe again, or press the **Put away** key, to put it away.

---

## Items

| Item | What |
|---|---|
| `pickaxe`, `pickaxe_iron`, `pickaxe_copper`, `pickaxe_steel`, `pickaxe_blacksteel` | The five pickaxes (usable) |
| `coal`, `ironore`, `zincore`, `nickelore`, `copperore` | Common ore |
| `silverore`, `golden_nugget`, `platinumore` | Precious ore |
| `sulfur`, `nitrite` | Minerals: dug at their own sites with any pickaxe, and now and then a find elsewhere |
| `rock`, `salt`, `leadore` | Finds: turn up now and then beside the ore |
| `ruby_uncut`, `sapphire_uncut`, `emerald_uncut`, `diamond_uncut` | Gems: rare finds |
| `ironbar`, `copperbar`, `steelbar`, `blacksteelbar` | Bars |
| `wood` | Pickaxe handles |

Selling the ore and bars is up to you: add them to a store, for example in Poggy Markets.

---

## Configuration

Everything can be changed in **`/poggy` → Mining**, or in the files:

| File | What |
|---|---|
| `config/config.lua` | Pickaxe tiers and what each digs, mining speed and rules, forges, the supply counter |
| `config/mines.lua` | The mines, their ores and their rocks. `Config.MineralMines` holds the sulfur and nitrite sites |
| `config/recipes.lua` | What the forge makes, and what a repair costs |
| `translations.lua` | Every message players see |

Highlights:

- **`Config.Mining.Jobs`**: empty means everyone may mine; list jobs to keep it to them.
- **`Config.Mining.JobBonus`**: `miner = 1.25` gives miners a quarter more ore.
- **`Config.Mining.LicenceItem` / `LicenceChance` / `LicenceAmount`**: a player who carries
  this item (`miners_license`) has a 25% chance on each strike that digs ore of one more of
  it. The script does not add the item. Empty turns the bonus off.
- **`Config.Forge.HoldsItems`**: how many things one store at a forge holds, everything in it
  counted together (5000).
- **`Config.Forge.LicenceJobs` / `LicenceItem`**: who may forge tools and repair. Both
  empty means everyone. `jobs = { ... }` on one recipe in `config/recipes.lua` keeps just that
  recipe to those jobs.
- **`Config.Forge.Props`**: off places no forge, anvil or bellows; the listed forges keep their prompt.
- **`store`** on a forge in `Config.Forges`: keeps players' stores when you move the forge.
- **`Config.Forge.AnyWorldForge`**: let players use the blacksmith forges already on the map.
- **`Config.Journal`**: the mining journal, on or off, and its item (`mining_journal`). No shop
  sells it until you add it to one.
- **`Config.Face`**: the rock face. `Enabled = false` is plain mode (no marks); `Side`
  puts the panel on the left; `Marks` sets what cracks, veins and weak points do.
- **`Config.SkillCheck`**: how often skill checks come and what a hit gives. Each pickaxe's
  `check` sets how hard its checks are, and `vein` how much more it gets from veins.
- **`Config.Sound`**: the panel's sounds on or off, their volume, and `Voice`: an old miner who explains the work when a
  player asks ("Show me how" at a rock, the forge and in the journal).
- **`Config.Workshop`**: the anvil, bellows and coal pile placed beside each forge.
- **`Config.Repair`**: the anvil: dents, cooling and reheating times, tempering.
  `Minigame = false` repairs at once on paying.
- **`Config.Animation.Mode`**: `anim` (the swing clips, each tier's own pickaxe in the
  hand) or `scenario` (the game's own mining loop, striking every few seconds).

---

## Commands

None. Players do everything through items and prompts.

---

## Database

| Table | What |
|---|---|
| `poggy_mining_tools` | One row per pickaxe: how worn it is. A pickaxe item carries only its number. |
| `poggy_mining_orders` | What is smelting in a forge, and when it is ready |
| `poggy_mining_journal` | The rocks each character has dug, and the ores they gave |

Tables are created on start. To manage the database yourself, set
`PoggyCoreConfig.Sql.AutoInstall = false` in poggy_core and import `sql/install.sql`.

---

## Good to know

- A pickaxe registered by another mining script under the same item name is taken over
  by this one (poggy_core prints one yellow line naming both). Run one mining script.
- Forge storages are tied to the forge's position. Moving a forge gives it a new, empty
  storage; the old one keeps its contents in the database.

## For other scripts

A skill or perk script can give one player a chance of one more ore from a strike:

```lua
exports.poggy_mining:SetOreBonus(src, 5)   -- 5 in 100. 0 takes it away
```

Server side only. It is forgotten when the player leaves or Poggy Mining restarts, so set it again then.
