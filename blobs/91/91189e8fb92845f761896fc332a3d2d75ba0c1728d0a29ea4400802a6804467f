# Poggy Stagecoach

Hire a coach and driver at a stagecoach post and ride to another post, or to your own map marker.

## Needs

- `poggy_core` 0.28.0 or newer

## Install

1. Put `poggy_stagecoach` in your resources folder.
2. Add `ensure poggy_stagecoach` after `poggy_core` in server.cfg.

There is no database table and no item.

## How a ride goes

1. Walk up to the man at a post and press **R**.
2. Pick where to go, on the list or on the map, and a coach. Press **Hire this coach**. The fare is taken now.
3. The coach appears beside the post. Press **R** next to it. Friends do the same.
4. It leaves a few seconds after you sit. Hold **R** to stop early.
   Hold **Space** for *Step on it* (faster for the rest of the way) or **F** for *Skip the ride* (the way is drawn on an old map, and you are there far sooner). Both cost extra.
5. At the end everybody steps down and the coach drives off.

## Money

`(Fare.Start + Fare.PerKilometre x kilometres) x the coach's fare`. The server works it out and takes it.

*Step on it* costs `Hurry.Fare` times that, *Skip the ride* `Skip.Fare` times that for the whole way, and less the closer they are: with half of the way left, half as much. Each can be bought once a trip, by the player who hired the coach, until the last 150 metres. If the driver then cannot go on, what is given back counts them in.

| What happens | Given back |
|---|---|
| No coach can come, or nobody climbs aboard | All of it |
| The driver cannot go on | The part of the way that was left, or all of it if the coach never left the post |
| The passenger stops early or walks off | Nothing |
| The script is restarted | All of it before the coach left, or the part that was left |

## Settings

Everything is in `config.lua`, and in `/poggy`.

- **A new post** needs `id`, `label` and `coords`. It must be within 80 metres of a road a coach can use, or it is closed and the server console says so. Keep the man about 6 metres from the middle of the road, because the coach appears on the road nearest him. `stop = vector4(...)` puts it somewhere else.
- **A new coach** needs a wagon model that has horses, and the `seats` passengers may take.
- **How fast an ordinary ride goes** is `Config.Pace`, in metres a second. A coach's own `speed` is its full speed, for *Step on it*.
- **Paid extras** are `Config.Hurry` and `Config.Skip`: on or off, price, key, how much faster, how long skipping takes (`Skip.Time`, times what the rest of the way takes at full speed; what comes to more than `Skip.LongTrips` seconds is shortened, the longer the more, and never past `Skip.Longest` seconds), whether the coach is shown on the road meanwhile (`Skip.Views`), there at once instead (`Skip.Instant`), old paper or the server's theme (`Skip.Paper`), and the music (`Skip.Music`, files in `ui/`, and `Skip.Volume`). What is told on the way is `trail_lines` in `translations.lua`.
- **Pictures** come straight from RedLookup's site. Nothing is stored. `Config.Pictures = false` turns them off.

## When a coach does not come

The reason is printed in the player's F8 console. `Config.Debug = true` prints every step.

If it says the coach was made and taken away at once, something on the server removes it: `sv_entityLockdown`, or a script that clears vehicles.
