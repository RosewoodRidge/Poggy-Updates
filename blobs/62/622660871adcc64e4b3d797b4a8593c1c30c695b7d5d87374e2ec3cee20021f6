--[[
    poggy_core — server dispatcher.

    Resolves the framework, picks an adapter, and builds the Core object that
    every consumer gets from exports.poggy_core:Get().

    Get() returns a Core bound to the *calling* resource. That gives us three
    things for free: storage ids namespaced per resource, usable-item
    registrations attributed to the right owner so they are dropped when it
    stops and re-registered after an inventory restart (sv_usables.lua), and
    warnings that name the resource at fault.
]]

PoggyCore = PoggyCore or {}

local Util = PoggyCore.Util
local Err  = PoggyCore.Err

local State = {
    ready     = false,
    framework = "standalone",
    adapter   = nil,
    core      = nil,
    --- True when we detected a framework but have no adapter written for it, so
    --- the standalone adapter is standing in and every framework call refuses.
    --- Consumers check this through Core.HasAdapter() before deciding whether
    --- they can rely on us; without it, a half-supported framework would look
    --- exactly like a working one.
    noAdapter = false,
    waiting   = {},   -- Core.Ready callbacks queued before resolution
}

PoggyCore.State = State

-- ---------------------------------------------------------------------------
-- Resolution
-- ---------------------------------------------------------------------------

local function selectAdapter(id)
    return PoggyCore.Adapters[id] or PoggyCore.Adapters.standalone
end

--- Set by the last resolve so `/poggycore detect` can report why it landed
--- where it did instead of leaving you to infer it from one warning line.
PoggyCore.LastResolve = { attempts = 0, adapterError = nil, probed = {} }

local function resolve()
    local started = PoggyCore.StartedFrameworks()
    if #started > 1 then
        Util.Warn("More than one framework core is running (%s). Detection order in config decides; set ForceFramework to be explicit.",
            table.concat(started, ", "))
    end

    local deadline = GetGameTimer() + (PoggyCoreConfig.FrameworkTimeout or 30000)
    local id, core

    if PoggyCoreConfig.ForceFramework == "standalone" then
        id = "standalone"
    else
        -- DetectFramework returns 'standalone' both while a framework core is
        -- still starting and when there is genuinely nothing there. Those are
        -- not the same answer, so 'standalone' cannot end the loop — treating
        -- it as final is what made this give up on the first pass and report no
        -- framework on a server that has one. Keep asking until the deadline.
        local attempts = 0
        while true do
            attempts = attempts + 1
            id, core = PoggyCore.DetectFramework()
            if core then break end
            if GetGameTimer() >= deadline then
                id = "standalone"
                break
            end
            Wait(500)
        end
        PoggyCore.LastResolve.attempts = attempts
    end

    id = id or "standalone"

    -- Detected a framework we have no adapter for. Say so loudly: silently
    -- standing the standalone adapter in would report framework='rsg' while
    -- refusing every call, which looks identical to a working install.
    State.noAdapter = (id ~= "standalone") and (PoggyCore.Adapters[id] == nil)
    if State.noAdapter then
        Util.Error("Detected %s, but no adapter for it has been written yet. " ..
            "Every framework call will refuse. Consumers should check Core.HasAdapter().", id)
    end

    local adapter = selectAdapter(id)
    local ok, err = adapter:init(core)
    PoggyCore.LastResolve.adapterError = (not ok) and tostring(err) or nil
    if not ok then
        Util.Error("The %s adapter failed to start: %s. Falling back to standalone.",
            id, tostring(err))
        adapter = PoggyCore.Adapters.standalone
        adapter:init(nil)
        id = "standalone"
    end

    State.framework = id
    State.adapter   = adapter
    State.core      = core
    State.ready     = true

    if id == "standalone" then
        Util.Warn("No framework detected. Every framework call will refuse with '%s'.", Err.UNSUPPORTED)
        -- Say what was actually looked at. "No framework detected" on a server
        -- that plainly has one is not a useful thing to read at 2am.
        for _, fid in ipairs(PoggyCoreConfig.DetectionOrder) do
            local def = PoggyCore.Frameworks[fid]
            local state = GetResourceState(def.resource)
            if state == "started" then
                Util.Warn("  %s is started but its handshake never succeeded. " ..
                    "poggy_core needs exports.%s to answer with a usable core object.",
                    def.resource, def.resource)
            elseif state ~= "missing" then
                Util.Warn("  %s is '%s', not 'started'.", def.resource, state)
            end
        end
    end

    -- The banner once per start, on the first resolve; a later `/poggycore resolve`
    -- gets one plain line instead.
    local fwText = id == "standalone" and "^3no framework (standalone)^7"
        or ("^2%s^7 ^9(%s)^7"):format(adapter.label, id)
    if not PoggyCore.BannerShown then
        PoggyCore.BannerShown = true
        local lines = {
            ("^2✅ ready^7  ·  v%s  ·  framework: %s  ·  console: ^5poggycore^7 [status|update|selftest|detect]")
                :format(PoggyCore.VERSION, fwText),
        }
        if PoggyCore.Updates and PoggyCore.Updates.Describe then
            lines[2] = PoggyCore.Updates.Describe()
        end
        Util.Banner(lines)
    else
        Util.Log("^2✅ ready^7  ·  v%s  ·  framework: %s", PoggyCore.VERSION, fwText)
    end

    for _, fn in ipairs(State.waiting) do
        CreateThread(function() fn() end)
    end
    State.waiting = {}

    TriggerEvent("poggy_core:ready", id)
    TriggerClientEvent("poggy_core:ready", -1, id, PoggyCore.VERSION,
        PoggyCore.CapsSnapshot(), not State.noAdapter)
end

--- The capability map as a plain table, for shipping to clients.
function PoggyCore.CapsSnapshot()
    if not State.adapter then return {} end
    local out = {}
    for k, v in pairs(State.adapter.caps or {}) do
        if v == true then out[k] = true end
    end
    return out
end

--- A client that started after us, or reconnected, asking where things stand.
RegisterNetEvent("poggy_core:clientHello", function()
    if not State.ready then return end
    TriggerClientEvent("poggy_core:ready", source, State.framework,
        PoggyCore.VERSION, PoggyCore.CapsSnapshot(), not State.noAdapter)
end)

CreateThread(function()
    -- One tick, so every framework resource that starts alongside us has begun,
    -- and so every file in this resource has finished loading (sv_callbacks.lua
    -- loads after this one and defines BuildCallbackApi).
    Wait(0)

    -- Internal callbacks our own client files rely on. Registered here rather
    -- than at file scope because BuildCallbackApi is defined in a later file.
    local Self = PoggyCore.Self()

    --- The client's own character, for the slow path in cl_core.lua when the
    --- framework has not replicated a usable state bag.
    Self.Callback.Register("poggy_core:getChar", function(src)
        return Self.GetChar(src)
    end)

    resolve()
end)

--- Re-run detection on demand. Used by /poggycore resolve, so a framework that
--- came up late can be picked up without restarting the resource.
function PoggyCore.Resolve()
    resolve()
end

-- A late-started framework (someone ran `ensure vorp_core` by hand) should still
-- be picked up rather than leaving us stuck on standalone for the session.
AddEventHandler("onResourceStart", function(resource)
    if State.framework ~= "standalone" then return end
    for id, def in pairs(PoggyCore.Frameworks) do
        if def.resource == resource then
            Util.Log("%s started after us. Re-resolving.", resource)
            CreateThread(function() Wait(1000); resolve() end)
            return
        end
    end
end)

-- ---------------------------------------------------------------------------
-- Guards
-- ---------------------------------------------------------------------------

--- Common preamble for any call that needs a framework and a player.
---@return table|nil adapter
---@return number|nil src
---@return string|nil err
local function guardSrc(src)
    if not State.ready then return nil, nil, Err.NOT_READY end
    local n, err = Util.Source(src)
    if not n then return nil, nil, err end
    return State.adapter, n
end

local function guard()
    if not State.ready then return nil, Err.NOT_READY end
    return State.adapter
end

-- ---------------------------------------------------------------------------
-- Core construction
-- ---------------------------------------------------------------------------

-- ---------------------------------------------------------------------------
-- Item registry cache (inv.items / inv.itemInfo), shared by every consumer
-- ---------------------------------------------------------------------------

-- Items cannot change while a server runs: VORP, RSG and QBR all read their
-- item table once, when the inventory (QBR: qbr-core) starts, and none of them
-- can be restarted without restarting the server. So the registry is read once
-- and kept. It is only read again after something that really changes it: an
-- install.sql that seeded item rows (sv_sql.lua), the hub's explicit re-read,
-- or an inventory start.
local itemCache  = { list = nil, byName = nil, loading = nil, gen = 0 }
local imageCache = {}   -- item name -> boolean, whether its icon file exists

--- The registry. Callers that ask while it is being read wait for that one
--- read instead of starting their own (4000+ rows on a big server).
local function itemRegistry(a)
    if itemCache.list then return itemCache.list, itemCache.byName end
    if itemCache.loading then
        local p = itemCache.loading
        local res = Citizen.Await(p)
        if res and res.list then return res.list, res.byName end
        return nil, nil, res and res.err or Err.FRAMEWORK_ERR
    end
    local p = promise.new()
    itemCache.loading = p
    local gen = itemCache.gen
    local okCall, list, err = pcall(a.itemRegistry, a)
    if not okCall then list, err = nil, tostring(list) end
    local res
    if type(list) == "table" then
        local byName = {}
        for _, it in ipairs(list) do byName[it.name] = it end
        res = { list = list, byName = byName }
        -- A drop during the read means the table changed under it: hand this
        -- answer to the waiting callers, but do not keep it.
        if itemCache.gen == gen then
            itemCache.list, itemCache.byName = list, byName
        end
    else
        res = { err = err or Err.FRAMEWORK_ERR }
    end
    if itemCache.loading == p then itemCache.loading = nil end
    p:resolve(res)
    if res.list then return res.list, res.byName end
    return nil, nil, res.err
end

--- Bumped every time the registry is dropped, so a caller that keeps its own
--- copy (the settings hub) knows when to build it again.
function PoggyCore.ItemCacheGeneration()
    return itemCache.gen
end

--- A copy, so a caller in this Lua state cannot edit the cache.
local function copyItem(a, it, checkImages)
    local c = {}
    for k, v in pairs(it) do c[k] = v end
    if checkImages then
        if imageCache[it.name] == nil then
            imageCache[it.name] = a:itemImageExists(it.name) and true or false
        end
        c.hasImage = imageCache[it.name]
    end
    return c
end

--- Forget the registry; the next inv.items reads it again. sv_sql.lua calls
--- this after an install.sql seeded rows into the framework's item table.
function PoggyCore.DropItemCache()
    itemCache.list, itemCache.byName, itemCache.loading = nil, nil, nil
    itemCache.gen = itemCache.gen + 1
    imageCache = {}
end

-- Read the registry once at start, while nobody is playing yet, so the first
-- item picker or icon check later on costs nothing.
AddEventHandler("poggy_core:ready", function()
    CreateThread(function()
        local a = guard()
        if a and a.itemRegistry then itemRegistry(a) end
    end)
end)

-- An inventory start means its item table was read again (in practice only at
-- server start, since none of them can be restarted live); read ours again too.
-- On QBR the items live in qbr-core itself (QBShared.Items).
AddEventHandler("onResourceStart", function(resource)
    if resource == "vorp_inventory" or resource == "rsg-inventory" or resource == "qbr-core" then
        PoggyCore.DropItemCache()
    end
end)

local cores = {}   -- resource name -> bound Core

local function buildCore(resource)
    local tag = resource or "unknown"

    --- Storage ids are namespaced per resource so two scripts cannot collide,
    --- and so we stay clear of the prefixes RSG reserves.
    ---
    --- A resource that already has containers in the wild must keep its existing
    --- ids or every stored item is orphaned: items are keyed by container id in
    --- the inventory tables, so renaming the container hides its contents. Such
    --- a resource calls Core.Storage.UseRawIds(true) once at startup and
    --- everything below passes ids through untouched.
    ---
    --- 0.13.0: the prefix carries the caller's poggy_id, not its folder name, so a
    --- server owner renaming the folder does not hide what is stored. A script
    --- with no poggy_id line, or whose id equals its folder, keeps exactly the
    --- ids it had. Raw ids are untouched. Poggy() calls reach storage through
    --- poggy_core's own Core (PoggyCore.Self()), whose id is poggy_core.
    local storageRaw = false
    local storageTag = nil
    local function storageId(id, opts)
        if storageRaw or (opts and opts.raw) then return id end
        if not storageTag then
            local I = PoggyCore.Identity
            storageTag = (tostring(I and I.Id(tag) or tag):gsub("[^%w]", "_"))
        end
        local prefix = ("%s_%s_"):format(PoggyCoreConfig.StoragePrefix, storageTag)
        if id:sub(1, #prefix) == prefix then return id end
        return prefix .. id
    end
    local function setStorageRaw(v) storageRaw = v and true or false end

    local Core = {}

    Core.VERSION   = PoggyCore.VERSION
    Core.Err       = PoggyCore.Err
    Core.Currency  = PoggyCore.Currency
    Core.Caps      = PoggyCore.Caps

    -- --- lifecycle ----------------------------------------------------------

    function Core.IsReady() return State.ready end

    --- Framework id, or 'standalone'. Prefer Core.Has() for behaviour decisions.
    function Core.GetFramework() return State.framework end

    --- True when a real adapter is driving the detected framework.
    ---
    --- False means one of two things: no framework is present, or a framework
    --- was detected that poggy_core cannot drive yet. Either way every framework
    --- call will refuse, so a consumer that has its own legacy path should keep
    --- using it rather than switching over.
    function Core.HasAdapter()
        return State.ready and State.framework ~= "standalone" and not State.noAdapter
    end

    --- Run fn once the framework has resolved. Runs immediately if it already has.
    function Core.Ready(fn)
        if not PoggyCore.IsCallable(fn) then return end
        if State.ready then
            CreateThread(function() fn() end)
        else
            State.waiting[#State.waiting + 1] = fn
        end
    end

    --- Block until ready, or until timeout. Returns true when ready.
    function Core.WaitReady(timeoutMs)
        local deadline = GetGameTimer() + (timeoutMs or 30000)
        while not State.ready and GetGameTimer() < deadline do Wait(50) end
        return State.ready
    end

    --- Does the detected framework support this capability? See PoggyCore.Caps.
    function Core.Has(capability)
        if not State.ready then return false end
        -- 0.25.0: a duty provider answers and sets duty on every framework.
        if (capability == "char.onduty" or capability == "job.duty")
            and PoggyCore.Jobs and PoggyCore.Jobs.DutyProvided() then
            return true
        end
        return State.adapter.caps[capability] == true
    end

    --- Hard version gate for third-party consumers. Errors loudly at boot rather
    --- than failing mysteriously later.
    function Core.RequireVersion(min)
        local function parts(v)
            local a, b, c = v:match("^(%d+)%.(%d+)%.?(%d*)$")
            return tonumber(a) or 0, tonumber(b) or 0, tonumber(c) or 0
        end
        local ha, hb, hc = parts(PoggyCore.VERSION)
        local na, nb, nc = parts(tostring(min))
        local have = ha * 10000 + hb * 100 + hc
        local need = na * 10000 + nb * 100 + nc
        if have < need then
            error(("[poggy_core] %s needs poggy_core >= %s but this is %s.")
                :format(tag, min, PoggyCore.VERSION), 2)
        end
        return true
    end

    -- --- identity -----------------------------------------------------------

    ---@return PoggyChar|nil
    --- 0.25.0: with a duty provider, onDuty is its answer on every framework.
    --- raw = true is the framework's own character, duty included.
    function Core.GetChar(src, raw)
        local a, n = guardSrc(src)
        if not a then return nil end
        local char = a:getChar(n)
        if char and not raw and PoggyCore.Jobs.DutyProvided() and not PoggyCore.Jobs.DutyBusy(n) then
            char.onDuty = PoggyCore.Jobs.DutyOf(n)
        end
        return char
    end

    ---@return PoggyChar|nil
    function Core.GetCharByCharId(charId)
        local a = guard()
        if not a or charId == nil then return nil end
        local char = a:getCharByCharId(charId)
        if char and char.source and PoggyCore.Jobs.DutyProvided() and not PoggyCore.Jobs.DutyBusy(char.source) then
            char.onDuty = PoggyCore.Jobs.DutyOf(char.source)
        end
        return char
    end

    --- Canonical character id for a source, as a string.
    function Core.GetCharId(src)
        local char = Core.GetChar(src)
        return char and char.charId or nil
    end

    function Core.GetPlayers()
        local a = guard()
        if not a then return {} end
        return a:getPlayers()
    end

    --- A character by id, online or not. Needs a thread.
    ---@return PoggyChar|nil
    function Core.GetCharOffline(charId, withAppearance)
        local a, err = guard()
        if not a then return nil, err end
        if charId == nil then return nil, Err.BAD_ARG end
        return a:charOffline(charId, withAppearance and true or false)
    end

    --- Every character, online or not. opts: search, limit, offset, withJob
    --- (0.25.0: rows gain job, jobLabel, jobGrade, online, src). Needs a thread.
    function Core.ListChars(opts)
        local a, err = guard()
        if not a then return nil, err end
        opts = type(opts) == "table" and opts or {}
        local rows, lerr = a:charList(opts)
        if rows and opts.withJob then PoggyCore.Jobs.DecorateList(a, rows) end
        return rows, lerr
    end

    --- Server ids of players on duty, optionally with a job (name or array) and
    --- at least minGrade. Unknown duty counts as off duty.
    function Core.GetPlayersOnDuty(job, minGrade)
        local a, err = guard()
        if not a then return nil, err end
        local list = job ~= nil and (type(job) == "table" and job or { job }) or nil
        minGrade = tonumber(minGrade)
        -- 0.25.0: a duty provider is the truth for duty on every framework.
        if PoggyCore.Jobs.DutyProvided() then
            return PoggyCore.Jobs.OnDutyList(a, list, minGrade)
        end
        local out = {}
        for _, src in ipairs(a:getPlayers()) do
            local char = a:getChar(src)
            if char and char.onDuty == true then
                local match = true
                if list then
                    match = PoggyCore.InList(char.job, list)
                        and (not minGrade or (tonumber(char.jobGrade) or 0) >= minGrade)
                end
                if match then out[#out + 1] = src end
            end
        end
        return out
    end

    -- --- money --------------------------------------------------------------

    Core.Money = {}

    --- 0.17.0: a registered bank provider (poggy_banking) answers for 'bank'
    --- ahead of the adapter, on every framework. See server/sv_providers.lua.
    local BANK = PoggyCore.Currency.BANK
    --- raw = true bypasses the provider: the provider itself uses it to read
    --- and mirror the framework's own bank field on RSG and QBR.
    local function bankProvided(currency, raw)
        return currency == BANK and not raw and PoggyCore.Providers.Has("bank")
    end

    function Core.Money.Supports(currency)
        if bankProvided(currency) then return true end
        return Core.Has("money." .. tostring(currency))
    end

    function Core.Money.Get(src, currency, raw)
        local a, n, err = guardSrc(src)
        if not a then return nil, err end
        currency = currency or PoggyCore.Currency.CASH
        if bankProvided(currency, raw) then
            local ok, v, perr = PoggyCore.Providers.Call("bank", "get", n)
            if not ok then return nil, perr end
            return tonumber(v) or 0
        end
        if not Core.Money.Supports(currency) then
            Util.WarnOnce(tag, "money." .. currency,
                "asked for '%s' but %s has no such currency.", currency, State.framework)
            return nil, Err.UNSUPPORTED
        end
        return a:moneyGet(n, currency)
    end

    local function moneyMutate(op, src, currency, amount, reason, raw)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        currency = currency or PoggyCore.Currency.CASH
        local amt, aerr = Util.Amount(amount)
        if not amt then return false, aerr end
        if bankProvided(currency, raw) then
            Util.Debug("[%s] money.%s bank %s (%s) -> %s", tag, op, amt, reason or "-", PoggyCore.Providers.Owner("bank"))
            local ok, _, perr = PoggyCore.Providers.Call("bank", op, n, amt, reason or tag)
            if not ok then return false, perr or Err.FRAMEWORK_ERR end
            return true
        end
        if not Core.Money.Supports(currency) then
            Util.WarnOnce(tag, "money." .. currency,
                "tried to %s '%s' but %s has no such currency.", op, currency, State.framework)
            return false, Err.UNSUPPORTED
        end
        Util.Debug("[%s] money.%s %s %s (%s)", tag, op, currency, amt, reason or "-")
        if op == "add"    then return a:moneyAdd(n, currency, amt, reason) end
        if op == "remove" then return a:moneyRemove(n, currency, amt, reason) end
        return a:moneySet(n, currency, amt, reason)
    end

    function Core.Money.Add(src, currency, amount, reason)
        return moneyMutate("add", src, currency, amount, reason)
    end

    function Core.Money.Remove(src, currency, amount, reason)
        return moneyMutate("remove", src, currency, amount, reason)
    end

    function Core.Money.Set(src, currency, amount, reason, raw)
        return moneyMutate("set", src, currency, amount, reason, raw)
    end

    -- --- jobs ---------------------------------------------------------------

    Core.Job = {}

    --- @return string name, number grade, string label, string|nil gradeLabel, boolean|nil onDuty
    --- raw = true (0.25.0): duty as the framework has it, past a duty provider.
    function Core.Job.Get(src, raw)
        local char = Core.GetChar(src, raw)
        if not char then return nil end
        return char.job, char.jobGrade, char.jobLabel, char.jobGradeLabel, char.onDuty
    end

    --- persist: also write the job to the framework's database. From a thread
    --- the write is awaited, and a failure returns false with the in-memory job
    --- already set. Off a thread it runs on its own and a failure is logged.
    function Core.Job.Set(src, name, grade, label, persist)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        if type(name) ~= "string" or name == "" then return false, Err.BAD_ARG end
        local ok, jerr = a:jobSet(n, name, grade, label)
        if not ok or not persist then return ok, jerr end

        if Util.CanYield() then
            local pok, perr = a:jobPersist(n, name, grade, label)
            if not pok then
                Util.WarnOnce(tag, "job.persist." .. tostring(perr),
                    "job.set persist failed (%s); the job is set in memory only.", tostring(perr))
                return false, perr or Err.FRAMEWORK_ERR
            end
            return true
        end

        CreateThread(function()
            local pok, perr = a:jobPersist(n, name, grade, label)
            if not pok then
                Util.Warn("[%s] job.set persist for player %s failed (%s); the job is set in memory only.",
                    tag, tostring(n), tostring(perr))
            end
        end)
        return true
    end

    --- 0.25.0: a duty provider sets duty on every framework; raw = true sets
    --- the framework's own (the provider itself uses it on RSG and QBR so
    --- job.onduty stays in step for scripts that read it).
    function Core.Job.SetDuty(src, onDuty, raw)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        if not raw and PoggyCore.Jobs.DutyProvided() and not PoggyCore.Jobs.DutySetBusy(n) then
            return PoggyCore.Jobs.SetDuty(n, onDuty)
        end
        if State.adapter.caps["job.duty"] ~= true then
            Util.WarnOnce(tag, "job.duty", "%s cannot set duty state.", State.framework)
            return false, Err.UNSUPPORTED
        end
        return a:jobSetDuty(n, onDuty and true or false)
    end

    --- Case-insensitive. `want` is a job name or an array of them.
    function Core.Job.Has(src, want, minGrade)
        local char = Core.GetChar(src)
        if not char then return false end
        local list = type(want) == "table" and want or { want }
        if not PoggyCore.InList(char.job, list) then return false end
        if minGrade and char.jobGrade < minGrade then return false end
        return true
    end

    --- LawJobs, plus (0.25.0, LeoJobsAreLaw) every job the framework types "leo".
    function Core.Job.IsLaw(src)
        local char = Core.GetChar(src, true)
        return char and PoggyCore.Jobs.IsLawJob(char.job) or false
    end

    function Core.Job.IsMedical(src)
        local char = Core.GetChar(src)
        return char and PoggyCore.InList(char.job, PoggyCoreConfig.MedicalJobs) or false
    end

    --- Normalised job-change subscription. Every framework signals this
    --- differently and two of them barely signal it at all; sv_events wires
    --- whatever exists into this one event.
    function Core.Job.OnChange(fn)
        if not PoggyCore.IsCallable(fn) then return end
        AddEventHandler("poggy_core:jobChanged", fn)
    end

    -- --- inventory ----------------------------------------------------------

    Core.Inventory = {}

    function Core.Inventory.CanCarry(src, item, qty)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        local name, amt = Util.Item(item, qty)
        if not name then return false, amt end
        return a:invCanCarry(n, name, amt)
    end

    --- 0.16.0. The largest n in [0, cap] for which fits(n) holds, asking as few
    --- times as it can: 1, then cap, then halving between them (about ten
    --- checks for a cap of 1000). Relies on anything smaller than an amount
    --- that fits also fitting, which is true of every carry check.
    --- nil, err when the first check could not be answered at all.
    local function largestFitting(fits, cap)
        cap = math.floor(tonumber(cap) or 1000)
        if cap < 1 then return 0 end
        local one, why = fits(1)
        if not one then
            if why == nil or why == Err.NO_SPACE then return 0 end
            return nil, why
        end
        if cap == 1 or fits(cap) then return cap end
        local lo, hi = 1, cap            -- lo fits, hi does not
        while hi - lo > 1 do
            local mid = (lo + hi) // 2
            if fits(mid) then lo = mid else hi = mid end
        end
        return lo
    end

    --- 0.16.0. How many more of `item` the player can hold, up to `cap`
    --- (default 1000). Built on the adapter's own invCanCarry, so it follows
    --- whatever that framework checks: VORP the item's limit and the
    --- inventory, RSG and QBR weight and slots. Scripts use this instead of
    --- reading a framework's limit themselves. An adapter with a direct answer
    --- may provide invMaxCarry(src, item, cap).
    function Core.Inventory.MaxCarry(src, item, cap)
        local a, n, err = guardSrc(src)
        if not a then return nil, err end
        local name, nameErr = Util.Item(item, 1)
        if not name then return nil, nameErr end
        if a.invMaxCarry then return a:invMaxCarry(n, name, cap) end
        return largestFitting(function(q) return a:invCanCarry(n, name, q) end, cap)
    end

    --- Always capacity-checked first, on every framework without exception.
    --- RSG's own AddItem drops the item on the ground when it does not fit and
    --- returns false; QBR has no capacity check at all. Checking here is what
    --- makes `ok` mean the same thing everywhere.
    function Core.Inventory.Add(src, item, qty, meta)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        local name, amt = Util.Item(item, qty)
        if not name then return false, amt end

        local can, cerr = a:invCanCarry(n, name, amt)
        if not can then return false, cerr or Err.NO_SPACE end

        Util.Debug("[%s] inv.add %s x%d", tag, name, amt)
        return a:invAdd(n, name, amt, meta)
    end

    function Core.Inventory.Remove(src, item, qty, meta)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        local name, amt = Util.Item(item, qty)
        if not name then return false, amt end
        Util.Debug("[%s] inv.remove %s x%d", tag, name, amt)
        return a:invRemove(n, name, amt, meta)
    end

    function Core.Inventory.Count(src, item, meta)
        local a, n = guardSrc(src)
        if not a then return 0 end
        if type(item) ~= "string" then return 0 end
        return a:invCount(n, item, meta)
    end

    function Core.Inventory.Has(src, item, qty)
        return Core.Inventory.Count(src, item) >= (tonumber(qty) or 1)
    end

    ---@return PoggyItem[]
    function Core.Inventory.Get(src)
        local a, n = guardSrc(src)
        if not a then return {} end
        return a:invGet(n)
    end

    function Core.Inventory.SetMeta(src, itemId, meta, amount)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        return a:invSetMeta(n, itemId, meta, amount)
    end

    --- Run fn when a player uses `item`. Held in poggy_core's own registry
    --- (sv_usables.lua): re-registered after the inventory resource restarts,
    --- dropped when this resource stops. Do not watch for the inventory
    --- restarting yourself.
    function Core.Inventory.RegisterUsable(item, fn)
        -- `tag` is the calling resource; the registry keys ownership on it.
        return PoggyCore.Usables.Register(tag, item, fn)
    end

    --- The item registry. opts: search (name or label), limit, checkImages.
    ---@return table|nil items
    function Core.Inventory.Items(opts)
        local a, err = guard()
        if not a then return nil, err end
        opts = type(opts) == "table" and opts or {}
        local list, _, lerr = itemRegistry(a)
        if not list then return nil, lerr end

        local needle = (type(opts.search) == "string" and opts.search ~= "") and opts.search:lower() or nil
        local limit  = tonumber(opts.limit)
        local out = {}
        for _, it in ipairs(list) do
            if not needle
                or tostring(it.name):lower():find(needle, 1, true)
                or tostring(it.label or ""):lower():find(needle, 1, true) then
                out[#out + 1] = copyItem(a, it, opts.checkImages)
                if limit and #out >= limit then break end
            end
        end
        return out
    end

    --- One item from the registry, or nil, 'not_found'.
    function Core.Inventory.ItemInfo(item, checkImages)
        local a, err = guard()
        if not a then return nil, err end
        if type(item) ~= "string" or item == "" then return nil, Err.BAD_ARG end
        local _, byName, lerr = itemRegistry(a)
        if not byName then return nil, lerr end
        local it = byName[item]
        if not it then return nil, Err.NOT_FOUND end
        return copyItem(a, it, checkImages)
    end

    --- The URL prefix item icons live under.
    function Core.Inventory.ImageBase()
        local a, err = guard()
        if not a then return nil, err end
        local base = a:imageBase()
        if not base then return nil, Err.UNSUPPORTED end
        return base
    end

    --- Close the player's own inventory screen.
    function Core.Inventory.Close(src)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        return a:invClose(n)
    end

    -- --- weapons ------------------------------------------------------------
    -- Deliberately separate from Inventory: only VORP and RSG model weapons as
    -- first-class objects. RedEM and RPX treat them as ordinary items, so a
    -- merged API would be a lie on two of five frameworks.

    Core.Weapons = {}

    function Core.Weapons.Get(src)
        local a, n = guardSrc(src)
        if not a then return {} end
        return a:weaponsGet(n)
    end

    --- `keep` (0.34.0) is what Details answered: the weapon comes back as it was.
    function Core.Weapons.Add(src, weapon, ammo, components, keep)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        return a:weaponAdd(n, weapon, ammo, components, type(keep) == "table" and keep or nil)
    end

    --- 0.34.0. One carried weapon, with everything needed to make it again.
    --- weapon.get's rows differ per framework, so the row is found by the same id.
    function Core.Weapons.Details(src, weaponId)
        local a, n, err = guardSrc(src)
        if not a then return nil, err end
        if weaponId == nil then return nil, Err.BAD_ARG end
        for _, w in ipairs(a:weaponsGet(n)) do
            local id = w.id or w.slot or w.name
            if tostring(id) == tostring(weaponId) then
                return {
                    id = id, name = w.name, label = w.custom_label or w.label or w.name,
                    serial = w.serial_number or w.serial, keep = a:weaponKeep(w) or {},
                }
            end
        end
        return nil, Err.NOT_FOUND
    end

    function Core.Weapons.Remove(src, weaponId)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        return a:weaponRemove(n, weaponId)
    end

    --- Room for `qty` more weapons (optionally a named one)? false comes with 'no_space'.
    function Core.Weapons.CanCarry(src, qty, weapon)
        local a, n, err = guardSrc(src)
        if not a then return false, err end
        local amt = tonumber(qty or 1)
        if not amt or amt <= 0 or amt % 1 ~= 0 then return false, Err.BAD_ARG end
        return a:weaponCanCarry(n, amt, weapon)
    end

    --- 0.16.0. How many more weapons (of `weapon`, when given) fit, up to `cap`;
    --- built on weaponCanCarry the same way as Inventory.MaxCarry.
    function Core.Weapons.MaxCarry(src, weapon, cap)
        local a, n, err = guardSrc(src)
        if not a then return nil, err end
        return largestFitting(function(q) return a:weaponCanCarry(n, q, weapon) end, cap)
    end

    -- --- storage ------------------------------------------------------------
    -- Implemented in sv_storage.lua, which owns the registry and the re-register
    -- bookkeeping. This is just the binding.

    Core.Storage = PoggyCore.BuildStorageApi(tag, storageId, guard, setStorageRaw)

    -- --- notifications ------------------------------------------------------

    local notify = setmetatable({}, {
        __call = function(_, src, text, kind, duration)
            return PoggyCore.Notify(src, text, kind, duration)
        end,
    })

    function notify.Rich(src, opts)
        return PoggyCore.NotifyRich(src, opts)
    end

    -- Style-preserving variants. Use these when migrating code that already
    -- picked a specific on-screen style; use the plain Core.Notify for new code,
    -- because it is the one that stays portable.
    function notify.Tip(src, text, duration)
        return PoggyCore.NotifyStyled(src, "tip", { text = text, duration = duration })
    end
    function notify.Right(src, text, duration)
        return PoggyCore.NotifyStyled(src, "right", { text = text, duration = duration })
    end
    function notify.Objective(src, text, duration)
        return PoggyCore.NotifyStyled(src, "objective", { text = text, duration = duration })
    end
    function notify.Top(src, title, subtitle, duration)
        return PoggyCore.NotifyStyled(src, "top",
            { title = title, subtitle = subtitle, duration = duration })
    end
    function notify.Advanced(src, text, dict, icon, color, duration)
        return PoggyCore.NotifyStyled(src, "advanced",
            { text = text, dict = dict, icon = icon, color = color, duration = duration })
    end

    Core.Notify = notify

    -- --- callbacks ----------------------------------------------------------
    -- Our own transport, not the framework's. See sv_callbacks.lua for why.

    Core.Callback = PoggyCore.BuildCallbackApi(tag)

    -- --- permissions --------------------------------------------------------

    Core.Perms = {}

    function Core.Perms.GetGroup(src)
        local a, n = guardSrc(src)
        if not a then return "user" end
        return a:permGroup(n)
    end

    --- Every group poggy_core can see for a player, lower-cased and deduped:
    --- the character's group, the framework's own user object (VORP keeps
    --- admin on the USER, not the character) and, where the adapter can
    --- list them, every permission level held (RSG's ACE levels).
    function Core.Perms.Groups(src)
        local seen, out = {}, {}
        local function add(g)
            g = tostring(g or ""):lower()
            if g ~= "" and not seen[g] then seen[g] = true; out[#out + 1] = g end
        end
        add(Core.Perms.GetGroup(src))
        local ch = Core.GetChar(src)
        if ch then add(ch.group) end
        local native = Core.Native()
        local okIdx, getUser = pcall(function() return native and native.getUser end)
        if okIdx and PoggyCore.IsCallable(getUser) then
            local ok, u = pcall(getUser, src)
            if ok and u then add(u.getGroup) end
        end
        local a = State.adapter
        if a and a.permGroups then
            local ok, groups = pcall(a.permGroups, a, src)
            if ok and type(groups) == "table" then for _, g in ipairs(groups) do add(g) end end
        end
        return out
    end

    local ADMIN_GROUPS = { admin = true, superadmin = true, god = true, owner = true, headadmin = true, developer = true }

    --- 0.17.1: an admin on the framework's USER record counts, not only one
    --- on the character. On VORP that is where admins usually are, so before
    --- this a server owner was refused by their own admin commands.
    function Core.Perms.IsAdmin(src)
        for _, g in ipairs(Core.Perms.Groups(src)) do
            if ADMIN_GROUPS[g] then return true end
        end
        return false
    end

    -- --- menus and input (0.14.0) -------------------------------------------
    -- Drawn on the named player's client by poggy_core's own page; the round
    -- trip is server/sv_ui.lua. Both Open and Text wait for the player, so
    -- they need a thread.

    Core.Menu = {
        --- Open a list menu on a player's screen and wait. Returns
        --- { value, index, item }, or false plus 'closed', 'timeout',
        --- 'bad_argument', 'not_found' or 'needs_thread'.
        ---@param opts table { title, items = { { label, value?, desc?, right?, disabled? } }, subtitle?, cursor?, closeText? }
        Open = function(src, opts)
            local ok, value, err = PoggyCore.Ui.Menu(src, opts)
            if not ok then return false, err end
            return value, nil
        end,
        --- Take down whatever poggy_core has open for that player.
        Close = function(src) return PoggyCore.Ui.Close(src) end,
    }

    --- One text box on a player's screen. Returns the text (a number when
    --- numeric = true), or false plus an error. Core.Input(src, opts) still
    --- works and does the same as Core.Input.Text(src, opts).
    local function inputText(src, opts)
        local ok, value, err = PoggyCore.Ui.Input(src, opts)
        if not ok then return false, err end
        return value, nil
    end

    Core.Input = setmetatable({ Text = inputText }, {
        __call = function(_, src, opts) return inputText(src, opts) end,
    })

    -- --- escape hatch -------------------------------------------------------

    --- The framework's own core object. Using this makes your script
    --- framework-specific; it exists so nobody is ever blocked.
    function Core.Native()
        local a = guard()
        if not a then return nil end
        return a:nativeCore()
    end

    return Core
end

--- Public entry point. Returns a Core bound to the calling resource.
exports("Get", function()
    local resource = GetInvokingResource() or "poggy_core"
    if not cores[resource] then
        cores[resource] = buildCore(resource)
        Util.Debug("built Core for %s", resource)
    end
    return cores[resource]
end)

--- Internal handle for our own files.
function PoggyCore.Self()
    if not cores["poggy_core"] then cores["poggy_core"] = buildCore("poggy_core") end
    return cores["poggy_core"]
end

-- ---------------------------------------------------------------------------
-- Normalised job-change signal
-- ---------------------------------------------------------------------------
-- VORP fires vorp:playerJobChange and vorp:playerJobGradeChange as local server
-- events. Other frameworks differ, and two of them barely signal at all; each
-- adapter's wiring goes here so consumers only ever see poggy_core:jobChanged.

AddEventHandler("vorp:playerJobChange", function(src, newJob, oldJob)
    if State.framework ~= "vorp" then return end
    local char = State.adapter:getChar(src)
    TriggerEvent("poggy_core:jobChanged", src, newJob, char and char.jobGrade or 0, oldJob, nil)
    -- 0.11.0: the client hears it too (cl_core re-broadcasts poggy_core:jobChangedLocal).
    TriggerClientEvent("poggy_core:jobChanged", src, newJob, char and char.jobGrade or 0, oldJob, nil)
end)

AddEventHandler("vorp:playerJobGradeChange", function(src, newGrade, oldGrade)
    if State.framework ~= "vorp" then return end
    local char = State.adapter:getChar(src)
    TriggerEvent("poggy_core:jobChanged", src, char and char.job or nil, newGrade, char and char.job or nil, oldGrade)
    TriggerClientEvent("poggy_core:jobChanged", src, char and char.job or nil, newGrade, char and char.job or nil, oldGrade)
end)

-- Character selection, normalised. VORP fires vorp:SelectedCharacter locally
-- with (source, character).
AddEventHandler("vorp:SelectedCharacter", function(src, character)
    if State.framework ~= "vorp" then return end
    -- Carry the character id with the event. Scripts that key anything on the
    -- character need it the moment they hear about the load, and making them
    -- ask for it straight afterwards is a guaranteed round trip.
    local charId = character and character.charIdentifier and tostring(character.charIdentifier) or nil
    TriggerEvent("poggy_core:charLoaded", src, charId)
    TriggerClientEvent("poggy_core:charLoaded", src, charId)
end)

-- RSG. RSGCore:Server:OnJobUpdate(source, job) is fired by both SetJob and
-- SetJobDuty (rsg-core server/player.lua:215 and 259) and carries no old job,
-- so the last job seen per player is kept here: a duty toggle that changes
-- neither name nor grade is not relayed, and a real change carries the old
-- values the way VORP's events do. RSGCore:Server:PlayerLoaded(Player) fires
-- inside CreatePlayer (player.lua:471) with the player object; the arguments
-- of a local event cross the resource boundary as a copy, which is all that is
-- read here.
local rsgLastJob = {}

AddEventHandler("RSGCore:Server:PlayerLoaded", function(player)
    if State.framework ~= "rsg" then return end
    local pd = type(player) == "table" and player.PlayerData or nil
    local src = pd and tonumber(pd.source) or nil
    if not src then return end
    local job = type(pd.job) == "table" and pd.job or {}
    rsgLastJob[src] = {
        name  = job.name,
        grade = tonumber(type(job.grade) == "table" and job.grade.level) or 0,
    }
    local charId = pd.citizenid and tostring(pd.citizenid) or nil
    TriggerEvent("poggy_core:charLoaded", src, charId)
    TriggerClientEvent("poggy_core:charLoaded", src, charId)
end)

AddEventHandler("RSGCore:Server:OnJobUpdate", function(src, job)
    if State.framework ~= "rsg" then return end
    src = tonumber(src)
    if not src or type(job) ~= "table" then return end
    local newJob   = job.name
    local newGrade = tonumber(type(job.grade) == "table" and job.grade.level) or 0
    local old = rsgLastJob[src] or {}
    rsgLastJob[src] = { name = newJob, grade = newGrade }
    if old.name == newJob and old.grade == newGrade then return end   -- duty toggle only
    TriggerEvent("poggy_core:jobChanged", src, newJob, newGrade, old.name, old.grade)
    TriggerClientEvent("poggy_core:jobChanged", src, newJob, newGrade, old.name, old.grade)
end)

-- QBR. qbr-core fires NO server event on a job change: SetJob sends only the
-- client event QBCore:Client:OnJobUpdate (qbr-core server/player.lua:171) and
-- SetJobDuty sends nothing but a PlayerData push. So the last job seen per
-- player is kept here and compared again whenever something says it may have
-- moved: the adapter's own jobSet, and a "look again" poke that poggy_core's
-- client sends when it hears QBCore:Client:OnJobUpdate (client/cl_core.lua).
-- The job is always read back from qbr-core; nothing from the client is
-- trusted beyond "check me". A duty toggle changes neither name nor grade and
-- is not relayed. QBCore:Server:PlayerLoaded(Player) fires inside CreatePlayer
-- (player.lua:469) with the player object, a copy, and seeds the table.
local qbrLastJob = {}

--- Compare a player's job with the last one seen and relay a real change.
--- `seed` is the job as it was just before a set made through the adapter,
--- used when nothing was seen yet (poggy_core started after the player loaded).
function PoggyCore.QbrJobCheck(src, seed)
    if State.framework ~= "qbr" or not State.adapter then return end
    src = tonumber(src)
    if not src then return end
    local _, pd = State.adapter:raw(src)
    local job = pd and type(pd.job) == "table" and pd.job or nil
    if not job then return end
    local newJob   = job.name
    local newGrade = tonumber(type(job.grade) == "table" and job.grade.level) or 0
    local old = qbrLastJob[src] or seed
    qbrLastJob[src] = { name = newJob, grade = newGrade }
    if not old then return end                                         -- first sight; nothing to compare
    if old.name == newJob and old.grade == newGrade then return end   -- duty toggle only
    TriggerEvent("poggy_core:jobChanged", src, newJob, newGrade, old.name, old.grade)
    TriggerClientEvent("poggy_core:jobChanged", src, newJob, newGrade, old.name, old.grade)
end

AddEventHandler("QBCore:Server:PlayerLoaded", function(player)
    if State.framework ~= "qbr" then return end
    local pd = type(player) == "table" and player.PlayerData or nil
    local src = pd and tonumber(pd.source) or nil
    if not src then return end
    local job = type(pd.job) == "table" and pd.job or {}
    qbrLastJob[src] = {
        name  = job.name,
        grade = tonumber(type(job.grade) == "table" and job.grade.level) or 0,
    }
    local charId = pd.citizenid and tostring(pd.citizenid) or nil
    TriggerEvent("poggy_core:charLoaded", src, charId)
    TriggerClientEvent("poggy_core:charLoaded", src, charId)
end)

RegisterNetEvent("poggy_core:qbr:jobPoke", function()
    local src = source
    if State.framework ~= "qbr" then return end
    PoggyCore.QbrJobCheck(src)
end)

AddEventHandler("playerDropped", function()
    rsgLastJob[tonumber(source)] = nil
    qbrLastJob[tonumber(source)] = nil
end)
