# The MDT on poggy.app

Your law records in a browser, at **poggy.app/mdt**: people, reports, warrants,
cases, circulars, statements and who is on duty. It is off until you switch it on.

Your game server stays in charge. It sends the website a copy of its recent
records and keeps that copy up to date. Anything someone does on the website is
sent back to your server, which checks it as that person's character, with the
same powers as in game, before anything changes.

## Switching it on (server owner)

1. Sign in at **poggy.app/mdt** with Discord or Cfx.re and press **Start a
   community**. You get three things, shown once:
   - a line for **server.cfg**: `set poggy_police_web_key "ABCD-EFGH:…"`. This
     is the password your server signs with. Keep it secret, never put it in a
     config file;
   - a one-time **setup code**, good for 24 hours.
2. In `config/web.lua` set **Enabled = true** (in `/poggy`: **Website → Send
   the Ledger to poggy.app**). The police side and the Ledger must be on too.
3. Restart poggy_police, then type in the server console:
   `policeweb register <setup code>`.

`policeweb status` shows whether it is connected and how much is waiting to be
sent. `policeweb resync` sends the whole working set again.

Lost the key, or think it leaked? On the community page press **New key**, put
the new line in server.cfg, restart, and register again with the new setup code.

## Linking a character (every lawman)

1. In game, as the character you want, type **/mdtlink**. A card on
   your screen shows a six-character code, good for ten minutes. Type it again to
   hide the card. Never give the code to anyone.
2. At **poggy.app/mdt**, enter your community's code (staff can tell you), sign
   in, and enter the link code.

One website account links to one character per community. **/mdtunlink** in game
ends it.

## Who sees what

- Only a linked character who is an officer in game right now (or an admin) sees the records.
  Medical departments see the Medical Register (patients, medical reports,
  procedures, death certificates, medical cases); law departments see law
  records. A lawman sees medical records only if his rank or a grant gives him
  **Read the Medical Register**; a doctor sees police records only with
  **Read police records**.
- **Admins** may link and read everything, police and medical, with no badge. They
  are not listed as police and never show on duty unless they also hold the job.
  Writing still needs a post. Your server can only check an admin who is in the
  game, so one who loses admin rights while away can read for up to 7 days after
  they last played; `policeweb unlink <character id>` ends it at once. To switch
  this off, set `Config.Police.Admin.OpenMdt = false` (in `/poggy`: **Admins open
  the MDT**).
- A redacted statement or medical record reaches the website as "[redacted]":
  its words never leave your server. Change a redacted record in game.
  Your server re-checks every linked character every five minutes, online or
  not, so someone fired or demoted loses the records within minutes. If your
  server has been unreachable for 15 minutes, the website closes the records
  until it is back.
- Staff can remove a link from the community page; that account cannot link
  again until they press **Allow again**.
- The buttons you see follow your powers, but your server decides: if your
  character cannot do something in game, the website cannot do it either.
- **Actions** in `config/web.lua` lists what may be done from the website. Take a
  line out to keep that action in game only. Booking, jail and fines are never
  done from the website.
- Some actions need your character to be in game (your server checks your powers
  on your live character). The website says so when that happens.

## What leaves your server

Records (redacted ones without their words), character ids and names, department and rank names, the roster, your
server's name and theme. Never a player's Steam, Discord, Cfx.re or licence
id, never the key, never anyone's IP. Players sign in to the website with their
own account, and your server only ever learns a random name for it.

## Switching it off

Set **Enabled = false** and restart. Your server tells the website to delete its
copy. The community stays, so switching on again needs only a new setup code.

## The SOP on the website

The **SOP** tab shows the same Standard Operating Procedures as the Ledger, with
its own search. It is for reading only: admins change it in game. See the help
page *The SOP and the police jobs*.
