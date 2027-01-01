-- ============================================================================
--  poggy_needs · settings
--  ---------------------------------------------------------------------------
--  Hunger, thirst, warmth, cleanliness and calm, drawn as one lettered ring
--  round the minimap with health and stamina.
--
--  `restart poggy_needs` picks up any change here (and in goods.lua) live:
--  nobody's values are lost.
-- ============================================================================

Config = Config or {}

-- Language of translations.lua.
Config.Language = "en"

-- Extra lines in the F8 console and the server console while testing.
Config.Debug = false

-- ── timing ──────────────────────────────────────────────────────────────────

-- Seconds between two needs ticks: hunger and thirst fall, stress moves,
-- warmth and cleanliness are read. Every Metabolism number below is "per
-- tick". Health and stamina on the ring are read every frame regardless.
Config.Refresh = 20

-- Seconds after a character is chosen before the ring appears and needs start
-- to fall (the loading screen comes and goes more than once on the way in).
Config.WaitBeforeLoad = 10

-- Seconds between two database saves of a player who changed. Everyone is also
-- saved when they leave and when the script stops.
Config.SaveEvery = 60

-- Seconds between two reports from a player's game to the server. Small is
-- safer for a restart, big is less traffic. 10 is plenty.
Config.SyncEvery = 10

-- ── a new character ────────────────────────────────────────────────────────

-- What a character starts with when there is nothing saved and nothing to bring
-- over (ImportFromSS below). 0 to 100 (stress: 0 is calm).
Config.Initial = {
    Thirsty = 100,
    Hungry  = 100,
    Stress  = 0,
    Clean   = 100,
    -- Reputation, 0 to 1000 (500 is neutral).
    Reputation = 500,
}

-- For servers that ran SS-Metabolism before: on a character's first load, take
-- their hunger, thirst, stress and reputation from its table (ss_metabolism)
-- when there is one. It is only read, never written. false starts everyone from
-- Config.Initial.
Config.ImportFromSS = true

-- ── commands ───────────────────────────────────────────────────────────────

Config.Commands = {
    -- Opens the small settings screen: the look of the ring, its size and place.
    -- Also takes words: /needs look colours, /needs size 110, /needs move 10 -4,
    -- /needs map big, /needs reset.
    Settings = "needs",
    -- Other names for the same screen.
    SettingsAliases = { "sethud" },
    -- Shows or hides the ring.
    Toggle = "shud",
}

-- ── the ring ───────────────────────────────────────────────────────────────

Config.Hud = {
    -- Show HEALTH and STAMINA on the ring (the outer value and the core) and
    -- hide the game's own health and stamina icons so they do not show twice.
    UseHealthStamina = true,
    HideNativeCores  = true,
    -- The horse's health and stamina as two small horseshoes outside the ring
    -- while riding (and HorseLingerSeconds after getting off), in place of the
    -- game's own horse icons.
    HorseOnRing        = true,
    HorseLingerSeconds = 6,
    -- The horse's level on its two horseshoes: a white mark shows how far this
    -- horse's health and stamina reach, and a horse of the highest level (4) has
    -- the whole length. Only for stables that raise the game's own bonding level
    -- as a horse is trained; with others every horse would look untrained.
    -- HorseLevelStep: how much shorter for each level missing, in percent.
    HorseLevel         = false,
    HorseLevelStep     = 15,
    -- Your voice range (pma-voice) as a small band on top of the ring that turns
    -- green while you speak. VoiceModes: how many ranges pma-voice has (3 by
    -- default: whisper, normal, shouting). pma-voice's own mic display can then
    -- be turned off with  setr voice_enableUi 0  in server.cfg.
    VoiceOnRing   = true,
    VoiceResource = "pma-voice",
    VoiceModes    = 3,

    -- How the ring looks for a player who never chose. Three switches, any mix:
    --   LookWords    each part's name written on it
    --   LookColours  each part in its own colour (off: the theme's own colours)
    --   LookCircles  each part's small picture always beside it
    --                (off: a picture shows only while that part is low)
    -- Players change them with /needs.
    LookWords   = true,
    LookColours = true,
    LookCircles = true,
    -- The rest of /needs for a player who never chose (they can change it, and
    -- Reset brings these back). Thick and Sat in percent, CircleDistance in steps,
    -- Hide: parts left off the ring. The other thicknesses are each in percent of
    -- its usual one: CoreThick (the core line of HEALTH and STAMINA), GoldThick
    -- (the gold line that runs down), HorseThick, HorseCoreThick, VoiceThick.
    -- X and Y: how far right and down it starts, in pixels (Left / right, Up / down).
    Defaults = { Thick = 140, Sat = 80, CircleSize = 160, CircleDistance = 4, Hide = { "calm" },
        CoreThick = 275, GoldThick = 275, HorseThick = 100, HorseCoreThick = 250, VoiceThick = 100, X = 0, Y = -2 },
    -- true: every player sees the look above and cannot change it.
    LockLook = false,

    -- Size and place for everyone, on top of which each player nudges their own
    -- with /needs. 1.0 is the size that hugs the minimap; offsets are pixels on a
    -- 1080-high screen (they grow with the screen), + is right and down.
    Scale   = 1.0,
    OffsetX = 0,
    OffsetY = 0,

    -- The minimap, measured on a 1920 x 1080 screen: its radius, normal and
    -- expanded, and where its centre is at the normal size. It grows from its
    -- bottom-left, so the centre moves this many pixels right and up for each
    -- pixel of radius. These match the game; change them only if the ring does
    -- not sit on the map's edge for everyone.
    Map = {
        Normal   = 106,
        Big      = 146,
        CenterX  = 171,
        CenterY  = 931,
        Grow     = 1.075,
        -- Minimap types the game reports: 0 off, 1 normal, 2 expanded, 3 compass.
        -- The ring is hidden for the types listed here.
        HideOnTypes = { 0 },
        -- The compass (type 3) sits where the map does; this is its radius.
        Compass  = 106,
    },

    -- On a screen wider than 16:9 (21:9, 32:9), keep the ring inside the middle
    -- 16:9 part of the screen. Leave false unless your minimap sits there.
    UltrawideClamp = false,

    -- Parts of the screen the ring and its pictures keep away from, as
    -- fractions of the screen: { x1, y1, x2, y2 } (0,0 top left). Example, a
    -- badge above the minimap: { 0.047, 0.0, 0.134, 0.658 }.
    KeepClear = {},

    -- A part is "low" below this (out of 100) and "urgent" below the second.
    -- Low: its picture appears beside the ring and swells now and then. Urgent:
    -- it swells more and gets a red rim.
    Low    = 50,
    Urgent = 25,
}

-- ── what falls, and how fast ──────────────────────────────────────────────

-- Per tick, by what the character is doing. Thirsty and Hungry are taken
-- away; Stress is added (negative calms). The first that applies wins, in
-- this order: Combat, InBoat, InWagon, OnMount, Running, Walking, then Sleeping
-- and Resting (Config.Rest below), Idle.
Config.Metabolism = {
    ["Idle"]    = { Thirsty = 0.055, Hungry = 0.05, Stress = -1 },
    ["Walking"] = { Thirsty = 0.165, Hungry = 0.15, Stress = 0 },
    ["Running"] = { Thirsty = 0.33,  Hungry = 0.3,  Stress = 0 },
    ["Combat"]  = { Thirsty = 0.6,   Hungry = 0.6,  Stress = 3 },
    ["InBoat"]  = { Thirsty = 0.22,  Hungry = 0.2,  Stress = -3 },
    ["InWagon"] = { Thirsty = 0.11,  Hungry = 0.1,  Stress = -2 },
    ["OnMount"] = { Thirsty = 0.11,  Hungry = 0.1,  Stress = -1 },
}

-- The same numbers while lying or sitting at one of the game's own beds, chairs
-- or benches (its "scenarios").
Config.Rest = {
    ["Resting"]  = { Thirsty = 0.055, Hungry = 0.05, Stress = -3 },
    ["Sleeping"] = { Thirsty = 0.03,  Hungry = 0.03, Stress = -6 },
}

-- Stress makes hunger and thirst fall faster: at full stress they fall this much
-- faster (0.2 = a fifth faster), at half stress half of that.
Config.DecreaseByStress = 0.2

-- Kill the character when hunger or thirst reaches 0.
Config.KillWhenZero = false

-- At or below this, hunger and thirst start to hurt (see MetabolismStats).
Config.MetabolismMin = 0

-- Per tick while hunger or thirst is at or below MetabolismMin: health and
-- stamina taken away, stress added.
Config.MetabolismStats = {
    ["THIRSTY"] = { Health = 30, Stamina = 10, Stress = 5 },
    ["HUNGRY"]  = { Health = 25, Stamina = 5,  Stress = 5 },
}

-- With KillWhenZero off, hunger and thirst never take health below this.
Config.HealthFloor = 1

-- ── warmth ─────────────────────────────────────────────────────────────────

-- Cold and heat at all. false: the weather and clothing never matter, and the
-- snowflake / sun picture never shows. Off to begin with: try it on a test
-- character in the clothes your players wear before switching it on.
Config.TemperatureEnabled = false

-- The safe range, in degrees Celsius, of the weather where the character stands
-- plus what they wear. Below the first is cold, above the second is hot.
Config.Temperature = { 3, 35 }

-- Degrees each piece of clothing adds while worn, and what happens per tick
-- outside the safe range (MIN = too cold, MAX = too hot): Thirsty and Hungry
-- taken away, Stress added.
Config.TemperatureSettings = {
    ["HAT"]    = 1,
    ["SHIRT"]  = 2,
    ["PANTS"]  = 3,
    ["BOOTS"]  = 2,
    ["COAT"]   = 5,
    ["GLOVES"] = 2,
    ["VEST"]   = 2,
    ["PONCHO"] = 5,
    ["MIN"] = { Thirsty = 0,    Hungry = 0.5, Stress = 0.2 },
    ["MAX"] = { Thirsty = 0.15, Hungry = 0,   Stress = 0.2 },
}

-- Warmth has no part on the ring. While a character is too cold or too hot a
-- snowflake or a sun appears just outside the ring and swells; it turns urgent
-- (red rim) this many degrees past the safe range.
Config.WarmthSpan = 10

-- ── cleanliness ────────────────────────────────────────────────────────────

Config.Clean = {
    -- Read the game's own dirt on the character (mud, blood): the CLEAN part is
    -- never cleaner than the character looks.
    UseGameDirt = true,
    -- Taken away each tick anyway: people need a wash now and then.
    DrainPerTick = 0.15,
    -- Given back each tick while standing in water up to the waist or more.
    WaterPerTick = 8,
    -- Events other scripts send when a character washes, and how clean that
    -- makes them (0 to 100). jr-wash is a soap and washcloth script; add the
    -- event of any other. It does nothing on a server without it.
    WashEvents = {
        ["jr-wash:client:wash"] = 100,
    },
}

-- ── stress ─────────────────────────────────────────────────────────────────

-- What raises stress besides hunger, thirst and fighting: Stress is added each
-- time, at most once in Every seconds. 0 switches one off.
Config.StressFrom = {
    Enabled = true,
    -- Shots traded with people (never hunting or target practice).
    Gunfight  = { Stress = 4, Every = 6 },
    -- A wound that takes at least MinHealth % of full health at once.
    Injury    = { Stress = 8, Every = 10, MinHealth = 5 },
    -- The horse last ridden dies.
    HorseLoss = { Stress = 30, Every = 60 },
}

-- How stress shows in the body. Weary: a worn-out walk. WornOut: the limp of a
-- broken bone, and a stumble now and then (short, and it never hurts). Each ends
-- once stress is Recover below where it began. Walk is one of the game's walk
-- styles ("" for none). Not while drunk, or while mega_doctorjob has the
-- character hurt or ill: those walks come first.
Config.StressWalk = {
    Enabled = true,
    Weary   = { At = 65, Walk = "dehydrated_unarmed" },
    WornOut = { At = 85, Walk = "injured_general" },
    Recover = 10,
    -- Worn out: the chance of a stumble each second, in %, and the least
    -- seconds between two.
    StumbleRunning = 10,
    StumbleWalking = 1,
    StumbleEvery   = 25,
    -- How long the character is down, in milliseconds (a broken bone: 2000 to 5000).
    StumbleMs = { 700, 1400 },
}

-- Very stressed characters sometimes fall over what they run into.
Config.StressRagdoll = true
-- At or above this stress the falls can happen.
Config.StressRagdollAt = 80
-- Fall when running into something (a fence, a wall, a cart), this % of the time.
Config.RagDollObjects = true
Config.RagDollObjectsChance = 40
-- Fall when falling from a height.
Config.RagDollFalling = false

-- Stamina runs out faster under stress: at 50 stress, this % of the time it
-- runs out DecreaseFasterStamina1 times faster; at 80, StressChance2 % of the
-- time, DecreaseFasterStamina2 times faster. Decided once a tick.
Config.DecreaseFasterStamina1 = 1.5
Config.DecreaseFasterStamina2 = 2.0
Config.StressChance1 = 40
Config.StressChance2 = 60

-- ── drink ──────────────────────────────────────────────────────────────────

Config.Drunk = {
    -- Points of Alcohol (goods.lua) that make a character drunk.
    Threshold = 3,
    -- The most points a character can hold.
    Max = 8,
    -- Seconds for one point to wear off.
    SecondsPerPoint = 120,
    -- Screen effect while drunk (false for none).
    Effect = "PlayerDrunk01",
}

-- What a good's health and stamina numbers fill: the core (the inner circle,
-- 0 to 100) and the outer ring (as a share of the full ring). Both, as before.
Config.GoodHealth = { Core = true, Outer = true }

-- Food that does not agree with you: raw meat, too much cake. A good whose health
-- number is below 0 never takes health; it sits badly in the stomach instead. That
-- number is the points: a little says you feel bloated, a lot makes the character
-- queasy, which shows in the walk until it wears off. Spirits and smokes do not
-- turn the stomach: they only wear down the inner circle of health.
Config.Sick = {
    -- false: such goods take health away, as a wound would. The character cries out,
    -- and a doctor script may take it for a fall and give them a broken bone.
    Enabled = true,
    -- Queasy from this many points, and the most that count. A raw bird is 3 or 4.
    QueasyAt = 8,
    Max = 15,
    -- Seconds for one point to wear off (15 points at 6 seconds: a minute and a half).
    SecondsPerPoint = 6,
    -- The walk while queasy, one of the game's walk styles ("" for none).
    Walk = "dehydrated_unarmed",
}

-- Every gold core lasts this many times the seconds written in goods.lua
-- (OverPowerHealth, OverPowerStamina). 5: a 60 second gold core lasts 5 minutes.
-- 1: exactly the seconds in goods.lua.
Config.GoldCoreTimes = 5

-- Seconds a good's screen Effect plays.
Config.EffectSeconds = 60

-- ── how each kind of good is used ──────────────────────────────────────────

-- The animation and where the prop sits for each Mode in goods.lua. dict/anim
-- for men, fdict/fanim for women (left out: the same). bone is the hand the
-- prop is held in; pos and rot move it there. ms is how long one use takes.
-- verb is the prompt's word for the next use, and "message" / "last" name the
-- lines in translations.lua said after a use and after the last one.
Config.Modes = {
    -- Eaten with a spoon (the game's stew set): the dish in the left hand, the
    -- spoon in the right. Used for every good in the BOWL mode and every good
    -- held as one of Config.SpoonProps or Config.PlateProps. intro / base (the hold) / anim (a
    -- spoonful) / outro / discard; the f... names are the women's set.
    SPOON = {
        -- the game's stew set. Dish in the
        -- left hand, spoon in the right. intro takes it out and eats the first
        -- spoonful; base is the hold between bites; each bite is
        -- eat_finish_discard cut at 1.51 s, back to base. After the last bite:
        -- outro, base_empty (spoon resting in the empty dish), finish_discard.
        -- Thrown part-eaten: finish_discard straight away, never Config.Throw.
        -- swapIn / swapOut: the next clip comes in over the last one fast (10.0 = a
        -- tenth of a second) while the last one fades slowly (1.0 = a second). The
        -- same speed for both lets the arms drop for a moment in between.
        swapIn = 10.0, swapOut = 1.0,
        dict = "mech_inventory@eating@stew", intro = "intro", base = "base", introBite = true,
        anim = { "mech_inventory@eating@stew", "eat_finish_discard", 1511 },
        outro = "outro", empty = "base_empty", emptyMs = 1500, discard = "finish_discard",
        fdict = "mp_mech_inventory@eating@stew@female", fintro = "intro", fbase = "base",
        fanim = { "mp_mech_inventory@eating@stew@female", "eat_finish_discard", 1511 },
        foutro = "outro", fempty = "base_empty", fdiscard = "finish_discard",
        bone = "PH_L_Hand", pos = { 0.0, 0.0, 0.0 }, rot = { 0.0, 0.0, 0.0 },
        spoon = "p_tspoon01x", spoonBone = "PH_R_Hand", spoonPos = { 0.0, 0.0, 0.0 }, spoonRot = { 0.0, 0.0, 0.0 },
        verb = "prompt_eat", message = "youbowl", last = "youbowlfull",
        fallback = "BOWL",   -- played instead if the game will not play the stew set
    },
    EAT = {
        dict = "mech_inventory@eating@multi_bite@sphere_d8-2_sandwich", anim = "quick_right_hand",
        bone = "PH_R_Hand", pos = { 0.0, 0.0, 0.0 }, rot = { 0.0, 0.0, 0.0 }, ms = 3500,
        verb = "prompt_eat", message = "youeat", last = "youeat",
        -- held like this between uses (the game's own walk-and-hold pose)
        hold = { "amb_wander@code_human_drinking_wander@coffee@male_a@base", "base" }, fhold = { "amb_wander@code_human_drinking_wander@coffee@female_a@base", "base" },
    },
    DRINK = {
        dict = "mech_inventory@drinking@bottle_cylinder_d1-55_h18_neck_a8_b1-8@quick", anim = "use_quick_right_hand",
        bone = "PH_R_Hand", pos = { 0.0, 0.0, 0.0 }, rot = { 0.0, 0.0, 0.0 }, ms = 3500,
        verb = "prompt_drink", message = "youdrink", last = "youdrinkfull",
        -- held like this between uses (the game's own walk-and-hold pose)
        hold = { "amb_wander@code_human_drinking_wander@beer_bottle@generic@male_a@base", "base" }, fhold = { "amb_wander@code_human_drinking_wander@beer_bottle@generic@female_a@base", "base" },
    },
    BOTTLE = {
        dict = "amb_rest_drunk@world_human_drinking@male_a@idle_a", anim = "idle_a",
        fdict = "amb_rest_drunk@world_human_drinking@female_a@idle_a", fanim = "idle_a",
        bone = "SKEL_R_Finger12", pos = { 0.02, 0.028, 0.001 }, rot = { 15.0, 175.0, 0.0 }, ms = 5000,
        verb = "prompt_drink", message = "youdrink", last = "youdrinkfull",
        -- held like this between uses (the game's own walk-and-hold pose)
        hold = { "amb_wander@code_human_drinking_wander@whisky_bottle@generic@male_a@base", "base" }, fhold = { "amb_wander@code_human_drinking_wander@whisky_bottle@generic@female_a@base", "base" },
    },
    BOWL = {
        dict = "mech_inventory@eating@canned_food@cylinder@d8-2_h10-5", anim = "left_hand",
        bone = "PH_L_Hand", pos = { 0.0, 0.0, 0.0 }, rot = { 0.0, 0.0, 0.0 }, ms = 4000,
        verb = "prompt_eat", message = "youbowl", last = "youbowlfull",
        -- held like this between uses (the game's own walk-and-hold pose)
        hold = { "amb_wander@code_human_bowl_wander@male_a@base", "base" }, fhold = { "amb_wander@code_human_bowl_wander@male_a@base", "base" },
    },
    -- Smoking uses the game's own set: light up, hold, a puff each press (one of
    -- three), put it out. CIGAR is the same for the goods in Config.CigarGoods.
    -- Licked, not bitten: an ice cream cone is lifted to the mouth like a drink.
    -- Used for every good held as one of Config.LickProps.
    LICK = {
        -- the game's champagne set: raise it to the mouth, hold it
        -- between licks, then the discard. pos: the hand is round the middle of the cone,
        -- not the scoop (metres; the third number slides the cone up or down in the hand).
        dict = "mech_inventory@drinking@champagne", base = "base", anim = "action", outro = "discard", outroMs = 4000,
        bone = "PH_R_Hand", pos = { 0.0, 0.0, 0.06 }, rot = { 0.0, 0.0, 0.0 },
        verb = "prompt_eat", message = "youeat", last = "youeat",
        fallback = "EAT",
    },
    -- Coffee and tea: the game's own coffee set. base holds the cup up in front of
    -- you (walking too), anim is a drink, outro puts the cup away in a pocket (it is
    -- gone when that ends). Used for the goods in Config.MugGoods.
    MUG = {
        dict = "mp_mech_inventory@drinking@coffee@male", base = "base", anim = "action", outro = "discard", outroMs = 4000,
        fdict = "mp_mech_inventory@drinking@coffee@female", fbase = "base", fanim = "action", foutro = "discard",
        chain = true, swapIn = 10.0, swapOut = 1.0,
        bone = "PH_R_Hand", pos = { 0.0, 0.0, 0.0 }, rot = { 0.0, 0.0, 0.0 },
        verb = "prompt_drink", message = "youdrink", last = "youcupfull",
        fallback = "DRINK",
    },
    SMOKE = {
        intro = { "mp_mech_inventory@smoking@cigarette@mp_male@intro", "intro" },
        base = { "mp_mech_inventory@smoking@cigarette@mp_male@base", "base" },
        anim = { "mp_mech_inventory@smoking@cigarette@mp_male@action", { "action_1", "action_2", "action_3" } },
        outro = { "mp_mech_inventory@smoking@cigarette@mp_male@outro", "outro" },
        discard = { "mp_mech_inventory@smoking@cigarette@mp_male@outro", "outro" },
        fintro = { "mp_mech_inventory@smoking@cigarette@mp_female@intro", "intro" },
        fbase = { "mp_mech_inventory@smoking@cigarette@mp_female@base", "base" },
        fanim = { "mp_mech_inventory@smoking@cigarette@mp_female@action", { "action_1", "action_2", "action_3" } },
        foutro = { "mp_mech_inventory@smoking@cigarette@mp_female@outro", "outro" },
        fdiscard = { "mp_mech_inventory@smoking@cigarette@mp_female@outro", "outro" },
        bone = "SKEL_R_Finger12", pos = { 0.0, -0.01, 0.0 }, rot = { 0.0, 0.0, 0.0 },
        verb = "smoke", message = "yousmoke", last = "yousmoke",
    },
    CIGAR = {
        intro = { "mp_mech_inventory@smoking@cigar@mp_male@intro", "intro" },
        base = { "mp_mech_inventory@smoking@cigar@mp_male@base", "base" },
        anim = { "mp_mech_inventory@smoking@cigar@mp_male@action", { "action_1", "action_2", "action_3" } },
        outro = { "mp_mech_inventory@smoking@cigar@mp_male@outro", "outro" },
        discard = { "mp_mech_inventory@smoking@cigar@mp_male@outro", "outro" },
        fintro = { "mp_mech_inventory@smoking@cigar@mp_female@intro", "intro" },
        fbase = { "mp_mech_inventory@smoking@cigar@mp_female@base", "base" },
        fanim = { "mp_mech_inventory@smoking@cigar@mp_female@action", { "action_1", "action_2", "action_3" } },
        foutro = { "mp_mech_inventory@smoking@cigar@mp_female@outro", "outro" },
        fdiscard = { "mp_mech_inventory@smoking@cigar@mp_female@outro", "outro" },
        bone = "SKEL_R_Finger12", pos = { 0.0, -0.01, 0.0 }, rot = { 0.0, 0.0, 0.0 },
        verb = "smoke", message = "yousmoke", last = "yousmoke",
    },
    SYRINGE = {
        dict = "mech_inventory@item@stimulants@inject@quick", anim = "quick_stimulant_inject_rhand",
        bone = "PH_R_Hand", pos = { 0.0, 0.0, 0.0 }, rot = { 0.0, 0.0, 0.0 }, ms = 2500,
        verb = "prompt_inject", message = "yousyringe", last = "yousyringe",
    },
    BANDAGE = {
        dict = "mech_inventory@clothing@bandana", anim = "neck_2_face_rh",
        bone = "PH_R_Hand", pos = { 0.0, 0.0, 0.0 }, rot = { 0.0, 0.0, 0.0 }, ms = 3000,
        verb = "prompt_bandage", message = "youbandage", last = "youbandage",
    },
}

-- Keys for the prompts while a good with several uses is in the hand.
Config.Keys = {
    Use   = `INPUT_CONTEXT_X`,     -- take the next bite, sip or puff
    Throw = `INPUT_CONTEXT_B`,     -- throw the rest away
}

-- Seconds a good with uses left stays in the hand before it is put away (the
-- rest is lost, as if thrown).
-- Eat with a spoon from bowls, pots, skillets, tins, jars and plates (false: as before).
Config.SpoonEating = true
-- Our props eaten with a spoon (poggy_needs_props, bowls folder).
Config.SpoonProps = {
    "p_poggy_need_cn2_ration_tin", "p_poggy_need_cn2_fruit_tin", "p_poggy_need_cn2_bean_can", "p_poggy_need_cn2_salmon_tin", "p_poggy_need_cn2_jelly_jar", "p_poggy_need_cn2_peach_jar",
    "p_poggy_need_pl2_hash_skillet", "p_poggy_need_pl2_breakfast_skillet",
    -- the stew and soup dishes
    "p_poggy_need_s2_gumbo", "p_poggy_need_s2_chili", "p_poggy_need_s2_bread_bowl", "p_poggy_need_s2_bean_pot", "p_poggy_need_s2_tin_pan", "p_poggy_need_s2_enamel_stew", "p_poggy_need_s2_egg_plate", "p_poggy_need_s2_crock_bowl", "p_poggy_need_s2_potato_dish", "p_poggy_need_s2_soup_cup",
    "p_poggy_need_wood_stew_bowl", "p_poggy_need_china_soup_bowl", "p_poggy_need_soup_crock", "p_poggy_need_skillet_meal",
    "p_poggy_need_iron_pot", "p_poggy_need_tin_can", "p_poggy_need_preserve_jar",
    "p_poggy_need_plate_steak", "p_poggy_need_plate_breakfast", "p_poggy_need_plate_fish",
}
-- Plates and other dishes eaten with the spoon too. true, or how many metres higher
-- the dish is held, for a model whose middle would sit in the palm. false: bitten.
Config.PlateProps = {
    p_poggy_need_pl2_surf_turf = true,
    p_poggy_need_pl2_meatloaf = true,
    p_poggy_need_pl2_pork_belly = true,
    p_poggy_need_pl2_roast_lamb = true,
    p_poggy_need_pl2_pork_apples = true,
    p_poggy_need_pasta_plate = true,
    p_poggy_need_lasagna = true,
    p_poggy_need_bk2_cobbler = 0.018,
    p_poggy_need_kitten_cup = 0.064,
}
-- Throwing what is in your hand: it lands Distance metres ahead and stays on
-- the ground (everyone sees it) for Seconds. Enabled = false: it just vanishes.
-- Bowls and other dishes eaten with a spoon are not thrown: see SPOON above.
Config.Throw = { Enabled = true, Distance = 3.5, Seconds = 120,
    -- the throw (the game's underarm toss of a skinned carcass);
    -- the good leaves the hand ReleaseMs in; Flag 0 = whole body, 48 = upper body only
    Anim = { "mech_skin@cat@throw_body", "throw_handheld" }, ReleaseMs = 1100, Flag = 0 }
-- Fetch every prop quietly after login, one at a time, so the first bite never waits
-- for a download. false: each prop is fetched the first time it is used.
Config.PreloadProps = true
-- Our props licked like a drink rather than bitten.
Config.LickProps = { "p_poggy_need_icecream_cone", "p_poggy_need_cd2_cone_drip", "p_poggy_need_cd2_cone_triple" }

-- Held and drunk like a cup of coffee (Config.Modes.MUG).
Config.MugGoods = {
    consumable_coffee = true, consumable_chocolatecoffee = true, consumable_coffee_chocolate = true, army_tinned_coffee = true,
    iced_green_tea = true, consumable_iced_tea_sugar = true, consumable_iced_tea_lemon = true, consumable_iced_tea_peach = true,
}
-- How many sips a cup lasts (more if the good's own Times is higher). What it gives
-- is spread over them, the same in total.
Config.MugSips = 4
-- Taller than a mug: held this many metres lower, so the rim still meets the mouth.
Config.MugLower = { p_poggy_need_dk2_iced_glass = 0.06, p_poggy_need_tea_jar = 0.05 }

-- Smoking: you take at least MinPuffs puffs before the boost lands (nothing
-- from the first ones), then every puff after eases stress a little. Puffs: how
-- many a cigarette or joint lasts; CigarPuffs: a cigar or blunt. A good may set
-- its own Puffs in goods.lua.
Config.Smoke = { MinPuffs = 3, Puffs = 6, CigarPuffs = 10 }
-- Smoked with the cigar animations instead of the cigarette ones.
Config.CigarGoods = { cigar = true, wildflower_cigar = true, honey_blunt = true }

Config.HoldSeconds = 180

-- ── horses ─────────────────────────────────────────────────────────────────

-- Horses do not get hungry or thirsty. Scripts that ask are told the horse is
-- full, so nothing that calls the horse exports breaks. Leave this false.
Config.HorseStats = false

-- While a horse's health or stamina is gold (a horse stimulant, some feeds) it
-- stays full. When the gold ends the horse goes back to the health and stamina
-- it had before. It ends at whichever comes first:
Config.HorseGold = {
    Enabled = true,
    Seconds = 180,      -- the longest it lasts, whatever the item says. false: as long as the item says
    GallopTimes = 2,    -- the clock runs this many times faster at a gallop (2: 180 seconds are 90)
    JumpSeconds = 5,    -- each jump uses up this many seconds more
    UseBars = 3,        -- full bars of stamina spent, or of health lost. false: not counted
}

-- ── reputation ─────────────────────────────────────────────────────────────
-- Kept per character, 0 to 1000, shown on the ring as STANDING (or REP where
-- the word would not fit). Other scripts change it through the exports. The
-- levels below run from 0 to 10: reputation / 100.
--
-- Only ordinary townsfolk react: never lawmen, never anyone a mission or
-- another script is using, never players, horses or animals, never the models
-- in BlackListModels.

-- What the law and the doctors do to a character's standing (0 to 1000; needs
-- poggy_police and poggy_medic). The daily limits start again when the script
-- restarts. 0 turns a line off.
Config.Standing = {
    Enabled = true,

    -- A doctor, for each patient. The same patient counts once in PatientMinutes.
    Revive = 8,
    Treat = 4,
    DoctorDayMax = 40,
    PatientMinutes = 30,
    -- Jobs whose treatments count when they come from mega_doctorjob.
    DoctorJobs = { "doctor" },

    -- A lawman. Arrest: cuffing someone with an active warrant, or reported by a
    -- witness in the last WantedMinutes (cuffing anyone else earns nothing).
    -- Jail: sending someone to a cell or a prison, for JailMinMinutes or more
    -- unless they are wanted. Each counts once in PrisonerMinutes for the same
    -- prisoner.
    Arrest = 5,
    Jail = 10,
    JailMinMinutes = 10,
    LawDayMax = 60,
    WantedMinutes = 60,
    PrisonerMinutes = 120,

    -- Lost when a witness gets word to the law. A crime nobody saw, or whose
    -- witness was silenced or bribed, costs nothing. By event id in
    -- poggy_police's designer; any other crime costs CrimeOther.
    Crimes = {
        shooting = 12, hostage = 15, hijacking = 8, threatening = 6, trampling = 5,
        lasso = 5, looting = 5, melee = 4, poaching = 4,
    },
    CrimeOther = 5,
    CrimeDayMax = 100,
}

Config.Rep = {
    -- Master switch for everything townsfolk do about reputation.
    Enabled = true,
    -- Let the scripts on a player's own computer change that player's
    -- reputation (the client exports AddRep, RemoveRep and Set). A cheater could
    -- then give themselves any reputation, so it is off: change it from a server
    -- script instead (the server exports).
    AllowFromClient = false,
    -- How far away townsfolk notice you, in metres.
    Radius = 20.0,
    -- Seconds between two looks around (a slow scan, never every frame).
    ScanSeconds = 2.5,
    -- At most this many of the nearest townsfolk are considered each look.
    Nearest = 12,
    -- Seconds before the same person reacts to you again.
    PedCooldown = 90,

    -- ── low reputation ──
    Low = {
        Enabled = true,
        -- At or below this level people walk away from you.
        WalkAway = 4,
        -- At or below this level they run away instead.
        RunAway = 2.5,
        -- At or below this level some decide to fight you.
        Fight = 1,
        -- % chance, each look, that one person near you picks a fight (at Fight level).
        FightChance = 10,
        -- Fighters use whatever weapon they carry; false keeps them to fists.
        FightWithWeapons = true,
        -- Seconds between two fights picked, whoever picks them.
        FightCooldown = 120,
    },

    -- ── high reputation (the opposite) ──
    High = {
        Enabled = true,
        -- At or above this level people come over to you now and then.
        Approach = 7,
        -- % chance, each look, that one person comes over.
        ApproachChance = 8,
        -- How close they come, in metres, and how long they stay, in seconds.
        ApproachDistance = 2.2,
        ApproachSeconds = 8,
        -- They greet you with the game's own voice lines, one picked at random:
        -- the first list when your character is a man, the second a woman. Not
        -- every voice has every line; one that is missing is simply silent.
        SpeechToMale   = { "GREET_MALE", "HOWS_IT_GOING", "GENERIC_THANKS" },
        SpeechToFemale = { "GREET_FEMALE", "HOWS_IT_GOING", "GENERIC_THANKS" },
        -- How the line is spoken (the game's speech parameters).
        SpeechParams = "SPEECH_PARAMS_STANDARD",
        -- A short line on screen as well (from translations.lua): true, or false.
        Subtitle = false,
        -- Seconds between two people coming over, whoever they are.
        ApproachCooldown = 45,

        -- At or above this level townsfolk stand up for you when someone hurts you.
        Defend = 8,
        -- % chance for each nearby person to join in.
        DefendChance = 60,
        -- At most this many at once.
        MaxDefenders = 3,
        -- They may go after a player who hurt you (false: only townsfolk).
        DefendAgainstPlayers = true,
        -- Defenders use whatever weapon they carry; false keeps them to fists.
        DefendWithWeapons = false,
        -- Defenders give up after this many seconds, or when the attacker is
        -- dead, gone, or this many metres away.
        DefendSeconds = 30,
        GiveUpDistance = 60.0,
        -- Seconds before defenders can be called again.
        DefendCooldown = 60,
    },

    -- Relationship groups counted as lawmen: they never react.
    LawGroups = { "REL_COP", "REL_LAW" },

    -- Models that never react to reputation.
    BlackListModels = {
        "mp_u_m_m_lom_train_prisoners_01",
        "g_m_m_bountyhunters_01",
        "g_m_m_unibanditos_01",
        "re_street_fight_males_01",
        "U_M_M_BHT_ODRISCOLLSLEEPING",
        "mp_g_m_m_bountyhunters_01",
        "U_M_M_BHT_ODRISCOLLMAULED",
        "U_M_M_BHT_ODRISCOLLDRUNK",
    },
}
