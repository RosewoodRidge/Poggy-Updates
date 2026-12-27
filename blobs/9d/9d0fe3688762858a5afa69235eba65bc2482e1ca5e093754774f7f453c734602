Config = Config or {}

-- Do you have Spooni's Railroad (the map with the new line through Blackwater and Manzanita Post)?
-- true: adds its rails, 8 junctions, the stations Blackwater and Manzanita Post, and three long routes for
-- the highest rank. What it adds is in config/config_spooni.lua. false: none of that is loaded.
-- Never switch it on without the map: there would be stations with no rails.
Config.SpooniRailroad = false

-- Poggy Railroad, the map that comes with this script: new lines to Tumbleweed, Colter and more.
-- true: adds its rails, 26 junctions, the stations Tumbleweed and Colter, and its routes. Without the map on your
-- server they are simply left out, and a place whose folder you deleted from the map is left out with its routes.
-- With Spooni's Railroad too, poggy_railroad_spooni must start after both maps. It comes with this script as well.
-- Is the map's folder not called poggy_railroad, write the name here instead: Config.PoggyRailroad = 'its folder'
Config.PoggyRailroad = true

-- The conductor job: a player signs on with the conductor standing at a station, gets a train at
-- that platform, and drives it round a route for fares.
-- The automatic trains and the tram have their own settings: config/config_autotrains.lua.
Config.Job = {
    Enabled = true,          -- false = nobody can take a train out (the station conductors still give train times)
    Name = "conductor",      -- the job a player needs, in small letters
    Group = "admin",         -- this group may take a train out without the job ("" = nobody)

    StopDuration = 60,       -- seconds a train stands at each stop while passengers board
    FirstBoarding = 30,      -- seconds at the platform where the run starts
    StopRadius = 15.0,       -- metres to the side of the stop's circle that still count: some platforms have two
                             -- tracks. Along the rails the engine must be inside the circle (Config.StopMarker.Size)

    PauseMinutes = 20,       -- how long a conductor may pause the route; a fresh allowance at every stop
    StationTimeout = 15,     -- minutes to reach the next stop before the run is ended. Long stretches get
                             -- more by themselves, worked out from the length of the rails
    AwayDistance = 150.0,    -- metres from the engine that count as having left the train (it is about 130 long)
    GracePeriod = 5,         -- minutes a conductor may be away from the train before it goes back to the yard
    GracePeriodWarning = 60, -- seconds left at which they are warned again

    PayPartTrips = true,     -- a run that ends between two stops still pays: the fares of everybody aboard for the part of
                             -- the way they were taken, and the same part of the bonus for a full round. false: only
                             -- what was collected at the stops. Running out of time, or walking off, never pays it
    PayAfterDisconnect = true, -- the same for a conductor who drops out of the game: it is paid the next time that
                             -- character is in the game

    SwitchRank = 3,          -- job rank from which a conductor may set the switches by hand on a recorded route.
                             -- Below it they are set for them (record a route with /trainrecord). Where nothing
                             -- is recorded yet, everybody sets them by hand. The group above always may

    FarePerPassenger = 0.2,  -- dollars, collected at the stop after the one where they boarded. Only when
                             -- Config.Career.Enabled = false: the fares go with the rank (config/config_career.lua)
}

-- Several conductors on one line. The rails are cut into sections and only one train may be in a section: a
-- train that comes up to a taken one brakes by itself and waits at the signal. Everybody on a line goes the
-- same way round; the first one out chooses it. A route recorded only in part, or not at all, and a free
-- train still have the line to themselves
Config.Traffic = {
    Enabled = true,          -- false = one conductor's train on each line, as before
    MaxTrains = {            -- conductors' trains on a line at the same time
        east = 4,
        west = 2,
    },
    HeadOn = 1500,           -- metres. Two trains are not let out together when they would meet head on, on one track, for longer
                             -- than this: one would stand waiting for minutes. It keeps New Austin to one train. 20000 = no limit
    BreakMinutes = 2,        -- with others on the line nobody can pause. Whoever is on a break or away from the train when
                             -- another train comes out has this long to get going. Then the run ends and pays
    HoldUpMinutes = 5,       -- a train that stands for no reason while others wait behind it: after this long its run ends and pays
}

-- Two conductors on one train. The one who is out asks another conductor nearby from the run sheet. Either may take the
-- controls while the train stands, and both are paid. A round counts for the rank of each who was there for all of it
Config.Crew = {
    Enabled = true,          -- false = one conductor to a train
    Bonus = 50,              -- percent more pay in all for two: 50 gives each of them 75% of what they would earn
                             -- alone. 0 = one pay cut in half. The extra is only paid while both are with the train
    AskDistance = 15.0,      -- metres: how close somebody must stand to be asked
}

-- Driving
Config.TrainMaxSpeed = 15.0      -- metres a second forward (15 is about 34 mph)
Config.TrainReverseSpeed = 5.0   -- metres a second in reverse (5 is about 11 mph)

-- The instruments on a conductor's screen
Config.Display = {
    Place = "top-right",         -- top-right, top-left, bottom-right or bottom-left. The game draws its own
                                 -- train controls at the bottom right, and the map is at the bottom left
    Board = "small",             -- "small": the narrow upright dashboard; "wide": the long one. Each player can choose the
                                 -- board, its size and whether the keys are shown, while moving it (MoveKey)
    Size = 1.0,                  -- 0.8 is smaller, 1.2 is bigger
    Keys = true,                 -- the list of keys under the dashboard
    Volume = 0.75,               -- the dings, the ticking and the switch: 0 is silent, 1 is loudest
    MoveKey = "K",               -- a letter: in the cab it lets the player drag the dashboard anywhere. Their own game remembers it
}

-- The map in the cab: a small one above the dashboard, and the whole line in the middle of the screen on a key.
-- It shows the train moving along the rails, the stops, the water towers, the other trains, and the signal of every
-- section: green when it is clear, red while another train has it
Config.Map = {
    Enabled = true,              -- in the cab, and beside the station conductor's window (the route being looked at)
    Small = true,                -- the small one is shown at first. Each player can hide or show it while moving the dashboard
    Key = "J",                   -- a letter: opens and closes the large one
    Range = 2400,                -- metres across the small one
    AutoTrains = true,           -- the automatic trains are on it too
    Paper = true,                -- old paper and dark ink. false: the colours of the server's theme
}

-- Cameras for the ride: from the side, from far off, by the wheels, from the front, from behind, from the engine, from above,
-- from high above, beside the rails (it stays where it is and jumps ahead once the train has gone by), and all of them in turn.
-- The key goes to the next one and holding it goes back. The driving goes on as before, and nobody else sees any of it
Config.Cameras = {
    Enabled = true,              -- false = none of them, and no /traincam
    Key = "C",                   -- a letter: the next camera. Held: back to normal
    Passengers = true,           -- whoever sits in a train has them too. false: only the conductors with the train
    HideScreens = true,          -- the dashboard, the map, the bars and the marks on the rails are away while one is on
    FilmSeconds = 9,             -- "all in turn": how long each one is shown
}

-- The wide, low circle on the rails where the engine should stop, seen only by the conductor driving.
-- Every stop on the route has one; the next stop's is the strong one. The engine has to stand inside it
-- for the stop to count, and its colour says how the stop is going
Config.StopMarker = {
    Color = { 255, 255, 255, 235 },   -- on the way there: red, green, blue, strength
    Stay = { 225, 25, 25 },           -- in it: stay, passengers are boarding (or the route is paused)
    Almost = { 255, 200, 0 },         -- standing just outside it, or the stop is nearly over
    Go = { 30, 200, 60 },             -- time to leave
    AlmostDistance = 10.0,            -- metres from its edge that count as just outside
    AlmostSeconds = 10,               -- seconds before the end of the stop at which it turns
    OthersStrength = 110,             -- strength of the circles at the route's other stops (0 = none)
    Size = 14.0,                      -- metres across
    Height = 3.0,                     -- metres above the rails
    ShowDistance = 400.0,             -- metres
}

-- Cruise control (Up in the cab) holds the speed the train is doing. true: it also slows for speed limits
-- by itself and picks up again after them. false: it only holds the speed, and can earn a fine
Config.CruiseKeepsLimits = true

-- The trains a conductor can choose (hash: https://alloc8or.re/rdr3/doc/enums/eTrainConfig.txt).
-- whistle = "ghost": the train has no whistle of its own in the game, and sounds ours (ui/sounds/ghost_whistle.mp3).
-- needs: what a conductor must have done before they may take it (config/config_career.lua says how). None: always there.
-- line: "east", "west" or "both". Take a line out, or put -- in front of it, to stop offering that train.
Config.TrainModelOptions = {
    { label = "Standard",        hash = 0xCD2C7CA1, line = "both", desc = "Passenger carriages" },
    { label = "Gunslinger",      hash = 0x3D72571D, line = "east", desc = "The gunslinger's train", needs = { newaustin = 10 } },
    { label = "Gunslinger",      hash = 0x5AA369CA, line = "west", desc = "The gunslinger's train", needs = { newaustin = 10 } },
    { label = "Fancy",           hash = 0x487B2BE7, line = "both", desc = "The finest carriages on the line", needs = { northconnector = 10 } },
    { label = "Ghost",           hash = 0x0E62D710, line = "both", desc = "Best not to ask", whistle = "ghost", needs = { rank = 3, rounds = 75 } },
    { label = "Industry",        hash = 0x767DEB32, line = "both", desc = "Freight cars", needs = { rounds = 15 } },
    { label = "Appleseed",       hash = 0x8EAC625C, line = "both", desc = "The timber company's train", needs = { rounds = 8 } },
    { label = "Holiday",         hash = 0x124A1F89, line = "both", desc = "Dressed for Christmas", needs = { rounds = 3 } },
}

Config.WhistleDistance = 500.0   -- metres the ghost train's whistle carries to other players, fainter the further away

-- The conductor standing at each station (where: npcPosition in config/config_stations.lua)
Config.TrainStationNPCModel = "s_m_m_genconductor_01"
Config.TrainStationPromptKey = 0x760A9C6F -- G

-- Station Arrival Sound Configuration
-- Maps station IDs from Config.TrainStations to their sound event prefixes.
-- The script will append "_01" or "_02" randomly.
Config.StationArrivalSounds = {
    annesburg = "TRAIN_ARRIVAL_ANNESBURG",
    armadillo = "TRAIN_ARRIVAL_ARMADILLO",
    benedict = "TRAIN_ARRIVAL_BENEDICT_POINT",
    emerald = "TRAIN_ARRIVAL_EMERALD_RANCH", 
    flatneck = "TRAIN_ARRIVAL_FLATNECK_STATION",
    macfarlanes = "TRAIN_ARRIVAL_MACFARLANES_RANCH",
    rhodes = "TRAIN_ARRIVAL_RHODES_STATION",
    riggs = "TRAIN_ARRIVAL_RIGGS_STATION",
    saint_denis = "TRAIN_ARRIVAL_SAINT_DENIS",
    valentine = "TRAIN_ARRIVAL_VALENTINE",
    wallace = "TRAIN_ARRIVAL_WALLACE_STATION",
}

-- Station "Next Stop" Announcement Sound Configuration
-- Maps the ID of the *upcoming* station to its sound event prefix.
-- The script will append "_01" or "_02" randomly.
Config.StationNextSounds = {
    annesburg = "TRAIN_NEXT_ANNESBURG",
    armadillo = "TRAIN_NEXT_ARMADILLO",
    benedict = "TRAIN_NEXT_BENEDICT_POINT",
    emerald = "TRAIN_NEXT_EMERALD_RANCH",
    flatneck = "TRAIN_NEXT_FLATNECK_STATION",
    macfarlanes = "TRAIN_NEXT_MACFARLANES_RANCH",
    rhodes = "TRAIN_NEXT_RHODES_STATION",
    riggs = "TRAIN_NEXT_RIGGS_STATION",
    saint_denis = "TRAIN_NEXT_SAINT_DENIS",
    valentine = "TRAIN_NEXT_VALENTINE",
    wallace = "TRAIN_NEXT_WALLACE_STATION",
}

-- The routes. A run goes through the stops in this order, or the other way round, and starts over.
-- Stop names are the ids in config/config_stations.lua.
-- back = true: there and back. The stops are driven to the end of the list and then the same way home.
Config.JobStops = {
    east = {
        lemoyneconnector = {
            label = "Lemoyne Connector",
            stops = {"saint_denis", "valentine","rhodes"}
        },
        northconnector = {
            label = "North Connector",
            stops = { "flatneck", "riggs", "wallace", "bacchus", "annesburg", "saint_denis", "emerald", "valentine"}
        },
    },
    west = {
        newaustin = {
            label = "New Austin",
            stops = { "macfarlanes", "armadillo", "benedict" }
        },
    }
}
