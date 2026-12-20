# The Records Office: change of name and requests

The **Records Office** is a clerk's desk anyone can use, police or not. It has
its own screen, separate from the Ledger and the Belt. It needs the police side
switched on (`Config.Police.Enabled`). One desk comes set up in Blackwater; add
or move desks in `config/records.lua` (`Offices`: where the player stands, the
clerk's model and spot, and a map marker if you want one).

Walk up to the clerk and press the prompt. What a player sees:

- **Change of name**: write a first and last name, pay the fee ($5,000 at
  first) and the name changes at once. Records already written keep the old
  name, and the Register of Persons keeps it as a former name. Turn on
  **Needs approval** and the change is filed as a request instead: the fee is
  held, and given back if it is denied. A name approved while the player is
  away changes when they next log in.
- **Requests**: pick a kind (a public records request, or anything else you
  list), write what you want, and file it. Each kind can have its own fee.
- **My requests**: everything you filed, its answer and who gave it. A request
  still waiting can be withdrawn (the fee comes back).

Changing a name works on VORP and RSG and needs Poggy Core 0.33.0. On other
frameworks the tab says names cannot be changed here.

## Answering requests

When a request is filed, everyone online whose rank is ticked for that kind is
told, with the command to open it. Those who were away are told when they next
log in. They open the Records Office from anywhere with `/records` (or at the
desk) and see **To answer**: pick a request, read what was asked, write a reason
and press **Approve** or **Deny**. A denial must have a reason. The player is
told at once, or when they next log in, and sees the answer under **My
requests**. You cannot answer your own request unless you are an admin.

Server admins can always answer, whether or not they are ticked.

## Who is told

A server admin opens the Records Office and goes to **Who is told**. Pick a
kind of request, tick the ranks of any office that should be told and may
answer it, tick **Server admins** if admins should be told too, and press
**Save**. Until an admin has saved a choice for a kind, the ranks named in
**Told by default** are used (`Commissioner` at first), in every office.

## Fees

Fees are taken when a request is filed or a name is changed. With **Fees go
to** set to an office's job name, a fee goes into that office's Poggy Banking
account once the request is granted. A fee owed back to a player who is away
is paid when they next log in.

## Settings

In `/poggy` → Poggy Police → Records Office, or `config/records.lua`:
the command, the desk distance, the change of name (fee, approval, days
between changes, name lengths, blocked words) and the kinds of request
(name, fee, the line of guidance under it).
