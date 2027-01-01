Config = {}

-- true prints every step of a trip in the F8 console. When a coach does not come, the reason is
-- printed there whatever this is set to.
Config.Debug = false

-- ---------------------------------------------------------------------------
--  Fares
-- ---------------------------------------------------------------------------
-- The fare is (Start + PerKilometre x kilometres of road) x the coach's own `fare`.
Config.Fare = {
    Charge       = true,        -- false: every ride is free
    Currency     = "cash",
    Start        = 0.25,
    PerKilometre = 0.20,
}

-- Paid extras while riding. Fare: what it costs, times the fare of the trip. 0.5 is half as much
-- again. The passenger sees the price before paying. Free when rides are free.
Config.Hurry = {                -- "Step on it": the driver goes faster for the rest of the way
    Allowed = true,
    Fare    = 0.5,
    Speed   = 1.5,              -- times the coach's own `speed`
    Key     = "INPUT_CONTEXT_A",        -- Space, held
}
-- "Skip the ride": faster than the rest of the way, but not at once. The way is drawn on an old map, and every so often the
-- coach is seen further along the road. Nobody else sees it until it is there. Fare is for the whole way: the closer they
-- are, the less it costs.
Config.Skip = {
    Allowed = true,
    Fare    = 2.0,
    Instant = false,            -- true: none of that. A black screen, and they are there at once
    Time    = 0.5,              -- how long it takes, times what the rest of the way takes at the coach's full `speed`
    LongTrips = 150,            -- seconds. What takes longer than this is shortened, the longer the more: 5 minutes become a little
                                -- over 4, 12 become about 6 and a half. 0: never shortened
    Longest = 480,              -- seconds. No skipped ride takes longer than this. 0: no limit
    Views   = true,             -- false: only the map, never the coach on the road
    Paper   = true,             -- the map as old paper and dark ink, like Poggy Police's Ledger. false: the server's Poggy theme
    Music   = { "trail1.mp3", "trail2.mp3", "trail3.mp3" },        -- in ui/, played in any order. {}: none
    Volume  = 0.2,              -- 0 to 1
    Key     = "INPUT_CONTEXT_B",        -- F, held
}

-- ---------------------------------------------------------------------------
--  The trip
-- ---------------------------------------------------------------------------
Config.Pace          = 2.7      -- metres a second on an ordinary ride, for a coach whose `speed` is 9. Quicker coaches are a little
                                -- quicker. Horses left alone walk at about 2
Config.ShortestTrip  = 250.0    -- metres of road. Nearer than this, the driver says to walk
Config.WaitSeconds   = 60       -- how long it waits for its passenger. Nobody aboard: the fare is given back
Config.FriendSeconds = 6        -- how long it still waits once the passenger sits, so friends can climb in
Config.WaitWhenOff   = 30       -- how long it waits on the road when the passenger steps down

-- Riding to the marker a player put on their own map.
Config.Marker = {
    Allowed          = true,
    FurthestFromRoad = 400.0,   -- metres. The coach stops at the road nearest the marker
}

-- ---------------------------------------------------------------------------
--  The posts
-- ---------------------------------------------------------------------------
-- coords: where the man stands and which way he faces. The coach appears on the road nearest him, so
-- keep him about 6 metres from the middle of it; stop = vector4(...) puts the coach somewhere else.
-- blip = false leaves a post off the map.
-- man = "model" gives a post its own man.
Config.Posts = {
    { id = "saint_denis",   label = "Saint Denis",        coords = vector4(2653.38, -1460.49, 45.25, 274.63), stop = vector4(2658.26, -1458.71, 45.25, 3.78), man = "cs_cornwalltrainconductor" },
    { id = "rhodes",        label = "Rhodes",             coords = vector4(1387.15, -1323.93, 76.83, 100.8), stop = vector4(1383.10, -1319.60, 76.30, 120.0) },
    { id = "emerald_ranch", label = "Emerald Ranch",      coords = vector4(1518.14, 445.00, 89.07, 88.7) },
    { id = "van_horn",      label = "Van Horn",           coords = vector4(2956.38, 556.96, 43.67, 263.7) },
    { id = "annesburg",     label = "Annesburg",          coords = vector4(2918.38, 1268.16, 43.54, 69.7) },
    { id = "valentine",     label = "Valentine",          coords = vector4(-194.18, 644.98, 112.38, 60.3) },
    { id = "flatneck",      label = "Flatneck Station",   coords = vector4(-350.93, -350.84, 86.36, 81.6) },
    { id = "wallace",       label = "Wallace Station",    coords = vector4(-1292.23, 394.22, 94.08, 217.6) },
    { id = "strawberry",    label = "Strawberry",         coords = vector4(-1747.90, -398.30, 155.06, 147.0) },
    { id = "blackwater",    label = "Blackwater",         coords = vector4(-858.67, -1337.77, 43.46, 269.76) },
    { id = "macfarlanes",   label = "MacFarlane's Ranch", coords = vector4(-2490.20, -2408.60, 59.40, 301.0) },
    { id = "armadillo",     label = "Armadillo",          coords = vector4(-3725.48, -2612.75, -14.23, 267.0) },
    { id = "tumbleweed",    label = "Tumbleweed",         coords = vector4(-5525.46, -3060.16, -2.90, 166.0) },
    { id = "benedict",      label = "Benedict Point",     coords = vector4(-5247.15, -3477.74, -22.71, 84.8) },
}

-- ---------------------------------------------------------------------------
--  The coaches
-- ---------------------------------------------------------------------------
-- seats: the seats passengers may take, best first. 0 is beside the driver, 1 to 4 are behind him.
-- fare: times the ordinary fare. speed: metres a second at full speed, before Config.Hurry.Speed. An ordinary ride goes
-- at Config.Pace.
Config.Coaches = {
    { id = "buggy",      model = "buggy01",        label = "Open Buggy",       about = "One seat, beside the driver",       seats = { 0 },             fare = 0.8, speed = 9.5 },
    { id = "hooded",     model = "buggy02",        label = "Hooded Buggy",     about = "One seat, out of the rain",         seats = { 0 },             fare = 0.9, speed = 9.5 },
    { id = "carriage",   model = "coach6",         label = "Open Carriage",    about = "Two seats with a view",             seats = { 1, 2 },          fare = 1.1, speed = 9.5 },
    { id = "town",       model = "coach4",         label = "Town Coach",       about = "Small and closed, for two",         seats = { 1, 2 },          fare = 1.2, speed = 9.5 },
    { id = "private",    model = "coach5",         label = "Private Coach",    about = "Plain black, nobody looks twice",   seats = { 1, 2 },          fare = 1.3, speed = 9.5 },
    { id = "openstage",  model = "stagecoach003x", label = "Open Stage",       about = "Four seats, no walls",              seats = { 1, 2, 3, 4 },    fare = 1.0, speed = 9.0 },
    { id = "country",    model = "stagecoach005x", label = "Country Stage",    about = "Four seats under a roof",           seats = { 1, 2, 3, 4 },    fare = 1.1, speed = 9.0 },
    { id = "excursion",  model = "stagecoach006x", label = "Excursion Coach",  about = "Canvas sides, for a party of four", seats = { 1, 2, 3, 4 },    fare = 1.2, speed = 9.0 },
    { id = "stagecoach", model = "stagecoach001x", label = "Stagecoach",       about = "Four inside, one up front",         seats = { 1, 2, 3, 4, 0 }, fare = 1.2, speed = 9.0 },
    { id = "canvas",     model = "stagecoach002x", label = "Overland Stage",   about = "Built for the long roads",          seats = { 1, 2, 3, 4, 0 }, fare = 1.3, speed = 9.0 },
    { id = "mail",       model = "coach2",         label = "Mail Coach",       about = "The fast one: it keeps to time",    seats = { 1, 2, 3, 4, 0 }, fare = 1.5, speed = 10.5 },
    { id = "grand",      model = "coach3",         label = "Grand Coach",      about = "Glass windows and brass lamps",     seats = { 1, 2, 3, 4 },    fare = 2.0, speed = 9.5 },
}

-- Pictures of the coaches on the screen, shown straight from RedLookup's picture site: nothing is
-- downloaded or stored on your server. false: names only.
Config.Pictures   = true
Config.PictureUrl = "https://img.redlookup.com/vehicles/512/{model}.webp"

-- ---------------------------------------------------------------------------
--  Looks and keys
-- ---------------------------------------------------------------------------
Config.Man    = "s_m_m_coachtaxidriver_01"      -- the man at a post
Config.Driver = "s_m_m_coachtaxidriver_01"      -- the driver on the coach
Config.Horse  = "a_c_horse_shire_darkbay"       -- only used when the game brings a coach without its team

Config.TalkDistance = 2.5                       -- metres from the man
Config.Key          = "INPUT_CONTEXT_X"         -- R: talk, climb aboard, and hold to stop the coach

Config.Blip = {
    Show   = true,
    Sprite = "blip_ambient_coach",
    Scale  = 0.2,
}
