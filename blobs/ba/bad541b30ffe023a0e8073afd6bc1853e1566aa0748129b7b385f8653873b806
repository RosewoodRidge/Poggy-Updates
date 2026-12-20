--[[===========================================================================
    poggy_crafting · config/still.lua
    ---------------------------------------------------------------------------
    The still (2.2.0): a station of its own for spirits, in place of the
    crafting bench. Every copper still in the world is one. Walk up, "Work the
    still", and a screen opens with your own cellar at that still, the recipe
    book, the still itself and your orders.

    An order runs by itself and carries on while you are away and after a
    restart. Stay at the screen and work it by hand (the fire and the spout)
    and it goes faster and gives more.

    Which recipes are made here: every recipe in config/recipes.lua whose
    Category is in Categories below. Those can no longer be made at a bench.

    Like config.lua: safe to edit, merged forward on update, no functions.
===========================================================================]]--

Config.Still = {
    -- false: no stills at all, and every recipe is made at a bench as before.
    Enabled = true,

    -- Recipes whose Category is one of these are made at a still, not at a
    -- crafting bench. (A recipe that pays out money or a weapon stays at the
    -- bench.)
    Categories = { 'moonshine', 'distillery' },

    -- Any of these models in the world is a still. Damaged (_dmg) models are
    -- left out on purpose.
    Models = {
        'mp001_p_mp_still01x', 'mp001_p_mp_still02x', 'mp001_p_mp_still03x', 'mp001_p_mp_still04x',
        'mp006_p_moonshiner_still01x', 'mp006_p_moonshiner_still02x',
        'mp006_p_moonshiner_still03x', 'mp006_p_moonshiner_still04x',
        'mp006_p_still01x', 'mp006_p_still03x', 'mp006_p_still04',
        'p_still01x', 'p_still02x', 'p_still03x', 'p_still04x',
    },

    -- true: every still model above, wherever it stands, is a still. false:
    -- only the Places below.
    AnyWorldStill = true,

    -- Fixed stills: a still that is part of a building, or a map's still the
    -- game does not report as an object. Most custom maps place their props
    -- as fixed scenery, and the game never reports those: list each one here
    -- (stand at it and copy your position).
    --   id      the cellar and the orders are kept under it. Never change it,
    --           and never use one twice.
    --   label   shown on the prompt and the screen.
    --   coords  the still's position.
    -- A still in the world that stands within a few metres of a place here is
    -- that place, with that place's cellar.
    Places = {
        -- The example still in config.lua's benches: its moonshine is made here now.
        { id = 'still_lemoyne', label = 'Moonshine Still', coords = vector3(1790.89, -818.54, 189.40) },
    },

    -- How close a player must stand, in metres, measured flat. The height
    -- difference may be up to 3 metres.
    Radius = 2.2,

    -- Milliseconds between two looks for still models near a player.
    Scan = 3000,

    -- Room in each cellar. On VORP this is how many items it holds in all; on
    -- RSG and QBR it is slots, and MaxWeight (grams) applies too.
    Slots = 2000,
    MaxWeight = 2500000,

    -- Orders one character may have at one still. They run one after another.
    MaxOrders = 3,
    -- The most batches in one order.
    MaxBatches = 50,

    -- How long one batch runs, in seconds, when the recipe sets no CraftTime.
    -- (A recipe's CraftTime is in milliseconds, as at the bench.)
    Seconds = 60,

    -- Working the run by hand, while the screen is open.
    Work = {
        Enabled = true,
        -- With the fire in the green band the run goes this many times as fast.
        MaxSpeed = 1.75,
        -- The shortest time between two stokes that count, in milliseconds, on
        -- average: a quick burst is never cut short.
        PressMs = 80,
        -- Seconds the fire waits on the lower mark when a run begins. The first
        -- stoke starts it at once.
        Grace = 2.5,

        -- The fire.
        --   Step     how much one stoke raises it (0 to 1)
        --   Cool     how much it falls each second, when the run begins
        --   CoolEnd  and when the run is nearly done
        --   Low      the lower mark. Below it: normal speed
        --   High     the upper mark, when the run begins. Above it: scorching
        --   HighEnd  the upper mark when the run is nearly done
        --   Knock    how far a gust of wind throws the fire, at the most. 0: never
        --   KnockEvery  seconds between two gusts, when the run begins
        Fire = { Step = 0.05, Cool = 0.040, CoolEnd = 0.065, Low = 0.45, High = 0.78, HighEnd = 0.66,
                 Knock = 0.18, KnockEvery = 7.0 },

        -- Every run gives the first runnings, the heart of the run and the last
        -- runnings. Each order picks where they change at random, inside these
        -- shares of the run (0 is the start, 1 the end).
        Heads = { 0.10, 0.18 },   -- the first runnings end somewhere in here
        Tails = { 0.80, 0.90 },   -- and the last runnings begin somewhere in here

        -- A player without the recipe's job (a recipe with jobSkillcheck lets
        -- them in) works with the green band this much narrower at each end.
        Stranger = 0.06,
    },

    -- A clean run gives more. Purity is the share of the whole order that was
    -- worked well (fire in the band and the spout right), time away included.
    -- Up to From it gives nothing extra; from there the bonus grows to
    -- MostExtra of the order at Full. 0.5 is half as much again. Whole items
    -- only, and the order shows how many.
    Purity = {
        Enabled = true,
        From = 0.50,
        Full = 0.92,
        MostExtra = 0.50,
        -- Seconds of good work lost for each second the fire is scorching.
        Scorch = 0.25,
        -- And for each second of first or last runnings that goes into the jug.
        BadCut = 0.50,
    },

    Sound = {
        Enabled = true,
        Volume = 0.6,      -- 0 is silent, 1 is full
    },

    -- The set: instead of the drawn still, the screen shows a real room in
    -- the game, filmed by a fixed camera, with a copy of the player (seen only
    -- by that player) working at its fire. The fire's glow follows the heat.
    -- The player's own character stays at the still they opened. Every still
    -- uses the same room. If the room has not loaded within LoadMs, the drawn
    -- still is shown as before.
    --   Camera   where the camera stands, its rotation (pitch, roll, heading)
    --            and its field of view
    --   Worker   where the copy of the player stands and faces. Scenario, or
    --            Dict + Name, is what it does there
    --   Fire     where the firelight burns
    Set = {
        Enabled = false,
        -- A moonshine cellar in the game itself, west of Valentine.
        Camera = { coords = vector3(-1092.99, 711.25, 81.70), rot = vector3(-7.0, 0.0, 33.3), fov = 50.0 },
        Worker = { coords = vector3(-1094.973, 714.633, 81.036), heading = 25.29, Scenario = 'WORLD_HUMAN_CROUCH_INSPECT' },
        Fire = { coords = vector3(-1095.644, 715.206, 80.841) },
        LoadMs = 4000,
    },

    -- A blip on every place above. World stills get none.
    --   Jobs   only characters with one of these jobs see the blips, e.g.
    --          { 'distiller' }. Empty: everyone.
    Blip = {
        Enabled = false,
        Sprite = 'blip_mp_moonshine',
        Jobs = {},
    },
}
