# Adding your own emotes

Your emotes go in `Config.CustomEmotes`, either in `config.lua` or on the
**Emotes** tab in `/poggy`. That list is yours: an update never changes it.

The emotes that ship with the script live in `shared/emotes.lua`. That file is
code, so an update replaces it. Do not edit it — anything you put there is lost
on the next update. To change one of those emotes, add a row to
`Config.CustomEmotes` with the same `name` and it will replace the shipped one.

---

## The fields every emote has

| Field | What |
|---|---|
| `name` | What the player types after `/e`. Lower case, no spaces. |
| `label` | The name shown in the menu. |
| `category` | Which category it sits under. It must also be in `Config.Menu.CategoryOrder`, or it will not be shown. |
| `gender` | `"any"`, `"male"` or `"female"`. Only matters while **Match emotes to the character** is on. |
| `kind` | `"scenario"`, `"kit"`, `"anim"` or `"shared"`. The rest of the fields depend on this. |

---

## The kinds

### Scenario

The game plays a world scenario. Easiest to add, and they always loop until
cancelled.

```lua
{ name = "mylean", label = "Lean on a Post", category = "idle", gender = "any",
  kind = "scenario", scenario = "WORLD_HUMAN_LEAN_POST_LEFT" },
```

### Built-in emote

One of the game's own emotes, the same ones the emote wheel plays. They are
identified by a number.

```lua
{ name = "mysalute", label = "Salute", category = "gestures", gender = "any",
  kind = "kit", hash = 901097731 },
```

### Animation

An animation dictionary played on the character. The most control, and the only
kind that can hold a prop.

```lua
{ name = "mystretch", label = "Stretch", category = "gestures", gender = "any",
  kind = "anim",
  dict = "amb_rest@world_human_smoking@male_a@idle_a",
  anim = "idle_a",
  speed = 2.0,       -- how quickly it fades in
  speedX = 2.0,      -- how quickly it fades out
  duration = -1,     -- milliseconds, or -1 to hold until stopped
  flags = 1 },       -- 1 loops, 2 holds the last frame, 49 is upper body only
```

**Flags** are added together. The three worth knowing:

| Flag | What |
|---|---|
| `1` | Loops. Use it with `duration = -1` for anything that should hold. |
| `2` | Holds the last frame when it ends. |
| `49` | Plays on the upper body only, so the player can still walk. |

### Shared emote

Two characters together. The other player is picked from a list and asked first.
Only possible in `config.lua`, not in the `/poggy` form.

```lua
{ name = "myhug", label = "Old Friends", category = "shared", gender = "any",
  kind = "shared",
  dict = "script_re@proposal@accept",
  a = "action_male",            -- the first part
  b = "action_female",          -- the second part
  from = 9.2,                   -- only the end of a long scene, where they hug
  parts = { "Hug them", "Get hugged" },
  place = { x = 0.07, y = 0.95, heading = 170.0 },
  loop = false },
```

| Field | What |
|---|---|
| `dict` | The animation dictionary both halves are in. |
| `a`, `b` | The animations of the two parts. The one who asks has `a` until they press **Switch parts**. `{g}` in it becomes `m` or `f` and `{sex}` becomes `male` or `female`, for that character. A half from another dictionary is written `{ "dictionary", "animation" }`. |
| `loop` | `true` goes on until one of them stops. |
| `from`, `till` | Play only a piece of the animations, in seconds from their beginning. `from = 3.0, till = 9.6` skips the first three seconds and stops after 9.6. Leave out either one for the beginning or the end. With `loop`, only `from` counts, and only the first time round. |
| `steps` | Instead of `a`, `b`, `loop`, `from` and `till`: a list of those, played in order. |
| `cycle` | `true` starts the steps again from the second one when they run out. |
| `parts` | What the two parts are called in the window, `a` first. Without it they are "First part" and "Second part". Not needed when both do the same. |
| `roles` | `"mf"` when `a` is the man's part and `b` the woman's. A woman then starts with `b`. |
| `group` | The group it is listed under in the window: `"close"`, `"dance"`, `"sit"`, `"photo"`, or a name of your own. An emote in a category of your own is grouped by that category. |
| `place` | Where the one with part `b` stands, seen from the one with `a`: `{ x = 0.0, y = 0.7, heading = 180.0 }` is 70 centimetres in front, face to face. |
| `nudge` | Moves the one with part `b` from where they would stand: `{ x = 0.0, y = 0.1, z = 0.0, heading = 0.0 }`. |
| `close` | `true` for a scene where the two touch or lie down. Keeps the game's exact distance and height, and does not drop them to the floor. |
| `seat` | For a scene that is played on a chair. The one with part `a` is put on a free chair close by, and `b` where the scene has them. `{ x = 0.0, y = 0.1, z = 0.5 }` is where the middle of the one sitting is from the seat: right, in front, up. Start with those numbers and change them until it looks right. |

Leave `place` out for the game's own scenes for two: they know where everybody
stands. If the game does not say, the two stand face to face. Give a `place`
when you pair two animations that were not made for each other.

Choose the emote in the shared emotes window to see it with two stand-in characters.

---

## Prop emotes

Add a `prop` block to an animation emote.

```lua
{ name = "mybook", label = "Read a Book", category = "sitting", gender = "any",
  kind = "anim",
  dict = "amb_rest_sit@world_human_sit_ground@read_book@male_a@base",
  anim = "base", speed = 2.0, speedX = 2.0, duration = -1, flags = 1,
  prop = {
      model = "p_journal_open01x",
      bone  = 22798,          -- 22798 is the right hand, 34606 is the left
      x = 0.1,  y = 0.07,  z = -0.08,     -- position, in metres from the bone
      rx = 0.0, ry = 180.0, rz = 70.0,    -- rotation, in degrees
  } },
```

Getting the offsets right is fiddly. Start by copying a shipped prop emote with
a similar prop and nudge the numbers until it looks right. `poggy_animtool`
does this visually, with a live preview and keyframes, and exports the numbers.

`bone` may also be a name. `"PH_R_Hand"` and `"PH_L_Hand"` are the game's own
hold points in each hand, and the game's instruments fit them with no offsets at
all.

For two props at once, make `prop` a list. This is only possible in
`config.lua`, not in the `/poggy` form:

```lua
  prop = { { model = "p_fiddle01x", bone = "PH_L_Hand" },
           { model = "p_bow01x",    bone = "PH_R_Hand" } } },
```

Some of the game's props move by themselves: a concertina's bellows, a trumpet's
valves. They have an animation of their own, made to go with the character's.
Name it in the prop with `dict` and `anim`, and it plays in step with the
emote. It must be as long as the emote's own animation. This too is only
possible in `config.lua`:

```lua
  dict = "ai_gestures@instruments@concertina@seated@120bpm",
  anim = "longs_med_01",
  prop = { model = "p_cs_concertina01x", bone = "PH_R_Hand",
           dict = "ai_gestures@instruments@concertina@seated@120bpm@prop",
           anim = "longs_med_01" },
```

If the prop model cannot be loaded, the emote still plays without it and the
server console says which model failed.

---

## Music

An emote of any kind can play one of the game's own instrument tunes. Everybody
near hears it. Only possible in `config.lua`, not in the `/poggy` form:

```lua
  music = "banjo_upbeat",
```

The names are `banjo`, `concertina`, `fiddle`, `guitar`, `harmonica`, `jawharp`,
`mandolin` and `trumpet`. Add `_upbeat` for lively tunes or `_downbeat` for slow
ones (`trumpet` has no `_downbeat`). A tune is picked by chance, and another
follows when it ends.

Do not add `music` to an emote that uses one of the game's instrument scenarios,
such as `WORLD_HUMAN_SIT_GUITAR`. The game plays those itself.

---

## Where to find animations and scenarios

| What | Where |
|---|---|
| Animation dictionaries and names | <https://alexguirre.github.io/animations-list/> |
| Scenarios, props, ped models and more | <https://github.com/femga/rdr3_discoveries> |
| Built in the game, with a live preview | `poggy_animtool` |

---

## Checking your work

1. Restart the script.
2. Watch the server console. An entry missing a `name`, a `kind`, or the fields
   that kind needs is skipped, and the console says how many were skipped.
3. Open the menu. If your emote is not there, check three things:
   - its `category` is in `Config.Menu.CategoryOrder`
   - its `name` is not in `Config.HiddenEmotes`
   - its `gender` matches your character, or is `"any"`
4. Play it with `/e <name>`.
