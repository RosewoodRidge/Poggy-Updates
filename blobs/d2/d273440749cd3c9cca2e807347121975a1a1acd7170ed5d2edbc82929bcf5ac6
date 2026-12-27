# Poggy Railroad

New railroad for RedM: ten lines, bridges, twenty working junctions, Tumbleweed Station and a platform at Colter. The new tracks join the game's own, real trains run on them, and they are drawn on the pause map and the minimap.

It works on the game's own tracks, needs no framework, and runs beside Spooni's Railroad if you have it. With **Poggy Trains** it also gets conductors, routes, signals and switches; without it, any script that puts trains on the game's tracks can use the new ones.

## Install

1. Put the folder `poggy_railroad` in your `resources`. Put `poggy_railroad_spooni` there too only if your server runs Spooni's Railroad.
2. Add this to `server.cfg`, in this order:

```
increase_pool_size "DrawableStore" 5000

ensure spooni_railroad          # only if you have Spooni's Railroad
ensure poggy_railroad
ensure poggy_railroad_spooni    # only if you have Spooni's Railroad
ensure poggy_core               # only with Poggy Trains
ensure poggy_trains             # only with Poggy Trains
```

3. Restart the whole server. Everybody who was on joins again.

## The line with 5000 in it

Put this line at the top of `server.cfg`, above every `ensure`:

```
increase_pool_size "DrawableStore" 5000
```

RedM has room for a fixed number of models, and the game itself fills most of it. This pack adds 154 more, and the maps and prop packs you already run take their share too. When the room is full, players crash while joining with **"Pool Full, Size == 66700"**. The line makes room for 5,000 more. It costs nothing when it is not needed, so put it in even if everybody gets in today. It only counts after a full server restart.

## A folder for each place

| Folder in `stream` | What is in it |
|---|---|
| `tumbleweed` | Tumbleweed Station with its waiting room, ticket office, mail room and platform, the yard and the lines round town. 6 junctions |
| `rathskeller` | the line past Rathskeller Fork, and Twin Rocks. 6 junctions |
| `armadillo` | the cut-off at Armadillo. 2 junctions |
| `colter` | the mountain line with its high iron bridges, and the platform at Colter. 2 junctions |
| `saint_denis` | the line through the bayou west of Saint Denis. 2 junctions |
| `kamassa` | the line at the Kamassa River. 2 junctions |
| `shared` | models that several places use. **Never delete this one** |

**Do not want a place?** Delete its folder from `poggy_railroad/stream` and restart the server. Everything else keeps working. Poggy Trains notices by itself: the station, the junctions and every route through that place are left out.

Without Poggy Trains, one thing to know: the game's list of tracks still knows the deleted line. Trains go straight on past it, but do not let another script switch a train onto it.

Three more folders you can delete by themselves:

- `map` inside each place: the drawing on the pause map and the minimap. Delete all of them if your server has a map of its own.
- `trees` inside each place: takes the game's trees and boulders out of the new tracks, and what was solid about them. Keep them, or trees stand in the way and people standing in a train are hit.
- `colter/trees_village`: delete it if you run **Spooni's Colter Reborn**, which changes the same pieces of the game's map. Look at the tracks in the village afterwards: trees may stand near them.

## With Spooni's Railroad

The game reads one list of tracks: the one that starts last. `poggy_railroad_spooni` holds both, so it starts after both maps. Nothing of Spooni's is in it, and you need their map for it. Without Spooni's Railroad, delete that folder.

Trains go straight past every new junction? Then the wrong list won. A player's RedM log says which one: `Replacing common:/data/levels/rdr3/traintracks.xml with resources:/...` must name `poggy_railroad`, or `poggy_railroad_spooni` when you have both maps. Another resource with a `replace_traintrack_file` line must start before ours.

## Settings

`config.lua` has three:

| Setting | What it does |
|---|---|
| `Config.Grass` | keeps grass and bushes from growing through the tracks near a player |
| `Config.GrassSpots` | how many pieces of track are kept clear round a player at once |
| `Config.Seats` | players can sit on the benches and chairs of Tumbleweed Station |

## Never restart it with players in

Stopping or restarting a map crashes the game of anyone near it, and tracks are only read when a player joins. Restart the server instead. Updates come as a new download from your Cfx portal, not through Poggy Core's updater.
