Config = {}

-- true prints every pledge, buyback and sale in the server console.
Config.Debug = false

-- ---------------------------------------------------------------------------
--  Prices
-- ---------------------------------------------------------------------------
-- "markets": what an item is worth is the lowest price it has in Poggy Markets' stores right now. Items no
--            store sells use the `worth` in the list further down.
-- "list":    only the `worth` in the list counts.
Config.Prices   = "markets"
Config.Currency = "cash"

-- What the shop pays, in per cent of what the item is worth.
Config.Pays = {
    jewelry   = 30,             -- rings, necklaces, watches, coins and keepsakes
    gems      = 55,             -- cut gems and pearls
    metal     = 55,             -- gold and silver
    guns      = 35,             -- weapons
    tools     = 30,
    furniture = 25,
    goods     = 30,             -- everything else
}

-- Where Poggy Markets has a store that buys the item outright, the shop never pays more than this much of that
-- store's price, in per cent. Selling for good stays better than pawning.
Config.BelowStores = 80

-- ---------------------------------------------------------------------------
--  Buying back
-- ---------------------------------------------------------------------------
Config.Days       = 7           -- real days a player has to buy their things back
Config.Fee        = 10          -- per cent on top of what they were paid
Config.MaxTickets = 100         -- open pledges one character can have. Goods pawned together in one line are one

-- ---------------------------------------------------------------------------
--  The shop's own shelf: what nobody bought back
-- ---------------------------------------------------------------------------
Config.Shelf = {
    Markup = 50,                -- per cent on top of what the shop paid
    Least  = 50,                -- never cheaper than this, in per cent of what the item is worth
    Most   = 85,                -- never dearer than this, so it stays below the stores
    Days   = 30,                -- unsold for this long, it leaves town. 0: never. Collector's pieces always stay
}

-- ---------------------------------------------------------------------------
--  Collectors
-- ---------------------------------------------------------------------------
-- Rare things no store sells any more. The shop pays more than they cost when new, and they go up on their own as time
-- passes. Each one it takes in brings its price down a little.
Config.Collector = {
    EveryDays = 7,              -- how often prices go up, in real days
    Start     = 110,            -- what it pays on the first day, in per cent of the price when new
    Grows     = 5,              -- how much it goes up each time, in per cent of the price when new
    Drops     = 3,              -- how much each one it takes in brings the price down, in per cent
    Least     = 100,            -- it never pays less than this, in per cent of the price when new
    Most      = 500,            -- and never more than this
    Markup    = 50,             -- what buying one costs on top of what the shop pays: your own back, or off the shelf
}

-- item  = the item or weapon name.
-- price = what it cost when it was new.
-- from  = "2027-01-01": the day it stopped being sold. Prices go up from that day. Before it, players see the piece
--         announced and the shop treats it like anything else. Leave it out to start at once.
-- Any setting above can be given for one piece alone, for example grows = 10, drops = 1.
-- An item a Poggy Markets store still sells is not a collector's piece yet, whatever the date says: take it out of the
-- store too.
Config.Collectors = {
    -- { item = "pocket_watch_special", label = "Special Edition Pocket Watch", price = 100, from = "2027-01-01" },
}

-- ---------------------------------------------------------------------------
--  The shops
-- ---------------------------------------------------------------------------
-- man    = where the pawnbroker stands and which way he faces.
-- prompt = where the player stands to talk to him.
-- blip   = false leaves a shop off the map. model = "..." gives a shop its own man.
Config.Shops = {
    { id = "saint_denis", label = "Saint Denis Pawn Shop", man = vector4(2859.7334, -1202.2139, 49.5909, 11.4065), prompt = vector3(2859.5510, -1200.5347, 49.5902) },
}

Config.Man          = "s_m_m_bankclerk_01"      -- the man behind the counter
Config.TalkDistance = 1.8                       -- metres from the prompt
Config.Key          = "INPUT_CONTEXT_X"         -- R

Config.Blip = {
    Show   = true,
    Sprite = "blip_cash_bag",
    Scale  = 0.2,
}

-- ---------------------------------------------------------------------------
--  What can be pawned
-- ---------------------------------------------------------------------------
-- item  = the item or weapon name. * stands for anything: "jewelry_*" is every item that starts with jewelry_.
--         An item's own line counts before a line with *.
-- kind  = one of the kinds in Config.Pays above.
-- worth = what one costs in a shop, for items Poggy Markets does not sell. Without it, and without a price in Poggy
--         Markets, the shop does not take the item.
-- most  = the shop never pays more than this for one, whatever it is worth.
-- no    = true: never takes it.
Config.Goods = {
    -- Jewelry, watches, coins and keepsakes
    { item = "jewelry_*",                   kind = "jewelry", worth = 40 },
    { item = "provision_jewelry_*",         kind = "jewelry", worth = 25 },
    { item = "provision_ring_*",            kind = "jewelry", worth = 20 },
    { item = "provision_necklace_*",        kind = "jewelry", worth = 25 },
    { item = "provision_earring_*",         kind = "jewelry", worth = 18 },
    { item = "provision_bracelet_*",        kind = "jewelry", worth = 20 },
    { item = "provision_buckle_*",          kind = "jewelry", worth = 12 },
    { item = "provision_coin_*",            kind = "jewelry", worth = 5 },
    { item = "provision_trinket_*",         kind = "jewelry", worth = 5 },
    { item = "provision_wedding_ring",      kind = "jewelry", worth = 15 },
    { item = "provision_diamond_ring",      kind = "jewelry", worth = 60 },
    { item = "provision_watch",             kind = "jewelry", worth = 12 },
    { item = "goldring",                    kind = "jewelry", worth = 15 },
    { item = "wedding_ring",                kind = "jewelry", worth = 15 },
    { item = "crimson_brooch",              kind = "jewelry", worth = 25 },
    { item = "pocket_watch",                kind = "jewelry", worth = 10 },
    { item = "pocket_watch_*",              kind = "jewelry", worth = 20 },

    -- Cut gems and pearls
    { item = "diamond",                     kind = "gems",    worth = 15 },
    { item = "emerald",                     kind = "gems",    worth = 7.5 },
    { item = "ruby",                        kind = "gems",    worth = 6.5 },
    { item = "sapphire",                    kind = "gems",    worth = 6.5 },
    { item = "opal",                        kind = "gems",    worth = 5 },
    { item = "topaz",                       kind = "gems",    worth = 4 },
    { item = "amethyst",                    kind = "gems",    worth = 4 },
    { item = "garnet",                      kind = "gems",    worth = 4 },
    { item = "turquoise",                   kind = "gems",    worth = 3 },
    { item = "resource_diamond",            kind = "gems",    worth = 15 },
    { item = "resource_emerald",            kind = "gems",    worth = 7.5 },
    { item = "resource_ruby",               kind = "gems",    worth = 6.5 },
    { item = "resource_sapphire",           kind = "gems",    worth = 6.5 },
    { item = "resource_opal",               kind = "gems",    worth = 5 },
    { item = "pearl",                       kind = "gems",    worth = 3 },
    { item = "goldpearl",                   kind = "gems",    worth = 5 },
    { item = "blackpearl",                  kind = "gems",    worth = 5 },
    { item = "bluepearl",                   kind = "gems",    worth = 4 },
    { item = "redpearl",                    kind = "gems",    worth = 4 },

    -- Gold and silver
    { item = "goldbar",                     kind = "metal",   worth = 12 },
    { item = "gold_bar",                    kind = "metal",   worth = 12 },
    { item = "resource_gold_bar",           kind = "metal",   worth = 12 },
    { item = "gold",                        kind = "metal",   worth = 4 },
    { item = "goldnugget",                  kind = "metal",   worth = 2.4 },
    { item = "gold_nugget",                 kind = "metal",   worth = 2.4 },
    { item = "golden_nugget",               kind = "metal",   worth = 2.4 },
    { item = "silverbar",                   kind = "metal",   worth = 2.5 },
    { item = "silver_bar",                  kind = "metal",   worth = 2.5 },
    { item = "silver_ingot",                kind = "metal",   worth = 2.5 },
    { item = "resource_silver_bar",         kind = "metal",   worth = 2.5 },
    { item = "platinum",                    kind = "metal",   worth = 8 },

    -- Weapons. `most` keeps each one below what a fence pays: pawning is legal, fencing is not. If the fence on your
    -- server pays less than these figures suggest, lower them.
    { item = "WEAPON_PISTOL_VOLCANIC",                  kind = "guns",  worth = 90,     most = 70 },
    { item = "WEAPON_PISTOL_M1899",                     kind = "guns",  worth = 240,    most = 84 },
    { item = "WEAPON_PISTOL_SEMIAUTO",                  kind = "guns",  worth = 320,    most = 112 },
    { item = "WEAPON_PISTOL_MAUSER",                    kind = "guns",  worth = 320,    most = 112 },
    { item = "WEAPON_REVOLVER_CATTLEMAN",               kind = "guns",  worth = 46,     most = 14 },
    { item = "WEAPON_REVOLVER_CATTLEMAN_MEXICAN",       kind = "guns",  worth = 50,     most = 17.5 },
    { item = "WEAPON_REVOLVER_DOUBLEACTION",            kind = "guns",  worth = 22,     most = 7 },
    { item = "WEAPON_REVOLVER_DOUBLEACTION_GAMBLER",    kind = "guns",  worth = 30,     most = 10.5 },
    { item = "WEAPON_REVOLVER_SCHOFIELD",               kind = "guns",  worth = 100,    most = 35 },
    { item = "WEAPON_REVOLVER_LEMAT",                   kind = "guns",  worth = 40,     most = 14 },
    { item = "WEAPON_REVOLVER_NAVY",                    kind = "guns",  worth = 200,    most = 70 },
    { item = "WEAPON_REPEATER_CARBINE",                 kind = "guns",  worth = 40,     most = 14 },
    { item = "WEAPON_REPEATER_WINCHESTER",              kind = "guns",  worth = 92,     most = 16.8 },
    { item = "WEAPON_REPEATER_HENRY",                   kind = "guns",  worth = 56,     most = 19.6 },
    { item = "WEAPON_REPEATER_EVANS",                   kind = "guns",  worth = 64,     most = 22.4 },
    { item = "WEAPON_RIFLE_VARMINT",                    kind = "guns",  worth = 72,     most = 5.6 },
    { item = "WEAPON_RIFLE_SPRINGFIELD",                kind = "guns",  worth = 156,    most = 28 },
    { item = "WEAPON_RIFLE_BOLTACTION",                 kind = "guns",  worth = 110,    most = 38.5 },
    { item = "WEAPON_RIFLE_ELEPHANT",                   kind = "guns",  worth = 150,    most = 52.5 },
    { item = "WEAPON_SHOTGUN_SAWEDOFF",                 kind = "guns",  worth = 80,     most = 28 },
    { item = "WEAPON_SHOTGUN_DOUBLEBARREL",             kind = "guns",  worth = 106,    most = 14 },
    { item = "WEAPON_SHOTGUN_DOUBLEBARREL_EXOTIC",      kind = "guns",  worth = 60,     most = 21 },
    { item = "WEAPON_SHOTGUN_PUMP",                     kind = "guns",  worth = 160,    most = 56 },
    { item = "WEAPON_SHOTGUN_REPEATING",                kind = "guns",  worth = 240,    most = 84 },
    { item = "WEAPON_SHOTGUN_SEMIAUTO",                 kind = "guns",  worth = 320,    most = 112 },
    { item = "WEAPON_SNIPERRIFLE_ROLLINGBLOCK",         kind = "guns",  worth = 320,    most = 112 },
    { item = "WEAPON_SNIPERRIFLE_CARCANO",              kind = "guns",  worth = 400,    most = 140 },
    { item = "WEAPON_BOW",                              kind = "guns",  worth = 16,     most = 2.1 },
    { item = "WEAPON_BOW_IMPROVED",                     kind = "guns",  worth = 22,     most = 7.7 },
    { item = "WEAPON_MELEE_KNIFE",                      kind = "guns",  worth = 8,      most = 2.8 },
    { item = "WEAPON_MELEE_KNIFE_JAWBONE",              kind = "guns",  worth = 20,     most = 7 },
    { item = "WEAPON_MELEE_KNIFE_CIVIL_WAR",            kind = "guns",  worth = 24,     most = 8.4 },
    { item = "WEAPON_MELEE_KNIFE_VAMPIRE",              kind = "guns",  worth = 30,     most = 10.5 },
    { item = "WEAPON_MELEE_KNIFE_TRADER",               kind = "guns",  worth = 16,     most = 5.6 },
    { item = "WEAPON_MELEE_MACHETE",                    kind = "guns",  worth = 20,     most = 7 },
    { item = "WEAPON_MELEE_MACHETE_HORROR",             kind = "guns",  worth = 30,     most = 10.5 },
    { item = "WEAPON_MELEE_MACHETE_COLLECTOR",          kind = "guns",  worth = 30,     most = 10.5 },
    { item = "WEAPON_MELEE_CLEAVER",                    kind = "guns",  worth = 12,     most = 4.2 },
    { item = "WEAPON_MELEE_HATCHET",                    kind = "guns",  worth = 12,     most = 2.24 },
    { item = "WEAPON_MELEE_HATCHET_DOUBLE_BIT",         kind = "guns",  worth = 10,     most = 3.5 },
    { item = "WEAPON_MELEE_HATCHET_HUNTER",             kind = "guns",  worth = 8,      most = 2.8 },
    { item = "WEAPON_THROWN_THROWING_KNIVES",           kind = "guns",  worth = 5,      most = 1.75 },
    { item = "WEAPON_THROWN_TOMAHAWK",                  kind = "guns",  worth = 8,      most = 2.8 },
    { item = "WEAPON_THROWN_TOMAHAWK_ANCIENT",          kind = "guns",  worth = 12,     most = 4.2 },
    { item = "WEAPON_THROWN_BOLAS",                     kind = "guns",  worth = 12,     most = 4.2 },

    -- Tools
    { item = "pickaxe",                     kind = "tools",   worth = 1.2 },
    { item = "pickaxe_*",                   kind = "tools",   worth = 3 },
    { item = "lumberjack_axe",              kind = "tools",   worth = 1.6 },
    { item = "lumberaxe",                   kind = "tools",   worth = 1.6 },
    { item = "axe",                         kind = "tools",   worth = 5 },
    { item = "shovel",                      kind = "tools",   worth = 2.5 },
    { item = "hoe",                         kind = "tools",   worth = 2 },
    { item = "goldpan",                     kind = "tools",   worth = 0.64 },
    { item = "goldcraddlestand",            kind = "tools",   worth = 4 },
    { item = "fishingrod",                  kind = "tools",   worth = 2.8 },
    { item = "fishingrod_pro",              kind = "tools",   worth = 4.5 },
    { item = "hoofknife",                   kind = "tools",   worth = 3.2 },
    { item = "handsaw",                     kind = "tools",   worth = 2 },
    { item = "hammer",                      kind = "tools",   worth = 1.5 },
    { item = "ironhammer",                  kind = "tools",   worth = 2 },
    { item = "lantern",                     kind = "tools",   worth = 3 },
    { item = "WEAPON_FISHINGROD",           kind = "tools",   worth = 2.8 },
    { item = "WEAPON_LASSO",                kind = "tools",   worth = 8,      most = 2.8 },
    { item = "WEAPON_LASSO_REINFORCED",     kind = "tools",   worth = 20,     most = 7 },
    { item = "WEAPON_MELEE_LANTERN",        kind = "tools",   worth = 3 },
    { item = "WEAPON_KIT_METAL_DETECTOR",   kind = "tools",   worth = 20 },

    -- Other goods
    { item = "camera",                      kind = "goods",   worth = 12 },
    { item = "guitar",                      kind = "goods",   worth = 8 },
    { item = "banjo",                       kind = "goods",   worth = 8 },
    { item = "fiddle",                      kind = "goods",   worth = 8 },
    { item = "harmonica",                   kind = "goods",   worth = 2 },
    { item = "WEAPON_KIT_BINOCULARS",       kind = "goods",   worth = 12 },
    { item = "WEAPON_KIT_BINOCULARS_IMPROVED", kind = "goods", worth = 20 },
    { item = "WEAPON_KIT_CAMERA",           kind = "goods",   worth = 12 },
    { item = "WEAPON_KIT_CAMERA_ADVANCED",  kind = "goods",   worth = 25 },

    -- Furniture. Every housing script has its own item names and prices, so these are yours to fill in: one line for
    -- each piece, or one line with * for all of them at one price.
    -- { item = "furniture_chair01",        kind = "furniture", worth = 4 },
    -- { item = "furniture_*",              kind = "furniture", worth = 3 },
}
