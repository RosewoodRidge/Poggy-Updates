# Poggy Scenes Sign Pack

An expansion for **Poggy Scenes 2.0**: ten more sign boards in three sizes each, in
sixty-four woods and paints, painted faces in sixty-four colours and three more
letterings. It is a pack of 3D prop models with no
settings of its own. Poggy Scenes offers everything in it in the Scene Editor's **Sign board**
mode as soon as it is on the server.

## Installation

Needs Poggy Scenes 2.7.0 or newer and its own sign props (`poggy_scene_props` 1.2.0). Start it
before `poggy_scenes_2`:

```
ensure poggy_core
ensure poggy_scene_props
ensure poggy_scenes_sign_pack
ensure poggy_scenes_2
```

It is a model pack only: no scripts, and it does not need poggy_core itself (Poggy Scenes
does). Add or remove it, or any folder in it, with a **server restart**, never `ensure`/`stop`
while players are in: that crashes the game of anyone with one of its signs in view. Updates
come as a new download from your Cfx portal, not through Poggy Core's updater.

**Updating from 1.1.0 or older:** install Poggy Scenes 2.7.0 first, or together with this pack, never after it:
with an older Poggy Scenes the letters and faces of this version are missing. Delete the old
`poggy_scenes_sign_pack` folder before putting the new one in, then restart the whole server.
Signs already placed keep their look.

## Choosing what to include

The pack is split into six folders under `stream\`. Each folder is one sub-pack, and each
has a labelled picture of what it holds in `examples\`, under the same name.

Every model that is loaded counts against a limit in the game, shared by all your maps and prop
packs, whether a sign uses it or not. Past it, textures go missing or low-detail all over the map.
The whole pack is 762 models (6,216 before 1.2.0), and all of it is on as it comes.

**To leave a part out:** open the pack's `fxmanifest.lua` and put `--` in front of its line, or delete its
folder, then restart the whole server:

```lua
-- data_file 'DLC_ITYP_REQUEST' 'stream/font_tuscan/*.ytyp'
```

Poggy Scenes offers only what is loaded. A new version of the pack brings its own
`fxmanifest.lua`, so make your changes again after installing one.

| Folder | Models | Loaded | What it holds | Picture |
|---|---|---|---|---|
| `stream\signs_shopfront\` | 72 | Yes | Shop shingle, painted plaque, plain panel | `examples\signs_shopfront.png` |
| `stream\signs_street\` | 33 | Yes | Blade sign, sandwich board | `examples\signs_street.png` |
| `stream\signs_grand\` | 93 | Yes | Shop fascia, theatre ribbon, ticket cartouche, inn board, arched tablet | `examples\signs_grand.png` |
| `stream\font_tuscan\` | 188 | Yes | Tuscan lettering: circus and saloon capitals with split serifs | `examples\font_tuscan.png` |
| `stream\font_slab\` | 188 | Yes | Slab lettering: heavy square-serif capitals for shop fronts | `examples\font_slab.png` |
| `stream\font_roman\` | 188 | Yes | Roman lettering: carved inscription capitals for banks and hotels | `examples\font_roman.png` |

A sign already placed with something that is no longer loaded does not come back up until that
sub-pack is back. It is kept in the database, not deleted.

## The boards

Every board is one smooth board (no plank seams) with a moulded edge, in **oak**,
**walnut**, twelve stains or fifty paint colours; its posts match. Inside the edge it takes a
**painted face** in one of sixty-four colours (cream, white, black, oxblood, signal red, bottle green,
navy, teal, mustard and slate first, the rest behind the **+**), or none, to leave the wood showing.
Where a face is worn at the edges, a darker shade of its colour shows. The painted border, mounts and lights of Poggy Scenes work on them as on the
carved boards, where they fit.

| Board | Medium | Big | Extra large | Hangs or stands |
|---|---|---|---|---|
| Shop shingle | 1.15 × 0.95 m | 1.60 × 1.30 m | 2.08 × 1.69 m | Hangs from a bracket or posts |
| Painted plaque (scalloped corners) | 1.20 × 0.80 m | 1.70 × 1.15 m | 2.21 × 1.49 m | Hangs |
| Plain panel | 1.50 × 0.70 m | 2.20 × 1.00 m | 2.86 × 1.30 m | Hangs |
| Blade sign (tall, for a corner) | 0.46 × 1.60 m | 0.62 × 2.30 m | 0.81 × 2.99 m | Hangs |
| Sandwich board | 0.62 × 0.92 m | 0.78 × 1.18 m | 1.01 × 1.53 m | Stands on the ground by itself |
| Shop fascia | 2.80 × 0.52 m | 4.00 × 0.72 m | 5.20 × 0.94 m | On a wall |
| Theatre ribbon | 1.80 × 0.58 m | 2.60 × 0.84 m | 3.38 × 1.09 m | Hangs |
| Ticket cartouche | 1.30 × 0.56 m | 1.90 × 0.82 m | 2.47 × 1.07 m | Hangs |
| Inn board (round ends) | 2.60 × 0.42 m | 3.60 × 0.58 m | 4.68 × 0.75 m | On a wall |
| Arched tablet | 0.90 × 1.25 m | 1.25 × 1.70 m | 1.62 × 2.21 m | On a wall |

Wall boards take a lamp or bulbs but no mount; the sandwich board takes neither. A sandwich
board set to **Both** sides says the same on its back leaf.

## The letterings

Tuscan, Slab and Roman each come in four sizes: Extra large, Large, Medium and Small, in all
sixty-four of Poggy Scenes' colours: fifty-six paints, gilt, silver, copper, brass, bronze, iron, rose gold
and blackened steel. They have the same
characters as the carved boards' letterings: capitals, numbers and `& . , ' ! ? - $ : / #`.

## The props

| Prop model | What it is |
|---|---|
| `p_poggy_sign_<101-130>z` | The boards: 101-120 medium (odd) and big (even), 121-130 extra large. Solid. |
| `p_poggy_sign_<101-130>_face_z` | A board's painted face |
| `p_poggy_sym_z_border<101-130>` | A board's painted border |
| `p_poggy_mount_<101-130>_<bracket/post/posts>` | Mounts (the posts are solid) |
| `p_poggy_light_<101-130>_<lamp/bulbs>` | Lamp and bulbs |
| `p_poggy_ltr_<t/b/c><1-4>z_<code>` | Letters: `t` Tuscan, `b` Slab, `c` Roman |

A name with `z` is one model for every colour: the game takes the colour from a row (0-63) of the model's
palette, set with `SET_OBJECT_TINT_INDEX`. For letters, symbols, borders and faces rows 56-63 are the metals (56 is gilt).

Small props are grouped in drawable dictionaries (`.ydd`) to keep the number of
files down.

## Fonts

The letterings are made from three fonts under the SIL Open Font License 1.1: Rye
(Tuscan), Alfa Slab One (Slab) and Cinzel (Roman). Their licences are in `docs\`.
