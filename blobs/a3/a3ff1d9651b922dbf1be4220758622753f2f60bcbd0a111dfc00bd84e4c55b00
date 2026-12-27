# Poggy Pinboard

Boards in town where players pin notes and pictures of any shape. What hangs on a board is seen on the board itself, by
everybody walking by. Opening it shows everything larger.

## Needs

- `poggy_core` 0.28.0 or newer
- `oxmysql`
- The two folders that come with it: `poggy_pinboard_props` (the planks) and `poggy_pinboard_live` (the pictures)

## Install

1. Put the `[poggy_pinboard_pack]` folder in your resources folder. The three folders are in it.
2. Add these lines to server.cfg, after `poggy_core`, in this order:

```
ensure poggy_pinboard_props
ensure poggy_pinboard_live
ensure poggy_pinboard
```

3. Restart the server once, so that players' games learn about the new models.

The database tables are made on the first start. If you use another pinboard script, stop it, or players get two prompts.

## Restarting

`restart poggy_pinboard` is safe at any time, also with players on. `poggy_pinboard_live` too: the script does that by
itself, a little after something new is pinned. Only `poggy_pinboard_props` needs a full server restart.

## How a picture gets onto a board

1. A player gives a link. The server fetches the picture (never the player's game), and checks that it is one.
2. The player's game draws the pin and sends it to the server, which checks it and keeps it in the database.
3. Everybody near the board sees a rough version at once.
4. Within about a minute the sharp one replaces it. New pins go out together, at most once in `Config.SharpEvery` seconds.

Links to addresses inside your own network are refused.

## Boards

Eight are in `Config.Boards`. Put up more in game with `/pinboard`: standing on posts, on a wall, or only the planks.
A board can be for certain jobs only. When your map already has the same board (`mp005_p_mp_bountyboard02x` or `01x`) at
that place, the script uses it and puts up no second one.

At most four boards near a player show their pins at the same time: the nearest ones.

## Settings

All in `config.lua`, or in game with `/poggy`. The words players see are in `translations.lua`.

| Setting | What it does |
|---|---|
| `Config.MaxPins`, `Config.PerCharacter` | How many pins a board holds, and how many one character can have on it |
| `Config.Days`, `Config.Price` | How long a pin can stay up, and what it costs |
| `Config.Pictures`, `Config.MaxPictureMB` | Whether pictures are allowed, and how large a file |
| `Config.SeeFrom` | From how far the pins are seen |
| `Config.StaffGroups` | Who, besides admins, puts up boards and takes down anybody's pin |
| `Config.Webhook`, `Config.WebhookSends` | Posts to Discord: every new pin and every one taken down, or only new pictures |

## When something looks wrong

See `docs/help/pictures.md`.
