# The Sheriff's Ledger and the Medical Register

The Ledger is the law's records book: reports, booking and sentences, fines,
warrants, circulars, cases, statements, the Register of Persons and the statute
book. A medical office opens the same book as the **Medical Register**:
patients, medical reports, procedures, death certificates and medical cases,
kept apart from police records.

It is off until you switch it on. It needs two switches: **Police → Police
side** and **Ledger → The Sheriff's Ledger**. Restart poggy_police after
changing them.

## Opening it

- **At an office desk.** Stand at a desk (**Ledger → Office desks**) and press
  the prompt. Only lawmen and judges see it: doctors, and admins without a badge,
  use `/mdt`. A desk opens the whole book. The defaults are the stock map's law
  offices; move them onto your own desks.
- **`/mdt`.** At a desk, the whole book. Away from a desk, it depends on
  **Where the whole book opens**: *Anywhere* opens the whole book, *Only at a
  desk* opens the Case Book.
- **The Lawman's Belt.** Its **Open the Ledger** button (and, for bosses,
  **Departments and ranks**). Its **Book them** button opens the arrest report
  for the person in front of you.
- **The Case Book.** The Belt's Ledger button away from a desk when the whole
  book opens only at a desk, or an inventory item if you set
  **Case Book item**. It is the field part: look someone up (or see who is
  near you), the open case, statements, a fine, a quick report. Booking,
  warrants to sign, the statute book and the admin pages wait for a desk.
- **`/lawreport arrest`** (or `warrant`, `incident`, `fine`) opens a blank form
  straight away, once you give it a name (**Quick command**; off by default,
  and old poggy_mdt uses the same name). `/casebook` likewise.

**Talking while it is open.** Hold your push to talk key as usual. While you are
typing in a text box the key types its letter instead: click outside the box
first. The same goes for the Lawman's Belt and the Records Office.

Who sees what: officers of a law office or the bench see the Ledger, officers
of a medical office see the Medical Register. A lawman sees no medical records
unless his rank or a person grant gives him *Read the Medical Register*. What
each rank may do is ticked under **Departments** in the Ledger (see the help
page *Departments, ranks and duty*).

**Writing up a call.** The Day Book lists the latest crimes the law heard about.
**Write it up** starts a report with the place, what the witness saw and the
charge. **Name the suspect when writing up a call** decides who is on it: on (as
shipped), the real name of whoever did it, even if they wore a mask; off,
*Unknown person*, and the lawman adds the real person once he knows who it was.
Reports already written keep the names they have.

**Wording** switches every screen between *period* (Sheriff's Ledger,
Circular, Day Book) and *modern* (MDT, BOLO, Dashboard).

## The statute book

The laws live in the database and are edited in the Ledger, **Statutes**
(power *Police administration*, or a police admin). Each law has a code, a
title, a category, a range of days and a range of fine, a bond (or no bail), a
suggested bounty, and a subject if you want one. The first start fills in a
starter book; change it freely, archive what you do not use, or reset a law to
how it shipped.

**Sort by** groups the book by category, most severe first, or lists it by
code, name or most time. Each category has a colour, so a capital crime never
looks like a loitering fine; the charge picker in a report uses the same
colours and order, and can browse one category at a time.

**Categories** (the button above the book): name each one, pick its colour
from the theme's set (the Ledger theme, Rosewood and the rest each draw it in
their own shade), and move it up or down the severity order. The starter
categories are Capital crime, Felony, Misdemeanour, Infraction and Defence. Untick
**Can be charged** for defences and justifications (self-defence, duress ...):
they are listed under the book, never offered as a charge. A category with laws
in force cannot be archived.

**A Commissioner's decision.** Tick it on a law whose sentence is set above the
officer. The law is still charged and shown with a **CD** mark; the sentence says
a decision is needed and that count adds no time or fine unless you give the law
a range. (The words are in `translations.lua`, `ld_decision`, if your court uses
another name.)

**Sentencing modifiers** (the button above the book): an officer may put one on
each count of a report. *Percentage of the count* makes the count's days and
fine that share of themselves (80 = 80%, for an attempt; 200 for a crime
against a vulnerable person); *Added to the count* adds days and dollars (a
conspiracy). The modifier applies before the number of counts, then the repeat
multiplier, the plea and the rank cap as below. A record keeps the modifier as
it stood when charged.

### Importing your own penal code

**Import a penal code** (above the book), or `policeimport statutes` in the
console, reads a list of charges in JSON, the shape a server website's charge
calculator uses:

```json
{ "chargeName": "ARMED ROBBERY", "maxMonths": 40, "maxFine": 125,
  "typeOfCharge": "First Degree Felony", "isHUT": "NO",
  "definition": "PC.2.01 | The text of the law ... | MAX PUNISHMENT: 40 MONTHS, $125 FINE" }
```

and, optionally, a modifiers file (`modifierName`, `adjustmentType`
*Percentage* or *Fixed*, `additionalMonths`, `additionalFine`,
`legalDefinition`). Give each as a `https://` address (your server fetches it),
`@resource/file.json` (a file in any resource), or a `.json` file inside
poggy_police. **Check first** shows what it would do and changes nothing.

- The code before the first `|` is the law's code (`PC.2.01`); the text after
  it is the description. A name in capitals becomes Title Case.
- `typeOfCharge` picks the category: Capital Crime, First / Second / Third
  Degree Felony, Misdemeanor, Non-Criminal Infraction and Justification
  (a defence). Missing categories are made, in that severity order.
- One month is **Sentence days for one month** days (1 by default: with **Jail
  minutes per day** at 1, a 40-month law is 40 real minutes, as most servers
  count it). The range is 0 to the most; **Least, as a share of the most**
  raises the least (100: always the most, as a charge calculator recommends).
- `maxMonths` "Discretion" or `isHUT` "YES": a Commissioner's decision.
- A fine in words ("determined by property value"): the officer may set up to
  the **Default fine cap**, and the words are kept in the description.
- The bond is the most fine times **Bond: times the most fine** (1.5); capital
  crimes get no bail.
- Running it again changes only what the file changed; your bounty and subject
  on a law are kept.
- The starter laws the file does not have are archived, except any a record
  names: those stay in force and are listed, for you to archive when ready.
  Nothing is deleted, and old records keep what they were charged under.
- Where the file disagrees with itself (the number says $20, the text $200),
  the number is used and the import says so.

To import at the first start instead, set **Import at first start from** (and
**Modifiers file**): it runs once, while the book still holds only the starter
laws.

## Booking someone

Write a report, add the person as a suspect, add the counts (type a code or
words of the law), pick the plea and press **Book**. Choose what happens: jail,
fine, jail and fine, hold for the judge, a warning, or a warrant.

The server works the sentence out; nobody's game sends a number:

1. Each count's days and fine stay inside the law's range; its modifier
   applies; then times how many counts.
2. Someone sentenced within the **Repeat window** gets the **Repeat
   offender multiplier** on the days.
3. A guilty plea or no contest takes its percentage off; the officer may take
   off more, up to **Most an officer may take off**.
4. The officer's rank cap applies (set per rank in Departments; the
   **Default jail cap** and **Default fine cap** when a rank sets none). Turn
   off **Limit jail time by rank** and no rank is limited in jail time; fines
   keep their limits.
5. The jail itself takes no more than its **Longest sentence**, in minutes.

To count sentences in months instead of days, change the word in
`translations.lua` (the `ld_` and `sop_` lines that say "days"). The numbers stay
the same.

Jail needs the prisoner within **Booking distance** of the officer. Each
sentenced day is **Jail minutes per day** real minutes. The cuffs come off only
once the jail has taken them. Booking, jail and fines are done in game only,
never from the website.

### No name, or a false one

Nobody has to be in the Register to be written up. Wherever the Ledger asks for
a person on a report, warrant, circular or case, the lawman can look them up,
**write any name they gave**, or press **Unknown suspect**.

- **Change** beside a person on a report puts another name to them: a false
  name in place of the real one, or the real one once it is found out. It works
  after filing too, until they are booked. Their charges stay.
- **Booking a written-in name.** A warrant, a warning or a hold needs only the
  name. For jail or a fine the prisoner must be there: the one the officer
  leads, or the only one in cuffs beside them (within **Booking distance**).
  With two prisoners beside him, the officer leads the one he means.
- They serve the time or owe the fine as usual, and pay it with `/payfine`. The
  book keeps the name as written. It never says who they really are, their own
  page in the Register shows nothing of it, and it does not make them a repeat
  offender.
- A written-in name has no page in the Register. Search the **Reports** for it.

## Fines

A fine is a debt in the Ledger until it is paid.

- With **Take from cash on the spot** on, the fine is taken there and then
  when the person stands close by and has the money. Otherwise it is owed.
- An owed fine is paid at any office desk with **`/payfine`** (all of them),
  or `/payfine VAL-1899-F0003` for one.
- After **Days to pay** it is overdue. With **Warrant for overdue fines** on,
  an overdue fine becomes a warrant request; paying it later recalls the
  warrant.
- **Into the department's bank account.** With **Pay fines into the bank** on
  and Poggy Banking running, every fine paid goes into the job account of the
  fining officer's office, or always into one job's account if you set
  **Always into this account**. A fine paid while the bank is not running is
  paid in when it starts again, never twice.

A rank with *Strike records* can void a fine that is not paid yet.

## Warrants

A lawman with *Ask for a warrant* requests one: who, the counts, a bounty, and
**dead or alive** if you allow that box. Someone of higher rank with *Sign
warrants*, or a judge, signs or denies it. Nobody ever signs their own. A
signed warrant is active for **Warrant lasts** days, then lapses; it can also
be served or recalled.

When nobody on the server may sign, **Sign itself after** lets a request sign
itself as the circuit court after that many minutes (0: never).

Other scripts can ask whether someone is wanted:
`exports.poggy_police:LedgerIsWanted(charId)`,
`exports.poggy_police:LedgerActiveWarrants(charId)` and
`exports.poggy_police:LedgerFinesOwed(charId)`.

## Archive, restore and delete

Deleting a record **archives** it: hidden from the lists, restorable, and
written in the audit trail. That needs *Strike records*.

Removing a record **for good** is off by default. Switch on **Allow purging
for good**, and a rank with *Purge records for good* can remove one after
typing its number. It cannot be undone.

## Reasons for edits

With **Ask a reason for edits** on, changing a record that already exists
(a report, case, statement, circular, person note or medical record) asks for
a reason of at least three letters. The reason is kept in the **Audit Trail**
with what the record was before and after.

## Record numbers

Records are numbered like `VAL-1899-R0042`: the desk's office code, the
in-character year (the real year plus **Year offset**), a letter for the kind
of record, and a running number. Each office, year and kind counts by itself.
A record written away from a desk uses **Office code away from a desk**.

## On the website

The same records can be read and written in a browser at poggy.app/mdt. That
has its own switch and setup: see *The MDT on poggy.app*.
