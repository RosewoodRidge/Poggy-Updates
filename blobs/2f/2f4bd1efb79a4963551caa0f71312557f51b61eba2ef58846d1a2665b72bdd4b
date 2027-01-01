# Poggy Police & Witnesses

NPC witnesses who see a crime, run for the law, and can be chased, paid off,
scared quiet or silenced for good; and a designer where you make your own crime
events, set off by the game, another script, a place or a command.

Runs on **VORP, RSG and QBR** through poggy_core (0.25.0 or newer).

It also carries a full **police side**: departments and ranks, duty and duty
pay, cuffs, escort and searching, lockers and holding cells, the **Sheriff's
Ledger** (the records book, and the Medical Register for doctors) and the
**MDT on poggy.app**. Each of the three is **off until you switch it on**, so a
server that only wants witnesses changes nothing. See **The police side** below.

---

## Install

1. Put `poggy_police` in your resources, after `poggy_core` and `oxmysql`:
   ```
   ensure poggy_core
   ensure poggy_police
   ```
2. Start the server. The tables are made for you (`sql/install.sql`, nothing to
   import), and the built-in events are ready.
3. Give yourself the designer:
   ```
   add_ace group.admin poggy_police.designer allow
   ```
   Framework admins may use it without the line.
4. Coming from Witnesses 1.x? Read **Moving from Witnesses** below first.

---

## How it works

A crime is an **event** with a fixed id: `shooting`, `hijacking`,
`bank_vault_breach`. The script ships fourteen:

| Event | Set off by | On |
|---|---|---|
| `shooting` | a gun fired in town | yes |
| `threatening` | a gun held on someone | no |
| `melee` | a fight | no |
| `lasso` | lassoing someone | no |
| `trampling` | riding someone down | no |
| `hijacking` | stealing a horse or wagon | yes |
| `hostage` | riding with a hogtied person | yes |
| `looting` | going through a body's pockets | no |
| `poaching` | killing a protected animal | no |
| `call_police` | `/callpolice` | yes |
| `call_doctor` | `/calldoctor` | yes |
| `call_undertaker` | `/undertaker` | yes |
| `call_train` | `/calltrain` | yes |
| `drug_sale` | a local reporting a sale to Xakra's NPC drug selling | yes |

When an event happens:

1. **The server decides** it happened (the game's detectors, zones and a
   player's own game may only *propose*, and only for themselves).
2. The event's conditions are checked: hours, towns, exempt jobs (on-duty
   lawmen by default), the least law on duty, cooldowns.
3. **Witnesses**: townsfolk near the crime who could see (or hear) it may
   notice. They flinch, then run, cower or put their hands up.
4. The suspect can **stop** them: kill them, scare them with a gun held on
   them, or pay them (a hold prompt, "Pay to forget"). The server rolls every
   chance and takes the money.
5. A witness who gets away **reports** it, never sooner than the event allows.
   The law hears after a delay (at once, by messenger or by telegraph), and is
   given an **area**, not the spot. Each further witness narrows it; reports of
   the same crime close together become one call.
6. With no lawman on duty, the **NPC posse** can ride out (off by default).

The lawman's alert says what the witness saw: "A shopkeeper heard shots in
Valentine. The one seen was a man in a long coat carrying a rifle. Rode off on
a black Arabian." The description gets vaguer with distance, the night and a mask.

---

## The police side

Three switches, all off as shipped (in `/poggy` → **Police & Witnesses**, or in
`config/`):

| Switch | What it turns on | Needs |
|---|---|---|
| **Police → Police side** (`Config.Police.Enabled`) | departments, ranks, duty, cuffs, search, lockers, cells | nothing else |
| **Ledger → The Sheriff's Ledger** (`Config.Ledger.Enabled`) | the records book at desks and with `/mdt` | the police side |
| **Website → Send the Ledger to poggy.app** (`Config.Web.Enabled`) | the MDT in a browser | the Ledger, a key in server.cfg, one console command |
| **Records Office** (`Config.Police.Records.Enabled`, on) | a clerk's desk: change of name, public records requests, who answers them | the police side |

Restart poggy_police after changing one.

- **Departments and duty.** The first start makes a Sheriff's Office and The
  Bench (on RSG and QBR also one office per law job). Whoever wears an office's
  job is an officer; their grade picks the rank, and each rank has its own
  powers and pay. The Lawman's Belt clocks in, with statuses, call-signs, a duty card,
  timesheets and duty pay (from new money or the office's Poggy Banking
  account). Scripts written for vorp_police keep working: point them at
  `poggy_police`. Coming from vorp_police, the first start reads its config
  (even with it stopped) and makes its departments and ranks here, with the
  same pay per hour and hiring rules; a character's job label (COMMISSIONER,
  CHIEF MARSHAL, ...) picks their rank, as in vorp_police.
  `policeimport vorp_police [dry]` in the console runs it again.
- **The Lawman's Belt.** One screen for a lawman, opened with its key (F10 at
  first; each player can change it in Settings → Key Bindings), `/police`, Poggy
  Menu or the prompt you get by focusing (right mouse button) on the person
  beside you. Duty (on and off, status, call-sign, hours
  and pay), the person in front of you, the office, and the Ledger.
- **Cuffs, escort, search.** From the Belt: cuff, leg irons, lead them, put them
  in a wagon or on a horse, search their pockets and seize things into the
  evidence locker. Every check is made by the server; a button you cannot use
  says why. Civilians can cuff with the handcuffs item (you can turn that off),
  and a lockpick can open cuffs. Leg irons show on the ankles for everyone, with
  a chain between them that people nearby hear while the prisoner walks.
- **At the office.** From the Belt, near an office point: the evidence locker,
  giving seized things back, and the armoury (each office's own storage). Hold a
  prisoner in a holding cell for a few minutes, or send them to a prison, all
  from the Belt's one **Jail** button (`Config.Police.Jails` and
  `Config.Police.Detain.Cells` in `config/police.lua`).
- **The Sheriff's Ledger.** Reports, booking with sentences the server works
  out from the statute book, fines (paid into the office's bank account in
  Poggy Banking), warrants signed by a higher rank or a judge, circulars,
  cases, statements and the Register of Persons. The statute book is grouped
  and coloured by category, most severe first, with sentencing modifiers
  (attempt, aiding ...) and laws whose sentence is a Commissioner's decision;
  bring in your own penal code from a JSON file or a web address. Open it at an office desk,
  with `/mdt`, or in the field as the Case Book. Medical offices get the
  Medical Register. Deleting archives a record; removing one for good is off
  unless you allow it.
- **The SOP.** Standard Operating Procedures, in the Ledger, the Case Book and the
  MDT on poggy.app: searchable, already written, with ranks and powers read from
  your own setup. Admins change it in game: a form (server name, years, who
  signs), the words of each section, and **Roles**, which is the one place to
  change your police offices, jobs and ranks. Renaming a job there changes it in
  poggy_core and every Poggy script that names it. See the help page *The SOP
  and the police jobs*.
- **The MDT on poggy.app.** The same records in a browser for your lawmen and
  doctors. Your server stays in charge and checks every action as the
  character, with the same powers as in game. Nothing leaves your server until
  you switch it on.

The help pages in `/poggy` walk through each part: *Departments, ranks and
duty*, *Cuffs, escort, wagons and searching*, *The Sheriff's Ledger and the
Medical Register* and *The MDT on poggy.app*.

---

## The designer

`/witnessdesigner` (or `/poggy` → **Police & Witnesses** → **Crime events** →
*Open the designer*). Every event, as cards:

- **When**: what sets it off: another script, a player's game, another
  script's event (with presets for ox_doorlock, vorp_doorlocks, bcc-doorlocks
  and more when they run), a zone ("armed in the bank after 22:00"), a game
  detector, or a command.
- **If**: hours, towns, exempt jobs, the least law on duty, cooldowns.
- **Witness**: the chance, the radius, sight or hearing, how many, how they
  report (run, walk to the telegraph office, or shout), how long it takes,
  whether they can be killed, scared or bribed and for how much.
- **Then**: who is alerted (jobs, grades, on duty only), the title and the
  message, the blip, the sound, what the suspect is told, the NPC posse:
  how hard, its own chance to ride, how many lawmen, and whether it waits
  for no law to be on duty.
- **After**: a suggested bounty and fine, the statute.

**Test fire** runs the event where you stand: the witnesses are real, the alert
comes to you only. **Copy call** gives the one line another script needs.
Events are shared as JSON (Export / Import).

Texts use placeholders: `{sex} {build} {hat} {coat} {mask} {weapon} {horse}
{direction} {time} {town} {place} {witness} {code} {label} {extra.<name>}`.
`{a:coat}` adds "a" or "an". A `[bracketed part]` disappears when a value in it
is missing, so a lawman never reads a raw `{coat}`.

---

## Reporting a crime from another script

In your script's **server** code, where the crime happens:

```lua
exports.poggy_police:Report('bank_vault_breach', { suspect = src, extra = { bank = 'Valentine' } })
```

Make an event with that id in the designer first. `extra` fills
`{extra.bank}` in its texts. Poggy scripts can use poggy_core instead:
`Poggy('law.report', { event = 'bank_vault_breach', src = src })`.

From **client** code, only for events that allow "a player's game":

```lua
exports.poggy_police:ReportLocal('picked_lock', { extra = { door = 'Rhodes gunsmith' } })
```

The server checks the player's real position, the event's zones and a limit of
six a minute. A player's game can only ever report *itself*.

To send someone to jail from another script (a bounty turned in, say):

```lua
local ok, why = exports.poggy_police:Jail(src, 30, 'Bounty turned in')
```

It uses the same jail as the Ledger and answers `false` with a reason when no
jail takes them.

Everything else (every export, the server events you can listen to) is in
`shared/api.lua`, which stays readable.

### Xakra's NPC drug selling

`xakra_sellnpc` tells the law by running the command in its
`Config.ExecuteCommand` (`drugsaleaasuydikhjg` as it ships) when a local
turns a buyer down and reports them. The built-in `drug_sale` event answers
that command: on-duty lawmen get the call as usual, and when no lawman is on
duty three NPC lawmen ride out half the time. Change the chance, the number
or the command in the designer; if you changed `Config.ExecuteCommand`, put
the same name on the event. Xakra's `JobsRequired.Amount` must be `0`, or
nobody can sell while no lawman is on duty and the posse never has a reason
to ride.

---

## Moving from Witnesses 1.x

1. Update `poggy_witnesses` to **1.4.1** or newer (it can hand over jail
   sentences).
2. Start `poggy_police` **once with `poggy_witnesses` still running**. While
   both run, the witness engine here stays off (so nothing is reported twice),
   and on that start:
   - your `Config.Checks`, their `Config.Alerts` rows, `CrimeSeverity` and
     `EngagedCrimes` become the built-in events' settings;
   - every other alert row becomes an event. Rows 1.x gave a cooldown
     (`/callpolice`, `/pd` ...) stay player commands; the hidden script
     commands become events other scripts call by their old name through
     `TriggerAlertForPlayer`, and no longer as a chat command anyone could type;
   - jail sentences are copied into the database.
3. Remove `ensure poggy_witnesses` and restart.
4. Open `/poggy` → **Police & Witnesses** → **From Witnesses 1.x**: it lists
   what was brought over and each setting to copy by hand (your towns, law
   jobs, duty script and posse settings live in `config/`).

Scripts that call `exports.poggy_witnesses:<name>` change one word:
`poggy_witnesses` → `poggy_police`. The names, arguments and answers are the
same, and the server events 1.x fired as `poggy_witnesses:on<Name>` fire as
`poggy_police:on<Name>`. The player commands keep their names.

---

## Commands

| Command | Who | What |
|---|---|---|
| `/witnessdesigner` | ACE `poggy_police.designer` or admin | the event designer |
| `/witnesstest <id> [law]` | ACE `poggy_police.designer` or admin | test an event where you stand |
| `/callpolice` `/calldoctor` `/undertaker` `/calltrain` | everyone | built-in call events (`/alertundertaker` too); the caller gets a card saying word was sent, or that nobody is on duty |
| your own call command | you decide | `exports.poggy_police:PlayerCall(src, call)` sends a call like `/calldoctor` to the players your script names; it never reaches the law or the Ledger (`shared/api.lua`) |
| `/telegrams` | lawmen, at an office | read the telegram alerts waiting there |
| `/clearalerts` `/cleanalertblips` `/clearwaypoint` `/clearmarker` | everyone | tidy your map |
| `/witnesscheck` `/policedescribe` `/policenative` `/policezones` | everyone | checks, written to F8 |
| `/witnessduty` | console, ACE `command.witnessduty` | who is on duty, and why |
| `/jail` `/unjail` | console, ACE `command.jail` | the default prison (`/witnessjail` `/witnessunjail` when another police script has a `/jail`) |

With the police side on (every name can be changed in `config/police.lua`):

| Command | Who | What |
|---|---|---|
| `/police` (and its key, F10 at first) | lawmen | the Lawman's Belt: duty, the person in front of you, the office, the Ledger |
| `/handsup` (and its key, K at first) | everyone | hands up |
| `/dutycard` | officers | hide or show the duty card |
| `/records` | ranks told about requests, admins | the Records Office from anywhere, to answer requests (everyone else uses the desk: see `docs/help/records-office.md`) |
| `/lawhire <id> [grade]` `/lawfire <id>` `/lawrank <id> <grade>` | ranks with the power | hire, dismiss, change rank (for servers without the Ledger) |
| `/ppfree <id\|me>` `/ppstaffcuff <id\|me>` | ACE `poggy_police.admin` or admin | free anyone, cuff anyone |
| `policeimport vorp_police [dry]` | console, ACE `command.policeimport`, police admins | bring vorp_police's departments and ranks over (dry: only list the changes) |
| `policeimport statutes <charges.json> [modifiers.json] [dry]` | console, ACE `command.policeimport`, police admins | bring a penal code into the statute book: a https:// address, `@resource/file.json`, a .json in poggy_police, or (console) a path on the server |

The keys are only where they start: each player can change them in Settings →
Key Bindings. The old one-per-action commands are off, because the Belt does
each of them: `/duty` `/onduty` `/offduty` `/dutystatus` `/callsign` `/dutytime`
`/checkdutytime` `/dutycheck`, `/suspect` `/ppcuff` `/pplegirons` `/ppescort`
`/ppseat` `/pptakeout` `/ppsearch`, `/evidence` `/ppreturn` `/armoury`,
`/detain` `/undetain`, `/casebook` and `/lawreport`. Give any of them a name in
the config to bring it back. Mind the names other scripts use: vorp_police has
`onduty` `offduty` `dutytime` `checkdutytime` `dutycheck`, and the old poggy_mdt
has `mdt` `lawreport` `rls`. Two scripts on one name fight over it, so rename
ours (or switch theirs off).

With the Ledger on: `/mdt` (officers) and `/payfine [number]` (anyone, at an
office desk). With the website
on: `/mdtlink`, `/mdtunlink` (officers, and admins with
`Config.Police.Admin.OpenMdt`, on by default) and `policeweb status | register <code> |
resync | unlink <charId>` (console or admins).

## Permissions (ACE)

```
add_ace group.admin poggy_police.designer allow    # the designer, test fire, the /poggy event switches
add_ace group.admin poggy_police.admin allow       # the same, and police admin: offices, ranks, statutes, staff commands
add_ace group.admin command.witnessduty allow
add_ace group.admin command.jail allow
add_ace group.admin command.unjail allow
```

---

## Settings

Everything is in `/poggy` → **Police & Witnesses**, and in `config/`:

- `config/config.lua`: debug, where jobs come from, the law and medical jobs,
  duty (presets for outsider_policeman, vorp_police, rsg-lawman,
  qbr-policejob, bcc-law, your framework, or your own script).
- `config/witnesses.lua`: the engine (how many witnesses, time limits, trust
  distances), merging and report delays, telegrams, towns, blacklisted areas,
  telegraph offices, models that never witness, the NPC posse, the built-in
  jail, and what the players' games do.
- `config/police.lua`: the police side (departments, duty, pay, hiring,
  cuffs, escort, transport, search, offices, lockers, holding cells, the
  lawman's menu).
- `config/ledger.lua`: the Sheriff's Ledger (desks, record numbers,
  sentencing, fines, warrants, archive and delete).
- `config/web.lua`: the MDT on poggy.app.
- `translations.lua`: every word players and lawmen read.

Offices, ranks and the statute book (its laws, categories and modifiers) are
not in `config/` either: they live in the database and are edited in the
Ledger. `Config.Ledger.Statutes` only says where a penal code to import comes
from and how its months and bonds are read.

Crime events are not in `config/`: they live in the database and are changed in
the designer, at once, with no restart. A newer built-in event that comes with
an update never overwrites yours; the designer says one exists, and *Reset to
default* takes it.
