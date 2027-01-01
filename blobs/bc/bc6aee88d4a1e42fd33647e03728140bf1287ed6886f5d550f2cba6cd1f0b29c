# Reporting a crime from your own script

Any script can say "this crime just happened". Police & Witnesses then decides
whether anyone saw it and tells the law.

## 1. Make the event

Open the designer (**Crime events** → *Open the designer*, or `/witnessdesigner`)
and make a new event, for example `bank_vault_breach`. The id never changes
once saved: your script calls it by that name.

On its **When** card, keep *Another script* ticked. To allow only your bank
script, add its resource name to the list under it.

## 2. One line in your script

In the **server** code, where the vault opens:

```lua
exports.poggy_police:Report('bank_vault_breach', { suspect = src, extra = { bank = 'Valentine' } })
```

- `suspect`: the player's server id.
- `extra`: any values your texts use as `{extra.bank}`.
- `witness = 'force'` makes sure someone saw it; `witness = 'none'` goes
  straight to the law.

The designer's **Copy call** button writes this line for you.

## From a client script

Only for events that allow *A player's game* on their **When** card:

```lua
exports.poggy_police:ReportLocal('picked_lock', { extra = { door = 'Rhodes gunsmith' } })
```

The server checks where the player really is, the event's zones, and a limit of
six a minute. A player's game can only ever report itself, never someone else.

## Without a line of code

Another script's own event can set yours off. On the **When** card add *Another
script's event*, type its name (or pick a preset: ox_doorlock, vorp_doorlocks,
bcc-doorlocks and others show when they run), say which argument is the player
and which values must match. Events raised by a player's game can be faked, but
only against the player who fakes them.

## A call command of your own

For a command like `/calldoctor` that should reach people by something other than
their job, name the players yourself:

```lua
exports.poggy_police:PlayerCall(src, {
    id = 'preacher', command = 'callpreacher', title = 'Preacher needed',
    message = 'Somebody asks for a preacher {place}.', players = { 3, 12 },
})
```

They get the usual card, marker and route, and the caller hears back. It never
reaches the law and is never in the Ledger. Every field is in `shared/api.lua`.

## What you get back

`Report` answers `true, incident` or `false, reason`: `unknown_event`,
`disabled`, `not_allowed`, `cooldown`, `busy`, `jailed`, `exempt`, `town`,
`hours`, `too_few_law`, `no_suspect`, `witnesses_off`. Every export and server
event is listed in `shared/api.lua`.
