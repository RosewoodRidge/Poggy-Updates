--[[
    Poggy Screens - settings

    Everything here can also be changed in game with /poggy (Poggy Screens).
    Words players read are in translations.lua.
]]

Config = {}

-- The chat command that places and edits screens: /screen
Config.Command = "screen"

-- ── Who may place a screen ────────────────────────────────────────────────
Config.Place = {
    -- "everyone": any player. "listed": only the jobs and characters below. "admins": admins only.
    -- Admins may always place.
    Who = "everyone",
    -- Jobs that may place when Who is "listed". job is the job name as your framework spells it;
    -- rank is the lowest rank that may (0 = every rank). Example: { job = "sheriff", rank = 2 },
    Jobs = {},
    -- Character ids that may place when Who is "listed", whatever their job. Example: 12, 57
    Characters = {},
    -- Most screens one character may have up at once. 0 = no limit. Admins are not limited.
    MaxPerCharacter = 3,
}

-- ── Who may change or remove screens they do not own ──────────────────────
-- A screen's owner and admins always may.
Config.Manage = {
    -- Jobs that may change or remove any screen. Example: { job = "sheriff", rank = 0 },
    Jobs = {},
    -- Character ids that may change or remove any screen.
    Characters = {},
}

-- ── Shows ─────────────────────────────────────────────────────────────────
-- A show is a video or picture that starts on a screen at set times of the real day.
Config.Shows = {
    -- false = no shows at all
    Enabled = true,
    -- Jobs that may schedule shows on screens they can change. Admins always may.
    Jobs = {},
    -- Character ids that may schedule shows on screens they can change.
    Characters = {},
    -- Most shows one screen may have scheduled.
    MaxPerScreen = 6,
    -- Most slides in one show.
    MaxShowSlides = 5,
    -- The shortest "every N minutes" a show may repeat at.
    MinEveryMinutes = 5,
    -- Players within this many metres of the screen are told a show is about to start.
    AnnounceDistance = 60.0,
}

-- ── The pack maker (/screen pack) ─────────────────────────────────────────
-- Turns a link to a picture into a picture screens can show, in game, with no server
-- restart. It needs the resource poggy_screens_pack_live started (the pictures are kept there).
Config.Packs = {
    -- false = nobody can use the pack maker
    Enabled = true,
    -- true = every player sees "Upload a picture" on the /screen panel and in the editor's gallery
    -- (so somebody renting a space can put their own picture on it) and may make pictures.
    -- false = only admins and the jobs and characters below (they are the pack maker's own people:
    -- they may remove anyone's picture and are not held to the limit per character).
    Everyone = false,
    -- Jobs that may use the pack maker. Admins always may. Example: { job = "newspaper", rank = 2 },
    Jobs = {},
    -- Character ids that may use the pack maker, whatever their job.
    Characters = {},
    -- Most pictures one character may have made (0 = no limit). It matters when Everyone is true:
    -- a player can remove only pictures they made, and makes room that way.
    MaxPerCharacter = 5,
    -- The largest picture file the server will fetch from a link, in megabytes.
    MaxDownloadMB = 8,
    -- Most pictures that can be made this way. Every player downloads them when they join.
    MaxPictures = 40,
    -- May the sharper quality (1024 x 576) be chosen? false = only 512 x 288, which is a quarter of the download.
    AllowLarge = true,
    -- Leave false unless new pictures show "Missing media" until the next server restart.
    -- true = the server also runs "refresh" before it starts the pack again. That needs this
    -- line in server.cfg (with your folder name if you renamed poggy_screens):
    --   add_ace resource.poggy_screens command.refresh allow
    UseRefresh = false,
}

-- ── Rent ──────────────────────────────────────────────────────────────────
-- Two kinds, each with its own switch. Both are off until you switch them on.
Config.Rent = {
    -- true = a screen a player places anywhere costs rent for each day it is up, by its size
    -- (Prices). They pay for the first days when placing it and add days from the /screen panel.
    -- When the time is up the screen goes blank until they pay again. Screens that were already
    -- up when you switch this on stay free.
    Anywhere = false,
    -- true = spaces. Staff put a screen up and mark it "A space players rent" in the editor.
    -- A player standing beside it is offered it, pays by the day, and chooses what it shows;
    -- they cannot move it or change its look. When the time is up it is empty for the next player.
    Spaces = false,
    -- What a day costs for each size of screen: small, medium, large. A space can have its own price.
    Prices = { s = 5, m = 10, l = 25 },
    -- The money rent is paid in: "cash" ("money" means the same) or another currency your framework has, such as "gold".
    Currency = "cash",
    -- The fewest and most days that can be paid for. Nobody can be paid up further ahead than MaxDays.
    MinDays = 1,
    MaxDays = 30,
    -- How long one rented day lasts, in real hours. 24 = a real day.
    DayHours = 24,
    -- Take a blank screen down for good this many days after its rent ran out. 0 = never: it
    -- stays up, blank, until its owner pays or removes it. (Spaces are never taken down.)
    RemoveAfterDays = 0,
    -- true = a space nobody rents shows "Space to rent" and its price. false = it is blank.
    ShowToRentCard = true,
    -- A picture of your own for empty spaces, in place of those words: one for each shape of
    -- screen, because a banner and a poster are not the same shape. Give the picture's name as
    -- /screen media lists it, such as "live/space_banner". "" = the words. Make one with
    -- /screen pack: 1024 x 576 for landscape, 576 x 1024 for portrait, 768 x 768 for square,
    -- 1536 x 512 for a banner or a nameplate.
    ToRentPictures = { landscape = "", portrait = "", square = "", banner = "", nameplate = "" },
    -- Most spaces one character may rent at once. 0 = no limit.
    MaxSpacesPerCharacter = 1,
    -- Jobs that pay no rent on screens they place anywhere. Admins never pay. Example: { job = "sheriff", rank = 0 },
    FreeJobs = {},
    -- Character ids that pay no rent on screens they place anywhere.
    FreeCharacters = {},
    -- Jobs that run spaces of their own, such as a newspaper selling advertising. A member of
    -- rank or above may put up spaces for the job, set their price, move and remove them, and
    -- change what a renter put on one. The rent players pay for the job's spaces is kept as the
    -- job's takings; a member of rank collect or above collects it from the /screen panel.
    -- Example: { job = "newspaper", rank = 0, collect = 2 },
    SpaceJobs = {},
    -- With Poggy Banking 3.1.0 or newer: when the job has a job account at the bank, the rent
    -- goes straight into it, and its members take it out at any bank counter. A job with no
    -- job account keeps its takings here. false: never use the bank.
    PayToBank = true,
    -- Character ids that may put up spaces and set their price, whatever their job. Like admins,
    -- they also need to be able to change any screen (Config.Manage) to change spaces later.
    SpaceCharacters = {},
}

-- ── Screens ───────────────────────────────────────────────────────────────
Config.Screens = {
    -- The size a new screen starts as: "s" (1.2 m wide), "m" (2 m) or "l" (3.6 m).
    DefaultSize = "m",
    -- The kind a new screen starts as: "l" is lit by the sun and lamps like a painted board,
    -- "g" glows by itself like a lit screen (bright at night).
    DefaultKind = "l",
    -- May players choose the glowing kind? false = only world-lit screens can be placed.
    AllowGlow = true,
    -- How near (metres) a player must be to hear a new screen. Its picture is seen from
    -- Config.Draw.SeeFrom, or from this range if that is larger.
    DefaultRange = 25.0,
    -- The smallest and largest range a player may give a screen.
    MinRange = 5.0,
    MaxRange = 60.0,
    -- How far in front of the player (metres) a new screen first appears.
    PlaceDistance = 3.0,
    -- How far from themselves (metres) a player may put or move a screen.
    MaxPlaceDistance = 15.0,
    -- How near (metres) a player must stand to a screen for the "Edit screen" prompt to show, and
    -- the "Rent this space" prompt on an empty space. Measured to the nearest edge of the screen.
    PromptDistance = 1.5,
    -- How near (metres) a screen must be for /screen edit and the other /screen commands, and for
    -- "Edit the screen beside me" in the /screen panel.
    EditDistance = 3.5,
    -- How far (metres) above a player's head a screen may hang and still count as beside them, for
    -- both distances above. Height up to this much is not counted, so a screen high on a wall can be
    -- edited from the ground under it. 0 = height counts like any other distance.
    ReachUp = 5.0,
    -- true = a player standing beside a screen they may change is offered "Edit screen" (the Edit key).
    -- false = no prompt and no key; screens are changed from the /screen panel or with /screen edit.
    EditPrompt = true,
    -- How far (metres) the /screen panel looks for other players' screens you may change.
    -- Your own screens are always listed, wherever they are.
    HomeNearby = 60.0,
    -- true = frames, billboards, easels and the like are solid. false = players walk through them.
    Collision = true,
}

-- The key that opens the editor beside a screen you may change (G by default).
Config.EditKey = 0x760A9C6F

-- ── Slides ────────────────────────────────────────────────────────────────
Config.Slides = {
    -- Most slides in one screen's playlist.
    MaxSlides = 20,
    -- Most letters on one text slide (it also holds at most 10 lines).
    MaxTextLength = 300,
    -- How long (seconds) a new slide stays.
    DefaultSeconds = 8,
    -- The shortest and longest a slide may stay (seconds). Videos always play their full length.
    MinSeconds = 2,
    MaxSeconds = 600,
    -- How long (seconds) the "missing media" card stays when a slide's picture or video is not on the server.
    MissingSeconds = 5,
}

-- ── Drawing ───────────────────────────────────────────────────────────────
Config.Draw = {
    -- The most a screen's own range counts for (metres), however large it was set.
    MaxDistance = 60.0,
    -- Every screen's picture is seen from this far (metres), however short its own range. A
    -- screen's range is then how far its sound carries. 0 = a picture is seen only inside its
    -- screen's range, as before 0.7.1. 115 is the most: the game draws the models to 120.
    -- Only six screens of one shape and size can show a picture at once (the nearest six).
    SeeFrom = 100.0,
    -- true = a picture comes in and goes out softly over the last fifth of that distance.
    -- false = it appears and goes all at once.
    Fade = true,
    -- true = when more screens of one shape and size are near than can be drawn at once (six),
    -- the ones a player stands behind give way first (they cannot be seen from there).
    HideBehind = true,
    -- Words and plain colours come out paler on a screen than asked for; they are darkened by
    -- this power first. 2.2 suits most displays; 1 = no correction.
    ColourPower = 2.2,
    -- Where words land depends on the shape of the player's display. 0 = work it out
    -- (width / height). Set a number such as 1.78 only if words sit off-centre for everyone.
    TextAspect = 0,
    -- After the screens are drawn, the game's words are pointed back at the player's own screen,
    -- so names and statuses other scripts draw over players do not land on a screen. 0 is the
    -- player's own screen in RedM. false = not pointed back (only to rule this out when testing).
    ResetTarget = 0,
    -- The gallery's thumbnails are drawn straight onto the player's display, where a picture
    -- looks stronger (more contrast, deeper colour) than on a screen in the world. They are
    -- softened by this much, in percent, to match. 0 = not softened; 60 is the most.
    GallerySoften = 10,
}

-- ── Glowing screens after dark ────────────────────────────────────────────
Config.Night = {
    -- true = glowing screens are dimmed at night so they are not a bright slab.
    Dim = true,
    -- How bright a glowing screen is at night, in percent of its daytime brightness.
    Percent = 30,
    -- The in-game hours night starts and ends (dusk and dawn fade over the hour before and after).
    From = 21,
    To = 5,
}

-- ── The lamp ──────────────────────────────────────────────────────────────
-- A screen with its lamp on is lit from the front by a warm light.
Config.Lamp = {
    -- The lamp's colour.
    Colour = "#ffd6aa",
    -- How far the light reaches (metres) and how strong it is.
    Reach = 4.5,
    Strength = 2.5,
}

-- ── Sound ─────────────────────────────────────────────────────────────────
Config.Sound = {
    -- false = videos play without sound for everyone.
    Enabled = true,
    -- How loud video sound is, in percent. Players can turn it down for themselves with /screen sound.
    Volume = 80,
    -- Most screens a player hears at once; the loudest win.
    MaxAtOnce = 3,
}

-- ── Colours offered in the editor ─────────────────────────────────────────
-- name is shown to the player; colour is the paint.
Config.Colours = {
    { name = "Gold",       colour = "#e9c46a" },
    { name = "Parchment",  colour = "#f1e3c4" },
    { name = "White",      colour = "#ffffff" },
    { name = "Silver",     colour = "#b8b8b8" },
    { name = "Red",        colour = "#b3261e" },
    { name = "Rust",       colour = "#a8542a" },
    { name = "Green",      colour = "#3f7d4a" },
    { name = "Blue",       colour = "#2f5d8a" },
    { name = "Navy",       colour = "#14283c" },
    { name = "Wine",       colour = "#4a1720" },
    { name = "Dark wood",  colour = "#1e1610" },
    { name = "Black",      colour = "#0a0a0a" },
}

-- ── Letterings offered in the editor ──────────────────────────────────────
-- name is shown to the player. id is the game's own number for the lettering.
-- wide is how much room the lettering takes. 0 = the width Poggy Screens has measured for it
-- (20, the old value, means the same). Set a number only if that lettering's long lines run
-- off the edge of a screen (lower it) or stop well short (raise it): Poster is 40, a broad
-- lettering about 28, a narrow one about 60.
-- The names are the game's other font numbers until someone gives them a better name. A number
-- that shows no words on a screen can be removed.
Config.Fonts = {
    { name = "Poster",       id = 1,  wide = 0 },
    { name = "Lettering 2",  id = 6,  wide = 0 },
    { name = "Lettering 3",  id = 7,  wide = 0 },
    { name = "Lettering 4",  id = 9,  wide = 0 },
    { name = "Lettering 5",  id = 10, wide = 0 },
    { name = "Lettering 6",  id = 11, wide = 0 },
    { name = "Lettering 7",  id = 15, wide = 0 },
    { name = "Lettering 8",  id = 23, wide = 0 },
    { name = "Lettering 9",  id = 0,  wide = 0 },
    { name = "Lettering 10", id = 2,  wide = 0 },
    { name = "Lettering 11", id = 3,  wide = 0 },
    { name = "Lettering 12", id = 4,  wide = 0 },
    { name = "Lettering 13", id = 5,  wide = 0 },
    { name = "Lettering 14", id = 8,  wide = 0 },
    { name = "Lettering 15", id = 12, wide = 0 },
    { name = "Lettering 16", id = 13, wide = 0 },
    { name = "Lettering 17", id = 14, wide = 0 },
    { name = "Lettering 18", id = 16, wide = 0 },
    { name = "Lettering 19", id = 17, wide = 0 },
    { name = "Lettering 20", id = 18, wide = 0 },
    { name = "Lettering 21", id = 19, wide = 0 },
    { name = "Lettering 22", id = 20, wide = 0 },
    { name = "Lettering 23", id = 21, wide = 0 },
    { name = "Lettering 24", id = 22, wide = 0 },
    { name = "Lettering 25", id = 24, wide = 0 },
    { name = "Lettering 26", id = 25, wide = 0 },
}

-- Prints what the script is doing to the console (F8 and the server console). Leave off on a live server.
Config.Debug = false
