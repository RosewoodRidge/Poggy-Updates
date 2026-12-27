--[[
    Poggy Pawn Shop - translations

    Every player-facing string lives here. %s is filled in by the script: keep it. The "ui" block is the
    screen's own words, and {n}, {price}, {days} and the like in it are filled in there. Names of shops and
    collector's pieces are in config.lua.
]]

Config.Language = "en" -- Options: "en"

Translations = {
    ["en"] = {
        blip          = "Pawn Shop",
        talk          = "Talk to the pawnbroker",

        try_again     = "The pawnbroker did not hear you. Try again.",
        too_far       = "You are too far from the counter.",
        busy          = "One thing at a time.",
        nothing       = "Pick something to pawn first.",
        changed       = "Prices or your bags changed just now. Have another look.",
        too_many      = "You have too many things pawned here. Buy some back first.",
        pawned        = "You were paid $%s. Everything is held for you for %s days.",
        not_taken     = "Something went wrong and nothing was taken from you.",
        some_taken    = "You were paid $%s. Something went wrong with the rest, and it was not taken.",
        kept          = "Something went wrong. Your %s is behind the counter: collect it for nothing.",
        no_ticket     = "Too late. It has gone on the shelf.",
        no_money      = "You cannot afford that.",
        no_room       = "You have no room for that.",
        given_back    = "Something went wrong. Your money was given back.",
        collected     = "You have your %s back.",
        gone          = "Somebody else bought it first.",
        bought        = "You bought %s for $%s.",

        ui = {
            tab_pawn       = "Pawn",
            tab_tickets    = "Buy back",
            tab_shelf      = "For sale",
            tab_collectors = "Collectors",

            all            = "All",
            kind_jewelry   = "Jewelry & watches",
            kind_gems      = "Gems",
            kind_metal     = "Gold & silver",
            kind_guns      = "Weapons",
            kind_tools     = "Tools",
            kind_furniture = "Furniture",
            kind_goods     = "Other goods",
            kind_collectors = "Collector's pieces",

            collector      = "Collector's piece",
            your_money     = "Your money",
            each           = "each",
            you_have       = "You have {n}",
            pawn_all       = "All",
            pawn_everything = "Pick everything",
            pawn_none      = "Clear",
            you_get        = "You get now",
            to_get_back    = "To buy it all back within {days} days",
            pawn           = "Pawn",
            pawning        = "Counting...",
            pawn_empty     = "You carry nothing the pawnbroker wants. He takes jewelry, watches, gems, gold, silver, weapons, tools and other goods worth something.",
            falls          = "The more you pawn, the less he pays for each",

            time_left      = "Time left",
            days           = "days",
            hours          = "hrs",
            minutes        = "min",
            seconds        = "sec",
            costs_back     = "Costs {price} to buy back",
            was_paid       = "You were paid {price}",
            free           = "Nothing to pay",
            collect        = "Buy back",
            collect_free   = "Collect",
            tick           = "When the time runs out, it goes up for sale.",
            tickets_empty  = "You have nothing pawned here.",
            time_up        = "Time is up",

            search         = "Search",
            buy            = "Buy",
            in_stock       = "{n} in stock",
            new_price      = "{price} new",
            shelf_empty    = "The shelves are bare. What nobody buys back in time ends up here.",
            shelf_none     = "Nothing here by that name.",

            pays_now       = "He pays today",
            sold_new       = "Sold new for {price}",
            up_since       = "Up {n}% on the price when new",
            goes_up        = "Goes up {price} in",
            at_top         = "At its highest",
            drops          = "Each one he takes in brings it down {n}%",
            costs_from     = "Buying one costs {price}",
            still_sold     = "Still sold in stores",
            stops          = "Stores stop selling it in",
            hold_on        = "From then on it goes up every {days} days. Hold on to yours.",
            you_own        = "You carry {n}",
            see_shelf      = "{n} on the shelf",
            pawn_this      = "Pawn yours",
            collectors_intro = "Things no store sells any more. The longer you hold on to them, the more they are worth.",
        },
    },
}

function T(key, ...)
    local set = Translations[Config.Language] or Translations["en"]
    local s = set[key] or Translations["en"][key] or key
    if select("#", ...) > 0 then
        local ok, out = pcall(string.format, s, ...)
        if ok then return out end
    end
    return s
end

--- The screen's words, English filling any gap.
function PawnWords()
    local out = {}
    for k, v in pairs(Translations["en"].ui) do out[k] = v end
    for k, v in pairs((Translations[Config.Language] or {}).ui or {}) do out[k] = v end
    return out
end
