--[[===========================================================================
    poggy_admin_blips · client/main.lua
    ---------------------------------------------------------------------------
    One blip per player, for staff.

    A player who is IN RANGE has a ped on this client, so their blip is attached
    to that ped (BLIP_ADD_FOR_ENTITY) and the game moves it every frame: smooth,
    and it costs no network traffic at all.

    A player who is OUT OF RANGE has no ped here -- OneSync only streams the
    entities near you -- so an entity blip is impossible. Those players get a
    coordinate blip instead, fed by the server every Config.UPDATE_INTERVAL_MS
    and glided between updates rather than jumped.

    A check twice a second swaps a blip from one kind to the other as players
    come into range, leave it, or respawn with a new ped.

    Before 1.3.0 every blip was a coordinate blip and the server sent every
    position to every admin twice a second.
===========================================================================]]--

local Cfg = Config or {}

local DEBUG            = Cfg.DEBUG == true
local ALLOWED_NAMES    = Cfg.ALLOWED_NAMES or {}
local BLIP_STYLE       = Cfg.BLIP_STYLE or "BLIP_STYLE_ENEMY"
local BLIP_SPRITE      = Cfg.BLIP_SPRITE or "blip_ambient_companion"
local BLIP_MODIFIER    = Cfg.BLIP_MODIFIER or "BLIP_MODIFIER_DEBUG_GREEN"
local BLIP_NAME_FORMAT = Cfg.BLIP_NAME_FORMAT or "{id} | {name}"
local HIDE_OWN_BLIP    = Cfg.HIDE_OWN_BLIP ~= false
local INIT_WAIT_TIME   = tonumber(Cfg.INIT_WAIT_TIME) or 5000

-- These three follow the server: it sends them on registering and whenever the
-- test command changes them, so a method can be swapped without a restart.
local method          = Cfg.METHOD or "hybrid"
local attach          = method ~= "coords"
local glide           = Cfg.GLIDE ~= false
local SERVER_INTERVAL = tonumber(Cfg.UPDATE_INTERVAL_MS) or 2000

local RECONCILE_MS = 500   -- how often in-range / out-of-range is re-decided
local GLIDE_MS     = 100   -- how often an out-of-range blip is nudged along

-- [serverId] = { name, from, to, at, span }   what the server last said
local roster = {}
-- [serverId] = { blip, mode = 'entity' | 'coords', ped, name }
local blips = {}
local blipsEnabled = true

local function debugLog(message)
    if DEBUG then TriggerServerEvent('poggy_admin_blips:clientDebug', message) end
end

local function formatBlipName(id, name)
    -- Plain find-and-replace: a name may hold '%', which gsub would read as a capture.
    local out = BLIP_NAME_FORMAT
    local function put(token, value)
        local s, e = out:find(token, 1, true)
        while s do
            out = out:sub(1, s - 1) .. value .. out:sub(e + 1)
            s, e = out:find(token, s + #value, true)
        end
    end
    put("{id}", tostring(id))
    put("{name}", tostring(name or "?"))
    return out
end

-- ===========================================================================
--  Blips
-- ===========================================================================

local function dress(blip, name)
    Citizen.InvokeNative(0x74F74D3207ED525C, blip, GetHashKey(BLIP_SPRITE), true)   -- SET_BLIP_SPRITE
    Citizen.InvokeNative(0x662D364ABF16DE2F, blip, GetHashKey(BLIP_MODIFIER))       -- BLIP_ADD_MODIFIER
    Citizen.InvokeNative(0x9CB1A1623062F402, blip, name)                            -- SET_BLIP_NAME
end

local function removeBlip(id)
    local b = blips[id]
    if not b then return end
    if DoesBlipExist(b.blip) then RemoveBlip(b.blip) end
    blips[id] = nil
end

local function clearAllBlips()
    for id in pairs(blips) do removeBlip(id) end
    debugLog("All blips cleared")
end

--- The ped this client has for a player, or 0 when they are out of range.
local function pedFor(serverId)
    local player = GetPlayerFromServerId(serverId)
    if player == -1 or not NetworkIsPlayerActive(player) then return 0 end
    local ped = GetPlayerPed(player)
    if ped == 0 or not DoesEntityExist(ped) then return 0 end
    -- While another script shows somebody through a stand-in (a hippogriff's flight), their own ped waits on the ground here.
    local shown = tonumber(Entity(ped).state.poggyStandIn)
    if shown and shown ~= 0 and DoesEntityExist(shown) then return shown end
    return ped
end

--- Where an out-of-range blip should be right now: part-way from the position
--- before last to the last one, so it glides instead of jumping.
local function glidePosition(r)
    if not glide or not r.from or r.span <= 0 then return r.to end
    local t = (GetGameTimer() - r.at) / r.span
    if t >= 1.0 then return r.to end
    if t < 0.0 then t = 0.0 end
    return r.from + (r.to - r.from) * t
end

--- Make this player's blip the right kind, creating or swapping it if needed.
local function reconcile(id, r)
    local name = formatBlipName(id, r.name)
    local ped = attach and pedFor(id) or 0
    local b = blips[id]

    if ped ~= 0 then
        -- In range. A new ped handle (respawn, model change) needs a new blip:
        -- the old one died with the old ped.
        if not b or b.mode ~= 'entity' or b.ped ~= ped or not DoesBlipExist(b.blip) then
            removeBlip(id)
            local blip = Citizen.InvokeNative(0x23F74C2FDA6E7C61, GetHashKey(BLIP_STYLE), ped)   -- BLIP_ADD_FOR_ENTITY
            if blip and blip ~= 0 then
                dress(blip, name)
                blips[id] = { blip = blip, mode = 'entity', ped = ped, name = name }
                debugLog(("Player %d in range: blip attached to ped"):format(id))
            end
            return
        end
    else
        -- Out of range (or attaching is switched off): a coordinate blip.
        if not b or b.mode ~= 'coords' or not DoesBlipExist(b.blip) then
            removeBlip(id)
            local p = glidePosition(r)
            local blip = Citizen.InvokeNative(0x554D9D53F696D002, GetHashKey(BLIP_STYLE), p.x, p.y, p.z)   -- BLIP_ADD_FOR_COORDS
            if blip and blip ~= 0 then
                dress(blip, name)
                blips[id] = { blip = blip, mode = 'coords', name = name }
                debugLog(("Player %d out of range: coordinate blip"):format(id))
            end
            return
        end
    end

    if b.name ~= name then
        Citizen.InvokeNative(0x9CB1A1623062F402, b.blip, name)
        b.name = name
    end
end

local function reconcileAll()
    if not blipsEnabled then return end
    for id, r in pairs(roster) do reconcile(id, r) end
    for id in pairs(blips) do
        if not roster[id] then removeBlip(id) end
    end
end

-- ===========================================================================
--  From the server
-- ===========================================================================

RegisterNetEvent('poggy_admin_blips:toggleBlips')
AddEventHandler('poggy_admin_blips:toggleBlips', function(enabled)
    blipsEnabled = enabled
    if not enabled then clearAllBlips() else reconcileAll() end
    debugLog("Blips toggled: " .. tostring(enabled))
end)

-- Who is on the server, and where. Positions are only USED for players who are
-- out of range; everyone else is followed through their ped.
RegisterNetEvent('poggy_admin_blips:updateBlips')
AddEventHandler('poggy_admin_blips:updateBlips', function(playerData)
    if not blipsEnabled then return end

    local now = GetGameTimer()
    local myServerId = GetPlayerServerId(PlayerId())
    local seen = {}

    for _, data in ipairs(playerData) do
        if data.id and data.coords and not (HIDE_OWN_BLIP and data.id == myServerId) then
            seen[data.id] = true
            local to = vector3(data.coords.x + 0.0, data.coords.y + 0.0, data.coords.z + 0.0)
            local r = roster[data.id]
            if r then
                r.from = glidePosition(r)                              -- carry on from wherever it had got to
                r.span = math.max(100, math.min(now - r.at, 10000))    -- the real gap between updates
                r.to, r.at, r.name = to, now, data.name
            else
                roster[data.id] = { name = data.name, to = to, from = nil, at = now, span = SERVER_INTERVAL }
                r = roster[data.id]
            end
        end
    end

    for id in pairs(roster) do
        if not seen[id] then roster[id] = nil end
    end

    reconcileAll()
end)

-- The server's method, update rate and glide switch.
RegisterNetEvent('poggy_admin_blips:method')
AddEventHandler('poggy_admin_blips:method', function(newMethod, interval, newGlide)
    method = tostring(newMethod or "hybrid")
    attach = method ~= "coords"
    glide = newGlide ~= false
    SERVER_INTERVAL = tonumber(interval) or SERVER_INTERVAL
    clearAllBlips()      -- start clean, so the status that follows shows this method's result
    reconcileAll()
end)

-- `<command> status`: what each blip really is, and how far away. A player in
-- range should be attached; one beyond OneSync's scope (about 424) by coordinates.
RegisterNetEvent('poggy_admin_blips:status')
AddEventHandler('poggy_admin_blips:status', function(info)
    local me = GetEntityCoords(PlayerPedId())
    local attached, byCoords, farthestAttached = 0, 0, 0.0
    local lines = {}
    for id, r in pairs(roster) do
        local b = blips[id]
        local dist = #(me - r.to)
        local mode = b and b.mode or "none"
        if mode == "entity" then
            attached = attached + 1
            if dist > farthestAttached then farthestAttached = dist end
        elseif mode == "coords" then
            byCoords = byCoords + 1
        end
        lines[#lines + 1] = { dist = dist, text = ("  %-4d %-24s %-8s %7.0f m   ped here: %s")
            :format(id, tostring(r.name):sub(1, 24), mode, dist, pedFor(id) ~= 0 and "yes" or "no") }
    end
    table.sort(lines, function(a, b) return a.dist < b.dist end)

    print(("^3[admin blips]^7 method %s | positions every %d ms | glide %s | %d updates to admins in the last minute")
        :format(info.method, info.interval, info.glide and "on" or "off", info.perMinute))
    print(("^3[admin blips]^7 attached to a ped: %d   by coordinates: %d   farthest attached: %.0f m (OneSync's scope is about 424)")
        :format(attached, byCoords, farthestAttached))
    print("  id   name                     blip      distance")
    for _, l in ipairs(lines) do print(l.text) end

    Poggy('notify.styled', { style = 'right', duration = 8000,
        text = ("%s: %d attached, %d by coordinates, farthest attached %.0f m. Details in F8.")
            :format(info.method, attached, byCoords, farthestAttached) })
end)

-- ===========================================================================
--  Threads
-- ===========================================================================

-- Ask to be registered once the character has had time to load.
CreateThread(function()
    Wait(INIT_WAIT_TIME)

    local playerName = GetPlayerName(PlayerId())
    local isAllowed = #ALLOWED_NAMES == 0   -- no whitelist: the server's group check decides
    for _, name in ipairs(ALLOWED_NAMES) do
        if name == playerName then isAllowed = true break end
    end

    if isAllowed then
        debugLog("Client initialized, registering as admin...")
        TriggerServerEvent('poggy_admin_blips:registerAdmin')
    else
        debugLog("Player " .. tostring(playerName) .. " denied blip access (not in whitelist)")
    end
end)

-- Swap blips between attached and coordinate as players come and go. Idle, and
-- nearly free, for anyone who is not staff: the roster is empty.
CreateThread(function()
    while true do
        Wait(RECONCILE_MS)
        if next(roster) then reconcileAll() end
    end
end)

-- Glide the out-of-range blips. Sleeps for a second at a time when there are none.
CreateThread(function()
    while true do
        local gliding = false
        if blipsEnabled then
            for id, b in pairs(blips) do
                local r = roster[id]
                if r and b.mode == 'coords' and DoesBlipExist(b.blip) then
                    local p = glidePosition(r)
                    SetBlipCoords(b.blip, p.x, p.y, p.z)
                    gliding = true
                end
            end
        end
        Wait(gliding and GLIDE_MS or 1000)
    end
end)

AddEventHandler('onResourceStop', function(resourceName)
    if GetCurrentResourceName() == resourceName then clearAllBlips() end
end)
