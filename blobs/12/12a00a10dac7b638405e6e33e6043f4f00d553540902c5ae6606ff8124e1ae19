# The SOP and the police jobs

**SOP** stands for Standard Operating Procedures: how your police work, in one
book. It is a tab in the Sheriff's Ledger (`/mdt`), in the Case Book, and on
the MDT on poggy.app. It needs the police side and the Ledger to be on.

## Reading it

Pick a section from the contents, or type in the search box. The search shows
only the sections with your words in them, and marks the words.

It comes already written. The lists in it (ranks, who answers to whom, who may
do what, offices, duty statuses, jails, how a sentence is worked out) are read
from your own setup each time, so they cannot go out of date.

## Changing it

Only a server admin can (ACE `poggy_police.admin`, or a framework admin while
**Framework admins** is on), and only in game. Open the Ledger, then **SOP**,
then **Edit the SOP**. There are three pages.

### Form

The server's name, its year, the year the book was signed, who signed it, and a
few rules with a number in them. What you write is filled in everywhere the book
mentions it. Leave a box empty to use what it shows in grey.

The server year here is only for the SOP. It does not change dates anywhere else.

### Sections

Change the words of any section and see beside it how it will read. You can add
a section, hide one, move them up and down, and go back to the original words.
Sections you have not changed get better wording with updates; yours are never
overwritten.

### Roles

Your real offices, jobs and ranks, not only words in the book. It is the same
editor as Admin → Departments.

## Renaming a police job

Change **Job name** on an office and save. This is what follows:

- **poggy_core** and every setting of every Poggy script that names the job.
- **Players who hold it**: online players at once, the others when they next
  log in. Until then their old job still counts as that office.
- **What Poggy scripts keep in the database**: the job's bank account and its
  money, storages the job may open, shops given to the job, and rented screen
  spaces.

This does not follow:

- **Scripts that are not Poggy scripts.** They keep the old name in their own
  config. Change those yourself.
- **Grade numbers of people who are offline.** If you give a rank another grade
  number, check the people who hold that rank the next time they are on.

## Scripts that use these jobs

Under the offices is a list of every Poggy setting that names a police job.

- **Linked**: the list also follows when you add or close an office.
- **Follows renames**: it changes when a job is renamed, not when you add an
  office. Press **Link** if it should. A shop only for the sheriff, for example,
  is better left as it is.
- **Restart them now**: some scripts read their settings only when they start,
  so they use the old names until they restart. Nothing restarts by itself. Pick
  a quiet moment, because a restart can interrupt the players using them.
- **Do the renames again**: for a script that was stopped, or open in `/poggy`,
  the first time. Doing it twice is safe.
