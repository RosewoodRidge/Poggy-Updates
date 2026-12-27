# Poggy Badge Props

Prop models for **Poggy Badge**: 38 badges and five armbands. Start this resource before
`poggy_badge`, then use a model name below as the `prop` of a badge grade.

```
ensure poggy_core
ensure poggy_badge_props
ensure poggy_badge
```

It is a model pack only: no scripts, and it does not need poggy_core itself (Poggy Badge
does). Add or remove it with a server restart, never `ensure`/`stop` while players are in:
that can crash the game of anyone with a badge in view. Updates come as a new download
from your Cfx portal, not through Poggy Core's updater.

## Badges

| Prop model | What it is |
|---|---|
| `p_poggy_badge_ranger` | Silver star in a ring with cut-outs, "Territorial Rangers" |
| `p_poggy_badge_constable` | Brass shield, "Constable / County" |
| `p_poggy_badge_citymarshal` | Gold seven-point star with ball tips, "City Marshal" |
| `p_poggy_badge_citypolice` | Silver crescent and star, "City Police" |
| `p_poggy_badge_detective` | Gold sunburst oval with a blue band, "Detective / Bureau" |
| `p_poggy_badge_physician` | Silver cross with a red cross, "Physician / Surgeon" |
| `p_poggy_badge_sheriff` | Gold six-point star with ball tips, "County Sheriff" |
| `p_poggy_badge_deputy` | Nickel star in a ring with cut-outs, "Deputy Sheriff" |
| `p_poggy_badge_undersheriff` | Nickel shield with a cut-out star, "Under Sheriff / County" |
| `p_poggy_badge_townmarshal` | Silver five-point star, "Town Marshal" |
| `p_poggy_badge_statemarshal` | Gold shield with an eagle, "State Marshal / Deputy" |
| `p_poggy_badge_policechief` | Gold sunburst with a blue band, "Chief of Police" |
| `p_poggy_badge_commissioner` | Gold eight-point star with a blue band, "Commissioner of Police" |
| `p_poggy_badge_sergeant` | Nickel shield with chevrons, "Police / Sergeant" |
| `p_poggy_badge_jailer` | Nickel oval with crossed keys, "Jailer / County Jail" |
| `p_poggy_badge_bailiff` | Gold seal with scales, "District Court / Bailiff" |
| `p_poggy_badge_bountyhunter` | Dark iron star with a dollar sign, "Bounty Hunter" |
| `p_poggy_badge_railroad` | Brass shield with a locomotive, "Railroad / Police" |
| `p_poggy_badge_conductor` | Wide brass cap plate with a red emblem and a locomotive, "Conductor" (picture in Poggy Badge 1.6.1) |
| `p_poggy_badge_express` | Brass oval with a strongbox, "Express Guard" |
| `p_poggy_badge_gamewarden` | Bronze shield with a pine on green, "Game Warden / State" |
| `p_poggy_badge_indianpolice` | Nickel six-point star, "Indian Police" |
| `p_poggy_badge_doctor` | Gold cross with a staff and snake on white, "Doctor of Medicine" |
| `p_poggy_badge_nurse` | Round nickel pin with a red cross on white, "Nurse / Medical Dept" |
| `p_poggy_badge_undertaker` | Silver oval with a coffin on black, "Undertaker / Coroner" |
| `p_poggy_badge_veterinary` | Brass horseshoe and cross, "Veterinary Surgeon" |
| `p_poggy_badge_mayor` | Gold seal with red ribbons, "Office of the Mayor" |
| `p_poggy_badge_fire` | Brass Maltese cross with ladder and axe on red, "Fire Brigade" |
| `p_poggy_badge_post` | Brass oval with an envelope, "Post & Telegraph Office" |
| `p_poggy_badge_press` | Nickel name plate, "Press" |
| `p_poggy_badge_town_valentine` | Silver shield with a cut-out star, "Valentine / Sheriff" |
| `p_poggy_badge_town_rhodes` | Silver shield with a cut-out star, "Rhodes / Sheriff" |
| `p_poggy_badge_town_strawberry` | Silver shield with a cut-out star, "Strawberry / Sheriff" |
| `p_poggy_badge_town_blackwater` | Silver shield with a cut-out star, "Blackwater / Police" |
| `p_poggy_badge_town_saintdenis` | Silver shield with a cut-out star, "Saint Denis / Police" |
| `p_poggy_badge_town_annesburg` | Silver shield with a cut-out star, "Annesburg / Sheriff" |
| `p_poggy_badge_town_tumbleweed` | Silver shield with a cut-out star, "Tumbleweed / Sheriff" |
| `p_poggy_badge_town_armadillo` | Silver shield with a cut-out star, "Armadillo / Sheriff" |

## Armbands

| Prop models | What it is |
|---|---|
| `p_poggy_armband_medic_s1` … `_s9` | White cloth with a sewn-on red cross |
| `p_poggy_armband_mourning_s1` … `_s9` | Plain black cloth |
| `p_poggy_armband_posse_s1` … `_s9` | White cloth printed "Posse" between two stars |
| `p_poggy_armband_quarantine_s1` … `_s9` | Yellow cloth printed "Quarantine" |
| `p_poggy_armband_press_s1` … `_s9` | White cloth printed "Press" |

An armband goes on an arm bone, and the game cannot scale a prop, so each armband comes in
nine sizes (`_s1` smallest, `_s9` largest; the elbow end is a little narrower than the
shoulder end). In Poggy Badge 1.4.0 or newer, give its grade:

```lua
prop  = "p_poggy_armband_medic_s3",
bone  = "SKEL_L_UpperArm",   -- or SKEL_R_UpperArm
sizes = { "p_poggy_armband_medic_s1", "p_poggy_armband_medic_s2", "p_poggy_armband_medic_s3",
          "p_poggy_armband_medic_s4", "p_poggy_armband_medic_s5", "p_poggy_armband_medic_s6",
          "p_poggy_armband_medic_s7", "p_poggy_armband_medic_s8", "p_poggy_armband_medic_s9" },
```

Players then pick the size that fits their outfit with the editor's Size slider.
