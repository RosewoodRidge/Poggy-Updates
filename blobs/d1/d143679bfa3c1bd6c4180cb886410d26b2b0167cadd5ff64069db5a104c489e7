-- ============================================================================
--  Poggy Police & Witnesses: general settings.
--  The language is picked in translations.lua. The witnesses are set up in
--  config/witnesses.lua; police, the Ledger and the web Ledger in their own
--  files. Crime events themselves are not here: they live in the database and
--  are made in the designer (/witnessdesigner, or /poggy -> Police & Witnesses).
-- ============================================================================

Config = Config or {}

-- Print what the script decides (incidents, witnesses, alerts, duty) to the
-- server console. Leave off on a live server.
Config.Debug = false

-- Where a player's jobs come from. poggy_core reads them (0.25.0); this only
-- says which store to prefer when a server has more than one.
Config.Jobs = {
    -- auto: poggy_core decides (poggy_multijob when it runs, else VORP's own
    -- multijob, else the framework's one job). framework: only the job the
    -- character wears. custom: your own resource, below.
    Source = "auto",
    -- For Source = "custom": your resource and its server exports.
    -- JobsOfExport(src) returns a list of { name, grade, active }.
    Custom = { Resource = "", HasJobExport = "", JobsOfExport = "" },
    -- Held jobs count for the roster and records. Only the job a character is
    -- wearing counts for duty, alerts and powers.
    HeldJobsCount = true,
}

-- Law jobs: the jobs "@law" means in an event's alert and exempt lists, and
-- the jobs the duty check looks at. Exact job names, as your framework has
-- them. poggy_core's own law list (job.isLaw) also counts.
-- vallaw rholaw blklaw strlaw stdenlaw are RSG's stock law jobs.
Config.LawJobs = {
    "police",
    "sheriff",
    "marshal",
    "vallaw",
    "rholaw",
    "blklaw",
    "strlaw",
    "stdenlaw",
}

-- Medical jobs: the jobs "@medical" means in an event's alert list.
-- poggy_core's own medical list (job.isMedical) also counts.
Config.MedicalJobs = {
    "doctor",
    "medic",
}

-- Only lawmen ON DUTY get law alerts, and the NPC posse rides only when none
-- are on duty. Off: every lawman counts as on duty.
Config.DutyCheckEnabled = true

-- Which duty script decides who is on duty.
Config.Duty = {
    -- "auto" uses the first duty script it finds running: outsider_policeman,
    -- vorp_police, rsg-lawman, qbr-policejob, bcc-law, then your framework
    -- through poggy_core. Or name one: "outsider_policeman", "vorp_police",
    -- "rsg_lawman", "qbr_policejob", "bcc_law", "framework", "custom", or
    -- "job_only" (everyone with a law job counts as on duty).
    Preset = "auto",
    -- When the duty script cannot say: "job_only" counts every law job as on
    -- duty, "off_duty" counts nobody.
    Fallback = "job_only",
    -- Seconds a player's duty answer is remembered. A duty state bag change
    -- or a job change forgets it at once.
    CacheSeconds = 10,
    -- For Preset = "custom": your duty script's resource name, its server
    -- export that takes (source, job) and returns true when on duty, and/or a
    -- player state bag key that is true when on duty. The jail keys are
    -- optional: an export (source) -> true when jailed, a state bag that is
    -- true when jailed, and an export (source, minutes, reason) that jails.
    Custom = {
        Resource = "",
        Export = "",
        StateBag = "",
        IsJailedExport = "",
        JailedStateBag = "",
        JailExport = "",
    },
}

-- Optional: a line of Lua that returns true when a player is on duty, for a
-- duty script none of the presets read. Leave it "" to use the preset.
-- These names can be used in it as they are: playerid (server id), job,
-- jobGrade, charId, identifier. Example:
--   "return exports['my_duty']:IsOnDuty(playerid)"
Config.DutyExportCall = ""
