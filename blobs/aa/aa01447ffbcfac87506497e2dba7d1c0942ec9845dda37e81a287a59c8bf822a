fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_police'
author 'Poggy'
description 'Police & Witnesses: NPC witnesses and your own crime events, duty, arrests, jail and the Sheriff\'s Ledger (runs on poggy_core)'
version '1.2.16'
poggy_core_min '0.32.0'        -- law.roles, law.rolesSave (renaming a police job everywhere)

dependencies {
    'poggy_core',
    'oxmysql',
}

-- Each list is explicit. Add a file here in the same change that creates it.
shared_scripts {
    '@poggy_core/template/poggy.lua',
    'translations.lua',         -- before config: config files call T() while they load
    'config/config.lua',
    'config/witnesses.lua',
    'config/police.lua',
    'config/ledger.lua',
    'config/web.lua',
    'config/records.lua',
    'shared/sh_util.lua',
    'shared/sh_events.lua',
    'shared/api.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/cl_util.lua',       -- PPC, client settings, notifications, weapons, peds, speech
    'client/cl_main.lua',       -- the event list from the server, proposals, client exports
    'client/cl_nativelaw.lua',  -- keeps RDR3's own law quiet (SuppressNativeLaw)
    'client/cl_describe.lua',   -- how a witness describes the suspect
    'client/cl_witness.lua',    -- witnesses: who saw it, reactions, reports
    'client/cl_silence.lua',    -- bribe and intimidate prompts
    'client/cl_detectors.lua',  -- game detectors and the engine-event pump
    'client/cl_zones.lua',      -- zone triggers
    'client/cl_alerts.lua',     -- a lawman's alert blips, route and card
    'client/cl_npclaw.lua',     -- the NPC posse (ported)
    'client/cl_jail.lua',       -- the built-in Sisika jail (ported)
    'client/cl_designer.lua',   -- the event designer's window, its NUI channel, Pick here
    -- ==== phase3:A2 ====
    'client/cl_restraint.lua',  -- cuffs, leg irons, blocked controls, hands up, animations of whoever acts
    'client/cl_legirons.lua',   -- leg irons everyone sees and hears: shackles, the chain, its sound
    'client/cl_escort.lua',     -- being led: held at a bone of the lawman, lets go on death or mounting
    'client/cl_transport.lua',  -- into a wagon seat or behind the rider; picking the wagon or horse
    'client/cl_search.lua',     -- the pat-down of the one searched
    'client/cl_interact.lua',   -- opening the Lawman's Belt (key, /police, Poggy Menu, prompt); civilians' cuff menu
    -- ==== /phase3:A2 ====
    -- ==== phase3:B ====
    'client/cl_ledger.lua',     -- the Ledger: desk prompt, /mdt, /lawreport, the Case Book, its NUI channel and pushes
    'client/cl_records.lua',    -- the Records Office: the clerks, the desk prompt, /records
    -- ==== /phase3:B ====
    -- ==== phase3:A1 ====
    'client/cl_duty.lua',       -- the duty card (HUD), /dutycard, activity for the AFK check
    -- ==== /phase3:A1 ====
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/sv_main.lua',       -- PP, helpers, the start-up order, the law provider
    'server/sv_ratelimit.lua',  -- per-player limits on everything a game sends
    'server/sv_duty.lua',       -- jobs, law, duty presets, "is jailed" (ported)
    'server/sv_events.lua',     -- the event registry: load, save, import/export, sync
    'server/sv_incidents.lua',  -- incidents: witnesses, silencing, reports, timeouts
    'server/sv_alerts.lua',     -- recipients, the area, merging, telegrams
    'server/sv_triggers.lua',   -- Report, ReportLocal, proposals, listened events, commands
    'server/sv_npclaw.lua',     -- the NPC posse, server-decided (ported, hardened)
    'server/sv_jail.lua',       -- the built-in Sisika jail, in SQL (ported)
    'server/sv_legacy.lua',     -- Witnesses 1.x exports and commands
    'server/sv_migrate.lua',    -- the one-time Witnesses 1.x import
    'server/sv_hubpanel.lua',   -- the /poggy panels (events, incidents, the 1.x import)
    'server/sv_designer.lua',   -- what the designer may ask (ACE poggy_police.designer or admin)
    -- ==== phase3:C ====
    'server/sv_web.lua',        -- the MDT on poggy.app: outbox, signed calls, web actions (off by default)
    -- ==== /phase3:C ====
    -- ==== phase3:A2 ====
    'server/sv_restraint.lua',  -- the restraint state machine: cuffs, escort, hands up, lockpick, persistence
    'server/sv_transport.lua',  -- wagon seats and behind the rider, take out
    'server/sv_search.lua',     -- pat-down, pockets, seizing to evidence, returning
    'server/sv_lockers.lua',    -- at an office: the evidence locker, giving back, the department armoury
    'server/sv_holding.lua',    -- holding cells: detain, undetain, kept inside, let out on time
    -- ==== /phase3:A2 ====
    -- ==== phase3:B ====
    'server/sv_ask.lua',        -- the Ledgers one channel: who, power, rate limit, audit (PP.Ask)
    'server/sv_ledger_core.lua',     -- record numbers, archive and restore, live pushes, the Register of Persons
    'server/sv_ledger_statutes.lua', -- the statute book and the sentence, worked out on the server
    'server/sv_ledger_reports.lua',  -- reports, booking, jail, fines into the job account
    'server/sv_ledger_warrants.lua', -- warrants (request, sign, serve) and circulars
    'server/sv_ledger_cases.lua',    -- cases with their timeline, statements
    'server/sv_ledger_medical.lua',  -- the Medical Register: medical reports, procedures, death certificates, medical cases
    'server/sv_ledger_main.lua',     -- opening, the Day Book, the person page, upkeep, exports
    'server/sv_sop_defaults.lua',    -- the SOP as it ships
    'server/sv_sop.lua',             -- the SOP: the book, its form and its editor (admins)
    'server/sv_belt.lua',            -- the Lawman's Belt: duty, the person in front, the office, in one screen
    'server/sv_records.lua',         -- the Records Office: change of name, requests and who answers them
    -- ==== /phase3:B ====
    -- ==== phase3:A1 ====
    'server/sv_audit.lua',      -- PP.Audit: who changed what, before and after
    'server/sv_powers.lua',     -- PP.Powers and PP.Can: rank powers, person grants, duty, self, rank order
    'server/sv_departments.lua',-- departments, ranks, grants, officers; hire, fire, rank, call-signs; PP.Officer
    'server/sv_jobsync.lua',    -- a renamed job or rank: every script's settings, our records, the people who hold it
    'server/sv_dept_import.lua',-- importers: vorp_police's departments, ranks, pay and hiring rules
    'server/sv_roster.lua',     -- our own duty, statuses, the roster, timesheets, duty commands, the duty provider
    'server/sv_dutypay.lua',    -- duty pay (none / poggy / framework) and the AFK pause
    -- ==== /phase3:A1 ====
}

ui_page 'ui/index.html'

files {
    'ui/index.html',
    'ui/app.css',
    'ui/*.js',
    'ui/img/*',
    'ui/sfx/*.mp3',
    'docs/icon.png',
    -- ==== phase3:B ====
    'ui/ledger.html',           -- the Ledger (Vue, built by tools/ui-vue from ui-src/); shown in a frame of index.html
    'ui/ledger.css',
    -- ==== /phase3:B ====
    -- ==== phase3:A1 ====
    'ui/duty.css',              -- the duty card (ui/duty.js)
    -- ==== /phase3:A1 ====
}

escrow_ignore {
    'config/config.lua',
    'config/witnesses.lua',
    'config/police.lua',
    'config/ledger.lua',
    'config/web.lua',
    'config/records.lua',
    'translations.lua',
    'shared/api.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'