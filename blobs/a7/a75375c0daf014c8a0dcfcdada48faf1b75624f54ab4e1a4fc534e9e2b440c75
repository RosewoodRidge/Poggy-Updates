// Poggy's Trains: the conductor's instruments, the station conductor's window, messages.
// Everything comes from the game as { action, data }; see client/cl_ui.lua and cl_conductor.lua.
(function () {
    'use strict';
    var $ = function (id) { return document.getElementById(id); };
    var RES = typeof GetParentResourceName === 'function' ? GetParentResourceName() : 'poggy_trains';
    var T = {}, top = 34, run = null, runAt = 0, drive = {}, screen = null, tab = 'take', pick = null, sure = false, moveKey = 'K';

    function post(name, body) {
        return fetch('https://' + RES + '/' + name, { method: 'POST', body: JSON.stringify(body || {}) });
    }
    function esc(s) {
        return String(s == null ? '' : s).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; });
    }
    function fill(t) {
        var a = [].slice.call(arguments, 1);
        return String(t || '').replace(/%[sd]/g, function () { return a.shift(); });
    }
    function clock(s) { s = Math.max(0, Math.ceil(s)); return Math.floor(s / 60) + ':' + ('0' + s % 60).slice(-2); }
    function money(n) { return '$' + Number(n || 0).toFixed(2); }
    function dist(m) {
        if (m == null) return '';
        return m >= 400 ? (m / 1609.34).toFixed(1) + ' mi' : Math.max(0, Math.round(m * 1.0936 / 10) * 10) + ' yd';
    }
    function mins(s) { return s < 60 ? T.under_min : fill(T.about, fill(T.min, Math.round(s / 60))); }
    function since() { return (Date.now() - runAt) / 1000; }
    // only touch the page when something changed: this runs several times a second
    function set(el, prop, v) { if (el['_' + prop] !== v) { el['_' + prop] = v; el[prop] = v; } }

    var map = window.TrainMap(esc);      // map.js
    var coal = window.TrainCoal(esc, fill, post);      // coal.js
    var level = window.TrainBalance(esc, sound, money);  // balance.js

    // ── where the run stands ─────────────────────────────────────────
    function status() {
        var r = run, s = since();
        if (r.away != null) return { k: 'away', word: T.away, left: r.away - s, of: r.awayMax || Math.max(300, r.away), tone: 'is-hot' };
        if (r.recall != null) return { k: 'recall', word: T.called_in, left: r.recall - s, of: 300, tone: 'is-hot' };
        if (r.free) return { k: 'free', word: T.free, left: 0, of: 1, tone: 'is-good' };
        if (r.paused) return { k: 'paused', word: T.paused, left: r.pauseLeft - s, of: r.pauseMax, tone: r.pauseLeft - s < 60 ? 'is-hot' : 'is-warn' };
        if (r.phase === 'station' && r.dwell - s > 0) return { k: 'boarding', word: r.cargo ? T.unloading : T.boarding, left: r.dwell - s, of: r.cargo ? Math.max(480, r.dwell) : 60, tone: '' };
        if (r.leg == null) return { k: 'ready', word: T.ready, left: 0, of: 1, tone: 'is-good' };
        var left = r.leg - s;
        return { k: 'leg', word: r.phase === 'station' ? T.ready : T.time_left, left: left, of: r.legTotal || left, tone: left < 120 ? 'is-hot' : r.phase === 'station' ? 'is-good' : '' };
    }

    // ── faces ────────────────────────────────────────────────────────
    var SWEEP = 250, FULL = 40;
    function ang(v) { return -SWEEP / 2 + SWEEP * Math.min(v, FULL) / FULL; }
    function pt(a, r) { a = (a - 90) * Math.PI / 180; return (r * Math.cos(a)).toFixed(2) + ' ' + (r * Math.sin(a)).toFixed(2); }
    function arc(a, b, r) { return 'M' + pt(a, r) + 'A' + r + ' ' + r + ' 0 ' + (b - a > 180 ? 1 : 0) + ' 1 ' + pt(b, r); }

    function drawFaces() {
        FULL = Math.max(20, Math.ceil((top + 3) / 10) * 10);
        var s = '<path id="d-ok" class="f-ok" stroke-width="4"></path><path id="d-over" class="f-over" stroke-width="6"></path>';
        for (var v = 0; v <= FULL; v += 5) {
            var a = ang(v), big = v % 10 === 0;
            s += '<path class="f-tick" stroke-width="' + (big ? 1.8 : 1) + '" d="M' + pt(a, 46) + 'L' + pt(a, big ? 38 : 41.5) + '"></path>';
            if (big) { var p = pt(a, 30).split(' '); s += '<text class="f-num" font-size="9.5" x="' + p[0] + '" y="' + (+p[1] + 3.4) + '">' + v + '</text>'; }
        }
        s += '<text id="d-num" class="f-big" font-size="15" y="33"></text><text class="f-unit" font-size="6.5" y="41">' + esc(T.mph) + '</text>';
        $('dial').innerHTML = s;
        // these two turn as whole pictures: smooth, and nothing under them is drawn again
        $('want').innerHTML = '<path class="f-want" d="M0 -39L-3.4 -47.5L3.4 -47.5Z"></path>';
        $('needle').innerHTML = '<path class="f-needle" d="M-1.9 7L-.5 -37L.5 -37L1.9 7Z"></path><circle class="f-hub" r="4.6"></circle>';

        s = '<path id="w-wedge" class="f-wedge"></path>';
        for (var i = 0; i < 60; i += 5) s += '<path class="f-tick" stroke-width="' + (i % 15 ? 1.3 : 2.6) + '" d="M' + pt(i * 6, 46) + 'L' + pt(i * 6, i % 15 ? 41 : 38) + '"></path>';
        $('watch').innerHTML = s + '<text id="w-num" class="f-big" font-size="22" y="8"></text>';

        var L = 'M0 38L0 12C0 -8 -22 -8 -22 -26', R = 'M0 38L0 12C0 -8 22 -8 22 -26';
        $('plate').innerHTML = '<path id="p-left" class="t-rail" d="' + L + '"></path><path id="p-right" class="t-rail" d="' + R + '"></path>'
            + '<path id="p-lh" class="t-head" d="M-22 -40L-31 -25L-13 -25Z"></path><path id="p-rh" class="t-head" d="M22 -40L31 -25L13 -25Z"></path>';
        $('zero').style.top = slotY(0) + '%';
        ['d-ok', 'd-over', 'd-num', 'w-wedge', 'w-num', 'p-left', 'p-right', 'p-lh', 'p-rh'].forEach(function (id) { $(id)._k = {}; });
    }
    function attr(id, name, v) { var e = $(id); if (e._k[name] !== v) { e._k[name] = v; e.setAttribute(name, v); } }
    // the lever: forward is up, and the lowest fifth of the slot is reverse
    function slotY(v) { return v >= 0 ? 74 - 66 * Math.min(1, v / top) : 74 + 19 * Math.min(1, -v / 11); }

    // ── the needle and the lever ─────────────────────────────────────
    // The game sends where they should be 20 times a second; they glide there on every frame.
    var LEVER = { wide: 8.32, tall: 7.0 };              // the slot's height on each board, em
    var goal = { v: 0, w: 0 }, eye = { v: 0, w: 0 }, nowAt = 0, frameAt = 0, rolling = false, shown = 0;
    function put(id, v) { var e = $(id); if (e._t !== v) { e._t = v; e.style.transform = v; } }
    function paint() {
        put('needle', 'rotate(' + ang(Math.abs(eye.v)).toFixed(2) + 'deg)');
        put('want', 'rotate(' + ang(Math.abs(eye.w)).toFixed(2) + 'deg)');
        put('handle', 'translateY(' + (slotY(eye.w) / 100 * LEVER[look.board]).toFixed(3) + 'em) translateY(-50%)');
        var v = Math.abs(eye.v);
        if (Math.abs(v - shown) > .6 || v < .3) shown = Math.round(v);   // no flicker between two numbers
        set($('d-num'), 'textContent', String(shown));
    }
    // the dashboard is up in the cab, and for the second of two conductors anywhere on the train
    function board() { return !!(drive.inCab || drive.riding); }
    function glide(t) {
        if (!run || !board()) { rolling = false; return; }
        var dt = Math.min(.1, Math.max(0, (t - frameAt) / 1000));
        frameAt = t;
        eye.v += (goal.v - eye.v) * (1 - Math.exp(-dt / .14));
        eye.w += (goal.w - eye.w) * (1 - Math.exp(-dt / .08));
        paint();
        requestAnimationFrame(glide);
    }
    function roll() {
        if (rolling || !run || !board()) return;
        rolling = true;
        eye.v = goal.v; eye.w = goal.w; frameAt = performance.now();
        paint();
        requestAnimationFrame(glide);
    }

    // ── where the player keeps it ────────────────────────────────────
    // Kept as the distance to the nearest two edges, in parts of the screen: it fits any screen, and
    // the small card out of the cab hugs the same corner.
    // Which board, how big, and whether the keys are shown under it are kept with the place.
    var spot = null, look = { board: 'tall', size: 1, keys: true, map: true }, first = look, moving = false, movingAt = 0, grab = null;
    function readSpot(t) {
        try { var s = JSON.parse(t); return s && isFinite(s.x) && isFinite(s.y) && s.x !== null && s.y !== null ? { r: !!s.r, b: !!s.b, x: +s.x, y: +s.y } : null; } catch (e) { return null; }
    }
    function readLook(t) {
        var l = { board: first.board, size: first.size, keys: first.keys, map: first.map };
        try {
            var s = JSON.parse(t) || {};
            if (s.board === 'tall' || s.board === 'wide') l.board = s.board;
            if (s.size >= .6 && s.size <= 1.6) l.size = +s.size;
            if (typeof s.keys === 'boolean') l.keys = s.keys;
            if (typeof s.map === 'boolean') l.map = s.map;
        } catch (e) { /* nothing kept yet */ }
        return l;
    }
    function dress() {
        var h = $('hud');
        h.classList.toggle('is-tall', look.board === 'tall'); h.classList.toggle('is-wide', look.board !== 'tall'); h.classList.toggle('no-keys', !look.keys);
        h.style.setProperty('--size', look.size);
        if (look.board && $('handle')) paint();
        map.want(look.map);
    }
    function keep() {
        var o = { board: look.board, size: look.size, keys: look.keys, map: look.map };
        if (spot) for (var k in spot) o[k] = spot[k];
        post('moved', { spot: JSON.stringify(o) });
    }
    function place() {
        var h = $('hud'), st = h.style;
        coal.side(spot ? spot.r : !/at-(top|bottom)-left/.test(h.className));
        if (!spot) { st.left = st.right = st.top = st.bottom = ''; map.place(); return; }
        var x = Math.max(0, Math.min(spot.x, 1 - h.offsetWidth / window.innerWidth)), y = Math.max(0, Math.min(spot.y, 1 - h.offsetHeight / window.innerHeight));
        st.left = spot.r ? 'auto' : x * 100 + '%'; st.right = spot.r ? x * 100 + '%' : 'auto';
        st.top = spot.b ? 'auto' : y * 100 + '%'; st.bottom = spot.b ? y * 100 + '%' : 'auto';
        map.place();
    }
    function setMoving(on) {
        moving = on; movingAt = Date.now(); grab = null;
        document.body.classList.toggle('is-moving', on);
        $('mover').classList.toggle('hidden', !on);
        if (on) drawMover();
    }
    function drawMover() {
        var row = function (id, label, text) {
            return '<div class="mv"><span>' + esc(label) + '</span><button data-look="' + id + '" data-by="-1">◄</button><b>' + esc(text) + '</b><button data-look="' + id + '" data-by="1">►</button></div>';
        };
        $('mover').innerHTML = '<h2>' + esc(T.move_title) + '</h2><p>' + esc(T.move_how) + '</p>'
            + row('board', T.board, look.board === 'tall' ? T.board_small : T.board_wide) + row('size', T.size, Math.round(look.size * 100) + '%') + row('keys', T.keys, look.keys ? T.shown : T.hidden) + (map.on() ? row('map', T.small_map, look.map ? T.shown : T.hidden) : '')
            + '<div class="mv-acts"><button class="pg-btn" data-move="reset">' + esc(T.move_reset)
            + '</button><button class="pg-btn pg-btn--primary" data-move="done">' + esc(T.move_done) + '</button></div>';
    }
    $('hud').addEventListener('pointerdown', function (e) {
        if (!moving || e.target.closest('button')) return;
        var r = $('hud').getBoundingClientRect();
        grab = { x: e.clientX - r.left, y: e.clientY - r.top };
        try { $('hud').setPointerCapture(e.pointerId); } catch (x) { /* the window listens anyway */ }
        e.preventDefault();
    });
    window.addEventListener('pointermove', function (e) {
        if (!grab) return;
        var h = $('hud'), W = window.innerWidth, H = window.innerHeight, w = h.offsetWidth, t = h.offsetHeight;
        var x = Math.max(0, Math.min(W - w, e.clientX - grab.x)), y = Math.max(0, Math.min(H - t, e.clientY - grab.y));
        var r = x + w / 2 > W / 2, b = y + t / 2 > H / 2;
        spot = { r: r, b: b, x: (r ? W - w - x : x) / W, y: (b ? H - t - y : y) / H };
        place();
    });
    function drop() {
        if (!grab) return;
        grab = null;
        if (spot) keep();
    }
    window.addEventListener('pointerup', drop);
    window.addEventListener('pointercancel', drop);
    window.addEventListener('resize', place);
    $('mover').addEventListener('click', function (e) {
        var b = e.target.closest('button');
        if (!b) return;
        if (b.dataset.look) {
            var by = Number(b.dataset.by);
            if (b.dataset.look === 'board') look.board = look.board === 'tall' ? 'wide' : 'tall';
            else if (b.dataset.look === 'keys') look.keys = !look.keys;
            else if (b.dataset.look === 'map') look.map = !look.map;
            else look.size = Math.max(.6, Math.min(1.6, Math.round((look.size + by * .1) * 10) / 10));
            dress(); place(); keep(); drawMover();
        }
        else if (b.dataset.move === 'reset') { spot = null; look = readLook(null); dress(); place(); post('moved', {}); drawMover(); }
        else post('move_done');
    });

    // ── two on one train ─────────────────────────────────────────────
    // who has the controls, in words; '' for somebody alone
    function atControls() { return !run || !run.mate ? '' : !run.seated ? T.crew_nobody : run.mine ? T.crew_you : fill(T.crew_drives, run.mate.name); }
    function mateLine() { return fill(run.mate.near ? T.crew_with : T.crew_gone, run.mate.name); }
    // both in one line, without the same name twice
    function crewLine() { return run.mate.near && run.seated && !run.mine ? atControls() : mateLine() + ' · ' + atControls(); }
    function crewBox() {
        var c = screen && screen.crew;
        if (run && run.mate) return '<div class="crew"><span class="pg-label">' + esc(T.crew) + '</span><p><b>' + esc(crewLine()) + '</b></p></div>';
        if (!c) return '';
        var list = c.asked ? '<p>' + esc(fill(T.crew_asked, c.asked)) + '</p>' : !c.near || !c.near.length ? '<p>' + esc(T.crew_none) + '</p>'
            : '<ul>' + c.near.map(function (p) { return '<li><span>' + esc(p.name) + '</span><button class="pg-btn" data-ask="' + Number(p.id) + '">' + esc(T.crew_ask) + '</button></li>'; }).join('') + '</ul>';
        return '<div class="crew"><span class="pg-label">' + esc(T.crew) + '</span><p>' + esc(c.bonus > 0 && !(run && run.free) ? fill(T.crew_how, c.bonus + '%') : T.crew_how_none) + '</p>' + list + '</div>';
    }
    var askTimer;
    function ask(d) {
        clearTimeout(askTimer);
        $('ask').innerHTML = '<h2>' + esc(fill(T.crew_question, d.name)) + '</h2><p>' + esc(fill(T.crew_question_how, d.route)) + '</p>'
            + '<div class="ask-keys"><span><kbd>Y</kbd>' + esc(T.crew_yes) + '</span><span><kbd>N</kbd>' + esc(T.crew_no) + '</span></div><div class="ask-left"><i style="animation-duration:' + Number(d.seconds) + 's"></i></div>';
        $('ask').classList.remove('hidden');
        askTimer = setTimeout(askGone, d.seconds * 1000 + 1000);
    }
    function askGone() { clearTimeout(askTimer); $('ask').classList.add('hidden'); }

    // ── at a car of the freight train ────────────────────────────────
    var robTimer;
    function rob(d) {
        robOver();
        var end = Date.now() + d.seconds * 1000;
        $('rob').innerHTML = '<h2>' + esc(T['robbing_' + d.what]) + '</h2><b id="rob-n"></b><div class="ask-left"><i style="animation-duration:' + Number(d.seconds) + 's"></i></div>';
        $('rob').classList.remove('hidden');
        function count() { set($('rob-n'), 'textContent', Math.max(0, Math.ceil((end - Date.now()) / 1000))); }
        count();
        robTimer = setInterval(count, 200);
    }
    function robOver() { clearInterval(robTimer); $('rob').classList.add('hidden'); }

    // ── the display ──────────────────────────────────────────────────
    function hud() {
        var on = !!run && run.phase !== 'making';
        $('hud').classList.toggle('hidden', !on);
        if (!on) return;
        var cab = board(), rides = cab && !drive.inCab, st = status(), stops = run.stops, next = stops[run.next - 1];
        var here = run.phase === 'station' && run.at ? stops.filter(function (s) { return s.id === run.at; })[0] : null;

        var facts1 = [], atStop = here && st.k !== 'leg';
        var name = run.free ? run.towards || run.route : atStop ? here.name : next.name, over = run.free ? (run.towards ? T.nearest : T.run) : atStop ? T.at : run.cargo ? T.deliver : T.next;
        if (run.free) facts1.push(esc(T.free));
        else if (run.cargo) facts1.push(run.cargo.open ? esc(T.delivered) + ' <b>' + run.cargo.done + '</b> / ' + run.cargo.total : atStop ? esc(T.deliver) + ' <b>' + esc(next.name) + '</b>' : '<b>' + run.cargo.total + '</b> ' + esc(run.cargo.label));
        else if (atStop) facts1.push(esc(T.next) + ' <b>' + esc(next.name) + '</b>');
        else facts1.push(esc(T.stop) + ' <b>' + run.next + '</b> / ' + stops.length);
        if (run.dist != null && !(run.cargo && run.cargo.open)) {
            facts1.push('<b>' + dist(run.dist) + '</b>');
            if (!here) facts1.push(mins(run.dist / (drive.speed > 8 ? drive.speed / 2.237 : 11)));
        }
        facts1 = facts1.join(' &nbsp;·&nbsp; ');
        map.head(run.route, run.free ? '' : next.id, esc(over) + ' <b>' + esc(name) + '</b>' + (atStop ? '' : ' &nbsp;·&nbsp; ' + facts1));
        $('dash').classList.toggle('hidden', !cab);
        $('hud').classList.toggle('is-riding', rides);
        $('keys').classList.toggle('hidden', !cab);
        if (coal.show(run.coal, cab)) place();
        if ($('card').classList.contains('hidden') !== cab) { $('card').classList.toggle('hidden', cab); place(); }

        if (!cab) {
            set($('card'), 'innerHTML', '<span class="pg-label">' + esc(over) + '</span><h2>' + esc(name) + '</h2><p>' + facts1 + '</p>' + (run.mate ? '<p>' + esc(crewLine()) + '</p>' : '')
                + (run.coal ? '<p class="' + (run.coal.low ? 'is-short' : '') + '">' + esc(run.coal.left > 0 ? T.coal : T.coal_out) + ' <b>' + run.coal.left + ' / ' + run.coal.holds + '</b></p>' : '')
                + '<div class="status ' + st.tone + '"><span>' + esc(st.word) + '</span><b>' + (timeless(st) ? '' : clock(st.left)) + '</b></div>');
        } else {
            set($('s-over'), 'textContent', over + (run.rec ? ' · ' + T.recording + ' ' + run.rec.done + ' / ' + run.rec.total : ''));
            set($('keys'), 'innerHTML', keyRow(true));   // without the switches while they are set for the driver
            if ($('s-name')._textContent && $('s-name')._textContent !== name) sound('rotation');   // the sign turns over
            set($('s-name'), 'textContent', name);
            // the second line: the next junction, or the water tower while water is short and no junction is near
            var j = drive.junction, w = run.tower, thirst = w && !(j && j.dist < 400);
            var red = drive.signal && drive.signal.dist < 450 ? drive.signal : null;   // a train in the next section
            $('sign').classList.toggle('is-full', !!(j || w || red));
            set($('s-facts'), 'innerHTML', facts1 + (red ? '<br><strong>' + esc(fill(T.behind, red.by)) + ' · <b>' + dist(red.dist) + '</b></strong>' : thirst ? '<br><em>' + esc(T.tower) + ' <b>' + esc(w.name) + '</b> · <b>' + dist(w.dist) + '</b></em>' : j ? '<br>' + esc(T.junction) + ' <b>' + esc(j.name) + '</b>' + (drive.auto ? ' · ' + esc(T.set_for_you) : '') : ''));

            // the watch: what is left of whatever is being waited for
            var share = Math.max(0, Math.min(.9999, st.left / st.of));
            attr('w-wedge', 'd', share > 0.002 ? 'M0 0L0 -46A46 46 0 ' + (share > .5 ? 1 : 0) + ' 1 ' + pt(share * 360, 46) + 'Z' : '');
            attr('w-wedge', 'class', 'f-wedge ' + (st.tone === 'is-hot' ? 'is-hot' : ''));
            set($('w-num'), 'textContent', timeless(st) ? '' : clock(st.left));
            set($('c-watch'), 'textContent', st.k === 'leg' ? T.arrive_in : st.k === 'ready' ? T.go : st.word);
            set($('c-watch'), 'className', 'd-cap ' + st.tone);

            // the water glass: empty at the bottom, amber and then red when it runs low
            var wet = run.water, lack = wet == null || run.filling ? '' : wet <= 12 ? ' is-hot' : wet <= 25 ? ' is-warn' : '';
            $('glass').classList.toggle('hidden', wet == null);
            set($('glass'), 'className', 'd-glass' + (wet == null ? ' hidden' : '') + lack + (run.filling ? ' is-filling' : ''));
            if (wet != null && $('g-fill')._w !== wet) { $('g-fill')._w = wet; $('g-fill').style.height = wet + '%'; }
            set($('c-glass'), 'textContent', wet == null ? '' : run.filling ? T.w_fill : wet <= 0 ? T.w_empty : wet + '%');
            set($('c-glass'), 'className', 'd-cap' + lack + (run.filling ? ' is-good' : ''));

            // the limit: here (red and flashing when over it), or the next one while it is close
            var lim = drive.limit, coming = drive.ahead && (!lim || !drive.over && drive.ahead.dist < 350) ? drive.ahead : null;
            if (coming) lim = null;   // a lower one close in front counts more than the one here
            set($('limit'), 'className', 'd-limit ' + (red && !drive.over ? 'is-signal' : drive.over ? 'is-over' : lim ? 'is-on' : coming ? 'is-ahead' : 'is-none'));
            set($('l-word'), 'textContent', drive.over ? T.slow : coming ? T.ahead : T.limit);
            set($('l-num'), 'textContent', String(lim || (coming ? coming.limit : T.no_limit)));
            set($('l-unit'), 'textContent', lim ? T.mph : coming ? dist(coming.dist) : '');
            if (red && !drive.over) { set($('l-word'), 'textContent', T.signal); set($('l-num'), 'textContent', T.stop_word); set($('l-unit'), 'textContent', dist(red.dist)); }

            set($('cruise'), 'className', 'd-cruise' + (drive.cruise ? ' is-on' : '') + (drive.easing ? ' is-easing' : ''));
            set($('c-cruise'), 'textContent', look.board === 'tall' ? (drive.cruise ? String(drive.cruise) : T.off) : drive.easing ? T.cruise_ease : drive.cruise ? fill(T.cruise_on, drive.cruise) : T.cruise_off);
            set($('c-limit'), 'textContent', $('l-unit')._textContent);   // the small board's plates are narrower: the third line has a label of its own
            attr('d-ok', 'd', lim && lim < FULL ? arc(ang(0), ang(lim), 44) : '');
            attr('d-over', 'd', lim && lim < FULL ? arc(ang(lim), ang(FULL), 43) : '');
            attr('d-num', 'class', 'f-big' + (drive.over ? ' is-hot' : ''));

            var left = drive.side === 'left';
            attr('p-left', 'class', 't-rail' + (left ? ' is-set' : '')); attr('p-lh', 'class', 't-head' + (left ? ' is-set' : ''));
            attr('p-right', 'class', 't-rail' + (left ? '' : ' is-set')); attr('p-rh', 'class', 't-head' + (left ? '' : ' is-set'));
            // the rails that are set lie on top
            var on1 = $(left ? 'p-left' : 'p-right');
            if (on1.nextSibling !== $('p-lh')) $('plate').insertBefore(on1, $('p-lh'));
            set($('c-plate'), 'textContent', look.board === 'tall' ? j ? dist(j.dist) : left ? T.left : T.right : (left ? T.left : T.right) + (j ? ' · ' + dist(j.dist) : ''));

            set($('strip'), 'innerHTML', (run.mate ? '<div class="is-crew"><b>' + esc(run.mate.near ? atControls() : mateLine()) + '</b></div>' : '') + (run.rank && !run.mate ? '<div><b>' + esc(run.rank) + '</b></div>' : '')
                + (run.free ? '' : run.cargo ? '<div><span>' + esc(T.on_train) + '</span><b>' + (run.cargo.total - run.cargo.done) + '</b></div>' : '<div><span>' + esc(T.passengers) + '</span><b>' + run.aboard + '</b></div>')
                + (run.mate ? '' : '<div><span>' + esc(T.cars) + '</span><b>' + run.cars + '</b></div>')
                + '<div class="is-paid"><span>' + esc(T.earned) + '</span><b>' + money(run.earned) + '</b></div>'
                + (run.unpaid > 0 ? '<div><span>' + esc(T.next_fares) + '</span><b>' + money(run.unpaid) + '</b></div>' : '')
                + (run.fined > 0 ? '<div class="is-fine"><span>' + esc(T.fines) + '</span><b>' + money(run.fined) + '</b></div>' : ''));
        }

    }
    var camKey = null;
    function keyDefs() {
        if (board() && !drive.inCab) return [['/conductor', 'sheet'], [map.key(), 'map'], [camKey, 'cam'], [moveKey, 'move']].filter(function (k) { return (k[1] !== 'map' || map.on()) && (k[1] !== 'cam' || camKey); });
        return [['Shift', 'faster'], ['Ctrl', 'slower'], ['↑', 'hold'], ['↓', 'brake'], ['← →', 'tracks'],
            ['R', 'pause'], ['Q', 'sheet'], ['G', 'whistle'], ['RMB', 'bell'], [map.key(), 'map'], [camKey, 'cam'], [moveKey, 'move']]
            .filter(function (k) { return !(k[1] === 'map' && !map.on()) && !(k[1] === 'cam' && !camKey) && !(k[1] === 'tracks' && drive.locked) && !(k[1] === 'pause' && run && (run.free || run.many)); });
    }
    // short: the names on the dashboard's rail; else the longer ones on the run sheet
    function keyRow(short) {
        return keyDefs().map(function (k) { return '<div><kbd>' + esc(k[0]) + '</kbd>' + esc(T[(short ? 's_' : 'k_') + k[1]]) + '</div>'; }).join('');
    }

    function timeless(st) { return st.k === 'ready' || st.k === 'free'; }

    // ── the window ───────────────────────────────────────────────────
    function facts(list) {
        return '<dl class="facts">' + list.map(function (f) { return '<dt>' + esc(f[0]) + '</dt><dd class="' + (f[2] || '') + '">' + esc(f[1]) + '</dd>'; }).join('') + '</dl>';
    }
    function shift(s) { var h = Math.floor(s / 3600), m = Math.floor(s % 3600 / 60); return (h ? h + ' h ' : '') + m + ' min'; }
    var LOCK = '<svg class="lock" viewBox="0 0 16 16"><path d="M4 7V5a4 4 0 0 1 8 0v2h1v7H3V7zm2 0h4V5a2 2 0 0 0-4 0z"></path></svg>';
    // what is asked for, each with a bar
    function bars(parts) {
        return '<div class="needs">' + parts.map(function (p) {
            return '<div class="need' + (p.have >= p.need ? ' is-done' : '') + '"><span>' + esc(p.label) + '</span><b>' + p.have + ' / ' + p.need + '</b><div class="pg-bar"><i style="width:' + Math.round(100 * p.have / p.need) + '%"></i></div></div>';
        }).join('') + '</div>';
    }
    function lockNote(name, l) {
        return '<div class="lockbox">' + LOCK + '<div><b>' + esc(name) + '</b> ' + esc(l.text) + (l.parts && l.parts.length ? bars(l.parts) : '') + '</div></div>';
    }
    function switcher(id, label, text, small, n, lock) {
        var off = n < 2 ? ' disabled' : '';
        return '<div class="pick"><span class="pg-label">' + esc(label) + '</span><div class="switcher"><button data-pick="' + id + '" data-by="-1"' + off + '>◄</button><div' + (lock ? ' class="is-locked"' : '') + '>' + (lock ? LOCK : '')
            + esc(text) + (small ? '<small>' + esc(small) + '</small>' : '') + '</div><button data-pick="' + id + '" data-by="1"' + off + '>►</button></div></div>';
    }
    // the first way round that can be driven just now
    function openWay(r) {
        for (var i = 0; r && i < r.ways.length; i++) if (!r.ways[i].shut) return i;
        return 0;
    }
    // passengers, or goods with the freight train
    function freight() { return !!(pick.cargo && screen && screen.cargo); }
    function jobsNow() { return (pick.cargo === 'long' ? screen.cargo.hauls : screen.cargo.jobs) || []; }
    function kinds() {
        if (!screen.cargo) return '';
        return '<div class="pick"><span class="pg-label">' + esc(T.kind) + '</span><div class="kinds">' + [['', T.passenger_work], ['cargo', T.cargo_work]].concat(screen.cargo.hauls ? [['long', T.haul_work]] : []).map(function (k) {
            return '<button data-kind="' + k[0] + '" class="' + (k[0] === (pick.cargo || '') ? 'is-on' : '') + '">' + esc(k[1]) + '</button>';
        }).join('') + '</div></div>';
    }
    function cargoTab() {
        var d = screen, c = d.cargo, t = c.train, all = jobsNow(), j = all[pick.job], ask = d.busy && d.busyFree, head = switcher('none', T.train, t.label, t.desc, 1, t.lock) + kinds();
        if (!j) return '<div class="cols"><div>' + head + '</div><div><p class="pg-text">' + esc(T.no_cargo) + '</p></div></div>';
        var shut = j.lock || t.lock || j.shut;
        return '<div class="cols"><div>' + head
            + switcher('job', T.deliver, j.name, '', all.length, j.lock) + '</div><div><span class="pg-label">' + esc(T.goods) + '</span>'
            + facts([[T.distance, dist(j.metres)], [T.goods, j.least === j.most ? j.most : fill(T.goods_range, j.least, j.most)], [T.each_piece, money(j.each)], [T.up_to, money(j.each * j.most), 'is-paid']])
            + '<p class="note">' + esc(fill(j.long ? T.haul_info : T.cargo_info, fill(T.min, c.minutes))) + '</p></div></div>'
            + (j.lock ? lockNote(j.name, j.lock) : '') + (t.lock ? lockNote(t.label, t.lock) : '')
            + (j.shut ? '<div class="lockbox">' + LOCK + '<div>' + esc(j.shut) + '</div></div>' : '')
            + (d.busy ? '<p class="note"><span class="pg-loss">' + esc(ask ? fill(T.busy_free, d.busy, fill(T.min, d.busyFree)) : d.busy) + '</span></p>' : d.others ? '<p class="note">' + esc(fill(T.others, d.others)) + '</p>' : '')
            + '<div class="acts"><button class="pg-btn pg-btn--primary" data-act="start"' + (shut || d.busy && !ask ? ' disabled' : '') + '>' + esc(ask && !shut ? T.ask_line : T.start) + '</button></div>';
    }
    function takeTab() {
        var d = screen;
        if (!d.allowed) return '<p class="pg-text">' + esc(T.no_job) + '</p>';
        if (!d.routes || !d.routes.length) return '<p class="pg-text">' + esc(T.no_route) + '</p>';
        if (freight()) return cargoTab();
        var r = d.routes[pick.route], w = r.ways[pick.way], t = d.trains[pick.train];
        var shut = r.lock || t.lock || w.shut, ask = d.busy && d.busyFree && !r.free;
        var list = r.free ? [] : [[T.stops, w.stops.length], [T.fare, fill(T.fare_each, Number(d.fare).toFixed(2))]];
        if (w.metres && !r.free) list.splice(1, 0, [T.round, dist(w.metres)]);
        return '<div class="cols"><div>'
            + switcher('train', T.train, t.label, t.desc, d.trains.length, t.lock) + kinds()
            + switcher('route', T.route, r.label, '', d.routes.length, r.lock)
            + switcher('way', r.free ? T.towards : T.first, w.stops[1], '', r.ways.length)
            + facts(list) + '</div><div><span class="pg-label">' + esc(T.stops) + '</span><ul class="line">'
            + w.stops.map(function (s, i) { return '<li class="' + (i ? '' : 'is-here') + '">' + esc(s) + '</li>'; }).join('') + '</ul></div></div>'
            + (r['with'] ? '<div class="lockbox"><div><b>' + esc(r.label) + '</b> ' + esc(r['with']) + '</div></div>' : '')
            + (r.lock ? lockNote(r.label, r.lock) : '') + (t.lock ? lockNote(t.label, t.lock) : '')
            + (w.shut ? '<div class="lockbox">' + LOCK + '<div>' + esc(w.shut) + '</div></div>' : '')
            + '<p class="note">' + (r.free ? esc(fill(T.free_info, fill(T.min, d.freeAway))) : esc(fill(T.wait, d.stopSeconds + ' s')) + ' ' + esc(fill(T.pause_info, fill(T.min, d.pauseMinutes))))
            + (d.busy ? ' <span class="pg-loss">' + esc(ask ? fill(T.busy_free, d.busy, fill(T.min, d.busyFree)) : d.busy) + '</span>' : d.others ? ' ' + esc(fill(T.others, d.others)) : '') + '</p>'
            + '<div class="acts"><button class="pg-btn pg-btn--primary" data-act="start"' + (shut || d.busy && !ask ? ' disabled' : '') + '>' + esc(ask && !shut ? T.ask_line : T.start) + '</button></div>';
    }
    // the whole round, or on cargo work the way from where the goods came from to where they go
    function sheetStops(r) {
        if (!r.cargo) return r.stops;
        if (r.cargo.long) return [r.stops[r.cargo.from - 1], r.stops[r.next - 1]];   // nothing in between
        var list = [], n = r.stops.length, i = r.cargo.from - 1;
        for (var k = 0; k <= n; k++, i = (i + 1) % n) { list.push(r.stops[i]); if (i === r.next - 1) break; }
        return list;
    }
    function runTab() {
        var r = run || screen.run, st = status();
        return '<div class="status"><span class="pg-pill ' + ({ 'is-hot': 'pg-pill--danger', 'is-warn': 'pg-pill--warning', 'is-good': 'pg-pill--success' }[st.tone] || 'pg-pill--info') + '">' + esc(st.word) + '</span>'
            + '<b id="r-clock">' + (timeless(st) ? '' : clock(st.left)) + '</b></div>'
            + '<div class="cols"><div>' + (r.free ? '<p class="pg-text">' + esc(fill(T.free_info, fill(T.min, Math.round((r.awayMax || 0) / 60)))) + '</p>' : '') + '<ul class="line' + (r.free ? ' hidden' : '') + '">' + sheetStops(r).map(function (s) {
                var i = r.stops.indexOf(s);
                var here = r.at === s.id, next = i === r.next - 1;
                return '<li class="' + (here ? 'is-here' : next ? 'is-now' : '') + '">' + esc(s.name) + (here ? '<i>' + esc(T.at) + '</i>' : next ? '<i>' + (r.dist != null && !(r.cargo && r.cargo.open) ? dist(r.dist) : esc(T.next)) + '</i>' : '') + '</li>';
            }).join('') + '</ul></div><div>'
            + facts([[T.train, r.train], [T.cars, r.cars]].concat(r.water != null ? [[T.water, r.water + '%', r.water <= 25 ? 'is-fine' : '']] : [], r.coal ? [[T.coal, r.coal.left + ' / ' + r.coal.holds, r.coal.low ? 'is-fine' : '']] : [], r.free ? [] : (r.cargo ? [[T.goods, r.cargo.total + ' ' + r.cargo.label], [T.each_piece, money(r.cargo.each)], [T.delivered, r.carried]].concat(r.cargo.box ? [[T.strongbox, fill(T.strongbox_on, r.cargo.box)]] : []) : [[T.passengers, r.aboard], [T.carried, r.carried], [T.unpaid, money(r.unpaid)]]).concat([[T.earned, money(r.earned), 'is-paid']]), r.bonus > 0 ? [[T.bonus, money(r.bonus)]] : [], r.watered > 0 ? [[T.water_paid, money(r.watered)]] : [],
                [[T.fines, money(r.fined), r.fined > 0 ? 'is-fine' : '']], r.free ? [] : [[T.stops, r.done]].concat(r.cargo ? [] : [[T.rounds, r.rounds]]), [[T.shift, shift(r.shift)]], r.free ? [] : [[T.waiting_left, clock(r.paused ? st.left : r.pauseLeft)]]))
            + '</div></div><hr class="pg-rule"><span class="pg-label">' + esc(T.keys) + '</span><div class="keylist">' + keyRow() + '</div>'
            + crewBox()
            + (r.part > 0 ? '<p class="note">' + esc(fill(r.mate ? T.crew_part : T.finish_part, money(r.part))) + '</p>' : '')
            + '<div class="acts">' + (r.free || r.many && !r.paused ? '' : '<button class="pg-btn pg-btn--primary" data-act="pause">' + esc(r.paused ? T.resume : T.pause) + '</button>')
            + '<button class="pg-btn ' + (sure ? 'pg-btn--danger-fill' : 'pg-btn--danger') + '" data-act="finish">' + esc(r.mate ? sure ? fill(T.crew_leave_sure, r.mate.name) : T.crew_leave : sure ? T.finish_sure : T.finish) + '</button></div>';
    }
    // rank, what the next one asks for, trains, achievements
    function recordTab() {
        var c = screen.career;
        if (c.unread) return '<p class="pg-text">' + esc(T.unread) + '</p>';
        var s = c.stats, got = c.got.filter(function (a) { return a.on; }).length;
        return '<div class="rank"><div><span class="pg-label">' + esc(T.rank) + ' ' + c.rank + '</span><h2>' + esc(c.title) + '</h2><p>' + esc(fill(T.fare_each, Number(c.fare).toFixed(2))) + '</p></div>'
            + '<dl>' + [[T.full_rounds, s.rounds], [T.clean_rounds, s.clean], [T.carried, s.carried.toLocaleString('en-US')], [T.miles, s.miles]].map(function (f) { return '<div><dd>' + esc(f[1]) + '</dd><dt>' + esc(f[0]) + '</dt></div>'; }).join('') + '</dl></div>'
            + (c.next ? '<div class="pg-box next"><div class="next-head"><div><span class="pg-label">' + esc(T.next_rank) + '</span><h3>' + esc(c.next.title) + '</h3></div><p>' + esc(c.next.opens) + ' '
                + esc(fill(T.fare_each, Number(c.next.fare).toFixed(2))) + ', ' + esc(T.rank_pay.toLowerCase()) + ' ' + money(c.next.pay) + '.</p></div>' + bars(c.next.parts) + '</div>'
                : '<p class="note">' + esc(T.top_rank) + '</p>')
            + '<h3 class="part">' + esc(T.trains) + '</h3><div class="tiles">' + c.trains.map(function (t) {
                return '<div class="tile' + (t.open ? ' is-open' : '') + '"><b>' + (t.open ? '' : LOCK) + esc(t.label) + '</b>' + (t.open ? '<small>' + esc(T.opened) + '</small>' : bars(t.parts)) + '</div>';
            }).join('') + '</div>'
            + '<h3 class="part">' + esc(T.achievements) + ' <small>' + got + ' / ' + c.got.length + '</small></h3><div class="tiles">' + c.got.map(function (a) {
                return '<div class="tile' + (a.on ? ' is-open' : '') + '"><b>' + esc(a.label) + '<i>' + money(a.pay) + '</i></b>' + (a.on ? '<small>' + esc(a.desc) + '</small>' : bars([{ label: a.desc, have: a.have, need: a.need }])) + '</div>';
            }).join('') + '</div>';
    }
    function timesTab() {
        var l = screen.times || [];
        if (!l.length) return '<p class="pg-text">' + esc(T.no_times) + '</p>';
        return l.map(function (t) {
            return '<div class="time pg-box"><h3>' + esc(t.label) + '</h3><p>' + t.lines.map(esc).join(' &nbsp;·&nbsp; ') + '</p></div>';
        }).join('');
    }
    // the map of the route that is picked, beside the window. Each one is asked for once
    var looks = {}, rails = null, asked = {};
    function chart() {
        if (!map.on() || run || !screen.station || !screen.allowed || !screen.routes || !screen.routes.length) return map.plan(null);
        if (freight()) {
            var j = jobsNow()[pick.job], key = j && (j.long ? screen.station.id + '>' + j.to + '|' : '') + j.route + '|' + j.dir;
            if (!j) return map.plan(null);
            if (!looks[key] && !asked[key]) { asked[key] = true; post('look', { station: screen.station.id, route: j.route, dir: j.dir, rails: !rails, to: j.long ? j.to : undefined }); }
            // the same rails, with only the two places that matter
            var L = rails && looks[key], ends = L && Object.assign({}, L, { stops: L.stops.map(function (s) { return Object.assign({}, s, { n: s.id === screen.station.id ? 1 : s.id === j.to ? 2 : undefined }); }) });
            return map.plan({ key: 'cargo|' + j.to + '|' + key, name: j.name, text: dist(j.metres), here: screen.station.id, data: ends });
        }
        var r = screen.routes[pick.route], w = r.ways[pick.way], id = (r.free ? 'free@' + screen.station.id : r.id) + '|' + w.dir;
        if (!looks[id] && !asked[id]) { asked[id] = true; post('look', { station: screen.station.id, route: r.id, dir: w.dir, rails: !rails }); }
        map.plan({ key: id, name: r.label, text: w.metres && !r.free ? dist(w.metres) : '', here: screen.station.id, free: r.free, data: rails && looks[id] });
    }
    function draw() {
        if (!screen) return;
        var tabs = [];
        if (run) tabs.push(['run', T.run]); else if (screen.enabled && screen.station) tabs.push(['take', T.take]);
        if (screen.career) tabs.push(['record', T.record]);
        tabs.push(['times', T.times]);
        if (!tabs.some(function (t) { return t[0] === tab; })) tab = tabs[0][0];
        var body = $('win').querySelector('.body'), at = body && $('win')._tab === tab ? body.scrollTop : 0;   // it is drawn again every two seconds on a run
        $('win').innerHTML = '<div class="banner"><div class="banner-text"><p>' + esc(screen.station ? T.title : run ? run.train : T.title) + '</p><h1>'
            + esc(screen.station ? screen.station.name : run ? run.route : '') + '</h1></div></div><button class="pg-close" data-act="close">✕</button>'
            + '<div class="pg-tabs">' + tabs.map(function (t) { return '<button class="pg-tab' + (t[0] === tab ? ' is-active' : '') + '" data-tab="' + t[0] + '">' + esc(t[1]) + '</button>'; }).join('') + '</div>'
            + '<div class="body">' + (tab === 'run' ? runTab() : tab === 'take' ? takeTab() : tab === 'record' ? recordTab() : timesTab()) + '</div>';
        $('win').classList.remove('hidden');
        $('win')._tab = tab;
        $('win').querySelector('.body').scrollTop = at;
        chart();
    }
    $('win').addEventListener('click', function (e) {
        var b = e.target.closest('button');
        if (!b) return;
        var act = b.dataset.act;
        if (b.dataset.tab) { tab = b.dataset.tab; sure = false; draw(); }
        else if (b.dataset.kind !== undefined) { if (b.dataset.kind !== pick.cargo) { pick.cargo = b.dataset.kind; pick.job = 0; draw(); } }
        else if (b.dataset.pick) {
            var k = b.dataset.pick, n = k === 'job' ? jobsNow().length : k === 'route' ? screen.routes.length : k === 'way' ? screen.routes[pick.route].ways.length : screen.trains.length;
            pick[k] = (pick[k] + Number(b.dataset.by) + n) % n;
            if (k === 'route') pick.way = openWay(screen.routes[pick.route]);
            draw();
        }
        else if (b.dataset.ask) { b.disabled = true; post('crew_ask', { id: Number(b.dataset.ask) }); }
        else if (act === 'close') post('close');
        else if (act === 'start' && freight()) { var j = jobsNow()[pick.job]; post('start', { station: screen.station.id, route: j.route, dir: j.dir, train: screen.cargo.train.id, to: j.to, long: j.long }); }
        else if (act === 'start') post('start', { station: screen.station.id, route: screen.routes[pick.route].id, dir: screen.routes[pick.route].ways[pick.way].dir, train: screen.trains[pick.train].id });
        else if (act === 'pause' && run) post('pause', { on: !run.paused });
        else if (act === 'finish') {
            if (sure) post('finish'); else { sure = true; draw(); }
        }
    });
    // the move key ends the move as it is let go, after a press of its own (it is still down from the start)
    var again = false;
    window.addEventListener('keydown', function (e) {
        if (e.key === 'Escape' && (screen || coal.loading())) post('close');
        if (!moving) return;
        if (e.key === 'Escape' || e.key === 'Enter') { e.preventDefault(); post('move_done'); }
        else if (e.key.toUpperCase() === moveKey && !e.repeat && Date.now() - movingAt > 300) again = true;
    });
    window.addEventListener('keyup', function (e) {
        if (moving && again && e.key.toUpperCase() === moveKey) post('move_done');
        if (e.key.toUpperCase() === moveKey) again = false;
    });

    // ── messages, sounds ─────────────────────────────────────────────
    function say(d) {
        var el = document.createElement('div');
        el.className = 'say is-' + (d.kind || 'info');
        el.textContent = d.text;
        $('says').appendChild(el);
        while ($('says').children.length > 4) $('says').firstChild.remove();
        setTimeout(function () { el.classList.add('is-going'); setTimeout(function () { el.remove(); }, 320); }, 4500 + String(d.text).length * 35);
    }
    var volume = .75, SHORT = { switch: 750, rotation: 750 }, ticking = null;   // these two files are longer than what is wanted of them
    function sound(name) {
        var a = new Audio('sounds/' + name + '.mp3');
        a.volume = volume;
        a.play().catch(function () {});
        if (SHORT[name]) setTimeout(function () { a.pause(); }, SHORT[name]);
        return a;
    }
    // the ghost train's whistle: sounds while the key is held, then dies away. `v` is how near it is
    var horns = {};
    function horn(d) {
        var h = horns[d.id];
        if (d.on) {
            if (h) { clearInterval(h.dying); h.a.pause(); }
            h = horns[d.id] = { a: new Audio('sounds/ghost_whistle.mp3'), v: d.v, at: Date.now(), left: 1 };
            h.a.volume = volume * d.v;
            h.a.play().catch(function () {});
            return;
        }
        if (!h) return;
        if (d.v !== undefined) { h.v = d.v; h.a.volume = volume * h.v * h.left; return; }
        var wait = Math.max(0, 700 - (Date.now() - h.at));   // even a tap is a proper toot
        h.dying = setInterval(function () {
            if ((wait -= 50) > 0) return;
            h.left = Math.max(0, h.left - .035);
            h.a.volume = volume * h.v * h.left;
            if (!h.left) { clearInterval(h.dying); h.a.pause(); if (horns[d.id] === h) delete horns[d.id]; }
        }, 50);
    }
    // the last ten seconds of boarding tick away
    function tick() {
        var st = run && !document.body.classList.contains('is-away') ? status() : null, on = !!st && st.k === 'boarding' && st.left <= 10;
        if (on && !ticking) ticking = sound('countdown');
        else if (!on && ticking) { ticking.pause(); ticking = null; }
    }
    var sumTimer;
    function summary(s) {
        $('sum').innerHTML = '<h2 class="pg-title">' + esc(s.title) + '</h2><div class="pg-label">' + esc(s.route) + '</div><hr class="pg-rule">'
            + facts((s.free ? [] : s.cargo ? [[T.stops, s.done], [T.delivered, s.carried]] : [[T.stops, s.done], [T.rounds, s.rounds], [T.carried, s.carried]]).concat([[T.shift, shift(s.shift)], [T.earned, money(s.earned)]], s.part > 0 ? [[T.part, money(s.part)]] : [], s.bonus > 0 ? [[T.bonus, money(s.bonus)]] : [], s.watered > 0 ? [[T.water_paid, money(s.watered)]] : [],
                [[T.fines, money(s.fined), s.fined > 0 ? 'is-fine' : ''], [T.sum_net, money(s.earned - s.fined - (s.watered || 0)), 'is-paid']]));
        $('sum').classList.remove('hidden');
        clearTimeout(sumTimer);
        sumTimer = setTimeout(function () { $('sum').classList.add('hidden'); }, 15000);
    }

    // a card for something earned: one after the other
    var cheers = [], cheering = false;
    function cheer(d) { if (d) cheers.push(d); if (!cheering) nextCheer(); }
    function nextCheer() {
        var d = cheers.shift(), el = $('cheer');
        cheering = !!d;
        if (!d) { el.classList.add('hidden'); return; }
        el.className = 'cheer pg-panel is-' + d.kind;
        el.innerHTML = '<span class="pg-label">' + esc(d.over) + '</span><h2>' + esc(d.title) + '</h2><p>' + esc(d.text) + '</p>' + (d.pay > 0 ? '<b>+' + money(d.pay) + '</b>' : '');
        void el.offsetWidth;
        el.classList.add('is-in');
        sound('ding');
        setTimeout(function () { el.classList.remove('is-in'); setTimeout(nextCheer, 350); }, d.kind === 'rank' ? 9000 : 5500);
    }

    // ── from the game ────────────────────────────────────────────────
    var started = false;
    var on = {
        init: function (d) {
            started = true;
            T = d.text; top = d.topSpeed || top;
            document.body.classList.toggle('is-away', !!d.away);
            var D = d.display || {}, corner = /^(top|bottom)-(left|right)$/.test(D.Place) ? D.Place : 'top-right';
            $('hud').classList.add('at-' + corner);
            first = { board: String(D.Board).toLowerCase() === 'wide' ? 'wide' : 'tall', size: Number(D.Size) || 1, keys: D.Keys !== false, map: !d.map || d.map.Small !== false };
            map.init(T, d.map); coal.init(T); level.init(T);
            moveKey = /^[a-z]$/i.test(D.MoveKey) ? D.MoveKey.toUpperCase() : 'K';
            camKey = d.cam ? /^[a-z]$/i.test(d.cam) ? d.cam.toUpperCase() : 'C' : null;
            volume = D.Volume >= 0 && D.Volume <= 1 ? Number(D.Volume) : .75;
            spot = readSpot(d.spot); look = readLook(d.spot);
            set($('keys'), 'innerHTML', keyRow(true));
            drawFaces();
            dress();
            hud();
            place();
        },
        film: function (d) { document.body.classList.toggle('is-film', !!d.on); },
        away: function (d) { document.body.classList.toggle('is-away', !!d.away); hud(); },
        run: function (d) {
            if (!d) { drive = {}; $('s-name')._textContent = ''; map.off(); coal.show(null, false); level.off(); }
            run = d || null; runAt = Date.now();
            hud();
            place(); roll();
            if (d) coal.fresh(d.coal);
            level.marks(d && d.cargo ? d.cargo.marks : null);
            if (screen) draw();
        },
        drive: function (d) {
            drive = d || {};
            if (Date.now() - nowAt > 400) goal = { v: (drive.back ? -1 : 1) * (drive.speed || 0), w: (drive.wantBack ? -1 : 1) * (drive.want || 0) };
            map.drive(drive); hud(); roll();
        },
        map: function (d) { map.data(d); hud(); },
        trains: function (d) { map.trains(d); },
        look: function (d) { rails = d.rails || rails; d.rails = rails; looks[d.key] = d; if (screen) chart(); },
        bigmap: function (d) { map.open(!!d.on); hud(); },
        now: function (d) { goal = d; nowAt = Date.now(); if (d.jump) eye.w = d.w; },
        move: function (d) { setMoving(!!d.on); },
        screen: function (d) {
            screen = d; sure = false; asked = {}; pick = { route: 0, way: openWay(d.routes && d.routes[0]), train: 0, job: 0, cargo: '' };
            if (d.run) { run = d.run; runAt = Date.now(); }
            tab = d.run ? 'run' : 'take';
            draw();
        },
        crew: function (d) {
            if (!screen || JSON.stringify(screen.crew) === JSON.stringify(d)) return;   // drawn again only when it changed: a click is not lost
            screen.crew = d;
            draw();
        },
        ask: ask, ask_gone: askGone, rob: rob, rob_over: robOver, coal: coal.open, balance: level.show, lean: level.lean, lean_tap: level.tap, balance_end: level.end,
        close: function () { coal.close(); screen = null; map.plan(null); $('win').classList.add('hidden'); },
        summary: summary, say: say, cheer: cheer, sound: function (d) { sound(d.name); }, horn: horn
    };
    window.addEventListener('message', function (e) {
        var m = e.data;
        if (m && on[m.action]) on[m.action](m.data);
    });
    setInterval(function () {
        tick();
        if (!run) return;
        hud();
        var c = $('r-clock');
        if (screen && c) { var st = status(); set(c, 'textContent', timeless(st) ? '' : clock(st.left)); }
    }, 500);

    // the scripts may start a moment after the page: ask until answered
    (function hello() {
        if (started) return;
        post('ready').catch(function () {});
        setTimeout(hello, 1500);
    })();
})();
