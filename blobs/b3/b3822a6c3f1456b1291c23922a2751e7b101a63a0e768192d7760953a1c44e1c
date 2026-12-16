/* ==========================================================================
   poggy_police — the leg irons' chain, heard.

   The game (client/cl_legirons.lua) sends, only when something changed:
     { type: 'legirons', set: [ { id, play, vol, pan } ] }   id = the server id
     { type: 'legirons', stop: [ id, ... ] }                 irons off / gone
   One looping chain per person in leg irons. play false pauses it where it
   is, play true carries on from there. vol 0..1 (already scaled by the
   distance), pan -1 (left) .. 1 (right).

   The file is fetched and decoded once and played from that buffer through
   one AudioContext, woken if the game left it suspended (the method
   gs_doorlocks uses for its positional sounds, proven on RedM).
   ========================================================================== */
(function () {
    'use strict';

    var SRC = 'sfx/legirons-chain.mp3';
    var FADE = 0.08;                  // seconds to fade in and out (no clicks)
    var players = {};                 // id -> { gain, panner, source, offset, startedAt, playing, timer }
    var ctx = null, buffer = null, loading = null;

    function log(msg) {
        try {
            fetch('https://' + GetParentResourceName() + '/legironsLog',
                { method: 'POST', body: JSON.stringify({ msg: String(msg) }) }).catch(function () {});
        } catch (e) { /* not in game */ }
    }

    function getCtx() {
        if (!ctx || ctx.state === 'closed') {
            var AC = window.AudioContext || window.webkitAudioContext;
            ctx = new AC();
        }
        if (ctx.state === 'suspended' && ctx.resume) ctx.resume();
        return ctx;
    }

    function load() {
        if (buffer) return Promise.resolve(buffer);
        if (loading) return loading;
        loading = fetch(SRC)
            .then(function (r) { if (!r.ok) throw new Error('HTTP ' + r.status + ' for ' + SRC); return r.arrayBuffer(); })
            .then(function (ab) {
                return new Promise(function (ok, bad) { getCtx().decodeAudioData(ab, ok, bad); });
            })
            .then(function (b) { buffer = b; log('chain sound loaded (' + b.duration.toFixed(1) + ' s)'); return b; })
            .catch(function (err) { loading = null; log('chain sound did not load: ' + (err && err.message || err)); throw err; });
        return loading;
    }

    function clamp(v, lo, hi) { v = Number(v) || 0; return v < lo ? lo : (v > hi ? hi : v); }

    function make(id) {
        var c = getCtx();
        var p = { gain: c.createGain(), panner: null, source: null, offset: 0, startedAt: 0, playing: false, timer: null };
        p.gain.gain.value = 0;
        if (c.createStereoPanner) {
            p.panner = c.createStereoPanner();
            p.panner.connect(p.gain);
        }
        p.gain.connect(c.destination);
        players[id] = p;
        return p;
    }

    function level(p, vol, pan) {
        var t = ctx.currentTime;
        p.gain.gain.cancelScheduledValues(t);
        p.gain.gain.setTargetAtTime(vol, t, FADE / 3);
        if (p.panner) p.panner.pan.setTargetAtTime(pan, t, FADE / 3);
    }

    function startSource(p) {
        var s = ctx.createBufferSource();
        s.buffer = buffer;
        s.loop = true;
        s.connect(p.panner || p.gain);
        var at = p.offset % buffer.duration;
        s.start(0, at);                   // carries on from where it paused
        p.source = s;
        p.startedAt = ctx.currentTime - at;
    }

    function stopSource(p) {
        if (!p.source) return;
        p.offset = (ctx.currentTime - p.startedAt) % buffer.duration;
        try { p.source.stop(); } catch (e) { /* already */ }
        try { p.source.disconnect(); } catch (e) { /* gone */ }
        p.source = null;
    }

    function play(p, vol, pan) {
        clearTimeout(p.timer);
        p.timer = null;
        getCtx();
        level(p, vol, pan);
        if (!p.playing) {
            p.playing = true;
            load().then(function () { if (p.playing && !p.source) startSource(p); }).catch(function () { p.playing = false; });
        }
    }

    function pause(p) {
        if (!p.playing) return;
        p.playing = false;
        level(p, 0, 0);
        clearTimeout(p.timer);
        p.timer = setTimeout(function () {
            p.timer = null;
            if (!p.playing) stopSource(p);
        }, FADE * 1000 * 2);
    }

    function stop(id) {
        var p = players[id];
        if (!p) return;
        delete players[id];
        clearTimeout(p.timer);
        p.playing = false;
        if (buffer) stopSource(p);
        try { p.gain.disconnect(); if (p.panner) p.panner.disconnect(); } catch (e) { /* gone */ }
    }

    function set(list) {
        for (var i = 0; i < list.length; i++) {
            var s = list[i] || {};
            var id = String(s.id);
            if (!/^\d+$/.test(id)) continue;
            var p = players[id];
            if (s.play) {
                try {
                    p = p || make(id);
                    play(p, clamp(s.vol, 0, 1), clamp(s.pan, -1, 1));
                } catch (e) { log('chain sound failed: ' + (e && e.message || e)); }
            } else if (p) {
                pause(p);
            }
        }
    }

    window.addEventListener('message', function (e) {
        var m = e.data || {};
        if (m.type !== 'legirons') return;
        if (Array.isArray(m.set)) set(m.set);
        if (Array.isArray(m.stop)) for (var i = 0; i < m.stop.length; i++) stop(String(m.stop[i]));
    });

    window.PPLegIrons = { stop: stop, players: players };
})();
