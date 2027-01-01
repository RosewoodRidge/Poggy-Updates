# Poggy Emotes

An emote menu for RedM with over 390 emotes, a search box that actually
finds things, favourites saved per character, and a stand-in character who acts
each emote out before you commit to it.

---

## Contents

1. [Features](#features)
2. [Requirements](#requirements)
3. [Installation](#installation)
4. [Commands and keys](#commands-and-keys)
5. [Using the menu](#using-the-menu)
6. [Categories](#categories)
7. [The Nearby tab](#the-nearby-tab)
8. [Shared emotes](#shared-emotes)
9. [Adding your own emotes](#adding-your-own-emotes)
10. [Hiding emotes](#hiding-emotes)
11. [Configuration](#configuration)
12. [Database](#database)
13. [Translations](#translations)
14. [Upgrading from another emote script](#upgrading-from-another-emote-script)
15. [Troubleshooting](#troubleshooting)

---

## Features

| Feature | What it does |
|---|---|
| **Nearby** | The first tab is not emotes: it is what you can do with what is around you. Sit on that chair, stand at the bar, lean on that railing, pump that water. Pick one and your character walks over and does it. |
| **390+ emotes** | Scenarios, animations and the game's own built-in emotes, sorted into ten categories. |
| **Shared emotes** | Hugs, kisses, dances and photo poses for two. Pick one, choose who does what, pick somebody near you, and they are asked: Y or N. Nothing plays without a yes. |
| **Instruments** | Banjo, concertina, double bass, fiddle, guitar, harmonica, jaw harp, mandolin, trumpet and washboard, in the character's hands. They play the game's own tunes, heard by everybody near; the game has none for the double bass and the washboard. |
| **Search** | Type any part of a name. The search looks across every category at once, not just the one you have open. |
| **Favourites** | Star the ones you use. They are saved to your character and are there when you come back. |
| **Recent** | The emotes you played last, newest first, so the one you want is usually one click away. |
| **Watch it first** | A ▶ button in front of every emote plays it on a stand-in character beside you, props and all, without closing the menu. Only you see it. |
| **Props that let go** | Props are put away on every path out: cancelling, dying, mounting, swimming, playing something else, or the script restarting. That includes the props the game itself hands out, like the guitar. |
| **Ragdoll key** | `Z` drops your character limp on the ground, `Z` again lets them get up. With a cooldown so it cannot be spammed to dodge a lasso. |
| **Props filter** | One button narrows any category, or a search, to the emotes that put something in your hand. |
| **Keep menu open** | A switch at the bottom of the menu. On, the menu stays up while you play emotes; each player's choice is remembered. |
| **Keyboard driven** | Arrows to move, Enter to play, Esc to close, and typing anywhere jumps to the search box. |
| **Owner editable** | Add your own emotes, re-label or re-time the shipped ones, and hide the ones you do not want, all from `config.lua` or `/poggy`. |

---

## Requirements

| Resource | Why |
|---|---|
| `poggy_core` | Required by every Poggy script. Must start first. |
| `oxmysql` | Stores each character's favourites and recent emotes. |

---

## Installation

1. Put the `poggy_emotes` folder in your server's `resources` folder.
2. Add this line to `server.cfg`, **after** `ensure poggy_core`:
   ```
   ensure poggy_emotes
   ```
3. Restart the server.

There is no SQL to import. poggy_core creates the table the first time the
script starts.

---

## Commands and keys

| Command | Who | What it does |
|---|---|---|
| `/emotes` | Everyone | Opens the emote menu. Typing it again closes it. |
| `/e <name>` | Everyone | Plays one emote straight away, e.g. `/e wave`. A shared emote, e.g. `/e hug`, opens the shared emotes window on it. On its own it opens the menu. |
| `/es` | Everyone | Opens the shared emotes window. With a name, e.g. `/es hug`, that emote is already chosen. |
| `/ec` | Everyone | Stops the emote and puts away any prop. |
| `/ragdoll` | Everyone | Drops your character limp. Again to get up. |

| Key | What it does |
|---|---|
| `End` | Opens and closes the menu. |
| `Backspace` | Stops the emote and puts away any prop. Works at any time, including while riding. |
| `Y` / `N` | Answers when somebody offers a shared emote. |
| `Z` | Ragdoll. Press once to drop, press again to get up (after 2 seconds, by default). Not a key to hold. Does nothing while the chat box is open. |

RedM has no in-game rebinding screen, so both keys are set in `config.lua` and
are the same for every player. Change them under `Config.Keys`, or in `/poggy`
on the General tab.

The open key is read straight from the keyboard, which is how it can be a key
the game has no control for, like `End`. `Config.Keys.OpenMenuControl` adds a
game control as well, for controller players.

All three command names are configurable too, so `/e` can be `/emote` or
anything else that does not clash with another script.

---

## Using the menu

| Action | How |
|---|---|
| Find an emote | Start typing. The search looks at both the shown name and the `/e` name. |
| Play it | Click the name, or move to it with the arrow keys and press Enter. |
| Watch it first | Click the **▶** in front of the name. The stand-in character acts it out and the menu stays open. Hovering a row, or moving to it with the arrow keys, does the same. |
| Star it | Click the star on the right of the row. |
| See only prop emotes | **Props only**, beside the search box. It narrows whatever is showing. |
| Play several in a row | Flip **Keep menu open** at the bottom. The menu stays up after each emote, and the switch is remembered. |
| Change category | Click one on the left, or use the left and right arrow keys when the search box is empty. |
| Stop an emote | The **Stop emote** button, `Backspace`, or `/ec`. |
| Close | `Esc`, the `×`, or `End` again. |

The menu opens on the first category that has anything in it, so a player who
has never starred an emote does not land on an empty Favourites tab.

Emotes marked **PROP** put something in your character's hand.

---

## Categories

Ten ship with the script, plus three the script builds for each player:

| Category | What is in it |
|---|---|
| Nearby | What the player can do with the things around them right now. See [The Nearby tab](#the-nearby-tab). |
| Favourites | The emotes that player starred. |
| Recent | The emotes that player played last. |
| Gestures & Reactions | Waves, claps, points, insults, greetings. |
| Conversation | Talking, listening, nodding, arguing. |
| Idle & Leaning | Standing about, leaning on walls, rails and posts. |
| Sitting & Laying | Sitting on the ground, laying down, reading. |
| Working | Sweeping, chopping, repairing, feeding animals. |
| Eat, Drink & Smoke | Bottles, coffee, stew, cigarettes and cigars. |
| Instruments | Banjo, concertina, double bass, fiddle, guitar, harmonica, jaw harp, mandolin, trumpet and washboard. |
| Dance | Dancing, including the fire and sword dances. |
| Injury | Limping, clutching wounds, collapsing, passing out. |

Which categories appear, and their order, is `Config.Menu.CategoryOrder`.
Remove one to hide it and every emote in it. Instruments is hidden with
`Config.Menu.Instruments` instead. Emotes for two are not in a category of the
menu: they have [a window of their own](#shared-emotes).

---

## The Nearby tab

Chairs, benches, bars, pianos, water pumps, stoves, campfires and railings
all carry **scenario points**: the spots the game's own NPCs sit, stand and
work at. The Nearby tab asks the game which points are around the player and
lists them as actions, grouped by the thing they belong to, closest first:

```
CHAIR - 1.2 m
  Sit down
  Sit and drink
  Sit at the table
SPOT - 2.4 m
  Stand at the bar
WALL - 0.6 m
  Lean back on the wall
  Lean on the wall (left side)
```

Pick one and the character walks over, turns, and plays the enter animation
the way an NPC would. Nothing is teleported. `Backspace`, `/ec` or **Stop
emote** ends it, whether the character is still walking or already sitting.
Any prop the game handed out on the way (a broom, a pitchfork, the hay on it)
is put away with it, and one the exit animation dropped on the ground is
removed too.

With the mouse off the menu the player keeps their controls and can walk
about with the menu open; the list follows them. Over the menu, the game gets
no input. There is no preview character on this tab. A dev (an admin, or
anyone with the ACE `poggy_emotes.nearby.block`) sees an `×` on every row:
click, choose **Here only** or **Everywhere**, and that action is off the tab
for everyone. The block is written into `Config.Nearby.Blocked` in
`config.lua`, so it survives updates and ports with the file. That is how the
scenarios that are broken in custom-built areas get found and removed in play.

Two config lists add actions for things the game has no point for:
`Config.Nearby.Keywords` (a scenario for any prop whose model name contains a
word: lean on any barrel, rummage in any crate, knock on any door) and
`Config.Nearby.Wall` (a wall found beside the player). Everything is under
`Config.Nearby`, and in `/poggy` on the Nearby tab. The help page **The
Nearby tab** covers naming, hiding and adding actions.

---

## Shared emotes

Shared emotes, for two people, have a window of their own. The big button at the
top of the menu opens it, and so does `/es`.

1. Pick an emote. Two stand-in characters act it out, and the one with the ring
   is you.
2. Choose your part. When you propose, you are the one proposing until you press
   **Switch parts**. Some emotes are the same for both, so there is nothing to
   choose.
3. Pick a person under **Who with?**. The people close to you are listed, closest
   first, and a ring on the ground shows which person a name belongs to.
4. They see your name, the emote, what their part would be, and two keys: `Y` and
   `N`. On a yes they walk up to you and both characters start together.

The star adds an emote to the same Favourites as every other. The menu's search
finds shared emotes too.

**On a chair.** An emote that is played sitting, such as Cuddle on a Chair, looks
for a free chair, bench or couch within 4 metres. The one whose part is to sit
goes there first; that is you, until you switch parts. A bench or couch with room
for two goes before a single chair. If there is none, it plays where you stand.
Sit Together and Doze Off Together are played on the ground, not on a chair.

It ends for both when either one stops it (`Backspace`, `/ec`), walks off, or
starts another emote.

A no, or no answer within 15 seconds, means nothing happens. After a no the same
player cannot ask that person again for 30 seconds. `N` counts when it is tapped,
not when it is held, because it is also the key players hold to talk. Neither key
does anything while the player is typing in the chat.

People who cannot be seen (staff looking on unseen) are not in the list.

The settings are under `Config.Shared`, and in `/poggy` on the Shared tab.

---

## Adding your own emotes

Put them in `Config.CustomEmotes` in `config.lua`, or add them from the Emotes
tab in `/poggy`. An update never touches that list.

```lua
Config.CustomEmotes = {
    { name = "salute", label = "Salute", category = "gestures", gender = "any",
      kind = "kit", hash = 901097731 },
}
```

Giving a custom emote the same `name` as one that ships replaces it, which is
how you re-label, re-categorise or re-time a shipped emote without editing code.

Full instructions, including prop emotes, shared emotes and where to find
animation names, are in `docs/help/adding-emotes.md`.

---

## Hiding emotes

```lua
Config.HiddenEmotes = { "pee", "vomitkneel" }
```

A hidden emote is gone from the menu **and** from `/e`, so a player who knows
the name still cannot play it. Use the name in brackets in the menu, not the
label.

---

## Configuration

Everything is in `config.lua`, and every setting is in `/poggy` with a tooltip.
The ones most worth knowing:

| Setting | What it does |
|---|---|
| `Config.Behaviour.CancelOnMove` | Ends the emote when the player walks off. On by default. |
| `Config.Behaviour.AllowWhileMounted` | Lets emotes play on a horse or wagon. Off by default: most animations look broken mounted. |
| `Config.Behaviour.HolsterWeapons` | Puts weapons away before an emote starts. |
| `Config.Music.Enabled` | Lets the instrument emotes be heard, by everybody near. On by default. |
| `Config.Music.Distance` | How far away the music is heard, in metres. 40 by default. |
| `Config.Shared.Enabled` | Shared emotes, with their button, window and command. On by default. |
| `Config.SharedCommand` | The command that opens the shared emotes window, `es`. `""` turns it off. |
| `Config.Shared.FindChair` / `ChairDistance` | For emotes played on a chair: look for a free one first (on by default), and how far away it may be (4 metres). |
| `Config.Shared.Distance` | How close somebody must be to be asked, in metres. 5 by default. |
| `Config.Shared.AnswerSeconds` / `DeclineWait` | How long the question stays up (15 s), and the wait before asking the same person again after a no (30 s). |
| `Config.Shared.ShowCharacterNames` | Character names in the list and the question. Off shows the player's number instead. |
| `Config.Shared.YesKey` / `NoKey` | The keys that answer, `Y` and `N`. One letter or digit each. |
| `Config.Ragdoll.Enabled` / `Key` | The ragdoll key: on or off, and which key. |
| `Config.Ragdoll.MinSeconds` / `Cooldown` | The least time down before the key lets you up (2 s), and the wait before you can drop again (3 s). |
| `Config.Menu.StayOpenAfterPlay` | Where the **Keep menu open** switch starts for a new player. After that it is the player's own choice. |
| `Config.Menu.FilterByGender` | Hides emotes built for the other gender. |
| `Config.Menu.RecentCount` | How many recent emotes to remember. 0 turns Recent off. |
| `Config.Preview.Enabled` | The stand-in preview character. |
| `Config.Preview.OffsetRight` / `OffsetForward` | Where the preview stands, in metres. |

---

## Database

One table, `poggy_emotes_player`: one row per character holding two lists, the
emotes they starred and the ones they played last.

poggy_core creates it when the script starts, so there is nothing to import. To
manage it yourself instead, set `PoggyCoreConfig.Sql.AutoInstall = false` in
`poggy_core/config.lua` and import `sql/install.sql`, or run
`poggycore sql install poggy_emotes` in the server console.

---

## Translations

Every word a player sees is in `translations.lua`, including the menu itself and
the category names. Copy the `["en"]` block, rename it, translate it, and put
its name in `Config.Language`.

---

## For other scripts

Client exports, for a hotbar or a menu of your own:

| Export | What it gives |
|---|---|
| `GetEmotes()` | `{ categories = { { key, label } }, emotes = { { name, label, category, favourite, shared, once } } }`: what this player sees in the menu, in its order. Empty while they have an animal's body. |
| `GetEmoteState()` | `{ playing, revision }`. `playing` is the name of the emote that is going, or nil. Ask as often as you like, and call `GetEmotes` again only when `revision` is another one. |
| `PlayEmote(name)` | The same as `/e name`, messages included. A shared emote opens its window. True when it started. |
| `StopEmote()` | The same as `/ec`, without a message. |

```lua
exports.poggy_emotes:PlayEmote('wave')
```

---

## Upgrading from another emote script

If you ran **js_emotes**, your players' favourites come across on the first
start: the old `emote_favorites` table is read once and folded into the new one.
The old table is left exactly as it is, so nothing is lost.

`/e <name>` keeps working for every emote name that script used, so players do
not have to relearn anything and existing macros keep working.

More in `docs/help/upgrading.md`.

---

## Troubleshooting

| Problem | Cause |
|---|---|
| **The menu does not open.** | Check the server console: it says if `Config.Keys.OpenMenuKey` is not a key it knows, or if this RedM build cannot read the keyboard directly. `/emotes` always works. |
| **An emote does nothing.** | The animation dictionary is not in your game build, or a custom emote has a typo in `dict` or `anim`. The server console says which. |
| **A prop is stuck in someone's hand.** | Press `Backspace` or type `/ec`. If it happens repeatedly, please report it: every path out of an emote is supposed to clean the prop up. |
| **The preview character is missing.** | `Config.Preview.Enabled` is off, or `Config.Preview.Model` is not a valid ped model. The server console says if the model failed to load. |
| **The preview stands in a wall.** | Move it with `Config.Preview.OffsetRight` and `OffsetForward`. |
| **An emote is in the wrong category.** | Add a row to `Config.CustomEmotes` with the same `name` and the category you want. |
| **Two characters do not line up in a shared emote.** | On uneven ground they can stand a little apart or at different heights. Try it on flat ground. For one of your own, set `place`. |
| **A chair is not found, or somebody sits beside it.** | A chair must be free, upright, and within `Config.Shared.ChairDistance`. A bench or couch fits two best: on a single chair the second person has nothing under them. |
| **Emotes stop the moment a player moves.** | That is `Config.Behaviour.CancelOnMove`. Turn it off to make emotes hold. |
