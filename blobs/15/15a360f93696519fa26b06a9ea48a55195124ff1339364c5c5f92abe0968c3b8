Config = Config or {}

-- Automatic trains: driven by the game, ridden by players.
-- Each line keeps one train running at all times while anyone is on the server.
-- The train stops at EVERY station in config_stations.lua that it passes, using that
-- station's stopPositions, waits DwellSeconds, then carries on.
-- Runs whether or not the conductor job (Config.Job.Enabled) is on.
Config.AutoTrains = {
    Enabled = true,

    CruiseSpeed = 13.0,       -- m/s between stations (13 m/s is about 29 mph)
    ApproachDistance = 160.0, -- metres from a station at which the train starts to slow down
    ApproachSpeedMin = 3.0,   -- m/s: slowest crawl into the platform
    BrakeFactor = 0.22,       -- speed (m/s) allowed per metre left to the stop point; lower = earlier braking
    StopTolerance = 2.5,      -- metres from the stop point that count as "arrived"
    DwellSeconds = 45,        -- how long the train waits at each station

    AmbientPassengers = false, -- true = the game fills carriages with NPC passengers (they take seats players could use)
    Announce = true,           -- arrival message (and the conductor's call) for players on or beside the train
    AnnounceRadius = 80.0,     -- metres from the engine that count as "on or beside the train"

    -- Each train is always on the move, shown by its blip, but the train itself only exists while
    -- a player is near: it fades in where the blip is and fades out when everyone has gone.
    AppearDistance = 250.0,    -- metres from a player at which the train fades in
    VanishDistance = 300.0,    -- metres from every player at which it fades out (keep above AppearDistance)
    AppearCheckSeconds = 2,    -- how often each is checked. Slower lets a train appear too close,
    VanishCheckSeconds = 5,    -- or run on far from anyone: it covers 130 m in 10 seconds
    TrainLength = 130.0,       -- metres, engine to last car (distances count from the nearest part)

    ConductorModel = "s_m_m_genconductor_01", -- who is seated if a train's conductor is ever removed
    GhostSeconds = 8,          -- a train beside a player that their game cannot show for this long is replaced

    StuckSeconds = 45,         -- a train standing still between stations this long is replaced ...
    StuckMinutes = 4,          -- ... or this many minutes while a player is riding it
    RespawnDelay = 6,          -- seconds before a lost or replaced train is made again

    Blips = true,              -- map blip that follows each automatic train
    BlipColour = "BLIP_MODIFIER_MP_COLOR_8", -- green. Other colours: BLIP_MODIFIER_MP_COLOR_1 .. _32
    -- Metres from a player at which their game still has the train's engine, so its blip stays
    -- attached to it. Keep 0 (the server's normal distance; far off, the blip follows the server's
    -- once-a-second updates). A big number made the train arrive on players' games far away and
    -- then never be drawn: a moving blip and no train.
    SeenFrom = 0.0,

    -- Train times for station boards: where each train is, a countdown at a station, and once
    -- the train has been round once, the next stop and about when it gets there.
    Boards = true,

    -- While a player conductor has a train out on a line, that line's automatic train steps aside
    -- (an empty one goes at once; one with riders ends at its next station) and comes back afterwards.
    -- jobLine on a line below says which of the conductor's lines it shares.
    GiveWayToConductor = true,

    -- One entry per train. spawnStation is a station id from config_stations.lua and
    -- spawnDirection picks that station's spawn point whose jobRouteDirection matches.
    -- model is a train config hash (list: https://alloc8or.re/rdr3/doc/enums/eTrainConfig.txt).
    -- 0xCD2C7CA1 is the ordinary passenger train; 0x124A1F89 is the same line dressed for Christmas.
    Lines = {
        { id = "east_loop", label = "Eastern Line", model = 0xCD2C7CA1, spawnStation = "valentine",   spawnDirection = "eastbound", enabled = true, jobLine = "east" },
        { id = "west_line", label = "New Austin Line", model = 0xCD2C7CA1, spawnStation = "macfarlanes", spawnDirection = "westbound", enabled = true, turnaroundLoop = true, jobLine = "west" },

        -- The Saint Denis tram. tram = true: it runs on the tram rails in the streets, calls
        -- at TramStops below, and gives way to whatever is in the road (Tram below). Any setting
        -- above can be given again here for this line alone.
        -- Other colours of the same tram: 0xAEE0ECF5, 0x9E096E46, 0x90CB53CA, 0x73722125, 0x09B679D6, 0xEFBFBDD8
        { id = "sd_tram", label = "Saint Denis Tram", model = 0xBF69518F, tram = true, enabled = true,
            spawnStation = "tram_station_a", heading = vector3(-1.0, 0.4, 0.0), -- where it starts, and which way it goes
            CruiseSpeed = 4.5,       -- m/s (about 10 mph)
            DwellSeconds = 15,
            TrainLength = 9.0,
            AnnounceRadius = 8.0,    -- only for people on it or at its door, not the whole street
            AppearDistance = 180.0,
            VanishDistance = 230.0,
            AppearMinDistance = 45.0,-- never appears with a player nearer than this: it goes on as a blip until they are not
            StuckSeconds = 60,       -- held up this long by something that will not move: it fades out and runs on as a blip ...
            StuckMinutes = 4,        -- ... or this many minutes with a player riding it
        },
    },

    -- How the tram behaves in traffic. It looks along its own rails, round the corners, for people,
    -- horses and wagons on them or about to step onto them, slows down, stops short and rings.
    Tram = {
        LookAhead = 28.0,      -- metres of rail it watches
        StopGap = 3.0,         -- metres it stops short of anything
        Brake = 1.2,           -- m/s per second it plans its braking with; lower = slows earlier
        HalfWidth = 1.7,       -- metres either side of the rails that must be clear
        Predict = 1.5,         -- seconds ahead it guesses where moving people and wagons will be
        BellSeconds = 4,       -- seconds between rings while something is in the way
        MoveNpcsAfter = 2.5,   -- seconds before a townsperson in the way is sent to the side (0 = never)
        MoveWagonsAfter = 6.0, -- seconds before a townsperson's wagon in the way is told to drive on (0 = never)
        -- Players, their horses and their wagons are never moved. The tram waits for them.
    },

    -- The game's own tram stops. The places are points on the rails: rename them freely, but leave
    -- the coordinates. A stop taken out of the list is passed without stopping.
    TramStops = {
        { id = "tram_station_a", name = "Saint Denis Station",   point = vector3(2742.74, -1380.89, 45.32) },
        { id = "tram_station_b", name = "Saint Denis Station",   point = vector3(2743.78, -1412.39, 44.99) },
        { id = "tram_canal",     name = "Canal and Robinson",    point = vector3(2663.51, -1357.75, 47.49) },
        { id = "tram_tickets",   name = "Ticket Office",         point = vector3(2610.87, -1270.46, 51.71) },
        { id = "tram_oysters",   name = "Oyster House",          point = vector3(2608.65, -1164.48, 51.39) },
        { id = "tram_gallows",   name = "Gallows Park",          point = vector3(2698.51, -1139.95, 49.46) },
        { id = "tram_bourbon_1", name = "Bourbon Street North",  point = vector3(2766.46, -1166.29, 47.43) },
        { id = "tram_bourbon_2", name = "Bourbon Street South",  point = vector3(2802.05, -1240.41, 46.51) },
        { id = "tram_market",    name = "Market",                point = vector3(2803.75, -1315.48, 45.48) },
        { id = "tram_opera",     name = "Opera House",           point = vector3(2545.60, -1263.20, 48.39) },
        { id = "tram_city_hall", name = "City Hall",             point = vector3(2496.78, -1166.02, 48.23) },
        { id = "tram_confed",    name = "Confederate Street",    point = vector3(2565.57, -1137.41, 49.55) },
        { id = "tram_bank",      name = "Lemoyne National Bank", point = vector3(2639.35, -1277.97, 51.14) },
        { id = "tram_napoleon",  name = "Napoleon House",        point = vector3(2709.02, -1207.88, 50.76) },
    },

    -- Turnaround loops (New Austin's balloon loop by Thieves Landing).
    -- A loop has one switch where it meets the line. A train that has gone round comes back to
    -- that switch from the other side, and if the switch is still set the way the train went in,
    -- the game sends it round the loop again, forever. So on a line with turnaroundLoop = true,
    -- once its train has turned round (its direction reversed within LoopWindow metres of track)
    -- every switch on LoopTracks is flipped from its normal setting, which lets the train out.
    -- They go back to normal when that train next stops at a station.
    LoopWindow = 2500.0,
    LoopTracks = { "TRAINS_OLD_WEST01", "TRAINS_OLD_WEST02", "TRAINS_OLD_WEST03", -1769290202 },
    LoopMaxJunctionIndex = 100,

    -- Switch holds. At the junction east of MacFarlane's Ranch the game, left to itself,
    -- sends a train coming down from Stillwater Creek round a hairpin and straight back east.
    -- While an automatic train comes down that line, every switch on `track` is held at `state`,
    -- then put back once it has passed.
    -- If trains from Stillwater Creek still turn back east there, change state = 1 to state = 0
    -- (the switches were all 0 when it went wrong, so 1 should be the curve to MacFarlane's).
    SwitchHolds = {
        { name = "the junction east of MacFarlane's", enabled = true,
          track = "TRAINS_OLD_WEST01", state = 1,
          at = vector3(-2174.3, -2508.4, 65.0), -- the switch
          fromHeading = 52.0,  -- compass direction of the line the trains come in on (Stillwater Creek)
          radius = 300.0, from = 30.0, side = 40.0, past = -40.0 },
    },
    SwitchHoldLog = true,      -- F8 line each time a hold starts and ends

    -- Passengers on the platforms. People wait at each station the automatic trains stop
    -- at, passing the time with an emote from Poggy Emotes; when a train stops they walk up to the
    -- nearest carriage door, fade out stepping in and fade in on a seat inside. Some ride a few
    -- stops, then get off. They are made by each player's own game near the train, so two players
    -- side by side do not see the same faces.
    Passengers = {
        Enabled = true,
        SpawnRadius = 140.0,   -- metres from a platform at which its passengers appear
        Min = 3,               -- passengers waiting on each platform
        Max = 7,
        SpreadRadius = 7.0,    -- metres around the station's passenger point they stand about in
        RefillSeconds = 25,    -- after a train leaves, a new passenger arrives about this often
        WalkSpeed = 1.3,       -- 1.0 walk, 2.0 jog: a little brisk, they have a train to catch
        Aboard = { 4, 9 },     -- people already sitting in a train when it comes into view (random in range)
        SeatInCarriages = true,-- false: everyone steps up to a door and fades out, nobody sits
        KeepSeatsFree = 4,     -- seats per carriage never taken by passengers, so players can sit
                               -- (never more than half of a small carriage's)
        RideStops = { 1, 3 },  -- a seated passenger gets off after this many stops (random in range)
        BoardChance = 0.85,    -- share of the people waiting who get on any one train (the rest wait for the next)
        BoardDelay = 3,        -- seconds after the train stops before people start walking over
        LastCall = 6,          -- seconds before departure when anyone not aboard gives up (and waits for the next)

        Models = {
            "A_M_M_MIDDLESDTOWNFOLK_01", "A_M_M_RHDTOWNFOLK_01", "A_M_M_FARMTOWNFOLK_01",
            "A_M_M_ASBTOWNFOLK_01", "A_M_M_VALTOWNFOLK_01", "A_M_M_SDTOWNFOLK_01",
            "A_F_M_ARMTOWNFOLK_01", "A_F_M_LAGTOWNFOLK_01", "A_F_M_MIDDLESDTOWNFOLK_01",
            "A_F_M_RGSTOWNFOLK_01", "A_F_M_VALTOWNFOLK_01", "A_F_O_SCTOWNFOLK_01",
        },

        -- What they do while they wait, taken from Poggy Emotes (the name in brackets is the
        -- /e name there). gender: 'any', 'male' or 'female'. weight: how often it is picked.
        -- kind 'scenario' plays a game scenario (with its own prop: the cigarette, the fan, the
        -- cup); kind 'anim' plays an animation on a loop.
        Loiter = {
            { gender = "any",    weight = 4, kind = "scenario", scenario = "WORLD_HUMAN_STAND_WAITING" },        -- (wait)
            { gender = "any",    weight = 2, kind = "anim", dict = "amb_misc@world_human_waiting_impatient@male_b@base", anim = "base" },   -- (wait3)
            { gender = "any",    weight = 2, kind = "anim", dict = "amb_misc@world_human_waiting_impatient@male_d@idle_b", anim = "idle_e" }, -- (wait4)
            { gender = "any",    weight = 2, kind = "scenario", scenario = "WORLD_HUMAN_COFFEE_DRINK" },          -- (coffee)
            { gender = "any",    weight = 2, kind = "scenario", scenario = "WORLD_HUMAN_WRITE_NOTEBOOK" },        -- (notebook) reading over their notes
            { gender = "any",    weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_STARE_STOIC" },           -- (stoic)
            { gender = "male",   weight = 3, kind = "scenario", scenario = "WORLD_HUMAN_SMOKE_MALE_A" },          -- (smoke)
            { gender = "male",   weight = 2, kind = "scenario", scenario = "WORLD_HUMAN_SMOKE_CIGAR_MALE_A" },    -- (smoke2)
            { gender = "male",   weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_SMOKE_NERVOUS_STRESSED_MALE_B" }, -- (smoke3)
            { gender = "male",   weight = 2, kind = "scenario", scenario = "WORLD_HUMAN_WAITING_IMPATIENT" },     -- (impatient)
            { gender = "male",   weight = 2, kind = "scenario", scenario = "WORLD_HUMAN_FAN_MALE_SAL1" },         -- (fan2)
            { gender = "male",   weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_DRINK_FLASK" },           -- (flask)
            { gender = "male",   weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_STERNGUY_IDLES" },        -- (sternidle)
            { gender = "male",   weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_SIT_GROUND_READ_NEWSPAPER" }, -- (newsground) sat on the platform with the paper
            { gender = "male",   weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_SIT_GROUND_READING_BOOK_STOW" }, -- (bookground)
            { gender = "female", weight = 3, kind = "scenario", scenario = "WORLD_HUMAN_FAN" },                   -- (fan)
            { gender = "female", weight = 2, kind = "scenario", scenario = "WORLD_HUMAN_SMOKE_FEMALE_A" },        -- (smokef)
            { gender = "female", weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_SMOKE_FEMALE_B" },        -- (smoke2f)
            { gender = "female", weight = 2, kind = "scenario", scenario = "WORLD_HUMAN_POCKET_MIRROR" },         -- (pocketmirror)
            { gender = "female", weight = 1, kind = "scenario", scenario = "WORLD_HUMAN_SIT_GROUND_READING_JOURNAL" }, -- (readjournal)
        },
    },
}
