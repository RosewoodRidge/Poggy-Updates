--[[
    Poggy Mining - settings

    Three files make up the config:
      config/config.lua   this file: pickaxes, mining, forges, the shop, access
      config/mines.lua    where the mines are and what ore each one gives
      config/recipes.lua  what the forge can make: bars, pickaxes, repairs

    Every item named here must exist in your items table. The script adds the
    ones it brings on VORP by itself; on RSG and QBR it prints the names to add
    when it starts.
]]

Config = Config or {}

-- Prints extra lines in the server and F8 consoles. Leave off on a live server.
Config.Debug = false

-- ============================================================================
--  Pickaxes
-- ============================================================================
-- One row per tier, weakest first. A player takes a pickaxe out by using it from
-- their inventory.
--   item        the inventory item
--   tier        1 is the weakest. Weak points and finds ask for a tier
--               (Config.Face and Config.Finds below).
--   durability  swings a new pickaxe of this tier lasts: a random number
--               between the two
--   yield       what this pickaxe can dig, and how much of it per swing.
--               1.5 means one every swing and a second one half the time.
--               An ore that is not listed cannot be dug with this pickaxe.
--               (Except one with a minTier that no pickaxe lists: see
--               Config.MineralMines in mines.lua.)
--   prop        the pickaxe model held in the hand while it is out
--   vein        extra ore from veins: 1.5 pulls half as much again out of a
--               vein. Better pickaxes get more out of every vein.
--   check       its skill checks (poggy_skillcheck): speed 1-5 (needle
--               speed, lower is easier), difficulty 1-5 (zone size, lower is
--               easier), great 0-100 (percent of the zone that is great).
Config.Pickaxes = {
    {
        item = "pickaxe", tier = 1, durability = { 20, 25 }, prop = "p_pickaxe01x",
        vein = 1.0, check = { speed = 4, difficulty = 4, great = 20 },
        yield = { coal = 1.0, ironore = 1.0, zincore = 1.0, nickelore = 1.0, sulfur = 1.0, nitrite = 1.0 },
    },
    {
        item = "pickaxe_iron", tier = 2, durability = { 40, 60 }, prop = "p_pickaxe01x",
        vein = 1.1, check = { speed = 3, difficulty = 4, great = 25 },
        yield = { coal = 1.5, ironore = 1.5, zincore = 1.5, nickelore = 1.5, sulfur = 1.5, nitrite = 1.5, copperore = 1.0 },
    },
    {
        item = "pickaxe_copper", tier = 3, durability = { 60, 80 }, prop = "p_pickaxe01x",
        vein = 1.2, check = { speed = 3, difficulty = 3, great = 30 },
        yield = { coal = 1.75, ironore = 1.75, zincore = 1.75, nickelore = 1.75, sulfur = 1.75, nitrite = 1.75, copperore = 1.75 },
    },
    {
        item = "pickaxe_steel", tier = 4, durability = { 90, 120 }, prop = "p_pickaxe01x",
        vein = 1.35, check = { speed = 3, difficulty = 2, great = 35 },
        yield = { coal = 2.0, ironore = 2.0, zincore = 2.0, nickelore = 2.0, sulfur = 2.0, nitrite = 2.0, copperore = 2.0, silverore = 1.0, golden_nugget = 1.0 },
    },
    {
        item = "pickaxe_blacksteel", tier = 5, durability = { 150, 200 }, prop = "p_pickaxe01x",
        vein = 1.5, check = { speed = 2, difficulty = 2, great = 40 },
        yield = { coal = 2.5, ironore = 2.5, zincore = 2.5, nickelore = 2.5, sulfur = 2.5, nitrite = 2.5, copperore = 2.5, silverore = 1.5, golden_nugget = 1.5, platinumore = 1.0 },
    },
}

-- ============================================================================
--  Mining
-- ============================================================================
Config.Mining = {
    -- The shortest time between two strikes, in seconds. One click is one
    -- swing; the swing animation sets the pace, this only stops anyone
    -- striking faster than it (the server refuses quicker strikes).
    SwingTime = 1.5,

    -- Ore per strike before the pickaxe's yield is applied. 2 doubles everything.
    BaseAmount = 1,

    -- Percent of strikes that wear the pickaxe by one. 100: every strike.
    -- 20: one strike in five, so a pickaxe lasts five times as long.
    WearChance = 20,

    -- Percent of strikes on cracks and weak points that find nothing at all
    -- (they still wear the pickaxe). Veins always give. 0: every strike finds ore.
    EmptySwingChance = 10,

    -- How close a player must stand to a rock to swing at it, in metres.
    Reach = 2.5,

    -- A rock's life. Every strike takes its mark's cost from it (Config.Face
    -- below: a crack 1, a vein 2, a weak point 3). At zero the rock is worked
    -- out and rests for RestMinutes, then shows a new face.
    SwingsPerRock = 50,
    RestMinutes = 4,

    -- Who may mine. Empty means everyone. Fill it with job names, e.g.
    -- { "miner" }, to keep mining for those jobs only.
    Jobs = {},

    -- Extra ore for players holding one of these jobs: 1.25 is a quarter more.
    -- Leave empty for no bonus.
    JobBonus = {
        miner = 1.25,
    },

    -- The license bonus. A player who carries this item has LicenceChance
    -- percent on every strike that digs ore to get LicenceAmount more of that
    -- ore, on top of the job bonus. The item must exist in your items table;
    -- without it there is no bonus. LicenceItem = "" turns it off.
    LicenceItem = "miners_license",
    LicenceChance = 25,
    LicenceAmount = 1,

    -- Keys. These are RedM control hashes. One click starts working the rock,
    -- another stops. The mark is chosen with the mouse wheel, the arrow keys
    -- or the d-pad (ChooseKeys).
    SwingKey = `INPUT_ATTACK`,
    PutAwayKey = `INPUT_RELOAD`,
    ChooseKeys = {
        previous = { `INPUT_PREV_WEAPON`, `INPUT_FRONTEND_LEFT` },
        next     = { `INPUT_NEXT_WEAPON`, `INPUT_FRONTEND_RIGHT` },
    },
}

-- ============================================================================
--  The mining journal
-- ============================================================================
--  A player who carries the journal has every rock they dig marked in it, with
--  the ores that came out. Using it shows the marks on a map, and which rocks
--  hold the ore they need. Sell it where you like: this script gives nobody one.
Config.Journal = {
    Enabled = true,

    -- The journal item.
    Item = "mining_journal",

    -- What the character does while reading: a game scenario, or "" for nothing.
    Scenario = "WORLD_HUMAN_WRITE_NOTEBOOK",
}

-- ============================================================================
--  Finds
-- ============================================================================
-- Things a strike may turn up beside its ore. Every strike that digs
-- something rolls each line below once and gives the rarest one that comes
-- up (never more than one find a strike).
--   item     the item given
--   chance   percent chance per strike (0.5 is one strike in 200)
--   min,max  how many: a random number between the two
--   minTier  the weakest pickaxe tier that can find it (1 = any)
--   gem      true for a gem: its find flashes on the rock and plays GemSound
Config.Finds = {
    Enabled = true,

    -- The sound of a gem coming out: poggy_skillcheck's "great" chime.
    GemSound = true,

    Items = {
        { item = "rock",           chance = 25,  min = 1, max = 2, minTier = 1 },
        { item = "salt",           chance = 8,   min = 1, max = 2, minTier = 1 },
        { item = "sulfur",         chance = 6,   min = 1, max = 2, minTier = 1 },
        { item = "leadore",        chance = 5,   min = 1, max = 2, minTier = 2 },
        { item = "nitrite",        chance = 3,   min = 1, max = 1, minTier = 2 },
        { item = "ruby_uncut",     chance = 1.2, min = 1, max = 1, minTier = 2, gem = true },
        { item = "sapphire_uncut", chance = 1.0, min = 1, max = 1, minTier = 3, gem = true },
        { item = "emerald_uncut",  chance = 1.0, min = 1, max = 1, minTier = 3, gem = true },
        { item = "diamond_uncut",  chance = 0.4, min = 1, max = 1, minTier = 4, gem = true },
    },
}

-- ============================================================================
--  Skill checks
-- ============================================================================
--  While a player works a rock, now and then a skill check comes up
--  (poggy_skillcheck). Hitting the zone wins a bonus on the next strike; the
--  gold "great" part wins more. Each pickaxe sets how hard its checks are
--  (Config.Pickaxes: check). Missing costs nothing but the bonus. Without
--  poggy_skillcheck on the server there are simply no checks.
Config.SkillCheck = {
    Enabled = true,

    -- Percent of strikes that bring a check, and the fewest strikes between two.
    Chance = 35,
    MinStrikesBetween = 2,

    -- Ore multiplier on the next strike for each result.
    Rewards = { great = 1.75, good = 1.35, miss = 1.0 },
}

-- ============================================================================
--  Sound
-- ============================================================================
--  The panel's own sounds: the pick hitting stone, cracking, falling rubble,
--  ore coming out. Skill checks have their own (poggy_skillcheck). Volume 0 to 1.
Config.Sound = {
    Enabled = true,
    Volume = 0.6,
    Voice = true,       -- an old miner explains the work when a player asks him (never by himself)
}

-- ============================================================================
--  The rock face
-- ============================================================================
--  At a rock, a panel shows its face with a few marks on it. The player picks
--  one and strikes it. The server lays the marks out and decides everything.
Config.Face = {
    -- false: plain mode. No face and no marks: the panel shows only the
    -- pickaxe and the rock, and a click strikes the rock.
    Enabled = true,

    -- Which side of the screen the panel sits on: "right" or "left".
    Side = "right",

    -- How many marks a layer of the face has. When they are all broken, the
    -- next layer shows new ones, until the rock's life runs out.
    MarksPerLayer = { 4, 7 },

    -- Percent of marks that are veins, and weak points. The rest are cracks.
    VeinChance = 30,
    WeakChance = 15,

    -- What each kind of mark does:
    --   cost     rock life one strike takes
    --   bonus    ore multiplier for a strike there
    --   hits     strikes before the mark breaks
    --   minTier  the weakest pickaxe that sees it (1 = every pickaxe)
    -- A vein always gives its own ore (if the pickaxe can dig it); cracks
    -- and weak points give any ore the pickaxe can dig, by the mine's weights.
    -- Keep the bonuses close: a mark that is always best turns choosing into
    -- a chore.
    Marks = {
        crack = { cost = 1, bonus = 1.0,  hits = 2, minTier = 1 },
        vein  = { cost = 2, bonus = 1.25, hits = 2, minTier = 1 },
        weak  = { cost = 3, bonus = 1.5,  hits = 1, minTier = 2 },
    },
}

-- ============================================================================
--  Animation
-- ============================================================================
Config.Animation = {
    -- "anim":     the Swing clips below repeat while the rock is worked, a
    --             strike landing on every swing. The pickaxe is carried on the
    --             shoulder (Carry) while it is out.
    -- "scenario": the game's own wall-mining scenario loops while working, a
    --             strike landing every few seconds; a click starts and stops
    --             it. Used by itself if a swing clip will not play.
    Mode = "anim",
    Scenario = "WORLD_HUMAN_PICKAXE_WALL",

    -- How the pickaxe is held while it is out: upper body only, so the
    -- player walks and runs as normal. Flags is the game's animation flag:
    -- 31 loops on the upper body and leaves the legs free. Carry = false
    -- carries the pickaxe with no clip at all.
    Carry = { Dict = "amb_wander@code_human_pickaxe_wander@male_d@base", Clip = "base", Flags = 31 },

    -- One swing is two clips that follow each other: Raise lifts the pickaxe
    -- from where the last blow left it, Strike brings it down. They repeat
    -- while the rock is worked.
    Swing = {
        Dict = "amb_work@world_human_pickaxe_new@working@male_a@trans",
        Raise = "after_swing_trans_pre_swing",
        Strike = "pre_swing_trans_after_swing",
    },

    -- When in the Strike clip the pickaxe hits, as a fraction of it (0.5 is
    -- halfway). The face cracks at that moment.
    ImpactAt = 0.7,

    -- Where the tier's pickaxe sits in the right hand. The game's clips are
    -- made for a pickaxe on this bone at 0, 0, 0; change it only for a
    -- pickaxe model of your own.
    Bone = "PH_R_Hand",
    Offset = vector3(0.0, 0.0, 0.0),
    Rotation = vector3(0.0, 0.0, 0.0),
}

-- ============================================================================
--  Forges
-- ============================================================================
Config.Forge = {
    -- How close a player must be to a forge to use it, in metres.
    Radius = 2.0,

    -- Off: the script puts no forge, anvil or anything beside it down. The forges
    -- below still work, with only the prompt. (A forge already in the world,
    -- prop = "", keeps the anvil you gave it.)
    Props = true,

    -- Each player has their own storage at each forge, so nobody can take
    -- another player's ore. Off: everyone at a forge shares one storage.
    PrivateStorage = true,

    -- How many things one store holds, everything in it counted together: 200
    -- ore and 50 coal is 250. RSG and QBR also stop at MaxWeight, in grams.
    HoldsItems = 5000,
    MaxWeight = 2000000,

    -- On: every forge model in the world (p_forge01x, at blacksmiths) works as
    -- a forge too, not only the forges listed below. A player could then smelt
    -- at any blacksmith in the map.
    AnyWorldForge = false,
    WorldForgeModels = { "p_forge01x" },

    -- Smelting carries on while the player is away. When an order is done the
    -- bars or tools wait in the forge's storage.
    -- The most orders one player may have in the fire at one forge at once. An
    -- order is any number of batches of one recipe.
    MaxOrders = 3,

    -- Items shown on the "Fuel" shelf of a store. Every other item a recipe
    -- uses sits under ore, bars or tools by what it is.
    Fuel = { "coal", "wood" },

    -- The bellows on the forge screen. Each pump heats the fire, which cools
    -- on its own; while it is above HotAbove the running order smelts faster,
    -- up to MaxSpeed times at white heat. Only while the player stands at the
    -- forge with the screen open: away, orders run at their normal speed.
    Bellows = {
        Enabled = true,
        PerPump = 0.12,         -- heat one pump adds (0 to 1)
        CoolPerSecond = 0.04,   -- heat lost each second
        HoldSeconds = 1.0,      -- seconds after a pump before the fire starts to cool
        HotAbove = 0.5,         -- no extra speed below this heat
        MaxSpeed = 2.0,         -- how many times faster at white heat
        MinPumpMs = 350,        -- the fastest an arm can pump, in milliseconds
    },

    -- Who may forge tools (recipes marked licence = true in recipes.lua).
    -- Both empty means everyone. Jobs: any of these jobs. Item: holding this
    -- item, e.g. "blacksmith_licence". A player needs only one of the two.
    LicenceJobs = {},
    LicenceItem = "",
}

-- ============================================================================
--  The workshop at each forge
-- ============================================================================
--  Beside each forge the script places an anvil and, around it, the rest of a
--  blacksmith's corner. Every position is from the forge, turned with it:
--  x to the forge's right, y in front of it, z up, in metres; heading is
--  added to the forge's own. A forge with workshop = false (in Config.Forges)
--  gets none, and repairs happen standing at the forge.
Config.Workshop = {
    Enabled = true,

    Anvil = { prop = "p_anvil01x", offset = vector3(1.8, 0.9, 0.0), heading = 90.0 },

    -- Anything else to place: bellows, a coal pile, and so on. Remove a line
    -- to leave it out.
    Extras = {
        { prop = "p_bellows01x",  offset = vector3(-1.1, 0.3, 0.0), heading = 0.0 },
        { prop = "p_coalpile01x", offset = vector3(-1.6, 1.0, 0.0), heading = 0.0 },
    },

    -- Where the player stands to hammer, from the anvil (in the anvil's own
    -- turn: y is in front of it). They face the anvil.
    AnvilStand = vector3(0.0, -0.85, 0.0),

    -- Where the player stands to shovel coal into the forge, from the forge.
    -- They face the forge.
    CoalStand = vector3(0.0, 1.1, 0.0),
}

-- ============================================================================
--  Repairing at the anvil
-- ============================================================================
--  After paying at the forge, the player hammers the dents out of the pickaxe
--  head. It cools as they work; cold metal takes no blows, so they reheat it
--  at the coals. Skill checks knock out an extra dent each.
Config.Repair = {
    -- Off: paying repairs the pickaxe at once, with no anvil.
    Minigame = true,

    -- Dents on the head: the first number for a pickaxe barely worn, the
    -- second for one nearly broken.
    Dents = { 3, 10 },

    -- Seconds one hammer blow takes.
    BlowTime = 1.4,

    -- Seconds from fresh out of the fire to too cold to work.
    CoolTime = 12,

    -- Seconds shovelling coal to heat it again.
    ReheatTime = 4,

    -- Above this much heat (0 to 1) every blow knocks out a dent. Below it the
    -- metal is only warm: a blow does it WarmChance percent of the time.
    HotAbove = 0.6,
    WarmChance = 50,

    -- On: when the metal goes cold the character walks to the coals by
    -- themselves, reheats it and carries on hammering. The reheat key still
    -- does it sooner, for surer blows. Off: the player must reheat by hand.
    AutoReheat = true,

    -- The key held to reheat.
    ReheatKey = `INPUT_RELOAD`,

    -- The game's animations: hammering at the anvil and shovelling coal.
    Animation = {
        Hammer = "WORLD_HUMAN_HAMMER_TABLE",
        Reheat = "WORLD_HUMAN_COAL_SHOVEL",
    },

    -- Enough great hits in one repair temper the pickaxe: Bonus percent more
    -- durability for good. Once per pickaxe.
    Temper = {
        Enabled = true,
        Greats = 3,
        Bonus = 10,
    },
}

-- The forges. Stand where you want one and use "my position" in /poggy.
--   label   the name shown on the prompt and the blip
--   coords  where it is
--   heading which way the forge model faces
--   prop    a model to place there, or "" to use a forge already in the world
--   blip    show it on the map
--   store   only after moving a forge: the name of its old store, so players
--           keep what is in it. The name is forge_x_y_z of the old place, each
--           rounded to the nearest whole number: "forge_-862_-1399_43".
--   extras  what stands beside this forge, in place of Config.Workshop.Extras
--   workshop  false: no anvil and the rest beside it (Config.Workshop)
--   anvil   where this forge's anvil stands, from the forge (x right, y in
--           front, z up), instead of the place in Config.Workshop. Also gives
--           an anvil to a forge already in the world (prop = "").
Config.Forges = {
    { label = "Annesburg Forge", coords = vector3(2876.0500, 1352.8601, 61.1385), heading = 118.2687, prop = "p_forge01x", blip = true },
    { label = "Annesburg Mine Forge", coords = vector3(2783.2175, 1336.6685, 70.2127), heading = 11.5528, prop = "p_forge01x", blip = true },
    { label = "Saint Denis Forge", coords = vector3(2910.9243, -1200.0802, 43.1139), heading = 5.0117, prop = "p_forge01x", blip = true },
    { label = "Rhodes Forge", coords = vector3(1391.6837, -1323.8120, 76.7570), heading = 141.0762, prop = "p_forge01x", blip = true },
    { label = "Valentine Forge", coords = vector3(-372.9738, 798.9230, 115.0943), heading = 93.6159, prop = "", blip = true, anvil = vector3(-1.8, 1.2, 0.0) }, -- the blacksmith's own forge, already in the world
    { label = "Blackwater Forge", coords = vector3(-861.7297, -1398.7141, 42.6518), heading = 50.0795, prop = "p_forge01x", blip = true },
    { label = "Colter Forge", coords = vector3(-1356.7927, 2430.2168, 306.8802), heading = 153.5284, prop = "p_forge01x", blip = true },
    { label = "Wapiti Forge", coords = vector3(488.3573, 2222.7336, 246.0919), heading = 74.0398, prop = "p_forge01x", blip = true },
    { label = "Emerald Ranch Forge", coords = vector3(1433.0540, 260.9690, 89.6225), heading = 107.2510, prop = "p_forge01x", blip = true },
}

-- ============================================================================
--  Mining supply counter
-- ============================================================================
-- Where a starting pickaxe can be bought. Turn it off if Poggy Markets or
-- another store already sells pickaxes on your server.
Config.Shop = {
    Enabled = true,
    -- "cash" or "gold" (and "bank" when Poggy Banking runs).
    Currency = "cash",
    Items = {
        { item = "pickaxe", price = 5.0 },
    },
}

Config.Shops = {
    { label = "Mining Supplies", coords = vector3(2849.19, 1353.25, 64.77), blip = true },
}

-- ============================================================================
--  Map blips
-- ============================================================================
-- Blip sprites, as a hash or a `blip_...` name. Each mine, forge and counter
-- has its own on/off switch.
Config.Blips = {
    Mine = 1480984695,
    Forge = `blip_shop_blacksmith`,
    Shop = `blip_shop_store`,
}
