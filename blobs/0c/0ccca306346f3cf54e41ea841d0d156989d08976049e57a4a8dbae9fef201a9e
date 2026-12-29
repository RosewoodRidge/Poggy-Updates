-- A conductor's career: ranks, what each one opens, bonuses and achievements. And the water a train
-- needs, and its coal. Everything is counted by the server, per character.
--
-- `needs`, for ranks and for trains (Config.TrainModelOptions):
--   rounds = 10              full rounds in all
--   lemoyneconnector = 5     full rounds of that route, both ways round added together
--   bothWays = true          ... with at least one each way round, for the routes named
--   rank = 3                 that rank
Config.Career = {
    Enabled = true,        -- false: every route and train is open to every conductor, and nothing is counted
    StaffOpen = true,      -- Config.Job.Group may take anything out. Their rounds are still counted
    OpenWithOthers = true, -- a route above a conductor's rank is open to them while somebody who may drive it is out on
                           -- it, and is the one offered first. Not one that staff closed to them

    -- The rank is the job's grade. It goes up by itself, and is never lowered: a conductor who was given
    -- a higher grade by hand has what that grade opens
    Ranks = {
        [0] = { title = "Junior Conductor", fare = 0.20, opens = { "lemoyneconnector" } },
        [1] = { title = "Conductor", fare = 0.22, opens = { "newaustin" }, pay = 15,
            needs = { lemoyneconnector = 5, bothWays = true } },
        [2] = { title = "Senior Conductor", fare = 0.25, opens = { "northconnector" }, pay = 30,
            needs = { lemoyneconnector = 15, newaustin = 10, bothWays = true } },
        [3] = { title = "Master Conductor", fare = 0.30, opens = {}, pay = 100,
            needs = { lemoyneconnector = 25, newaustin = 20, northconnector = 20, bothWays = true } },
    },

    FirstRound = { lemoyneconnector = 5, newaustin = 8, northconnector = 15 },   -- dollars, once for each way round
    RoundPay   = { lemoyneconnector = 1, newaustin = 2, northconnector = 4 },    -- dollars for every full round
    CleanShare = 0.5,      -- a round without a single fine pays this much more of RoundPay

    -- A free train: no stops to make, no clock, no fares. The water and the speed limits stay
    FreeRank = 3,
    FreeAwayMinutes = 20,      -- away from it this long and it goes back to the yard
    FreeRecallMinutes = 5,     -- when another conductor wants the line for a route, how long a free train may still use it

    -- stat: stops, carried, miles, rounds, clean (rounds without a fine), ways (routes finished, each way
    -- round counts), towers (different water towers used), shift (rounds in one run)
    Achievements = {
        { id = "first_stop",  label = "All Aboard",         desc = "Bring a train in at its first stop",        stat = "stops",   need = 1,    pay = 1 },
        { id = "clean_1",     label = "By the Book",        desc = "A full round without a fine",               stat = "clean",   need = 1,    pay = 2 },
        { id = "shift_3",     label = "Long Haul",          desc = "Three full rounds in one run",              stat = "shift",   need = 3,    pay = 8 },
        { id = "carried_250", label = "Full House",         desc = "Carry 250 passengers",                      stat = "carried", need = 250,  pay = 5 },
        { id = "towers_5",    label = "Thirsty Work",       desc = "Take water at 5 different towers",          stat = "towers",  need = 5,    pay = 5 },
        { id = "miles_100",   label = "Hundred Miles",      desc = "Drive 100 miles",                           stat = "miles",   need = 100,  pay = 10 },
        { id = "clean_10",    label = "Steady Hand",        desc = "10 full rounds without a fine",             stat = "clean",   need = 10,   pay = 10 },
        { id = "carried_1000", label = "People Mover",      desc = "Carry 1,000 passengers",                    stat = "carried", need = 1000, pay = 15 },
        { id = "ways_6",      label = "Every Rail",         desc = "Finish every route, each way round",        stat = "ways",    need = 6,    pay = 20 },
        { id = "towers_13",   label = "Knows Every Spout",  desc = "Take water at all 13 towers",               stat = "towers",  need = 13,   pay = 20 },
        { id = "miles_500",   label = "Iron Road",          desc = "Drive 500 miles",                           stat = "miles",   need = 500,  pay = 30 },
        { id = "carried_5000", label = "The Whole Country", desc = "Carry 5,000 passengers",                    stat = "carried", need = 5000, pay = 40 },
        { id = "clean_50",    label = "Not a Scratch",      desc = "50 full rounds without a fine",             stat = "clean",   need = 50,   pay = 40 },
        { id = "rounds_100",  label = "Century",            desc = "100 full rounds",                           stat = "rounds",  need = 100,  pay = 50 },
    },
}

-- Water. A steam engine drinks it: the glass on the dashboard shows what is left. A stop under a water
-- tower fills it for nothing; every station fills what is missing for a small price.
Config.Water = {
    Enabled = true,
    Miles = 6.0,               -- how far a full tank goes
    StationFill = true,        -- false: only the towers give water
    Price = 0.01,              -- dollars for each hundredth of a tank at a station
    Low = 25,                  -- hundredths left at which the conductor is warned
    EmptySpeed = 4.5,          -- metres a second with nothing left (about 10 mph): slow, never stranded
    Reach = 14.0,              -- metres along the rails from the spout, for the engine or its tender
    Seconds = 12,              -- to fill an empty tank at a tower
    Marker = { Color = { 60, 140, 255, 190 }, Size = 9.0, Height = 2.5, ShowDistance = 300.0 },

    -- The spouts, where they hang over the rails. Taken from the game's own map: these are all
    -- there are
    Towers = {
        { id = "flatneck",    name = "Flatneck",         at = vector3(-325.3, -342.1, 88.0) },
        { id = "riggs",       name = "Riggs",            at = vector3(-1112.6, -571.7, 81.5) },
        { id = "wallace",     name = "Wallace",          at = vector3(-1299.9, 422.6, 94.4) },
        { id = "cumberland",  name = "Cumberland",       at = vector3(-1063.4, 597.6, 93.5) },
        { id = "brandywine",  name = "Brandywine",       at = vector3(2549.1, 2182.0, 167.0) },
        { id = "annesburg",   name = "Annesburg",        at = vector3(2998.8, 1402.7, 43.5) },
        { id = "vanhorn",     name = "Van Horn",         at = vector3(2897.0, 651.3, 57.5) },
        { id = "saint_denis", name = "Saint Denis",      at = vector3(2601.2, -1477.2, 45.9) },
        { id = "rhodes",      name = "Rhodes",           at = vector3(1196.1, -1280.8, 75.5) },
        { id = "dewberry",    name = "Dewberry Creek",   at = vector3(983.4, -924.1, 66.4) },
        { id = "kerosene",    name = "the oil fields",   at = vector3(564.4, 662.6, 114.4) },
        { id = "valentine",   name = "Valentine",        at = vector3(-154.0, 640.6, 112.2) },
        { id = "armadillo",   name = "Armadillo",        at = vector3(-3749.3, -2619.7, -14.0) },
    },
}

-- Coal. Off: the engine never needs any, and the dashboard is as it always was. On: the engine burns coal while it
-- rolls, and a conductor has to bring it. They stand on top of the coal car behind the engine, where a prompt opens a
-- small window to put it in. A firebox beside the dashboard shows the fire and how much is left.
-- With the settings here a round of the Heartlands or Lemoyne takes about 7, a middling one 10 to 14, the longest 17 to 23.
Config.Coal = {
    Enabled = false,
    Item = "coal",             -- the item, as your inventory spells it
    Minutes = 2.0,             -- how long one lasts. Only while the train moves: nothing burns at a stop
    Holds = 25,                -- how many the coal car takes
    StartWith = 5,             -- how many are in it when a train comes out
    Low = 4,                   -- how many are left when the conductor is warned
    EmptySpeed = 4.5,          -- metres a second with none left (about 10 mph): slow, never stranded
    Shovel = true,             -- the conductor shovels for a moment, if the train stands still
    Key = 0xE30CD707,          -- R
}
