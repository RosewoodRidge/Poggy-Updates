# Adding a transformation

Every card in the `/transform` menu is one row in the **Transformations** list.

## Add one

1. Open **Transformations** and choose **Add transformation**, or duplicate a
   similar one (duplicating a wolf keeps its attacks and emotes).
2. Give it a unique **Id**, such as `my_wolf`.
3. Set the **Name** players see on the card.
4. Set the **Ped model**, such as `A_C_Wolf` or `cs_dutch`.
5. Pick a **Category**. It decides the menu tab.
6. Save and restart the script.

## Card art

Put a PNG in `ui/images/` and type its file name into **Card image**. Art
around 300 x 200 or larger looks best. With no file, the card shows a category
icon, so a missing image is never broken.

## Lock it behind a job

Type a job name into **Job lock**. Only that job sees the card. Leave it empty
for everyone. Admins always see every card.

Only one job per entry. To offer the same animal to two jobs, add it twice
with different ids.

## Make it bigger

**Size** scales the ped: `1.0` is normal, `1.5` is half as big again. The
legendary animals use `1.3` to `1.5`.

Admins can also pick a size for themselves with the **Size** row in the menu,
for any card, ped model or character: 1 to 5, where 5 is one and a half times
normal. It is used instead of the card's own **Size**. **Biggest size** and
**Each size adds** on the Access & permissions tab change that.

## Pick its color

Many animals come in several colors. **Color** picks one by number, counted
from `0`; the parrot has `0` to `2`. Leave it empty for a random one each time.

Players can also pick a look themselves: clicking a card shows every look the
animal has, as pictures, and the one they click is the one they become. They
can change it later with **Change look** in the menu. Other players see the
same look. Then **Color** is only the look **Transform** gives them.

- A card with a **Job lock** never offers a choice: everyone with that job gets
  its **Color** and nothing else.
- **Players pick a look** on a card, set to `false`, keeps that card to one look.
- **Looks** on the General tab turns the choice off for every card, or the
  pictures (then the looks show as numbers).

The pictures are shown straight from RedLookup's picture site; nothing is
downloaded or kept on your server. A card's own **Card image** is used only when RedLookup has no picture. A
look with no picture there is left out.

## Let it attack

Turn on **Can attack** and fill in the **Basic attack animation**, **Reach**,
**Knockback** and **Damage**. Copying a similar animal is the quickest way to
get working animation names. See **Tuning animal attacks** for the rest.

## Emotes

Add rows to **Emotes**. Each has a **Command** (the word after `/ae`), a name,
**Loops** (plays until `/ae stop`) or not (plays once), and what to play:

- **Game scenario**: one of the game's animal behaviours for that species, such as
  `WORLD_ANIMAL_WOLF_HOWLING` or `WORLD_ANIMAL_DOG_BEGGING`. It plays the whole
  thing with its sound, so a howl is heard. Only the species' own scenarios work.
- **Animation**: a dictionary and a name. Used when there is no scenario, or when
  the scenario does not start on that model.

Copying the emotes of a similar animal is the quickest way to get working names.
