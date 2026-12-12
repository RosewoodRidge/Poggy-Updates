# Media packs: adding pictures and videos

The game can only show pictures that are files on the server, so screens cannot load a web address. Pictures and videos come in **media packs**: small resources you add like any other.

## Add a pack

1. Put the pack's folder in your resources folder.
2. In the server console, type `refresh`, then `ensure <pack folder>`. **No restart needed**: the pack is there for everyone a few seconds later.
3. Add `ensure <pack folder>` to `server.cfg`, before `ensure poggy_screens`, so it also loads after the next restart.

Open **/screen** and press **Gallery** to see everything you may use, as thumbnails. Search by name, show only pictures or videos, only the ones you made, or one pack, and sort by name, newest, size or pack. The same gallery opens in the editor when you add a picture, a video or a background. **/screen media** lists the same in chat. Each item is named `pack/name`, for example `basics/last_train`.

## What is in a pack

```
<pack folder>/
  fxmanifest.lua     says: poggy_screens_pack 'yes'
  pack.json          the list of pictures and videos
  audio/             one .ogg or .webm file for each video with sound
  stream/            the picture files (.ytd)
```

Packs are made with the pack tool. You do not need to edit `pack.json` by hand.

## Who may use a pack

Everyone can always **watch** what is on a screen. A pack can say who may **put** its pictures and videos on a screen of their own.

- The website pack maker asks **Who may use this pack**: everyone, only some jobs (with a lowest rank), or only some characters (by name).
- By hand, it is `"allow"` in `pack.json`:

```json
"allow": { "jobs": [ { "job": "sheriff", "rank": 0 } ], "characters": [ "John Marston" ], "groups": [ "admin" ] }
```

At the top of the file it covers the whole pack. Inside one item it covers that item alone, and wins over the pack's (`"allow": {}` on an item means everyone). A player on any of the lists may use it. Admins always may.

- **jobs**: the job name as your framework spells it, and the lowest rank (0 = every rank).
- **characters**: the full name (capitals do not matter) or the character id.
- **groups**: a permission group from your framework, such as `admin`.

A player only sees the media they may use, in the editor and in **/screen media**, and the server refuses to save a slide or a show that uses media they may not. A slide that is already on a screen stays when someone else edits that screen.

## Make a picture in game

Admins, and anyone you list in **/poggy** → **Poggy Screens** → **Media**, see **Upload a picture** on the **/screen** panel, in its gallery, and in the gallery inside the editor when choosing a picture or a background for a slide (or type **/screen pack**). From the editor, the screen being edited waits and the new picture is there to pick when the window closes. Switch on **Everyone may upload pictures** to give that button to every player: each may then make up to **Pictures per character** pictures and remove only their own.

1. Paste a link to a picture (PNG, JPG, WebP, GIF or BMP).
2. Give it a short name and a title, pick the quality, and choose who may use it.
3. Press **Make picture**. A few seconds later everyone has it, named `live/<short name>`.

This needs the resource `poggy_screens_pack_live` started; the pictures are kept in it. While a picture is added or removed, that one resource is stopped and started again, so screens showing one of its pictures show "Missing media" for a few seconds.

## When something is wrong

Poggy Screens checks every pack when it starts and prints what it found in the server console:

```
[poggy_screens] 2 media pack(s) with 14 picture(s) and video(s)
[poggy_screens] media pack "my_pack": "poster" has no picture file name (dict); left out
```

- An item that is wrong is left out; the rest of the pack works.
- A pack that cannot be read at all is left out and named.
- Two packs with the same pack name: the second is left out.
- A slide that uses something no longer on the server shows a "Missing media" card and the playlist moves on.
- An `"allow"` with a mistake in it is named and treated as **admins only**, never as everyone, until you put it right.
- A picture made in game that shows "Missing media" until the next server restart: switch on **Run refresh first** (Media tab, advanced) and add `add_ace resource.poggy_screens command.refresh allow` to `server.cfg`.

## Good to know

- A picture tagged `background` in its pack is offered as a background for word slides.
- Sound must be `.ogg` or `.webm`. The game's browser cannot play MP3 or MP4.
- Removing a pack does not remove slides that used it; they show "Missing media" until the pack is back or the slide is changed.
- The server fetches a picture link itself. It refuses links to this machine or a private network, files that are not pictures, and files over the size set in the Media tab.
- When you update `poggy_screens_pack_live`, copy the new files over the old folder. Its `live.json` and `stream` folder are your server's pictures.
