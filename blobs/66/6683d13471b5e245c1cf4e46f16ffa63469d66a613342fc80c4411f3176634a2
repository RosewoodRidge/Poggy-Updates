--[[
    Poggy Pinboard - every word players see. Copy the "en" part, change "en" to your language,
    translate the right-hand side, and set Config.Language to it. Keep %s, {n} and {price}.
]]

Translations = {
    ["en"] = {
        blip            = "Pinboard",
        blip_name       = "Pinboard: %s",
        look            = "Look at the board",
        placing         = "Turn it with the left and right arrow keys",
        place_here      = "Put it here",
        place_back      = "Back",

        try_again       = "That did not work. Please try again.",
        too_far         = "You are too far from the board.",
        busy            = "One moment, please.",
        not_your_board  = "You may not pin anything on this board.",
        board_full      = "This board is full. Come back when something has come down.",
        too_many        = "You already have %s pins on this board. Take one down first.",
        no_pictures     = "Pictures are switched off on this server.",
        no_money        = "You need $%s to pin this.",
        empty_note      = "Write something first.",
        off_board       = "It does not fit there. Move it further in.",
        covers          = "It covers too much of somebody else's pin.",
        upload_bad      = "The pin did not arrive whole. Please try again.",
        pinned          = "It is on the board.",
        pin_gone        = "It is not there any more.",
        not_yours       = "That is not yours to take down.",
        taken_down      = "Taken down.",

        bad_link        = "That is not a link to a picture. It should start with https://",
        private_link    = "That link leads to a private address. Use a picture on the internet.",
        fetch_failed    = "The picture could not be reached. Check the link.",
        fetch_status    = "That website did not hand over the picture (%s). Try another link.",
        too_big         = "That picture is larger than %s MB.",
        not_picture     = "There is no picture behind that link. Right-click the picture itself and copy its address.",

        not_staff       = "Only staff can do that.",
        in_game_only    = "This command only works in the game.",
        board_needs_name = "Give the board a name.",
        board_in_config = "This board is in the settings (/poggy, Pinboard). Change it there.",
        board_up        = "%s is up.",
        board_saved     = "%s is saved.",
        board_down      = "%s is taken down.",

        -- in Discord
        log_new         = "New pin: %s",
        log_gone        = "Pin taken down: %s",
        log_gone_by     = "%s took down a pin by %s",
        log_character   = "character %s",

        -- on the screen
        ui = {
            pins           = "{n} of {most} pins",
            write          = "Write a note",
            picture        = "Pin a picture",
            hint           = "Click anything on the board to look at it up close.",
            empty          = "Nothing is pinned here yet.",
            not_allowed    = "Only some jobs may pin on this board. You can read it.",
            full           = "The board is full.",
            most_mine      = "You have {n} of {most} pins here.",
            costs          = "Pinning costs ${price}.",
            rough          = "Pictures on the board in the street look black?",
            rough_on       = "Show rough ones",
            rough_off      = "Show sharp ones",

            link           = "Link to the picture",
            link_hint      = "Any size and shape. The board keeps its own copy, so the link may stop working later.",
            get            = "Get it",
            getting        = "Getting it...",
            again          = "Another picture",
            look           = "Look",
            look_plain     = "As it is",
            look_old       = "Old photograph",
            caption        = "Words under it (optional)",
            paper          = "Paper",
            paper_letter   = "Letter",
            paper_notice   = "Notice",
            title          = "Headline",
            body           = "What it says",
            letters        = "{n} of {most} letters",
            signed         = "Signed (optional)",
            size           = "Size",
            size_1         = "Small",
            size_2         = "Medium",
            size_3         = "Large",
            size_4         = "Very large",
            days           = "Stays up for",
            day            = "1 day",
            n_days         = "{n} days",
            forever        = "Until taken down",
            place          = "Drag it to where you want it on the board.",
            covers         = "It covers too much of another pin here.",
            pin            = "Pin it",
            pin_for        = "Pin it for ${price}",
            pinning        = "Pinning...",
            back           = "Back",
            bad_picture    = "This picture cannot be opened. Try another one.",

            left_days      = "{n} days left",
            left_day       = "1 day left",
            left_hours     = "{n} hours left",
            left_soon      = "Comes down soon",
            stays          = "Stays up",
            by             = "Pinned by {name}",
            remove         = "Take it down",
            sure           = "Really take it down?",

            staff_title    = "Pinboards",
            new_board      = "New board",
            name           = "Name",
            kind           = "Board",
            kind_standing  = "Standing, on posts",
            kind_wall      = "For a wall",
            kind_none      = "Only the planks",
            jobs           = "Only these jobs may pin (optional)",
            jobs_hint      = "Job names with commas between them",
            on_map         = "On the map",
            yes            = "Yes",
            no             = "No",
            put            = "Choose the place",
            put_again      = "Choose another place",
            put_hint       = "Look where it should go and click. Right click goes back.",
            has_place      = "The place is chosen.",
            save           = "Save",
            edit           = "Change",
            take_board     = "Take the board down",
            sure_board     = "Take down with all its pins?",
            in_settings    = "Set in /poggy",
            n_pins         = "{n} pins",
            no_boards      = "There are no boards yet.",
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
function PinWords()
    local out = {}
    for k, v in pairs(Translations["en"].ui) do out[k] = v end
    for k, v in pairs((Translations[Config.Language] or {}).ui or {}) do out[k] = v end
    return out
end
