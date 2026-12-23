--[[
    Poggy Stagecoach - translations

    Every player-facing string lives here. %s is filled in by the script: keep it. The "ui"
    block is the screen's own words. Names of posts and coaches are in config.lua.
]]

Config.Language = "en" -- Options: "en"

Translations = {
    ["en"] = {
        blip          = "Stagecoach",
        coach         = "Stagecoach",
        coach_to      = "Coach to %s",
        talk          = "Hire a coach",
        climb_aboard  = "Climb aboard",
        stop_here     = "Stop here",
        get_out       = "Get out",
        hurry         = "Step on it",
        skip          = "Skip the ride",
        extra_price   = "%s ($%s)",
        skip_for      = "%s, about %s min",
        your_marker   = "your map marker",

        coming        = "One moment. The %s is being brought round.",
        waiting       = "Your coach is here. Climb aboard.",
        leaving       = "Next stop: %s.",
        hurrying      = "The driver cracks the whip. Hold on to your hat.",
        arrived       = "%s. Mind the step.",
        stopped       = "The driver pulls up.",
        driver_waits  = "The driver waits %s seconds for you.",
        missed        = "Nobody climbed aboard, so the coach has left.",
        given_back    = "You were given $%s back.",

        already       = "You already have a coach on the road.",
        too_far       = "You are too far away.",
        no_place      = "The driver does not go there.",
        no_marker     = "Put a marker on your map first.",
        no_road       = "No coach road leads there.",
        too_short     = "That is close enough to walk.",
        fare_changed  = "The fare has just changed. Look again.",
        cannot_afford = "You need $%s for that.",
        closed        = "No coaches run from here today.",
        coach_gone    = "That coach has gone.",
        coach_full    = "Every seat is taken.",
        no_seat       = "You could not get in. Try again.",
        no_coach      = "No coach could be found just now.",
        cannot_go_on  = "The driver cannot go any further.",
        one_moment    = "One moment...",
        try_again     = "That did not work. Try again.",

        ui = {
            from = "From %s", where = "Where to?", which = "Which coach?",
            marker = "Your map marker", walk = "Then about %s m on foot",
            km = "%s km", min = "about %s min",
            seat = "1 seat", seats = "%s seats", horse = "1 horse", horses = "%s horses",
            fare = "Fare", free = "Free", hire = "Hire this coach", hiring = "Calling it...",
            pick = "Pick where you want to go.", pick_coach = "Pick a coach.",
            friends = "Friends can climb in when it stops for you.",
            to_go = "%s to go",
            trail_title = "%s to %s", trail_start = "The coach sets out for %s.", trail_pass = "You pass %s.", trail_there = "You have reached %s.",
            trail_next = "Next landmark", trail_far = "Travelled", trail_left = "Still to go", trail_time = "Time left",
            trail_pace = "Pace", trail_steady = "Steady", trail_fast = "Grueling",
        },
        -- Skipping the ride: a few of these, picked at random, are told on the way. Add your own.
        trail_lines = {
            "The driver waters the horses.",
            "A wagon passes the other way. Hats are tipped.",
            "Dust on the road. You cover your nose.",
            "The driver tells a story about a bear. It grows every mile.",
            "A wheel hits a rut. Your hat lands in your lap.",
            "You doze off for a while.",
            "The driver counts the mail bags. Then counts them again.",
            "Something howls, far off. The horses step a little quicker.",
            "A deer watches you go by.",
            "The driver hums the same tune again.",
            "The weather holds.",
            "Somebody is snoring. It may be you.",
            "The road forks. The driver does not even slow down.",
            "An old signpost, too weathered to read.",
            "The smell of woodsmoke, and nobody in sight.",
            "A hawk keeps you company for a mile.",
            "The coach creaks like a ship.",
            "Wild horses on the ridge. Yours pretend not to notice.",
            "The driver points out where the last coach was robbed.",
            "You count fence posts, and lose count.",
            "A stone in a hoof. The driver sees to it.",
            "You share the last of the biscuits.",
            "The seat has not grown any softer.",
            "Nobody has died of dysentery.",
        },
    },
}

--- A line in the chosen language, falling back to English, then to its name.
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
function StageWords()
    local out = {}
    for k, v in pairs(Translations["en"].ui) do out[k] = v end
    for k, v in pairs((Translations[Config.Language] or {}).ui or {}) do out[k] = v end
    return out
end

--- Money as it is written.
function StageMoney(n) return ("%.2f"):format(tonumber(n) or 0) end
