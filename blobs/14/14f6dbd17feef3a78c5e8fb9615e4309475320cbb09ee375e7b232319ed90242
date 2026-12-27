-- Speed limits for conductors, in mph. The server watches the train's speed and takes the fine.
Config.SpeedZones = {
    enabled = true,
    tolerance = 2,               -- mph over the limit that is let go
    fineInterval = 5,            -- seconds over the limit before a fine
    fineCooldown = 10,           -- at least this many seconds between two fines
    defaultFine = 5,             -- dollars, for a zone with no fine of its own
    -- Tight bends have a limit of their own: 15, 20 or 25 mph, measured from the rails, also on the lines a map adds.
    -- It starts before the bend and ends after it, and the dashboard shows it in time to slow down.
    bends = {
        enabled = true,
        grip = 1.8,              -- higher: faster through the bends and fewer of them with a limit (1.0 strict, 3.0 easy)
        lowest = 15,             -- mph: no bend asks for less than this
        highest = 25,            -- mph: a bend that allows more than this has no limit
        fine = 3,                -- dollars
    },
    zones = {
        -- center, radius (metres), speedLimit (mph), fine (dollars), and the name players see
        saint_denis = {
            center = vector3(2687.93, -1458.95, 44.27),
            radius = 400.0,
            speedLimit = 25.0,
            fine = 10,
            description = "Saint Denis"
        },
        valentine = {
            center = vector3(-169.36, 630.44, 112.03),
            radius = 200.0,
            speedLimit = 25.0,
            fine = 8,
            description = "Valentine"
        },
        rhodes = {
            center = vector3(1228.83, -1304.48, 74.91),
            radius = 220.0,
            speedLimit = 25.0,
            fine = 8,
            description = "Rhodes"
        },
        annesburg = {
            center = vector3(2948.42, 1280.6, 43.63),
            radius = 220.0,
            speedLimit = 25.0,
            fine = 5,
            description = "Annesburg"
        },
        riggs = {
            center = vector3(-1100.86, -577.04, 80.4),
            radius = 180.0,
            speedLimit = 25.0,
            fine = 5,
            description = "Riggs"
        },
        wallace = {
            center = vector3(-1302.59, 405.49, 93.38),
            radius = 180.0,
            speedLimit = 30.0,
            fine = 5,
            description = "Wallace"
        },
        emerald = {
            center = vector3(1523.82, 431.43, 88.68),
            radius = 180.0,
            speedLimit = 25.0,
            fine = 5,
            description = "Emerald Ranch"
        },
        flatneck = {
            center = vector3(-333.76, -353.7, 86.03),
            radius = 180.0,
            speedLimit = 25.0,
            fine = 5,
            description = "Flatneck"
        },
        bacchus = {
            center = vector3(599.6, 1674.15, 186.41),
            radius = 180.0,
            speedLimit = 25.0,
            fine = 5,
            description = "Bacchus"
        },
        macfarlanes = {
            center = vector3(-2496.62, -2428.04, 58.63),
            radius = 180.0,
            speedLimit = 20.0,
            fine = 5,
            description = "MacFarlane's"
        },
        armadillo = {
            center = vector3(-3743.78, -2601.14, -15.24),
            radius = 120.0,
            speedLimit = 25.0,
            fine = 8,
            description = "Armadillo"
        },
        benedict = {
            center = vector3(-5232.33, -3469.57, -22.55),
            radius = 180.0,
            speedLimit = 30.0,
            fine = 5,
            description = "Benedict"
        },
        oilfields = {
            center = vector3(487.1, 658.82, 117.43),
            radius = 180.0,
            speedLimit = 25.0,
            fine = 5,
            description = "Oil Fields"
        }
    }
}
