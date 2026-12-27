--[[
    poggy_emotes - every word a player sees.

    Change the text, not the keys. %s is replaced by the script; keep it, and
    keep the order when a line has more than one.

    Add a language by copying the whole ["en"] block, renaming it, and putting
    its name in Config.Language in config.lua.
]]

Translations = {
    ["en"] = {
        -- Chat and command help
        ["cmd_menu_help"]       = "Opens the emote menu.",
        ["cmd_play_help"]       = "Plays an emote. Type /emotes for the full list.",
        ["cmd_play_arg"]        = "Emote name",
        ["cmd_play_arg_help"]   = "The name in brackets in the emote menu.",
        ["cmd_shared_help"]     = "Opens the shared emotes: hugs, dances and more, with somebody close to you.",
        ["cmd_shared_arg_help"] = "Optional: the emote to open it on, for example hug.",
        ["cmd_cancel_help"]     = "Stops the emote you are playing and puts away any prop.",
        ["cmd_ragdoll_help"]    = "Drops your character limp on the ground. Again to get up.",

        -- Refusals
        ["unknown_emote"]       = "There is no emote called '%s'.",
        ["unknown_shared"]      = "There is no shared emote called '%s'.",
        ["no_emote_playing"]    = "You are not playing an emote.",
        ["cannot_mounted"]      = "You cannot do that while mounted.",
        ["cannot_swimming"]     = "You cannot do that in the water.",
        ["cannot_right_now"]    = "You cannot do that right now.",
        ["no_favourites"]       = "Favourites are turned off on this server.",
        ["ragdoll_cooldown"]    = "Give it a moment before you drop again.",
        ["nearby_gone"]         = "That is not there any more.",
        ["nearby_in_use"]       = "Someone is already using that.",
        ["nearby_cant_reach"]   = "You cannot get there.",
        ["nearby_not_allowed"]  = "Only a dev can block a Nearby action.",
        ["nearby_blocked_ok"]   = "%s is now off the Nearby tab everywhere. It is in Config.Nearby.Blocked.",
        ["nearby_blocked_here_ok"] = "%s is now off the Nearby tab at this spot. It is in Config.Nearby.Blocked.",
        ["nearby_unblocked_ok"] = "%s is back on the Nearby tab.",
        ["nearby_block_failed"] = "That could not be written to config.lua. The server console says why.",

        -- The menu
        ["ui_title"]            = "Emotes",
        ["ui_search"]           = "Search emotes",
        ["ui_no_results"]       = "No emote matches that.",
        ["ui_no_favourites"]    = "Star an emote and it will appear here.",
        ["ui_no_recent"]        = "Emotes you play will appear here.",
        ["ui_play"]             = "Play",
        ["ui_preview"]          = "Watch it first",
        ["ui_favourite_add"]    = "Add to favourites",
        ["ui_favourite_remove"] = "Remove from favourites",
        ["ui_close"]            = "Close",
        ["ui_cancel_emote"]     = "Stop emote",
        ["ui_count"]            = "%s emotes",
        ["ui_holds"]            = "Holds",
        ["ui_prop"]             = "Prop",
        ["ui_props_only"]       = "Props only",
        ["ui_no_props"]         = "No prop emotes here.",
        ["ui_keep_open"]        = "Keep menu open",
        ["ui_hint_keys"]        = "▶ watch first  ·  click name to play",
        ["ui_hint_nearby"]      = "walk about, the list follows  ·  click to do it  ·  Tab next thing",
        ["ui_nearby_block"]     = "Block everywhere",
        ["ui_nearby_block_confirm"] = "Block '%s' for everyone?",
        ["ui_nearby_block_here"] = "Here only",
        ["ui_nearby_block_all"] = "Everywhere",
        ["ui_nearby_block_no"]  = "Cancel",
        ["ui_nearby_unblock"]   = "Allow again",
        ["ui_nearby_blocked"]   = "Blocked",
        ["ui_nearby_chain"]     = "carry",
        ["ui_nearby_chain_tip"] = "Two parts: pick it up, carry it, set it down where the game puts it.",
        ["ui_no_nearby"]        = "Nothing to do around here.",
        ["ui_nearby_tag"]       = "Nearby",
        ["nearby_wall"]         = "Wall",
        ["nearby_spot"]         = "Spot",

        -- Shared emotes. In the questions, the first %s is the person and the
        -- second is the emote.
        ["shared_person"]       = "Player %s",
        ["shared_question"]     = "%s offers you: %s",
        ["shared_your_part"]    = "Your part: %s",
        ["shared_yes"]          = "Yes",
        ["shared_no"]           = "No",
        ["shared_waiting"]      = "You asked %s. Waiting for an answer.",
        ["shared_coming"]       = "%s said yes.",
        ["shared_said_no"]      = "%s said no.",
        ["shared_no_answer"]    = "%s did not answer.",
        ["shared_cannot"]       = "%s cannot do that right now.",
        ["shared_busy"]         = "%s is busy with somebody else.",
        ["shared_you_busy"]     = "Finish what you are doing with the other person first.",
        ["shared_wait"]         = "%s said no a moment ago. Give it a little time.",
        ["shared_too_far"]      = "They are too far away.",
        ["shared_apart"]        = "You could not get close enough to each other.",
        ["shared_ended"]        = "The other person stopped.",
        ["shared_no_chair"]     = "There is no free chair close by, so it plays where you stand.",
        ["ui_shared_title"]     = "Shared emotes",
        ["ui_shared_sub"]       = "Hugs, dances and more, with somebody close to you",
        ["ui_shared_all"]       = "All",
        ["ui_shared_search"]    = "Search shared emotes",
        ["ui_shared_choose"]    = "Choose an emote from the list.",
        ["ui_shared_you"]       = "You",
        ["ui_shared_them"]      = "Them",
        ["ui_shared_switch"]    = "Switch parts",
        ["ui_shared_same"]      = "You both do the same.",
        ["ui_shared_seat"]      = "Played on a chair. If one is free close by, the one who sits takes it first.",
        ["ui_shared_ask"]       = "Ask",
        ["ui_shared_keys"]      = "Enter: choose, then ask  ·  Left / Right: switch parts",
        ["ui_shared_pick"]      = "Who with?",
        ["ui_shared_nobody"]    = "Nobody is close enough. Walk up to somebody and they will show up here.",
        ["ui_shared_back"]      = "All emotes",
        ["ui_shared_tag"]       = "For two",

        -- The two parts of a shared emote, for one that has no names of its own for them
        ["part_man"]            = "The man's part",
        ["part_woman"]          = "The woman's part",
        ["part_first"]          = "First part",
        ["part_second"]         = "Second part",

        -- The groups in the shared emotes window
        ["group_close"]         = "Affection",
        ["group_dance"]         = "Dances",
        ["group_sit"]           = "Sitting",
        ["group_photo"]         = "Photographs",
        ["group_other"]         = "Other",

        -- Category names
        ["cat_shared"]          = "Shared",
        ["cat_nearby"]          = "Nearby",
        ["cat_favourites"]      = "Favourites",
        ["cat_recent"]          = "Recent",
        ["cat_gestures"]        = "Gestures & Reactions",
        ["cat_conversation"]    = "Conversation",
        ["cat_idle"]            = "Idle & Leaning",
        ["cat_sitting"]         = "Sitting & Laying",
        ["cat_working"]         = "Working",
        ["cat_consume"]         = "Eat, Drink & Smoke",
        ["cat_instruments"]     = "Instruments",
        ["cat_dance"]           = "Dance",
        ["cat_injury"]          = "Injury",
    },
}
