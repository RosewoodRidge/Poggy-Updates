# The NPC posse and the jails

## The posse

A posse of NPC lawmen can ride out when a witness reports a crime and no player
lawman is on duty. It is **off** by default.

1. **NPC posse** → turn on **Enabled**.
2. In the designer, on each event's **Then** card, tick *NPC law responds* and
   pick its severity (Low, Medium, High). Shooting and horse theft ship ticked.
3. **Posse by severity** sets the size, how many ride, how hard they fight and
   the chance they come at all.
4. An event can also have its own **Chance they ride** and number of
   **Lawmen**, in place of its severity's, and **Only with no law on duty**,
   which keeps the posse home whenever a player lawman is on duty.

### Xakra's NPC drug selling

The built-in **Drug sale reported** event answers the command Xakra's
`xakra_sellnpc` runs when a local reports a sale (`drugsaleaasuydikhjg` as it
ships). On-duty lawmen get the call; with no lawman on duty, three NPC lawmen
ride out half the time. If you changed Xakra's `Config.ExecuteCommand`, give
the event the same command. Set Xakra's `JobsRequired.Amount` to `0`, or
nobody can sell while no lawman is on duty.

The player is warned at once; the lawmen set out after **Response time**, hunt
for at most **Response duration**, and give up if the player gets **Escape
distance** from every one of them. The server measures that distance, checks
that an officer reported dead really is, and only ever removes lawmen it knows
are the posse's own.

The lawmen are tougher than townsfolk. With **No headshot kills**, a headshot
is an ordinary hit instead of an instant kill. **Lawman health** multiplies
their health (2 takes twice the hits) and **Lawman damage** makes their shots
hurt more (1.4 is 40% more).

## Surrender and arrest

With **Allow surrender**, the player can put their hands up. When a lawman is at
arm's length (**Arrest distance**), the server arrests them; it does not wait
for their game to ask. Then, in this order:

1. **Jail call**, when you set one (a line of Lua for your jail script);
2. a jail export under **Your own duty script**;
3. the built-in **Sisika jail**, when it is on;
4. otherwise the lawmen let them go with a warning.

The minutes come from **Jail time by severity**.

## The jails

With **Police side** on, lawmen jail people from the Belt's **Jail** button and
from the Ledger, and staff with `/jail`. The prisons are the list under **Cuffs
& search → Prisons**: Sisika and Blackwater to start. Each has its grounds, where
a prisoner is put and where they are let out. Never change a prison's id:
sentences are kept under it. Switch **Prisons** off when another script jails
people.

The settings below apply to every prison.

## The built-in jail for NPC arrests

Off by default, so it never fights a jail script you already run. On: someone
the NPC posse arrests goes to the default prison too. The
prisoner is taken there, put in the prison uniform (their clothes come back
on release), kept on the grounds, and shown the time left.

- **Time counts**: only while they play, or always.
- The **server** checks every few seconds that prisoners are inside and brings
  them back itself when their game does not.
- **Escapes possible** turns getting far past the walls into an escape, with an
  alert to the law.
- Staff: `/jail <id> <minutes> [reason]` and `/unjail <id>` (ACE
  `command.jail`). When another police script with its own `/jail` is on the
  server they are `/witnessjail` and `/witnessunjail`; set your own names in
  **Jail command** and **Release command**.

Sentences are kept in the database, under the character, over a relog or a
restart.
