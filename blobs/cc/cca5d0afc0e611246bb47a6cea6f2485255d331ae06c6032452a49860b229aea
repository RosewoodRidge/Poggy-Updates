-- ============================================================================
--  The MDT on poggy.app: your Ledger in a browser, for your lawmen and doctors.
--
--  OFF unless you turn it on. Off, nothing leaves your server and the Ledger in
--  game works exactly the same. On, your server CALLS OUT to poggy.app (it never
--  listens for anyone): it sends the records that changed, collects what your
--  people did on the website, and runs each of those through the same checks as
--  in game. Your database stays the record; the website holds a copy.
--
--  What goes up: character ids and names, the records themselves, the roster,
--  your theme. Never a Steam, Discord, Cfx.re or licence id of anybody.
--
--  To turn it on (once):
--    1. Sign in at https://poggy.app/mdt and press "Add my community". You are
--       shown a KEY and a SETUP CODE, once.
--    2. Put the key in server.cfg (never in this file, never in the database):
--           set poggy_police_web_key "ABCD-EFGH:the-long-key"
--    3. Set Enabled = true below, restart poggy_police, then in the server
--       console type:   policeweb register THE-SETUP-CODE
--    4. Each of your people types /mdtlink in game and enters the code on the
--       website. `policeweb status` says how it is going.
-- ============================================================================

Config.Web = {
    -- Send the Ledger to poggy.app. Off: nothing leaves your server.
    Enabled = false,

    -- Where the MDT lives. Do not change these.
    Api  = "https://poggy.app/api/mdt/v1/",
    Site = "poggy.app/mdt",

    -- How often your server collects what people did on the website, in seconds.
    -- poggy.app asks for the fast pace while someone has the MDT open.
    PollSeconds     = 15,
    FastPollSeconds = 3,

    -- Changed records are sent in batches: at most this many per call, and at
    -- most this many waiting (past that, the waiting list is dropped and the
    -- working set is sent again from the start).
    BatchSize  = 40,
    MaxWaiting = 5000,

    -- How many days of reports, closed warrants and cases the website keeps a
    -- copy of. Older records are fetched from your server when someone opens them.
    WorkingSetDays = 30,

    -- What people may do from the website. Each one is checked again on this
    -- server, as the linked character, with the same powers as in game. Take a
    -- line out to keep that action in game only.
    Actions = {
        "report.save",      -- write or edit a report (a draft until filed)
        "report.file",      -- file a draft (booking, jail and fines stay at the desk in game)
        "statement.save",   -- a witness statement
        "warrant.request",  -- ask for a warrant
        "warrant.sign",     -- sign one (judges and upper command; never your own)
        "warrant.deny",
        "warrant.recall",
        "case.save",        -- open or edit a case
        "case.note",        -- add a note to a case
        "case.link",        -- link a report, statement or warrant to a case
        "circular.save",    -- a circular (BOLO)
        "circular.cancel",
        "person.note",      -- a note on a person's page
        "statement.link",   -- attach a statement to a report, warrant or case
        "med.save",         -- Medical Register: a medical report, procedure or death certificate
        "med.case.save",    -- open or edit a medical case
        "med.case.note",    -- add a note to a medical case
    },

    -- Link codes for /mdtlink: how long one lasts, and how many wrong codes a
    -- website account may try in ten minutes.
    LinkCodeMinutes = 10,
    LinkWrongMax    = 5,

    -- The colours the website wears. "auto": the theme you picked for
    -- poggy_core (/poggy -> Poggy Core -> Theme). Or a preset name, e.g. "ledger".
    Theme = "auto",

    -- Commands. The console (and admins) use the first; every player the others.
    Commands = {
        Admin  = "policeweb",   -- policeweb status | register <code> | resync | unlink <charId>
        Link   = "mdtlink",     -- a link code for the website
        Unlink = "mdtunlink",   -- take this character off the website
    },
}
