# Cuffs, escort, wagons and searching

Everything here needs **Police → Police side** switched on (it is off until
you do), and **Cuffs & search → Cuffs and the lawman's menu**. Each part has its
own switch as well.

## The Lawman's Belt

A lawman does everything from one screen, the **Lawman's Belt**. Open it with
its key (**F10** at first; each player can change it in **Settings → Key
Bindings**), with `/police`, from Poggy Menu (**Police → The Lawman's Belt**),
or with the prompt on a person: stand beside them and hold the **right mouse
button** to focus on them, then press the key shown. Just standing near someone
shows nothing, and somebody who is tied up has no Interact prompt, so the
game's own untie prompt is free: use the key or `/police` for them. Off duty
the Belt opens too, so you can go on duty there. The Belt has four parts:

- **Duty:** on or off duty, your status (◄ ► to change it), your call-sign, and
  your time this shift, pay this shift and hours this week.
- **In front of you:** the name and state of the person nearest you (the
  server picks them; a fellow lawman on duty comes last, however near they
  stand), with a small pink circle on the ground under them that only you see
  (**Beside a person → Circle under the person**), and a button for each thing below. A button you cannot
  use is greyed; one line under the buttons says why (point at a greyed button
  for its own reason).
- **At the office:** the evidence locker, giving property back and the armoury,
  and the holding cells near you.
- **The books:** the Ledger, and for bosses its departments page.

What the server has to say while the Belt is open shows at its foot, not in
the corner of the screen.

## For the lawman

The buttons for the person in front of you:

- **Cuff / Uncuff.** A lawman cuffs anyone. A civilian holding cuffs can only
  cuff someone with their hands up, hogtied or down (turn off *Civilians need
  hands up* to allow anyone).
- **Untie.** Shows when they are tied up with a rope. It takes the rope off;
  cuffs stay on. The game's own untie prompt works too.
- **Leg Irons.** They shuffle and cannot run. Everyone nearby sees a shackle
  on each ankle with a short chain between them, and hears the chain drag
  while the prisoner walks (it stops when they stand still).
- **Escort / Let Go.** You lead the prisoner by the arm. You let go by yourself
  if either of you dies, you mount up, or you end up more than *Break distance*
  apart.
- **Into Wagon / Onto Horse.** The wagon or horse beside you: a free wagon seat,
  or behind the rider on a horse. **Take Out** brings them out, and you lead
  them again.
- **Search.** A short pat-down, then their pockets in the Belt, as tiles with
  each item's picture, name and count. Pick a tile, set how many with ◄ ► and
  press **Seize**: items and weapons go into the **Evidence**
  locker, and are taken through the inventory, so they do not come back when
  the player logs in again. Every seizure is written down for the Ledger.
- **Jail:** every prison and holding cell; see *Jail and holding cells* below.
- **Book them:** opens the Ledger's arrest report with them filled in (when
  the Ledger is on and you may write records).

The old one-per-action commands (`/ppcuff`, `/pplegirons`, `/ppescort`,
`/ppseat`, `/pptakeout`, `/ppsearch`, `/suspect`) are off now. An owner who
wants one back names it under **Beside a person → Commands**.

## At the law office

These are buttons on the Belt, and work only near an office point
(**Offices → Points**; the defaults are the stations of a stock map, move them
onto your own desks):

- **Evidence locker** (power *Process evidence*).
- **Give back property:** with the owner beside you, lists what was seized
  from them as tiles; pick one and press **Give back**. Items and money come back as they
  were. A weapon comes back as the same gun on RSG and QBR; on VORP it comes
  back as a new gun of the same kind with a new serial number.
- **Armoury** (power *Armoury*) opens your department's own shared storage.
  Each department has one.

The old `/evidence`, `/ppreturn` and `/armoury` commands are off; name them
under **Offices and lockers** to bring them back.

## Jail and holding cells

### The Jail button

**Jail** on the Belt opens every place someone can be put, in one list:

- **Prisons:** Sisika, Blackwater and any you add. Whoever is in front of you,
  in cuffs, is taken there at once.
- **Holding cells,** by town, with how many are free. A dot marks the town whose
  cell you stand at. Walk the prisoner into the cell first; a cell out of reach
  is greyed and says so.
- **Held now:** everyone in a prison or a cell, the time they have left, five
  minutes more or less, and **Let out** (press it twice).

Pick the place, the minutes and, for a prison, a reason. The button at the foot
says exactly what it will do. Power: *Jail*, on duty.

### Holding cells

**Hold in a cell** on the Belt (set the minutes with ◄ ►) puts the prisoner
you lead (or the nearest one in cuffs) into the nearest free holding cell; you
must both be close to it. They are kept inside, the hold survives a disconnect,
and they are let out when the time is up. **Let out of the cell** lets them out
early. Power: *Jail*. Set the cells up under **Detain → Cells** (a point, how
far they may walk, and door ids if your door script takes an event); with no
cells listed the Belt says so. The old `/detain` and `/undetain` commands are
off; name them under **Holding cells** to bring them back.

## For everyone

- **Hands up:** its key (**K** at first; each player can change it in
  **Settings → Key Bindings**), `/handsup`, and Poggy Menu's wheel. Civilians
  have no Belt.
- **Cuffs as items:** anyone holding the **handcuffs** item can cuff, lawman or
  not (turn off **Cuff → Allow civilians** to keep cuffs to the law). Anyone
  holding the **handcuffkey** item can uncuff.
- **Lockpick:** use a lockpick from your satchel beside someone in cuffs. It
  takes a few seconds, you must both stay close, and the server rolls the
  chance (**Lockpick → Chance**); a failed pick may break.

## Coming from vorp_police

The cuff and key items (`handcuffs`, `handcuffkey`) and civilian cuffing match
vorp_police, so your items keep working, and a lawman cuffs anyone, as before.
One difference is deliberate: a **civilian** holding cuffs can only cuff someone
with their **hands up, hogtied or down** (**Cuff → Civilians need hands up**), so
cuffs bought at a store are not a griefing tool.

## Leg irons: the look and the sound

Under **Restraint → Leg irons** you choose the shackle model, whether the chain
between the ankles shows, and how loud the chain is and how far it carries
(*Heard up to*, 15 metres at first). Everyone within that distance hears it,
the prisoner included, louder the closer they stand and from the prisoner's
side. Each player's own game draws the shackles, so they cost the network
nothing. If the game will not draw the chain, the shackles show without it.

To fit the shackles differently, turn on **Shackles fitting command** and type
`/pp_shackletest 3 0 0 0 90 0 0` (model 1 to 5, then position in metres and
turn in degrees). Only you see the test pair. The console prints the lines to
paste into `config/police.lua` under `LegIrons.Visual`; `/pp_shackletest off`
takes them off. Turn the command off again when you are done.

## Fair play, by design

The lawman's game never says who to cuff: the server finds the nearest person
itself and measures the distance from its own positions. Cuffs are kept by the
server, so they stay on through a disconnect and go back on at login, and a
game that takes them off by itself has them put back. A disconnect while cuffed
or led is written down. Friends cannot cut a cuffed prisoner loose.

A cuffed person who dies and respawns somewhere else is freed (**Release on
respawn**); one revived where they fell keeps the cuffs on.

## Staff

ACE `poggy_police.admin`, or a framework admin:

- `/ppfree <id|me>` frees a player from every restraint, a holding cell and
  jail included.
- `/ppstaffcuff <id|me>` cuffs or uncuffs a player from anywhere, without the
  usual checks.
