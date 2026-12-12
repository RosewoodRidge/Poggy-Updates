--[[===========================================================================
    poggy_banking · config/config.lua
    ---------------------------------------------------------------------------
    The bank. Branches, accounts, wires, safe deposit boxes, the banker job and
    the admin view. Everything here has a working default.

    Loans and collateral live in config/loans.lua
    The ledger lives in          config/treasury.lua
    Player-facing text in translations.lua
===========================================================================]]--

Config = Config or {}

-- ===========================================================================
--  1.  MODULES
-- ===========================================================================

Config.Modules = {
    -- Loans with automatic payments and interest, backed by collateral.
    -- See config/loans.lua.
    loans    = true,

    -- Safe deposit boxes: a container per character at each branch, in your
    -- framework's own inventory.
    safebox  = true,

    -- The ledger: every fee and all loan interest lands in one account an
    -- admin can read. See config/treasury.lua. The bank works exactly the
    -- same with this off; fees and interest simply leave the economy.
    treasury = true,
}

-- ===========================================================================
--  2.  GENERAL
-- ===========================================================================

-- Verbose console output. Leave false on a live server.
Config.debug = false

-- Currency symbol shown in the interface.
Config.currency = "$"

-- Key that opens the bank at a branch. Names are the controls in
-- poggy_core's prompt library; "G" is INPUT_CONTEXT_A on RDR2.
Config.openKey = "G"

-- How close a player must stand to the counter before the prompt shows.
Config.interactionDistance = 2.5

-- Which branch a wage or a script payment lands in when a script pays "the
-- bank" without naming a branch (money.add with currency = 'bank'):
--   "first"  the account the character opened first
--   "last"   the account the character last used at a counter
Config.HomeBranch = "last"

-- On RSG Core and QBCore RedM the framework has a bank balance of its own.
-- poggy_banking keeps it equal to the character's total across branches, so
-- anything that reads it directly still sees the right number. If something
-- writes it directly (a script that does not go through poggy_core), the
-- difference is applied to the home branch the next time the character
-- loads, and logged. Set false to leave the framework's field alone.
Config.MirrorFrameworkBank = true

-- ===========================================================================
--  3.  BRANCHES
--  ---------------------------------------------------------------------------
--  Each key is a branch id and never changes once players have accounts:
--  accounts, safe boxes and wires are keyed on it. The label can change.
--
--  hours: opening hours in game time, or false to stay open. Outside hours
--  the clerk is gone and the prompt says the bank is closed.
-- ===========================================================================

Config.Branches = {
    Valentine = {
        label   = "Bank of Valentine",
        coords  = vector3(-308.02, 773.82, 116.70),
        heading = 18.69,
        npc     = { model = "S_M_M_BankClerk_01", coords = vector3(-308.02, 773.82, 116.70), heading = 18.69 },
        blip    = true,
        hours   = false,
        safebox = { enabled = true, slots = 10, maxSlots = 100, slotPrice = 10.0, weapons = true },
    },
    Blackwater = {
        label   = "Blackwater Bank",
        coords  = vector3(-813.18, -1277.60, 43.68),
        heading = 176.86,
        npc     = { model = "S_M_M_BankClerk_01", coords = vector3(-813.18, -1275.42, 42.64), heading = 176.86 },
        blip    = true,
        hours   = { open = 7, close = 21 },
        safebox = { enabled = true, slots = 10, maxSlots = 100, slotPrice = 10.0, weapons = true },
    },
    Armadillo = {
        label   = "Armadillo Bank",
        coords  = vector3(-3666.07, -2626.57, -13.59),
        heading = 2.05,
        npc     = { model = "S_M_M_BankClerk_01", coords = vector3(-3666.13, -2628.60, -12.59), heading = 2.05 },
        blip    = true,
        hours   = { open = 6, close = 22 },
        safebox = { enabled = true, slots = 10, maxSlots = 100, slotPrice = 10.0, weapons = true },
    },
    SaintDenis = {
        label   = "Lemoyne National Bank",
        coords  = vector3(2644.08, -1292.21, 52.29),
        heading = 30.64,
        npc     = { model = "S_M_M_BankClerk_01", coords = vector3(2645.12, -1294.37, 51.25), heading = 30.64 },
        blip    = true,
        hours   = false,
        safebox = { enabled = true, slots = 10, maxSlots = 100, slotPrice = 10.0, weapons = true },
    },
    Rhodes = {
        label   = "Rhodes Bank",
        coords  = vector3(1294.14, -1303.06, 77.04),
        heading = 327.08,
        npc     = { model = "S_M_M_BankClerk_01", coords = vector3(1292.84, -1304.74, 76.04), heading = 327.08 },
        blip    = true,
        hours   = { open = 7, close = 21 },
        safebox = { enabled = false, slots = 10, maxSlots = 50, slotPrice = 10.0, weapons = true },
    },
}

-- Map blip sprite for branches.
Config.BlipSprite = -2128054417

-- ===========================================================================
--  4.  WIRES AND TRANSFERS
--  ---------------------------------------------------------------------------
--  A wire moves money between two of your own accounts, or to another
--  character's account at a different branch. It leaves at once and arrives
--  after `hours` of real time; until then it is in transit and cannot be
--  spent. Fees go to the ledger when it is on, and are deleted when not.
-- ===========================================================================

Config.Wires = {
    enabled  = true,
    hours    = 1.0,      -- real hours in transit (0 = instant)
    feePct   = 2.0,      -- percent of the amount
    feeMin   = 0.25,     -- never less than this
    minimum  = 1.0,      -- smallest wire
}

-- A transfer to another character at the SAME branch is immediate.
Config.Transfers = {
    enabled  = true,
    feePct   = 1.0,
    feeMin   = 0.10,
    minimum  = 0.25,
}

-- Withdrawals. levyPct is a percent taken on top of each withdrawal
-- (0 = none); it goes to the ledger when that is on.
Config.Withdrawals = {
    minimum = 0.25,
    levyPct = 0.0,
}

-- ===========================================================================
--  5.  JOBS AND ACCESS
-- ===========================================================================

-- Jobs that count as bank staff. Names must match your framework's jobs
-- exactly. Grades are minimums.
Config.Jobs = {
    -- Can open the loans desk: issue loans by hand, review borrowers, cancel
    -- and write off loans, seize and return collateral.
    banker = { jobs = { "banker" }, minGrade = 0 },
    -- Can open the admin view (every account, adjustments). Admin groups
    -- (poggy_core's admin levels) always can.
    manager = { jobs = { "banker" }, minGrade = 3 },
    -- Can open the Records tab at any bank: look a person up and read their
    -- loans, what they put up, and who holds it now. Read only. Meant for
    -- the law. Bank staff and admins always can.
    records = { jobs = { "sheriff", "marshal", "police" }, minGrade = 0 },
    -- Can open the Treasury tab: see what the treasury and every job account
    -- holds, move money between the treasury and a job account, open job
    -- accounts and set their ranks and daily limit. They cannot do any of
    -- that for a job they hold themselves, and cannot make money: correcting
    -- the treasury's balance is for admins. An empty list means admins only.
    -- Example: jobs = { "treasurer" }
    treasurer = { jobs = {}, minGrade = 0 },
}

-- Job accounts: one account for a job (a newspaper, a saloon, the sheriff's
-- office). Its members open it at any counter, on the Job Accounts tab.
-- Other scripts can pay into it; Poggy Screens sends a job's advertising
-- rent there by itself. They can also be set up in game from the bank menu
-- (admins and Config.Jobs.treasurer); for the same job, that one wins.
--   job         the job's name, exactly as your framework has it
--   label       the account's name on the bank screen
--   view        lowest rank that sees the account and may deposit
--   withdraw    lowest rank that may take money out
--   dailyLimit  the most one member may take out in 24 hours (0 = no limit)
--   noLimit     lowest rank the daily limit does not apply to (99 = everyone has it)
-- Admins and the treasurer job run them from the Treasury tab.
Config.JobAccounts = {
    -- The most one treasurer (not an admin) may move out of the treasury into
    -- job accounts in 24 hours. 0 = no limit.
    treasurerDailyLimit = 0,

    accounts = {
        -- { job = "newspaper", label = "The Tribune", view = 0, withdraw = 2, dailyLimit = 100, noLimit = 3 },
    },
}

-- ===========================================================================
--  6.  LOGGING
-- ===========================================================================

Config.Webhooks = {
    -- Discord webhook URLs, or "" for none. Only discord.com webhooks are
    -- accepted, so the field cannot be used to POST to an arbitrary host.
    transactions = "",   -- deposits, withdrawals, transfers, wires
    admin        = "",   -- admin adjustments
    loans        = "",   -- loans issued, paid, defaulted; collateral seized, returned
}

-- How many rows the history tab shows per page.
Config.HistoryPageSize = 40
