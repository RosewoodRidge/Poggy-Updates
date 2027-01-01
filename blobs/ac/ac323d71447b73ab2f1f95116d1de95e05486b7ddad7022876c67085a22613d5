-- ============================================================================
--  Poggy Police & Witnesses: the API for your own scripts.
--  This file stays readable in the escrowed release: it is the documentation.
--  The one piece of code in it is the client-side ReportLocal at the bottom.
-- ============================================================================
--
--  THE IDEA
--  A crime is an EVENT with a fixed id ("shooting", "bank_vault_breach", ...)
--  made in the designer (/witnessdesigner). Your script says "this event just
--  happened"; poggy_police decides whether anyone saw it, lets the suspect
--  chase, bribe, scare or silence the witnesses, and tells the law.
--
--  ---------------------------------------------------------------------------
--  SERVER EXPORTS
--  ---------------------------------------------------------------------------
--
--  exports.poggy_police:Report(eventId, ctx) -> ok, incident | false, reason
--      The main way in. Only server code can call it.
--      ctx = {
--          suspect = src,                    -- player server id (optional when coords are given)
--          coords  = vector3(x, y, z),       -- where; default: the suspect's position
--          extra   = { bank = "Valentine" }, -- values for {extra.bank} in the event's texts
--          witness = "auto" | "force" | "none",  -- auto: the event decides; force: someone always
--                                                -- saw it; none: straight to the law
--      }
--      reason: "unknown_event" | "disabled" | "not_allowed" | "cooldown" | "no_suspect"
--              | "no_position" | "jailed" | "exempt" | "town" | "hours" | "too_few_law"
--              | "busy" (already open) | "witnesses_off" | "witnesses_1x_running"
--      incident = { id, eventId, suspect, coords, town, source, state, ... }
--      Example (in your bank script, where the vault opens):
--          exports.poggy_police:Report('bank_vault_breach', { suspect = src, extra = { bank = 'Valentine' } })
--      Poggy scripts can use poggy_core instead (no resource name needed):
--          Poggy('law.report', { event = 'bank_vault_breach', src = src })
--
--  exports.poggy_police:GetEvent(eventId)  -> the event definition (a copy) or nil
--  exports.poggy_police:ListEvents()       -> { { id, label, category, priority, enabled, builtin }, ... }
--
--  exports.poggy_police:IsOnDuty(src)      -> boolean   (the duty preset, Config.Duty)
--  exports.poggy_police:GetOnDutyLaw()     -> { src, ... } every lawman on duty
--  exports.poggy_police:SetOnDuty(src, true | false | nil)
--      For a duty script no preset reads: tell poggy_police directly. nil hands
--      the player back to the preset.
--  exports.poggy_police:GetDutyPreset()    -> "vorp_police" | "outsider_policeman" | ...
--  exports.poggy_police:IsJailed(src)      -> boolean   (the built-in jail, or your jail script)
--  exports.poggy_police:Jail(src, minutes [, reason [, jailId]]) -> true, minutes | false, why
--      Sends a player to jail from another script (a bounty turned in, say),
--      the way the Ledger does: the police jails when they are on (jailId picks
--      one, nil the default), else the jail set up for NPC arrests. why is
--      "no_player", "bad_minutes", "no_jail", "disabled" or "failed".
--
--  exports.poggy_police:IsWantedByNpcLaw(src)          -> boolean: the NPC posse is after them
--  exports.poggy_police:StartLawResponse(src, eventId [, force]) -> boolean
--      Sends the NPC posse now, with that event's severity (force: even when
--      the event does not ask for a posse). Config.Witnesses.LawResponse must be on.
--  exports.poggy_police:EndLawResponse(src)            -> boolean
--  exports.poggy_police:GetLawResponseConfig()         -> Config.Witnesses.LawResponse
--
--  Witnesses 1.x names, kept so older scripts keep working:
--  exports.poggy_police:CreateWitness(src, actionType, options) -> incident id | false
--      actionType: a 1.x crime ("Shooting", "CarryingHostage", ...) or an event id.
--      options: { eventId, alertCommand, forceWitness, coords, extra }
--  exports.poggy_police:TriggerAlertForPlayer(src, command, options) -> boolean
--      The alert of the event that replaced 1.x alert `command`, now, no witness.
--  exports.poggy_police:PoliceAlert(data) -> ok, { sent, lawSent, npcLaw, callId } | false, reason
--      An alert made on the spot: { src | coords, title, message, suspectMessage,
--      jobs, blip, blipTime, waypoint, crime, npcLaw, notifySuspect }
--      The same as a server event: TriggerEvent('poggy_police:policeAlert', data)
--
--  exports.poggy_police:PlayerCall(src, call) -> true, { sent, callId } | false, reason
--      A call for help like /calldoctor, for a command of your own, to the
--      players YOU name instead of to a job. They get the usual card, marker and
--      route; the caller gets the usual card back. It never reaches the law and
--      is never in the Ledger.
--      call = {
--          id      = "preacher",                  -- your name for this kind of call
--          title   = "Preacher needed",           -- the card's title
--          message = "Somebody asks for a preacher {place}.",   -- {place} {town} {time}
--          players = { 3, 12 },                   -- server ids; the caller is left out
--          text    = "what the caller typed",     -- optional, shown in quotes, 120 letters
--          sent    = "Word is on its way.",       -- the caller's card
--          nobody  = "Nobody is about.",          -- the same when players is empty
--          command = "callpreacher",              -- for "Wait 90 s before using /..."
--          cooldown = 120, seconds = 120,         -- between calls; how long the marker stays
--          blip = "blip_ambient_law", waypoint = true, priority = 1, sound = "alert",
--      }
--      reason: "no_player" | "bad_data" | "rate" | "cooldown" | "busy" | "witnesses_off"
--
--  A script that still calls exports.poggy_witnesses:<name> needs one change:
--  poggy_witnesses -> poggy_police (the names and arguments are the same).
--
--  ---------------------------------------------------------------------------
--  SERVER EVENTS (listen with AddEventHandler in your own server script)
--  ---------------------------------------------------------------------------
--
--  'poggy_police:incident' (incident)
--      Every incident when it ends: incident.outcome is reported | silenced |
--      bribed | no_witness | dropped, incident.test is true for designer tests.
--  'poggy_police:onWitnessCreated'  (src, eventId, incidentId, data)   someone saw it
--  'poggy_police:onWitnessStopped'  (src, eventId, incidentId, data)   silenced / nobody reported
--  'poggy_police:onWitnessReported' (src, eventId, incidentId, data)   the law was told
--  'poggy_police:onAlertSent'       (src, eventId, incidentId, legacyCommand)
--  'poggy_police:onPoliceAlert'     (src, command, eventId, info)      info = { sent, lawSent, npcLaw, callId }
--  'poggy_police:onLawResponseStarted' (src, responseId, eventId, severity, officers)
--  'poggy_police:onLawResponseEnded'   (src, responseId, reason)
--  'poggy_police:duty:asked'        (src, wanted)   a player who is not an officer used a duty command:
--      wanted = true (on), false (off) or nil (switch). If the player is yours, handle it and call
--      CancelEvent() before any Wait; otherwise they are told they are not an officer.
--  'poggy_police:onJailed'          (src, charId, minutes, reason)     the built-in jail
--  'poggy_police:onJailedBy'        (officer, src, minutes, where)      a lawman put them there: "jail" | "cell"
--  'poggy_police:onCuffed'          (officer, src, byLaw)               byLaw false: someone with cuffs, not a lawman
--  'poggy_police:onJailEnded'       (src, charId, why)                 served | staff | escape | quiet
--  (1.x fired the same arguments as poggy_witnesses:on<Name>.)
--
--  ---------------------------------------------------------------------------
--  CLIENT EXPORTS
--  ---------------------------------------------------------------------------
--
--  exports.poggy_police:ReportLocal(eventId, ctx) -> true (sent) | false
--      From a client script, for THIS player only. Works only for events whose
--      designer card allows "a player's game" (sources.client). The server
--      checks the player's real position (coords you send may be at most
--      Config.Witnesses.ProposalDistance away), the event's zones and a limit
--      of 6 a minute per event. ctx = { coords, extra }
--  exports.poggy_police:CreateWitnessLocal(actionType, options)   1.x name for ReportLocal
--  exports.poggy_police:CleanupExpiredAlertBlips() / CleanupAllAlertBlips() / CleanupAllPersistentBlips()
--
--  ---------------------------------------------------------------------------
--  TEXTS: the placeholders an event's title and message may use
--  ---------------------------------------------------------------------------
--
--  {sex} {build} {hat} {coat} {mask} {weapon} {horse} {direction} {time}
--      what the witness saw, blurred with distance, the night and a mask
--  {town} {place} {witness} {code} {label} {extra.<key>}
--  {a:coat}        "a poncho" / "an overcoat": the right article before the value
--  [a part]        disappears when a value inside it is missing, so a text
--                  never shows a raw {coat}
--  Example: "{witness} saw {a:sex}[ in {a:coat}] {place}.[ Rode off on {a:horse}.]"
-- ============================================================================

if not IsDuplicityVersion() then
    --- Client: report an event for this player (the export ReportLocal and the
    --- 1.x shim CreateWitnessLocal, both in client/cl_main.lua, call this).
    --- Sends the net event directly: the server does every check.
    function ReportLocal(eventId, ctx)
        if type(eventId) ~= "string" or eventId == "" then return false end
        ctx = type(ctx) == "table" and ctx or {}
        local out = { extra = type(ctx.extra) == "table" and ctx.extra or nil }
        if ctx.coords then
            local ok, x, y, z = pcall(function() return ctx.coords.x, ctx.coords.y, ctx.coords.z end)
            if ok and tonumber(x) and tonumber(y) then out.coords = { x = x + 0.0, y = y + 0.0, z = (tonumber(z) or 0) + 0.0 } end
        end
        local okHour, hour = pcall(GetClockHours)
        if okHour then out.hour = hour end
        TriggerServerEvent('poggy_police:local', eventId, out)
        return true
    end
end
