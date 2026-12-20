--[[===========================================================================
    poggy_crafting · client/still.lua
    ---------------------------------------------------------------------------
    The still (2.2.0): finding one, the prompt, and the screen's glue.

    Any copper still in the world is a still (Config.Still.Models), and so is
    every point in Config.Still.Places. The server decides everything the
    screen shows and everything it asks for; this file finds the still, opens
    it, and passes messages between the page and the server.

    Finding a still costs almost nothing most of the time:
      - every Config.Still.Scan ms (3 s) one look through the game's objects
        for a still model within 60 m, and, when none is close, one
        GetClosestObjectOfType per model (a map's still is not always in that
        pool);
      - the prompt loop sleeps a second at a time while nothing is within
        25 m, a quarter second while one is near, and runs every frame only
        while the player stands at one.
===========================================================================]]--

PoggyCrafting = PoggyCrafting or {}
local PC = PoggyCrafting

PC.stillOpen = false   -- the still's screen is open
PC.atStill   = nil     -- the still the player stands at (its open ref), or nil

local NEAR       = 25.0   -- metres: closer than this, look more often
local SEEN       = 60.0   -- metres: world stills kept from a scan
local PROBE      = 10.0   -- metres: the GetClosestObjectOfType look for map stills
local SAME_STILL = 2.0    -- metres: still models this close together are one still

local function cfg() return Config.Still end

--- A line of the still's own, or `fallback` while translations.lua has none.
--- PC.T hands a missing key back as the key itself.
local function tr(key, fallback)
    local text = PC.T(key)
    if text == key or text == nil or text == '' then return fallback end
    return text
end

local function vec(c)
    if not c then return nil end
    return vector3(c.x + 0.0, c.y + 0.0, (c.z or 0.0) + 0.0)
end

--- Distance on the ground, ignoring a height difference up to 3 m: a still's
--- position is at its foot, the player's about a metre above the ground.
local function flat(a, b)
    if math.abs(a.z - b.z) > 3.0 then return 999.0 end
    return #(vector2(a.x, a.y) - vector2(b.x, b.y))
end

-- ===========================================================================
--  Places and models
-- ===========================================================================

local places = {}       -- { id, label, coords }
local hashes = {}       -- model hashes, in Config order (that order breaks ties)
local wanted = {}       -- [hash] = its place in that order
local worldStills = {}  -- positions of still models near the player, from the last scan

local function readConfig()
    places, hashes, wanted = {}, {}, {}
    local c = cfg()
    if not c then return end
    for _, p in ipairs(c.Places or {}) do
        local at = vec(p.coords)
        if p.id and at then
            places[#places + 1] = { id = tostring(p.id), label = p.label, coords = at }
        end
    end
    for _, name in ipairs(c.Models or {}) do
        local h = type(name) == 'number' and name or (type(name) == 'string' and name ~= '' and joaat(name)) or nil
        if h and not wanted[h] then
            hashes[#hashes + 1] = h
            wanted[h] = #hashes
        end
    end
end

--- Is this spot a listed Place already? A world still standing on a Place is
--- that Place, so it keeps the one cellar the Place's id names.
local function onAPlace(c)
    for _, p in ipairs(places) do
        if flat(c, p.coords) <= 3.0 then return true end
    end
    return false
end

-- ===========================================================================
--  Looking for still models
-- ===========================================================================

--- One look. A still made of several models (or two copies of one in the same
--- spot) counts once; which copy is kept does not depend on the order the
--- game lists them in, so the same still is the same cellar every time.
local function scan()
    local c = cfg()
    if not c or c.Enabled == false or c.AnyWorldStill == false or #hashes == 0 then
        worldStills = {}
        return
    end

    local at = GetEntityCoords(PlayerPedId())
    local hits = {}

    for _, obj in ipairs(GetGamePool('CObject')) do
        local rank = wanted[GetEntityModel(obj)]
        if rank then
            local pos = GetEntityCoords(obj)
            if #(at - pos) < SEEN then hits[#hits + 1] = { pos = pos, rank = rank } end
        end
    end

    -- A still placed by a map (ymap) is not always an object the pool lists.
    -- Only asked when the pool found nothing close, and not while the screen
    -- is open: the player is already at one then.
    local close = false
    for _, h in ipairs(hits) do
        if flat(at, h.pos) < NEAR then close = true break end
    end
    if not close and not PC.stillOpen then
        for rank, hash in ipairs(hashes) do
            local obj = GetClosestObjectOfType(at.x, at.y, at.z, PROBE, hash, false, false, false)
            if obj and obj ~= 0 and DoesEntityExist(obj) then
                hits[#hits + 1] = { pos = GetEntityCoords(obj), rank = rank }
            end
        end
    end

    table.sort(hits, function(a, b)
        if a.rank ~= b.rank then return a.rank < b.rank end
        if a.pos.x ~= b.pos.x then return a.pos.x < b.pos.x end
        return a.pos.y < b.pos.y
    end)

    local found = {}
    for _, h in ipairs(hits) do
        local dup = onAPlace(h.pos)
        if not dup then
            for _, f in ipairs(found) do
                if flat(f, h.pos) <= SAME_STILL then dup = true break end
            end
        end
        if not dup then found[#found + 1] = h.pos end
    end
    worldStills = found
end

--- The still nearest the player: its open ref, flat distance, label and
--- position. A Place in reach wins over a world still.
local function nearest(at)
    local best, bestD, label, pos = nil, 9999.0, nil, nil
    for _, p in ipairs(places) do
        local d = flat(at, p.coords)
        if d < bestD then
            best, bestD, label, pos = { kind = 'place', id = p.id }, d, p.label, p.coords
        end
    end
    local radius = tonumber((cfg() or {}).Radius) or 2.2
    if best and bestD <= radius then return best, bestD, label, pos end
    for _, c in ipairs(worldStills) do
        local d = flat(at, c)
        if d < bestD then
            best, bestD, label, pos = { kind = 'world', coords = c }, d, nil, c
        end
    end
    return best, bestD, label, pos
end

-- ===========================================================================
--  Standing at the still
-- ===========================================================================

local playing      -- { dict, name } or 'scenario' while the work animation plays
local turn = 0     -- which opening this is, so an old one gives way to a new one

--- Turn to the still and start the quiet work. Gives way the moment the
--- screen closes. Nobody is moved: whoever cannot turn stays as they are.
local function settleIn(pos)
    local ped = PlayerPedId()
    if not pos or IsEntityDead(ped) or IsPedOnMount(ped) or IsPedInAnyVehicle(ped, false) then return end
    turn = turn + 1
    local mine = turn

    CreateThread(function()
        local function over() return not PC.stillOpen or turn ~= mine or IsEntityDead(ped) end
        TaskTurnPedToFaceCoord(ped, pos.x, pos.y, pos.z, 1200)
        local t = GetGameTimer() + 1300
        while GetGameTimer() < t and not over() do Wait(50) end
        if over() then return end

        local a = (cfg() or {}).Animation or {}
        if type(a.Scenario) == 'string' and a.Scenario ~= '' then
            playing = 'scenario'
            TaskStartScenarioInPlaceHash(ped, joaat(a.Scenario), -1, true, 0, 0, false)
            return
        end
        local dict = type(a.Dict) == 'string' and a.Dict ~= '' and a.Dict or 'mech_inventory@crafting@fallbacks'
        local name = a.Name or 'full_craft_and_stow'
        if not DoesAnimDictExist(dict) then return end
        RequestAnimDict(dict)
        t = GetGameTimer() + 3000
        while not HasAnimDictLoaded(dict) and GetGameTimer() < t do Wait(50) end
        if over() or not HasAnimDictLoaded(dict) then RemoveAnimDict(dict) return end
        playing = { dict, name }
        TaskPlayAnim(ped, dict, name, 1.0, 1.0, -1, math.floor(tonumber(a.Flag) or 27), 1.0,
            false, 0, false, '', false)
    end)
end

local function stepBack()
    turn = turn + 1
    if not playing then return end
    local ped = PlayerPedId()
    if type(playing) == 'table' then
        StopAnimTask(ped, playing[1], playing[2], 1.0)
        RemoveAnimDict(playing[1])
    end
    if not IsEntityDead(ped) then ClearPedTasks(ped) end
    playing = nil
end

-- ===========================================================================
--  The set (Config.Still.Set): a real room filmed behind the screen
-- ===========================================================================
--  Off by default. When on, opening any still fades to a fixed camera in one
--  room, a copy of the player (seen only by this player) works at its fire,
--  and a firelight follows the heat the server reports. The player's own
--  character stays where it is. If the room has not loaded in time, the
--  screen stays as it always was.

local set = nil         -- { cam, clone } while the set is showing
local work = nil        -- the last work table from the server
local workAt = 0        -- when it came

local function setCfg()
    local s = (cfg() or {}).Set
    if type(s) ~= 'table' or s.Enabled ~= true then return nil end
    local cam = type(s.Camera) == 'table' and s.Camera or nil
    if not cam or not vec(cam.coords) or not vec(cam.rot) then return nil end
    return s
end

-- A native RedM may not have: nil instead of an error.
local function try(fn, ...)
    if not fn then return nil end
    local ok, r = pcall(fn, ...)
    if ok then return r end
    return nil
end

--- The heat now: the server's last word, cooled by the time since.
local function heatNow()
    if not work then return 0.0 end
    local held = tonumber(work.hold) or 0
    local since = math.max(0, GetGameTimer() - workAt - held) / 1000.0
    local h = (tonumber(work.heat) or 0) - (tonumber(work.cool) or 0) * since
    return math.max(0.0, math.min(1.0, h))
end

local function fade(out, ms)
    if out then DoScreenFadeOut(ms) else DoScreenFadeIn(ms) end
    local t = GetGameTimer() + ms + 200
    while GetGameTimer() < t and (out and not IsScreenFadedOut() or (not out and not IsScreenFadedIn())) do Wait(0) end
end

local function playWork(ped, s)
    local w = s.Worker or {}
    if type(w.Scenario) == 'string' and w.Scenario ~= '' then
        TaskStartScenarioInPlaceHash(ped, joaat(w.Scenario), -1, true, 0, 0, false)
        return
    end
    local dict = type(w.Dict) == 'string' and w.Dict ~= '' and w.Dict or 'mech_inventory@crafting@fallbacks'
    local name = w.Name or 'full_craft_and_stow'
    if not DoesAnimDictExist(dict) then return end
    RequestAnimDict(dict)
    local t = GetGameTimer() + 3000
    while not HasAnimDictLoaded(dict) and GetGameTimer() < t do Wait(50) end
    if HasAnimDictLoaded(dict) then
        TaskPlayAnim(ped, dict, name, 1.0, 1.0, -1, 1, 0.0, false, 0, false, '', false)
    end
end

local function leaveSet(quick)
    local s = set
    if not s then return end
    set = nil
    if not quick then fade(true, 300) end
    RenderScriptCams(false, false, 0, true, true, 0)
    if s.cam then DestroyCam(s.cam, false) end
    if s.clone and DoesEntityExist(s.clone) then DeleteEntity(s.clone) end
    ClearFocus()
    if not quick then fade(false, 400) end
end

local function enterSet()
    local s = setCfg()
    if not s or set then return end
    local c = s.Camera
    local at, rot = vec(c.coords), vec(c.rot)
    set = { pending = true }

    fade(true, 400)
    if not PC.stillOpen or not set then
        set = nil
        SendNUIMessage({ type = 'stillSet', on = false })
        fade(false, 300)
        return
    end

    -- Load the room around the camera, not the player.
    SetFocusPosAndVel(at.x, at.y, at.z, 0.0, 0.0, 0.0)
    RequestCollisionAtCoord(at.x, at.y, at.z)
    -- Wait for the room's interior to be ready. An outdoor set has none: it
    -- gets a moment for the ground and props instead. A room that never
    -- comes ready is given up on, and the drawn still stays.
    local start = GetGameTimer()
    local limit = start + math.floor(tonumber(s.LoadMs) or 4000)
    local ready, interior = false, 0
    while GetGameTimer() < limit and PC.stillOpen and set do
        interior = try(GetInteriorAtCoords, at.x, at.y, at.z) or 0
        if interior ~= 0 and try(IsInteriorReady, interior) then ready = true break end
        Wait(50)
    end
    if interior == 0 then ready = true end
    Wait(400)   -- the room's loose props arrive just after it
    if not ready or not PC.stillOpen or not set then
        ClearFocus()
        set = nil
        SendNUIMessage({ type = 'stillSet', on = false })   -- the drawing, after all
        fade(false, 300)
        return
    end

    -- The stand-in: this player's own look, seen only here.
    local w = s.Worker or {}
    local wat = vec(w.coords)
    local clone
    if wat then
        clone = ClonePed(PlayerPedId(), false, false, true)
        if clone and clone ~= 0 then
            SetEntityCoordsNoOffset(clone, wat.x, wat.y, wat.z, false, false, false)
            SetEntityHeading(clone, (tonumber(w.heading) or 0.0) + 0.0)
            FreezeEntityPosition(clone, true)
            SetEntityInvincible(clone, true)
            SetBlockingOfNonTemporaryEvents(clone, true)
            CreateThread(function() playWork(clone, s) end)
        end
    end

    local cam = CreateCamWithParams('DEFAULT_SCRIPTED_CAMERA', at.x, at.y, at.z, rot.x, rot.y, rot.z,
        (tonumber(c.fov) or 50.0) + 0.0, false, 2)
    SetCamActive(cam, true)
    RenderScriptCams(true, false, 0, true, true, 0)
    set = { cam = cam, clone = clone }
    SendNUIMessage({ type = 'stillSet', on = true })
    fade(false, 500)

    -- The fire: a light in the firebox that follows the heat, and flickers
    -- harder and whiter when the pot scorches.
    local f = vec((s.Fire or {}).coords)
    local camAt = at
    CreateThread(function()
        while set and set.cam == cam do
            SetFocusPosAndVel(camAt.x, camAt.y, camAt.z, 0.0, 0.0, 0.0)
            if f then
                local h = heatNow()
                local over = work and work.state == 'over'
                local flick = 0.85 + math.random() * (over and 0.4 or 0.25)
                local g = over and 170 or math.floor(90 + 60 * h)
                local b = over and 90 or 30
                local range = (1.2 + 3.3 * h) * flick
                local power = (0.6 + 9.0 * h) * flick
                Citizen.InvokeNative(0xD2D9E04C0DF927F4, f.x, f.y, f.z, 255, g, b, range, power) -- DRAW_LIGHT_WITH_RANGE
            end
            Wait(0)
        end
    end)
end

-- ===========================================================================
--  The screen
-- ===========================================================================

local openAt          -- the position of the still the screen is open at
local pending         -- { pos, untilMs }: an open asked for and not answered yet

function PC.StillClose(tellServer)
    if not PC.stillOpen then return end
    PC.stillOpen = false
    openAt = nil
    SetNuiFocus(false, false)
    SendNUIMessage({ type = 'stillHide' })
    stepBack()
    work = nil
    if set then CreateThread(function() leaveSet() end) end
    if tellServer then TriggerServerEvent('poggy_crafting:still:close') end
end

--- A line on the still's screen while it is open; a plain notice otherwise
--- (an order that finished while the player was away, a refusal at the prompt).
local function say(text, kind)
    if type(text) ~= 'string' or text == '' then return end
    if PC.stillOpen then
        SendNUIMessage({ type = 'stillSay', text = text, kind = kind or 'info' })
    else
        Poggy('notify.styled', { style = 'right', text = text, duration = 4000 })
    end
end

RegisterNetEvent('poggy_crafting:still:opened', function(view, strings, imageBase, sound)
    if type(view) ~= 'table' then return end
    -- The crafting browser and the still never share the screen.
    if PC.uiOpen or PC.crafting then
        TriggerServerEvent('poggy_crafting:still:close')
        return
    end

    local already = PC.stillOpen
    if not already then
        openAt = (pending and pending.pos) or GetEntityCoords(PlayerPedId())
    end
    pending = nil
    PC.stillOpen = true
    PC.atStill = nil

    if type(imageBase) ~= 'string' or imageBase == '' then
        local ok, base = Poggy('inv.imageBase', {})
        imageBase = ok and type(base) == 'string' and base or ''
    end
    if type(sound) ~= 'number' then
        local snd = (cfg() or {}).Sound or {}
        sound = snd.Enabled ~= false and (tonumber(snd.Volume) or 0.6) or 0
    end

    -- The room: already up ('on'), on its way ('wait'), or not used (the drawing).
    local setState = (set and set.cam) and 'on' or set and 'wait' or (not already and setCfg()) and 'wait' or nil
    SendNUIMessage({
        type = 'stillShow', view = view, strings = type(strings) == 'table' and strings or {},
        imageBase = imageBase, sound = sound, resource = GetCurrentResourceName(), set = setState,
    })
    SetNuiFocus(true, true)
    work, workAt = type(view.work) == 'table' and view.work or nil, GetGameTimer()
    if already then return end
    settleIn(openAt)
    if setCfg() then CreateThread(enterSet) end

    -- While open: the game's own prompts stay off the screen every frame, and
    -- walking off or dying closes it. Keys belong to the page (NUI focus).
    CreateThread(function()
        local reach = (tonumber((cfg() or {}).Radius) or 2.2) + 2.0
        local nextCheck = 0
        while PC.stillOpen do
            UiPromptDisablePromptsThisFrame()
            local now = GetGameTimer()
            if now >= nextCheck then
                nextCheck = now + 500
                local ped = PlayerPedId()
                if IsEntityDead(ped) or (openAt and flat(GetEntityCoords(ped), openAt) > reach) then
                    PC.StillClose(true)
                end
            end
            Wait(0)
        end
    end)
end)

RegisterNetEvent('poggy_crafting:still:view', function(view, message, kind)
    if not PC.stillOpen or type(view) ~= 'table' then return end
    SendNUIMessage({ type = 'stillView', view = view })
    say(message, kind)
end)

RegisterNetEvent('poggy_crafting:still:work', function(w, orders)
    if not PC.stillOpen then return end
    if type(w) == 'table' then work, workAt = w, GetGameTimer() end
    SendNUIMessage({ type = 'stillWork', work = w, orders = orders })
end)

RegisterNetEvent('poggy_crafting:still:say', function(text, kind)
    pending = nil
    say(text, kind)
end)

RegisterNetEvent('poggy_crafting:still:close', function()
    pending = nil
    PC.StillClose(false)
end)

--- What the page asks for goes to the server, only while the screen is open.
local function pass(name, event, args)
    RegisterNUICallback(name, function(data, cb)
        cb('ok')
        if not PC.stillOpen then return end
        data = type(data) == 'table' and data or {}
        TriggerServerEvent('poggy_crafting:still:' .. event, args(data))
    end)
end

pass('stillOrder',  'order',  function(d) return d.recipe, tonumber(d.times) end)
pass('stillCancel', 'cancel', function(d) return tonumber(d.id) end)
pass('stillMove',   'move',   function(d) return d.from, d.item, tonumber(d.qty) end)
pass('stillStock',  'stock',  function() end)
pass('stillPress',  'press',  function(d) return tonumber(d.dir) or 1 end)
pass('stillSpout',  'spout',  function(d) return d.to end)

RegisterNUICallback('stillClose', function(_, cb)
    cb('ok')
    PC.StillClose(true)
end)

-- ===========================================================================
--  Blips, the scan and the prompt
-- ===========================================================================

local blips = {}
local blipsShown = false

--- Draw or clear the Places' blips. With Blip.Jobs set, only a character
--- holding one of those jobs sees them; asked again on every scan, so a job
--- change shows or hides them within a few seconds.
local function placeBlips()
    local c = cfg()
    if not c or not (c.Blip or {}).Enabled then return end
    local jobs = c.Blip.Jobs
    local show = type(jobs) ~= 'table' or next(jobs) == nil or PC.Allows(jobs, PC.job)
    if show == blipsShown then return end
    blipsShown = show
    for _, b in ipairs(blips) do RemoveBlip(b) end
    blips = {}
    if not show then return end
    local sprite = joaat(c.Blip.Sprite or 'blip_mp_moonshine')
    for _, p in ipairs(places) do
        local blip = BlipAddForCoords(1664425300, p.coords.x, p.coords.y, p.coords.z)
        if blip and blip ~= 0 then
            SetBlipSprite(blip, sprite, true)
            SetBlipScale(blip, c.Blip.Scale or 0.2)
            SetBlipName(blip, p.label or tr('still_title', 'Still'))
            blips[#blips + 1] = blip
        end
    end
end

CreateThread(function()
    local c = cfg()
    if not c or c.Enabled == false then return end
    readConfig()

    CreateThread(function()
        while true do
            placeBlips()
            scan()
            Wait(math.max(1000, math.floor(tonumber(c.Scan) or 3000)))
        end
    end)

    -- Keep waiting rather than giving up, as client/main.lua does.
    while not PoggyReady() do Wait(5000) end

    local title = tr('still_title', 'Still')
    local group = PoggyPromptGroup:new(title)
    local prompt = PoggyPrompt:new(c.PromptControl or Config.PromptControl or `INPUT_ENTER`,
        tr('still_prompt', 'Work the still'), group)
    prompt:setStandardMode(true)

    local radius = tonumber(c.Radius) or 2.2
    while true do
        local wait = 1000
        local ped = PlayerPedId()

        if PC.stillOpen then
            PC.atStill = nil
        else
            local at = GetEntityCoords(ped)
            local ref, d, label = nearest(at)
            if pending and GetGameTimer() > pending.untilMs then pending = nil end

            -- A little wider than the prompt, so the bench prompt of
            -- client/main.lua never flickers in at the edge of a still.
            PC.atStill = (ref and d <= radius + 1.0) and ref or nil

            if ref and d <= radius and not PC.uiOpen and not PC.crafting
                and not IsEntityDead(ped) and not IsPedOnMount(ped) and not IsPedInAnyVehicle(ped, false) then
                wait = 0
                group:setText(label or title)
                group:show()
                if prompt:hasStandardModeJustCompleted() and not pending then
                    pending = { pos = ref.kind == 'world' and ref.coords or nil, untilMs = GetGameTimer() + 3000 }
                    if not pending.pos then
                        for _, p in ipairs(places) do
                            if p.id == ref.id then pending.pos = p.coords break end
                        end
                    end
                    TriggerServerEvent('poggy_crafting:still:open', ref)
                end
            elseif d < NEAR then
                wait = 250
            end
        end

        Wait(wait)
    end
end)

AddEventHandler('onResourceStop', function(resource)
    if resource ~= GetCurrentResourceName() then return end
    if PC.stillOpen then SetNuiFocus(false, false) end
    PC.stillOpen = false
    stepBack()
    leaveSet(true)
    for _, b in ipairs(blips) do RemoveBlip(b) end
end)
