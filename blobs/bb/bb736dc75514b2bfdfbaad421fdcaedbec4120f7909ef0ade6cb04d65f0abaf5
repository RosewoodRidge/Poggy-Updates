--[[===========================================================================
    poggy_admin_blips · server/main.lua
    ---------------------------------------------------------------------------
    Who is staff, who is on the server and where, and which METHOD the blips
    use. Framework calls go through Poggy(verb, payload).

    METHODS (Config.METHOD, or live with the test command)

      hybrid   A player in range is followed through their ped (an attached
               blip: moved by the game every frame, no traffic). A player out
               of range has no ped on the admin's machine -- OneSync only
               streams what is near you -- so they get a coordinate blip from
               the server instead. The default.
      coords   Every blip is a coordinate blip moved by the server. How this
               script worked before 1.3.0.

    Three ways of forcing an attached blip at any distance were built and tried
    on 20 September 2026 (a huge culling radius on every player ped, a huge one
    on each admin, and SET_NETWORK_ID_ALWAYS_EXISTS_FOR_PLAYER). The owner chose
    hybrid and they were taken out: the culling natives are marked deprecated by
    Cfx, and they pay for a smoother map with every client's bandwidth.
===========================================================================]]--

local RESOURCE = GetCurrentResourceName()

--- Right-hand tip, the style this resource has always used.
local function notify(src, text, duration)
    Poggy('notify.styled', { src = src, style = 'right', text = text, duration = duration or 4000 })
end

-- ===========================================================================
--  Configuration
-- ===========================================================================

local DEBUG                  = (Config and Config.DEBUG) == true
local PENDING_RETRY_INTERVAL = tonumber(Config and Config.PENDING_RETRY_INTERVAL) or 5000
local ADMIN_GROUPS           = (Config and Config.ADMIN_GROUPS) or { "admin", "superadmin" }
-- A config from before 1.3.0 has no TEST_COMMAND line: that is "not set", and
-- the command keeps its default name. Only an explicit false removes it.
local TEST_COMMAND = Config and Config.TEST_COMMAND
if TEST_COMMAND == nil then TEST_COMMAND = "abtest" end

local METHODS = { coords = true, hybrid = true }

-- Live settings: the test command changes these without a restart.
local State = {
    method   = (Config and METHODS[Config.METHOD] and Config.METHOD) or "hybrid",
    interval = tonumber(Config and Config.UPDATE_INTERVAL_MS) or 2000,
    glide    = (Config and Config.GLIDE) ~= false,
}

local admins = {}            -- [src] = true
local adminBlipsHidden = {}  -- [src] = true when that admin switched their blips off
local hiddenFromAdmins = {}  -- [src] = true when that admin took their own blip off every other admin's map

local sentTimes = {}         -- GetGameTimer() of each update sent, for the per-minute figure

local function debugLog(message)
    if DEBUG then print("^3[ADMIN BLIPS DEBUG]^7 " .. message) end
end

-- ===========================================================================
--  Who is staff
-- ===========================================================================

local function groupsFor(src)
    local out = {}
    local ok, groups = Poggy('perms.groups', { src = src })
    if not ok then return out end
    for _, g in ipairs(groups or {}) do
        if g and g ~= '' then out[#out + 1] = tostring(g):lower() end
    end
    return out
end

local function isAdminPlayer(src)
    for _, have in ipairs(groupsFor(src)) do
        for _, want in ipairs(ADMIN_GROUPS) do
            if have == tostring(want):lower() then return true end
        end
    end
    return false
end

local function charName(src)
    local ok, ch = Poggy('char.get', { src = src, lite = true })   -- without the framework's own copy: it is large
    if ok and ch and ch.fullName and ch.fullName ~= '' then return ch.fullName end
    return nil
end

local function sendMethod(target)
    TriggerClientEvent('poggy_admin_blips:method', target, State.method, State.interval, State.glide)
end

RegisterServerEvent('poggy_admin_blips:registerAdmin')
AddEventHandler('poggy_admin_blips:registerAdmin', function()
    local src = source
    local groups = groupsFor(src)
    if #groups == 0 then
        debugLog("^1No group information available for player " .. src .. "^7")
        return
    end
    debugLog("Player " .. src .. " groups: " .. table.concat(groups, ", "))

    if isAdminPlayer(src) then
        admins[src] = true
        adminBlipsHidden[src] = false
        sendMethod(src)
        debugLog("^2Player " .. src .. " registered as admin^7")
    else
        debugLog("^1Player " .. src .. " is not admin^7")
    end
end)

RegisterServerEvent('poggy_admin_blips:clientDebug')
AddEventHandler('poggy_admin_blips:clientDebug', function(message)
    debugLog("^5[CLIENT " .. source .. "]^7 " .. tostring(message))
end)

AddEventHandler('playerDropped', function()
    local src = source
    admins[src], adminBlipsHidden[src], hiddenFromAdmins[src] = nil, nil, nil
end)

-- /ahb: an admin hides or shows the blips on their own map.
-- /ahb me: an admin hides or shows their own blip on every other admin's map.
RegisterCommand('ahb', function(source, args)
    local src = source
    if not admins[src] and not isAdminPlayer(src) then
        return notify(src, "You don't have permission to use this command.")
    end

    if tostring(args[1] or ""):lower() == "me" then
        if hiddenFromAdmins[src] then
            hiddenFromAdmins[src] = nil
            notify(src, "Other admins can see your blip again.")
        else
            hiddenFromAdmins[src] = true
            notify(src, "Your blip is now hidden from other admins.")
        end
        return
    end

    if adminBlipsHidden[src] then
        adminBlipsHidden[src] = false
        TriggerClientEvent('poggy_admin_blips:toggleBlips', src, true)
        notify(src, "Admin blips are now visible.")
    else
        adminBlipsHidden[src] = true
        TriggerClientEvent('poggy_admin_blips:toggleBlips', src, false)
        notify(src, "Admin blips are now hidden.")
    end
end, false)

-- ===========================================================================
--  Methods
-- ===========================================================================

local function setMethod(method)
    State.method = method
    sendMethod(-1)
    print(("^3[%s]^7 method is now '%s' (positions every %d ms)"):format(RESOURCE, method, State.interval))
end

-- ===========================================================================
--  The update loop
-- ===========================================================================

-- Character names are remembered. Asking for one makes the framework build the
-- whole character, and doing that for every player on every update could hold
-- the server up for over 100 ms.
local NAME_REFRESH = 60000   -- a known name is looked up again this often (ms)
local names   = {}           -- [src] = { name = string|nil, next = game time of the next look }

-- A character was chosen or changed: look its name up again on the next update.
AddEventHandler('poggy_core:charLoaded', function(src)
    src = tonumber(src)
    if src then names[src] = nil end
end)

AddEventHandler('playerDropped', function()
    names[source] = nil
end)

--- Is it time to look this player's name up (again)?
local function nameDue(playerId, now)
    local known = names[playerId]
    return not known or now >= known.next
end

--- Look a name up and remember it: nil while no character has loaded.
local function learnName(playerId, now)
    local name = charName(playerId)
    names[playerId] = { name = name, next = now + (name and NAME_REFRESH or PENDING_RETRY_INTERVAL) }
end

--- Where a player is, or nil when they are not in the world yet.
local function positionOf(playerId)
    local ped = GetPlayerPed(playerId)
    if not ped or ped == 0 then return nil end
    local coords = GetEntityCoords(ped)
    if coords.x == 0.0 and coords.y == 0.0 and coords.z == 0.0 then return nil end
    return coords
end

--- What one admin is sent: everyone, less the admins who hid themselves with
--- /ahb me. An admin always gets their own entry (Config.HIDE_OWN_BLIP decides
--- on their side whether it is drawn).
local function visibleTo(adminId, playerData)
    if not next(hiddenFromAdmins) then return playerData end
    local out = {}
    for _, data in ipairs(playerData) do
        if data.id == adminId or not hiddenFromAdmins[data.id] then out[#out + 1] = data end
    end
    return out
end

--- The admins who have the blips on.
local function watchers()
    local out = {}
    for adminId in pairs(admins) do
        if not adminBlipsHidden[adminId] then out[#out + 1] = adminId end
    end
    return out
end

CreateThread(function()
    while true do
        Wait(State.interval)

        local now = GetGameTimer()
        local watching = watchers()

        -- Nobody is looking at the blips: nothing to work out.
        if #watching > 0 then
            -- Names first, one look-up per server frame: all of them in the
            -- same frame held the server up once a minute.
            for _, playerId in ipairs(GetPlayers()) do
                playerId = tonumber(playerId)
                if nameDue(playerId, now) and positionOf(playerId) then
                    learnName(playerId, now)
                    Wait(0)
                end
            end
            watching = watchers()   -- somebody may have left meanwhile

            local playerData = {}
            for _, playerId in ipairs(GetPlayers()) do
                playerId = tonumber(playerId)
                local coords = positionOf(playerId)
                local name = coords and names[playerId] and names[playerId].name
                if name then
                    playerData[#playerData + 1] = { id = playerId, name = name, coords = coords }
                end
            end

            for _, adminId in ipairs(watching) do
                TriggerClientEvent('poggy_admin_blips:updateBlips', adminId, visibleTo(adminId, playerData))
                sentTimes[#sentTimes + 1] = now
            end

            debugLog(("cycle: %d players, method %s"):format(#playerData, State.method))
        end
        while sentTimes[1] and now - sentTimes[1] > 60000 do table.remove(sentTimes, 1) end
    end
end)

-- ===========================================================================
--  The test command
-- ===========================================================================

local USAGE = "%s hybrid|coords  ·  %s rate <ms>  ·  %s glide on|off  ·  %s status"

if TEST_COMMAND then
    RegisterCommand(TEST_COMMAND, function(source, args)
        local src = source
        if src ~= 0 and not isAdminPlayer(src) then
            return notify(src, "You don't have permission to use this command.")
        end

        local function say(text)
            if src == 0 then print(text) else notify(src, text, 6000) end
        end

        local what = tostring(args[1] or "status"):lower()

        if METHODS[what] then
            setMethod(what)
            return say(("Blip method: %s"):format(what))

        elseif what == "rate" then
            local ms = math.floor(tonumber(args[2]) or 0)
            if ms < 100 or ms > 60000 then return say("Rate is in milliseconds, 100 to 60000.") end
            State.interval = ms
            sendMethod(-1)
            return say(("Positions are sent every %d ms."):format(ms))

        elseif what == "glide" then
            State.glide = tostring(args[2] or "on"):lower() ~= "off"
            sendMethod(-1)
            return say("Glide between updates: " .. (State.glide and "on" or "off"))

        elseif what == "status" then
            local info = { method = State.method, interval = State.interval, glide = State.glide, perMinute = #sentTimes }
            if src == 0 then
                print(("[%s] method %s | positions every %d ms | glide %s | %d updates sent to admins in the last minute")
                    :format(RESOURCE, info.method, info.interval, info.glide and "on" or "off", info.perMinute))
            else
                TriggerClientEvent('poggy_admin_blips:status', src, info)
            end
            return
        end

        local c = "/" .. TEST_COMMAND
        say(USAGE:format(c, c, c, c))
    end, false)
end
