-- The stations.
--   npcPosition    where the station conductor stands (x, y, z, heading); nil = nobody there. The
--                  height need not be exact: he is set down on the ground.
--   npcFloor       optional. true: the height above is the floor itself, and he stands exactly there
--   talkPosition   optional, for a conductor behind a counter: where a player stands to talk to him
--                  (x, y, z). Without it: within 3 metres of him.
--   talkDistance   optional: how near to that spot, in metres (3.0)
--   stopPositions  the two ends of the platform's stretch of track. A train going one way stops with
--                  its engine at the far end, so its carriages stand along the platform.
--   PassengerCount how many people board a conductor's train here (from, to)
--   npc.spawnPoints[1]  where the waiting passengers stand, within SpreadRadius (config_autotrains.lua)
--                  of it. The height is the floor there, or your own height standing on it. Put it
--                  under a roof and they all keep under the roof.
--   spawnPoints    used by the automatic lines (spawnDirection in config_autotrains.lua)
Config.TrainStations = {
    {
        id = "saint_denis", 
        name = "Saint Denis Station",
        npcPosition = vector4(2748.89, -1423.68, 45.2, 215.58),
        spawnPoints = {
            { label = "Eastbound", coords = vector3(2870.48, -1296.77, 45.91), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" },
            { label = "Westbound", coords = vector3(2533.9, -1482.13, 45.95), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" }
        },
        stopPositions = {
            eastbound = vector3(2671.61, -1473.69, 44.76),
            westbound = vector3(2735.98, -1443.65, 44.77),
        },
        trainType = "east",
        PassengerCount = {12, 40},
        npc = {
            spawnPoints = { vector4(2688.95, -1459.49, 44.8, 215.0) },
        }
    },
    {
        id = "emerald", 
        name = "Emerald Station",
        npcPosition = vector4(1524.51, 444.86, 89.68, 274.0),
        spawnPoints = {
            { label = "Westbound", coords = vector3(1504.52, 329.72, 90.14), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(1520.22, 600.73, 92.54), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(1530.11, 468.6, 89.21),
            westbound = vector3(1529.7, 405.27, 89.21),
        },
        trainType = "east",
        PassengerCount = {6, 14},
        npc = {
            spawnPoints = { vector4(1524.94, 431.74, 89.68, 272.69) },
        }
    },
    {
        id = "valentine", 
        name = "Valentine Station",
        npcPosition = vector4(-177.92, 628.1, 113.09, 156.71),
        spawnPoints = {
            { label = "Westbound", coords =  vector3(-176.95, 512.33, 112.71), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(-91.51, 684.0, 114.5), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" } 
        },
        stopPositions = {
            eastbound = vector3(-192.47, 586.37, 111.51),
            westbound = vector3(-140.4, 656.68, 111.52),
        },
        trainType = "east",
        PassengerCount = {10, 21},
        npc = {
            spawnPoints = { vector4(-167.05, 633.49, 112.4, 236.75) },
        }
    },
    {
        id = "riggs", 
        name = "Riggs Station",
        npcPosition = nil, -- nobody stands here yet: give it a place and a run can start here too
        spawnPoints = {
            { label = "Westbound", coords = vector3(-1006.06, -628.32, 73.17), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(-1180.2, -513.56, 89.0), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(-1119.68, -565.92, 79.9),
            westbound = vector3(-1077.72, -597.04, 78.31),
        },
        trainType = "east",
        PassengerCount = {8, 18},
        npc = {
            spawnPoints = { vector4(-1099.46, -576.25, 81.2, 164.06) },
        }
    },
    {
        id = "wallace",   
        name = "Wallace Station",
        npcPosition = vector4(-1301.8781, 406.7672, 95.3839, 68.0697),
        spawnPoints = {
            { label = "Westbound", coords = vector3(-1375.33, 346.09, 96.65), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(-1273.53, 496.38, 92.47), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(-1290.35, 446.34, 93.43), -- up the line from the water tower's circle
            westbound = vector3(-1329.06, 378.02, 93.67),
        },
        trainType = "east",
        PassengerCount = {8, 18},
        npc = {
            spawnPoints = { vector4(-1302.98, 405.87, 94.38, 71.89) },
        }
    },
    {
        id = "flatneck", 
        name = "Flatneck Station",
        npcPosition = vector4(-333.1729, -353.4671, 88.0236, 28.8108),
        spawnPoints = {
            { label = "Westbound", coords = vector3(-445.5, -402.97, 83.3), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(-236.01, -294.99, 88.1), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(-367.72, -363.7, 84.8),
            westbound = vector3(-312.95, -335.91, 86.4),
        },
        trainType = "east",
        PassengerCount = {7, 14},
        npc = {
            spawnPoints = { vector4(-334.13, -354.82, 87.02, 29.09) },
        }
    },
    {
        id = "annesburg", 
        name = "Annesburg Station",
        npcPosition = vector4(2940.4, 1280.44, 43.64, 253.1),
        spawnPoints = {
            { label = "To Saint Denis (Eastbound Route)", coords = vector3(2978.88, 1346.49, 43.78), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" },
            { label = "Eastbound", coords = vector3(2966.78, 1304.15, 42.89), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" }
        },
        stopPositions = {
            eastbound = vector3(2928.33, 1249.21, 43.4),
            westbound = vector3(2967.3, 1305.55, 41.88),
        },
        trainType = "east",
        PassengerCount = {10, 25},
        npc = {
            spawnPoints = { vector4(2948.62, 1279.96, 42.7, 254.08) },
        }
    },
    {
        id = "bacchus", 
        name = "Bacchus Station",
        npcPosition = vector4(575.95, 1688.05, 186.78, 321.65),
        spawnPoints = {
            { label = "Westbound", coords = vector3(674.98, 1601.69, 188.54), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(489.1, 1772.99, 187.6), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(599.6, 1674.15, 186.41),
            westbound = vector3(563.63, 1712.06, 186.67),
        },
        trainType = "east",
        PassengerCount = {6, 13},
        npc = {
            spawnPoints = { vector4(575.95, 1688.05, 186.78, 321.65) }, -- was a copy of Wallace's
        }
    },
    {
        id = "rhodes", 
        name = "Rhodes Station",
        npcPosition = vector4(1329.36, -1381.03, 79.28, 168.32),
        spawnPoints = {
            { label = "Westbound", coords = vector3(1399.85, -1461.0, 75.58), initialTrainDirectionIsWestbound = true, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(1157.37, -1239.19, 74.76), initialTrainDirectionIsWestbound = false, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(1253.33, -1335.84, 74.43),
            westbound = vector3(1195.59, -1280.39, 74.43),
        },
        trainType = "east",
        PassengerCount = {8, 18},
        npc = {
            spawnPoints = { vector4(1228.83, -1304.48, 74.91, 139.48) },
        }
    },
    {
        id = "macfarlanes", 
        name = "MacFarlane's Ranch",
        npcPosition = vector4(-2500.63, -2414.86, 59.58, 108.33),
        spawnPoints = {
            { label = "Westbound", coords = vector3(-2439.6, -2508.68, 59.22), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(-2508.11, -2327.37, 62.92), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(-2509.45, -2400.73, 58.27),
            westbound = vector3(-2489.93, -2456.77, 58.21),
        },
        trainType = "west",
        PassengerCount = {8, 18},
        npc = {
            spawnPoints = { vector4(-2495.56, -2428.36, 59.6, 121.22) },
        }
    },
    {
        id = "armadillo",   
        name = "Armadillo Station",
        npcPosition = vector4(-3734.27, -2612.29, -13.85, 91.56),
        spawnPoints = {
            { label = "Westbound", coords = vector3(-3753.75, -2494.66, -11.88), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(-3749.39, -2701.15, -14.14), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(-3749.32, -2642.28, -14.9),
            westbound = vector3(-3749.22, -2567.71, -14.57),
        },
        trainType = "west",
        PassengerCount = {10, 21},
        npc = {
            spawnPoints = { vector4(-3743.78, -2601.14, -14.24, 95.76) },
        }
    },
    {
        id = "benedict", 
        name = "Benedict Station",
        npcPosition = vector4(-5230.08, -3479.29, -21.55, 51.92),
        spawnPoints = {
            { label = "Westbound", coords = vector3(-5278.33, -3379.55, -22.64), initialTrainDirectionIsWestbound = false, jobRouteDirection = "westbound" },
            { label = "Eastbound", coords = vector3(-5303.0, -3563.22, -22.18), initialTrainDirectionIsWestbound = true, jobRouteDirection = "eastbound" }
        },
        stopPositions = {
            eastbound = vector3(-5238.9, -3502.77, -23.16),
            westbound = vector3(-5238.55, -3447.25, -23.55),
        },
        trainType = "west",
        PassengerCount = {3, 10},
        npc = {
            spawnPoints = { vector4(-5230.88, -3458.42, -22.42, 94.26) },
        }
    }
}
