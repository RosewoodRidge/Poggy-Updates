-- ============================================================================
--  The Sheriff's Ledger: the records book lawmen open at an office desk (or in
--  the field with the Case Book). Reports, booking and sentences, fines,
--  warrants, circulars, cases, statements, the Register of Persons and the
--  statute book. It needs Config.Police.Enabled as well.
--
--  The statute book itself (the laws, their days, fines, bond and bounty) is
--  not here: it lives in the database and is edited in the Ledger, Admin ->
--  Statutes. Words on every screen are in translations.lua (ld_ keys).
-- ============================================================================

Config.Ledger = {
    -- The records book. Off: no Ledger at the desks, no /mdt.
    Enabled = false,

    -- The wording on the screens: "period" (Sheriff's Ledger, Circular, Day
    -- Book) or "modern" (MDT, BOLO, Dashboard).
    Words = "period",

    -- The look of the Ledger and the Records Office: true, old paper and dark
    -- ink whatever the server's theme is; false, the server's Poggy theme.
    Paper = true,

    -- Commands. /mdt opens the Ledger where the owner allows it outside a desk
    -- (FieldAccess). The Lawman's Belt (/police, or its key) opens it too, and
    -- its Book button opens the arrest report for the person in front of you.
    -- QuickCommand: a name such as "lawreport" brings back /lawreport
    -- arrest|warrant|incident|fine (old poggy_mdt uses that name too: only one
    -- of the two may have it). Set a name to "" to leave that command out.
    Command = "mdt",
    QuickCommand = "",

    -- Where the full Ledger may be opened:
    --   "desk"     only at an office desk (the Case Book still works in the field)
    --   "anywhere" /mdt works anywhere for lawmen
    FieldAccess = "anywhere",

    -- The Case Book: the field part of the Ledger (person look-up, the open
    -- case, statements, a fine, a quick report). Opened with this command, or by
    -- using this inventory item. Leave Item "" for no item.
    CaseBook = {
        Command = "",   -- "casebook" brings back /casebook (the Belt's Ledger button opens it)
        Item = "",
    },

    -- Office desks: a lawman or judge stands here and a prompt opens the Ledger. `office` is the
    -- code record numbers start with when a report is written at this desk.
    Desks = {
        { label = "Valentine Sheriff's Office",  office = "VAL", coords = { x = -278.52,  y = 805.04,   z = 119.43 } },
        { label = "Strawberry Sheriff's Office", office = "STR", coords = { x = -1812.37, y = -355.89,  z = 164.70 } },
        { label = "Blackwater Sheriff's Office", office = "BLK", coords = { x = -761.76,  y = -1268.18, z = 44.04 } },
        { label = "Rhodes Sheriff's Office",     office = "RHO", coords = { x = 1361.99,  y = -1302.32, z = 77.85 } },
        { label = "Saint Denis Police",          office = "STD", coords = { x = 2507.56,  y = -1301.95, z = 49.00 } },
        { label = "Tumbleweed Sheriff's Office", office = "TUM", coords = { x = -5531.36, y = -2929.99, z = -1.31 } },
        { label = "Annesburg Sheriff's Office",  office = "ANN", coords = { x = 2908.03,  y = 1308.82,  z = 44.90 } },
        { label = "Armadillo Sheriff's Office",  office = "ARM", coords = { x = -3621.33, y = -2607.36, z = -13.29 } },
    },
    -- How close (metres) to a desk the prompt shows.
    DeskRadius = 2.5,

    -- Record numbers. {office} the desk's code (or Office below), {year} the
    -- in-character year, {kind} the letter for the kind of record, {seq} the
    -- running number (Pad digits). Each office, year and kind counts by itself.
    Numbers = {
        Pattern = "{office}-{year}-{kind}{seq}",
        Office = "VAL",
        YearOffset = -127,      -- added to the real year: 2026 reads as 1899
        Pad = 4,
        -- The Medical Register's numbers: medical reports, procedures, death
        -- certificates and medical cases.
        Kinds = { report = "R", warrant = "W", fine = "F", circular = "C", case = "K", statement = "S",
                  med_report = "M", med_procedure = "P", death_cert = "DC", med_case = "MC" },
    },

    -- Sentencing. The server works the sentence out from the counts; nobody's
    -- game sends a number. Each count's days and fine are kept inside the
    -- statute's range, multiplied by how many counts, then the plea and any
    -- reduction come off, then the officer's rank cap applies (RankJailLimits).
    Sentencing = {
        GuiltyPleaPercent = 25,     -- off the days and the fine for a guilty plea
        NoContestPercent = 10,      -- for "no contest"
        MaxReductionPercent = 50,   -- the most an officer may take off on top
        MinutesPerDay = 1,          -- real minutes in jail for one sentenced day
        RepeatMultiplier = 1.0,     -- days x this when the person was sentenced in the last RepeatWindowDays
        RepeatWindowDays = 30,
        -- true: a rank may hand out only so much jail time (set per rank under
        -- Departments, or DefaultJailCapDays below). false: no rank is limited,
        -- only the law's own range counts. Fines keep their limits either way.
        RankJailLimits = true,
        -- Used when the departments part says nothing about the rank's cap.
        DefaultJailCapDays = 120,
        DefaultFineCap = 1000,
        -- Jailing from the Ledger needs the prisoner this close (metres) to the
        -- officer, by the server's own positions.
        BookingDistance = 10.0,
    },

    -- Bringing in your own penal code (a JSON file of charges, such as the
    -- one a server's website charge calculator reads). Also by hand at any
    -- time: Ledger -> Statutes -> Import, or `policeimport statutes <file>
    -- [modifiers file] [dry]` in the server console.
    Statutes = {
        -- Read once at start, while the book still holds only the starter
        -- laws: a https:// address, "@resource/file.json" (a file in any
        -- resource) or a .json file inside this one. "" = no import at start.
        ImportFrom = "",
        ImportModifiersFrom = "",   -- the same, for the sentencing modifiers file
        -- One month in the file is this many sentence days (one sentence day is
        -- MinutesPerDay real minutes in jail).
        MonthsAs = 1,
        -- An imported law's least time and fine, as a share of its most:
        -- 0 = the officer picks anything from nothing up to the most;
        -- 100 = always the most (what a charge calculator usually recommends).
        LeastPercent = 0,
        -- An imported law's bond is its most fine times this (0 = no bond).
        -- Capital crimes get no bail.
        BondTimesFine = 1.5,
    },

    -- Fines are debts in the Ledger until paid.
    Fines = {
        -- Take the fine from the person's cash on the spot when they are online
        -- and have it. Off: every fine is owed and paid at an office (/payfine).
        TakeFromCash = true,
        DueDays = 7,                -- real days to pay before the fine is overdue
        -- An overdue fine becomes a warrant request (statute T-506).
        OverdueWarrant = false,
        -- Pay fines into the department's job account in poggy_banking.
        -- Account: a job name to always pay into, or "" for the fining officer's job.
        CreditJobAccount = true,
        Account = "",
        PayCommand = "payfine",
    },

    Warrants = {
        ExpiryDays = 7,             -- a signed warrant lapses after this many real days
        -- Minutes after which a request signs itself when nobody on the server
        -- may sign warrants. 0: never.
        AutoSignMinutes = 0,
        DeadOrAlive = true,         -- the "dead or alive" box on a warrant
    },

    Circulars = {
        ExpiryDays = 3,             -- 0: until cancelled
    },

    Search = {
        MinChars = 2,
        PageSize = 25,
        -- When the Register has few matches, also look in the framework's
        -- characters and add them to the Register.
        Framework = true,
    },

    -- Deleting archives a record (hidden, restorable, logged). On: the
    -- records_purge power may also remove one for good, after typing its number.
    PermanentDelete = false,

    -- When true, changing a record that already exists asks for a reason,
    -- kept in the audit trail.
    EditReason = false,

    -- Writing up a call from the Day Book: true puts the real name of whoever
    -- did it on the report, even when they wore a mask. false puts "Unknown
    -- person" there (the charge stays), and the name never leaves the server:
    -- lawmen have to find out who it was.
    NameSuspects = true,

    -- Used only while the departments part of the script is not running:
    -- every law job may do these (jail and fine only on duty), medical jobs
    -- keep the Medical Register, admins may archive and set up but do not
    -- read every book, and signing a warrant needs at least SignGrade and a
    -- grade above the requester's.
    Fallback = {
        Powers = { "records_write", "warrant_request", "fine", "jail", "investigate" },
        SignGrade = 3,
    },
}
