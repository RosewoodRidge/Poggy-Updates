/* poggy_needs · the lettered ring
 *
 * One plain ring round the minimap: FOOD, WATER, STANDING, CLEAN and CALM on
 * the left, HEALTH and STAMINA on the right. Each part has its own colour and
 * its name follows the ring; where the fill crosses the name the letters
 * change colour, so it always reads. HEALTH and STAMINA carry a thin groove
 * for the core. A small woodcut picture comes out beside a part only when it
 * is low; it swells now and then, more and with a red rim when urgent.
 * Too cold or too hot shows a snowflake or a sun the same way.
 *
 * Three looks, chosen by each player (/needs):
 *   words    words and colours (the above)
 *   colours  the same colours, no words
 *   circles  the theme's own colours only, no words, every picture always out
 *
 * Every colour comes from the theme (style.css, the --needs-* tokens). The
 * drawing is in 1080-high screen units; the minimap's place and size come
 * from the game, the player's nudge on top.
 */
(function () {
    'use strict';

    var RES = (typeof GetParentResourceName === 'function') ? GetParentResourceName() : 'poggy_needs';
    function post(name, data) {
        return fetch('https://' + RES + '/' + name, {
            method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(data || {})
        }).catch(function () { /* page open outside the game */ });
    }

    // ── colours, from the theme's tokens ───────────────────────────────
    var C = {};
    function rgbOf(name) {
        var v = getComputedStyle(document.documentElement).getPropertyValue(name).trim();
        var n = v.split(/[\s,]+/).map(Number).filter(function (x) { return !isNaN(x); });
        return n.length >= 3 ? n.slice(0, 3) : null;
    }
    function hexOf(a) { return '#' + a.map(function (v) { return Math.round(Math.max(0, Math.min(255, v))).toString(16).padStart(2, '0'); }).join(''); }
    function hex(h) { return [1, 3, 5].map(function (i) { return parseInt(h.slice(i, i + 2), 16); }); }
    function mix(a, b, k) {
        k = Math.max(0, Math.min(1, k));
        var A = hex(a), B = hex(b);
        return hexOf(A.map(function (v, i) { return v + (B[i] - v) * k; }));
    }
    function readColours() {
        var t = function (n, fb) { var c = rgbOf('--needs-' + n + '-rgb'); return c ? hexOf(c) : fb; };
        var pg = function (n) { var c = rgbOf('--pg-' + n + '-rgb'); return c ? hexOf(c) : null; };
        C.ink = t('band', pg('bg'));                  // the band (the theme's background)
        C.paper = t('ink', pg('text'));               // its edge and lettering (the theme's text)
        C.warn = t('warn', pg('warning') || C.paper);
        C.bad = t('bad', pg('danger') || C.paper);
        C.cold = t('cold', pg('info') || C.paper);
        C.coldLo = mix(C.cold, C.paper, .5);
        C.gold = t('gold', pg('accent') || C.paper);
        C.goldHi = t('gold-hi', C.gold);
        C.goldLo = t('gold-lo', C.gold);
        C.talk = t('talk', pg('success') || C.gold);      // the voice band while you speak
        ['food', 'water', 'rep', 'clean', 'calm', 'health', 'stamina'].forEach(function (id) {
            var base = t(id, C.paper);
            var m = rgbOf('--needs-' + id + '-mix');
            var k = parseFloat(getComputedStyle(document.documentElement).getPropertyValue('--needs-' + id + '-k'));
            C[id] = m && k > 0 ? mix(base, hexOf(m), k) : base;
        });
        C.warm = C.warn;
        // The circles look: the theme's accent fills, its border colour edges the band
        // (like every other Poggy window), so it follows whatever theme the server uses.
        C.accent = pg('accent') || C.paper;
        C.edge = mix(C.ink, C.paper, .3);
        bgKey = '';
        dirty = true;
    }

    // ── state from the game ────────────────────────────────────────────
    var NEEDS = ['food', 'water', 'rep', 'clean', 'calm'];
    var CFG = {
        look: 'WC-', lookLocked: false, healthStamina: true,
        low: 50, urgent: 25, partLow: {}, partUrgent: {},
        scale: 1, offsetX: 0, offsetY: 0, ultrawide: false, keepClear: [],
        radius: { normal: 106, big: 146, compass: 106 }, map: { cx: 171, cy: 931, grow: 1.075 },
        names: { food: 'FOOD', water: 'WATER', rep: 'STANDING', rep_short: 'REP', clean: 'CLEAN', calm: 'CALM', health: 'HEALTH', stamina: 'STAMINA' },
        t: {}
    };
    var PARTS = ['food', 'water', 'rep', 'clean', 'calm', 'health', 'stamina', 'voice'];
    var PREFS = { look: null, map: 'auto', size: 100, x: 0, y: 0, show: true, hide: [], csize: 100, cdist: 0, thick: 100, sat: 100, tcore: 100, tgold: 100, thorse: 100, thcore: 100, tvoice: 100 };
    // each line's and band's own thickness, in percent of its usual one: thinnest, thickest, one step
    var THICK = { tcore: [50, 300, 25], tgold: [50, 300, 25], thorse: [60, 200, 10], thcore: [50, 300, 25], tvoice: [60, 200, 10] };
    function inThick(k, v) { var r = THICK[k]; v = Number(v); return Math.max(r[0], Math.min(r[1], v > 0 ? v : 100)); }
    function thickOf(k) { return inThick(k, PREFS[k]) / 100; }
    function shown(id) { return (PREFS.hide || []).indexOf(id) < 0; }
    var S = {
        v: { food: 90, water: 85, rep: 60, clean: 80, calm: 88 },
        cores: {
            health: { ring: 85, core: 80, goldRing: false, gold: 0, goldMax: 30 },
            stamina: { ring: 90, core: 75, goldRing: false, gold: 0, goldMax: 30 }
        },
        temp: { side: null, how: 0 },
        horse: { on: false },
        voice: { on: false },
        mapType: 'normal',
        away: true
    };

    function look() { var d = lookCode(CFG.look) || 'WC-'; return CFG.lookLocked ? d : (lookCode(PREFS.look) || d); }
    // three switches in one code: W words, C colours, A circles always ('-' = off)
    var OLDLOOK = { words: 'WC-', colours: '-C-', circles: '--A' };
    function lookCode(x) { x = OLDLOOK[x] || x; return /^[W-][C-][A-]$/.test(x || '') ? x : null; }
    function lk() { var c = look(); return { words: c[0] === 'W', colours: c[1] === 'C', always: c[2] === 'A' }; }
    function lowAt(id) { return CFG.partLow[id] != null ? CFG.partLow[id] : CFG.low; }
    function urgAt(id) { return CFG.partUrgent[id] != null ? CFG.partUrgent[id] : CFG.urgent; }

    // ── helpers (as in the approved demo) ──────────────────────────────
    var good = function (id, v) { return v; };   // every part is already "higher is better"
    function sstep(e0, e1, x) { var k = Math.max(0, Math.min(1, (x - e0) / (e1 - e0))); return k * k * (3 - 2 * k); }
    function easeOut(x) { return 1 - Math.pow(1 - Math.max(0, Math.min(1, x)), 3); }
    function bump(x) { return (x <= 0 || x >= 1) ? 0 : Math.pow(Math.sin(Math.PI * x), 2); }
    function lowW(id, g) { var L = lowAt(id); return sstep(L + 4, L - 4, g); }
    function badW(id, g) { var U = urgAt(id); return sstep(U + 3, U - 3, g); }
    function level(id, g) { return g >= lowAt(id) ? 'ok' : g >= urgAt(id) ? 'low' : 'bad'; }
    function toneOf(id, g, side, base) {
        var lo = side === 'cold' ? C.coldLo : C.warn, hi = side === 'cold' ? C.cold : C.bad;
        return mix(mix(base || C.paper, lo, lowW(id, g)), hi, badW(id, g));
    }
    // colour strength: 100 is the theme's own colour, lower towards grey, higher more vivid
    function satOf(h) {
        var k = (PREFS.sat == null ? 100 : PREFS.sat) / 100;
        if (k === 1) return h;
        var c = hex(h), y = .3 * c[0] + .59 * c[1] + .11 * c[2];
        return hexOf(c.map(function (v) { return y + (v - y) * k; }));
    }
    function metal(deg) {
        var l = .5 + .5 * Math.cos((deg - 315) * Math.PI / 180);
        return mix(mix(C.goldLo, C.gold, .5 + .5 * l), C.goldHi, .28 * l * l);
    }

    var T = { bad: {}, refill: {}, drop: {}, goldStart: {}, goldEnd: {} };
    var prevLvl = {};
    function sheenPos(now) {
        var sweep = function (ph, dur) { return ph >= 0 && ph < dur ? easeOut(ph / dur) : null; };
        for (var id in T.goldStart) { var p = sweep(now - T.goldStart[id], 1.3); if (p != null) return { pos: p, amp: 1, w: .032 }; }
        var q = sweep(now % 7, 1.3);
        if (q != null) return { pos: q, amp: 1, w: .032 };
        return null;
    }
    function cue(now, key, urgent) {
        var e = 0;
        var once = now - (T.bad[key] != null ? T.bad[key] : -99);
        if (once < 2.4) e = bump(once / 1.8);
        if (urgent && once >= 2.4) { var ph = now % 4.5; e = Math.max(e, bump(ph / 1.8)); }
        return { e: e, p: 0 };
    }

    // ── geometry ───────────────────────────────────────────────────────
    var W = 1920;              // screen width in 1080-high units
    function radiusNow() {
        var want = PREFS.map === 'normal' ? 'normal' : PREFS.map === 'big' ? 'big' : S.mapType;
        return CFG.radius[want] || CFG.radius.normal;
    }
    function mapGeo() {
        var r = radiusNow(), base = CFG.radius.normal;
        var cx = CFG.map.cx + (r - base) * CFG.map.grow, cy = CFG.map.cy - (r - base) * CFG.map.grow;
        if (CFG.ultrawide && W > 1920) cx += (W - 1920) / 2;
        var s = (CFG.scale || 1) * (PREFS.size || 100) / 100;
        // the minimap grows and shrinks from the screen's bottom-left corner
        cx = cx * s; cy = 1080 - (1080 - cy) * s; r = r * s;
        cx += (CFG.offsetX || 0) + (PREFS.x || 0);
        cy += (CFG.offsetY || 0) + (PREFS.y || 0);
        return { cx: cx, cy: cy, r: r };
    }
    function pt(g, R, deg) { var a = deg * Math.PI / 180; return [g.cx + R * Math.sin(a), g.cy - R * Math.cos(a)]; }
    function f2(n) { return n.toFixed(2); }
    function arc(g, R, a0, a1) {
        var p0 = pt(g, R, a0), p1 = pt(g, R, a1);
        return 'M' + f2(p0[0]) + ' ' + f2(p0[1]) + 'A' + R + ' ' + R + ' 0 ' + (Math.abs(a1 - a0) > 180 ? 1 : 0) + ' ' + (a1 > a0 ? 1 : 0) + ' ' + f2(p1[0]) + ' ' + f2(p1[1]);
    }
    function seg2(g, Ra, Rb, deg) {
        var p0 = pt(g, Ra, deg), p1 = pt(g, Rb, deg);
        return 'x1="' + f2(p0[0]) + '" y1="' + f2(p0[1]) + '" x2="' + f2(p1[0]) + '" y2="' + f2(p1[1]) + '"';
    }
    function toDeg(px, R) { return px / R * 180 / Math.PI; }
    function LW(r) { var u = r / 106; return { u: u, hair: .7 * u, rule: 1.1 * u, mark: 2 * u, air: .6 * u }; }

    // parts of the screen to keep clear of (owner's config), in units
    function blocked(x, y, m) {
        for (var i = 0; i < CFG.keepClear.length; i++) {
            var b = CFG.keepClear[i];
            if (!b || b.length < 4) continue;
            var x1 = b[0] * W, y1 = b[1] * 1080, x2 = b[2] * W, y2 = b[3] * 1080;
            if (x > x1 - m && x < x2 + m && y > y1 - m && y < y2 + m) return true;
        }
        return false;
    }
    function clearGap(g, Rin, Rout, m) {
        if (!CFG.keepClear.length) return null;
        var s = null, e = null;
        for (var d = -120; d <= 120; d += .5) {
            var hit = [Rin, (Rin + Rout) / 2, Rout].some(function (R) { var p = pt(g, R, d); return blocked(p[0], p[1], m); });
            if (hit) { if (s === null) s = d; e = d; }
        }
        return s === null ? null : [s, e];
    }
    function settle(g, m, lo, hi, u) {
        var ok = function (th) {
            var p = pt(g, m.d, th), r = m.ic + 2 * u;
            return p[0] - r >= 2 && p[1] + r <= 1078 && p[0] + r <= W - 2 && p[1] - r >= 2 && !blocked(p[0], p[1], r);
        };
        var room = Math.max(0, (hi - lo) / 2 - toDeg(m.ic, m.d) * .6);
        for (var k = 0; k <= room; k += .5) {
            var sides = [1, -1];
            for (var i = 0; i < 2; i++) { var th = m.th + sides[i] * k; if (th >= lo && th <= hi && ok(th)) return th; }
        }
        return m.th;
    }

    // ── woodcut pictures (24-unit box round 0,0) ───────────────────────
    function glyph(id, v, fg, cut, hollow) {
        var st = function (w) { return 'fill="none" stroke="' + fg + '" stroke-width="' + (w || 2) + '" stroke-linecap="round" stroke-linejoin="round"'; };
        var ct = function (w) { return 'fill="none" stroke="' + cut + '" stroke-width="' + (w || 1.15) + '" stroke-linecap="round"'; };
        var solid = hollow ? 'fill="none" stroke="' + fg + '" stroke-width="1.8" stroke-linejoin="round"' : 'fill="' + fg + '"';
        if (id === 'food') return '<g><ellipse cx="2.6" cy="-2.6" rx="7.8" ry="6.4" transform="rotate(-45 2.6 -2.6)" fill="' + fg + '"/>' +
            '<path d="M-2.2 2.2L-6.6 6.6" ' + st(2.9) + '/><circle cx="-8.4" cy="5.6" r="2.1" fill="' + fg + '"/><circle cx="-5.6" cy="8.4" r="2.1" fill="' + fg + '"/>' +
            '<path d="M2.4 2.6L8.4-3.4M4.8 2.4L8.9-1.7M-0.6-5.6Q0.4-8.2 3.2-8.6" ' + ct() + '/></g>';
        if (id === 'water') return '<g><path d="M0-11.2C4.9-4.6 7.7-0.6 7.7 3.5a7.7 7.7 0 0 1-15.4 0C-7.7-0.6-4.9-4.6 0-11.2Z" fill="' + fg + '"/>' +
            '<path d="M-4.2 2.4Q-4.4 6 -1.2 7.6" ' + ct(1.3) + '/><path d="M1.8 0.4H5.9M2.4 3.3H6.6M1.8 6.2H5.2" ' + ct(1) + '/></g>';
        if (id === 'warm') {
            if (v < 50) return '<g ' + st(2.1) + '>' + [0, 60, 120].map(function (a) { return '<g transform="rotate(' + a + ')"><path d="M0-10.5V10.5M-3.4-8.2L0-5.2L3.4-8.2M-3.4 8.2L0 5.2L3.4 8.2"/></g>'; }).join('') +
                '<path d="M0-3.2L2.8-1.6V1.6L0 3.2L-2.8 1.6V-1.6Z" fill="' + fg + '" stroke="none"/></g>';
            return '<g>' + [0, 45, 90, 135, 180, 225, 270, 315].map(function (a) { return '<path transform="rotate(' + a + ')" d="M-2.1-6.6L0-11.6L2.1-6.6Z" fill="' + fg + '"/>'; }).join('') +
                '<circle r="5.4" fill="' + fg + '"/><path d="M-3.3 0.2Q-3.1-3-0.2-3.4" ' + ct(1.2) + '/><path d="M1.4 3.4Q3.2 2.6 3.6 0.8" ' + ct(1) + '/></g>';
        }
        if (id === 'rep') return '<g>' +   // a five-pointed star with a cut ring: a badge of good name
            '<path d="M0-11.4L2.9-4L10.8-3.6L4.7 1.4L6.8 9.2L0 4.8L-6.8 9.2L-4.7 1.4L-10.8-3.6L-2.9-4Z" ' + solid + '/>' +
            (hollow ? '' : '<circle r="3.1" ' + ct(1.2) + '/><path d="M-1.6-7.4L-0.4-9.6M5.6-2.6L7.8-2.8" ' + ct(1) + '/>') + '</g>';
        if (id === 'clean') return '<g><g transform="rotate(-14)"><rect x="-10" y="0" width="14.5" height="8.6" rx="2.2" fill="' + fg + '"/>' +
            '<path d="M-8.2 2.4H2.6M-6.8 5.2H-1.6" ' + ct(1.1) + '/></g>' +
            '<circle cx="5.6" cy="-6.2" r="3.7" ' + st(1.7) + '/><circle cx="-2" cy="-8.6" r="2.2" ' + st(1.5) + '/><circle cx="9.6" cy="0.4" r="1.6" fill="' + fg + '"/>' +
            '<path d="M4-7.8Q4.6-8.8 5.8-8.9" fill="none" stroke="' + fg + '" stroke-width="1" stroke-linecap="round"/></g>';
        if (id === 'calm') return '<g><path d="M0-11.6C3-8.2 3.9-6.1 3.9-4.4A3.9 3.9 0 0 1-3.9-4.4C-3.9-6.1-3-8.2 0-11.6Z" fill="' + fg + '"/>' +
            '<path d="M0-7.6C1.1-6.2 1.5-5.3 1.5-4.5A1.5 1.5 0 0 1-1.5-4.5C-1.5-5.3-1.1-6.2 0-7.6Z" fill="' + cut + '"/>' +
            '<path d="M0-0.6V-1.8" ' + st(1.3) + '/><rect x="-3.6" y="-0.2" width="7.2" height="9.4" rx=".8" fill="' + fg + '"/>' +
            '<path d="M-1.6 1.4V5.2M1 2.4H3.6M1 4.8H3.6M1 7.2H3.6" ' + ct(1) + '/><path d="M-7.6 10.6H7.6" ' + st(2) + '/></g>';
        if (id === 'mic') return '<g><rect x="-3.6" y="-11" width="7.2" height="12.4" rx="3.6" fill="' + fg + '"/>' +
            '<path d="M-6.6-2.4v1.2a6.6 6.6 0 0 0 13.2 0v-1.2" fill="none" stroke="' + fg + '" stroke-width="1.8" stroke-linecap="round"/>' +
            '<path d="M0 5.4v4.6M-3.8 10.2h7.6" stroke="' + fg + '" stroke-width="1.8" stroke-linecap="round"/></g>';
        if (id === 'health') return '<g><path d="M0 9.6C-11.6 1.2-10.6-9.2-4.6-9.2C-1.8-9.2 0-6.8 0-4.9C0-6.8 1.8-9.2 4.6-9.2C10.6-9.2 11.6 1.2 0 9.6Z" ' + solid + '/>' +
            (hollow ? '' : '<path d="M-6.2-3.4Q-6-6.6-3.4-6.8" ' + ct(1.3) + '/><path d="M2.6-1.4H7.6M2.2 1.6H6.4M1.6 4.6H3.9" ' + ct(1) + '/>') + '</g>';
        if (id === 'stamina') return '<g><path d="M3.4-11.8L-8 1.6H-1L-3.4 11.8L8-1.6H1Z" ' + solid + '/>' +
            (hollow ? '' : '<path d="M1.2-7.6L-4.4-1" ' + ct(1.1) + '/><path d="M0.4 2.4H3.8M-0.6 5.4H1.2" ' + ct(1) + '/>') + '</g>';
        return '';
    }

    // ── shown values ease toward the real ones; a drop leaves a trail ──
    var D = { v: Object.assign({}, S.v), cores: { health: { ring: 85, core: 80 }, stamina: { ring: 90, core: 75 } } };
    var GH = {}, TGT = {};
    function ease1(dObj, k, tgt, key, id, now, dt) {
        var cur = dObj[k];
        if (tgt - cur > 15 && now - (T.refill[key] != null ? T.refill[key] : -99) > 1.5) T.refill[key] = now;
        if (cur - tgt > 5) T.drop[key] = now;
        dObj[k] = Math.abs(tgt - cur) < .05 ? tgt : tgt + (cur - tgt) * Math.exp(-(tgt > cur ? 3 : 4) * dt);
        var g = dObj[k];
        var gh = GH[key] != null ? GH[key] : g;
        if (now - (T.drop[key] != null ? T.drop[key] : -99) > .55) gh = g + (gh - g) * Math.exp(-3 * dt);
        if (gh - g < .1) gh = g;
        GH[key] = gh; TGT[key] = tgt;
        var lv = level(id, g);
        if (lv === 'bad' && prevLvl[key] && prevLvl[key] !== 'bad') T.bad[key] = now;
        prevLvl[key] = lv;
        return dObj[k] !== tgt || gh > g;
    }

    // ── words, measured once the display face has loaded ───────────────
    var TRACK = .12, WIDTH = {};
    var FONT = "'Poggy Ring Slab', Georgia, serif";
    function nameOf(k) { return (CFG.names[k] || k).toUpperCase(); }
    function measure() {
        var sv = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
        sv.setAttribute('style', 'position:absolute;left:-9999px');
        document.body.appendChild(sv);
        ['food', 'water', 'rep', 'rep_short', 'clean', 'calm', 'health', 'stamina'].forEach(function (k) {
            var t = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            t.setAttribute('font-family', FONT); t.setAttribute('font-size', '100');
            t.setAttribute('letter-spacing', (TRACK * 100) + 'px'); t.textContent = nameOf(k);
            sv.appendChild(t); WIDTH[k] = t.getComputedTextLength() / 100;
        });
        sv.remove();
        WIDE = {};
        dirty = true;
    }
    // how wide a word is at size 1, measured once
    var WIDE = {};
    function wide(word) {
        if (WIDE[word] == null) {
            var sv = document.createElementNS('http://www.w3.org/2000/svg', 'svg'), t = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            sv.setAttribute('style', 'position:absolute;left:-9999px');
            t.setAttribute('font-family', FONT); t.setAttribute('font-size', '100'); t.setAttribute('letter-spacing', (TRACK * 100) + 'px'); t.textContent = word;
            sv.appendChild(t); document.body.appendChild(sv); WIDE[word] = t.getComputedTextLength() / 100; sv.remove();
        }
        return WIDE[word];
    }

    // ── the ring ───────────────────────────────────────────────────────
    var VIS = {}, lastNow = null;
    function drawHUD(g, now) {
        var dt = lastNow == null ? 0 : Math.max(0, Math.min(.1, now - lastNow)); lastNow = now;
        var L = LW(g.r), u = L.u, hair = L.hair, rule = L.rule, mark = L.mark, air = L.air, tk = Math.max(.6, Math.min(1.6, (PREFS.thick || 100) / 100)), t0 = 16 * u * tk;
        // a thicker core line makes the ring itself wider, so the parts and their names keep their room
        var t = t0 + 1.4 * u * (thickOf('tcore') - 1);
        var L3 = lk(), words = L3.words, plain = !L3.colours, always = L3.always;
        var R0 = g.r + 2 * u, R1 = R0 + t, Rb = R0 + t / 2;
        var gap = clearGap(g, R0, R1 + 4 * u, 3 * mark);
        // symmetrical: the needs fill the west half, health and stamina the east
        // half, with the same clear break at the north and south poles
        var jw = toDeg(4 * mark, Rb), n0 = 180 + jw / 2, nTop = gap ? Math.min(360 - jw / 2, gap[0] + 360) : 360 - jw / 2;
        var nz0 = gap ? Math.max(360 + jw / 2, gap[1] + 360) : 360 + jw / 2, nz1 = 540 - jw / 2;
        var open = !!gap, body0 = gap ? gap[1] : 0, body1 = gap ? gap[0] + 360 : 360;
        var sh = sheenPos(now);
        var sheenAt = function (deg) { return sh ? sh.amp * Math.exp(-Math.pow(((deg - nz0) / (nz1 - nz0) - sh.pos) / sh.w, 2)) : 0; };

        var gIn = R0 + rule + air, gW = 1.4 * u * thickOf('tcore'), rG = gIn + gW / 2;
        var f0 = gIn + gW + air, f1 = R1 - rule - air, Rc = (f0 + f1) / 2, fsz = 11 * u * tk, cap = .7 * fsz;

        // only the parts the player shows; the rest close up to fill the arc
        var NS = NEEDS.filter(shown), m = NS.length;
        var sepDeg = toDeg(mark * 2, Rb), seg = m ? (nTop - n0 - sepDeg * (m - 1)) / m : 0;
        var SEC = NS.map(function (id, i) { var a0 = n0 + (m - 1 - i) * (seg + sepDeg); return { id: id, a0: a0, a1: a0 + seg, need: true }; });
        if (CFG.healthStamina) {
            var pad = toDeg(3 * mark, R1), mid = toDeg(4 * mark, R1);
            var Ls = (nz1 - nz0 - mid) / 2, cc = (nz0 + nz1) / 2;
            var hs = ['health', 'stamina'].filter(function (id) { return CFG.healthStamina && shown(id); });
            if (hs.length === 2) SEC.push({ id: 'health', a0: cc - mid / 2 - Ls, a1: cc - mid / 2 }, { id: 'stamina', a0: cc + mid / 2, a1: cc + mid / 2 + Ls });
            else if (hs.length === 1) SEC.push({ id: hs[0], a0: cc - .75 * Ls, a1: cc + .75 * Ls });
        }

        var P = function (R, d) { return pt(g, R, d).map(f2).join(' '); };
        var band;
        if (open) {
            var c = (R1 - R0) / 2, big = body1 - body0 > 180 ? 1 : 0;
            band = 'M' + P(R1, body0) + 'A' + f2(R1) + ' ' + f2(R1) + ' 0 ' + big + ' 1 ' + P(R1, body1) + 'A' + f2(c) + ' ' + f2(c) + ' 0 0 1 ' + P(R0, body1) +
                'A' + f2(R0) + ' ' + f2(R0) + ' 0 ' + big + ' 0 ' + P(R0, body0) + 'A' + f2(c) + ' ' + f2(c) + ' 0 0 1 ' + P(R1, body0) + 'Z';
        } else {
            band = [R1, R0].map(function (R) { return 'M' + f2(g.cx - R) + ' ' + f2(g.cy) + 'a' + f2(R) + ' ' + f2(R) + ' 0 1 0 ' + f2(2 * R) + ' 0a' + f2(R) + ' ' + f2(R) + ' 0 1 0 ' + f2(-2 * R) + ' 0Z'; }).join(' ');
        }
        var s = '<clipPath id="bandClip"><path d="' + band + '" clip-rule="evenodd"/></clipPath>' +
            '<path d="' + band + '" fill="' + C.ink + '" fill-rule="evenodd"/><path d="' + band + '" fill="url(#hatch)" fill-rule="evenodd"/>' +
            '<path d="' + band + '" fill="none" stroke="' + (plain ? C.edge : C.paper) + '" stroke-width="' + f2(2 * rule) + '" stroke-opacity="' + (plain ? '1' : '.85') + '" clip-path="url(#bandClip)"/>';
        var wedge = function (a0, a1, ri, ro) {
            var big = a1 - a0 > 180 ? 1 : 0;
            return 'M' + P(ro, a0) + 'A' + f2(ro) + ' ' + f2(ro) + ' 0 ' + big + ' 1 ' + P(ro, a1) + 'L' + P(ri, a1) + 'A' + f2(ri) + ' ' + f2(ri) + ' 0 ' + big + ' 0 ' + P(ri, a0) + 'Z';
        };
        var discs = '';
        var ic = 8.6 * u * Math.max(.6, Math.min(1.6, (PREFS.csize || 100) / 100));
        // one gap for everything outside the ring (Circle distance moves it): ring to
        // circles, ring to the horse and voice bands, horse band to the circles beyond it
        // (a thicker gold line runs in that gap, so the gap grows with it)
        var tG = thickOf('tgold'), G = 1.8 * u + (PREFS.cdist || 0) * u + 2.4 * rule * Math.max(0, tG - 1), BW = Math.max(.78 * t0, 1.15 * ic);
        // the voice band, and the horse's: a thicker horse core line widens its band as it does the ring
        var vW = BW * thickOf('tvoice'), hB = .78 * BW, hc = hB * Math.min(1, thickOf('thorse')) * thickOf('thcore');
        var hMore = .24 * (hc - hB * Math.min(1, thickOf('thorse'))), hT = hB * thickOf('thorse'), hW = hT + hMore;
        // the small heart, bolt and microphone at the ends grow only a little with a thick band
        var vC = Math.min(vW, 1.3 * BW), hC = Math.min(hW, 1.3 * hB);
        var dR = R1 + G + ic;
        // the voice band sits on top: circles keep clear of it (and of its mic cap)
        var voiceUp = !!(S.voice && S.voice.on && shown('voice'));
        // how far either side of north a circle must keep: past the band's end, past its
        // mic cap (.6 of the band wide, just beyond the end), then the circle and one gap
        var vRc = R1 + G + vW / 2;
        var vxAt = function (d) { return 22.5 + toDeg(1.2 * vC, vRc) + toDeg(.6 * vC + 1.15 * ic + G, (vRc + d) / 2); };
        var vClear = voiceUp ? vxAt(dR) : 0;
        var glow = '';

        function disc(id, x, y, sc, vis, urg, rim, dv, hollow) {
            var fr = ic - 1.9 * u;
            return '<g transform="translate(' + f2(x) + ' ' + f2(y) + ') scale(' + sc.toFixed(3) + ')" opacity="' + vis.toFixed(2) + '">' +
                '<circle r="' + f2(ic) + '" fill="' + C.ink + '"/>' +
                '<circle r="' + f2(ic - (1 + .5 * urg) * rule / 2) + '" fill="none" stroke="' + rim + '" stroke-width="' + f2((1 + .5 * urg) * rule) + '"/>' +
                (hollow ? '<circle r="' + f2(fr - rule / 2) + '" fill="' + C.ink + '" stroke="' + C.paper + '" stroke-width="' + f2(rule) + '"/>'
                    : '<circle r="' + f2(fr) + '" fill="' + C.paper + '"/><circle r="' + f2(fr) + '" fill="url(#hatchDark)" opacity=".45"/>') +
                '<g transform="scale(' + (fr * .86 / 11.6).toFixed(3) + ')">' + (hollow ? glyph(id, dv, C.paper, C.ink, true) : glyph(id, dv, C.ink, C.paper)) + '</g></g>';
        }

        SEC.forEach(function (q) {
            var id = q.id, core = !q.need, c = core ? S.cores[id] : null, dc = core ? D.cores[id] : null;
            var key = core ? id + '_ring' : 'n_' + id, dv = core ? dc.ring : D.v[id], gd = core ? dv : good(id, dv);
            var gh = GH[key] != null ? GH[key] : gd;
            // a tonic or stimulant, ring or core: the whole bar turns gold and glows
            var goldRing = core && (c.goldRing || c.gold > 0), wl = goldRing ? 0 : lowW(id, gd), wb = goldRing ? 0 : badW(id, gd);
            var cq = cue(now, key, gd < urgAt(id) && !goldRing);
            var midA = (q.a0 + q.a1) / 2;
            var own = plain ? toneOf(id, gd, null, C.accent) : satOf(C[id]);
            var colOf = function (deg) { return goldRing ? mix(metal(deg), C.goldHi, .9 * sheenAt(deg)) : own; };
            var col = colOf(midA), at = function (x) { return q.a0 + (q.a1 - q.a0) * x / 100; }, bf = at(gd);
            s += '<line ' + seg2(g, f0, f1, q.a0 - sepDeg / 2) + ' stroke="' + C.paper + '" stroke-width="' + f2(hair) + '" stroke-opacity=".35"/>' +
                '<line ' + seg2(g, f0, f1, q.a1 + sepDeg / 2) + ' stroke="' + C.paper + '" stroke-width="' + f2(hair) + '" stroke-opacity=".35"/>';
            if (gh > gd + .3) s += '<path d="' + wedge(bf, at(gh), f0, f1) + '" fill="' + C.paper + '" fill-opacity=".3"/>';
            var fw = wedge(q.a0, Math.max(q.a0 + .01, bf), f0, f1);
            if (gd > .4) {
                if (goldRing) {
                    var n = 24;
                    for (var k = 0; k < n; k++) {
                        var a = q.a0 + (bf - q.a0) * k / n, b = q.a0 + (bf - q.a0) * (k + 1) / n;
                        s += '<path d="' + wedge(a, b + .05, f0, f1) + '" fill="' + colOf((a + b) / 2) + '"/>';
                    }
                } else s += '<path d="' + fw + '" fill="' + col + '"/>';
                if (wl * (1 - wb) > .02) s += '<path d="' + fw + '" fill="url(#diagInk)" opacity="' + (wl * (1 - wb)).toFixed(2) + '"/>';
                if (wb > .02) s += '<path d="' + fw + '" fill="url(#crossInk)" opacity="' + wb.toFixed(2) + '"/>';
            }
            var nib = Math.min(1, Math.abs((TGT[key] != null ? TGT[key] : gd) - gd) / 6);
            if (nib > .02 && gd > .4) s += '<line ' + seg2(g, f0, f1, bf) + ' stroke="' + C.goldHi + '" stroke-width="' + f2(rule) + '" stroke-opacity="' + nib.toFixed(2) + '"/>';

            // the name, following the ring, drawn twice so the fill's edge slides through it
            if (words) {
                var ma = ((midA % 360) + 360) % 360, down = ma > 95 && ma < 245;
                var Rt = down ? Rc + cap / 2 : Rc - cap / 2, span = q.a1 - q.a0 - 2 * toDeg(1.5 * u, Rt);
                var pid = 'tp_' + id, arcLen = span * Math.PI / 180 * Rt;
                var wk = id;
                if (id === 'rep' && (WIDTH.rep || .6 * nameOf('rep').length) * fsz > arcLen * .94) wk = 'rep_short';
                var natural = (WIDTH[wk] || .6 * nameOf(wk).length) * fsz, fit = natural > arcLen * .94;
                var tp = down ? 'M' + P(Rt, q.a1) + 'A' + f2(Rt) + ' ' + f2(Rt) + ' 0 0 0 ' + P(Rt, q.a0) : 'M' + P(Rt, q.a0) + 'A' + f2(Rt) + ' ' + f2(Rt) + ' 0 0 1 ' + P(Rt, q.a1);
                var word = function (fill, extra) {
                    return '<text font-family="' + FONT + '" font-size="' + f2(fsz) + '" letter-spacing="' + f2(TRACK * fsz) + '" fill="' + fill + '" ' + (extra || '') + '>' +
                        '<textPath href="#' + pid + '" startOffset="50%" text-anchor="middle" ' + (fit ? 'textLength="' + f2(arcLen * .94) + '" lengthAdjust="spacingAndGlyphs"' : '') + '>' + esc(nameOf(wk)) + '</textPath></text>';
                };
                s += '<path id="' + pid + '" d="' + tp + '" fill="none"/><clipPath id="fc_' + id + '"><path d="' + fw + '"/></clipPath>' +
                    word(col) + (gd > .4 ? word(C.ink, 'clip-path="url(#fc_' + id + ')"') : '');
            }
            if (cq.e > .01) s += '<path d="' + arc(g, R1 - rule / 2, q.a0, q.a1) + '" fill="none" stroke="' + (goldRing ? col : (plain ? C.bad : satOf(C[id]))) + '" stroke-width="' + f2(rule) + '" stroke-opacity="' + cq.e.toFixed(2) + '"/>';

            // health and stamina: the core groove; gold core = gold groove, glint and time left
            var coreLow = 100, gold = false, gw = 0, emptyW = 0, kC = id + '_core', qc = { e: 0, p: 0 };
            if (core) {
                gold = c.gold > 0; var cool = gold ? sstep(4, 0, c.gold) : 1; gw = 1 - cool;
                var c0 = q.a0, c1 = q.a1, cf = c0 + (c1 - c0) * dc.core / 100, ghC = c0 + (c1 - c0) * (GH[kC] != null ? GH[kC] : dc.core) / 100;
                qc = cue(now, kC, dc.core < urgAt(id) && !gold); emptyW = sstep(3, .5, dc.core);
                var coreCol = mix(metal(midA), toneOf(id, dc.core, null), cool);
                s += '<path d="' + arc(g, rG, c0, c1) + '" fill="none" stroke="' + C.paper + '" stroke-opacity="' + (.22 * (1 - emptyW)).toFixed(3) + '" stroke-width="' + f2(gW) + '"/>';
                if (emptyW > .02) s += '<path d="' + arc(g, rG, c0, c1) + '" fill="none" stroke="' + C.bad + '" stroke-opacity="' + (.85 * emptyW).toFixed(2) + '" stroke-width="' + f2(gW) + '" stroke-dasharray="' + f2(1.6 * u) + ' ' + f2(2.4 * u) + '"/>';
                if (ghC > cf + .3) s += '<path d="' + arc(g, rG, cf, ghC) + '" fill="none" stroke="' + C.paper + '" stroke-opacity=".38" stroke-width="' + f2(gW) + '"/>';
                if (dc.core > .4) {
                    s += '<path d="' + arc(g, rG, c0, cf) + '" fill="none" stroke="' + coreCol + '" stroke-width="' + f2(gW + 1.68 * u * gw + .5 * u * qc.e) + '"/>';
                    if (gw > 0 && sh) {
                        var pos = nz0 + (nz1 - nz0) * sh.pos, w0 = sh.w * (nz1 - nz0);
                        [[2.6, .25], [1.5, .45], [.6, .9]].forEach(function (wo) {
                            var p0 = Math.max(c0, pos - wo[0] * w0 / 3), p1 = Math.min(cf, pos + wo[0] * w0 / 3);
                            if (p1 > p0) s += '<path d="' + arc(g, rG, p0, p1) + '" fill="none" stroke="' + C.goldHi + '" stroke-opacity="' + (wo[1] * sh.amp * gw).toFixed(2) + '" stroke-width="' + f2(gW) + '"/>';
                        });
                    }
                }
                if (gold) {
                    var intro = easeOut((now - (T.goldStart[id] != null ? T.goldStart[id] : -99)) / .8), frac = Math.min(1, c.gold / Math.max(1, c.goldMax)) * intro;
                    var e = c0 + (c1 - c0) * frac, gL = 2.4 * rule * tG, rT = R1 + 2.6 * u + (gL - 2.4 * rule) / 2, dash = frac < .25 ? 'stroke-dasharray="' + f2(2.4 * u) + ' ' + f2(2.2 * u) + '"' : '';
                    if (frac > .005) {
                        var bp = pt(g, rT, e), gc = mix(C.paper, metal(c0 + 30), gw);
                        s += '<path d="' + arc(g, rT, c0, e) + '" fill="none" stroke="' + C.ink + '" stroke-width="' + f2(gL + 2 * hair) + '" stroke-opacity=".8" stroke-linecap="round"/>' +
                            '<path d="' + arc(g, rT, c0, e) + '" fill="none" stroke="' + gc + '" stroke-width="' + f2(gL) + '" ' + dash + '/>' +
                            '<circle cx="' + f2(bp[0]) + '" cy="' + f2(bp[1]) + '" r="' + f2(Math.max(1.5 * mark, .5 * gL + .8 * rule)) + '" fill="' + gc + '" stroke="' + C.ink + '" stroke-width="' + f2(hair) + '"/>';
                    }
                }
                coreLow = gold ? 100 : dc.core;
            }

            // the picture: only while low (always, in the circles look)
            // a food's special effect (a gold core or ring): the section glows softly
            // and its picture comes out and breathes while it lasts
            var fx = core && (goldRing || gold), breath = fx ? .5 + .5 * Math.sin(now * Math.PI * 2 / 2.6) : 0;
            if (fx) {
                var fxIn = gold ? Math.max(gw, easeOut((now - (T.goldStart[id] != null ? T.goldStart[id] : -99)) / .8)) : 1;
                glow += '<path d="' + arc(g, Rb, q.a0, q.a1) + '" fill="none" stroke="' + C.goldHi + '" stroke-width="' + f2(t * 1.7) +
                    '" stroke-linecap="round" filter="url(#fxGlow)" opacity="' + ((.5 + .3 * breath) * fxIn).toFixed(3) + '"/>';
                // and a faint warm light over the section itself
                s += '<path d="' + wedge(q.a0, q.a1, R0, R1) + '" fill="' + C.goldHi + '" opacity="' + ((.08 + .1 * breath) * fxIn).toFixed(3) + '"/>';
            }
            var worst = Math.min(goldRing ? 100 : gd, coreLow);
            var want = (always || fx || worst < lowAt(id)) ? 1 : 0;
            VIS[id] = (VIS[id] != null ? VIS[id] : want) + (want - (VIS[id] != null ? VIS[id] : want)) * Math.min(1, dt * 7);
            if (Math.abs(VIS[id] - want) < .01) VIS[id] = want;
            var vis = VIS[id];
            if (vis > .01) {
                var urg = badW(id, worst), lowNow = worst < lowAt(id);
                // with the horse's band up, the player's own heart and bolt sit just outside it
                var dQ = (VIS.horse > .01 && (q.id === 'health' || q.id === 'stamina')) ? dR + (hW + G) * easeOut(VIS.horse) : dR;
                var lo = q.a0, hi = q.a1;
                if (vClear) {
                    var vx = vxAt(dQ);
                    if (hi > 360 - vx && lo < 360 - vx) hi = 360 - vx;
                    if (lo < 360 + vx && hi > 360 + vx) lo = 360 + vx;
                }
                var th0 = Math.max(lo, Math.min(hi, midA));
                var th = settle(g, { ic: ic, d: dQ, th: th0 }, lo, hi, u), xy = pt(g, dQ, th);
                var pulse = lowNow ? bump((now % 4.5) / 1.8) : 0;
                var sc = (.55 + .45 * easeOut(vis)) * (1 + .05 * pulse * (1 - urg) + .11 * urg * Math.max(cq.e, qc.e) + .07 * breath);
                var rim = fx ? metal(midA) : plain ? toneOf(id, worst, null, C.accent) : mix(satOf(C[id]), C.bad, urg);
                discs += disc(id, xy[0], xy[1], sc, vis, urg, rim, dv, plain || (core && emptyW > .5));
            }
        });

        // too cold or too hot: a snowflake or a sun just outside the ring,
        // between WATER and STANDING (where warmth used to be)
        var tw = S.temp.side ? 1 : 0;
        VIS.warm = (VIS.warm != null ? VIS.warm : tw) + (tw - (VIS.warm != null ? VIS.warm : tw)) * Math.min(1, dt * 7);
        if (Math.abs(VIS.warm - tw) < .01) VIS.warm = tw;
        if (VIS.warm > .01) {
            var side = S.temp.side || lastSide, how = Math.max(0, Math.min(1, S.temp.how || 0));
            lastSide = side;
            var wdeg = (n0 + nTop) / 2;
            var wth = settle(g, { ic: ic, d: dR, th: wdeg }, wdeg - 15, wdeg + 15, u), wxy = pt(g, dR, wth);
            var wurg = sstep(.4, .6, how), wp = bump((now % 4.5) / 1.8);
            var wsc = (.55 + .45 * easeOut(VIS.warm)) * (1 + .05 * wp * (1 - wurg) + .11 * wurg * (urgentBeat(now)));
            var wrim = side === 'cold' ? mix(C.coldLo, C.cold, wurg) : mix(C.warn, C.bad, wurg);
            discs += disc('warm', wxy[0], wxy[1], wsc, VIS.warm, wurg, wrim, side === 'cold' ? 0 : 100, false);
        }
        // the horse: a third of a circle outside the ring, round HEALTH and STAMINA,
        // tied to the ring at its ends and middle. Left half the horse's health,
        // right half its stamina; the band is the outer value, the fine line
        // along its inner edge the core. It sits where the little circles sit,
        // so Circle size and Circle distance move and size it too.
        var hw = S.horse && S.horse.on ? 1 : 0;
        VIS.horse = (VIS.horse != null ? VIS.horse : hw) + (hw - (VIS.horse != null ? VIS.horse : hw)) * Math.min(1, dt * 6);
        if (Math.abs(VIS.horse - hw) < .01) VIS.horse = hw;
        var horse = '';
        if (VIS.horse > .01 && S.horse && S.horse.health) {
            var hR = R1 + G + hW / 2, hIn = hR - hW / 2, hOut = hR + hW / 2;
            // a third of a circle, shortened so its end caps stay clear of the voice band
            var hcc = (nz0 + nz1) / 2, hgap = toDeg(2.2 * mark, dR);
            var half = voiceUp ? Math.min(60, 90 - 22.5 - toDeg(1.15 * vC + G + 1.3 * hC, hR)) : 60;
            var hv = VIS.horse, grow = easeOut(hv), hspan = half * (.35 + .65 * grow);
            var tie = function (deg) {
                var a = pt(g, R1 + .2 * u, deg), b = pt(g, hIn, deg);
                return '<path d="M' + f2(a[0]) + ' ' + f2(a[1]) + 'L' + f2(b[0]) + ' ' + f2(b[1]) + '" stroke="' + C.paper + '" stroke-opacity=".55" stroke-width="' + f2(1.4 * hair) + '" stroke-linecap="round"/>';
            };
            // the horse's level: how much of the band this horse has (100: all of it)
            var hreach = S.horse.reach != null ? Math.max(10, Math.min(100, S.horse.reach)) : 100;
            VIS.reach = VIS.reach != null && hv > .05 ? VIS.reach + (hreach - VIS.reach) * Math.min(1, dt * 3) : hreach;
            if (Math.abs(VIS.reach - hreach) < .1) VIS.reach = hreach;
            var hk = VIS.reach / 100;
            horse += '<g opacity="' + hv.toFixed(2) + '">';
            horse += tie(hcc - hspan + 1.5) + tie(hcc) + tie(hcc + hspan - 1.5);
            [['health', hcc - hgap / 2, hcc - hspan, -1], ['stamina', hcc + hgap / 2, hcc + hspan, 1]].forEach(function (pr) {
                var id = pr[0], from = pr[1], to = pr[2], dir = pr[3];
                var v = S.horse[id] || { ring: 0, core: 0 };
                var ring = Math.max(0, Math.min(100, v.ring)), coreV = Math.max(0, Math.min(100, v.core));
                var gRing = !!v.goldRing, gCore = !!v.goldCore;
                var anyGold = gRing || gCore;
                // only the part that is low warns: the band for the outer value, the line for the core
                var lo = ring < lowAt(id), coreLo = coreV < lowAt(id) && !gCore;
                var col = anyGold ? C.gold : plain ? C.accent : satOf(C[id]);
                if (lo && !anyGold) col = mix(col, C.bad, badW(id, ring));
                var aLo = Math.min(from, to), aHi = Math.max(from, to);
                var at = function (k) { return from + (to - from) * k; };
                var breathH = .5 + .5 * Math.sin(now * 2 * Math.PI / 2.6);
                // a stimulant or tonic: the gold glows behind the band while it lasts
                if (gRing || gCore) horse += '<path d="' + arc(g, hR, aLo, aHi) + '" fill="none" stroke="' + C.goldHi + '" stroke-width="' + f2(hW * 1.5) +
                    '" filter="url(#fxGlow)" opacity="' + (.35 + .25 * breathH).toFixed(3) + '"/>';
                // the track, with a fine rim either side
                horse += '<path d="' + wedge(aLo, aHi, hIn, hOut) + '" fill="' + C.ink + '" fill-opacity=".9"/>';
                horse += '<path d="' + arc(g, hOut + .3 * hair, aLo, aHi) + '" fill="none" stroke="' + C.paper + '" stroke-opacity=".5" stroke-width="' + f2(hair) + '"/>';
                horse += '<path d="' + arc(g, hIn - .3 * hair, aLo, aHi) + '" fill="none" stroke="' + C.paper + '" stroke-opacity=".5" stroke-width="' + f2(hair) + '"/>';
                // the outer value fills the band from the middle outwards
                var pulse = lo && !anyGold ? .75 + .25 * bump((now % 2.4) / 2.4) : 1;
                var e = at(hk * ring / 100), fw = ring > .5 ? wedge(Math.min(from, e), Math.max(from, e), hIn, hOut) : '';
                if (fw) horse += '<path d="' + fw + '" fill="' + col + '" fill-opacity="' + pulse.toFixed(2) + '"/>';
                // the core: a fine line along the inner edge, gold while a core is gold
                if (coreLo) {
                    // low: a brighter, thicker line that swells, in a dark groove as long as a full core
                    var cw = .24 * hc, cR = hIn + cw / 2, full = at(hk), cl = at(hk * coreV / 100);
                    var swell = (.72 + .28 * bump((now % 2.4) / 2.4)).toFixed(2), empty = coreV <= .5;
                    horse += '<path d="' + arc(g, cR, Math.min(from, full), Math.max(from, full)) + '" fill="none" stroke="' + C.ink + '" stroke-opacity=".85" stroke-width="' + f2(cw) + '"/>';
                    horse += '<path class="hcorelow" d="' + arc(g, cR, Math.min(from, empty ? full : cl), Math.max(from, empty ? full : cl)) + '" fill="none" stroke="' + mix(C.paper, C.bad, badW(id, coreV)) + '" stroke-opacity="' + swell + '" stroke-width="' + f2(.62 * cw) + '"' +
                        (empty ? ' stroke-dasharray="' + f2(1.6 * u) + ' ' + f2(2.4 * u) + '"' : '') + '/>';
                } else {
                    var ce = at(hk * (gCore ? 1 : coreV / 100));
                    horse += '<path d="' + arc(g, hIn + .04 * hB + .08 * hc, Math.min(from, ce), Math.max(from, ce)) + '" fill="none" stroke="' + (gCore ? C.goldHi : mix(col, C.ink, .45)) + '" stroke-width="' + f2(.16 * hc) + '"/>';
                }
                // HORSE HEALTH / HORSE STAMINA along the band, inverted under the fill
                if (words) {
                    var hm = (((aLo + aHi) / 2 % 360) + 360) % 360, hdown = hm > 95 && hm < 245;
                    // clear of the level's mark: the words sit in the longer part
                    var wa = at(hk < .5 ? hk : 0), wb2 = at(hk < .5 ? 1 : hk), wLo = Math.min(wa, wb2), wHi = Math.max(wa, wb2);
                    var hfs = (coreLo ? .6 : .66) * hT, hRw = hR + hMore / 2 + (coreLo ? .13 * hT : 0), Rt = hdown ? hRw + .36 * hfs : hRw - .36 * hfs;   // off a low core's groove
                    var hpid = 'htp_' + id, hlen = (wHi - wLo - 2 * toDeg((hk < .995 ? .35 : .8) * hW, Rt)) * Math.PI / 180 * Rt;
                    var hname = tr('horse_' + id, id === 'health' ? 'HORSE HEALTH' : 'HORSE STAMINA');
                    var hnat = (.6 * hname.length) * hfs * (1 + TRACK), hfit = hnat > hlen * .94;
                    var htp = hdown ? 'M' + P(Rt, wHi) + 'A' + f2(Rt) + ' ' + f2(Rt) + ' 0 0 0 ' + P(Rt, wLo) : 'M' + P(Rt, wLo) + 'A' + f2(Rt) + ' ' + f2(Rt) + ' 0 0 1 ' + P(Rt, wHi);
                    var hword = function (fill, extra) {
                        return '<text font-family="' + FONT + '" font-size="' + f2(hfs) + '" letter-spacing="' + f2(TRACK * hfs) + '" fill="' + fill + '" ' + (extra || '') + '>' +
                            '<textPath href="#' + hpid + '" startOffset="50%" text-anchor="middle" ' + (hfit ? 'textLength="' + f2(hlen * .94) + '" lengthAdjust="spacingAndGlyphs"' : '') + '>' + esc(hname) + '</textPath></text>';
                    };
                    horse += '<path id="' + hpid + '" d="' + htp + '" fill="none"/>' + hword(col);
                    if (fw) horse += '<clipPath id="hfc_' + id + '"><path d="' + fw + '"/></clipPath>' + hword(C.ink, 'clip-path="url(#hfc_' + id + ')"');
                }
                // not fully trained: a white mark where this horse's bar ends
                if (hk < .995) {
                    var mk = at(hk), mw = toDeg(.09 * hW, hR);
                    horse += '<path class="hreach" d="' + wedge(mk - 2 * mw, mk + 2 * mw, hIn, hOut) + '" fill="' + C.ink + '"/>' +
                        '<path d="' + wedge(mk - mw, mk + mw, hIn, hOut) + '" fill="' + C.paper + '"/>';
                }
                // its sign at the far end: a small heart or bolt in a dark cap
                var cap = pt(g, hR, to + dir * toDeg(.55 * hC, hR)), cr = .62 * hC;
                horse += '<circle cx="' + f2(cap[0]) + '" cy="' + f2(cap[1]) + '" r="' + f2(cr) + '" fill="' + C.ink + '" stroke="' + col + '" stroke-width="' + f2(1.2 * hair) + '"/>';
                horse += '<g transform="translate(' + f2(cap[0]) + ' ' + f2(cap[1]) + ') scale(' + (cr * .72 / 11.6).toFixed(3) + ')">' + glyph(id, 100, C.paper, C.ink) + '</g>';
            });
            horse += '</g>';
        }
        // the voice: an eighth of a circle on top, outside the ring and tied to it.
        // Three notches for the voice range (whisper, normal, shouting), filled up
        // to the one in use; the whole band turns green while you speak.
        var voice = '';
        var vt = S.voice && S.voice.on && S.voice.talk ? 1 : 0;
        VIS.talk = (VIS.talk != null ? VIS.talk : vt) + (vt - (VIS.talk != null ? VIS.talk : vt)) * Math.min(1, dt * 10);
        if (S.voice && S.voice.on && shown('voice')) {
            var vR = R1 + G + vW / 2, vIn = vR - vW / 2, vOut = vR + vW / 2;
            var v0 = -22.5, v1 = 22.5, n = Math.max(1, S.voice.n || 3), idx = Math.max(1, Math.min(n, S.voice.idx || 2));
            var tk2 = VIS.talk, base = plain ? C.accent : C.paper;
            var vcol = mix(base, C.talk, tk2);
            var vtie = function (deg) {
                var a = pt(g, R1 + .2 * u, deg), b = pt(g, vIn, deg);
                return '<path d="M' + f2(a[0]) + ' ' + f2(a[1]) + 'L' + f2(b[0]) + ' ' + f2(b[1]) + '" stroke="' + C.paper + '" stroke-opacity=".55" stroke-width="' + f2(1.4 * hair) + '" stroke-linecap="round"/>';
            };
            voice += vtie(v0 + 2) + vtie(v1 - 2);
            if (tk2 > .01) voice += '<path d="' + arc(g, vR, v0, v1) + '" fill="none" stroke="' + C.talk + '" stroke-width="' + f2(vW * 1.4) + '" filter="url(#fxGlow)" opacity="' + (.45 * tk2).toFixed(3) + '"/>';
            voice += '<path d="' + wedge(v0, v1, vIn, vOut) + '" fill="' + C.ink + '" fill-opacity=".92"/>';
            voice += '<path d="' + arc(g, vOut + .3 * hair, v0, v1) + '" fill="none" stroke="' + C.paper + '" stroke-opacity=".5" stroke-width="' + f2(hair) + '"/>';
            voice += '<path d="' + arc(g, vIn - .3 * hair, v0, v1) + '" fill="none" stroke="' + C.paper + '" stroke-opacity=".5" stroke-width="' + f2(hair) + '"/>';
            // the notches, left to right: one per voice range
            var ng = toDeg(1.2 * mark, vR), nsp = (v1 - v0 - ng * (n + 1)) / n, fills = '';
            for (var k = 0; k < n; k++) {
                var a0 = v0 + ng + k * (nsp + ng), a1 = a0 + nsp, on = k < idx;
                var w = wedge(a0, a1, vIn + .14 * vW, vOut - .14 * vW);
                voice += '<path d="' + w + '" fill="' + (on ? vcol : C.paper) + '" fill-opacity="' + (on ? (.55 + .45 * tk2).toFixed(2) : '.12') + '"/>';
                if (on) fills += w;
            }
            // the range's name along the band, inverted under the filled notches
            if (words && S.voice.name) {
                var vfs = .66 * vW, Rv = vR - .36 * vfs, vlen = (v1 - v0 - 2 * ng) * Math.PI / 180 * Rv;
                var vname = String(tr('voice_' + String(S.voice.name).toLowerCase(), S.voice.name)).toUpperCase();
                // a word a little wider than the middle notch is made small enough to stay inside it
                var vmid = nsp * .92 * Math.PI / 180 * Rv, vnat = wide(vname) * vfs;
                if (n === 3 && vnat > vmid && vnat < vmid * 1.4) { vfs *= vmid / vnat; Rv = vR - .36 * vfs; vnat = vmid; }
                var vfit = vnat > vlen * .94;
                var vword = function (fill, extra) {
                    return '<text font-family="' + FONT + '" font-size="' + f2(vfs) + '" letter-spacing="' + f2(TRACK * vfs) + '" fill="' + fill + '" ' + (extra || '') + '>' +
                        '<textPath href="#vtp" startOffset="50%" text-anchor="middle" ' + (vfit ? 'textLength="' + f2(vlen * .94) + '" lengthAdjust="spacingAndGlyphs"' : '') + '>' + esc(vname) + '</textPath></text>';
                };
                voice += '<path id="vtp" d="M' + P(Rv, v0) + 'A' + f2(Rv) + ' ' + f2(Rv) + ' 0 0 1 ' + P(Rv, v1) + '" fill="none"/>' + vword(C.paper);
                if (fills) voice += '<clipPath id="vfc"><path d="' + fills + '"/></clipPath>' + vword(C.ink, 'clip-path="url(#vfc)"');
            }
            // the microphone in a small cap at the left end
            var vcap = pt(g, vR, v0 - toDeg(.6 * vC, vR)), vcr = .6 * vC;
            voice += '<circle cx="' + f2(vcap[0]) + '" cy="' + f2(vcap[1]) + '" r="' + f2(vcr) + '" fill="' + C.ink + '" stroke="' + vcol + '" stroke-width="' + f2(1.2 * hair) + '"/>';
            voice += '<g transform="translate(' + f2(vcap[0]) + ' ' + f2(vcap[1]) + ') scale(' + (vcr * .72 / 11.6).toFixed(3) + ')">' + glyph('mic', 100, mix(C.paper, C.talk, tk2), C.ink) + '</g>';
            if (S.voice.radio) {
                var rcap = pt(g, vR, v1 + toDeg(.6 * vC, vR));
                voice += '<circle cx="' + f2(rcap[0]) + '" cy="' + f2(rcap[1]) + '" r="' + f2(vcr * .55) + '" fill="' + C.talk + '"/>';
            }
        }
        return glow + s + horse + voice + discs;
    }
    var lastSide = 'cold';
    function urgentBeat(now) { return bump((now % 4.5) / 1.8); }
    function esc(t) { return String(t).replace(/[&<>"]/g, function (ch) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[ch]; }); }

    // ── patterns, redrawn only when the size or colours change ─────────
    var bgKey = '';
    function drawDefs(g) {
        var k = f2(g.r) + '|' + C.ink + C.paper;
        if (k === bgKey) return; bgKey = k;
        var u = g.r / 106, p = function (n) { return (n * u).toFixed(2); };
        document.getElementById('defs').innerHTML =
            '<filter id="fxGlow" x="-50%" y="-50%" width="200%" height="200%"><feGaussianBlur stdDeviation="' + p(3) + '"/></filter>' +
            '<pattern id="hatch" width="3" height="' + p(2.4) + '" patternUnits="userSpaceOnUse"><path d="M0 .6H3" stroke="' + C.paper + '" stroke-width="' + p(.5) + '" opacity=".24"/></pattern>' +
            '<pattern id="hatchDark" width="3" height="' + p(2.2) + '" patternUnits="userSpaceOnUse"><path d="M0 .6H3" stroke="' + C.ink + '" stroke-width="' + p(.6) + '" opacity=".35"/></pattern>' +
            '<pattern id="diagInk" width="' + p(3.2) + '" height="' + p(3.2) + '" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><path d="M0 .6H' + p(3.2) + '" stroke="' + C.ink + '" stroke-width="' + p(.7) + '" opacity=".5"/></pattern>' +
            '<pattern id="crossInk" width="' + p(3.2) + '" height="' + p(3.2) + '" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><path d="M0 .6H' + p(3.2) + 'M.6 0V' + p(3.2) + '" stroke="' + C.ink + '" stroke-width="' + p(.7) + '" opacity=".55"/></pattern>';
    }

    var svg = document.getElementById('svg'), ringEl = document.getElementById('ring'), hudEl = document.getElementById('hud');
    var lastGeo = null;
    function resize() {
        var w = window.innerWidth || 1920, h = window.innerHeight || 1080;
        W = 1080 * w / h;
        svg.setAttribute('viewBox', '0 0 ' + f2(W) + ' 1080');
        dirty = true;
    }
    var SAMPLE = { thorse: 0, tgold: 0 };          // until when each sample shows
    function goldOf(c) { return c.gold > 0 ? c : { ring: c.ring, core: c.core, goldRing: c.goldRing, gold: 20, goldMax: 30 }; }
    function render(now) {
        var g = mapGeo();
        lastGeo = g;
        drawDefs(g);
        // the settings screen: a line being set that is not on the ring just now is shown as a sample
        var h0 = S.horse, c0 = S.cores, open = !setEl.classList.contains('hidden');
        if (open && now < SAMPLE.thorse && !(h0 && h0.on)) S.horse = { on: true, health: { ring: 85, core: 70 }, stamina: { ring: 90, core: 40 } };
        if (open && now < SAMPLE.tgold) S.cores = { health: goldOf(c0.health), stamina: goldOf(c0.stamina) };
        try { ringEl.innerHTML = drawHUD(g, now); } finally { S.horse = h0; S.cores = c0; }
        placeToast(g);
    }

    // ── one clock drives every motion ──────────────────────────────────
    var last = performance.now() / 1000, dirty = true;
    window.__clock = null;
    function frame(ms) {
        var real = ms / 1000, dt = Math.min(.1, real - last); last = real;
        var now = window.__clock != null ? window.__clock : real;
        var busy = false;
        if (!S.away && PREFS.show !== false) {
            ['health', 'stamina'].forEach(function (id) {
                var c = S.cores[id];
                if (c.gold > 0 && window.__clock == null) c.gold = Math.max(0, c.gold - dt);
                busy = ease1(D.cores[id], 'ring', c.ring, id + '_ring', id, now, dt) || busy;
                busy = ease1(D.cores[id], 'core', c.core, id + '_core', id, now, dt) || busy;
                if (c.gold > 0 || c.goldRing) busy = true;
            });
            NEEDS.forEach(function (id) { busy = ease1(D.v, id, S.v[id], 'n_' + id, id, now, dt) || busy; });
            var recent = Object.keys(T).some(function (o) { return Object.keys(T[o]).some(function (k) { return now - T[o][k] < 3; }); });
            var urgent = Object.keys(prevLvl).some(function (k) { return prevLvl[k] !== 'ok'; }) || !!S.temp.side;
            var sample = now < Math.max(SAMPLE.thorse, SAMPLE.tgold) + 1;
            if (busy || dirty || sample || recent || urgent || lk().always || (S.horse && S.horse.on) || (S.voice && (S.voice.talk || VIS.talk > .01)) || window.__clock != null) { render(now); dirty = false; }
        }
        requestAnimationFrame(frame);
    }

    function setAway() {
        hudEl.classList.toggle('is-away', !!S.away || PREFS.show === false);
    }

    // ── the game's messages ────────────────────────────────────────────
    function setCores(cores) {
        ['health', 'stamina'].forEach(function (id) {
            var n = cores && cores[id]; if (!n) return;
            var c = S.cores[id];
            var gold = Math.max(0, Number(n.gold) || 0);
            if (gold > 0 && !(c.gold > 0)) T.goldStart[id] = performance.now() / 1000;
            if (n.goldRing && !c.goldRing) T.goldStart[id] = performance.now() / 1000;
            c.ring = clamp(n.ring); c.core = clamp(n.core);
            c.goldRing = !!n.goldRing;
            // the game's timer is the truth; small differences are left to our own count
            if (Math.abs(gold - c.gold) > 1.5 || gold === 0) c.gold = gold;
            c.goldMax = Math.max(1, Number(n.goldMax) || gold || 30);
        });
    }
    function clamp(v) { v = Number(v); return isNaN(v) ? 0 : Math.max(0, Math.min(100, v)); }

    var toastEl = document.getElementById('toast'), toastTimer = null;
    function toast(text) {
        toastEl.textContent = text;
        toastEl.classList.add('is-on');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(function () { toastEl.classList.remove('is-on'); }, 4500);
        if (lastGeo) placeToast(lastGeo);
    }
    function placeToast(g) {
        // bottom middle of the screen, clear of the ring
        var k = (window.innerHeight || 1080) / 1080;
        toastEl.style.left = '50%';
        toastEl.style.bottom = Math.round(70 * k) + 'px';
    }

    window.addEventListener('message', function (ev) {
        var d = ev.data || {};
        switch (d.action) {
            case 'config':
                ['look', 'lookLocked', 'healthStamina', 'low', 'urgent', 'partLow', 'partUrgent', 'scale', 'offsetX', 'offsetY', 'ultrawide', 'keepClear', 'radius', 'map', 'names', 'defaults', 't']
                    .forEach(function (k) { if (d[k] !== undefined && d[k] !== null) CFG[k] = d[k]; });
                if (!Array.isArray(CFG.keepClear)) CFG.keepClear = [];
                applyWords();
                if (document.fonts && document.fonts.status === 'loaded') measure();
                dirty = true;
                break;
            case 'prefs':
                setPrefs(d.prefs);
                break;
            case 'state':
                if (d.v) NEEDS.forEach(function (id) { if (d.v[id] != null) S.v[id] = clamp(d.v[id]); });
                if (d.cores) setCores(d.cores);
                if (d.horse !== undefined) S.horse = d.horse || { on: false };
                if (d.voice !== undefined) S.voice = d.voice || { on: false };
                if (d.temp !== undefined) S.temp = d.temp || { side: null, how: 0 };
                if (d.mapType) S.mapType = d.mapType;
                if (d.away !== undefined) { S.away = !!d.away; setAway(); }
                dirty = true;
                break;
            case 'away':
                S.away = !!d.away; setAway(); dirty = true;
                break;
            case 'toast':
                if (d.text) toast(String(d.text));
                break;
            case 'staff':
                STAFF.staff = !!d.staff; STAFF.god = !!d.god;
                var gr = document.getElementById('godRow');
                if (gr) gr.hidden = !STAFF.staff;
                drawSettings();
                break;
            case 'settings':
                if (d.prefs) setPrefs(d.prefs);
                openSettings(d.open !== false);
                break;
        }
    });

    // ── the settings screen ────────────────────────────────────────────
    var MAPS = ['auto', 'normal', 'big'];
    var setEl = document.getElementById('settings');
    function tr(key, fb) { return (CFG.t && CFG.t[key]) || fb; }
    function applyWords() {
        document.querySelectorAll('[data-t]').forEach(function (el) {
            var v = CFG.t && CFG.t[el.getAttribute('data-t')];
            if (v) el.textContent = v;
        });
        drawSettings();
    }
    function setPrefs(p) {
        if (!p || typeof p !== 'object') return;
        PREFS.look = lookCode(p.look);
        PREFS.map = MAPS.indexOf(p.map) >= 0 ? p.map : 'auto';
        PREFS.size = Math.max(70, Math.min(150, Number(p.size) || 100));
        PREFS.x = Math.max(-200, Math.min(200, Number(p.x) || 0));
        PREFS.y = Math.max(-200, Math.min(200, Number(p.y) || 0));
        PREFS.show = p.show !== false;
        PREFS.hide = Array.isArray(p.hide) ? p.hide.filter(function (x) { return PARTS.indexOf(x) >= 0; }) : [];
        PREFS.csize = Math.max(60, Math.min(160, Number(p.csize) || 100));
        PREFS.cdist = Math.max(-6, Math.min(20, Number(p.cdist) || 0));
        PREFS.thick = Math.max(60, Math.min(160, Number(p.thick) || 100));
        PREFS.sat = Math.max(0, Math.min(150, p.sat == null || isNaN(Number(p.sat)) ? 100 : Number(p.sat)));
        Object.keys(THICK).forEach(function (k) { PREFS[k] = inThick(k, p[k]); });
        setAway();
        drawSettings();
        dirty = true;
    }
    function drawSettings() {
        var L3 = lk();
        var val = {
            lw: tr(L3.words ? 'on_on' : 'on_off', L3.words ? 'On' : 'Off'),
            lc: tr(L3.colours ? 'on_on' : 'on_off', L3.colours ? 'On' : 'Off'),
            la: L3.always ? tr('look_always', 'Always') : tr('look_low', 'When low'),
            map: tr('map_' + PREFS.map, PREFS.map),
            size: PREFS.size + '%',
            x: (PREFS.x > 0 ? '+' : '') + PREFS.x,
            y: (PREFS.y > 0 ? '+' : '') + PREFS.y,
            show: PREFS.show ? tr('show_on', 'Shown') : tr('show_off', 'Hidden'),
            csize: PREFS.csize + '%',
            cdist: (PREFS.cdist > 0 ? '+' : '') + PREFS.cdist,
            thick: PREFS.thick + '%',
            sat: PREFS.sat + '%',
            god: STAFF.god ? tr('god_on', 'Locked full') : tr('on_off', 'Off')
        };
        Object.keys(THICK).forEach(function (k) { val[k] = PREFS[k] + '%'; });
        setEl.querySelectorAll('.part').forEach(function (b) { b.classList.toggle('is-off', !shown(b.getAttribute('data-part'))); });
        setEl.querySelectorAll('.switch').forEach(function (sw) {
            var key = sw.getAttribute('data-key');
            sw.querySelector('span').textContent = val[key];
            var locked = (key === 'lw' || key === 'lc' || key === 'la') && CFG.lookLocked;
            sw.querySelectorAll('button').forEach(function (b) { b.disabled = locked; });
            if (locked) sw.querySelector('span').textContent = val[key] + ' · ' + tr('set_locked', 'Chosen by the server');
        });
    }
    function cycle(list, cur, step) { var i = list.indexOf(cur); if (i < 0) i = 0; return list[(i + step + list.length) % list.length]; }
    var STAFF = { staff: false, god: false };
    function step(key, dir) {
        if (key === 'god') { if (STAFF.staff) post('god', { on: !STAFF.god }); return; }
        var flip = { lw: 0, lc: 1, la: 2 }[key];
        if (flip != null) {
            if (CFG.lookLocked) return;
            var c = look().split(''), on = 'WCA'[flip];
            c[flip] = c[flip] === on ? '-' : on;
            PREFS.look = c.join('');
        }
        else if (key === 'map') PREFS.map = cycle(MAPS, PREFS.map, dir);
        else if (key === 'size') PREFS.size = Math.max(70, Math.min(150, PREFS.size + 5 * dir));
        else if (key === 'x') PREFS.x = Math.max(-200, Math.min(200, PREFS.x + 2 * dir));
        else if (key === 'y') PREFS.y = Math.max(-200, Math.min(200, PREFS.y + 2 * dir));
        else if (key === 'show') PREFS.show = !PREFS.show;
        else if (key === 'csize') PREFS.csize = Math.max(60, Math.min(160, PREFS.csize + 10 * dir));
        else if (key === 'cdist') PREFS.cdist = Math.max(-6, Math.min(20, PREFS.cdist + dir));
        else if (key === 'thick') PREFS.thick = Math.max(60, Math.min(160, PREFS.thick + 10 * dir));
        else if (key === 'sat') PREFS.sat = Math.max(0, Math.min(150, PREFS.sat + 10 * dir));
        else if (THICK[key]) {
            PREFS[key] = inThick(key, PREFS[key] + THICK[key][2] * dir);
            var clock = window.__clock != null ? window.__clock : performance.now() / 1000;
            if (key === 'tgold') {
                if (!(SAMPLE.tgold > clock)) ['health', 'stamina'].forEach(function (id) { if (!(S.cores[id].gold > 0)) T.goldStart[id] = clock; });
                SAMPLE.tgold = clock + 6;
            } else if (key === 'thorse' || key === 'thcore') SAMPLE.thorse = clock + 6;
        }
        setAway(); drawSettings(); dirty = true;
        post('prefs', PREFS);
    }
    setEl.querySelectorAll('.switch').forEach(function (sw) {
        sw.querySelectorAll('button').forEach(function (b) {
            b.addEventListener('click', function () { step(sw.getAttribute('data-key'), Number(b.getAttribute('data-step'))); });
        });
    });
    // which parts are on the ring: one button each, lit when shown
    setEl.querySelectorAll('.part').forEach(function (b) {
        var id = b.getAttribute('data-part');
        if (CFG.names && CFG.names[id]) b.textContent = CFG.names[id];
        b.addEventListener('click', function () {
            var h = (PREFS.hide || []).slice(), i = h.indexOf(id);
            if (i >= 0) h.splice(i, 1); else h.push(id);
            PREFS.hide = h;
            drawSettings(); dirty = true; post('prefs', PREFS);
        });
    });
    function openSettings(on) {
        setEl.classList.toggle('hidden', !on);
        if (on) drawSettings();
    }
    function close() { openSettings(false); post('close', {}); }
    document.getElementById('set-x').addEventListener('click', close);
    document.getElementById('set-close').addEventListener('click', close);
    document.getElementById('set-reset').addEventListener('click', function () {
        setPrefs(CFG.defaults || {});          // what the server gives a new player
        post('prefs', PREFS);
    });
    window.addEventListener('keydown', function (e) {
        if (setEl.classList.contains('hidden')) return;
        if (e.key === 'Escape' || e.key === 'Backspace') close();
    });

    // ── start ──────────────────────────────────────────────────────────
    window.addEventListener('resize', resize);
    window.addEventListener('poggy:theme', readColours);
    window.addEventListener('poggy:scale', resize);
    readColours(); resize();
    if (document.fonts) document.fonts.load('20px "Poggy Ring Slab"').then(measure, measure);
    requestAnimationFrame(frame);
    post('ready', {});

    // for screenshots: jump straight to the values with no easing
    window.__settle = function () {
        Object.assign(D.v, S.v);
        ['health', 'stamina'].forEach(function (id) { D.cores[id].ring = S.cores[id].ring; D.cores[id].core = S.cores[id].core; });
        for (var k in GH) delete GH[k];
        for (var j in VIS) delete VIS[j];
        dirty = true;
    };
    window.__S = S; window.__CFG = CFG; window.__PREFS = PREFS;
})();
