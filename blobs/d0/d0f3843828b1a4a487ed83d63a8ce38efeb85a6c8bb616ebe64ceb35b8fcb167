# Poggy Screens: pictures made in game

This resource holds the pictures your staff make in game with the Poggy Screens pack maker (`/screen pack`). It has nothing to set up.

## Installation

1. Put this folder in your resources folder.
2. Add `ensure poggy_screens_pack_live` to `server.cfg`, before `ensure poggy_screens`.
3. If the server is already running: type `refresh`, then `ensure poggy_screens_pack_live` in the server console. No restart needed.

You may rename the folder. Poggy Screens finds it by its manifest, not by its name.

## What is in it

```
poggy_screens_pack_live/
  fxmanifest.lua
  pack.json          the empty list this pack starts with
  live.json          the pictures made in game (appears with the first one)
  server/live.lua    writes the files Poggy Screens asks for, inside this folder only
  stream/            the picture files
  audio/             not used yet
```

## Keep this folder when you update

`live.json` and the files in `stream/` are **your server's pictures**. If you ever replace this resource with a newer copy, keep those: copy the new files over the old folder instead of deleting it first. Back the folder up with the rest of your server.

## Good to know

- Poggy Screens stops and starts **this resource only** each time a picture is made or removed, so the new picture reaches everyone. Nothing else is restarted.
- Every player downloads these pictures when they join. A 512 x 288 picture is at most 74 KB; a 1024 x 576 one at most 295 KB.
- Who may make pictures, how large a file may be fetched and how many pictures there may be are set in Poggy Screens (`/poggy` → Poggy Screens → Media).
- Its media is named `live/<short name>` in `/screen media`. Do not give another pack the pack name `live`.
