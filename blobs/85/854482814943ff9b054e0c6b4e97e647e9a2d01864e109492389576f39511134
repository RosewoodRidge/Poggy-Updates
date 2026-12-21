# Departments, ranks and duty

The police side is off until you switch it on with **Police → Police side**.
The first start makes a **Sheriff's Office** (job `sheriff`: Deputy, Undersheriff, Sheriff) and **The
Bench** (job `judge`: Judge). On RSG and QBR it also makes an office for every
law job that has grade names. On VORP, make your offices in the Ledger
(Admin → Departments): VORP keeps no grade names.

## Who is an officer

Whoever **wears** an office's job. If their job label names one of the
office's ranks (vorp_police keeps the rank there: COMMISSIONER, CHIEF MARSHAL,
AG, DA, PRESIDENT for the Governor, ...), that is their rank. Otherwise their
grade picks it: the rank at that grade, or the highest rank below it
(**Find the rank by**: label then grade, grade only, or label only). Hiring
and promoting write the rank's name into the job label too. A grade with no rank at or below it has
no powers at all. Held jobs on a multi-job server do not count until they are
worn, but they do count for the personnel list, and someone who already holds
an office's job cannot be hired into it again (change their rank instead).

## Changing a job name

Only a server admin can. Rename it in the Ledger, under **SOP → Edit the SOP →
Roles** (or Admin → Departments), and it changes in poggy_core and every Poggy
script too. See the help page *The SOP and the police jobs*.

## Powers

Each rank has a set of powers, ticked in the Ledger. A few rules always hold:

- Field powers (cuff, search, jail, fine, ask for a warrant, post bounties,
  process evidence, deputise, the armoury) need the officer **on duty**.
- **Nobody does it to themselves**: nobody signs their own warrant, fires,
  promotes or corrects themselves.
- **Signing and supervising** need a rank above the other person's. A judge
  ranks above every lawman.
- **Hiring, dismissing and changing ranks** only reach lower ranks of your own
  office. A rank hires up to its own grade, or the **Hire up to grade** you set,
  which also caps promotions (**Cap promotions** in the config). The power
  **Manage people in any office** (off for every rank to begin with) lifts the
  own-office rule, never the rank rule.

### Person grants

Give one character a power, or take one away, whatever their rank: "Judge
Harlan Pike: sign warrants", "Deputy Moss: no strike records". A grant beats
the rank both ways, and lets someone sign above their rank. It never lets them
act on themselves. A grant of a field power works only for an officer on duty
(unless **Field grants need a badge** is switched off).

### Admins

ACE `poggy_police.admin` (and framework admins, unless **Framework admins**
is off) set up offices, ranks and grants, and may hire, dismiss and supervise
in any office. They still need a badge and duty to cuff or jail.

## Duty

Duty is the top of the **Lawman's Belt** (its key, **F10** at first, or
`/police`): go on or off duty, change your status with ◄ ►, set your call-sign
(it comes from the office's pattern the first time), and see your time this
shift, pay this shift and hours this week. A status marked **help** tells
everyone on duty in your office. The duty card in the corner shows the same
while you are on duty; `/dutycard` hides it.

A pursuit (or any help status) alerts your office at most once every **Help
alert minutes**. Nobody goes on duty while cuffed, escorted, seated or jailed.
Closing an office, or changing its job, ends the shifts of everyone on duty
in it.

Supervisors see everyone's hours on the Ledger's roster. The old duty chat
commands (`/duty`, `/onduty`, `/offduty`, `/dutystatus`, `/callsign`,
`/dutytime`, `/checkdutytime`, `/dutycheck`) are off now; an owner can name any
of them again under **Police → Commands**. vorp_police uses `onduty`,
`offduty`, `dutytime`, `checkdutytime` and `dutycheck` itself, so while it runs
pick other names, or two scripts fight over one command.

**Who decides who hires.** Give one rank (a Commissioner, say) the power
**Set who may hire**. Its holders get a **Hiring** page under Manage in the
Ledger: for every rank of every law office, switches for hire, let go and
promote, and the highest grade that rank may hire to. It changes nothing else
on a rank, and nobody changes their own rank there.

Without the Ledger, bosses can manage from chat: `/lawhire <id> [grade]`,
`/lawfire <id>`, `/lawrank <id> <grade>`.

## Duty pay

| Mode | What happens |
|---|---|
| none | nobody is paid here |
| framework | your framework's paycheck pays; the card shows hours only |
| poggy | each rank's pay, every **Pay interval** minutes on duty |

Only active time earns pay: no movement for **Idle minutes** pauses it, and
the officer is told. A key press counts only when the server also sees the
character turn. While the mode is **poggy**, the framework's own duty is left
alone, so RSG's and QBR's paychecks do not pay a second time.

### Scripts made for vorp_police

The duty state bag `isPoliceDuty` is set for law offices and the bench
(**Legacy bag** in the config; empty switches it off), so doors, billing and
robbery scripts see who is on duty. poggy_police also answers the vorp_police
exports `IsPlayerOnDuty`, `IsPlayerLawOnDuty`, `getActiveOfficerCount`,
`getActiveOfficerCount_Cavalry`, `getActiveOfficerCountByJobs` and
`GetOnDutyPlayersList`: point those scripts at `poggy_police` instead of
`vorp_police`. If vorp_paycheck pays your law jobs on that bag, take them out
of it (or use the **framework** pay mode), or officers are paid twice. On a
server that ran vorp_police, its shift history is copied into the duty book
once, at the first start. Pay can come from new money or
from the office's Poggy Banking job account; an empty account pays nothing and
says so. Every payment is kept, so the card, the week and a supervisor's
timesheet show the same figures.

## Coming from vorp_police

With **Bring over vorp_police** on "once" (the default), the first start reads
vorp_police's `configs/config.lua`, even with vorp_police stopped, and makes
its offices here. It is skipped if you already edited offices, ranks or grants
here; `policeimport vorp_police dry` in the server console lists what it would
change, and `policeimport vorp_police` does it, any time. Nobody's job changes: characters keep
their job, grade and label, and those pick the new ranks.

| vorp_police | Here |
|---|---|
| each job in `PoliceJobs` | one office, on that job (an office already on it is updated, not doubled) |
| `JUDICIAL` | a bench office (judges); every other job a law office |
| `LawJobs` | field law: the starting powers by position (lowest, middle, top grade) |
| `Ranks` | one rank per grade, named in plain case; a job with no ranks uses SHERIFF's, as vorp_police does |
| two ranks on one grade | one rank "State Attorney / District Attorney", answering to both names |
| `pay` every `PayIntervalMinutes` | the same money per hour at our pay interval |
| `JobsAllowedToJail` | jail from that grade upward, and not below |
| `HiringRestrictions` (or `Default`) | hire, dismiss, change ranks and supervise, up to `maxGradeToHire` |
| AG, Chief Marshal, Commissioner, Governor | manage people in any office |
| DOJ | read and write records, ask for warrants; its top rank signs them |
| Government | read records |
| Judicial | read records, sign warrants (not a clerk) |

Ranks of an imported office that vorp_police does not have are archived, never
deleted. Running it again changes nothing unless vorp_police's config changed.

## Supervising

A rank with **Supervise** sees timesheets for its office, can end someone's
shift and can correct a finished shift (a reason is required; the times stay
within **Max shift hours** of the shift's own start). Every one of
these, and every change to offices, ranks and grants, is written to the audit
with what it was before and after.
