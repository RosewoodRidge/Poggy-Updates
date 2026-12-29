-- ============================================================================
--  Police: departments, ranks, duty, arrests, booking and jail.
--  Off until you switch Enabled on. The Ledger (config/ledger.lua) and the
--  poggy.app website (config/web.lua) need it on as well.
-- ============================================================================

Config.Police = {
    -- The police side of the script. Off: only the witnesses run.
    Enabled = false,
}

-- ==== phase3:A2 ====
-- ----------------------------------------------------------------------------
--  Restraint: cuffs, hands up, leg irons, keys and lockpicks.
--  Every decision is made on the server: who is nearest (from the server's own
--  positions), whether they can be cuffed, whether you may, and the lockpick
--  roll. A player's game only shows what the server decided.
-- ----------------------------------------------------------------------------
Config.Police.Restraint = {
    Enabled = true,
    -- Lawmen must be on duty to cuff, escort, seat, search or open a locker.
    RequireDuty = true,

    -- How close, in metres, measured by the server.
    Distance = { Cuff = 2.5, Escort = 3.0, Search = 3.0, Seat = 5.0, TakeOut = 5.0, Lockpick = 2.5 },
    -- Seconds between two uses of the same action by one player.
    Cooldowns = { cuff = 3, escort = 1, seat = 2, search = 5, lockpick = 8, ankles = 2 },

    -- A cuffed player who dies and respawns somewhere else is freed (a doctor
    -- reviving them where they fell keeps the cuffs on).
    ReleaseOnRespawn = true,
    -- For fitting the shackles below: /pp_shackletest <1-5> [x y z rx ry rz]
    -- puts the game's shackles on your own ankles with those numbers and
    -- prints the line to paste into Visual. /pp_shackletest off takes them off.
    ShackleTest = false,
    RespawnDistance = 25.0,

    Cuff = {
        -- A lawman cuffs anyone. A civilian holding cuffs (AllowCivilians)
        -- may only cuff someone with hands up, hogtied or down while this is on.
        RequireVulnerable = true,
        -- The cuffs item. Anyone holding it may cuff when AllowCivilians is on.
        Item = "handcuffs",
        -- true: lawmen need the Item too (false: their badge is enough).
        LawNeedsItem = false,
        -- true: the cuffs leave the pockets of whoever cuffs, and go to whoever uncuffs.
        TakeItem = false,
        -- The key item: anyone holding it may uncuff. nil = lawmen only.
        KeyItem = "handcuffkey",
        -- Anyone holding the Item may cuff, lawman or not.
        AllowCivilians = true,
        -- Offer leg irons in the menu (a shuffle; nobody runs in them).
        LegIrons = true,
        -- Cuffs stay on through a disconnect and are put back on at login.
        Persist = true,
        -- Hide the minimap while cuffed.
        HideRadar = true,
        -- Staff commands (ACE poggy_police.admin, or a framework admin):
        -- free a player from everything, and cuff / uncuff anyone from anywhere.
        AdminCommand = "ppfree",
        AdminCuffCommand = "ppstaffcuff",
    },

    -- Leg irons as everyone sees and hears them: a shackle on each ankle, a
    -- short chain between them, and the chain dragging while the prisoner
    -- walks. Each player's own game draws them, so nothing extra crosses the
    -- network. (Offering leg irons at all is Cuff.LegIrons above.)
    LegIrons = {
        Visual = {
            Enabled = true,
            -- The game's own shackle (p_cs_shackleleg01x to 05x).
            Model = "p_cs_shackleleg03x",
            -- The bones they hang from.
            LeftBone = "SKEL_L_Foot",
            RightBone = "SKEL_R_Foot",
            -- From the bone: metres, then degrees. /pp_shackletest prints these.
            Offset = { x = 0.0, y = 0.0, z = 0.0 },
            Rotation = { x = 90.0, y = 0.0, z = 0.0 },
        },
        -- A chain from ankle to ankle. Some games may not draw it; the
        -- shackles stay either way.
        Chain = {
            Enabled = true,
            Length = 0.35,      -- metres; a little slack between the feet
            RopeType = 7,       -- the game's rope style (7: the thin chain on a balloon's burner)
        },
        -- The chain dragging, heard by everyone near while the prisoner walks;
        -- it stops when they stand still and carries on when they move again.
        Sound = {
            Enabled = true,
            Volume = 0.6,       -- 0 to 1, right beside them
            MaxDistance = 15.0, -- metres; silent beyond
            Stereo = true,      -- louder in the ear on their side
        },
    },

    HandsUp = {
        Enabled = true,
        Command = "handsup",
        -- The key for hands up. Each player can change it in Settings > Key
        -- Bindings (FiveM / RedM section); this is only the starting key. "" = none.
        -- Pick a key nothing else on your server uses: X is taken by door
        -- locks, progress bars and radial menus on many servers.
        Mapping = "K",
        -- Also a game control, as its name (for example "INPUT_..."), or nil.
        Key = nil,
    },

    Lockpick = {
        Enabled = true,
        Item = "lockpick",
        Chance = 25,        -- % chance the cuffs open, rolled by the server
        BreakChance = 50,   -- % chance a failed pick is used up
        Seconds = 8,        -- how long picking takes; both must stay close the whole time
        WhileEscorted = false,
    },
}

-- ----------------------------------------------------------------------------
--  Escort: leading a cuffed person on foot.
-- ----------------------------------------------------------------------------
Config.Police.Escort = {
    Enabled = true,
    -- Where the prisoner is held: a bone number (11816, as vorp_police) or a
    -- bone name. A name's bone may be turned, which lays the prisoner flat.
    Bone = 11816,
    Offset = { x = 0.48, y = 0.0, z = 0.0 },
    Rotation = { x = 0.0, y = 0.0, z = 0.0 },
    BreakDistance = 10.0,                  -- the server lets go when they end up further apart than this
}

-- ----------------------------------------------------------------------------
--  Transport: a wagon seat, or behind the rider on a horse.
-- ----------------------------------------------------------------------------
Config.Police.Transport = {
    Enabled = true,
    Wagons = true,
    Horses = true,
    -- Seat on the horse. Our own scripts put riders in the saddle with -1, so
    -- 0 should be behind the rider. If your prisoner lands in the saddle, try 1.
    HorseSeat = 0,
    EscortOnTakeOut = true, -- taken out = led by the one who took them out
}

-- ----------------------------------------------------------------------------
--  Search: a pat-down, then the person's pockets on the lawman's screen.
-- ----------------------------------------------------------------------------
Config.Police.Search = {
    Enabled = true,
    Seconds = 4,             -- the pat-down; both must stay close
    ShowMoney = true,
    SeizeItems = true,
    SeizeWeapons = true,     -- through the inventory, so a seized gun does not come back at relog
    SeizeMoney = false,
    -- Seized items and weapons go into this container (money is recorded only).
    EvidenceStorage = "poggy_police_evidence",
    EvidenceSlots = 1000,
    -- Items never shown in a search (badges, the character's papers, ...).
    Hidden = {},
}

-- ----------------------------------------------------------------------------
--  The offices: where the evidence locker and the armoury open, and where
--  belongings are given back. A lawman must stand within Distance of a point.
--  These are the station points of our vorp_police; move them onto your desks.
-- ----------------------------------------------------------------------------
Config.Police.Offices = {
    Distance = 6.0,
    Points = {
        { label = "Valentine",   x = -278.52,  y = 805.04,   z = 119.43 },
        { label = "Strawberry",  x = -1812.37, y = -355.89,  z = 164.70 },
        { label = "Blackwater",  x = -764.84,  y = -1272.38, z = 44.09 },
        { label = "Rhodes",      x = 1361.99,  y = -1302.32, z = 77.85 },
        { label = "Saint Denis", x = 2507.56,  y = -1301.95, z = 49.00 },
        { label = "Tumbleweed",  x = -5531.36, y = -2929.99, z = -1.31 },
        { label = "Armadillo",   x = -3621.33, y = -2607.36, z = -13.29 },
    },
}

Config.Police.Lockers = {
    -- The evidence locker (the container above). Power: evidence_process.
    -- These are buttons on the Lawman's Belt now (at an office). A command
    -- name ("evidence", "ppreturn", "armoury") brings the old command back.
    Evidence = { Enabled = true, Command = "" },
    -- Giving seized things back, at an office, the owner beside you.
    Return = { Enabled = true, Command = "", OwnerDistance = 5.0 },
    -- The shared police storage, one per department. Power: armoury.
    Armoury = { Enabled = true, Command = "", Prefix = "poggy_police_armoury_", Slots = 500 },
}

-- ----------------------------------------------------------------------------
--  The jails: where the Belt's Jail button, booking in the Ledger and /jail
--  send people. The server keeps prisoners inside and lets them out on time.
--  What all jails share (the uniform, whether time counts while offline, the
--  longest sentence, escapes) is set once, in config/witnesses.lua under
--  LawResponse.BuiltinJail. Power: jail.
-- ----------------------------------------------------------------------------
Config.Police.Jails = {
    -- Off: no prisons here (another script jails people).
    Enabled = true,
    -- The id of the jail used when none is picked.
    Default = "sisika",
    -- Each jail: id (never change it: sentences are kept under it), label, a
    -- short note, the middle of its grounds (center) and how far they reach
    -- (radius), where a prisoner is put (spawn) and let out (release), and
    -- which way they face there. Left out, the points of BuiltinJail in
    -- config/witnesses.lua are used: that is Sisika.
    List = {
        { id = "sisika", label = "Sisika Penitentiary", note = "The prison island, east of Saint Denis." },
        { id = "blackwater", label = "Blackwater Prison", note = "The cells under the Blackwater police station.",
          center = { x = -766.93, y = -1237.83, z = 35.46 }, radius = 40.0,
          spawn = { x = -765.29, y = -1229.72, z = 35.46 }, spawnHeading = 112.51,
          release = { x = -776.06, y = -1235.73, z = 44.48 }, releaseHeading = 92.03 },
    },
}

-- ----------------------------------------------------------------------------
--  Holding cells: a short hold in a town's own cells. The Belt's Jail button
--  lists them by town; "Let out" lets someone out early.
--  Command names ("detain", "undetain") bring the old commands back.
--  Power: jail. The server keeps them inside and lets them out on time, also
--  across a disconnect. No cells listed = the commands say so.
--  Stand in the middle of a cell to read its point (any coordinates tool), or
--  give its door's point and standing = true: the prisoner is then held where
--  they stand (they must be within 6 metres of that door).
-- ----------------------------------------------------------------------------
Config.Police.Detain = {
    Enabled = true,
    Command = "",
    UndetainCommand = "",
    DefaultMinutes = 10,
    MaxMinutes = 60,
    CellDistance = 20.0,   -- the lawman must be this close to the cell
    Uncuff = true,         -- the cuffs come off in the cell
    -- A server event your door script listens to, called (doorId, true) to lock
    -- a cell's doors when someone is put in and (doorId, false) when let out.
    -- nil = no doors are touched.
    DoorEvent = nil,
    -- Seconds the doors stay open after someone is let out, then they are
    -- locked again. 0 = they stay open.
    DoorOpenSeconds = 300,
    -- Each cell: its name, the town it is listed under, its point, how far
    -- from it the prisoner may walk (radius), how many it holds (capacity,
    -- default 1), its door ids for DoorEvent (doors = { 24 }), and the way out
    -- (exits = { 102 }: doors opened only when someone is let out).
    Cells = {
        { label = "Blackwater 1", town = "Blackwater", x = -760.25, y = -1237.04, z = 43.47, standing = true, radius = 2.5 },
        { label = "Valentine 1", town = "Valentine", x = -272.05, y = 808.26, z = 118.37, standing = true, radius = 2.5 },
        { label = "Valentine 2", town = "Valentine", x = -273.46, y = 809.97, z = 118.37, standing = true, radius = 2.5 },
        { label = "Saint Denis 1", town = "Saint Denis", x = 2505.71, y = -1304.12, z = 43.6, standing = true, radius = 2.5 },
        { label = "Saint Denis 2", town = "Saint Denis", x = 2500.66, y = -1304.13, z = 43.6, standing = true, radius = 2.5 },
        { label = "Saint Denis 3", town = "Saint Denis", x = 2495.76, y = -1304.12, z = 43.6, standing = true, radius = 2.5 },
        { label = "Saint Denis 4", town = "Saint Denis", x = 2490.86, y = -1304.12, z = 43.6, standing = true, radius = 2.5 },
        { label = "Rhodes 1", town = "Rhodes", x = 1357.33, y = -1302.45, z = 76.76, standing = true, radius = 2.5 },
        { label = "Strawberry 1", town = "Strawberry", x = -1814.4, y = -353.15, z = 160.44, standing = true, radius = 2.5 },
        { label = "Strawberry 2", town = "Strawberry", x = -1812.01, y = -351.92, z = 160.47, standing = true, radius = 2.5 },
        { label = "Annesburg 1", town = "Annesburg", x = 2902.96, y = 1310.87, z = 43.94, standing = true, radius = 2.5 },
        { label = "Annesburg 2", town = "Annesburg", x = 2904.27, y = 1314.34, z = 43.94, standing = true, radius = 2.5 },
        { label = "Armadillo 1", town = "Armadillo", x = -3620.99, y = -2600.25, z = -14.35, standing = true, radius = 2.5 },
        { label = "Armadillo 2", town = "Armadillo", x = -3619.15, y = -2604.21, z = -14.35, standing = true, radius = 2.5 },
        { label = "Tumbleweed 1", town = "Tumbleweed", x = -5529.91, y = -2925.07, z = -2.36, standing = true, radius = 2.5 },
        { label = "Tumbleweed 2", town = "Tumbleweed", x = -5531.46, y = -2921.75, z = -2.36, standing = true, radius = 2.5 },
        { label = "Tumbleweed 3", town = "Tumbleweed", x = -5532.91, y = -2918.65, z = -2.36, standing = true, radius = 2.5 },
    },
}

-- ----------------------------------------------------------------------------
--  The Lawman's Belt: one screen for a lawman. Duty, the person in front of
--  him (cuffs, leg irons, escort, wagon, search, holding cell, book), the
--  office (evidence, property, armoury) and the way into the Ledger.
-- ----------------------------------------------------------------------------
Config.Police.Belt = {
    Enabled = true,
    -- /police opens it ("" = no command).
    Command = "police",
    -- The key that opens it. Each player can change it in Settings > Key
    -- Bindings; this is only the starting key. "" = none.
    Key = "F10",
}

-- ----------------------------------------------------------------------------
--  Beside a person: the prompt while you focus on them with the right mouse
--  button (a lawman gets the Belt; a civilian holding cuffs gets a small
--  menu) and the old one-per-action commands.
-- ----------------------------------------------------------------------------
Config.Police.Interact = {
    Prompt = true,                       -- a prompt when someone who may cuff focuses (right mouse button) on the person beside them
    PromptKey = "INPUT_INTERACT_OPTION1",
    Distance = 2.5,
    Circle = true,                       -- a small pink circle under the person the buttons will act on (only the lawman sees it)
    Radial = true,                       -- civilians: Poggy Menu's wheel when it runs, else a list
    AddToMainMenu = true,                -- the Belt in Poggy Menu's Police menu (and hands up on the wheel)
    -- Off by default: the Belt does all of these. A name brings one back,
    -- for example Cuff = "ppcuff" (others: Menu "suspect", Escort "ppescort",
    -- Seat "ppseat", TakeOut "pptakeout", Search "ppsearch", Ankles "pplegirons").
    Commands = {
        Menu = "", Cuff = "", Escort = "", Seat = "",
        TakeOut = "", Search = "", Ankles = "",
    },
}
-- ==== /phase3:A2 ====

-- ==== phase3:A1 ====
-- ----------------------------------------------------------------------------
--  Who runs the police side. Admins set up departments, ranks and person
--  grants, and may hire, fire, promote and supervise in any department.
--  They never cuff or jail without being an officer on duty.
-- ----------------------------------------------------------------------------
Config.Police.Admin = {
    Ace = "poggy_police.admin",   -- add_ace group.admin poggy_police.admin allow
    FrameworkAdmins = true,       -- a framework admin (poggy_core perms.isAdmin) counts too
    -- Admins may open the MDT on the website and read the Medical Register with
    -- no badge. They are not listed as police or shown on duty unless they also
    -- hold the job. Off: the website and the Medical Register need a post; the
    -- Ledger in game still opens for admins, because that is where departments are set up.
    OpenMdt = true,
}

-- ----------------------------------------------------------------------------
--  Departments and ranks live in the database (Ledger -> Admin ->
--  Departments). The first start makes one Sheriff's Office (Deputy,
--  Undersheriff, Sheriff) and a Judge, and never touches them again.
-- ----------------------------------------------------------------------------
Config.Police.Departments = {
    -- On RSG and QBR, also make a department for every law job (Config.LawJobs,
    -- or a job of type 'leo') that has real grade names and no department yet.
    -- VORP keeps no grade names, so VORP departments are made by hand.
    SeedFromJobs = true,
    -- The pay for every rank a seeded department gets (per pay interval).
    SeedPay = 2,
    -- The powers those seeded ranks start with: the lowest grade, the ones in
    -- between, and the top (or boss) grade. Change them later per rank.
    SeedPowers = {
        lowest = { "cuff", "search", "jail", "fine", "warrant_request", "records_write", "evidence_process", "armoury", "roster_view" },
        middle = { "cuff", "search", "jail", "fine", "warrant_request", "records_write", "evidence_process", "armoury",
                   "roster_view", "bounty_post", "investigate", "deputise", "hire", "promote", "roster_manage" },
        top    = { "cuff", "search", "jail", "fine", "warrant_request", "warrant_sign", "records_write", "records_delete",
                   "evidence_process", "armoury", "roster_view", "roster_view_all", "bounty_post", "investigate",
                   "deputise", "hire", "fire", "promote", "roster_manage" },
    },
    -- A person grant of a field power (cuff, search, jail, fine, ...) works
    -- only for an officer on duty. false: a badge-less holder of such a grant
    -- uses it anywhere, with no duty at all (deliberate; usually unwanted).
    FieldGrantsNeedBadge = true,
    -- Coming from vorp_police: "once" reads vorp_police's configs/config.lua
    -- at the first start (the resource may be stopped) and makes its
    -- departments and ranks here: one department per PoliceJobs job, ranks by
    -- grade, pay per hour kept, jail and hiring as vorp_police allowed them.
    -- Skipped if departments or ranks were already edited here. "off": never
    -- by itself. `policeimport vorp_police [dry]` runs it any time.
    ImportVorpPolice = "once",
    VorpPoliceResource = "vorp_police",
    -- How a character's rank is found. "auto": their job label names a rank
    -- (vorp_police keeps the rank there, e.g. COMMISSIONER at grade 0), else
    -- their grade. "grade": the grade only. "label": the label only.
    -- Hiring and promoting also write the rank's name as the job label.
    RankBy = "auto",
}

-- ----------------------------------------------------------------------------
--  Duty: our own (clock in, statuses, call-signs, the roster, timesheets and
--  duty pay), or another duty script through Config.Duty in config.lua.
-- ----------------------------------------------------------------------------
Config.Police.Duty = {
    -- true: poggy_police keeps duty itself and answers poggy_core for every
    -- department job. false: Config.Duty.Preset (config.lua) decides.
    Own = true,
    -- Also set the framework's own on/off duty. Skipped while Pay.Mode below is
    -- "poggy": RSG's and QBR's paychecks follow the framework's duty, and the
    -- officer would be paid twice. With Mode "framework" this is what pays.
    MirrorToFramework = true,
    -- The on/off duty state bag scripts written for vorp_police read (doors,
    -- billing, vorp_paycheck, robberies): set for law and judge departments,
    -- never medical. "" switches it off. If vorp_paycheck pays your law jobs
    -- on this bag while Pay.Mode is "poggy", officers are paid twice: take the
    -- law jobs out of vorp_paycheck, or set Pay.Mode = "framework".
    LegacyBag = "isPoliceDuty",

    -- What an officer can be doing. id never changes; label is what people
    -- read. help = everyone on duty in the department is told (needs help).
    -- attached = the status set when the officer takes a call. off = going to
    -- it ends the shift.
    Statuses = {
        { id = "office",     label = T("st_office") },
        { id = "patrol",     label = T("st_patrol") },
        { id = "responding", label = T("st_responding"), attached = true },
        { id = "scene",      label = T("st_scene") },
        { id = "transport",  label = T("st_transport") },
        { id = "pursuit",    label = T("st_pursuit"), help = true },
        { id = "posse",      label = T("st_posse") },
        { id = "court",      label = T("st_court") },
        { id = "off",        label = T("st_off"), off = true },
    },
    DefaultStatus = "office",
    -- A help status (pursuit) alerts the department at most once per officer
    -- in this many minutes (0 = every time).
    HelpAlertMinutes = 2,

    -- Call-signs: given from the department's pattern at the first shift
    -- ("Sheriff 3"), and officers may set their own with /callsign.
    AutoCallsign = true,
    SelfCallsign = true,
    UniqueCallsigns = true,   -- two officers of one department never share one
    CallsignMax = 24,

    -- No movement and no key pressed for this many minutes pauses duty pay
    -- (0 = never). The officer is told, and pay resumes when they move.
    AfkMinutes = 5,
    -- How often duty time and pay are counted, in seconds.
    TickSeconds = 30,
    -- A supervisor's correction may not make a shift longer than this.
    MaxShiftHours = 24,

    Pay = {
        -- "none": no pay here. "framework": the framework's paycheck pays and
        -- the card shows hours only. "poggy": each rank's pay, below.
        Mode = "poggy",
        -- Every this many minutes on duty (and not idle), the rank's pay.
        IntervalMinutes = 10,
        -- "server": new money. "account": from the department's job account in
        -- Poggy Banking (the department's account, or its job's).
        Source = "server",
        -- With Source = "account": pay from the server when Poggy Banking is
        -- not running or the job has no account. An empty account never falls
        -- back: the officer is told the office cannot pay.
        FallbackToServer = true,
        -- Which money (nil = cash).
        Currency = nil,
        -- The most a rank may be set to pay per interval (the Admin screen refuses more).
        MaxPerInterval = 1000,
    },

    -- The notice when someone goes on or off duty. Style "advanced": the
    -- right-hand notice with a sheriff star, green on and red off, as
    -- vorp_police shows it. "plain": the ordinary notice.
    Notice = {
        Style = "advanced",
        Dict = "BLIPS",
        Icon = "blip_ambient_sheriff",
        OnColor = "COLOR_GREEN",
        OffColor = "COLOR_RED",
        Duration = 5000,
    },

    -- The duty card (call-sign, status, time on duty, pay). Where it sits:
    -- "top-right", "top-left", "right", "bottom-right", or "off" for no card.
    -- Each player can still hide or show their own with /dutycard.
    CardPosition = "top-right",

    -- Chat commands. All off by default: the Lawman's Belt has duty on and
    -- off, the status, the call-sign and the hours, and the Ledger's roster
    -- has everyone's. Name one to bring it back, for example Toggle = "duty".
    -- Careful: vorp_police already uses onduty, offduty, dutytime,
    -- checkdutytime and dutycheck; two scripts on one name fight over it.
    -- /dutycard (hide or show the card) is on the player's own screen and always there.
    Commands = {
        Toggle = "",        -- on or off duty ("duty")
        On = "",            -- ("onduty")
        Off = "",           -- ("offduty")
        Status = "",        -- /dutystatus pursuit (no word: the list) ("dutystatus")
        Callsign = "",      -- /callsign Valentine 2 ("callsign")
        Time = "",          -- your hours today, this week, month, all time ("dutytime")
        CheckOther = "",    -- /checkdutytime <id>: supervisors and admins ("checkdutytime")
        Check = "",         -- how many lawmen are on duty, per department ("dutycheck")
    },
}

-- ----------------------------------------------------------------------------
--  Hiring, firing and ranks (the Ledger's personnel page, or these commands).
--  Only a rank with the power, in its own department, over lower ranks.
-- ----------------------------------------------------------------------------
Config.Police.Management = {
    -- Metres between the boss and someone being hired in person (0 = anywhere).
    HireDistance = 5.0,
    -- Hire, fire or re-rank someone who is not on. Needs a multijob script that
    -- poggy_core reads (Poggy Multijob); without one only online players change.
    OfflineHire = true,
    -- The job someone fired gets when no multijob script runs.
    FireToJob = "unemployed",
    FireToGrade = 0,
    -- A rank's "hire up to grade" also caps the grades it may promote to.
    CapPromotions = true,
    Commands = {
        Hire = "lawhire",   -- /lawhire <id> [grade]
        Fire = "lawfire",   -- /lawfire <id>
        Rank = "lawrank",   -- /lawrank <id> <grade>
    },
}
-- ==== /phase3:A1 ====
