--[[===========================================================================
    poggy_crafting · server/still.lua
    ---------------------------------------------------------------------------
    The still (2.2.0). Any copper still in the world is one (the client finds
    them; config/still.lua), and so is every point in Config.Still.Places.

    Each character has their own cellar at each still: a storage container
    named after the still and the character. Ingredients go from the bags into
    the cellar; an order takes its ingredients from the cellar at once and its
    spirit lands there when it is done, with the player there, away or
    offline, and after a restart too. Orders on one still run one after
    another; one waiting its turn has no start time yet.

    Working the run by hand while the screen is open: the fire (held in a band
    by stoking: faster) and the spout (jug or pail: the cut). Each order has
    its own hidden points where the first runnings end and the last runnings
    begin. The screen is told only what the drip looks like, never the part.

    Every change to a cellar runs inside that cellar's lock, so two actions (or
    an action and a delivery) never overlap. Whatever is put into a cellar is
    written down first (`owed`: what, and what the cellar holds once it is in),
    so a crash half way is finished by counting the cellar: an order is never
    lost and never paid out twice.

    Built on the apothecary of poggy_medic; nothing here depends on it.
===========================================================================]]--

PoggyCrafting = PoggyCrafting or {}
local PC = PoggyCrafting
local T  = PC.T

local cfg = Config.Still or { Enabled = false }

local TABLE = '`poggy_crafting_still_orders`'

local sessions = {}   -- src -> { still, charId, sid, rows, job, heat, spout ... }
local working  = {}   -- src -> true while an action runs
local locks    = {}   -- cellar id -> true while something changes it
local settled  = {}   -- order id -> what is still owed, when only the database write failed
local told     = {}   -- order id -> true, so a full cellar is reported once
local labels   = {}   -- item -> label
local ready    = false

local DRIP = { heads = 'thin', hearts = 'clear', tails = 'oily' }

local function log(text, ...)
    print(('[%s] still: ' .. text):format(GetCurrentResourceName(), ...))
end

local function say(src, text, kind)
    if text then TriggerClientEvent('poggy_crafting:still:say', src, text, kind or 'info') end
end

local function num(v, default)
    v = tonumber(v)
    if v == nil or v ~= v then return default end
    return v
end

local function clamp(x, lo, hi)
    if x < lo then return lo end
    if x > hi then return hi end
    return x
end

--- A whole number from the client between 1 and `most`, or nil.
local function whole(n, most)
    if type(n) ~= 'number' or n ~= n or n < 1 then return nil end
    return math.tointeger(math.floor(math.min(n, most)))
end

local function decode(text)
    if type(text) ~= 'string' or text == '' then return nil end
    local ok, value = pcall(json.decode, text)
    return ok and type(value) == 'table' and value or nil
end

--- The item's label, remembered once it is known.
local function labelOf(item)
    if labels[item] then return labels[item] end
    local label = PC.ItemLabel(item)
    if label ~= item then labels[item] = label end   -- the bare name: not in the item database yet
    return label
end

--- 75 -> "1m 15s", in the translation's words.
local function formatTime(seconds)
    seconds = math.max(0, math.floor(seconds + 0.5))
    if seconds < 60 then return T('still_time_s', seconds) end
    if seconds < 3600 then return T('still_time_ms', seconds // 60, seconds % 60) end
    return T('still_time_hm', seconds // 3600, (seconds % 3600) // 60)
end

-- ===========================================================================
--  Where the stills are
-- ===========================================================================

--- x, y, z of a vector3 or an { x, y, z } table, or nil when it is not a sane
--- position (anything from the client is checked here).
local function xyz(v)
    local kind = type(v)
    if kind ~= 'vector3' and kind ~= 'vector4' and kind ~= 'table' then return nil end
    local ok, x, y, z = pcall(function() return v.x, v.y, v.z end)
    if not ok then return nil end
    x, y, z = tonumber(x), tonumber(y), tonumber(z)
    if not x or not y or not z or x ~= x or y ~= y or z ~= z then return nil end
    if math.abs(x) > 20000 or math.abs(y) > 20000 or math.abs(z) > 5000 then return nil end
    return x, y, z
end

local function placeLabel(p)
    return (type(p.label) == 'string' and p.label ~= '') and p.label or T('still_title')
end

--- Is the player standing at this point: within Radius measured flat, and no
--- more than 3 m above or below it?
local function near(src, x, y, z)
    local ped = GetPlayerPed(src)
    if not ped or ped == 0 or not DoesEntityExist(ped) then return false end
    local pos = GetEntityCoords(ped)
    -- Without OneSync the server has no position (0,0,0): the bench skips the
    -- check then too, rather than refuse everyone.
    if pos.x == 0.0 and pos.y == 0.0 and pos.z == 0.0 then return true end
    -- A little slack: the player shuffles, and positions arrive late.
    local reach = num(cfg.Radius, 2.2) + 1.0
    local dx, dy = pos.x - x, pos.y - y
    return dx * dx + dy * dy <= reach * reach and math.abs(pos.z - z) <= 3.0
end

--- The still a client asks to open, checked: { id, label, world, x, y, z }, or
--- nil when there is no such still or the player is not at it.
local function stillFrom(src, ref)
    if type(ref) ~= 'table' then return nil end

    if ref.kind == 'place' then
        local id = (type(ref.id) == 'string' or type(ref.id) == 'number') and tostring(ref.id) or nil
        if not id then return nil end
        for _, p in ipairs(cfg.Places or {}) do
            if p.id ~= nil and tostring(p.id) == id then
                local x, y, z = xyz(p.coords)
                if not x or #id > 40 or not near(src, x, y, z) then return nil end
                return { id = id, label = placeLabel(p), world = false, x = x, y = y, z = z }
            end
        end
        return nil
    end

    if ref.kind == 'world' then
        if not cfg.AnyWorldStill then return nil end
        local x, y, z = xyz(ref.coords)
        if not x or not near(src, x, y, z) then return nil end
        -- A still in the world that stands at one of the places IS that
        -- place, with its cellar, whichever way the player came to it.
        for _, p in ipairs(cfg.Places or {}) do
            local px, py, pz = xyz(p.coords)
            if px and p.id ~= nil and #tostring(p.id) <= 40
                and (px - x) ^ 2 + (py - y) ^ 2 <= 9.0 and math.abs(pz - z) <= 3.0 then
                return { id = tostring(p.id), label = placeLabel(p), world = false, x = px, y = py, z = pz }
            end
        end
        -- Whole metres, so the same still is the same cellar next time.
        local id = ('w:%d:%d'):format(math.floor(x + 0.5), math.floor(y + 0.5))
        return { id = id, label = T('still_world_label'), world = true, x = x, y = y, z = z }
    end

    return nil
end

--- The label of a still by its id, for a cellar registered with nobody there.
local function stillLabel(stillId)
    for _, p in ipairs(cfg.Places or {}) do
        if p.id ~= nil and tostring(p.id) == stillId then return placeLabel(p) end
    end
    return T('still_world_label')
end

-- ===========================================================================
--  One thing at a time per cellar
-- ===========================================================================

--- Run `fn` with the cellar to itself. `try`: give up at once when it is busy.
--- Returns false when it did not run; passes an error on after unlocking.
local function withCellar(sid, try, fn)
    local deadline = GetGameTimer() + 20000
    while locks[sid] do
        if try or GetGameTimer() > deadline then return false end
        Wait(50)
    end
    locks[sid] = true
    local ok, err = pcall(fn)
    locks[sid] = nil
    if not ok then error(err, 0) end
    return true
end

-- ===========================================================================
--  The cellar
-- ===========================================================================

local function cellarId(stillId, charId)
    return ('poggy_crafting_still:%s:%s'):format(stillId, charId)
end

local function registerCellar(sid, label)
    Poggy('storage.register', {
        id = sid,
        opts = {
            label = label,
            slots = math.floor(num(cfg.Slots, 2000)),
            maxWeight = math.floor(num(cfg.MaxWeight, 2500000)),
            shared = true,
            allowWeapons = false,
        },
    })
end

local function cellarItems(sid)
    local ok, items = Poggy('storage.items', { id = sid })
    return (ok and type(items) == 'table') and items or {}
end

--- { [item] = amount } of what is in a cellar.
local function counts(sid)
    local out = {}
    for _, it in ipairs(cellarItems(sid)) do
        if it.name then out[it.name] = (out[it.name] or 0) + (tonumber(it.amount) or 0) end
    end
    return out
end

--- Put an item into a cellar and wait until it is really there. Returns how
--- many went in. Some inventories answer before the row is written, and a
--- second add in that moment makes a second pile that later adds count twice;
--- waiting for the first one, and taking back any surplus, rules that out.
local function put(sid, charId, item, qty)
    local before = counts(sid)[item] or 0
    local ok = Poggy('storage.addItem', { id = sid, item = item, qty = qty, charId = charId })
    if not ok then Wait(1000) end      -- it may have timed out, and still land
    local got = 0
    for i = 1, ok and 30 or 1 do
        got = (counts(sid)[item] or 0) - before
        if got >= qty then break end
        if ok and i < 30 then Wait(100) end
    end
    if got > qty then
        Poggy('storage.removeItem', { id = sid, item = item, qty = got - qty })
        got = qty
    end
    if ok and got < qty then
        log('%s x%d went into cellar %s but has not shown up there yet.', item, qty, sid)
        return qty
    end
    return math.max(0, got)
end

--- Does this framework limit a storage by how many items it holds in all
--- (VORP), rather than by how many piles?
local byTotal
local function limitsTotal()
    if byTotal == nil then
        local ok, fw = Poggy('core.framework', {})
        byTotal = ok and type(fw) == 'table' and fw.id == 'vorp'
    end
    return byTotal
end

--- How much room is used, counted the way the framework counts it.
local function usedIn(items)
    if not limitsTotal() then return #items end
    local n = 0
    for _, it in ipairs(items) do n = n + (tonumber(it.amount) or 0) end
    return n
end

--- Take up to `qty` of an item out of a player's bags. Returns how many came.
--- Stacks of one item can differ (some carry details from another script), and
--- an inventory removes only from the kind it is asked for, so each kind is
--- asked for by its own details. Plain ones go first.
local function takeFromBags(src, item, qty)
    local ok, inv = Poggy('inv.get', { src = src })
    if not ok or type(inv) ~= 'table' then return 0 end
    local stacks = {}
    for i, it in ipairs(inv) do
        local amount = math.floor(tonumber(it.amount) or 0)
        if it.name == item and amount > 0 then
            local meta = type(it.meta) == 'table' and it.meta or {}
            stacks[#stacks + 1] = { left = amount, meta = meta, plain = next(meta) == nil, at = i }
        end
    end
    table.sort(stacks, function(a, b)
        if a.plain ~= b.plain then return a.plain end
        return a.at < b.at
    end)
    local got = 0
    for _, st in ipairs(stacks) do
        while got < qty and st.left > 0 do
            local okN, have = Poggy('inv.count', { src = src, item = item, meta = st.meta })
            local n = math.min(qty - got, st.left, okN and math.floor(tonumber(have) or 0) or 0)
            if n < 1 or not Poggy('inv.remove', { src = src, item = item, qty = n, meta = st.meta }) then break end
            got, st.left = got + n, st.left - n
        end
    end
    return got
end

--- Bags to cellar. Returns how many went in, and why not all: "full" (no room
--- left) or "stuck" (the inventory would not let go of them).
local function stash(src, s, item, qty)
    local want = qty
    if limitsTotal() then
        -- Put in what fits rather than refuse the lot.
        want = math.min(qty, math.floor(num(cfg.Slots, 2000) - usedIn(cellarItems(s.sid))))
        if want < 1 then return 0, 'full' end
    end
    local took = takeFromBags(src, item, want)
    if took < 1 then return 0, 'stuck' end
    local got = put(s.sid, s.charId, item, took)
    if got < took then Poggy('inv.add', { src = src, item = item, qty = took - got }) end
    if got < took or want < qty then return got, 'full' end
    return got, took < want and 'stuck' or nil
end

-- ===========================================================================
--  Recipes
-- ===========================================================================

--- Every recipe made at a still that players may see. A recipe's id is its
--- Text, as everywhere else in the script.
local function stillRecipes()
    local out = {}
    for _, r in ipairs(PC.VisibleRecipes()) do
        if type(r.Text) == 'string' and PC.IsStillRecipe(r) then out[#out + 1] = r end
    end
    return out
end

local function findRecipe(id)
    if type(id) ~= 'string' then return nil end
    for _, r in ipairs(stillRecipes()) do
        if r.Text == id then return r end
    end
    return nil
end

--- The item a still recipe makes, and how many per batch. A still delivers the
--- recipe's first item reward.
local function outputOf(r)
    for _, reward in ipairs(r.Reward or {}) do
        if type(reward.name) == 'string' and reward.name ~= '' then
            return reward.name, math.max(1, math.floor(num(reward.count, 1)))
        end
    end
end

--- A recipe's Items as { item, qty, take, alts }. `take = false` is a tool: it
--- must be in the cellar, once, and is not used up.
local function ingredientsOf(r)
    local out = {}
    for _, it in ipairs(r.Items or {}) do
        if type(it.name) == 'string' and it.name ~= '' then
            local alts
            for _, alt in ipairs(type(it.AltNames) == 'table' and it.AltNames or {}) do
                if type(alt) == 'string' then
                    alts = alts or {}
                    alts[#alts + 1] = alt
                end
            end
            out[#out + 1] = { item = it.name, qty = math.max(1, math.floor(num(it.count, 1))),
                              take = it.take ~= false, alts = alts }
        end
    end
    return out
end

--- One batch's run time in seconds: the recipe's CraftTime (ms), else Seconds.
local function batchSeconds(r)
    local ms = num(r.CraftTime, 0)
    if ms > 0 then return math.max(1, ms / 1000) end
    return math.max(1, num(cfg.Seconds, 60))
end

--- Every item the still has a use for: ingredients, their substitutes and
--- tools, and what it makes. `ingredientsOnly` leaves the products out.
local function stillItems(ingredientsOnly)
    local out = {}
    for _, r in ipairs(stillRecipes()) do
        for _, ing in ipairs(ingredientsOf(r)) do
            out[ing.item] = true
            for _, alt in ipairs(ing.alts or {}) do out[alt] = true end
        end
        if not ingredientsOnly then
            local item = outputOf(r)
            if item then out[item] = true end
        end
    end
    return out
end

local function jobList(list)
    if type(list) ~= 'table' then return '' end
    local names = {}
    for _, name in pairs(list) do
        name = tostring(name)
        names[#names + 1] = name:sub(1, 1):upper() .. name:sub(2)
    end
    table.sort(names)
    return table.concat(names, ', ')
end

--- May a player with this job run this recipe at a still? Returns allowed,
--- stranger (allowed only through the recipe's jobSkillcheck: the band is
--- narrower), and why not, as text. A still ignores the recipe's and the
--- category's Location: the still is the place.
local function jobRule(r, job)
    local cat = PC.FindCategory(r.Category)
    if cat and not PC.Allows(cat.Job, job) then
        local names = jobList(cat.Job)
        return false, false, names ~= '' and T('still_why_job', names) or T('still_not_your_job')
    end
    if PC.Allows(r.Job, job) then return true, false end
    if num(r.jobSkillcheck, 0) > 0 then return true, true end
    local names = jobList(r.Job)
    return false, false, names ~= '' and T('still_why_job', names) or T('still_not_your_job')
end

local function jobOf(src)
    local ok, job = Poggy('job.get', { src = src })
    return ok and type(job) == 'table' and job.name or nil
end

local function choices(ing)
    local out = { ing.item }
    for _, alt in ipairs(ing.alts or {}) do out[#out + 1] = alt end
    return out
end

--- What `times` batches take from a cellar holding `have`: a list of
--- { item, qty }, or nil and what is short as text. A tool must be there once
--- and is not taken.
local function plan(r, have, times)
    local left, taken, at, short = {}, {}, {}, {}
    for item, n in pairs(have) do left[item] = n end

    -- Ingredients with no substitute choose first, so a shared item is never
    -- spent where another would have done.
    local ings, order = ingredientsOf(r), {}
    for _, ing in ipairs(ings) do if not ing.alts then order[#order + 1] = ing end end
    for _, ing in ipairs(ings) do if ing.alts then order[#order + 1] = ing end end

    for _, ing in ipairs(order) do
        local need = ing.take and ing.qty * times or ing.qty
        for _, item in ipairs(choices(ing)) do
            local n = math.min(need, math.floor(left[item] or 0))
            if n > 0 then
                left[item] = left[item] - n
                need = need - n
                if ing.take then
                    if at[item] then
                        taken[at[item]].qty = taken[at[item]].qty + n
                    else
                        taken[#taken + 1] = { item = item, qty = n }
                        at[item] = #taken
                    end
                end
            end
        end
        if need > 0 then short[#short + 1] = T('still_ingredient', math.ceil(need), labelOf(ing.item)) end
    end
    if #short > 0 then return nil, table.concat(short, ', ') end
    return taken
end

-- ===========================================================================
--  Orders in the database
-- ===========================================================================

local function normalise(o)
    o.startAt = tonumber(o.startAt)
    o.readyAt = tonumber(o.readyAt)
    o.seconds = math.max(1, math.floor(tonumber(o.seconds) or 1))
    o.qty = math.max(1, math.floor(tonumber(o.qty) or 1))
    o.good, o.bad = tonumber(o.good) or 0, tonumber(o.bad) or 0
    o.heads, o.tails = tonumber(o.heads) or 0.15, tonumber(o.tails) or 0.85
    if o.owed == '' then o.owed = nil end
    return o
end

local function rowsOf(stillId, charId)
    local rows = MySQL.query.await(
        'SELECT * FROM ' .. TABLE .. ' WHERE `still` = ? AND `charidentifier` = ? ORDER BY `id`',
        { stillId, charId }) or {}
    for _, o in ipairs(rows) do normalise(o) end
    return rows
end

--- How pure an order is so far (0 to 1), or nil when nobody worked it. `good`
--- and `bad` are work not written down yet. Time nobody worked it counts too,
--- so walking off never earns a bonus.
local function purityOf(o, now, good, bad)
    good = o.good + (good or 0)
    bad = o.bad + (bad or 0)
    if (good <= 0 and bad <= 0) or not o.startAt or not o.readyAt then return nil end
    local stop = math.min(now or o.readyAt, o.readyAt)
    local all = math.max(0.1, stop - o.startAt)
    -- Orders are timed in whole seconds and the work in parts of one, so a
    -- small difference is not time away.
    if all - good <= 2 then all = math.max(0.1, good) end
    return clamp((good - bad) / all, 0, 1)
end

--- What an order earns at this purity: the extra items, the most it could give,
--- and the purity the next one needs (nil at the most).
local function bonusOf(o, purity)
    local p = cfg.Purity or {}
    local most = math.max(0, num(p.MostExtra, 0.5))
    local qty = o.qty or 1
    if p.Enabled == false or most <= 0 then return 0, 0, nil end
    local from = clamp(num(p.From, 0.5), 0, 0.99)
    local full = math.max(from + 0.01, math.min(1, num(p.Full, 0.92)))
    local cap = math.max(1, math.floor(qty * most + 0.0001))
    local share = clamp(((purity or 0) - from) / (full - from), 0, 1)
    local extra = math.min(cap, math.floor(qty * most * share + 0.5001))
    -- A very small order has to be run perfectly for its one extra.
    if extra < 1 and share >= 1 then extra = 1 end
    if extra >= cap then return extra, cap, nil end
    return extra, cap, from + (full - from) * math.min(1, (extra + 0.5) / (qty * most))
end

--- Start whatever waits its turn: the oldest waiting order begins when the one
--- before it ended (time away and a restart included), so a whole queue runs
--- through while nobody is there. Changes `rows` in place.
local function startQueued(rows, now)
    local lastEnd, busy = nil, false
    for _, o in ipairs(rows) do
        if not o.owed and o.startAt and o.readyAt then
            if o.readyAt > now then busy = true end
            lastEnd = math.max(lastEnd or 0, o.readyAt)
        end
    end
    for _, o in ipairs(rows) do
        if busy then break end
        if not o.owed and not o.startAt then
            local start = lastEnd and math.min(lastEnd, now) or now
            local finish = start + o.seconds
            MySQL.update.await(
                'UPDATE ' .. TABLE .. ' SET `startAt` = ?, `readyAt` = ? WHERE `id` = ? AND `startAt` IS NULL AND `owed` IS NULL',
                { start, finish, o.id })
            o.startAt, o.readyAt = start, finish
            lastEnd, busy = finish, finish > now
        end
    end
end

--- What is still owed on a row. Normally its list; after a delivery that was
--- cut short, only what the cellar is missing.
local function stillOwed(o, sid, owed)
    if settled[o.id] then return settled[o.id] end
    local items, target = owed.items or {}, owed.target
    if type(target) ~= 'table' then return items end
    -- Counted until two counts agree: one read while the inventory is still
    -- waking up would pay everything out again.
    local have
    for try = 1, 20 do
        local first = counts(sid)
        Wait(250)
        have = counts(sid)
        local same = true
        for item in pairs(target) do
            if (first[item] or 0) ~= (have[item] or 0) then same = false end
        end
        if same then break end
        if try == 20 then error('the cellar keeps changing') end
    end
    local left = {}
    for _, e in ipairs(items) do
        local missing = math.min(e.qty, (tonumber(target[e.item]) or 0) - (have[e.item] or 0))
        if missing > 0 then left[#left + 1] = { item = e.item, qty = missing } end
    end
    return left
end

--- Put what a row owes into its cellar and delete the row. Call it with the
--- cellar locked. True when nothing is owed any more; otherwise the row keeps
--- exactly what did not fit, and is tried again.
local function settle(o, sid)
    local owed = decode(o.owed) or { items = {} }
    local list = stillOwed(o, sid, owed)
    if #list > 0 then
        local have, target = counts(sid), {}
        for _, e in ipairs(list) do target[e.item] = (have[e.item] or 0) + e.qty end
        owed.items, owed.target = list, target
        o.owed = json.encode(owed)
        MySQL.update.await('UPDATE ' .. TABLE .. ' SET `owed` = ? WHERE `id` = ?', { o.owed, o.id })
        for i, e in ipairs(list) do
            e.left = e.qty - put(sid, o.charidentifier, e.item, e.qty)
            -- Remembered as it goes, in case the database is away at the end.
            local rest = {}
            for j, q in ipairs(list) do
                local n = j <= i and q.left or q.qty
                if n > 0 then rest[#rest + 1] = { item = q.item, qty = n } end
            end
            settled[o.id] = rest
        end
        list = settled[o.id]
    end

    if #list == 0 then
        settled[o.id] = list
        MySQL.update.await('DELETE FROM ' .. TABLE .. ' WHERE `id` = ?', { o.id })
        settled[o.id], told[o.id] = nil, nil
        return true
    end
    owed.items, owed.target = list, nil
    o.owed = json.encode(owed)
    MySQL.update.await('UPDATE ' .. TABLE .. ' SET `owed` = ? WHERE `id` = ?', { o.owed, o.id })
    settled[o.id] = nil
    return false
end

--- Finish and deliver what is due on one still for one character, and start
--- what waits. Call it with the cellar locked. Returns the messages for the
--- player, as { text, kind }.
local function deliverIn(stillId, charId)
    local sid = cellarId(stillId, charId)
    local place = stillLabel(stillId)
    registerCellar(sid, place)
    local rows = rowsOf(stillId, charId)
    local now = os.time()
    local said = {}

    -- What waits starts first, timed from the end of the one before, so it
    -- keeps its place even when the one before cannot be delivered yet.
    startQueued(rows, now)

    for _, o in ipairs(rows) do
        if not o.owed and o.startAt and o.readyAt and o.readyAt <= now then
            -- Finished: from here on the row says what it gives, extra included.
            local extra = bonusOf(o, purityOf(o))
            o.owed = json.encode({ items = { { item = o.item, qty = o.qty + extra } }, extra = extra })
            MySQL.update.await('UPDATE ' .. TABLE .. ' SET `owed` = ? WHERE `id` = ? AND `owed` IS NULL', { o.owed, o.id })
        end
    end

    for _, o in ipairs(rows) do
        if o.owed then
            local owed = decode(o.owed) or {}
            if settle(o, sid) then
                local extra = math.floor(num(owed.extra, 0))
                if owed.refund then
                    said[#said + 1] = { T('still_cancelled'), 'success' }
                elseif extra > 0 then
                    said[#said + 1] = { T('still_order_ready_extra', o.qty + extra, labelOf(o.item), place, extra), 'success' }
                else
                    said[#said + 1] = { T('still_order_ready', o.qty, labelOf(o.item), place), 'success' }
                end
            elseif not told[o.id] then
                told[o.id] = true
                log('order %s (%s) does not fit in cellar %s; trying again until there is room.', tostring(o.id), o.item, sid)
                said[#said + 1] = { T('still_ready_no_room'), 'warning' }
            end
        end
    end
    return said
end

-- ===========================================================================
--  The work: the fire and the cut
-- ===========================================================================

--- The order running now on this session's still, or nil.
local function runningOf(s)
    local now = os.time()
    for _, o in ipairs(s.rows) do
        if not o.owed and o.startAt and o.startAt <= now and o.readyAt > now then return o end
    end
end

--- How far the run is (0 to 1), counting work not written down yet.
local function progressOf(s, o)
    local left = (o.readyAt - os.time()) - (s.workId == o.id and s.ahead or 0)
    return clamp(1 - left / o.seconds, 0, 1)
end

local function stageOf(o, progress)
    if progress < o.heads then return 'heads' end
    if progress >= o.tails then return 'tails' end
    return 'hearts'
end

--- The fire's numbers, kept sensible whatever the config says. `done` is how
--- far into the hard part the run is (0 to 1): the further, the harder.
--- `stranger`: the band is narrower at each end.
local function fireOf(done, stranger)
    local w = cfg.Work or {}
    local f = w.Fire or {}
    local function between(a, b) return a + ((tonumber(b) or a) - a) * done end
    local lo = num(f.Low, 0.45)
    local hi = between(num(f.High, 0.78), f.HighEnd)
    if stranger then
        local narrower = clamp(num(w.Stranger, 0.06), 0, 0.3)
        lo, hi = lo + narrower, hi - narrower
    end
    lo = clamp(lo, 0.01, 0.95)
    return {
        step = clamp(num(f.Step, 0.05), 0.005, 1),
        cool = math.max(0.001, between(math.max(0.001, num(f.Cool, 0.04)), f.CoolEnd)),
        lo = lo,
        hi = math.max(lo + 0.05, math.min(1, hi)),
        max = math.max(1, num(w.MaxSpeed, 1.75)),
        knock = clamp(num(f.Knock, 0), 0, 1) * between(0.6, 1),
        every = math.max(1, num(f.KnockEvery, 7)) * between(1, 0.6),
    }
end

--- When the fire is next knocked by the wind, and how far (either way).
local function nextKnock(s, m, from, soon)
    if m.knock <= 0 then s.knock = nil return end
    local by = m.knock * (0.75 + math.random() * 0.25)
    if math.random() < 0.5 then by = -by end
    local wait = m.every * (soon and 0.25 + math.random() * 0.25 or 0.7 + math.random() * 0.6)
    s.knocks = (s.knocks or 0) + 1
    s.knock = { id = s.knocks, at = from + math.floor(wait * 1000), by = by }
end

--- Bring the fire up to this moment, counting the good seconds (fire in the
--- band and the spout right), the penalty seconds (scorching, or first or last
--- runnings in the jug) and how far ahead good fire put the run. Returns the
--- running order, the fire's numbers, the part of the run and how far it is.
local function advance(s)
    local now = GetGameTimer()
    local o = runningOf(s)
    if not o or (cfg.Work or {}).Enabled == false then
        -- An idle still keeps its fire for nobody.
        s.heat, s.workId, s.knock = 0, nil, nil
        return nil
    end
    local unix = os.time()

    if s.workId ~= o.id then
        local recipe = findRecipe(o.recipe)
        s.workId = o.id
        s.stranger = recipe and select(2, jobRule(recipe, s.job)) or false
        s.good, s.bad, s.ahead, s.heatAt = 0, 0, 0, now
        -- Every run starts with the spout over the pail.
        s.spout = 'pail'
        local m = fireOf(clamp((progressOf(s, o) - 0.25) / 0.75, 0, 1), s.stranger)
        s.heat = m.lo
        -- The wait on the mark is for a new run, not for coming back to one.
        local grace = unix - o.startAt <= 3 and math.max(0, num((cfg.Work or {}).Grace, 2.5)) or 0
        s.holdTo = now + math.floor(grace * 1000)
        nextKnock(s, m, s.holdTo, true)
    end

    local progress = progressOf(s, o)
    -- The first quarter is easy; from there it grows harder to the end.
    local m = fireOf(clamp((progress - 0.25) / 0.75, 0, 1), s.stranger)
    local stage = stageOf(o, progress)
    local right = (stage == 'hearts') == (s.spout == 'jug')
    local wrongJug = stage ~= 'hearts' and s.spout == 'jug'
    local p = cfg.Purity or {}
    local scorch, badCut = math.max(0, num(p.Scorch, 0.25)), math.max(0, num(p.BadCut, 0.5))

    local at = s.heatAt
    while at < now do
        local held, to = at < s.holdTo, now
        if held then to = math.min(to, s.holdTo) end
        if s.knock and s.knock.at > at then to = math.min(to, s.knock.at) end
        local dt = (to - at) / 1000
        local fine, over = 0, 0
        if held then
            fine = dt
        else
            -- It falls in a straight line: the seconds until it passes a mark.
            local from = s.heat
            local function above(mark)
                return from > mark and math.min(dt, (from - mark) / m.cool) or 0
            end
            over = above(m.hi)
            fine = math.max(0, above(m.lo) - over)
            s.heat = math.max(0, from - m.cool * dt)
        end
        s.ahead = s.ahead + fine * (m.max - 1)
        if right then s.good = s.good + fine end
        s.bad = s.bad + over * scorch + (wrongJug and dt or 0) * badCut
        at = to
        if s.knock and at >= s.knock.at then
            -- A cold firebox has nothing for the wind to fan or blow down.
            if s.heat > 0 then s.heat = clamp(s.heat + s.knock.by, 0, 1) end
            nextKnock(s, m, at)
        end
    end
    s.heatAt = now
    return o, m, stage, progress
end

--- What the screen is told about the run, or nil when nothing runs. Never the
--- part of the run or where the parts change: only the drip.
local function workOf(s)
    local o, m, stage, progress = advance(s)
    if not o then return nil end
    local state = 'cold'
    if s.heat > m.hi then state = 'over' elseif s.heat >= m.lo then state = 'good' end
    local now = GetGameTimer()
    return {
        heat = s.heat, lo = m.lo, hi = m.hi, cool = m.cool, step = m.step, max = m.max,
        speed = state == 'good' and m.max or 1, state = state,
        spout = s.spout or 'pail',
        drip = DRIP[stage] or 'none',
        -- The thermometer creeps up through the run.
        temp = clamp(0.12 + 0.83 * progress, 0, 1),
        progress = progress,
        stranger = s.stranger and true or false,
        -- Milliseconds it still waits on the mark, the last stoke counted, and
        -- the next gust, told ahead of time.
        hold = math.max(0, s.holdTo - now), ack = s.ack or 0,
        knock = s.knock and { id = s.knock.id, ms = s.knock.at - now, by = s.knock.by } or nil,
    }
end

--- Write the work down, and bring the running order forward by what good fire
--- earned. Call it with the cellar locked.
local function bank(s)
    local o = advance(s)
    if not o or (s.good <= 0 and s.bad <= 0 and s.ahead < 1) then return end
    local good, bad, ahead, now = s.good, s.bad, math.floor(s.ahead), os.time()
    local n = math.max(0, math.min(ahead, o.readyAt - now))
    MySQL.update.await(
        'UPDATE ' .. TABLE .. ' SET `good` = `good` + ?, `bad` = `bad` + ?, `readyAt` = `readyAt` - ? WHERE `id` = ? AND `owed` IS NULL',
        { good, bad, n, o.id })
    o.good, o.bad, o.readyAt = o.good + good, o.bad + bad, o.readyAt - n
    -- Presses may have come in while the database answered: keep those.
    s.good, s.bad, s.ahead = s.good - good, s.bad - bad, s.ahead - ahead
end

-- ===========================================================================
--  The screen
-- ===========================================================================

local function refresh(s)
    s.rows = rowsOf(s.still.id, s.charId)
end

local function orderList(s)
    local list, now = {}, os.time()
    for _, o in ipairs(s.rows) do
        local owed = o.owed and decode(o.owed) or nil
        -- A cancelled order on its way back is not an order any more.
        if not (owed and owed.refund) then list[#list + 1] = { o = o, owed = owed } end
    end
    -- Running (and finished) first, by start; then the waiting ones, in turn.
    table.sort(list, function(a, b)
        local sa, sb = a.o.startAt or math.huge, b.o.startAt or math.huge
        if sa ~= sb then return sa < sb end
        return a.o.id < b.o.id
    end)
    local out = {}
    for _, e in ipairs(list) do
        local o = e.o
        local mine = s.workId == o.id
        local purity = purityOf(o, now, mine and s.good or 0, mine and s.bad or 0)
        local extra, most, nextAt = bonusOf(o, purity)
        if e.owed and e.owed.extra then extra = math.floor(num(e.owed.extra, extra)) end
        out[#out + 1] = {
            id = o.id, recipe = o.recipe, label = labelOf(o.item), item = o.item, qty = o.qty,
            seconds = o.seconds, startAt = o.startAt, readyAt = o.readyAt,
            purity = purity, extra = extra, most = most, nextAt = nextAt,
            -- Finished, and waiting for room in the cellar.
            full = e.owed ~= nil or nil,
        }
    end
    return out
end

--- One entry per item. `only`: a set of the items to keep (nil keeps all).
local function entries(items, only)
    local out, byItem = {}, {}
    for _, it in ipairs(items) do
        local name, qty = it.name, tonumber(it.amount) or 0
        if type(name) == 'string' and qty > 0 and (not only or only[name]) then
            if byItem[name] then
                byItem[name].qty = byItem[name].qty + qty
            else
                byItem[name] = { item = name, label = labelOf(name), qty = qty }
                out[#out + 1] = byItem[name]
            end
        end
    end
    table.sort(out, function(a, b) return a.label < b.label end)
    return out
end

local function recipeList(s, have)
    local out = {}
    for _, r in ipairs(stillRecipes()) do
        local item, per = outputOf(r)
        local allowed, stranger, why = jobRule(r, s.job)
        local ings = {}
        for _, ing in ipairs(ingredientsOf(r)) do
            local alts, total = nil, 0
            for _, name in ipairs(choices(ing)) do total = total + (have[name] or 0) end
            for _, alt in ipairs(ing.alts or {}) do
                alts = alts or {}
                alts[#alts + 1] = { item = alt, label = labelOf(alt) }
            end
            ings[#ings + 1] = { item = ing.item, label = labelOf(ing.item), qty = ing.qty, have = total,
                                tool = not ing.take or nil, alts = alts }
        end
        out[#out + 1] = {
            id = r.Text, label = r.Text, item = item, itemLabel = labelOf(item), qty = per,
            desc = r.SubText or r.Desc,
            seconds = math.floor(batchSeconds(r) + 0.5),
            allowed = allowed, why = why, stranger = stranger,
            ingredients = ings,
        }
    end
    return out
end

--- Everything the screen shows, from the server's side. Call it with the
--- cellar locked.
local function viewFor(src, s)
    refresh(s)
    local okInv, inv = Poggy('inv.get', { src = src })
    local held = cellarItems(s.sid)
    local have = {}
    for _, it in ipairs(held) do
        if it.name then have[it.name] = (have[it.name] or 0) + (tonumber(it.amount) or 0) end
    end
    return {
        still = { id = s.still.id, label = s.still.label, world = s.still.world },
        now = os.time(),
        maxOrders = math.floor(num(cfg.MaxOrders, 3)),
        slots = { used = usedIn(held), max = math.floor(num(cfg.Slots, 2000)) },
        cellar = entries(held),
        bags = entries(okInv and type(inv) == 'table' and inv or {}, stillItems(false)),
        recipes = recipeList(s, have),
        orders = orderList(s),
        work = workOf(s),
    }
end

--- Send the screen a fresh view, then a message if there is one.
local function push(src, text, kind)
    local s = sessions[src]
    if s then
        local view = viewFor(src, s)
        if sessions[src] == s then TriggerClientEvent('poggy_crafting:still:view', src, view) end
    end
    -- They walked off while it was being done: they still hear the result.
    if text and GetPlayerName(src) then say(src, text, kind) end
end

local strings
--- Every still_ line of translations.lua, for the screen.
local function stillStrings()
    if not strings then
        strings = {}
        for key, text in pairs(PC.Locale or {}) do
            if type(key) == 'string' and key:sub(1, 6) == 'still_' then strings[key] = text end
        end
    end
    return strings
end

local imageBase
local function imageBaseOf()
    if imageBase == nil then
        local ok, base = Poggy('inv.imageBase', {})
        imageBase = ok and type(base) == 'string' and base or ''
    end
    return imageBase
end

local function soundOf()
    local sound = cfg.Sound or {}
    return { enabled = sound.Enabled ~= false, volume = clamp(num(sound.Volume, 0.6), 0, 1) }
end

local function endSession(src, message)
    sessions[src] = nil
    TriggerClientEvent('poggy_crafting:still:close', src)
    if message then say(src, message, 'warning') end
end

--- The session, if this is still the same character, at the still, with the
--- stills on. Ends it otherwise.
local function current(src)
    local s = sessions[src]
    if not s then return nil end
    if not cfg.Enabled then endSession(src, T('still_disabled')) return nil end
    if not near(src, s.still.x, s.still.y, s.still.z) then endSession(src, T('still_too_far')) return nil end
    local okId, charId = Poggy('char.id', { src = src })
    if not okId or tostring(charId) ~= s.charId then endSession(src) return nil end
    return s
end

--- The online player with this character: the one at a still first, then
--- everyone. nil when they are offline.
local function playerOf(charId)
    for src, s in pairs(sessions) do
        if s.charId == charId then return src end
    end
    local ok, list = Poggy('players.list', {})
    if not ok or type(list) ~= 'table' then return nil end
    for _, src in ipairs(list) do
        local okId, id = Poggy('char.id', { src = src })
        if okId and tostring(id) == charId then return tonumber(src) end
    end
    return nil
end

--- Tell the character what a delivery did: on the still's screen when it is
--- open at that still, otherwise as a message.
local function announce(stillId, charId, said)
    if not said or #said == 0 then return end
    local src = playerOf(charId)
    if not src then return end
    local s = sessions[src]
    if s and s.still.id == stillId and s.charId == charId then
        local fine, err = pcall(withCellar, s.sid, false, function()
            if sessions[src] == s then push(src) end
        end)
        if not fine then log('the screen of player %d did not refresh: %s', src, tostring(err)) end
    end
    for _, e in ipairs(said) do say(src, e[1], e[2]) end
end

--- Run one action for a player: never two at once, and with the cellar to
--- itself.
local function act(src, fn)
    if working[src] then return say(src, T('still_busy'), 'warning') end
    working[src] = true
    local s = current(src)
    if not s then working[src] = nil return end
    s.job = jobOf(src)
    local ok, ran = pcall(withCellar, s.sid, false, function()
        -- The wait for the cellar may have taken a moment.
        if sessions[src] == s and current(src) then fn(s) end
    end)
    working[src] = nil
    if not ok then log('an action failed for player %d: %s', src, tostring(ran)) end
    if not ok or not ran then say(src, T('still_failed'), 'error') end
end

-- ===========================================================================
--  Delivery, for everyone, every few seconds
-- ===========================================================================

local function deliveryLoop()
    while true do
        local ok, due = pcall(MySQL.query.await,
            'SELECT `still`, `charidentifier` FROM ' .. TABLE .. ' GROUP BY `still`, `charidentifier` ' ..
            'HAVING SUM(`owed` IS NOT NULL) > 0 OR SUM(`readyAt` <= ?) > 0 OR SUM(`startAt` IS NOT NULL) = 0 LIMIT 200',
            { os.time() })
        for _, row in ipairs(ok and type(due) == 'table' and due or {}) do
            local stillId, charId = tostring(row.still), tostring(row.charidentifier)
            local said
            local fine, err = pcall(withCellar, cellarId(stillId, charId), true, function()
                said = deliverIn(stillId, charId)
            end)
            if not fine then log('a delivery to %s failed: %s', cellarId(stillId, charId), tostring(err)) end
            if said then
                local okTell, errTell = pcall(announce, stillId, charId, said)
                if not okTell then log('could not tell character %s: %s', charId, tostring(errTell)) end
            end
        end
        Wait(5000)
    end
end

-- ===========================================================================
--  Every second, for each player at a still
-- ===========================================================================

local function tick(src, s)
    if working[src] or not current(src) then return end
    local now = os.time()
    local running = runningOf(s) ~= nil
    local due = false
    for _, o in ipairs(s.rows) do
        if o.owed then
            if not told[o.id] then due = true end
        elseif o.startAt then
            if o.readyAt <= now then due = true end
        elseif not running then
            due = true
        end
    end

    local said
    withCellar(s.sid, true, function()
        if sessions[src] ~= s then return end
        bank(s)
        if due then said = deliverIn(s.still.id, s.charId) end
    end)
    if sessions[src] ~= s then return end

    if said then
        -- The cellar changed: the whole screen, then what happened.
        withCellar(s.sid, true, function()
            if sessions[src] == s then push(src) end
        end)
        for _, e in ipairs(said) do say(src, e[1], e[2]) end
    end
    if sessions[src] == s then
        TriggerClientEvent('poggy_crafting:still:work', src, workOf(s), orderList(s))
    end
end

local function workLoop()
    while true do
        Wait(1000)
        local open = {}
        for src, s in pairs(sessions) do open[#open + 1] = { src, s } end
        for _, e in ipairs(open) do
            local src, s = e[1], e[2]
            if sessions[src] == s and not s.ticking then
                -- Its own thread: one player's slow delivery never holds up
                -- another's fire.
                s.ticking = true
                CreateThread(function()
                    local ok, err = pcall(tick, src, s)
                    s.ticking = nil
                    if not ok then log('the still of player %d: %s', src, tostring(err)) end
                end)
            end
        end
    end
end

-- ===========================================================================
--  What the screen asks for
-- ===========================================================================

RegisterNetEvent('poggy_crafting:still:open', function(ref)
    local src = source
    if not ready or working[src] then return end
    if not cfg.Enabled then return say(src, T('still_disabled'), 'error') end
    local still = stillFrom(src, ref)
    if not still then return say(src, T('still_not_near'), 'warning') end
    local okId, charId = Poggy('char.id', { src = src })
    if not okId or charId == nil then return end

    charId = tostring(charId)
    local sid = cellarId(still.id, charId)
    local s = { still = still, charId = charId, sid = sid, rows = {}, heat = 0, spout = 'pail', ack = 0 }
    working[src] = true
    s.job = jobOf(src)
    local said
    local ok, ran = pcall(withCellar, sid, false, function()
        sessions[src] = nil
        -- Whatever a crash or a restart left half done is finished before the
        -- player sees the cellar.
        said = deliverIn(still.id, charId)
        local view = viewFor(src, s)
        if not GetPlayerName(src) then return end
        sessions[src] = s
        TriggerClientEvent('poggy_crafting:still:opened', src, view, stillStrings(), imageBaseOf(), soundOf())
    end)
    working[src] = nil
    if not ok then log('the still did not open for player %d: %s', src, tostring(ran)) end
    if not ok or not ran then return say(src, T('still_failed'), 'error') end
    for _, e in ipairs(said or {}) do say(src, e[1], e[2]) end
end)

RegisterNetEvent('poggy_crafting:still:close', function()
    sessions[source] = nil
end)

RegisterNetEvent('poggy_crafting:still:order', function(recipeId, times)
    local src = source
    act(src, function(s)
        local recipe = findRecipe(recipeId)
        if not recipe then return push(src, T('still_unknown_recipe'), 'error') end
        times = whole(times, math.max(1, math.floor(num(cfg.MaxBatches, 50))))
        if not times then return push(src) end
        local allowed, _, why = jobRule(recipe, s.job)
        if not allowed then return push(src, why or T('still_not_your_job'), 'error') end
        local item, per = outputOf(recipe)
        if not item then return push(src, T('still_unknown_recipe'), 'error') end

        refresh(s)
        local open = 0
        for _, o in ipairs(s.rows) do
            local owed = o.owed and decode(o.owed)
            if not (owed and owed.refund) then open = open + 1 end
        end
        if open >= math.floor(num(cfg.MaxOrders, 3)) then return push(src, T('still_too_many', open), 'error') end

        local have = counts(s.sid)
        local taken, short = plan(recipe, have, times)
        if not taken then return push(src, T('still_missing', short), 'error') end

        -- The row first, owing the ingredients back; then the ingredients are
        -- taken; then the row becomes an order. Cut short anywhere, the player
        -- has either the order or every ingredient.
        local target = {}
        for _, e in ipairs(taken) do target[e.item] = have[e.item] end
        local paid = json.encode(taken)
        local work = cfg.Work or {}
        local function between(range, a, b)
            range = type(range) == 'table' and range or {}
            local lo, hi = clamp(num(range[1], a), 0.01, 0.99), clamp(num(range[2], b), 0.01, 0.99)
            if hi < lo then lo, hi = hi, lo end
            return lo + (hi - lo) * math.random()
        end
        local heads = between(work.Heads, 0.10, 0.18)
        local tails = math.max(heads + 0.05, between(work.Tails, 0.80, 0.90))
        local made = per * times
        local seconds = math.max(1, math.floor(batchSeconds(recipe) * times + 0.5))
        local id = MySQL.insert.await(
            'INSERT INTO ' .. TABLE .. ' (`still`, `charidentifier`, `recipe`, `item`, `qty`, `seconds`, `taken`, `owed`, `heads`, `tails`) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)',
            { s.still.id, s.charId, recipe.Text, item, made, seconds, paid,
              json.encode({ refund = true, items = taken, target = target }), heads, tails })
        if not id or id == 0 then return push(src, T('still_failed'), 'error') end

        for _, e in ipairs(taken) do
            if not Poggy('storage.removeItem', { id = s.sid, item = e.item, qty = e.qty }) then
                Wait(1000)
                local row = MySQL.single.await('SELECT * FROM ' .. TABLE .. ' WHERE `id` = ?', { id })
                if row then settle(normalise(row), s.sid) end
                return push(src, T('still_failed'), 'error')
            end
        end

        MySQL.update.await('UPDATE ' .. TABLE .. ' SET `owed` = NULL WHERE `id` = ?', { id })
        local rows = rowsOf(s.still.id, s.charId)
        local now = os.time()
        startQueued(rows, now)

        -- When it will be ready: its own end, or the end of the ones before it
        -- plus everything waiting up to it.
        local eta, last, started = seconds, now, false
        for _, o in ipairs(rows) do
            if not o.owed and o.startAt then last = math.max(last, o.readyAt) end
            if o.id == id and o.startAt then eta, started = o.readyAt - now, true end
        end
        if not started then
            local wait = last - now
            for _, o in ipairs(rows) do
                if not o.owed and not o.startAt then
                    wait = wait + o.seconds
                    if o.id == id then break end
                end
            end
            eta = wait
        end
        push(src, T('still_order_placed', made, labelOf(item), formatTime(eta)), 'success')
    end)
end)

RegisterNetEvent('poggy_crafting:still:cancel', function(id)
    local src = source
    act(src, function(s)
        id = whole(id, 2 ^ 52)
        if not id then return push(src) end
        local o = MySQL.single.await(
            'SELECT * FROM ' .. TABLE .. ' WHERE `id` = ? AND `still` = ? AND `charidentifier` = ?',
            { id, s.still.id, s.charId })
        if not o then return push(src) end
        normalise(o)
        if o.owed then return push(src) end
        if o.startAt then return push(src, T('still_cancel_late'), 'warning') end

        local taken = decode(o.taken) or {}
        o.owed = json.encode({ refund = true, items = taken })
        -- Only while it still waits: a run that began in the meantime stays.
        local changed = MySQL.update.await(
            'UPDATE ' .. TABLE .. ' SET `owed` = ? WHERE `id` = ? AND `startAt` IS NULL AND `owed` IS NULL', { o.owed, id })
        if tonumber(changed) == 0 then return push(src, T('still_cancel_late'), 'warning') end
        if settle(o, s.sid) then return push(src, T('still_cancelled'), 'success') end
        told[o.id] = true
        push(src, T('still_cellar_full'), 'warning')
    end)
end)

RegisterNetEvent('poggy_crafting:still:move', function(from, item, qty)
    local src = source
    act(src, function(s)
        qty = whole(qty, 100000)
        if not qty or type(item) ~= 'string' or #item > 100 then return push(src) end

        if from == 'bags' then
            if not stillItems(false)[item] then return push(src, T('still_not_for_still'), 'error') end
            local okN, have = Poggy('inv.count', { src = src, item = item })
            qty = math.min(qty, okN and math.floor(tonumber(have) or 0) or 0)
            if qty < 1 then return push(src, T('still_not_in_bags'), 'error') end
            local got, why = stash(src, s, item, qty)
            if got < 1 then
                if why == 'full' then return push(src, T('still_cellar_full'), 'error') end
                return push(src, T('still_stuck', labelOf(item)), 'error')
            end
            return push(src, T('still_stored', got, labelOf(item)), 'success')

        elseif from == 'cellar' then
            qty = math.min(qty, math.floor(counts(s.sid)[item] or 0))
            if qty < 1 then return push(src, T('still_not_in_cellar'), 'error') end
            local okC, room = Poggy('inv.maxCarry', { src = src, item = item, cap = qty })
            if okC and tonumber(room) then qty = math.min(qty, math.floor(tonumber(room))) end
            if qty < 1 then return push(src, T('still_bags_full'), 'error') end
            if not Poggy('storage.removeItem', { id = s.sid, item = item, qty = qty }) then
                return push(src, T('still_not_in_cellar'), 'error')
            end
            if not Poggy('inv.add', { src = src, item = item, qty = qty }) then
                put(s.sid, s.charId, item, qty)
                return push(src, T('still_bags_full'), 'error')
            end
            return push(src, T('still_taken', qty, labelOf(item)), 'success')
        end
        push(src)
    end)
end)

--- Every ingredient (and tool) the still's recipes use, from the bags into the
--- cellar. One thing that will not go in never stops the rest.
RegisterNetEvent('poggy_crafting:still:stock', function()
    local src = source
    act(src, function(s)
        local okInv, inv = Poggy('inv.get', { src = src })
        local total, full, stuck = 0, false, {}
        local list = entries(okInv and type(inv) == 'table' and inv or {}, stillItems(true))
        if #list == 0 then return push(src, T('still_nothing_to_stock'), 'warning') end
        for _, e in ipairs(list) do
            local got, why = stash(src, s, e.item, math.floor(e.qty))
            total = total + got
            if why == 'full' then full = true break end
            if why == 'stuck' then stuck[#stuck + 1] = e.label end
        end
        if #stuck > 0 then
            local names = table.concat(stuck, ', ')
            if total > 0 then return push(src, T('still_stocked_but', total, names), 'warning') end
            return push(src, T('still_stuck', names), 'error')
        end
        if full then
            if total > 0 then return push(src, T('still_stocked_full', total), 'warning') end
            return push(src, T('still_cellar_full'), 'error')
        end
        push(src, T('still_stocked', total), 'success')
    end)
end)

--- Presses are paid for out of a small purse that fills at the allowed pace:
--- a burst, or presses the network delivered together, all count, and a
--- machine pressing without end does not.
local function spend(s)
    local now = GetGameTimer()
    local every = math.max(20, num((cfg.Work or {}).PressMs, 80))
    s.purse = math.min(5, (s.purse or 5) + (now - (s.pressAt or now)) / every)
    s.pressAt = now
    if s.purse < 1 then return false end
    s.purse = s.purse - 1
    return true
end

-- One stoke of the fire. `dir` is +1; `n` (optional) is the page's own count
-- of its presses, echoed back as `ack`.
RegisterNetEvent('poggy_crafting:still:press', function(dir, n)
    local src = source
    local s = sessions[src]
    if not s or dir ~= 1 or not spend(s) then return end
    if not current(src) then return end
    local o, m = advance(s)
    if not o then return end
    s.holdTo = math.min(s.holdTo, GetGameTimer())
    s.heat = clamp(s.heat + m.step, 0, 1)
    s.ack = whole(n, 2 ^ 31) or ((s.ack or 0) + 1)
    TriggerClientEvent('poggy_crafting:still:work', src, workOf(s))
end)

-- Swing the spout to the jug (keep) or the pail (throw away).
RegisterNetEvent('poggy_crafting:still:spout', function(to)
    local src = source
    local s = sessions[src]
    if not s or (to ~= 'jug' and to ~= 'pail') then return end
    local now = GetGameTimer()
    if s.spoutAt and now - s.spoutAt < 120 then return end
    s.spoutAt = now
    if not current(src) then return end
    -- The time until now was under the old spout.
    advance(s)
    s.spout = to
    TriggerClientEvent('poggy_crafting:still:work', src, workOf(s))
end)

AddEventHandler('playerDropped', function()
    sessions[source] = nil
    working[source] = nil
end)

-- ===========================================================================
--  Start-up
-- ===========================================================================

CreateThread(function()
    -- server/main.lua registers with poggy_core and runs sql/install.sql;
    -- this waits for the same moment before its first query.
    if not PoggyReady() then return end

    local seen = {}
    for i, p in ipairs(cfg.Places or {}) do
        local id = p.id ~= nil and tostring(p.id) or nil
        if not id or id == '' then
            log('Config.Still.Places[%d] has no id; it is left out.', i)
        elseif #id > 40 then
            log('Config.Still.Places id %q is longer than 40 letters; it is left out.', id)
        elseif not xyz(p.coords) then
            log('Config.Still.Places id %q has no usable coords; it is left out.', id)
        elseif seen[id] then
            log('Config.Still.Places id %q is used twice; both share one cellar.', id)
        end
        if id then seen[id] = true end
    end

    ready = true
    CreateThread(workLoop)
    -- Orders that finished while the server was down are delivered on the
    -- first pass, by their times.
    deliveryLoop()
end)
