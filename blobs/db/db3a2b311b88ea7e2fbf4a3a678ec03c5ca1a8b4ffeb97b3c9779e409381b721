Config = Config or {}

-- What Spooni's Railroad adds. Only read when Config.SpooniRailroad = true (config/config.lua); with it off,
-- nothing in this file is loaded.
Config.Spooni = {
    Resource = "spooni_railroad",   -- the map's folder name on your server. Its own track files are read from there

    Rank = 3,                       -- the rank that opens its routes (config/config_career.lua)

    -- The routes. They run through the east and New Austin, so their conductor counts on both lines, and both
    -- automatic trains step aside. Never change an id: a conductor's record uses it.
    -- back = true: there and back, the same stops again on the way home.
    -- roundPay: dollars for every full round. firstRound: dollars, once for each way round.
    Routes = {
        blackwaterconnector = {
            label = "Blackwater Connector",
            stops = { "saint_denis", "valentine", "blackwater", "rhodes" },
            roundPay = 5, firstRound = 20,
        },
        armadilloexpress = {
            label = "Armadillo Express",
            stops = { "armadillo", "blackwater", "valentine", "saint_denis" },
            back = true,
            roundPay = 12, firstRound = 30,
        },
        crosscountry = {
            label = "Cross-Country Loop",
            stops = { "saint_denis", "rhodes", "flatneck", "blackwater", "armadillo", "benedict", "macfarlanes",
                "manzanita", "riggs", "wallace", "bacchus", "annesburg" },
            roundPay = 10, firstRound = 40,
        },
    },

    -- The stations, as in config/config_stations.lua
    Stations = {
        {
            id = "blackwater",
            name = "Blackwater Station",
            npcPosition = vector4(-880.0538, -1242.3027, 43.1718, 266.0648),
            stopPositions = {
                eastbound = vector3(-886.8978, -1222.6913, 42.3335),
                westbound = vector3(-887.0262, -1258.8385, 42.3284),
            },
            trainType = "east",
            PassengerCount = {10, 21},
            npc = {
                spawnPoints = { vector4(-882.8190, -1241.8890, 43.1534, 94.3292) },
            }
        },
        {
            id = "manzanita",
            name = "Manzanita Post",
            npcPosition = vector4(-1942.8639, -1607.9434, 115.7350, 97.7219),
            stopPositions = {
                eastbound = vector3(-1949.7124, -1624.0026, 115.2164),
                westbound = vector3(-1952.8815, -1591.4626, 114.9221),
            },
            trainType = "west",
            PassengerCount = {4, 12},
            npc = {
                spawnPoints = { vector4(-1945.6619, -1602.8494, 115.7044, 108.5269) },
            }
        },
    },

    -- Speed limits, as in config/config_speedzones.lua
    SpeedZones = {
        blackwater = { center = vector3(-886.2, -1262.0, 42.4), radius = 200.0, speedLimit = 30.0, fine = 8, description = "Blackwater" },
        manzanita = { center = vector3(-1952.0, -1604.0, 115.2), radius = 160.0, speedLimit = 30.0, fine = 5, description = "Manzanita Post" },
    },

    -- The junctions, as in config/config_junctions.lua: where the rails part, and the two rails a little further
    -- on, left and right as the conductor comes up to them. Never renumber them. inverted: the new line is the
    -- right-hand one there
    Junctions = {
        { id = 27, name = "Riggs Junction East", left = vector3(-982.43, -644.91, 74.30), right = vector3(-983.92, -633.17, 74.68) },
        { id = 28, name = "Riggs Junction West", left = vector3(-1021.27, -624.28, 75.75), right = vector3(-1026.12, -631.90, 75.68), inverted = true },
        { id = 29, name = "Riggs Junction South", left = vector3(-1012.20, -664.75, 71.58), right = vector3(-1001.14, -665.21, 71.57) },
        { id = 30, name = "Blackwater Junction North", left = vector3(-1002.95, -1033.03, 61.65), right = vector3(-1013.60, -1032.89, 61.81), inverted = true },
        { id = 31, name = "Blackwater Junction East", left = vector3(-985.90, -1089.53, 58.22), right = vector3(-978.96, -1081.67, 57.94) },
        { id = 32, name = "Blackwater Junction West", left = vector3(-1039.70, -1071.83, 61.67), right = vector3(-1035.52, -1080.50, 61.57), inverted = true },
        { id = 33, name = "Thieves Landing Junction", left = vector3(-1644.11, -2306.30, 46.10), right = vector3(-1633.62, -2300.58, 46.24), inverted = true },
        { id = 34, name = "MacFarlane's Junction North", left = vector3(-2508.14, -2332.92, 64.34), right = vector3(-2497.39, -2335.09, 64.19), inverted = true },
    },
    SwitchPoints = {
        { id = 33, x = -948.54, y = -636.04, junction = 27 },
        { id = 34, x = -1049.66, y = -613.78, junction = 28 },
        { id = 35, x = -1007.94, y = -714.25, junction = 29 },
        { id = 36, x = -1007.91, y = -998.08, junction = 30 },
        { id = 37, x = -948.88, y = -1115.02, junction = 31 },
        { id = 38, x = -1064.73, y = -1088.33, junction = 32 },
        { id = 39, x = -1626.82, y = -2329.88, junction = 33 },
        { id = 40, x = -2510.03, y = -2372.82, junction = 34 },
    },
}
