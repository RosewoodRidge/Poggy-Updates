-- ============================================================================
--  poggy_needs · what can be eaten, drunk, smoked or injected
--  ---------------------------------------------------------------------------
--  Every entry is one usable item. The name in [" "] is the item's name in your
--  inventory (the items table); using it runs the entry. Take out a line to
--  leave that item to another script, copy one to add a food of your own.
--
--      Label             the name shown in messages
--      Mode              EAT, DRINK, BOWL, BOTTLE, SMOKE, SYRINGE or BANDAGE: the
--                        animation, and the words of the message (config.lua,
--                        Config.Modes)
--      Prop              the game's own model to hold when the item has none in
--                        poggy_needs_props, or false for none
--      Metabolism        what the whole item does, spread over its uses:
--          hunger        food added (negative takes it away)          0 to 100
--          thirsty       water added (negative takes it away)         0 to 100
--          stress        stress added; negative calms                 0 to 100
--          health        health given back, or false. Negative: it sits badly
--                        in the stomach (config.lua, Config.Sick)
--          stamina       stamina given back (negative tires), or false
--      Times             how many bites, sips or puffs before it is finished.
--                        The first comes when the item is used; the rest are
--                        taken with the prompt, or the rest is thrown away
--      Alcohol           how much drunker each use makes you, or false
--                        (Config.Drunk.Threshold is where drunk begins)
--      Effect            a screen effect played while it works, or false
--      OverPowerStamina  seconds of gold stamina core, or false
--      OverPowerHealth   seconds of gold health core, or false
--                        (both are multiplied by Config.GoldCoreTimes, config.lua)
--      Returns           optional: an item given back when it is used, such as
--                        an empty bottle
--
--  `restart poggy_needs` picks up changes here at once.
-- ============================================================================

Config = Config or {}

Config.Goods = {
    -- ── hot meals ───────────────────────────────────────────────────────────
    ["consumable_breakfast"] = {
        Label = "Breakfast", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Catfish_Tender_Meal"] = {
        Label = "Catfish Tender Meal", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_devils_hash"] = {
        Label = "Devil's Hash", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["duck_fat_potatoes"] = {
        Label = "Duck Fat Fried Potatoes", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_fried_meal"] = {
        Label = "Fried Meal", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_frontier_gumbo"] = {
        Label = "Frontier Gumbo", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_fried_breakfast"] = {
        Label = "Full Fried Breakfast", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_ham_eggs_fries"] = {
        Label = "Ham, Eggs and Fries", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_bear_roast"] = {
        Label = "Honey-Glazed Bear Roast", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_huevos_rancheros"] = {
        Label = "Huevos Rancheros", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_lasagna"] = {
        Label = "Lasagna", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["loaded_baked_potato"] = {
        Label = "Loaded Baked Potato", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 34, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_platter_lobster"] = {
        Label = "Lobster Platter", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_maccaroni_cheese"] = {
        Label = "Macaroni and Cheese", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_meatloaf"] = {
        Label = "Meatloaf", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["mushroom_venison_skillet"] = {
        Label = "Mushroom & Venison Skillet", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["mushroom_saute"] = {
        Label = "Mushroom Sauté", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pork_belly_mash_gravy"] = {
        Label = "Pork Belly, Mash & Gravy", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["porkchopdinner"] = {
        Label = "Pork Chop Dinner", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pork_n_apples"] = {
        Label = "Pork n' Apples", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["porknapples"] = {
        Label = "Pork n' Apples", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_eggs_bowl"] = {
        Label = "Scrambled Eggs", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["signature_salmon_meal"] = {
        Label = "Signature Salmon Meal", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = 15,
    },
    ["smoked_fish_plate"] = {
        Label = "Smoked Fish and Potatoes", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_spaggetti_meatballs"] = {
        Label = "Spaghetti and Meatballs", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_steak_eggs"] = {
        Label = "Steak & Eggs", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["steakeggs"] = {
        Label = "Steak & Eggs", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_steak_veg"] = {
        Label = "Steak with Vegetables", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Surf_Turf_Meal"] = {
        Label = "Surf & Turf Meal", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 60, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = 15, OverPowerHealth = 15,
    },
    ["consumable_venison_hash"] = {
        Label = "Venison & Root Hash", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 45, thirsty = 8, stress = -8, health = 6, stamina = 8 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── stews and soups ─────────────────────────────────────────────────────
    ["consumable_alligator_etouffee"] = {
        Label = "Alligator Etouffee", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_armadillo_soup"] = {
        Label = "Armadillo Pepper Soup", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_beef_bean_stew"] = {
        Label = "Beef & Bean Stew", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_stew_beef"] = {
        Label = "Beef Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["birdstew"] = {
        Label = "Bird Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_birdstew"] = {
        Label = "Bird Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["black_market_beans"] = {
        Label = "Black Market Beans", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_oatmeal_blueberry"] = {
        Label = "Blueberry Oatmeal", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cajun_gumbo"] = {
        Label = "Cajun Gumbo", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_chili_con_carne"] = {
        Label = "Chili Con Carne", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["crawfish_etouffee_home"] = {
        Label = "Crawfish Étouffée", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_soup_creamy_potato"] = {
        Label = "Creamy Potato Soup", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["deer_heart_stew"] = {
        Label = "Deer Heart Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["fish_chowder"] = {
        Label = "Fish Chowder", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_soup_french_onion"] = {
        Label = "French Onion Soup", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_grits"] = {
        Label = "Grits", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_heartmeat_stew"] = {
        Label = "Heartmeat Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["hop_rabbit_stew"] = {
        Label = "Hop-Infused Rabbit Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_liver_pate"] = {
        Label = "Liver Pâté", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_mashed_potatoes"] = {
        Label = "Mashed Potatoes", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_mutton_stew"] = {
        Label = "Mutton & Root Stew", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_raccoon_stew"] = {
        Label = "Raccoon & Corn Stew", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_ranch_chicken"] = {
        Label = "Ranch Chicken", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_oatmeal_strawberry"] = {
        Label = "Strawberry Oatmeal", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_soup_tomato"] = {
        Label = "Tomato Soup", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_turtle_stew"] = {
        Label = "Turtle & Potato Stew", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_vegstew"] = {
        Label = "Veg Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["vegstew"] = {
        Label = "Veg Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_stew_venison"] = {
        Label = "Venison Stew", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wild_berry_mix"] = {
        Label = "Wild Berry Mix", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wild_mushroom_soup"] = {
        Label = "Wild Mushroom Soup", Mode = "EAT", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_wolf_stew"] = {
        Label = "Wolf & Root Stew", Mode = "BOWL", Prop = "p_bowl04x_stew",
        Metabolism = { hunger = 38, thirsty = 18, stress = -8, health = 6, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── cooked meat and fish ────────────────────────────────────────────────
    ["consumable_bacon"] = {
        Label = "Bacon", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_bear_steak"] = {
        Label = "Bear Steak", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["black_harvest_pork_belly"] = {
        Label = "Black Harvest 'Pork' Belly", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["boiled_crawfish"] = {
        Label = "Boiled Crawfish", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_brain_fritters"] = {
        Label = "Brain Fritters", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = 6, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cajun_catch_combo"] = {
        Label = "Cajun Catch Combo", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 40, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["campfire_small_game"] = {
        Label = "Campfire Small Game", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["alligator_meat"] = {
        Label = "Cooked Alligator Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_meat_alligator_cooked"] = {
        Label = "Cooked Alligator Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["CookedBigGameMeat"] = {
        Label = "Cooked Big Game Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cooked_big_game_meat"] = {
        Label = "Cooked Big Game Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cooked_bird"] = {
        Label = "Cooked Bird", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cookedbird"] = {
        Label = "Cooked Bird", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cookedbluegil"] = {
        Label = "Cooked Bluegill", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cooked_chicken"] = {
        Label = "Cooked Chicken Thigh", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cookedpork"] = {
        Label = "Cooked Pork", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cookedsmallgame"] = {
        Label = "Cooked Small Game", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_trout"] = {
        Label = "Cooked Trout", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["crackling_cuts"] = {
        Label = "Crackling Cuts", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_fried_chicken"] = {
        Label = "Crispy Fried Chicken", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["dons_cut_steak"] = {
        Label = "Don's Cut Steak", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 48, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = 15, OverPowerHealth = false,
    },
    ["consumable_fried_chicken_biscuits"] = {
        Label = "Fried Chicken and Biscuits", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["fugazi_fried_chicken"] = {
        Label = "Fugazi Fried Chicken", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_herptile_grilled"] = {
        Label = "Grilled Herptile Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["herb_fish_skewer"] = {
        Label = "Herb Fish Skewer", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["glazed_beaver_tail"] = {
        Label = "Honey-Glazed Beaver Tail", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["hot_honey_fried_chicken"] = {
        Label = "Hot Honey Fried Chicken", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_lizard_skewers"] = {
        Label = "Lizard Skewers & Garlic", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_plain_small_game"] = {
        Label = "Plain Small Game", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["roasted_fish"] = {
        Label = "Roasted Fish", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["roast_turkey_leg"] = {
        Label = "Roasted Turkey Leg", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cooked_turtle"] = {
        Label = "Roasted Turtle Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["SaltedCookedBigGameMeat"] = {
        Label = "Salted Cooked Big Game Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_salted_cooked_big_game_meat"] = {
        Label = "Salted Cooked Big Game Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_seared_brain"] = {
        Label = "Seared Brain with Sage", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = 6, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_mutton_chops"] = {
        Label = "Seasoned Mutton Chops", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["brays_smokehouse_brisket"] = {
        Label = "Smokehouse Brisket", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_snake_skewers"] = {
        Label = "Snake Skewers & Corn", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["spellbound_baby_backs"] = {
        Label = "Spellbound Baby Backs", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["steak"] = {
        Label = "Steak", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["tender_select_lives"] = {
        Label = "Tender Select Lives", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 32, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_turkey_dinner"] = {
        Label = "Turkey & Corn Feast", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 60, thirsty = -2, stress = -4, health = 4, stamina = 6 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = 12,
    },

    -- ── dried meat ──────────────────────────────────────────────────────────
    ["consumable_bluegil"] = {
        Label = "Dried Bluegill", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 18, thirsty = -6, stress = -2, health = 0, stamina = 10 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_salmon"] = {
        Label = "Dried Salmon", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 18, thirsty = -6, stress = -2, health = 0, stamina = 10 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_game"] = {
        Label = "Game Jerky", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 18, thirsty = -6, stress = -2, health = 0, stamina = 10 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cooked_stringy"] = {
        Label = "Seasoned Stringy Meat", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 18, thirsty = -6, stress = -2, health = 0, stamina = 10 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["trails_end_jerky"] = {
        Label = "Trail's End Jerky", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 18, thirsty = -6, stress = -2, health = 0, stamina = 10 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_venison_jerky"] = {
        Label = "Venison Jerky", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 18, thirsty = -6, stress = -2, health = 0, stamina = 10 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wild_jerky"] = {
        Label = "Wild Jerky", Mode = "EAT", Prop = "p_cs_jerky01x",
        Metabolism = { hunger = 18, thirsty = -6, stress = -2, health = 0, stamina = 10 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── filled bread and snacks ─────────────────────────────────────────────
    ["consumable_bagel_egg_bacon"] = {
        Label = "Bacon & Egg Bagel", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_sausage"] = {
        Label = "Breakfast Sausage", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cheese"] = {
        Label = "Cheese", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_chickenpie"] = {
        Label = "Chicken Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["chicken_tenders_fries"] = {
        Label = "Chicken Tenders and Fries", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["family_meat_pie"] = {
        Label = "Family Meat Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_fishnchips"] = {
        Label = "Fish and Chips", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_bread_pita"] = {
        Label = "Flour Tortilla", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_french_fries"] = {
        Label = "French Fries", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_bagel_egg_ham"] = {
        Label = "Ham & Egg Bagel", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_hamburger_fries"] = {
        Label = "Hamburger and Fries", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 42, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["honey_venison_sausage"] = {
        Label = "Honey Venison Sausage", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_meat_cheese_tray"] = {
        Label = "Meat and Cheese Tray", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_peachcobbler"] = {
        Label = "Peach Cobbler", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_quesadilla"] = {
        Label = "Quesadilla", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_steakpie"] = {
        Label = "Steak Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_sweetbread_pie"] = {
        Label = "Sweetbread Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_meat_cheese_tray2"] = {
        Label = "Venison and Chicken Cheese Tray", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 28, thirsty = -3, stress = -5, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── bread ───────────────────────────────────────────────────────────────
    ["consumable_scone_blueberry"] = {
        Label = "Blueberry Scone", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 16, thirsty = -4, stress = -2, health = 0, stamina = 4 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["bread"] = {
        Label = "Bread", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 16, thirsty = -4, stress = -2, health = 0, stamina = 4 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_croissant"] = {
        Label = "Croissant", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 16, thirsty = -4, stress = -2, health = 0, stamina = 4 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["porkfat_cornbread"] = {
        Label = "Pork Fat Cornbread", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 16, thirsty = -4, stress = -2, health = 0, stamina = 4 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pretzel"] = {
        Label = "Pretzel", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 16, thirsty = -4, stress = -2, health = 0, stamina = 4 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_scone"] = {
        Label = "Scone", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 16, thirsty = -4, stress = -2, health = 0, stamina = 4 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_waffles"] = {
        Label = "Waffles", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 16, thirsty = -4, stress = -2, health = 0, stamina = 4 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── tins and rations ────────────────────────────────────────────────────
    ["army_cannedpoundcake"] = {
        Label = "Army Canned Pound Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 26, thirsty = 2, stress = 0, health = 0, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["army_ration_breakfast"] = {
        Label = "Army Ration Breakfast", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 26, thirsty = 2, stress = 0, health = 0, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["army_ration_dinner"] = {
        Label = "Army Ration Dinner", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 26, thirsty = 2, stress = 0, health = 0, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["army_ration_lunch"] = {
        Label = "Army Ration Lunch", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 26, thirsty = 2, stress = 0, health = 0, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["beans"] = {
        Label = "Beans", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 20, thirsty = 2, stress = 0, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_kidneybeans_can"] = {
        Label = "Kidney Beans", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 26, thirsty = 2, stress = 0, health = 0, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_salmon_can"] = {
        Label = "Salmon Can", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 26, thirsty = 2, stress = 0, health = 0, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── preserves and honey ─────────────────────────────────────────────────
    ["consumable_fruitsalad"] = {
        Label = "Fruit Salad", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 14, thirsty = 2, stress = -4, health = 2, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_grapejelly"] = {
        Label = "Grape Jelly", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 14, thirsty = 2, stress = -4, health = 2, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["harvest_peaches"] = {
        Label = "Harvest Peaches", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 14, thirsty = 2, stress = -4, health = 2, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["honey"] = {
        Label = "Honey", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 14, thirsty = 2, stress = -4, health = 2, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_peachjelly"] = {
        Label = "Peach Jelly", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 14, thirsty = 2, stress = -4, health = 2, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_raspberryjelly"] = {
        Label = "Raspberry Jelly", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 14, thirsty = 2, stress = -4, health = 2, stamina = 6 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── cakes and pies ──────────────────────────────────────────────────────
    ["consumable_applepie"] = {
        Label = "Apple Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["apple_cream_danish"] = {
        Label = "Apple and Cream Cheese Danish", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["army_ration_biscuit"] = {
        Label = "Army Ration Biscuit", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pie_banana_cream"] = {
        Label = "Banana Cream Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_muffin_berry"] = {
        Label = "Berry Muffin", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_blueberrypie"] = {
        Label = "Blueberry Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 20, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pie_blueberry2"] = {
        Label = "Blueberry Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cat_cake"] = {
        Label = "Cat Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cheesecake"] = {
        Label = "Cheesecake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cobbler_cherry"] = {
        Label = "Cherry Cobbler", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pie_cherry"] = {
        Label = "Cherry Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_chocolatecake"] = {
        Label = "Chocolate Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pie_chocolate_cream"] = {
        Label = "Chocolate Cream Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cupcake_chocolate"] = {
        Label = "Chocolate Cupcake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_donut6"] = {
        Label = "Chocolate Glazed Donut", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_sugar_wafer_chocolate"] = {
        Label = "Chocolate Sugar Wafer", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cinnamon_buns"] = {
        Label = "Cinnamon Buns", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_coffeecake"] = {
        Label = "Coffee Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_crumbcake"] = {
        Label = "Crumb Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cupcake"] = {
        Label = "Cupcake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_donut"] = {
        Label = "Donut", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_brownie_fudge"] = {
        Label = "Fudge Brownie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["hellhound_cakes"] = {
        Label = "Hellhound Cakes", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["kitten_cup"] = {
        Label = "Kitten Cup", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["lavender_honey_cake"] = {
        Label = "Lavender Honey Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_lemoncake"] = {
        Label = "Lemon Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pie_lemon_meringue"] = {
        Label = "Lemon Meringue Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["made_man_cake"] = {
        Label = "Made Man Molasses Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["magic_muffin"] = {
        Label = "Magic Muffin", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cobbler_peach"] = {
        Label = "Peach Cobbler", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_poundcake"] = {
        Label = "Pound Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pie_pumpkin"] = {
        Label = "Pumpkin Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cake_redvelvet"] = {
        Label = "Red Velvet Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["rhubarb_berry_pie"] = {
        Label = "Rhubarb & Berry Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["ridge_tart"] = {
        Label = "Ridge Berry Tart", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["shortbread_biscuits"] = {
        Label = "Shortbread Biscuits", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_spongecake"] = {
        Label = "Sponge Cake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_cupcake_strawberry"] = {
        Label = "Strawberry Cupcake", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_donut4"] = {
        Label = "Strawberry Glazed Donut", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pie_strawberry"] = {
        Label = "Strawberry Pie", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_sugar_wafer_strawberry"] = {
        Label = "Strawberry Sugar Wafer", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = -2, stress = -10, health = 0, stamina = 6 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── ice cream ───────────────────────────────────────────────────────────
    ["consumable_icecream_butterscotch"] = {
        Label = "Butterscotch Ice Cream", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 12, thirsty = 8, stress = -12, health = 0, stamina = 4 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_icecream_chocolate"] = {
        Label = "Chocolate Ice Cream", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 12, thirsty = 8, stress = -12, health = 0, stamina = 4 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_icecream_strawberry"] = {
        Label = "Strawberry Ice Cream", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 12, thirsty = 8, stress = -12, health = 0, stamina = 4 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_icecream_triple_scoop"] = {
        Label = "Triple Scoop Ice Cream", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 18, thirsty = 8, stress = -18, health = 0, stamina = 4 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_icecream_vanilla"] = {
        Label = "Vanilla Ice Cream", Mode = "EAT", Prop = "p_bread01x",
        Metabolism = { hunger = 12, thirsty = 8, stress = -12, health = 0, stamina = 4 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── sweets ──────────────────────────────────────────────────────────────
    ["consumable_candy_roll_apple"] = {
        Label = "Apple Candy Roll", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_licorice_black"] = {
        Label = "Black Licorice", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_candy_roll_blueberry"] = {
        Label = "Blueberry Candy Roll", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_candy_salt_water_taffy_blueberry"] = {
        Label = "Blueberry Salt Water Taffy", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_caramel"] = {
        Label = "Caramel", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_candy_roll_cherry"] = {
        Label = "Cherry Candy Roll", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["chocolate"] = {
        Label = "Chocolate", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cocoa"] = {
        Label = "Cocoa", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_candy_salt_water_taffy_grape"] = {
        Label = "Grape Salt Water Taffy", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["honey_drops"] = {
        Label = "Honey Drops", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_honeycomb_candy"] = {
        Label = "Honeycomb Candy", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_horsepeppermints"] = {
        Label = "Horse Peppermints", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_lemondrops"] = {
        Label = "Lemon Drops", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["magic_morsel"] = {
        Label = "Magic Morsel", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["miners_candy"] = {
        Label = "Miner's Candy", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = 10, OverPowerHealth = false,
    },
    ["pastel_taffy"] = {
        Label = "Pastel Taffy", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_peppermint"] = {
        Label = "Peppermint", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["peppermint_sticks"] = {
        Label = "Peppermint Sticks", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_candy_roll_raspberry"] = {
        Label = "Raspberry Candy Roll", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_licorice_red"] = {
        Label = "Red Licorice", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_candy_salt_water_taffy_strawberry"] = {
        Label = "Strawberry Salt Water Taffy", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 5, thirsty = -1, stress = -6, health = 0, stamina = 8 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sugar"] = {
        Label = "Sugar", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 1, thirsty = -1, stress = -6, health = 0, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sugarcube"] = {
        Label = "Sugar Cube", Mode = "EAT", Prop = "s_candybag01x_red",
        Metabolism = { hunger = 1, thirsty = -1, stress = -6, health = 0, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── fruit and berries ───────────────────────────────────────────────────
    ["Agarita"] = {
        Label = "Agarita", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["apple"] = {
        Label = "Apple", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["banana"] = {
        Label = "Banana", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Black_Berry"] = {
        Label = "Black Berry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Black_Currant"] = {
        Label = "Black Currant", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["blueberry"] = {
        Label = "Blueberry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cherry"] = {
        Label = "Cherry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["coffeebeans"] = {
        Label = "Coffee Beans", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 1, thirsty = -4, stress = 2, health = 2, stamina = 12 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Creekplum"] = {
        Label = "Creekplum", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Evergreen_Huckleberry"] = {
        Label = "Evergreen Huckleberry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Golden_Currant"] = {
        Label = "Golden Currant", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_herb_evergreen_huckleberry"] = {
        Label = "Herb Evergreen Huckleberry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_herb_wintergreen_berry"] = {
        Label = "Herb Wintergreen Berry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["lemon"] = {
        Label = "Lemon", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["olive"] = {
        Label = "Olive", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 6, thirsty = 2, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["orange"] = {
        Label = "Orange", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_peach"] = {
        Label = "Peach", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_pear"] = {
        Label = "Pear", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["red_grapes"] = {
        Label = "Red Grapes", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Red_Raspberry"] = {
        Label = "Red Raspberry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["strawberry"] = {
        Label = "Strawberry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["tomato"] = {
        Label = "Tomato", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Wintergreen_Berry"] = {
        Label = "Wintergreen Berry", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 9, thirsty = 10, stress = -3, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── vegetables ──────────────────────────────────────────────────────────
    ["asparagus"] = {
        Label = "Asparagus", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["carrots"] = {
        Label = "Carrot", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["corn"] = {
        Label = "Corn", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["greenpepper"] = {
        Label = "Green Pepper", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["potato"] = {
        Label = "Potato", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pumpkin"] = {
        Label = "Pumpkin", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["redpepper"] = {
        Label = "Red Pepper", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_veggies"] = {
        Label = "Vegetables", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Wild_Rhubarb"] = {
        Label = "Wild Rhubarb", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 11, thirsty = 5, stress = -1, health = 2, stamina = 3 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── mushrooms ───────────────────────────────────────────────────────────
    ["Bay_Bolete"] = {
        Label = "Bay Bolete", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 7, thirsty = 2, stress = 0, health = 0, stamina = 2 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Chanterelles"] = {
        Label = "Chanterelles", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 7, thirsty = 2, stress = 0, health = 0, stamina = 2 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["fresh_mushroom"] = {
        Label = "Fresh Mushroom", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 7, thirsty = 2, stress = 0, health = 0, stamina = 2 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Parasol_Mushroom"] = {
        Label = "Parasol Mushroom", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 7, thirsty = 2, stress = 0, health = 0, stamina = 2 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Rams_Head"] = {
        Label = "Rams Head", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 7, thirsty = 2, stress = 0, health = 0, stamina = 2 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── herbs and roots ─────────────────────────────────────────────────────
    ["Alaskan_Ginseng"] = {
        Label = "Alaskan Ginseng", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["American_Ginseng"] = {
        Label = "American Ginseng", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Bitter_Weed"] = {
        Label = "Bitter Weed", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Blood_Flower"] = {
        Label = "Blood Flower", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cannabisleaves"] = {
        Label = "Cannabis Leaves", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -15, health = 0, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cocaleaves"] = {
        Label = "Coca Leaves", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -6, health = 0, stamina = 25 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = 15, OverPowerHealth = false,
    },
    ["Crows_Garlic"] = {
        Label = "Crows Garlic", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Desert_Sage"] = {
        Label = "Desert Sage", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["hop"] = {
        Label = "Hop", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Hummingbird_Sage"] = {
        Label = "Hummingbird Sage", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Indian_Tobbaco"] = {
        Label = "Indian Tobbaco", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Lavender"] = {
        Label = "Lavender", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Milk_Weed"] = {
        Label = "Milk Weed", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Oleander_Sage"] = {
        Label = "Oleander Sage", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Oregano"] = {
        Label = "Oregano", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["poppyleaves"] = {
        Label = "Poppy Leaves", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -12, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Prairie_Poppy"] = {
        Label = "Prairie Poppy", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Red_Sage"] = {
        Label = "Red Sage", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Saltbush"] = {
        Label = "Saltbush", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Wild_Feverfew"] = {
        Label = "Wild Feverfew", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Wild_Mint"] = {
        Label = "Wild Mint", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Yarrow"] = {
        Label = "Yarrow", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 2, thirsty = 1, stress = -4, health = 5, stamina = 5 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── raw meat ────────────────────────────────────────────────────────────
    ["consumable_human_brain"] = {
        Label = "Human Brain", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 20, thirsty = 0, stress = 30, health = -15, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_human_heart"] = {
        Label = "Human Heart", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 20, thirsty = 0, stress = 25, health = -10, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_human_liver"] = {
        Label = "Human Liver", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 20, thirsty = 0, stress = 25, health = -10, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["aligatormeat"] = {
        Label = "Raw Alligator Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["armadillo_meat"] = {
        Label = "Raw Armadillo Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["raw_bacon"] = {
        Label = "Raw Bacon", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["badger_meat"] = {
        Label = "Raw Badger Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["beaver_limb"] = {
        Label = "Raw Beaver Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["beaver_meat"] = {
        Label = "Raw Beaver Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["beavertail"] = {
        Label = "Raw Beaver tail", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["beef"] = {
        Label = "Raw Beef", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["biggame"] = {
        Label = "Raw Big Game Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["ram_limb"] = {
        Label = "Raw Big Horn Ram Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["ram_meat"] = {
        Label = "Raw Big Horn Ram Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["bird"] = {
        Label = "Raw Bird Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_raw_bird_meat"] = {
        Label = "Raw Bird Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["snake_blacktail_meat"] = {
        Label = "Raw Blacktail rattlesnake Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["snake_boa_meat"] = {
        Label = "Raw Boa Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["buck_limb"] = {
        Label = "Raw Buck Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["buck_meat"] = {
        Label = "Raw Buck Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["ccondor_meat"] = {
        Label = "Raw Californian Condor Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["chickenheart"] = {
        Label = "Raw Chicken heart", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cormorant_meat"] = {
        Label = "Raw Cormorant Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cougar_limb"] = {
        Label = "Raw Cougar Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cougar_meat"] = {
        Label = "Raw Cougar Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["coyote_limb"] = {
        Label = "Raw Coyote Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["coyote_meat"] = {
        Label = "Raw Coyote Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["crane_meat"] = {
        Label = "Raw Crane Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["deerheart"] = {
        Label = "Raw Deer Heart", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["deer_meat"] = {
        Label = "Raw Deer Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["diguana_meat"] = {
        Label = "Raw Desert Iguana Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["duck_meat"] = {
        Label = "Raw Duck Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["eagle_meat"] = {
        Label = "Raw Eagle Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["egret_meat"] = {
        Label = "Raw Egret Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["snake_ferdelance_meat"] = {
        Label = "Raw Fer de lance snake Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["fox_limb"] = {
        Label = "Raw Fox Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["fox_meat"] = {
        Label = "Raw Fox Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["salamelle"] = {
        Label = "Raw Fresh Pork Sausage", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["game"] = {
        Label = "Raw Game Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Gamey_Meat"] = {
        Label = "Raw Gamey Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["gila_meat"] = {
        Label = "Raw Gila monster Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["goat_meat"] = {
        Label = "Raw Goat Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["goose_meat"] = {
        Label = "Raw Goose Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["hawk_meat"] = {
        Label = "Raw Hawk Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["heron_meat"] = {
        Label = "Raw Heron Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["herptile"] = {
        Label = "Raw Herptile meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["iguana_meat"] = {
        Label = "Raw Iguana Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["javelina_meat"] = {
        Label = "Raw Javelina Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["loon_meat"] = {
        Label = "Raw Loon Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["meat"] = {
        Label = "Raw Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["muskrat_meat"] = {
        Label = "Raw Muskrat Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Mutton"] = {
        Label = "Raw Mutton", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["opossum_meat"] = {
        Label = "Raw Opossum Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["owl_limb"] = {
        Label = "Raw Owl Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["owl_meat"] = {
        Label = "Raw Owl Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["panther_limb"] = {
        Label = "Raw Panther Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["panther_meat"] = {
        Label = "Raw Panther Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["parrot_meat"] = {
        Label = "Raw Parrot Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pelican_meat"] = {
        Label = "Raw Pelican Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pheasant_meat"] = {
        Label = "Raw Pheasant Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pig_meat"] = {
        Label = "Raw Pig Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pork"] = {
        Label = "Raw Pork", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["chicken_meat"] = {
        Label = "Raw Poultry", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pchicken_meat"] = {
        Label = "Raw Prairie Chicken Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pronghorn_meat"] = {
        Label = "Raw Pronghorn Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["rabbit_limb"] = {
        Label = "Raw Rabbit Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["rabbit_meat"] = {
        Label = "Raw Rabbit Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["raccoon_limb"] = {
        Label = "Raw Raccoon Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["raccoon_meat"] = {
        Label = "Raw Raccoon Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["raven_limb"] = {
        Label = "Raw Raven Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["raven_meat"] = {
        Label = "Raw Raven Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["booby_limb"] = {
        Label = "Raw Red Footed Booby Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["booby_meat"] = {
        Label = "Raw Red Footed Booby Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["rooster_limb"] = {
        Label = "Raw Rooster Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["rooster_meat"] = {
        Label = "Raw Rooster Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["seagull_limb"] = {
        Label = "Raw Seagull Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["seagull_meat"] = {
        Label = "Raw Seagull Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sheep_limb"] = {
        Label = "Raw Sheep Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sheep_meat"] = {
        Label = "Raw Sheep Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["skunk_limb"] = {
        Label = "Raw Skunk Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["skunk_meat"] = {
        Label = "Raw Skunk Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sliced_meat"] = {
        Label = "Raw Sliced Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["snake_meat"] = {
        Label = "Raw Snake Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["turtle_limb"] = {
        Label = "Raw Snapping Turtle Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["turtle_meat"] = {
        Label = "Raw Snapping Turtle Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["spoonbill_limb"] = {
        Label = "Raw Spoonbill Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["spoonbill_meat"] = {
        Label = "Raw Spoonbill Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["stringy"] = {
        Label = "Raw Stringy Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["turkey_limb"] = {
        Label = "Raw Turkey Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["turkey_meat"] = {
        Label = "Raw Turkey Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["venison"] = {
        Label = "Raw Venison", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["vulture_limb"] = {
        Label = "Raw Vulture Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["vulture_meat"] = {
        Label = "Raw Vulture Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["snake_water_meat"] = {
        Label = "Raw Water snake Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wolf_limb"] = {
        Label = "Raw Wolf Limb", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wolf_meat"] = {
        Label = "Raw Wolf Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wolfheart"] = {
        Label = "Raw Wolf heart", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 14, thirsty = 0, stress = 3, health = -6, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── raw fish ────────────────────────────────────────────────────────────
    ["fishmeat"] = {
        Label = "Raw Bigfish Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishbluegil_01_ms"] = {
        Label = "Raw Bluegill (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishbluegil_01_sm"] = {
        Label = "Raw Bluegill (Small)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishbullheadcat_01_ms"] = {
        Label = "Raw Bullhead Catfish (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishbullheadcat_01_sm"] = {
        Label = "Raw Bullhead Catfish (Small)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["catfish_meat"] = {
        Label = "Raw Catfish Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishchainpickerel_01_ms"] = {
        Label = "Raw Chain Pickerel (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishchainpickerel_01_sm"] = {
        Label = "Raw Chain Pickerel (Small)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishchannelcatfish_01_lg"] = {
        Label = "Raw Channel Catfish (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishchannelcatfish_01_xl"] = {
        Label = "Raw Channel Catfish (XL)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["crab_c"] = {
        Label = "Raw Crab", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["animal_crawfish"] = {
        Label = "Raw Crawfish", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["crawfish_c"] = {
        Label = "Raw Crawfish", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["fish"] = {
        Label = "Raw Fish", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["fish_filet"] = {
        Label = "Raw Fish Filet", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishlakesturgeon_01_lg"] = {
        Label = "Raw Lake Sturgeon (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishlargemouthbass_01_lg"] = {
        Label = "Raw Largemouth Bass (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishlargemouthbass_01_ms"] = {
        Label = "Raw Largemouth Bass (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishlongnosegar_01_lg"] = {
        Label = "Raw Longnose Gar (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["gar_meat"] = {
        Label = "Raw Longnose Gar Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["mackerel"] = {
        Label = "Raw Mackerel", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishmuskie_01_lg"] = {
        Label = "Raw Muskie (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["muskie_meat"] = {
        Label = "Raw Muskie Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishnorthernpike_01_lg"] = {
        Label = "Raw Northern Pike (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pike_meat"] = {
        Label = "Raw Northern Pike Meat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishperch_01_ms"] = {
        Label = "Raw Perch (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishperch_01_sm"] = {
        Label = "Raw Perch (Small)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishrainbowtrout_01_lg"] = {
        Label = "Raw Rainbow Trout (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishrainbowtrout_01_ms"] = {
        Label = "Raw Rainbow Trout (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishredfinpickerel_01_ms"] = {
        Label = "Raw Redfin Pickerel (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishredfinpickerel_01_sm"] = {
        Label = "Raw Redfin Pickerel (Small)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishrockbass_01_ms"] = {
        Label = "Raw Rock Bass (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishrockbass_01_sm"] = {
        Label = "Raw Rock Bass (Small)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["salmon"] = {
        Label = "Raw Salmon", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishsmallmouthbass_01_lg"] = {
        Label = "Raw Smallmouth Bass (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishsmallmouthbass_01_ms"] = {
        Label = "Raw Smallmouth Bass (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishsalmonsockeye_01_lg"] = {
        Label = "Raw Sockeye Salmon (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishsalmonsockeye_01_ms"] = {
        Label = "Raw Sockeye Salmon (Medium)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishsalmonsockeye_01_ml"] = {
        Label = "Raw Sockeye Salmon (Medium-Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishsalmonsockeye_01_sm"] = {
        Label = "Raw Sockeye Salmon (Small)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["a_c_fishsteelheadtrout"] = {
        Label = "Raw Steelhead Trout (Large)", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["trout"] = {
        Label = "Raw Trout", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 12, thirsty = 3, stress = 3, health = -5, stamina = 0 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── raw small animals ───────────────────────────────────────────────────
    ["bat_c"] = {
        Label = "Raw Bat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["bluejay_c"] = {
        Label = "Raw Blue Jay", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["frogbull_c"] = {
        Label = "Raw Bullfrog", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cardinal_c"] = {
        Label = "Raw Cardinal", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cedarwaxwing_c"] = {
        Label = "Raw Cedar Waxwing", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["chipmunk_c"] = {
        Label = "Raw Chipmunk", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["crow_c"] = {
        Label = "Raw Crow", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["squirrel_grey_c"] = {
        Label = "Raw Gray Squirrel", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["oriole_c"] = {
        Label = "Raw Oriole", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["pigeon_c"] = {
        Label = "Raw Pigeon", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["rat_c"] = {
        Label = "Raw Rat", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["robin_c"] = {
        Label = "Raw Robin", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["songbird_c"] = {
        Label = "Raw Songbird", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sparrow1_c"] = {
        Label = "Raw Sparrow", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["toad_c"] = {
        Label = "Raw Toad", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["woodpeck01_c"] = {
        Label = "Raw Woodpecker", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["woodpeck02_c"] = {
        Label = "Raw Woodpecker", Mode = "EAT", Prop = "p_cs_duckmeat01x",
        Metabolism = { hunger = 10, thirsty = 0, stress = 4, health = -8, stamina = 0 },
        Times = 2, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── raw eggs ────────────────────────────────────────────────────────────
    ["eggs"] = {
        Label = "Raw Egg", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 6, thirsty = 3, stress = 1, health = -2, stamina = 0 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Volture_Egg"] = {
        Label = "Raw Vulture Egg", Mode = "EAT", Prop = "p_apple01x",
        Metabolism = { hunger = 6, thirsty = 3, stress = 1, health = -2, stamina = 0 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── coffee and tea ──────────────────────────────────────────────────────
    ["army_tinned_coffee"] = {
        Label = "Army Tinned Coffee", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = 15, OverPowerHealth = false,
    },
    ["consumable_chocolatecoffee"] = {
        Label = "Chocolate Coffee", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = 12, OverPowerHealth = false,
    },
    ["consumable_coffee_chocolate"] = {
        Label = "Chocolate Coffee", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = 12, OverPowerHealth = false,
    },
    ["consumable_coffee"] = {
        Label = "Coffee", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = 12, OverPowerHealth = false,
    },
    ["iced_green_tea"] = {
        Label = "Iced Green Tea", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_iced_tea_lemon"] = {
        Label = "Iced Tea with Lemon", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_iced_tea_peach"] = {
        Label = "Peach Iced Tea", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_iced_tea_sugar"] = {
        Label = "Sweet Iced Tea", Mode = "DRINK", Prop = "p_mugcoffee01x",
        Metabolism = { hunger = 0, thirsty = 28, stress = -10, health = 0, stamina = 12 },
        Times = 4, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── soft drinks ─────────────────────────────────────────────────────────
    ["consumable_asian_soda_blueberry"] = {
        Label = "Blueberry Soda", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_juice_orange"] = {
        Label = "Fresh Orange Juice", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["milk"] = {
        Label = "Milk", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_asian_soda_orange"] = {
        Label = "Orange Soda", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["peach_sunrise_mocktail"] = {
        Label = "Peach Sunrise Mocktail", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_lemonade_raspberry"] = {
        Label = "Raspberry Lemonade", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_raspberrywater"] = {
        Label = "Raspberry Water", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_bottle_sarsaparilla"] = {
        Label = "Sarsaparilla", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 10 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_lemonade_strawberry"] = {
        Label = "Strawberry Lemonade", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_asian_soda_strawberry"] = {
        Label = "Strawberry Soda", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sunsweet_lemonade"] = {
        Label = "Sun Sweet Lemonade", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 34, stress = -6, health = 2, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── milkshakes ──────────────────────────────────────────────────────────
    ["consumable_float_cola_cherry"] = {
        Label = "Cherry Cola Float", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 10, thirsty = 26, stress = -12, health = 0, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_milkshake_chocolate"] = {
        Label = "Chocolate Milkshake", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 10, thirsty = 26, stress = -12, health = 0, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["consumable_milkshake_strawberry"] = {
        Label = "Strawberry Milkshake", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 10, thirsty = 26, stress = -12, health = 0, stamina = 5 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── water ───────────────────────────────────────────────────────────────
    ["water"] = {
        Label = "Water", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 45, stress = -2, health = 0, stamina = 3 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false, Returns = false,
    },

    -- ── beer and wine ───────────────────────────────────────────────────────
    ["beer"] = {
        Label = "Beer", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 18, stress = -15, health = 0, stamina = 0 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["black_hand_martini"] = {
        Label = "Black Hand Martini", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 14, stress = -15, health = 0, stamina = 0 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["dons_gold"] = {
        Label = "Don's Gold", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 14, stress = -15, health = 0, stamina = 0 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["hells_drip"] = {
        Label = "Hell's Drip", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 14, stress = -8, health = 0, stamina = 15 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = 12, OverPowerHealth = false,
    },
    ["Moscato_Rose_Wine"] = {
        Label = "Moscato Rosé", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 14, stress = -15, health = 0, stamina = 0 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["raspberryale"] = {
        Label = "Raspberry Ale", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 14, stress = -15, health = 0, stamina = 0 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["Shady_Lady_Kiss_Cocktail"] = {
        Label = "Shady Lady's Kiss Cocktail", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 14, stress = -15, health = 0, stamina = 0 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wine"] = {
        Label = "Wine", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 2, thirsty = 14, stress = -15, health = 0, stamina = 0 },
        Times = 3, Alcohol = 0.5, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── spirits ─────────────────────────────────────────────────────────────
    ["absinthe"] = {
        Label = "Absinthe", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -28, health = -4, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["banana_rum"] = {
        Label = "Banana Rum", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["blood_oath"] = {
        Label = "Blood Oath", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cherry_rum"] = {
        Label = "Cherry Rum", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["ferrymans_reserve"] = {
        Label = "Ferryman's Reserve", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["honey_rum"] = {
        Label = "Honey Rum", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["appleCrumbMoonshine"] = {
        Label = "Minty Berry Moonshine", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["moonshine"] = {
        Label = "Moonshine", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["rum"] = {
        Label = "Rum", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["sicilian_crossfire"] = {
        Label = "Sicilian Crossfire", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["soborno"] = {
        Label = "Soborno Liquor", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["tequila"] = {
        Label = "Tequila", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["the_enforcer"] = {
        Label = "The Enforcer", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["tropicalPunchMoonshine"] = {
        Label = "Tropical Punch Moonshine", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["vodka"] = {
        Label = "Vodka", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["whisky"] = {
        Label = "Whisky", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["widows_vintage"] = {
        Label = "Widow's Vintage", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wildCiderMoonshine"] = {
        Label = "Wild Cider Moonshine", Mode = "DRINK", Prop = "p_bottle010x",
        Metabolism = { hunger = 0, thirsty = 6, stress = -22, health = -2, stamina = 0 },
        Times = 3, Alcohol = 1, Effect = "PlayerDrunk01", OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── smokes and tobacco ──────────────────────────────────────────────────
    ["chewing_tobacco"] = {
        Label = "Chewing Tobacco", Mode = "EAT", Prop = "p_cigar01x",
        Metabolism = { hunger = -4, thirsty = -6, stress = -30, health = -3, stamina = 4 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cigar"] = {
        Label = "Cigar", Mode = "SMOKE", Prop = "p_cigar01x",
        Metabolism = { hunger = -4, thirsty = -6, stress = -30, health = -3, stamina = 4 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["cigarette"] = {
        Label = "Cigarette", Mode = "SMOKE", Prop = "p_cigar01x",
        Metabolism = { hunger = -4, thirsty = -6, stress = -25, health = -3, stamina = 4 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },
    ["wildflower_cigar"] = {
        Label = "Wildflower Cigar", Mode = "SMOKE", Prop = "p_cigar01x",
        Metabolism = { hunger = -4, thirsty = -6, stress = -38, health = -3, stamina = 4 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = false,
    },

    -- ── medicine ────────────────────────────────────────────────────────────
    ["army_medicine"] = {
        Label = "Army Medicine", Mode = "SYRINGE", Prop = false,
        Metabolism = { hunger = 0, thirsty = 0, stress = -5, health = 40, stamina = 15 },
        Times = 1, Alcohol = false, Effect = false, OverPowerStamina = false, OverPowerHealth = 15,
    },
    ["ranchers_tonic"] = {
        Label = "Rancher's Tonic", Mode = "DRINK", Prop = false,
        Metabolism = { hunger = 0, thirsty = 15, stress = -5, health = 20, stamina = 20 },
        Times = 3, Alcohol = false, Effect = false, OverPowerStamina = 12, OverPowerHealth = 12,
    },
}
