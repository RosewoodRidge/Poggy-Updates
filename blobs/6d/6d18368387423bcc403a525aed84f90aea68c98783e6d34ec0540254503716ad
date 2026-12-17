-- ============================================================================
-- File: shared/api.lua
-- Description: Public export / API allowing other resources to trigger the
--              FULL witness mechanic for custom actions (grave robbing, illegal
--              NPC sales, custom robberies, kidnapping systems, scripted RP
--              crimes, etc.).
--
--              Unlike the simple alert commands, this runs the normal Witnesses
--              flow:
--                1. Finds / assigns a nearby NPC witness.
--                2. Makes the witness react and flee.
--                3. Lets the player stop the witness (kill / detain / chase off).
--                4. Only fires the law / job alert if the witness SUCCESSFULLY
--                   reports the crime.
--                5. Optionally triggers the NPC law response based on the
--                   configured / supplied action type.
--
-- This file is loaded as a shared_script and branches on IsDuplicityVersion()
-- so the server export and client handler live together.
-- ============================================================================
--
-- SERVER USAGE (from another resource's server script):
--
--   local requestId = exports.poggy_witnesses:CreateWitness(source, "GraveRobbing", {
--       radius              = 25.0,                 -- search radius for an NPC witness (default 20.0)
--       alertCommand        = "graverobbing8x2kp19",-- a Config.Alerts command to fire if reported
--       triggerLawResponse  = true,                 -- spawn the NPC law response if reported
--       lawActionType       = "Shooting",           -- the crime the posse is sent for: Config.LawResponse.EngagedCrimes and CrimeSeverity (default = actionType)
--       forceWitness        = false,                -- if no NPC is nearby, still report after a short delay
--       showNotifications   = true,                 -- show the "Someone saw what you did" toast (default true)
--       timeout             = 60000,                -- max time (ms) to wait for a report (default 60000)
--   })
--
-- CLIENT USAGE (from another resource's client script):
--
--   exports.poggy_witnesses:CreateWitnessLocal("GraveRobbing", { alertCommand = "graverobbing8x2kp19" })
--
-- A client export can be called by any client, cheats included, so since
-- 1.4.1 a client request is limited: a few at a time, radius/timeout clamped,
-- no NPC posse (triggerLawResponse / lawActionType are ignored), and its
-- alertCommand is used only when that Config.Alerts row has `clientApi = true`.
-- Use the server export when your script can: it has none of these limits.
--
-- The `actionType` may be ANY string. If it matches an entry in
-- Config.LawResponse.CrimeSeverity the law response severity is resolved
-- automatically; otherwise supply `lawActionType` to map it.
--
-- ----------------------------------------------------------------------------
-- SERVER EVENTS (listen with AddEventHandler in your own server resource):
--
--   AddEventHandler('poggy_witnesses:onWitnessCreated',  function(src, actionType, requestId, data) end)
--   AddEventHandler('poggy_witnesses:onWitnessStopped',  function(src, actionType, requestId, data) end) -- killed / chased off / no report / expired
--   AddEventHandler('poggy_witnesses:onWitnessReported', function(src, actionType, requestId, data) end) -- escaped & reported
--   AddEventHandler('poggy_witnesses:onAlertSent',       function(src, actionType, requestId, alertCommand) end)
--
-- ============================================================================

if IsDuplicityVersion() then
    -- ========================================================================
    -- SERVER SIDE
    -- ========================================================================

    -- requestId -> { source, actionType, options, fromClient, startedAt, expiresAt, ... }
    local pendingApiWitnesses = {}

    -- Requests a client asks for itself (CreateWitnessLocal) are limited: a
    -- few at a time, one every couple of seconds, and never more than their
    -- options allow (see ClientOptions). Server callers are trusted.
    local CLIENT_MAX_PENDING   = 3
    local CLIENT_REQUEST_GAP   = 2000
    local REPORT_MIN_MS        = 1500  -- a report this soon after the request is not believed
    local EXPIRY_GRACE_MS      = 30000 -- a request is dropped this long after its timeout

    local function generateRequestId()
        return string.format("wapi_%d_%d_%d", os.time(), GetGameTimer() % 100000, math.random(100000, 999999))
    end

    local function AlertRow(command)
        if type(command) ~= "string" then return nil end
        for _, alert in ipairs(Config.Alerts or {}) do
            if alert.command == command then return alert end
        end
        return nil
    end

    local function AlertIsForLaw(alert)
        for _, job in pairs(alert and alert.jobs or {}) do
            if WitnessDuty and WitnessDuty.IsLawJob(job) then return true end
        end
        return false
    end

    -- What a client may ask for (1.4.1): the witness search and the toast.
    -- An alert row only when that row says `clientApi = true`; the NPC posse
    -- never (only a server caller may ask for it).
    local function ClientOptions(options)
        local o = {}
        if type(options) ~= "table" then return o end
        local radius = tonumber(options.radius)
        if radius then o.radius = math.max(1.0, math.min(50.0, radius)) end
        local timeout = tonumber(options.timeout)
        if timeout then o.timeout = math.floor(math.max(5000, math.min(120000, timeout))) end
        o.forceWitness = options.forceWitness == true
        o.showNotifications = options.showNotifications ~= false
        local row = AlertRow(options.alertCommand)
        if row and row.clientApi == true then o.alertCommand = row.command end
        return o
    end

    local function PendingCount(src)
        local n = 0
        for _, req in pairs(pendingApiWitnesses) do
            if req.source == src then n = n + 1 end
        end
        return n
    end

    -- Core entry point shared by the export and the client-initiated path.
    local function StartWitnessRequest(src, actionType, options, fromClient)
        src = tonumber(src)
        if not src or src <= 0 or not GetPlayerName(src) then
            return false
        end
        if type(actionType) ~= "string" or actionType == "" then
            actionType = "Shooting"
        end
        if fromClient then
            options = ClientOptions(options)
        elseif type(options) ~= "table" then
            options = {}
        end

        local now = GetGameTimer()
        local requestId = generateRequestId()
        pendingApiWitnesses[requestId] = {
            source = src,
            actionType = actionType,
            options = options,
            fromClient = fromClient == true,
            startedAt = now,
            expiresAt = now + (tonumber(options.timeout) or 60000) + EXPIRY_GRACE_MS,
        }

        -- Relay to the player's client to run the witness flow locally.
        TriggerClientEvent('poggy_witnesses:api:spawn', src, requestId, actionType, {
            radius = options.radius,
            timeout = options.timeout,
            forceWitness = options.forceWitness,
            showNotifications = options.showNotifications,
        })
        return requestId
    end

    -- Public export: exports.poggy_witnesses:CreateWitness(source, actionType, options)
    exports('CreateWitness', function(source, actionType, options)
        return StartWitnessRequest(source, actionType, options, false)
    end)

    -- Allow client-initiated requests (from the CreateWitnessLocal client export)
    -- to go through the same routing, within the limits above.
    RegisterNetEvent('poggy_witnesses:api:request', function(actionType, options)
        local src = source
        if type(WitnessRateOk) == "function" and not WitnessRateOk(src, "api:request", CLIENT_REQUEST_GAP) then return end
        if PendingCount(src) >= CLIENT_MAX_PENDING then return end
        if type(actionType) ~= "string" or #actionType > 64 then return end
        StartWitnessRequest(src, actionType, options, true)
    end)

    --- Did a server script (not the client itself) ask for a witness to this
    --- crime for this player? Such a witness skips the town check (server_core.lua).
    function ApiWitnessServerAsked(src, crime)
        local now = GetGameTimer()
        for _, req in pairs(pendingApiWitnesses) do
            if req.source == src and req.actionType == crime and not req.fromClient and now < req.expiresAt then
                return true
            end
        end
        return false
    end

    --- A crime report that belongs to an API witness with its own alert row:
    --- the API sends that alert, so the crime's own alert is not sent too.
    function ApiWitnessCoversCrime(src, crime)
        local now = GetGameTimer()
        for _, req in pairs(pendingApiWitnesses) do
            if req.source == src and req.actionType == crime and now < req.expiresAt
                and AlertRow(req.options and req.options.alertCommand) then
                req.crimeReported = true
                return true
            end
        end
        return false
    end

    local STAGES = { created = true, stopped = true, reported = true }

    -- Only plain facts from the client reach the public events.
    local function CleanData(data)
        local out = {}
        if type(data) ~= "table" then return out end
        if data.forced == true then out.forced = true end
        if type(data.reason) == "string" then out.reason = data.reason:sub(1, 32) end
        return out
    end

    -- Stage updates coming back from the client as the witness flow progresses.
    RegisterNetEvent('poggy_witnesses:api:stage', function(requestId, stage, data)
        local src = source
        if type(requestId) ~= "string" or not STAGES[stage] then return end
        local req = pendingApiWitnesses[requestId]

        -- Only for a request the server made for this very player.
        if not req or req.source ~= src then
            return
        end

        local actionType = req.actionType
        local options = req.options or {}
        data = CleanData(data)
        local now = GetGameTimer()

        if stage == "created" then
            if req.created then return end
            req.created = true
            TriggerEvent('poggy_witnesses:onWitnessCreated', src, actionType, requestId, data)

        elseif stage == "stopped" then
            pendingApiWitnesses[requestId] = nil
            TriggerEvent('poggy_witnesses:onWitnessStopped', src, actionType, requestId, data)

        elseif stage == "reported" then
            if now - req.startedAt < REPORT_MIN_MS then return end
            pendingApiWitnesses[requestId] = nil
            if not req.fromClient and type(NoteValidatedReport) == "function" then
                NoteValidatedReport(src, options.lawActionType or actionType)
            end
            TriggerEvent('poggy_witnesses:onWitnessReported', src, actionType, requestId, data)

            -- Fire the configured law / job alert (reusing Config.Alerts).
            local alert = AlertRow(options.alertCommand)
            if alert then
                Citizen.CreateThread(function()
                    AlertPlayer(src, alert, { npcLaw = false })
                end)
                TriggerEvent('poggy_witnesses:onAlertSent', src, actionType, requestId, alert.command)
            end

            -- The NPC posse, when a server caller asked for it (the same checks
            -- as a witness report: enabled, an engaged crime, no lawman on
            -- duty); or when the crime's own alert, which would have brought
            -- it, gave way to this one.
            local wantPosse = (not req.fromClient and options.triggerLawResponse == true)
                or (req.crimeReported and AlertIsForLaw(alert))
            if wantPosse and type(StartNpcLawResponse) == "function" then
                Citizen.CreateThread(function()
                    StartNpcLawResponse(src, (not req.fromClient and options.lawActionType) or actionType, {})
                end)
            end
        end
    end)

    -- Requests a client never answered are dropped (they used to stay until
    -- the player left).
    Citizen.CreateThread(function()
        while true do
            Citizen.Wait(15000)
            local now = GetGameTimer()
            for id, req in pairs(pendingApiWitnesses) do
                if now > req.expiresAt then
                    pendingApiWitnesses[id] = nil
                    TriggerEvent('poggy_witnesses:onWitnessStopped', req.source, req.actionType, id, { reason = 'expired' })
                end
            end
        end
    end)

    -- Clean up any dangling requests when a player disconnects.
    AddEventHandler('playerDropped', function()
        local src = tonumber(source) or source
        for id, req in pairs(pendingApiWitnesses) do
            if req.source == src then
                pendingApiWitnesses[id] = nil
            end
        end
    end)

else
    -- ========================================================================
    -- CLIENT SIDE
    -- ========================================================================

    -- Locate the focal "victim" ped for the crime: a nearby valid NPC the
    -- witness search will exclude and center around (mirrors the command flow).
    local function FindApiWitnessTarget(radius)
        local playerPed = PlayerPedId()
        local coords = GetEntityCoords(playerPed)
        local itemSet = CreateItemset(true)
        local size = Citizen.InvokeNative(0x59B57C4B06531E1E, coords, (tonumber(radius) or 10.0) + 0.0, itemSet, 1, Citizen.ResultAsInteger()) -- a float: an integer radius reads wrong
        local target = nil

        if size > 0 then
            for i = 0, size - 1 do
                local entity = GetIndexedItemInItemset(i, itemSet)
                if DoesEntityExist(entity) and IsEntityAPed(entity) and not IsPedAPlayer(entity)
                    and not IsEntityDead(entity) and entity ~= playerPed and CanBeVictim(entity) then
                    target = entity
                    break
                end
            end
        end

        if IsItemsetValid(itemSet) then
            DestroyItemset(itemSet)
        end
        return target
    end

    local function ShowSawNotification()
        if Config.DisableTopNotifications then return end
        if type(Notify) ~= "table" or type(Notify.Top) ~= "function" then return end
        local titleText = (type(T) == "function") and T("WITNESS_TITLE") or "WITNESS"
        local messageText = (type(T) == "function") and T("SOMEONE_SAW") or "Someone saw what you did!"
        Notify.Top(titleText, messageText, 5000)
    end

    -- Runs the full witness flow for an API request and reports each stage back
    -- to the server so public events / alerts can be dispatched.
    local function HandleApiWitness(requestId, actionType, options)
        options = type(options) == "table" and options or {}
        local radius            = tonumber(options.radius) or 20.0
        local timeout           = tonumber(options.timeout) or 60000
        local force             = options.forceWitness == true
        local showNotifications = options.showNotifications ~= false

        -- Snapshot witnesses that already exist so we only track the ones we spawn.
        local baseline = {}
        for id in pairs(activeWitnesses or {}) do
            baseline[id] = true
        end

        local target = FindApiWitnessTarget(radius)

        -- No suitable NPC nearby.
        if not target then
            if force then
                if showNotifications then ShowSawNotification() end
                TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'created', { forced = true })
                Citizen.Wait(3000)
                TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'reported', { forced = true })
            else
                TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'stopped', { reason = 'no_target' })
            end
            return
        end

        -- Kick off the normal witness creation pipeline.
        CreateWitness(target, actionType)

        local startTime = GetGameTimer()
        local ourWitnesses = {}
        local firedCreated = false
        local sawAny = false

        while true do
            Citizen.Wait(500)

            local anyActive = false
            local reported = false

            for id, dataEntry in pairs(activeWitnesses or {}) do
                if not baseline[id] then
                    ourWitnesses[id] = true
                end
                if ourWitnesses[id] then
                    anyActive = true
                    sawAny = true
                    if dataEntry.state == "Reported" then
                        reported = true
                    end
                end
            end

            -- Fire "created" once the first witness for this request is tracked.
            if not firedCreated and sawAny then
                firedCreated = true
                TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'created', {})
            end

            if reported then
                -- The server sends the alert and, when asked, the NPC posse.
                TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'reported', {})
                return
            end

            -- All of our witnesses are gone and none reported => stopped / killed.
            if sawAny and not anyActive then
                TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'stopped', { reason = 'stopped' })
                return
            end

            if (GetGameTimer() - startTime) > timeout then
                if force and sawAny then
                    TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'reported', { reason = 'timeout_forced' })
                else
                    TriggerServerEvent('poggy_witnesses:api:stage', requestId, 'stopped', { reason = sawAny and 'timeout' or 'no_witness' })
                end
                return
            end
        end
    end

    -- Server -> client trigger for a witness request.
    RegisterNetEvent('poggy_witnesses:api:spawn', function(requestId, actionType, options)
        Citizen.CreateThread(function()
            HandleApiWitness(requestId, actionType, options)
        end)
    end)

    -- Client convenience export: exports.poggy_witnesses:CreateWitnessLocal(actionType, options)
    -- Routes through the server so the same events / alerts are dispatched.
    exports('CreateWitnessLocal', function(actionType, options)
        TriggerServerEvent('poggy_witnesses:api:request', actionType, options)
    end)
end
