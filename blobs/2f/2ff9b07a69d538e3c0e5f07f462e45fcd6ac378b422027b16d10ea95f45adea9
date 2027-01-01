# Poggy Trains

A conductor job with ranks and rewards, trains that run by themselves and players can ride, and the Saint Denis tram.

## Needs

- `poggy_core` 0.28.0 or newer
- `oxmysql`
- VORP Core, RSG Core or QBCore RedM

## Install

1. Put `poggy_trains` in your resources folder.
2. In server.cfg, after `poggy_core` and `oxmysql`: `ensure poggy_trains`
3. Make the job. It is called `conductor`, in small letters, with grades 0, 1, 2 and 3.
   - **VORP**: nothing to make. Give it with your own job command, grade 0.
   - **RSG / QBCore**: add `conductor` with grades 0 to 3 to your framework's jobs file, then restart the server.
4. Stop any other train script. Two of them fight over the same rails.

Its two tables are made by themselves. There are no items.

## A run

1. Talk to the conductor at a station (**G**). Everybody gets the train times. A conductor can take a train out: route, first stop, train.
2. The train comes to the platform. Climb into the cab (**G** at the engine).
3. Stop inside the circle at each platform. Fares are paid at the stop after the one where people boarded.
4. End the run from the run sheet (**Q** in the cab, `/conductor` anywhere, or any station conductor). Between two stops you are paid for the part of the trip you drove. Somebody who drops out of the game is paid the next time that character is in the game.

| Key in the cab | |
|---|---|
| Shift / Ctrl | faster / slower, then reverse once stopped |
| Up / Down | cruise control at the speed you are doing (Shift and Ctrl then go to the next 5 mph mark) / brake |
| Left / Right | set the switches (from rank 3; below it they set themselves) |
| G / right mouse | whistle / bell |
| R | pause the route, and carry on (not while another conductor is on the line) |
| Q | the run sheet |
| J | open and close the large map |
| K | move the dashboard, and choose the small or the wide one, its size, and whether the keys and the small map are shown |

## The map

At a station conductor, a map beside the window shows the route you are looking at: its rails, its stops, where you are and which way it goes.

A small map above the dashboard follows the train; **J** opens the whole route in the middle of the screen, and the train is driven on under it. Both show the stops, the water towers, the other conductors' trains by name, the automatic trains (pale while they wait for a conductor to finish), and the signals: green for a clear section, red for one with another train in it. `Config.Map` in `config/config.lua` has the key, how much the small one shows, the automatic trains, and old paper or the server's theme.

## Cameras

**C** on a train shows the next camera: from the side, from far off, by the wheels, from the front, from behind, from the engine, from above, from high above, beside the rails (it stands still and jumps ahead once the train has gone by), and all of them in turn. Hold **C** to go back. The driving goes on as before, with the same keys (W and S also make it faster and slower while a camera is on), and everything on the screen is hidden. The mouse wheel (or Page Up and Page Down) changes the distance, a left click goes to the other side of the train. Passengers have them too. `Config.Cameras` in `config/config.lua`.

## Several conductors on one line

- Up to four trains in the east (`Config.Traffic.MaxTrains`). All go the same way round where they share rails: the first one out chooses it.
- Two trains that would meet head on for more than 1,500 metres of single track are not let out together (`Config.Traffic.HeadOn`; 20000 switches it off):

| Out | What else may come out |
|---|---|
| Lemoyne Connector, North Connector | each other, more of the same, New Austin, Blackwater Connector, Cross-Country Loop |
| New Austin | Lemoyne, North, Blackwater Connector. Never a second one |
| Blackwater Connector | all but the Armadillo Express |
| Cross-Country Loop | Lemoyne, North, Blackwater Connector. Never a second one |
| Armadillo Express | nothing |

- The rails are divided into sections, one train in each. A train brakes by itself before a taken section, and the dashboard shows the signal and whose train it is.
- No breaks while somebody else is on the line. Whoever is on one has two minutes, then the run ends and pays. A train that holds up others for five minutes is taken in and paid too.
- A free train, and a route whose switches are only partly recorded, still need the line to themselves.
- `/traintest` (staff) puts a pretend train in front of yours to try the signals alone.
- `/traincam` (anyone on a train) shows the next camera, the same as **C**. `/traincam rails`, or another name, shows that one, `/traincam off` goes back.
- `/cargoplace` (staff) sets where the goods of the nearest station are carried to: the place you stand on, facing the way you face. `/cargoplace reset` puts it back.
- `/spawntrain` (staff) puts a standard train on the nearest rail and starts a free run with it. It faces the way you look, or N, S, E, W, L, R, F or B if you add one. `/spawntrain turn` turns yours round, `/spawntrain off` takes it away.

## Spooni's Railroad

Do you run Spooni's Railroad, the map with the new line through Blackwater and Manzanita Post? Set `Config.SpooniRailroad = true` in `config/config.lua` and restart the script. With `false`, the default, none of this is loaded.

| Route (rank 3) | Stops | Full round |
|---|---|---|
| Blackwater Connector | Saint Denis, Valentine, Blackwater, Rhodes | $5 |
| Armadillo Express | Armadillo, Blackwater, Valentine, Saint Denis, and back | $12 |
| Cross-Country Loop | twelve stops through the east and New Austin | $10 |

- Blackwater and Manzanita Post each get a station conductor. Trains start at both.
- A train on one of these routes counts on both lines, and both automatic trains step aside for it.
- `config/config_spooni.lua` has the routes, pay, stations, speed limits and junctions. If the map's folder has another name, change `Resource` there: its own track files are read from it. The console says so when they are not found.
- The map is Spooni's and is not included.

## Poggy Railroad

The map Poggy Railroad comes with this script: new lines, bridges and 26 junctions, Tumbleweed Station and a platform at Colter. Put it on your server and start it before `poggy_trains`; its own README has the install steps and what each folder is. `Config.PoggyRailroad` is on already, and without the map nothing is added.

**Put this line at the top of `server.cfg`**, or players can crash while joining with "Pool Full, Size == 66700":

```
increase_pool_size "DrawableStore" 5000
```

The routes depend on what your server has:

| On your server | Routes |
|---|---|
| neither map | 3 |
| Spooni's Railroad | 6 |
| Poggy Railroad | 7 |
| both | 11 |

| Route | Rank | Stops | Full round |
|---|---|---|---|
| Heartlands Loop | 1 | Rhodes, Emerald, Valentine | $1 |
| Gaptooth Ridge Line | 1 | Armadillo, Tumbleweed, Benedict | $1.75 |
| New Austin Route | 1 | MacFarlane's Ranch, Armadillo, Benedict, Tumbleweed | as before |
| Colter Mountain Line | 3 | Saint Denis, Annesburg, Bacchus, Colter, Annesburg, Emerald | $12 |
| Grand Eastern | 3 | Rhodes, Emerald, Valentine, Wallace, Bacchus, Annesburg | $14 |

And with Spooni's Railroad as well:

| Route | Rank | Stops | Full round |
|---|---|---|---|
| Tumbleweed Line | 2 | Blackwater, MacFarlane's Ranch, Tumbleweed, Armadillo | $12 |
| Armadillo Express | 3 | Armadillo, Blackwater, Rhodes, Saint Denis, Valentine, Manzanita Post, Tumbleweed | as before |
| Cross-Country Loop | 3 | fourteen stops through the east and New Austin | as before |

- **Do not want a place?** Delete its folder from the map and restart the server. Its stations and junctions go, and so does every route that runs through it; a route that was there before the map goes back to its old stops.
- With both maps, `poggy_railroad_spooni` must start after them. It joins the two lists of tracks.
- Up to seven trains can be out at once with both maps, where the settings allow it: `Config.Traffic.MaxTrains` counts a train that runs through the east and New Austin on both. `east = 6` and `west = 5` make full use of it.
- Its stations, routes and pay are in the map's own `data/railroad.json`. A pay you set in `config/config_career.lua` for a route counts instead.

## Two conductors on one train

- The conductor who is out opens the run sheet (Q, or `/conductor`) and asks somebody nearby. Only conductors without a train can be asked, and they answer with Y or N.
- Both see the dashboard and the map. They change places in the cab while the train stands.
- `Config.Crew.Bonus` is how much more the two earn together. 50, the default, gives each of them 75% of what one alone would earn; 0 cuts one pay in half. It covers fares and the pay for full rounds, and only while both are with the train. Bonuses for a rank, a first round or an achievement are not shared.
- A route above somebody's rank is open to them beside a conductor who may drive it (`Config.Career.OpenWithOthers`). A route staff closed for them stays closed.
- If one leaves, loses the job or drops out of the game, the other keeps the train.
- `Config.Crew.Enabled = false` switches it off.

## Coal

Off from the start: `Config.Coal.Enabled = true` in `config/config_career.lua` switches it on. Then the engine burns coal while it rolls, and the conductors have to bring it.

- They stand on top of the coal car behind the engine, press R, and choose how much to put in. On an engine without a coal car (Industry, and the Gunslinger train in the west) it is done at the cab. Only the conductors of that train see the prompt.
- A firebox beside the dashboard shows a live fire and the count, like 13 / 25. Without coal the dashboard is as it always was.
- One coal lasts two minutes of driving (`Minutes`). A round of the Lemoyne or Heartlands takes about 7, a middling route 10 to 14, the longest 17 to 23. The coal car holds 25 (`Holds`), and a train comes out with 5 (`StartWith`).
- With none left the train crawls, but it is never stranded.
- Coal the conductors brought and did not burn goes back into their bags at the end of the run.
- `Config.Coal.Item` is the item, `coal` from the start. If your inventory has no such item, trains run without coal and the server console says so. Where players get it is up to you.
- `ui/img/coal.png` is a picture for the item. The loading window shows your inventory's own picture, so coal looks the same as in the bags, and ours if it has none. To use ours in the bags too, copy it into your inventory's item pictures under the item's name (VORP: `vorp_inventory/html/img/items/coal.png`).

## Cargo

The Appleseed is the freight train. In the station conductor's window, **Passenger / Cargo / Long haul** below the train switches between the kinds of work.

- A delivery goes to one station. Its goods stand on the first flat car the whole way. The switches set themselves, past any station in between.
- There, the conductor picks each piece up at the side of the car (E), carries it to the drop-off and puts it down (E). Each piece pays `PerPiece` plus `PerMile` for every mile, at once.
- Carrying is a game of balance (`Balance`): a meter shows how the goods lean, and taps of Q and E pull them level. `Excellent` and `Perfect` add to the pay of a piece, `WholeLoad` to a whole delivery of perfect ones. A piece that is dropped is picked up again and pays less (`Dropped`); dropped twice it is broken and pays nothing. `Strength` makes it easier or harder, `wobble` in a line of `Goods` does so for one kind. `Enabled = false` switches it off.
- The next delivery follows by itself, without end. After `UnloadMinutes` what is still on the train is not paid. With another train on the line that is 5 minutes at the most.
- A long haul (`LongHaul`) goes at least `Stations` stations away, counted along the rails, and has its own `PerPiece` and `PerMile`. `MaxMiles` does not count for it. The conductor picks the first; after each delivery the next is drawn at random. From a station with nothing that far away it goes to the farthest there is.
- `BlipColour` is the colour of a freight train on the map.
- `Goods` is what there is to deliver and `DropOffs` what it is carried to: any props of the game. `Places` is where the drop-off stands at each station. In game, staff stand on a better place and type `/cargoplace`; it is kept in `config/cargo_places.json`, which updates never touch.
- `Extras` is what else fills the flat cars, only to look at: a mix of crates, barrels, bales, trunks and lumber, different on every train. An empty list leaves the cars bare.
- The freight train has to be earned like the others (8 full rounds, `needs` in `Config.TrainModelOptions`).
- `Solid = false` lets players walk through the cargo again.
- `Config.Cargo.Enabled = false` switches it off. The Appleseed then drives passenger routes.

## Robberies

`Config.Robbery`, off until you switch it on. A freight train that stands still away from the stations has three flat cars to search (E), 20 to 45 seconds each. Conductors of that train and the law on duty cannot.

- `MinLaw` lawmen must be on duty (2). They are counted by Poggy Police or Poggy Witnesses, and without either by poggy_core's law jobs.
- `AlertSeconds` into the first search the law is told where the train is, once for each train. It goes out as an alert of Poggy Police or Poggy Witnesses, to another law script through poggy_core's `law.report` (event `train_robbery`), or as a plain message.
- `Strongbox`: one on every train worth robbing, on one of the three cars. The conductors know which and hold the key; hold G beside somebody to hand it over. Forced, it takes `forceSeconds` and keeps `forcedKeeps` percent.
- `Cars`: the money and items of each car. An item your inventory does not have is left out, with a line in the console.
- `WaitMinutes` (120) before the same conductor's train is worth robbing again, and before the same character may rob another. It is kept through a restart.
- The goods to deliver and the conductors' pay are never touched. Their clocks stand still, for 10 minutes at the most.

## Ranks

| Rank | Needs (full rounds, each way round at least once) | Opens | Fare | Bonus |
|---|---|---|---|---|
| 0 Junior Conductor | | Lemoyne | $0.20 | |
| 1 Conductor | 5 Lemoyne | New Austin | $0.22 | $15 |
| 2 Senior Conductor | 15 Lemoyne, 10 New Austin | North | $0.25 | $30 |
| 3 Master Conductor | 25 Lemoyne, 20 New Austin, 20 North | free trains, switches by hand, Spooni's and Poggy Railroad's long routes | $0.30 | $100 |

The rank is the job's grade. It goes up by itself, the script never lowers it, and a grade you give by hand keeps what it opens.

While a higher conductor or staff is out on a route, conductors below its rank may join them on it (`Config.Career.OpenWithOthers`), where that route takes more than one train.

To change somebody's level, open or close a route for one conductor, or correct their rounds: `/poggy` → **Trains** → **Conductors**. It works at once, online or offline.

## Settings

In `/poggy`, or by hand:

| File | What is in it |
|---|---|
| `config/config.lua` | the job, the trains, cargo work, the dashboard, the circles, the routes |
| `config/config_career.lua` | ranks, bonuses, achievements, free trains, water, coal |
| `config/config_speedzones.lua` | speed limits in towns and tight bends, and fines |
| `config/config_stations.lua` | stations and where their conductors stand |
| `config/config_autotrains.lua` | the automatic trains, their passengers and the tram |
| `config/config_junctions.lua` | the switches (leave the ids as they are) |
| `config/config_spooni.lua` | what Spooni's Railroad adds (only with that map) |
| `translations.lua` | every word players read |

`config/switch_routes.json` appears when you record a route in game. It is yours: updates never touch it.

## Good to know

- The line's automatic train steps aside while a conductor's train is out, and sets its riders down at a station first.
- A conductor who runs dry of water is slowed to a crawl, never stranded.
- The server decides everything about money, stops, speed and time.
- `exports.poggy_trains:PlayTrainAnnouncement(kind, stationId, entity)` (client) speaks a station's line: `kind` is `"arrival"` or `"next"`.
- `exports.poggy_trains:SetPayRate(rate)` (server) moves the fares and the pay for a full round: 1.0 is normal, 1.05 is 5% more, from 0.5 to 2.0. Bonuses paid once stay as set. A run that is out keeps its fare. Normal again when the script that asked stops.
- `AddEventHandler("poggy_trains:paid", function(p) end)` (server) hears every payment to a conductor: `p.src`, `p.charId`, `p.amount`, `p.route` and `p.kind` (`"fares"`, `"bonus"`, `"cargo"` for goods delivered, `"part"` for a trip that ended between two stops, `"owed"` for one paid when they came back).

## When something is wrong

- **No train comes.** Another script may delete trains, or the server runs with entity lockdown. `/traincheck` in F8 says where each automatic train is.
- **An automatic train drives a few seconds, stops, and drives again.** Before 1.25.1 this happened when a player pushed the conductor out. Update, or go 300 metres away from the train: it comes back as a new one.
- **"Your record could not be read."** The database did not answer. The run still pays, and nothing is written over.
- **A train takes the wrong rails.** Staff can record the route: `/trainrecord`, then drive one whole round.
