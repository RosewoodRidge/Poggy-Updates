# Moving from Witnesses 1.x

Police & Witnesses replaces Witnesses (poggy_witnesses). Your settings and jail
sentences come with you on the first start.

## Steps

1. Update poggy_witnesses to **1.4.1** or newer.
2. Add `ensure poggy_police` and start the server **with poggy_witnesses still
   running**, once. While both run, the witness engine here stays off, so no crime
   is reported twice. On that start:
   - your crime settings (on/off, chance), their alerts, crime severity and the
     crimes that send the posse become the built-in events;
   - your other alert rows become events. Rows with a cooldown (`/callpolice`,
     `/pd` ...) stay player commands. The hidden command names other scripts used
     become events those scripts still reach through `TriggerAlertForPlayer`,
     and no longer a chat command anyone could type;
   - jail sentences are copied over.
3. Remove `ensure poggy_witnesses` and restart.
4. Look at **From Witnesses 1.x** here: what was brought over, and each setting
   to copy by hand (towns, law jobs, duty script, the posse). Those live in
   `config/`.

It runs once. An event you have already changed is never overwritten.

## Other scripts

A script that calls `exports.poggy_witnesses:<name>` changes one word:
`poggy_witnesses` → `poggy_police`. The names and arguments are the same. The
server events `poggy_witnesses:on<Name>` are now `poggy_police:on<Name>`, with
the same arguments. The player commands (`/callpolice`, `/calldoctor`,
`/undertaker`, `/alertundertaker`, `/calltrain`, `/clearalerts`,
`/cleanalertblips`, `/clearwaypoint`, `/clearmarker`) keep their names, so menus
that run them keep working.
