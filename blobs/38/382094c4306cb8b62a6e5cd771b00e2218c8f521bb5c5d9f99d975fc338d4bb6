--[[
    poggy_core — the police jobs, changed in one place (0.32.0).

    The law script (the one registered with law.register, Poggy Police) owns
    the departments. When an admin renames a job there, adds a department or
    closes one, every Poggy script that names the job has to follow. This file
    does that, through the settings hub's own engine (Hub.Apply), so every
    write is checked, backed up, and in the history like a save in /poggy:

      law.roles         where every Poggy script names the police jobs
      law.rolesSave     add, remove or rename jobs everywhere; link lists
      law.rolesRestart  restart the scripts a save changed, when an admin says so

    Who may call: only the resource registered as the law provider, for a
    player who is an admin (Hub.Allowed, or the ACE poggy_police.admin).

    What counts as "a job name" in a config: a field hub.json marks with
    picker = "job", or a value whose nearest named key is about jobs (jobs,
    Job, joblock, LawJobs, exemptJobs ...), or a key of a map with such a name
    (["police"] = {...}). A menu entry with id = "police" or a badge called
    "sheriff" is neither, and is never touched.

    Added and removed jobs go into the lawmen / medics role, the lists linked
    to it, and the two LawJobs / MedicalJobs lists (poggy_core's and the law
    script's) whether they are linked or not. Lists nobody linked are only
    shown: whether a shop's job lock should follow the police is the owner's
    decision (law.rolesSave link = {...}). A rename changes the old name
    wherever it stands, linked or not, because the old name no longer exists.

    Job names kept in a script's own database are that script's to move: the
    server event poggy_core:jobRenamed (from, to) tells it.

    Nothing restarts by itself. The answer names the scripts that read their
    config only at start, and law.rolesRestart restarts exactly those.
]]

PoggyCore = PoggyCore or {}

local Util = PoggyCore.Util
local Err  = PoggyCore.Err
local Hub  = PoggyCore.Hub
local I    = Hub and Hub.Internal

local SELF = GetCurrentResourceName()

local LawRoles = {}
PoggyCore.LawRoles = LawRoles

local ROLES = { lawmen = "LawJobs", medics = "MedicalJobs" }   -- role -> the flat list beside it
local LABELS = { lawmen = "Lawmen", medics = "Medics" }

local pending = {}      -- script id -> true: changed by us, not restarted yet

local function low(s) return tostring(s):lower() end

local function validJob(s)
    return type(s) == "string" and s ~= "" and #s <= 64 and not s:find("[^%w_%-]")
end

--- Who may: the law provider's own calls, for an admin.
function LawRoles.Allowed(resource, src)
    local P = PoggyCore.Providers
    if not P or P.Owner("law") ~= resource then return false end
    src = tonumber(src)
    if not src or src < 0 then return false end
    if src == 0 then return true end
    local ok, ace = pcall(IsPlayerAceAllowed, src, "poggy_police.admin")
    if ok and ace == true then return true end
    return Hub.Allowed(src)
end

-- ---------------------------------------------------------------------------
-- Finding job names in a script's settings
-- ---------------------------------------------------------------------------

local NOT_A_NAME = { "label", "title", "text", "desc", "message", "colo", "event", "sound", "command", "webhook", "url", "image", "icon",
    "account", "prefix", "grade", "rank" }

--- Is a key like this about jobs?
local function jobKey(key)
    if type(key) ~= "string" then return false end
    local k = key:lower()
    if not k:find("job", 1, true) then return false end
    for _, w in ipairs(NOT_A_NAME) do
        if k:find(w, 1, true) then return false end
    end
    return true
end

--- A map keyed by job may be called anything with "job" in it (meboxJobColors).
local function jobMap(key) return type(key) == "string" and key:lower():find("job", 1, true) ~= nil end

local function pathOf(base, segs)
    local out = { base }
    for _, s in ipairs(segs) do
        if type(s) == "string" then
            if s:match("^[%a_][%w_]*$") then out[#out + 1] = "." .. s else out[#out + 1] = ("[%q]"):format(s) end
        else
            out[#out + 1] = ("[%d]"):format(s)
        end
    end
    return table.concat(out)
end

local function with(segs, s)
    local out = { table.unpack(segs) }
    out[#out + 1] = s
    return out
end

local function isList(t)
    local n = 0
    for k in pairs(t) do
        if math.type(k) ~= "integer" then return false end
        n = n + 1
    end
    return n == #t
end

local function allStrings(t)
    if not isList(t) or #t == 0 then return false end
    for _, v in ipairs(t) do if type(v) ~= "string" then return false end end
    return true
end

--- Every place a built script names one of `jobs` ({ [lower] = true }).
--- Each: { file, path, kind = "list"|"single"|"key"|"preset", value, node, hits = { names }, key? }
--- law: every police job ({ [lower] = true }), to know a list of nothing but those.
--- path is the setting (a list), the value itself (single), or the map that has the key.
function LawRoles.Find(b, jobs, law)
    local out = {}

    local function add(node, kind, path, value, hits, extra)
        local e = { file = node.file, path = path, kind = kind, value = value, node = node, hits = hits }
        for k, v in pairs(extra or {}) do e[k] = v end
        out[#out + 1] = e
    end

    local function hitsIn(list)
        local hits = {}
        for _, v in ipairs(list) do if jobs[low(v)] then hits[#hits + 1] = v end end
        return hits
    end

    --- about: the nearest named key is about jobs, or hub.json says picker = job.
    --- keyed: this table's own keys may be jobs.
    local function visit(node, fields, base, segs, value, about, depth, keyed)
        if depth > 8 then return end
        if type(value) == "string" then
            if about and jobs[low(value)] then add(node, "single", pathOf(base, segs), value, { value }) end
            return
        end
        if type(value) ~= "table" or value.__type then return end
        if allStrings(value) then
            local hits = hitsIn(value)
            -- A list that holds nothing but police jobs is one, whatever it is
            -- called; so is a list linked to the role.
            local only = node.role ~= nil and ROLES[node.role] ~= nil
            if not only and #hits > 0 and #value >= 2 then
                only = true
                for _, j in ipairs(value) do if not jobs[low(j)] and not (law and law[low(j)]) then only = false break end end
            end
            if #hits > 0 and (about or only) then add(node, "list", pathOf(base, segs), value, hits) end
            return
        end
        -- A named preset of a job's rank: { job = "sheriff", label = "DEPUTY", grade = 1 }.
        if type(value.job) == "string" and type(value.label) == "string" and jobs[low(value.job)] then
            add(node, "preset", pathOf(base, segs), value, { value.job })
        end
        for k, v in pairs(value) do
            local s2 = with(segs, k)
            local fm = fields and I.fieldMeta(fields, s2) or nil
            local a, kd = about, keyed
            if type(k) == "string" then
                if keyed and jobs[low(k)] then
                    -- ["police"] = {...} inside a map about jobs: the key is the job.
                    add(node, "key", pathOf(base, segs), v, { k }, { key = k, map = value })
                    a = false
                else
                    a, kd = jobKey(k), jobMap(k)
                end
            end
            if fm then a = fm.picker == "job" or (a and fm.picker == nil) end
            visit(node, fields, base, s2, v, a, depth + 1, kd)
        end
    end

    for _, n in ipairs(b.nodes) do
        -- The master lists themselves are Hub.SaveRoles' to write.
        local master = type(n.path) == "string" and n.path:find("^PoggyCoreConfig%.Roles") ~= nil
        if not n.cell and n.kind ~= "readonly" and not master then
            local meta = n.meta or {}
            local key = n.key
            local about = meta.picker == "job" or (meta.picker == nil and jobKey(key))
            if n.kind == "group" then
                -- A map of single values or groups: its keys may be the jobs.
                if jobMap(key) then
                    local siblings = {}
                    for _, c in ipairs(b.nodes) do
                        if c.parent == n.path and c.file == n.file and c.key ~= nil then siblings[c.key] = c.value == nil and true or c.value end
                    end
                    for _, c in ipairs(b.nodes) do
                        if c.parent == n.path and c.file == n.file and type(c.key) == "string" and jobs[low(c.key)] then
                            add(n, "key", n.path, c.value, { c.key }, { key = c.key, map = siblings })
                        end
                    end
                end
            elseif n.value ~= nil then
                -- A cell of a map about jobs (["police"] = "#A0C4FF") is the group's business.
                visit(n, meta.fields, n.path, {}, n.value, about, 0, jobMap(key))
            end
        end
    end
    return out
end

local function lawSet(extra)
    local set = {}
    local function put(list)
        for _, j in ipairs(type(list) == "table" and list or {}) do
            if type(j) == "string" and j ~= "" then set[low(j)] = true end
        end
    end
    local roles = PoggyCoreConfig.Roles or {}
    put(PoggyCoreConfig.LawJobs)
    put(roles.lawmen and roles.lawmen.list)
    put(extra)
    return set
end

--- Can this setting be linked to the lawmen role? A plain list setting with
--- at least two names, every one a police job.
local function linkable(e)
    return e.kind == "list" and e.node.kind == "strings" and e.node.path == e.path and e.node.editable ~= false
        and not e.node.role and #e.value >= 2 and #e.hits == #e.value
end

local function labelFor(e)
    local n = e.node
    local m = n.meta or {}
    local label = m.label or (I.readable and I.readable(tostring(n.key))) or tostring(n.key)
    return tostring(label)
end

--- law.roles. p = { src, jobs? } (jobs: more names to look for, e.g. old ones).
function LawRoles.Read(p, resource)
    if not LawRoles.Allowed(resource, p.src) then return false, nil, "forbidden" end
    local extra = type(p.jobs) == "table" and p.jobs or {}
    local jobs = lawSet(extra)
    local usage = {}
    for i, s in ipairs(Hub.Scripts(true)) do
        if i % 4 == 0 and Util.CanYield() then Wait(0) end
        local okB, b = pcall(Hub.Build, s)
        if okB and b then
            for _, e in ipairs(LawRoles.Find(b, jobs)) do
                if e.kind ~= "preset" then
                    usage[#usage + 1] = {
                        id = s.id, name = b.meta and b.meta.name or nil, running = s.running, file = e.file, path = e.path,
                        label = labelFor(e), kind = e.kind, jobs = e.hits, total = e.kind == "list" and #e.value or 1,
                        role = e.node.role, linkable = linkable(e), editable = e.node.editable ~= false,
                    }
                end
            end
        end
    end
    local roles = {}
    for name in pairs(ROLES) do
        local r = (PoggyCoreConfig.Roles or {})[name]
        roles[name] = { label = r and r.label or LABELS[name], list = I.copy(r and r.list or PoggyCoreConfig[ROLES[name]] or {}) }
    end
    local wait = {}
    for id in pairs(pending) do wait[#wait + 1] = id end
    table.sort(wait)
    return true, { roles = roles, usage = usage, restart = wait }, nil
end

-- ---------------------------------------------------------------------------
-- Saving
-- ---------------------------------------------------------------------------

--- Apply changes to one script, leaving out (and naming) any the hub refuses.
local function applySome(src, who, s, changes, out)
    local lock = Hub.IsLocked(s.id)
    if lock and lock.src ~= tonumber(src) then
        out.skipped[#out.skipped + 1] = { id = s.id, reason = "locked", by = lock.name }
        return
    end
    if s.folder ~= SELF and GetResourceState(s.folder) ~= "started" then
        out.skipped[#out.skipped + 1] = { id = s.id, reason = "stopped" }
        return
    end
    local tries = 0
    while #changes > 0 and tries < 40 do
        tries = tries + 1
        local b = Hub.Build(s)
        local fps = {}
        for _, f in ipairs(b.files) do fps[f.file] = f.fingerprint end
        local res = Hub.Apply(src, s, changes, { fingerprints = fps, who = who, logOp = "role", skipLock = true, groupRows = true })
        if res.ok then
            for _, c in ipairs(changes) do out.rewritten[#out.rewritten + 1] = { id = s.id, path = c.path } end
            if res.value.restart and s.folder ~= SELF then pending[s.id] = true end
            return
        end
        -- One setting the hub may not write (code, read-only): leave that one
        -- out and say so, rather than lose the rest.
        local bad
        if res.err == "invalid" and res.path then
            for i, c in ipairs(changes) do if c.path == res.path then bad = i break end end
        end
        out.skipped[#out.skipped + 1] = { id = s.id, path = bad and res.path or nil, reason = tostring(res.reason or res.message or res.err) }
        if not bad then return end
        table.remove(changes, bad)
    end
end

--- Both sides of the renames, as a list of names.
local function listOf(renames)
    local out = {}
    for old, new in pairs(renames) do out[#out + 1] = old; out[#out + 1] = new end
    return out
end

--- The changes a rename needs in one script. renames = { [lower old] = new }.
local function renameChanges(b, renames, ranks, id, out)
    local jobs = {}
    for old in pairs(renames) do jobs[old] = true end
    for _, r in ipairs(ranks) do jobs[low(r.job)] = true end
    local sets, keys = {}, {}
    for _, e in ipairs(LawRoles.Find(b, jobs, lawSet(listOf(renames)))) do
        if e.kind == "list" then
            local list, seen, changed = {}, {}, false
            for _, v in ipairs(e.value) do
                local new = renames[low(v)] or v
                if new ~= v then changed = true end
                if not seen[new] then seen[new] = true; list[#list + 1] = new end
            end
            if changed then sets[#sets + 1] = { file = e.file, op = "set", path = e.path, value = list } end
        elseif e.kind == "single" then
            local new = renames[low(e.value)]
            if new and new ~= e.value then sets[#sets + 1] = { file = e.file, op = "set", path = e.path, value = new } end
        elseif e.kind == "key" then
            local new = renames[low(e.key)]
            if new and new ~= e.key then
                keys[#keys + 1] = { file = e.file, path = e.path, oldKey = e.key, newKey = new, row = e.value, have = e.map and e.map[new] }
            end
        elseif e.kind == "preset" then
            for _, r in ipairs(ranks) do
                local row = e.value
                if low(row.job) == low(r.job) and low(row.label) == low(r.from)
                    and (row.grade == nil or r.grade == nil or tonumber(row.grade) == tonumber(r.grade)) then
                    if r.to and r.to ~= row.label then
                        sets[#sets + 1] = { file = e.file, op = "set", path = e.path .. ".label", value = r.to }
                    end
                    if row.grade ~= nil and r.newGrade and tonumber(row.grade) ~= tonumber(r.newGrade) then
                        sets[#sets + 1] = { file = e.file, op = "set", path = e.path .. ".grade", value = math.floor(tonumber(r.newGrade)) }
                    end
                    break
                end
            end
        end
    end
    -- Keys last: renaming one changes the paths below it.
    local taken = {}
    for _, k in ipairs(keys) do
        local at = k.file .. "\0" .. k.path .. "\0" .. k.newKey
        local there = taken[at]
        if there == nil then there = k.have end
        if there == nil then
            taken[at] = k.row
            sets[#sets + 1] = { file = k.file, op = "renameKey", path = k.path, oldKey = k.oldKey, newKey = k.newKey }
        elseif I.equal(there, k.row) then
            -- Both spellings said the same: one row is enough.
            sets[#sets + 1] = { file = k.file, op = "remove", path = k.path, index = k.oldKey }
        else
            out.skipped[#out.skipped + 1] = { id = id, path = k.path, reason = ("%s and %s are both there, with different settings"):format(k.oldKey, k.newKey) }
        end
    end
    return sets
end

local function changeList(list, add, remove, renames)
    local out, seen = {}, {}
    local function put(v)
        if not seen[low(v)] then seen[low(v)] = true; out[#out + 1] = v end
    end
    for _, v in ipairs(type(list) == "table" and list or {}) do
        local r = renames[low(v)]
        if r then put(r) elseif not remove[low(v)] then put(v) end
    end
    for _, v in ipairs(add) do put(v) end
    return out
end

local function cleanNames(list)
    local out = {}
    if list == nil then return out end
    if type(list) ~= "table" or #list > 50 then return nil end
    for _, j in ipairs(list) do
        if not validJob(j) then return nil end
        out[#out + 1] = j
    end
    return out
end

--- Publish the law list to every client, so job.isLaw agrees without a restart.
function LawRoles.Publish()
    pcall(function() GlobalState.poggyLawJobs = I and I.copy(PoggyCoreConfig.LawJobs or {}) or PoggyCoreConfig.LawJobs end)
end

local saving = false

--- law.rolesSave. p = { src, role = "lawmen"|"medics", add?, remove?,
--- rename? = { { from, to } }, ranks? = { { job, from, to, grade?, newGrade? } },
--- link? = { { id, file, path } } }
--- -> { rewritten = { { id, path } }, skipped = { { id, path?, reason, by? } }, restart = { ids } }
function LawRoles.Save(p, resource)
    if not LawRoles.Allowed(resource, p.src) then return false, nil, "forbidden" end
    local role = p.role or "lawmen"
    if not ROLES[role] then return false, nil, Err.BAD_ARG end
    local add, removeList = cleanNames(p.add), cleanNames(p.remove)
    if not add or not removeList then return false, nil, Err.BAD_ARG end
    local remove, renames = {}, {}
    for _, j in ipairs(removeList) do remove[low(j)] = true end
    for _, r in ipairs(type(p.rename) == "table" and p.rename or {}) do
        if type(r) ~= "table" or not validJob(r.from) or not validJob(r.to) then return false, nil, Err.BAD_ARG end
        if r.from ~= r.to then renames[low(r.from)] = r.to end
    end
    local ranks = {}
    for _, r in ipairs(type(p.ranks) == "table" and p.ranks or {}) do
        if type(r) ~= "table" or not validJob(r.job) or type(r.from) ~= "string" or r.from == ""
            or (r.to ~= nil and (type(r.to) ~= "string" or r.to == "" or #r.to > 64)) then return false, nil, Err.BAD_ARG end
        ranks[#ranks + 1] = r
    end

    local deadline = GetGameTimer() + 15000
    while saving do
        if not Util.CanYield() or GetGameTimer() > deadline then return false, nil, "busy" end
        Wait(50)
    end
    saving = true
    local out = { rewritten = {}, skipped = {} }
    local okRun, errRun = pcall(function()
        local src = tonumber(p.src)
        local who = I.who(src)
        local flat = ROLES[role]

        -- 1. The role itself, and every list linked to it (Hub.SaveRoles).
        local roles = I.copy(PoggyCoreConfig.Roles or {})
        local r = roles[role]
        if type(r) ~= "table" or type(r.list) ~= "table" then
            r = { label = LABELS[role], kind = "jobs", list = I.copy(PoggyCoreConfig[flat] or {}) }
            roles[role] = r
        end
        local newRole = changeList(r.list, add, remove, renames)
        -- Also when the role already says so: a list linked to it may have been
        -- left behind (its script was stopped, or someone was editing it).
        if #add > 0 or next(remove) or next(renames) then
            r.list = newRole
            local res = Hub.SaveRoles(src, roles, { noRestart = true, only = role })
            if not res.ok then
                out.refused = res.message or res.err
                return
            end
            for _, x in ipairs(res.value.rewritten) do out.rewritten[#out.rewritten + 1] = x end
            for _, x in ipairs(res.value.skipped) do
                out.skipped[#out.skipped + 1] = { id = x.id, reason = x.holder and "locked" or x.reason, by = x.holder and x.holder.name or nil }
            end
            for _, id in ipairs(res.value.restart or {}) do pending[id] = true end
        end

        -- 2. The two flat lists, linked or not: poggy_core's and the law script's.
        if #add > 0 or next(remove) or next(renames) then
            for _, s in ipairs(Hub.Scripts()) do
                if s.folder == SELF or s.folder == resource then
                    local b = Hub.Build(s)
                    for _, n in ipairs(b.nodes) do
                        if n.kind == "strings" and n.key == flat and not n.role then
                            local want = changeList(n.value, add, remove, renames)
                            if not I.equal(want, n.value) then
                                applySome(src, who, s, { { file = n.file, op = "set", path = n.path, value = want } }, out)
                            end
                        end
                    end
                end
            end
        end
        -- The law script reads its own list live (it made this change), so it
        -- is never in the restart list on its own account.
        for _, s in ipairs(Hub.Scripts()) do if s.folder == resource then pending[s.id] = nil end end

        -- 3. The old name anywhere else.
        if next(renames) or #ranks > 0 then
            for i, s in ipairs(Hub.Scripts()) do
                if i % 4 == 0 and Util.CanYield() then Wait(0) end
                local okB, b = pcall(Hub.Build, s)
                local changes = okB and b and renameChanges(b, renames, ranks, s.id, out) or {}
                if #changes > 0 then
                    local was = pending[s.id]
                    applySome(src, who, s, changes, out)
                    if s.folder == resource then pending[s.id] = was end
                end
            end
        end

        -- 4. Lists the admin chose to link.
        if type(p.link) == "table" and #p.link > 0 and #p.link <= 200 then
            local byId = {}
            for _, l in ipairs(p.link) do
                if type(l) == "table" and type(l.id) == "string" and type(l.file) == "string" and type(l.path) == "string" then
                    byId[l.id] = byId[l.id] or {}
                    table.insert(byId[l.id], { file = l.file, op = "linkRole", path = l.path, role = role })
                end
            end
            for id, changes in pairs(byId) do
                local s = Hub.Find(id)
                if s then applySome(src, who, s, changes, out) else out.skipped[#out.skipped + 1] = { id = id, reason = "missing" } end
            end
        end

        -- 5. What runs now: job.isLaw on the server and on every client.
        PoggyCoreConfig[flat] = changeList(PoggyCoreConfig[flat], add, remove, renames)
        LawRoles.Publish()

        -- 6. What scripts keep in the database under a job's name (a bank
        -- account, a storage's job rules): each one moves its own. Sent again
        -- when the same rename is run again, so a handler must bear that.
        for _, r in ipairs(type(p.rename) == "table" and p.rename or {}) do
            if r.from ~= r.to then TriggerEvent("poggy_core:jobRenamed", r.from, r.to) end
        end
    end)
    saving = false
    if not okRun then
        Util.Error("law roles: the save stopped: %s", tostring(errRun))
        return false, nil, Err.FRAMEWORK_ERR
    end
    if out.refused then return false, nil, out.refused end
    out.restart = {}
    for id in pairs(pending) do out.restart[#out.restart + 1] = id end
    table.sort(out.restart)
    return true, out, nil
end

--- law.rolesRestart. p = { src }: the scripts our saves changed, never
--- poggy_core and never the law script that asks.
function LawRoles.Restart(p, resource)
    if not LawRoles.Allowed(resource, p.src) then return false, nil, "forbidden" end
    local done, failed = {}, {}
    local ids = {}
    for id in pairs(pending) do ids[#ids + 1] = id end
    table.sort(ids)
    local who = I.who(tonumber(p.src))
    for _, id in ipairs(ids) do
        local s = Hub.Find(id)
        pending[id] = nil
        if s and s.folder ~= SELF and s.folder ~= resource and GetResourceState(s.folder) == "started" then
            Util.Log("law roles: %s restarted %s", tostring(who.name), id)
            local ok, why = I.restartFolder(s.folder, false)
            if ok then done[#done + 1] = id
            else failed[#failed + 1] = { id = id, reason = tostring(why) }; pending[id] = true end
        end
    end
    return true, { restarted = done, failed = failed }, nil
end

-- A script that starts has read its config: nothing left to do for it.
AddEventHandler("onResourceStart", function(folder)
    if not next(pending) then return end
    local Id = PoggyCore.Identity
    pending[folder] = nil
    local ok, id = pcall(function() return Id and Id.Id and Id.Id(folder) end)
    if ok and id then pending[id] = nil end
end)

LawRoles.Publish()
