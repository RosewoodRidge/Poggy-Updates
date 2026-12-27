# Setting it up

## The order in server.cfg

```
increase_pool_size "DrawableStore" 5000

ensure spooni_railroad          # only if you have Spooni's Railroad
ensure poggy_railroad
ensure poggy_railroad_spooni    # only if you have Spooni's Railroad
ensure poggy_core               # only with Poggy Trains
ensure poggy_trains             # only with Poggy Trains
```

Then restart the whole server.

## The line with 5000 in it

Put this line at the top of `server.cfg`, above every `ensure`:

```
increase_pool_size "DrawableStore" 5000
```

RedM has room for a fixed number of models, and the game itself fills most of it. This pack adds 191 more, and the maps and prop packs you already run take their share too. When the room is full, players crash while joining with **"Pool Full, Size == 66700"**. The line makes room for 5,000 more. It costs nothing when it is not needed, so put it in even if everybody gets in today. It only counts after a full server restart.

## Taking a place out

Every place has its own folder in `poggy_railroad/stream`:

| Folder in `stream` | What is in it |
|---|---|
| `tumbleweed` | Tumbleweed Station with its waiting room, ticket office, mail room and platform, the yard and the lines round town. 6 junctions |
| `rathskeller` | the line past Rathskeller Fork, and Twin Rocks. 6 junctions |
| `armadillo` | the cut-off at Armadillo. 2 junctions |
| `colter` | the mountain line with its high iron bridges, and the platform at Colter. 2 junctions |
| `saint_denis` | the line through the bayou west of Saint Denis. 2 junctions |
| `kamassa` | the Valentine bypass with its iron bridges, and the line at the Kamassa River. 8 junctions |
| `shared` | models that several places use. **Never delete this one** |

Delete the folder and restart the server. Poggy Trains leaves out that station, its junctions and every route through it by
itself.

## Trains go straight past the new junctions

Another list of tracks started after ours. With Spooni's Railroad, `poggy_railroad_spooni` must start after both maps.

## Never restart it with players in

Restart the server instead. A map that stops or restarts crashes the game of anyone near it.
