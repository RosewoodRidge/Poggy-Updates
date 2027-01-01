# Poggy Needs

Hunger, thirst, cleanliness, calm and reputation on one ring round the minimap, with health and stamina. 490 foods,
drinks and smokes, each held in the hand and used up bite by bite. Townsfolk who treat a character by their name.

For VORP Core. The Poggy Needs Pack also has `poggy_needs_props`, a model in the hand for every item. Without it, items
share a few of the game's own models.

## Needs

- [poggy_core](https://poggy.app/store/poggy-core) 0.28.0 or newer (free)
- `oxmysql`
- `poggy_needs_props`, only with the Pack, and in the same download

## Install

1. Put `poggy_needs`, and `poggy_needs_props` if you have the Pack, in your server's `resources` folder.
2. In `server.cfg`, after `oxmysql`, your framework and `poggy_core` (leave the props line out without the Pack):
   ```
   ensure poggy_needs_props
   ensure poggy_needs
   ```
3. Stop any other hunger and thirst script, such as `vorp_metabolism`, so the two do not both count.
4. Copy the pictures in `poggy_needs/docs/item_images` into `vorp_inventory/html/img/items`. If you already have a
   picture for an item and like it better, keep yours.
5. Start the server once, so the items are added, then restart it, so the inventory reads them.

The table is made when the script starts, and every item in `config/goods.lua` is added to your `items` table. Items
you already have are left exactly as they are.

`poggy_needs_props` holds only models. Never restart it with players in: restart the server.

## The ring

FOOD, WATER, STANDING, CLEAN and CALM on the left of the minimap, HEALTH and STAMINA on the right. While riding, the
horse's health and stamina show beside it (`Config.Hud.HorseLevel` marks how far an untrained horse's reach). A small picture beside a part means it is low, and a red rim means it is
urgent. The colours follow your Poggy theme (`/poggy`, Poggy Core, Theme).

Each player sets their own ring with **/needs**: words, colours, pictures, which parts show, how thick each line
and bar is, size and place. **/shud** hides it. `Config.Hud` sets what a new player starts with, and `LockLook` gives everyone the same.

## Commands

| Command | Who | What it does |
|---|---|---|
| `/needs` (also `/sethud`) | Everyone | The player's own settings for the ring. Admins also find *Lock needs*, which keeps their own needs full until they leave. |
| `/shud` | Everyone | Shows or hides the ring |

## Food and drink

`config/goods.lua` holds every item: what it gives, how many bites it has, how it is used. Take a row out to leave
that item to another script. Copy one to add your own. What an item gives is spread over its bites.

A food whose `health` is below 0 upsets the stomach instead of taking health: `Config.Sick`. Plates and dishes are eaten
with a spoon: `Config.SpoonProps` and `Config.PlateProps`.

If another script already uses an item in the list, such as a medicine or a herb, take the item out of one of the two.

## Settings

Change them in game in **/poggy**, under Needs, or by hand in `config/config.lua`. `restart poggy_needs` picks up
changes, and nobody's values are lost.

- **Pace**: `Config.Metabolism` for each thing a character can be doing, every `Config.Refresh` seconds.
- **Running out**: `Config.MetabolismStats`, and `Config.KillWhenZero` (off).
- **Stress**: `Config.StressFrom` raises it, `Config.StressWalk` shows it in the walk.
- **Warmth**: `Config.TemperatureEnabled` is off. Try it on a test character before you switch it on.
- **Reputation**: `Config.Rep` for the townsfolk, `Config.Standing` for the law and doctors.

VORP's own heal, revive and respawn change food and water here too.

## With other Poggy scripts

- **Poggy Police**: lawmen earn reputation for arrests and jailing, and anyone loses it when a witness reports them.
- **Poggy Medic**: doctors earn it for reviving people.

Neither is needed.

## For developers

Server, the ones to use:

```lua
exports.poggy_needs:Get(src)                    -- { hunger, thirst, stress, clean, ... }
exports.poggy_needs:Add(src, "hunger", 20)      -- a negative number takes away
exports.poggy_needs:Set(src, "stress", 0)
exports.poggy_needs:GetRep(src)                 -- 0 to 10
exports.poggy_needs:GetRepPoints(src)           -- 0 to 1000
exports.poggy_needs:AddRep(src, 10)
exports.poggy_needs:RemoveRep(src, 10)
exports.poggy_needs:SetRep(src, 500)
```

Client, for the player's own character: `Get(need)`, `Add(need, n)`, `Set(need, v)`, `GetAll()`, `IsLoaded()`,
`Pause(true or false)`, `GetHunger`, `AddHunger`, `RemoveHunger` (the same for `Thirst` and `Stress`), `GetClean`,
`GetRep`, `GetRepPoints`. A need is `hunger`, `thirst`, `stress` or `clean`.

The client's `AddRep` and `RemoveRep` do nothing unless `Config.Rep.AllowFromClient` is on. A cheater could use them,
so change reputation from the server.
