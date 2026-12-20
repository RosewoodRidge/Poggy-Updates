-- ============================================================================
--  The Records Office (1.2.0): a clerk's desk where anyone may change their
--  character's name for a fee, and file requests (public records and the
--  like) that the ranks you choose are told about and answer.
--  Its own screen, apart from the Ledger and the Belt. Needs Config.Police on.
--
--  Who is told about each kind of request is ticked in game, by a server
--  admin, on the Records Office screen (Who is told). DefaultRecipients below
--  is only used until an admin has saved a choice for that kind.
-- ============================================================================

Config = Config or {}
Config.Police = Config.Police or {}

Config.Police.Records = {
    Enabled = true,

    -- Opens the screen from anywhere for whoever may answer requests (and
    -- admins). Everyone else is told to go to the desk. Empty: no command.
    Command = "records",

    -- Metres from a desk's prompt point a player may stand to use it.
    Distance = 2.0,

    -- The desks. prompt: where the player stands. npc: the clerk (leave out
    -- for none). blip: a map marker (leave out for none).
    Offices = {
        {
            label = "Blackwater Records Office",
            prompt = { x = -769.3549, y = -1236.2836, z = 44.4639 },
            npc = { model = "cs_nbxreceptionist_01", coords = { x = -769.3683, y = -1237.8944, z = 44.4639, h = 357.1509 } },
            -- blip = { sprite = "blip_post_office", name = "Records Office" },
        },
    },

    -- The fees go into this office's bank account (its job name, through
    -- Poggy Banking) once a request is granted. Empty: the fees go nowhere.
    Account = "",

    -- ------------------------------------------------------------------
    --  Change of name
    -- ------------------------------------------------------------------
    NameChange = {
        Enabled = true,
        Price = 5000,
        -- false: the name changes at once when paid. true: it is filed as a
        -- request and changes only when someone approves it (the fee is
        -- held, and given back if it is denied).
        Approval = false,
        -- Days before the same character may change their name again (0 = no wait).
        CooldownDays = 7,
        -- Letters in each of the first and last name.
        MinLength = 2,
        MaxLength = 20,
        -- Words a name may not contain (lower case, part of a word counts).
        Blocked = {},
    },

    -- ------------------------------------------------------------------
    --  Requests
    -- ------------------------------------------------------------------
    Requests = {
        Enabled = true,
        -- Requests one character may have waiting at once.
        MaxOpen = 3,
        -- Letters a request must have, and may have.
        MinLength = 10,
        MaxLength = 1000,
        -- A denied or withdrawn request gets its fee back.
        RefundOnDeny = true,
        -- Who is told until an admin ticks ranks in game: rank names, matched
        -- in every office (case, spaces and underscores do not matter).
        DefaultRecipients = { "Commissioner" },
        -- The kinds of request. id never changes once players have used it.
        Types = {
            { id = "public_records", label = "Public records request", price = 0,
              hint = "Which record you want (a report, a warrant, a case, a fine), whose it is, and what for." },
            { id = "other", label = "Something else", price = 0,
              hint = "What you are asking for, and why." },
        },
    },
}
