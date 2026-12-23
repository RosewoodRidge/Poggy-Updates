# Poggy Scenes 2.0

Roleplay text tools for RedM.

Players place coloured floating text in the world, wear a status tag above their head, and send `/me` and `/do` actions. Nearby `/me` messages also collect in a tidy on-screen box so nobody misses them.

---

> **Poggy Scenes 2.0 replaces Poggy Scenes 1.x** (`poggy_scene`). Stop and remove `poggy_scene`, then
> put the `[poggy_scenes_pack]` folder in your resources and `ensure [poggy_scenes_pack]` (or `ensure
> poggy_scene_props`, `ensure poggy_scenes_sign_pack`, then `ensure poggy_scenes_2`). It uses the same database tables, so every scene
> placed with 1.x is still there. Never run the two at once.
>
> The pack holds three resources: `poggy_scenes_2` (the script), `poggy_scene_props` (the sign props) and
> `poggy_scenes_sign_pack` (more boards and letterings). The two prop packs must start first. Restart the script whenever you like; the props never need restarting.

## Contents

1. [Features](#features)
2. [Requirements](#requirements)
3. [Installation](#installation)
4. [Commands](#commands)
5. [Scene Editor](#scene-editor)
6. [Status Editor](#status-editor)
7. [The /me box](#the-me-box)
8. [Removing a scene](#removing-a-scene)
9. [Managing scenes in /poggy](#managing-scenes-in-poggy)
10. [Permissions](#permissions)
11. [Configuration](#configuration)
12. [UI themes](#ui-themes)
13. [Troubleshooting](#troubleshooting)

---

## Features

| Feature | What it does |
|---|---|
| **Scene text** | Coloured, sized text fixed to a spot in the world. Everyone nearby sees it. It stays through reconnects and server restarts. |
| **Status tag** | Coloured text that stays above your character. Save the ones you use often as presets. |
| **/me and /do** | In-character actions and scene descriptions, floating above your character. |
| **/id and /cash** | Show your server ID or your cash above your character for a few seconds. |
| **/me box** | A see-through box near the top of the screen that collects nearby `/me` messages. |
| **Scenes panel** | Every placed scene in one table in `/poggy`: who placed it, where and when. Fix its text, delete one, everything by one player, or everything older than a number of days. |

---

## Requirements

| Resource | Why |
|---|---|
| **poggy_core** 0.28.0 or newer | Characters, jobs, groups, cash and notifications, on VORP, RSG or QBR |
| [oxmysql](https://github.com/overextended/oxmysql) | Stores scenes and status presets |
| `/assetpacks` | Built into the server (FXServer); nothing to install |

---

## Installation

1. Put the `[poggy_scenes_pack]` folder in your `resources` folder.
2. Add it to `server.cfg`, after poggy_core and oxmysql:
   ```
   ensure poggy_core
   ensure poggy_scene_props
   ensure poggy_scenes_sign_pack
   ensure poggy_scenes_2
   ```
3. Restart the server.

The scene and status tables are created for you when the script starts. There is nothing to import.

If you manage the database yourself, set `PoggyCoreConfig.Sql.AutoInstall = false` in `poggy_core/config.lua` and import `sql/install.sql`.

---

## Commands

| Command | Example | What it does |
|---|---|---|
| `/scene` | `/scene` | Opens the Scene Editor to place world text. |
| `/scene edit` | `/scene edit` | Opens the scene you stand beside in the editor. The same as pressing **4** there. |
| `/scene remove` | `/scene remove` | Removes the scene you stand beside, if you may. |
| `/me` | `/me tips his hat` | An in-character action. Floats above you and goes into nearby `/me` boxes. |
| `/do` | `/do The wanted poster is torn` | A scene description, in red above you. |
| `/status` | `/status Injured, left arm` | Sets a status tag above you. Alone, `/status` opens the Status Editor. |
| `/cstatus` | `/cstatus` | Clears your status tag. |
| `/id` | `/id` | Shows your server ID above you. |
| `/cash` | `/cash` | Shows your cash above you. |
| `/mebox` | `/mebox persist` | Controls your `/me` box. See [The /me box](#the-me-box). |

Everyone can use every command. `/scene` can be limited to some jobs (see [Permissions](#permissions)).

All command names can be changed in the config.

---

## Scene Editor

Scenes are lines of text fixed to a spot in the world. Anyone close enough can read them.

### Step 1: write the text

1. Type `/scene`. The Scene Editor opens in the bottom-right corner.
2. Type your text in the box.
3. **Size:** step through the font sizes with the ◄ ► switcher on the toolbar.
4. **Colour:** click a colour square. Type after clicking and the text is that colour. You can change colour mid-line.
5. Select text you already typed, then click a colour or size, to change it.
6. Click **Confirm →**.

Text placed in the world is shown in **capitals**. That is how the game draws it.

### Step 2: position it

The text now floats in the world so you can see it.

- Click **✥ Move with mouse** and look where the text should go: it sits just off a wall, or a little above the ground or a table. **Left click** sets it there, **right click** puts it back.
- Click the **◄ ►** arrows on X (left/right), Y (forward/back) and Z (up/down).
- Scroll the mouse wheel over a value to fine-tune.
- Type a number and press **Enter**.
- Click and hold outside the panel to look around.

Click **✓ Place** to save it. Click **✕ Cancel** to go back to the text without losing it.

Scene text can be read from 5 metres away by default (`Config.scenevisabilitydistance`).

### Sign boards

A scene can also be a wooden sign with painted letters. It needs the **Poggy Scene Props**
resource (`poggy_scene_props`) started before Poggy Scene; without it the editor offers no sign.

Type `/scene` and click **Sign board** at the top of the editor. The sign stands in front of you as you make it.

1. Step through the **boards** with ◄ ► (Plank, Crowned, Oval, Tall, or an Arrow pointing right or left) and choose its **wood**: oak, walnut, twelve stains or fifty paint colours (**+** shows them all). Carved boards also keep their own **Light** and **Dark**. Posts take the board's colour.
2. Choose the **lettering** (Rocks or Serif) and whether the words run **Across** or **Down**.
3. Type the words. **Enter** starts a new line. Select part of the words and pick a size (Large, Medium, Small) or click a paint to change just that part. Eight paints and gilt show at first; **+** opens all sixty-four colours, seven more metals among them.
4. Optional: click a **symbol** to write it in like a letter (thirty-five emblems and three flourishes), add a **painted border**, a **mount** (hanging bracket, a post, two posts) and a **light** (a lamp, or bulbs round the frame).
5. Click **✥ Move with mouse** (under **Position and rotation**) and look where the sign should go: on a wall it hangs flat against it, on the ground or a table it stands on its posts or feet, facing you. **Left click** sets it there, **right click** puts it back. Then move and turn it with the sliders (left / right, near / far, down / up, turn, tilt, lean) at any time; they start again from where the mouse set it.
6. Set the **line spacing** and move the **words up or down** on the board with the two sliders under the box. Nothing you type is refused for its size: words that are too long run past the frame, and the line under the box says so.
7. Click **✓ Place**.

Set **Sides** to **Both** for a sign read from either side: the back says the same as the front.

#### A smaller props pack

`poggy_scene_props` 1.2.0 declares 450 models to the game (3,258 before), and every one counts toward
the game's limit whether a sign uses it or not. They are in ten folders inside
`poggy_scene_props/stream`, and you can delete the ones your server does not use:

| Folder | What is in it |
|---|---|
| `board_plank`, `board_crowned`, `board_oval`, `board_tall`, `board_arrow` | One board each, in every wood (`board_arrow` holds both directions). |
| `font_rocks`, `font_serif` | One lettering in every paint, all three sizes. |
| `symbols` | The symbols, the flourishes and the painted borders, in every paint. |
| `mounts` | Brackets and posts. |
| `lights` | Lamps and bulbs. |

- To drop a lettering, delete its folder (`font_rocks` or `font_serif`). Colours take no room of their own, so there is none to drop.
- Keep at least one board and one lettering, or the editor offers no sign.
- Restart the whole server afterwards, not only the resource.
- A placed sign that uses a part you removed stays saved but is not shown. It comes back when the folder does, or when someone opens it and saves it with what is there.
- When you install a newer props pack, delete the same folders again.

**Updating from an older props pack:** install Poggy Scenes 2.7.0 first, or together with the props, never after:
Poggy Scene Props 1.2.0 and Sign Pack 1.2.0 show no letters with an older Poggy Scenes. Delete the old
`poggy_scene_props` and `poggy_scenes_sign_pack` folders before putting the new ones in, then restart the whole server.

#### The Sign Pack

The **Sign Pack** (`poggy_scenes_sign_pack`) comes with Poggy Scenes 2.0. With it started before
Poggy Scenes, the editor also offers its ten boards in three sizes, up to extra large (shop shingle,
painted plaque, plain panel, blade sign, sandwich board, shop fascia, theatre ribbon, ticket
cartouche, inn board, arched tablet) in every wood and paint colour, with a **Painted face** in
sixty-four colours, the **Tuscan**, **Slab** and **Roman** letterings in four sizes (Extra large to Small).
The pack is split into folders and a server may leave any of them out:
the editor offers only what the server has. Mounts and lights are offered only where they fit
the board (a fascia goes on a wall; a sandwich board stands on the ground).

Signs are capitals, numbers and `& . , ' ! ? - $ : / #`. A placed sign and its posts are solid (an owner setting). To change or remove one you put up, stand close and press **4**.

---

## Status Editor

A status tag floats above your character until you clear it or leave the server. Use it for injuries, moods or RP tags.

The tag belongs to the character you set it on. Your other characters do not wear it, and it is back when you switch to that character again.

- **Quick:** `/status Your text` sets it at once, with no colours.
- **Full editor:** `/status` on its own opens the Status Editor.
  1. Type your status.
  2. Pick colours from the toolbar.
  3. Optional: type a preset name and click 💾 to save it.
  4. Click **▶ Apply**.

**Presets** are listed at the bottom. Click a name to load it, **▶** to apply it, **✕** to delete it. Presets are saved per character.

**Clear it** with **■ Clear** in the editor, or `/cstatus`.

---

## The /me box

A see-through box near the top of the screen that collects `/me` messages from players near you. Your own `/me` messages always appear.

Use `/mebox <option>`:

| Option | Effect |
|---|---|
| `auto` | Shows when a `/me` arrives, fades after 30 seconds (default). **This is the default mode.** |
| `persist` | Stays on screen while it has messages. |
| `off` | Hidden. |
| `small` / `normal` / `large` | Box width. |
| `move` | Drag the box anywhere. Press **Esc** to save the spot. |

Each player's choice is remembered on their own PC.

**How messages behave**

- Each message is deleted after **5 minutes** (`Config.meboxdissipateafter`).
- A faded box comes back with its messages when you press **T** to chat.
- Scroll with the mouse wheel over the box to read older messages.

---

## Changing or removing a scene

Stand close to a scene and press **4**.

- **Your own scene** opens in the Scene Editor with its text, sizes and colours (or, for a sign board, everything about it), at its own position. Change what you like and confirm, click **Remove** (twice, to be sure) to take it away, or cancel to leave it as it was. The admin group can do this to anyone's scene.
- **Someone else's scene** is removed, if your job is one of the remove jobs (`Config.removejobs`).

## Managing scenes in /poggy

The main admin tool is the **Scenes** tab in `/poggy` (poggy_core's settings
hub): **/poggy** → **Poggy Scene** → **Scenes**. It lists every scene on the
server with its text, who placed it (name and character id), where, and when.

| Do this | How |
|---|---|
| Fix a scene's text | Click the text and edit it. Colour codes (`~e~`, `~t6~` …) work as in the editor. |
| Delete one scene | The row's **Delete** button. |
| Delete everything one player placed | The row's **Delete all by this player**. You type the scene id to confirm. |
| Clean up old scenes | **Delete all older than…** at the top: a number of days. You type `CONFIRM`. |

Every change shows for every player at once, the same as removing a scene with
**4**, and is printed to the server console with who made it. Only people who
may edit settings in `/poggy` can use the panel.

Scenes do not expire on their own. Placing times are recorded from version
1.3.2; older scenes show no date, and **Delete all older than…** keeps them
unless you choose to delete them too.

---

## Permissions

| Who | Place scenes | Remove own scenes | Remove anyone's scenes |
|---|---|---|---|
| Everyone (Job lock off) | Yes | Yes | No |
| Everyone (Job lock on, Allowed jobs set) | Only jobs in `Config.allowjobs` | Yes | No |
| Jobs in `Config.removejobs` | Yes | Yes | Yes |
| Players in the `admin` group | Yes | Yes | Yes |

- Job names are exact and case-sensitive.
- With Job lock on but **Allowed jobs** empty, everyone can still place scenes.
- The `admin` group name is fixed in the script. poggy_core checks both the account group and the character group.
- Every removal is checked again on the server.

No ACE is needed.

---

## Configuration

Every setting can be changed in game with **/poggy** (Poggy Hub). You can also edit `config.lua` by hand. Restart the script after a change.

### Scenes and permissions

| Setting | Default | What it does |
|---|---|---|
| `Config.scenevisabilitydistance` | `5` | How close (metres) you must be to read scene text and status tags. |
| `Config.sceneprompt` | `true` | The "Press 4 To Edit" / "Press 4 To Remove" text beside a scene, and the 4 key with it. `false` = no text and 4 stays the game's own key; use `/scene edit` and `/scene remove`. |
| `Config.floatingtext` | `true` | Floating text scenes. `false` = players can only put up sign boards; `/scene` opens straight on Sign board. Floating text already placed stays until removed. Sign boards have their own switch, `Config.signs.enabled`. |
| `Config.joblock` | `false` | Only allowed jobs can place scenes. |
| `Config.allowjobs` | `{}` | Jobs that may place scenes while Job lock is on. |
| `Config.removejobs` | `police`, `sheriff`, `marshal` | Jobs that can remove any scene. |
| `Config.denysceneinhideout` | `false` | Blocks `/scene` within 100 m of one fixed hideout spot (1785, -821, 191). |

### Sign boards

| Setting | Default | What it does |
|---|---|---|
| `Config.signs.enabled` | `true` | Sign boards in the Scene Editor. Needs `poggy_scene_props`. |
| `Config.signs.jobs` | `{}` | Jobs that may put up a sign. Empty means everyone who can place a scene. |
| `Config.signs.maxLetters` | `60` | Most letters and symbols on one sign (each is a prop). |
| `Config.signs.maxPerCharacter` | `5` | Most signs one character may have up at once. `0` means no limit. |
| `Config.signs.viewDistance` | `40.0` | How near (metres) a sign must be to be shown. |
| `Config.signs.maxNearby` | `12` | Most signs shown at once; the nearest win. |
| `Config.signs.collision` | `true` | Placed signs and their posts are solid. `false` lets players walk through them. |
| `Config.signs.lights` | `true` | A sign with a lamp or bulbs lights its own face after dark. |
| `Config.signs.preload` | `true` | Fetch the sign props in the background once a character has loaded, so signs appear at once. |

### Commands

| Setting | Default |
|---|---|
| `Config.scenecommand` | `"scene"` |
| `Config.mecommand` | `"me"` |
| `Config.ooccommand` | `"do"` |
| `Config.statuscommand` | `"status"` |
| `Config.stopdisplay` | `"cstatus"` |
| `Config.id` | `"id"` |
| `Config.cash` | `"cash"` |
| `Config.meboxcommand` | `"mebox"` |

### Overhead text (`/me`, `/do`, `/id`, `/cash`)

| Setting | Default | What it does |
|---|---|---|
| `Config.meoverheadduration` | `10` | Seconds the text floats above a character. |
| `Config.meoverheadradius` | `20` | How far away (metres) it can be seen. |
| `Config.meoverheadheight` | `0.0` | Metres to raise the text. `0` leaves it at the character's middle, where it has always been; about `0.9` puts it just above the head. A minus number brings it down. |

### /me box

| Setting | Default | What it does |
|---|---|---|
| `Config.meboxdistance` | `6` | How close (metres) someone must be for their `/me` to reach your box. |
| `Config.meboxtimeout` | `30` | Seconds before the box fades in auto mode. |
| `Config.meboxmaxlines` | `7` | Lines shown before it scrolls. |
| `Config.meboxhistory` | `50` | Messages kept for scrolling back. |
| `Config.meboxdissipateafter` | `300` | Seconds before a message is deleted. |
| `Config.meboxDefaultNameColor` | `"#eeebe4"` | Name colour when the sender's job has none. |
| `Config.meboxJobColors` | law and doctor | Name colour per job. |

### Look and text

| Setting | What it does |
|---|---|
| `Config.sceneColors` | The colour swatches in the editors, in order. Each has a game colour `code`, a `hex` colour for the button and a `title`. |
| `Config.Language` | Player messages and the prefixes for `/do`, `/status`, `/cash` and `/id`. |

`Config.webhook` is in the file but not used: nothing is sent to Discord.

---

## The look

The Scene and Status editors and the `/me` box wear the server's Poggy theme (`/poggy` → Poggy Core → Theme), like every Poggy screen. The text and sign previews keep the game's own colours on every theme.

---

## Troubleshooting

**"Cant place scene in hideout" but I am not near a hideout.**
The same message is shown when Job lock blocks you. Check `Config.joblock` and `Config.allowjobs`.

**I cannot remove someone else's scene.**
Only jobs in `Config.removejobs` and the `admin` group can. Job names are case-sensitive. Server staff can also delete any scene from the Scenes panel in `/poggy`.

**Scenes vanished after a restart.**
Scenes are loaded from the database when the script starts. Check that oxmysql is running and look for `loaded N scene(s) from DB` in the server console.

**Colours look different in the world than in the editor.**
The world uses the game's own colour codes. The editor swatch is only a close match. Adjust `hex` in `Config.sceneColors` to match better.

---

## Files

```
poggy_scene/
├── fxmanifest.lua
├── config.lua          settings and player text
├── README.md
├── client/main.lua     editors, overhead text, /me box
├── client/signs.lua    sign boards: putting them up near the player
├── client/sign_metrics.lua   letter widths and what fits a sign
├── server/main.lua     scenes, statuses, permissions
├── server/hub.lua      the Scenes panel in /poggy
├── sql/install.sql     tables (applied automatically)
├── docs/               Poggy Hub card and help pages
└── ui/                 Scene and Status editors, /me box, the sign symbols' pictures
```
