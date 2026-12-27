--[[
    Poggy Pinboard - settings.

    Everything here can also be changed in game: type /poggy and open Pinboard.
    New boards are easiest to put up in game: type /pinboard.
]]

Config = {}

-- The language players see. The words are in translations.lua.
Config.Language = "en"

-- The command staff type to put up, move and take down boards.
Config.Command = "pinboard"

-- Who counts as staff: they put up boards, and can take down anybody's pin.
-- Admins (as poggy_core knows them) always count.
Config.StaffGroups = { "admin", "superadmin", "moderator" }

-- The key to look at a board, by the game's name or its number. INPUT_CONTEXT_X is R, 0x760A9C6F is G.
Config.Key = "INPUT_CONTEXT_X"

-- How close a player must be to a board to open it, in metres.
Config.Reach = 2.2

-- The most pins on one board.
Config.MaxPins = 16

-- The most pins one character can have on one board. 0: no limit.
Config.PerCharacter = 3

-- What pinning something costs. 0: free.
Config.Price = 0

-- How many real days a pin can stay up. The player picks one of these.
Config.Days = { 1, 3, 7 }

-- Staff may also pin something that stays until it is taken down.
Config.StaffForever = true

-- How much of somebody else's pin may be covered by newer ones, out of 100.
Config.MaxCover = 35

-- The most letters in a note.
Config.MaxLetters = 600

-- false: only notes, no pictures.
Config.Pictures = true

-- The largest picture a link may lead to, in MB. Any width and height is fine.
Config.MaxPictureMB = 10

-- Where the pins on the boards can be seen from, in metres.
Config.SeeFrom = 30.0

-- New pins show as a rough version first. Their sharp version reaches everybody together with
-- the others of the last while, so one busy board does not keep every player's game loading.
-- Seconds to wait for more pins after a new one.
Config.SharpAfter = 15
-- The least time between two rounds, in seconds.
Config.SharpEvery = 60
-- Leave false unless pins stay rough or turn black until the next server restart.
-- true = the server also runs "refresh" before poggy_pinboard_live starts again. That needs this
-- line in server.cfg (with your folder name if you renamed poggy_pinboard):
--   add_ace resource.poggy_pinboard command.refresh allow
Config.UseRefresh = false

-- The mark on the map. Sprite is the game's name for it, or its number. A board can have its own switched off with Blip = false.
Config.Blip = {
    Show   = true,
    Sprite = "blip_ambient_newspaper",
    Scale  = 0.2,
}

-- A Discord webhook for the pins. Leave it as it is for none.
Config.Webhook = "YOUR DISCORD WEBHOOK HERE"
-- What is sent there.
--   "all"       every new pin, and every pin taken down with who did it (for a staff channel)
--   "pictures"  only new pins with a picture: the board's name and the picture, not who pinned it
--               (for a channel players read)
Config.WebhookSends = "all"
-- The name the messages are posted under. Empty: "Pinboard", from translations.lua.
Config.WebhookName = ""
-- The colour of the line beside the message, as Discord counts colours.
Config.WebhookColor = 9132587

-- The boards that are always there. Boards put up in game with /pinboard are kept in the database.
--   Id     short name. Do not change it later: the pins are kept under it.
--   Kind   "standing" on its own posts, "wall" without posts, "none" only the planks (to hang on a
--          board or wall that is already there)
--   H      which way it is turned
--   Jobs   only these jobs may pin something on it, like { "police" }. Everybody can read it.
--   Blip   false: no mark on the map
-- When the map already has this very board at that place, it is used and no second one is put up.
Config.Boards = {
    { Id = "valentine",   Name = "Valentine",   Kind = "standing", X = -178.61,  Y = 639.23,   Z = 113.11, H = -125.88 },
    { Id = "rhodes",      Name = "Rhodes",      Kind = "standing", X = 1365.73,  Y = -1327.92, Z = 76.65,  H = 124.78 },
    { Id = "strawberry",  Name = "Strawberry",  Kind = "standing", X = -1756.64, Y = -404.87,  Z = 154.33, H = 156.39 },
    { Id = "blackwater",  Name = "Blackwater",  Kind = "standing", X = -802.56,  Y = -1207.26, Z = 42.71,  H = 5.61 },
    { Id = "saint_denis", Name = "Saint Denis", Kind = "standing", X = 2592.28,  Y = -1206.76, Z = 52.31,  H = 89.29 },
    { Id = "annesburg",   Name = "Annesburg",   Kind = "standing", X = 2937.11,  Y = 1306.84,  Z = 43.55,  H = -142.31 },
    { Id = "armadillo",   Name = "Armadillo",   Kind = "standing", X = -3623.91, Y = -2598.18, Z = -14.70, H = -123.94 },
    { Id = "tumbleweed",  Name = "Tumbleweed",  Kind = "standing", X = -5439.44, Y = -2927.67, Z = 0.01,   H = 24.56 },
}

-- Print what the script does in the consoles.
Config.Debug = false
