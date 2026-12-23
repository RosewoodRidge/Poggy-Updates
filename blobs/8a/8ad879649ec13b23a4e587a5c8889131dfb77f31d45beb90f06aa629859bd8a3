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

Its one table is made by itself. There are no items.

## A run

1. Talk to the conductor at a station (**G**). Everybody gets the train times. A conductor can take a train out: route, first stop, train.
2. The train comes to the platform. Climb into the cab (**G** at the engine).
3. Stop inside the circle at each platform. Fares are paid at the stop after the one where people boarded.
4. End the run from the run sheet (**Q** in the cab, `/conductor` anywhere, or any station conductor).

| Key in the cab | |
|---|---|
| Shift / Ctrl | faster / slower, then reverse once stopped |
| Up / Down | cruise control / brake |
| Left / Right | set the switches (from rank 3; below it they set themselves) |
| G / right mouse | whistle / bell |
| R | pause the route, and carry on |
| Q | the run sheet |
| K | move the dashboard |

## Ranks

| Rank | Needs (full rounds, each way round at least once) | Opens | Fare | Bonus |
|---|---|---|---|---|
| 0 Junior Conductor | | Lemoyne | $0.20 | |
| 1 Conductor | 5 Lemoyne | New Austin | $0.22 | $15 |
| 2 Senior Conductor | 15 Lemoyne, 10 New Austin | North | $0.25 | $30 |
| 3 Master Conductor | 25 Lemoyne, 20 New Austin, 20 North | free trains, switches by hand | $0.30 | $100 |

The rank is the job's grade. It goes up by itself and is never lowered, and a grade you give by hand keeps what it opens.

## Settings

In `/poggy`, or by hand:

| File | What is in it |
|---|---|
| `config/config.lua` | the job, the trains, the dashboard, the circles, the routes |
| `config/config_career.lua` | ranks, bonuses, achievements, free trains, water |
| `config/config_speedzones.lua` | speed limits and fines |
| `config/config_stations.lua` | stations and where their conductors stand |
| `config/config_autotrains.lua` | the automatic trains, their passengers and the tram |
| `config/config_junctions.lua` | the switches (leave the ids as they are) |
| `translations.lua` | every word players read |

`config/switch_routes.json` appears when you record a route in game. It is yours: updates never touch it.

## Good to know

- One conductor's train per line. The line's automatic train steps aside while it is out, and sets its riders down at a station first.
- A conductor who runs dry of water is slowed to a crawl, never stranded.
- The server decides everything about money, stops, speed and time.
- `exports.poggy_trains:PlayTrainAnnouncement(kind, stationId, entity)` (client) speaks a station's line: `kind` is `"arrival"` or `"next"`.

## When something is wrong

- **No train comes.** Another script may delete trains, or the server runs with entity lockdown. `/traincheck` in F8 says where each automatic train is.
- **"Your record could not be read."** The database did not answer. The run still pays, and nothing is written over.
- **A train takes the wrong rails.** Staff can record the route: `/trainrecord`, then drive one whole round.
