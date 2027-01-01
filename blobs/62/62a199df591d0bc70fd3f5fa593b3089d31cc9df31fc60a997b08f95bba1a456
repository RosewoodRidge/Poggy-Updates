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

-- Cargo work. In the station conductor's window a conductor chooses Passenger or Cargo. Cargo has a train of its own,
-- the freight train below: it takes goods from one station to another, the conductor carries them from the flat car to
-- the drop-off by hand, and the next delivery follows by itself, for as long as they like. The way there and the
-- switches come from the routes further down.
Config.Cargo = {
    Enabled = true,          -- false = no cargo work. The freight train then drives passenger routes like the others
    Train = 0x8EAC625C,      -- the freight train: a hash from Config.TrainModelOptions. While cargo is on, it does nothing else
    Car = "privateflatcar01x", -- the car the goods stand on: the first one of this model behind the engine

    Pieces = { 3, 6 },       -- goods in one delivery, at least and at most (6 is the most the car takes)
    PerPiece = 0.75,         -- dollars for each piece carried to the drop-off
    PerMile = 0.25,          -- and for each piece, for every mile it was taken
    MaxMiles = 9.0,          -- no delivery goes further than this. A station with nothing nearer offers its nearest
    UnloadMinutes = 8,       -- minutes to carry everything over. What is still on the train then is not paid
    BlipColour = "BLIP_MODIFIER_MP_COLOR_21", -- a freight train on the map is blue. "" = like the other trains

    -- The other kind of cargo work: straight through to a station far away, on one line from here to there. The
    -- conductor picks the first; after each delivery the next is drawn at random
    LongHaul = {
        Enabled = true,
        Stations = 3,        -- how many stations away at least. Where nothing is that far: the farthest there is
        PerPiece = 2.20,     -- dollars for each piece carried to the drop-off
        PerMile = 1.15,      -- and for each piece, for every mile it was taken
    },

    -- Carrying is a game of balance: the goods lean, and a tap of Q or E pulls them level again. Who walks calmly and does
    -- nothing mostly gets there with normal pay. What is dropped is picked up again and pays less; dropped twice it is
    -- broken and pays nothing. Nobody ever loses money they already have
    Balance = {
        Enabled = true,      -- false = goods are only carried, as before
        Strength = 1.0,      -- how restless they are: 0.7 is easy, 1.3 is hard
        Excellent = 0.10,    -- added to the pay of a piece carried well: 0.10 is a tenth
        Perfect = 0.25,      -- and of one carried perfectly
        WholeLoad = 0.10,    -- on top, for the pay of the whole delivery, when every piece was perfect
        Dropped = 0.25,      -- taken off the pay of a piece that was dropped once
    },

    LeaveReach = 5.0,        -- metres from the drop-off at which a piece can be put down

    Solid = true,            -- the cargo is solid: nobody walks through it. false if it ever pushes players about on a moving train
    ShowOnTrain = true,      -- true: the goods stand on the car the whole way. false: only while it stands at the station
    Key = 0xCEFD9220,        -- E: pick up, put down

    -- What there is to deliver. Each delivery is one kind, chosen at random. Any of the game's props: what is
    -- broader than a person can hold looks wrong. label: what the conductor reads. wobble: how restless it is in the arms,
    -- 1.0 is a crate (leave it out for our own guess)
    Goods = {
        { model = "p_basketapple01x",  label = "baskets of apples" },
        { model = "p_basketorange01x", label = "baskets of oranges" },
        { model = "p_crate01x_var02",  label = "crates" },
        { model = "p_milkcan03x",      label = "milk cans" },
        { model = "p_oildrum03x",      label = "oil drums" },
        { model = "p_sack_01x",        label = "sacks" },
        { model = "p_chair12x",        label = "chairs" },
    },

    -- What else is on the flat cars, only to look at: up to 14 of these kinds, mixed anew for every train. stack: how many
    -- may stand on top of each other. tall: how high such a box looks, in metres, if a stack of your own has gaps in it (the
    -- game reports some boxes higher than they are). Leave the list empty for bare cars
    Extras = {
        { model = "p_crate02x" },
        { model = "p_crate17x" },
        { model = "p_crate012x" },
        { model = "p_cratebrand02x" },
        { model = "p_cratecanvase01x" },
        { model = "p_cratecover04x" },
        { model = "p_cratecover06x" },
        { model = "p_cratecover09x" },
        { model = "p_static_cratesack01" },
        { model = "p_crate01x", stack = 2 },
        { model = "p_crate05x", stack = 2 },
        { model = "p_crate06x", stack = 2 },
        { model = "p_crate15x", stack = 2 },
        { model = "p_cratebrand01x", stack = 2 },
        { model = "p_whiskeycrate01x", stack = 2 },
        { model = "p_cottonbale_03a", stack = 2 },
        { model = "p_haybale03x", stack = 2 },
        { model = "p_barrel02x" },
        { model = "p_barrel03x" },
        { model = "p_barrel04x" },
        { model = "p_barrel06x" },
        { model = "p_barrel11x" },
        { model = "p_barrel_cor01x" },
        { model = "p_barrelsalt01x" },
        { model = "p_barrelapples01x" },
        { model = "p_barrelpotatoes01x" },
        { model = "p_group_barrel06x" },
        { model = "p_floursackstack02x" },
        { model = "p_floursack05x" },
        { model = "p_trunk01x" },
        { model = "p_trunk02x" },
        { model = "p_trunkset01x" },
        { model = "p_lumber13x_stack_01a" },
    },

    -- What they are carried to. One of these stands at the drop-off while a delivery is on its way there
    DropOffs = {
        "p_barrel08x",
        "p_group_n_grocery_crate19x",
        "p_postaltrolley01x",
        "mp009_p_mp_veh_mailservice01x",
    },

    -- Where that is, at each station: x, y, the height of the floor, and the way it faces. A station that is not here
    -- gets no deliveries. In game, staff can stand on a better place and type /cargoplace
    Places = {
        saint_denis = vector4(2692.35, -1457.83, 44.80, 25.0),
        emerald     = vector4(1524.97, 436.74, 89.68, 85.0),
        valentine   = vector4(-174.11, 626.73, 113.03, 50.2),
        riggs       = vector4(-1096.35, -577.93, 81.20, 326.4),
        wallace     = vector4(-1301.69, 409.16, 94.38, 58.8),
        flatneck    = vector4(-337.00, -356.18, 87.02, 206.9),
        annesburg   = vector4(2949.98, 1286.32, 42.70, 63.4),
        bacchus     = vector4(574.12, 1685.62, 186.78, 141.4),
        rhodes      = vector4(1230.30, -1307.28, 74.91, 320.7),
        macfarlanes = vector4(-2493.22, -2425.96, 59.60, 290.8),
        armadillo   = vector4(-3744.78, -2604.64, -14.24, 267.7),
        benedict    = vector4(-5230.90, -3461.42, -22.42, 269.4),
        blackwater  = vector4(-882.05, -1238.51, 43.15, 269.8),     -- Spooni's Railroad
        manzanita   = vector4(-1945.67, -1599.50, 115.70, 275.6),
        tumbleweed  = vector4(-5574.53, -2855.57, -2.87, 245.9),    -- Poggy Railroad
        colter      = vector4(-1377.61, 2322.81, 306.25, 182.5),
    },
}

-- Robbing the freight train. Only a train on cargo work that stands still away from the stations. Anybody but its
-- conductors and the law on duty can search its three flat cars. The goods to deliver and the conductor's pay are never
-- touched. Off from the start: it needs players who are the law.
Config.Robbery = {
    Enabled = false,
    MinLaw = 2,                    -- lawmen on duty, or no car can be searched. 0 = always
    SearchSeconds = { 20, 45 },    -- how long a car takes, at least and at most: drawn anew each time
    AlertSeconds = 10,             -- into the first search, the law is told where the train is. Once for each train
    WaitMinutes = 120,             -- until the same conductor's next train is worth robbing, and until the same robber may rob another

    -- One stands on one of the three cars. Only the conductors know which, and they hold the key
    Strongbox = {
        money = { 15, 30 },        -- dollars in it
        keySeconds = 5,            -- opening it with the key
        forceSeconds = 60,         -- and without
        forcedKeeps = 50,          -- percent of the money that is left when it was forced
    },

    -- What is on each car. money: dollars. items: each one is rolled for by itself; chance: percent. An item your
    -- inventory does not have is left out
    Cars = {
        {   -- the first: freight
            money = { 1, 3 },
            items = {
                { item = "apple", count = { 3, 8 }, chance = 60 },
                { item = "bandage", count = { 1, 3 }, chance = 40 },
                { item = "cigar", count = { 2, 5 }, chance = 40 },
                { item = "ammorevolvernormal", count = { 4, 10 }, chance = 50 },
            },
        },
        {   -- the second: crates and barrels
            money = { 1, 3 },
            items = {
                { item = "gunoil", count = { 2, 5 }, chance = 60 },
                { item = "moonshine", count = { 1, 2 }, chance = 40 },
                { item = "golden_nugget", count = { 2, 5 }, chance = 50 },
            },
        },
        {   -- the third: passengers' trunks
            money = { 3, 6 },
            items = {
                { item = "pocket_watch_silver", count = 1, chance = 35 },
                { item = "goldring", count = 1, chance = 30 },
                { item = "pearl", count = { 1, 2 }, chance = 30 },
            },
        },
    },

    Key = 0xCEFD9220,              -- E: search, open, stop
    KeyKey = 0x760A9C6F,           -- G, held: a conductor hands over the key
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
