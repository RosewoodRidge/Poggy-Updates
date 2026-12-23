--[[
    Poggy Mining - mines and their rocks

    A mine is a group of rocks that give the same ores. The script places each
    rock in the world itself, so they work on any map. A player holding a
    pickaxe walks up to a rock and swings at it.

      label   the name on the blip and in messages
      coords  where the mine's blip goes (leave it out for no blip)
      blip    show it on the map
      ores    what every rock in this mine gives. Each swing picks one of the
              ores the player's pickaxe can dig, by weight: an ore with weight
              30 comes up three times as often as one with weight 10. Ores the
              pickaxe cannot dig are skipped, so a weak pickaxe in a silver mine
              finds only the common ores listed there, and a rock with nothing
              the pickaxe can dig tells the player so.
      rocks   the rocks:
                coords  where it is (stand at it and use "my position")
                rot     its rotation in degrees (x, y, z)
                model   the rock model placed there, as a hash or a name.
                        0 places nothing: use it for a rock already in the world.

    Each rock gives Config.Mining.SwingsPerRock swings, then rests for
    Config.Mining.RestMinutes.

    Rocks are numbered by their place in their mine's list. Moving a rock is
    fine; adding new rocks at the end of a list is best.

    Two lists: Config.Mines, and Config.MineralMines at the bottom for the
    sulfur and nitrite sites. They work the same way; a mine can go in either.
]]

Config.Mines = {
    {
        label = "Annesburg Mine", coords = vector3(2772.07, 1403.28, 87.54), blip = true,
        ores = {
            { item = "coal",      weight = 35 },
            { item = "ironore",   weight = 30 },
            { item = "zincore",   weight = 15 },
            { item = "nickelore", weight = 15 },
            { item = "copperore", weight = 15 },
        },
        rocks = {
            { coords = vector3(2756.81, 1302.59, 69.42), rot = vector3(0.0, 0.0, 0.0),   model = 2053630201 },
            { coords = vector3(2760.18, 1309.37, 69.42), rot = vector3(0.0, 4.0, 57.0),  model = 2053630201 },
            { coords = vector3(2712.60, 1313.28, 69.35), rot = vector3(0.0, 0.0, 0.0),   model = 2053630201 },
            { coords = vector3(2720.65, 1378.03, 68.29), rot = vector3(0.0, 0.0, -52.0), model = 2053630201 },
            { coords = vector3(2724.09, 1388.94, 68.26), rot = vector3(0.0, 0.0, -110.0), model = 2053630201 },
            { coords = vector3(2747.41, 1415.57, 68.30), rot = vector3(0.0, 0.0, -41.0), model = 2053630201 },
            { coords = vector3(2770.05, 1375.26, 67.29), rot = vector3(0.0, 0.0, 7.0),   model = 2053630201 },
        },
    },
    {
        label = "Roanoke Ridge Diggings", coords = vector3(2320.0, 1440.0, 88.0), blip = true,
        ores = {
            { item = "coal",      weight = 35 },
            { item = "ironore",   weight = 30 },
            { item = "zincore",   weight = 15 },
            { item = "nickelore", weight = 15 },
        },
        rocks = {
            { coords = vector3(2349.03, 1402.03, 103.91), rot = vector3(0.0, 0.0, -58.0),     model = 2053630201 },
            { coords = vector3(2321.89, 1420.70, 93.99),  rot = vector3(-3.0, -21.0, -49.0),  model = 2053630201 },
            { coords = vector3(2317.90, 1442.61, 84.39),  rot = vector3(-14.0, 180.0, 53.0),  model = 2053630201 },
            { coords = vector3(2310.30, 1468.81, 82.05),  rot = vector3(0.0, 0.0, 0.0),       model = 2053630201 },
            { coords = vector3(2272.00, 1464.14, 83.30),  rot = vector3(-5.0, -8.0, 58.0),    model = 2053630201 },
            { coords = vector3(2411.80, 1752.29, 89.72),  rot = vector3(0.0, 0.0, 7.0),       model = 2053630201 },
        },
    },
    {
        label = "Elysian Cave", coords = vector3(2299.56, 1067.82, 83.17), blip = true,
        ores = {
            { item = "coal",      weight = 30 },
            { item = "ironore",   weight = 25 },
            { item = "copperore", weight = 20 },
            { item = "silverore", weight = 15 },
        },
        rocks = {
            { coords = vector3(2329.01, 1030.68, 76.83), rot = vector3(12.549, -1.725, 150.782), model = 2053630201 },
            { coords = vector3(2297.43, 1029.82, 79.75), rot = vector3(0.0, 0.0, -69.0),         model = 2053630201 },
            { coords = vector3(2292.84, 1067.97, 80.91), rot = vector3(0.0, 0.0, -69.0),         model = 2053630201 },
            { coords = vector3(2311.21, 1071.83, 86.58), rot = vector3(0.0, 0.0, 86.0),          model = 2053630201 },
        },
    },
    {
        label = "Gaptooth Breach", coords = vector3(-5671.82, -3751.10, -8.57), blip = true,
        ores = {
            { item = "coal",       weight = 30 },
            { item = "ironore",    weight = 25 },
            { item = "copperore",  weight = 20 },
            { item = "golden_nugget", weight = 12 },
        },
        rocks = {
            { coords = vector3(-5669.68, -3746.91, -9.29),  rot = vector3(18.0, -7.0, 146.0),       model = -245946243 },
            { coords = vector3(-5664.61, -3731.56, -14.52), rot = vector3(0.0, 0.0, 0.0),           model = -1870963401 },
            { coords = vector3(-5687.65, -3778.44, -6.14),  rot = vector3(0.0, 0.0, -151.0),        model = -132149719 },
            { coords = vector3(-5696.53, -3771.21, -0.56),  rot = vector3(-9.914, -15.289, 121.0),  model = -132149719 },
            { coords = vector3(-5676.96, -3825.47, -16.77), rot = vector3(-8.0, 0.0, -6.0),         model = -739424115 },
            { coords = vector3(-5675.98, -3848.76, -17.48), rot = vector3(-3.624, -6.979, 99.0),    model = -739424115 },
            { coords = vector3(-5564.35, -3895.07, -30.00), rot = vector3(4.0, -1.0, -38.0),        model = -739424115 },
        },
    },
    {
        label = "Tumbleweed Diggings", coords = vector3(-5978.0, -3165.0, -26.0), blip = true,
        ores = {
            { item = "coal",       weight = 30 },
            { item = "ironore",    weight = 25 },
            { item = "golden_nugget", weight = 15 },
        },
        rocks = {
            { coords = vector3(-5976.23, -3167.73, -26.19), rot = vector3(0.0, 0.0, 0.0),      model = -1870963401 },
            { coords = vector3(-5980.35, -3161.71, -27.25), rot = vector3(0.0, -54.0, 69.679), model = -1870963401 },
        },
    },
    {
        label = "Cholla Springs Platinum Diggings", coords = vector3(-4403.0, -2176.0, 44.0), blip = true,
        ores = {
            { item = "coal",        weight = 30 },
            { item = "nickelore",   weight = 25 },
            { item = "silverore",   weight = 12 },
            { item = "platinumore", weight = 8 },
        },
        rocks = {
            { coords = vector3(-4415.57, -2190.53, 39.07), rot = vector3(-15.0, 0.0, 0.0),  model = -1870963401 },
            { coords = vector3(-4413.02, -2196.01, 39.76), rot = vector3(0.0, -63.0, 0.0),  model = -1870963401 },
            { coords = vector3(-4390.63, -2156.77, 49.14), rot = vector3(0.0, 0.0, 23.786), model = -1870963401 },
            { coords = vector3(-4395.88, -2159.84, 47.75), rot = vector3(0.0, 0.0, 44.086), model = -1870963401 },
        },
    },
    {
        label = "Big Valley Cave", coords = vector3(-2360.22, 112.05, 216.58), blip = true,
        ores = {
            { item = "coal",      weight = 30 },
            { item = "ironore",   weight = 25 },
            { item = "nickelore", weight = 20 },
            { item = "silverore", weight = 15 },
        },
        rocks = {
            { coords = vector3(-2336.22, 107.25, 222.23), rot = vector3(36.51, 10.025, 112.011),   model = 466517815 },
            { coords = vector3(-2350.45, 112.65, 217.57), rot = vector3(-14.199, 12.048, 34.011),  model = 466517815 },
            { coords = vector3(-2367.09, 110.62, 216.46), rot = vector3(-9.937, 6.914, -33.989),   model = 466517815 },
            { coords = vector3(-2370.15, 115.86, 216.36), rot = vector3(-9.937, 6.914, -154.989),  model = 466517815 },
        },
    },
    {
        label = "Big Valley Ridge", coords = vector3(-2136.0, 86.0, 249.0), blip = true,
        ores = {
            { item = "coal",      weight = 35 },
            { item = "ironore",   weight = 30 },
            { item = "zincore",   weight = 15 },
            { item = "copperore", weight = 15 },
        },
        rocks = {
            { coords = vector3(-2124.49, 54.46, 258.21),  rot = vector3(36.922, -2.747, -77.571), model = 715825413 },
            { coords = vector3(-2121.12, 70.26, 256.44),  rot = vector3(-23.0, -172.0, -18.0),    model = 715825413 },
            { coords = vector3(-2147.13, 84.81, 249.64),  rot = vector3(-15.0, -179.0, -15.0),    model = 715825413 },
            { coords = vector3(-2153.61, 99.12, 243.01),  rot = vector3(38.452, 2.137, -15.0),    model = 715825413 },
            { coords = vector3(-2133.46, 119.25, 237.34), rot = vector3(0.0, 0.0, 0.0),           model = 715825413 },
        },
    },
    {
        label = "Little Creek Diggings", coords = vector3(-2706.0, 704.0, 176.0), blip = true,
        ores = {
            { item = "coal",      weight = 35 },
            { item = "ironore",   weight = 25 },
            { item = "nickelore", weight = 20 },
            { item = "zincore",   weight = 15 },
        },
        rocks = {
            { coords = vector3(-2663.84, 700.14, 182.53), rot = vector3(-37.0, 0.0, 0.0),      model = 715825413 },
            { coords = vector3(-2674.61, 699.31, 180.40), rot = vector3(20.0, 44.0, 0.0),      model = 715825413 },
            { coords = vector3(-2713.97, 728.46, 175.33), rot = vector3(0.0, 29.0, 0.0),       model = 715825413 },
            { coords = vector3(-2714.82, 717.05, 170.13), rot = vector3(4.996, 23.459, -54.0), model = 715825413 },
            { coords = vector3(-2726.83, 703.49, 173.40), rot = vector3(3.376, 1.605, -42.0),  model = 715825413 },
            { coords = vector3(-2726.20, 700.21, 176.36), rot = vector3(2.0, -170.0, -11.0),   model = 715825413 },
            { coords = vector3(-2719.29, 681.03, 174.88), rot = vector3(0.0, 4.0, -50.0),      model = 715825413 },
        },
    },
    {
        -- Single rocks out in the country: no blip, found by exploring.
        label = "Outcrop", blip = false,
        ores = {
            { item = "coal",      weight = 35 },
            { item = "ironore",   weight = 30 },
            { item = "copperore", weight = 20 },
        },
        rocks = {
            { coords = vector3(2326.82, -1514.46, 41.22), rot = vector3(0.0, 0.0, 0.0),              model = 606505868 },
            { coords = vector3(-1385.02, 1188.77, 221.29), rot = vector3(-6.85, -60.304, 87.107),    model = -1870963401 },
            { coords = vector3(-1515.40, 739.08, 124.90), rot = vector3(3.0, 140.0, -5.981),         model = 715825413 },
            { coords = vector3(366.27, -16.37, 99.06),    rot = vector3(37.191, -11.45, -164.818),   model = 606505868 },
            { coords = vector3(324.21, 1717.24, 165.99),  rot = vector3(-7.448, -126.889, -164.818), model = 606505868 },
            { coords = vector3(836.63, 1929.14, 258.62),  rot = vector3(0.0, 0.0, -5.503),          model = 2053630201 },
        },
    },
}

-- ============================================================================
--  Sulfur and nitrite
-- ============================================================================
--  The same kind of list as Config.Mines, with one more setting on an ore:
--      minTier  the weakest pickaxe tier that digs this ore. Only used while no
--               pickaxe lists the ore under its yield (Config.Pickaxes in
--               config.lua); the pickaxe then digs it as well as its best ore.
--               Once any pickaxe lists the ore, the yields decide.
--  To close a site, remove it here.
Config.MineralMines = {
    {
        label = "Annesburg Sulfur Seam", coords = vector3(2739.42, 1348.13, 67.10), blip = true,
        ores = {
            { item = "sulfur", weight = 65, minTier = 1 },
            { item = "coal", weight = 35 },
        },
        rocks = {
            { coords = vector3(2728.18, 1332.55, 69.05), rot = vector3(0.0, 0.0, 0.0), model = 2053630201 },
            { coords = vector3(2739.42, 1348.13, 67.50), rot = vector3(0.0, 0.0, 0.0), model = 2053630201 },
            { coords = vector3(2738.44, 1355.15, 67.60), rot = vector3(0.0, 0.0, 0.0), model = 2053630201 },
        },
    },
    {
        label = "Gaptooth Sulfur Pit", coords = vector3(-5662.59, -3722.07, -15.49), blip = true,
        ores = {
            { item = "sulfur", weight = 65, minTier = 1 },
            { item = "coal", weight = 35 },
        },
        rocks = {
            { coords = vector3(-5662.59, -3722.07, -15.49), rot = vector3(0.0, 0.0, 0.0), model = -2000693440 },
        },
    },
    {
        label = "Annesburg Nitrite Seam", coords = vector3(2760.92, 1395.10, 67.77), blip = true,
        ores = {
            { item = "nitrite", weight = 65, minTier = 1 },
            { item = "coal", weight = 35 },
        },
        rocks = {
            { coords = vector3(2761.92, 1387.35, 67.80), rot = vector3(0.0, 0.0, 0.0), model = 2053630201 },
            { coords = vector3(2760.92, 1395.10, 68.20), rot = vector3(0.0, 0.0, 0.0), model = 2053630201 },
            { coords = vector3(2760.99, 1399.00, 68.10), rot = vector3(0.0, 0.0, 0.0), model = 2053630201 },
        },
    },
    {
        label = "Tumbleweed Nitrite Cave", coords = vector3(-5957.49, -3178.13, -23.32), blip = true,
        ores = {
            { item = "nitrite", weight = 65, minTier = 1 },
            { item = "coal", weight = 35 },
        },
        rocks = {
            { coords = vector3(-5957.49, -3178.13, -23.32), rot = vector3(-6.85, -60.304, 87.107), model = -1870963401 },
            { coords = vector3(-5960.26, -3191.11, -22.30), rot = vector3(0.0, 0.0, 0.0), model = -1870963401 },
            { coords = vector3(-5968.80, -3171.35, -25.15), rot = vector3(0.0, 0.0, 0.0), model = -1870963401 },
        },
    },
}
