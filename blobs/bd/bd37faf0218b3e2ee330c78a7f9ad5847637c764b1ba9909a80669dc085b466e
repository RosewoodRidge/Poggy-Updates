--[[
    Poggy Mining - forge recipes

    What a forge makes. The ingredients are taken from the forge's own storage:
    a player puts ore, coal and wood in the forge first, then picks a recipe.
    The finished items wait in the same storage.

      id          a short name for the recipe. Never reuse one for another
                  recipe while a batch of it may be in a fire.
      category    "bars" or "tools": which page of the forge it is on
      output      the item made, and how many one batch makes
      ingredients what one batch uses
      seconds     how long one batch takes. Several batches run one after
                  another, and carry on while the player is away.
      licence     true: only players allowed by Config.Forge.LicenceJobs /
                  LicenceItem may make it
      jobs        only players with one of these jobs may make it, e.g.
                  { "blacksmith" }. It takes the place of the licence. Leave it
                  out: everyone (or whoever has the licence).
      trade       who that is, in words, for the line players see when they may
                  not: trade = "a blacksmith" gives "Only a blacksmith can make this."

    Labels come from your items table, so they are never written here.
]]

Config.Recipes = {
    -- Bars: three ore and one coal for the fire ----------------------------
    {
        id = "iron_bar", category = "bars", seconds = 5,
        output = { item = "ironbar", qty = 1 },
        ingredients = { { item = "ironore", qty = 3 }, { item = "coal", qty = 1 } },
    },
    {
        id = "copper_bar", category = "bars", seconds = 8,
        output = { item = "copperbar", qty = 1 },
        ingredients = { { item = "copperore", qty = 3 }, { item = "coal", qty = 1 } },
    },
    {
        id = "steel_bar", category = "bars", seconds = 12,
        output = { item = "steelbar", qty = 1 },
        ingredients = { { item = "ironore", qty = 3 }, { item = "nickelore", qty = 1 }, { item = "coal", qty = 1 } },
    },
    {
        id = "blacksteel_bar", category = "bars", seconds = 20,
        output = { item = "blacksteelbar", qty = 1 },
        ingredients = {
            { item = "steelbar", qty = 2 }, { item = "zincore", qty = 1 }, { item = "nickelore", qty = 1 },
            { item = "coal", qty = 1 },
        },
    },

    -- Pickaxes: bars for the head, wood for the handle --------------------
    {
        id = "iron_pickaxe", category = "tools", seconds = 20, licence = true,
        output = { item = "pickaxe_iron", qty = 1 },
        ingredients = { { item = "ironbar", qty = 2 }, { item = "wood", qty = 2 } },
    },
    {
        id = "copper_pickaxe", category = "tools", seconds = 25, licence = true,
        output = { item = "pickaxe_copper", qty = 1 },
        ingredients = { { item = "copperbar", qty = 3 }, { item = "wood", qty = 2 } },
    },
    {
        id = "steel_pickaxe", category = "tools", seconds = 30, licence = true,
        output = { item = "pickaxe_steel", qty = 1 },
        ingredients = { { item = "steelbar", qty = 3 }, { item = "wood", qty = 2 } },
    },
    {
        id = "blacksteel_pickaxe", category = "tools", seconds = 40, licence = true,
        output = { item = "pickaxe_blacksteel", qty = 1 },
        ingredients = { { item = "blacksteelbar", qty = 4 }, { item = "wood", qty = 2 } },
    },
}

--[[
    Repairs. A worn pickaxe the player carries can be repaired at a forge back to
    its full durability, with these items from the forge's storage. A pickaxe
    that is not listed cannot be repaired (the shop pickaxe, by default).
    A pickaxe that breaks is gone: repair it before it does.
    Repairs follow the same licence rule as forging tools.
]]
Config.Repairs = {
    pickaxe_iron       = { { item = "ironbar", qty = 1 } },
    pickaxe_copper     = { { item = "copperbar", qty = 1 } },
    pickaxe_steel      = { { item = "steelbar", qty = 1 } },
    pickaxe_blacksteel = { { item = "blacksteelbar", qty = 1 } },
}
