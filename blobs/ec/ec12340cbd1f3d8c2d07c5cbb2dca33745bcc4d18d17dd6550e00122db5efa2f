// Poggy's Trains: the firebox beside the dashboard, with its live fire, and the window for loading coal.
// Only on a server where trains need coal (Config.Coal). app.js calls it.
(function () {
    'use strict';
    window.TrainCoal = function (esc, fill, post) {
        var $ = function (id) { return document.getElementById(id); };
        var W = 80, H = 104, STEP = 42;          // the fire is painted small, 24 times a second, and stretched: soft, and cheap
        var OURS = 'img/coal.png';               // comes with the script; the inventory's own picture goes first, so it looks as it does in the bags
        var T = {}, canvas = $('fire'), g = canvas.getContext('2d'), img = g.createImageData(W, H), inks = null;
        var goal = 0, size = 0, live = false, last = 0, t = 0, seed = [];
        canvas.width = W; canvas.height = H;
        for (var i = 0; i < 4096; i++) seed[i] = Math.random();

        // ── the fire ─────────────────────────────────────────────────
        function noise(x, y) {
            var xi = Math.floor(x), yi = Math.floor(y), fx = x - xi, fy = y - yi;
            fx = fx * fx * (3 - 2 * fx); fy = fy * fy * (3 - 2 * fy);
            var a = (yi & 63) << 6, b = (yi + 1 & 63) << 6, l = xi & 63, r = xi + 1 & 63;
            var p = seed[a + l] + (seed[a + r] - seed[a + l]) * fx, q = seed[b + l] + (seed[b + r] - seed[b + l]) * fx;
            return p + (q - p) * fy;
        }
        // the inks are the page's own (app.css): dark at the tips, through red and orange, to the white of the middle
        function readInks() {
            var css = getComputedStyle(document.documentElement), stops = ['--ink-fire-1', '--ink-fire-2', '--ink-fire-3', '--ink-fire-4', '--ink-fire-5'].map(function (n) {
                return css.getPropertyValue(n).split(',').map(Number);
            });
            inks = [];
            for (var i = 0; i < 256; i++) {
                var f = i / 255 * (stops.length - 1), k = Math.min(stops.length - 2, Math.floor(f)), d = f - k;
                inks[i] = [0, 1, 2].map(function (c) { return stops[k][c] + (stops[k + 1][c] - stops[k][c]) * d; });
            }
        }
        function burn() {
            var px = img.data, o = 0, tall = .22 + .52 * size, base = .30;
            for (var y = 0; y < H; y++) {
                var up = 1 - y / H - base, u, edge;                       // from the top of the coal
                for (var x = 0; x < W; x++, o += 4) {
                    var heat = 0;
                    u = x / W;
                    edge = up - (noise(u * 6.5, 7) - .5) * .16 - (noise(u * 13, 30) - .5) * .07;      // the lumps are not level
                    if (up > -base && size > .01) {
                        var v = Math.max(0, edge), sway = (noise(u * 3 + 9, v * 2.4 - t * 1.1) - .5) * .34 * v;
                        var tongue = noise((u + sway) * 5.2, t * .55 + 20) * .62 + noise((u + sway) * 11, t * .9 + 40) * .38;       // how high it reaches here
                        var body = noise((u + sway) * 7, v * 5 - t * 2.9) * .6 + noise((u + sway) * 15, v * 9 - t * 4.3) * .4;    // what rises through it
                        var top = tall * (.38 + .95 * tongue) * (1 - Math.pow(Math.abs(u - .5) * 2, 3) * .45);
                        heat = Math.max(0, 1 - v / top);
                        heat = heat * (.55 + 1.1 * body) - (1 - heat) * .22 * body;
                        if (edge < 0) heat *= Math.pow(Math.max(0, 1 + edge / base), 2.6);          // it comes out from between the lumps, not off a line
                        heat = Math.max(0, Math.min(1, heat * (.72 + .38 * size)));
                    }
                    var ink = inks[heat * 255 | 0];
                    px[o] = ink[0]; px[o + 1] = ink[1]; px[o + 2] = ink[2];
                    px[o + 3] = Math.min(255, heat * (330 + 1500 * Math.max(0, Math.min(.12, edge))));
                }
            }
            g.putImageData(img, 0, 0);
            var flick = .86 + .14 * noise(t * 2.6, 3);
            $('embers').style.opacity = (size > .01 ? (.5 + .5 * size) * flick : 0).toFixed(3);
            $('glow').style.opacity = (size > .01 ? (.35 + .65 * size) * (.75 + .25 * noise(t * 3.4, 8)) : 0).toFixed(3);
        }
        function frame(now) {
            if (!live) return;
            if (now - last >= STEP) {
                var dt = Math.min(.1, (now - last) / 1000);
                last = now; t += dt;
                size += (goal - size) * (1 - Math.exp(-dt / .9));
                if (goal === 0 && size < .02) size = 0;
                burn();
            }
            requestAnimationFrame(frame);
        }
        function light(on) {
            if (on === live) return;
            live = on;
            if (!on) return;
            if (!inks) readInks();
            size = goal; last = performance.now() - STEP;
            requestAnimationFrame(frame);
        }

        // ── beside the dashboard ─────────────────────────────────────
        // c: { left, holds, minutes, low }, or nothing. shown: whether the dashboard is up
        function show(c, shown) {
            var on = !!c && shown, box = $('firebox'), was = $('hud').classList.contains('has-coal');
            box.classList.toggle('hidden', !on);
            $('hud').classList.toggle('has-coal', on);
            light(on && !document.body.classList.contains('is-away'));
            if (on) {
                goal = c.left <= 0 ? 0 : .1 + .9 * Math.pow(Math.min(1, c.left / c.holds), .7);
                box.classList.toggle('is-low', !!c.low && c.left > 0);
                box.classList.toggle('is-out', c.left <= 0);
                var text = '<span>' + esc(T.coal) + '</span><b>' + c.left + '</b><i>/ ' + c.holds + '</i>';
                if (box._text !== text) { box._text = text; $('coal-plate').innerHTML = text; }
            }
            return on !== was;                                // the display got wider or narrower
        }
        // towards the middle of the screen, whichever side the dashboard is on
        function side(right) { $('hud').classList.toggle('fire-left', right); }

        // ── loading ──────────────────────────────────────────────────
        var d = null, n = 1;
        function most() { return d ? Math.max(0, Math.min(d.have, d.room)) : 0; }
        function open(data) { d = data; n = Math.max(1, most()); draw(); $('load').classList.remove('hidden'); }
        function close() { d = null; $('load').classList.add('hidden'); }
        function fresh(c) {                                    // the train rolls on while the window is open
            if (!d || !c) return;
            var text = JSON.stringify(c);
            if (text === JSON.stringify(d.coal)) return;
            d.room = Math.max(0, d.room + d.coal.left - c.left); d.coal = c;
            n = Math.max(1, Math.min(n, most()));
            draw();
        }
        function draw() {
            var c = d.coal, m = most(), after = Math.min(c.holds, c.left + (m ? n : 0)), pc = function (v) { return (100 * v / c.holds).toFixed(1) + '%'; };
            $('load').innerHTML = '<div class="pg-panel-head"><h2 class="pg-title">' + esc(T.coal_car) + '</h2><button class="pg-close" data-coal="close">✕</button></div>'
                + '<div class="ld-row"><div class="pg-slot">' + '<img src="' + esc(d.image || OURS) + '" alt="">' + '<span class="pg-slot-count">' + d.have + '</span></div>'
                + '<div class="ld-side"><b>' + esc(d.label) + '</b><span>' + esc(T.coal_bags) + ' <b>' + d.have + '</b></span></div>'
                + '<div class="ld-how' + (m ? '' : ' is-off') + '"><button data-coal="-1">◄</button><b>' + (m ? n : 0) + '</b><button data-coal="1">►</button></div></div>'
                + '<div class="ld-train"><span>' + esc(T.train) + '</span><b>' + c.left + (m ? ' <i>+ ' + n + '</i>' : '') + ' / ' + c.holds + '</b></div>'
                + '<div class="pg-bar ld-bar"><i style="width:' + pc(c.left) + '"></i><u style="left:' + pc(c.left) + ';width:' + pc(after - c.left) + '"></u></div>'
                + '<p>' + esc(m ? fill(T.coal_lasts, fill(T.min, Math.max(1, Math.round((c.each || 2) * after)))) : d.room < 1 ? T.coal_full : T.coal_none) + '</p>'
                + '<div class="ld-acts"><button class="pg-btn" data-coal="all"' + (m && n < m ? '' : ' disabled') + '>' + esc(T.coal_all) + '</button>'
                + '<button class="pg-btn pg-btn--primary" data-coal="load"' + (m ? '' : ' disabled') + '>' + esc(fill(T.coal_load, m ? n : 0)) + '</button></div>';
            var pic = $('load').querySelector('img');
            pic.onerror = function () { pic.onerror = null; d.image = null; pic.src = OURS; };      // the inventory has none of its own
        }
        var held = null;
        function step(by) { var m = most(); if (m) { n = by < 0 ? (n <= 1 ? m : n - 1) : (n >= m ? 1 : n + 1); draw(); } }
        function stop() { clearTimeout(held); held = null; }
        $('load').addEventListener('pointerdown', function (e) {   // held down it runs on
            var b = e.target.closest('button'), by = b && Number(b.dataset.coal);
            if (!by) return;
            stop(); step(by);
            held = setTimeout(function again() { step(by); held = setTimeout(again, 90); }, 380);
        });
        window.addEventListener('pointerup', stop);
        window.addEventListener('pointercancel', stop);
        $('load').addEventListener('click', function (e) {
            var b = e.target.closest('button'), act = b && b.dataset.coal;
            if (act === 'close') post('close');
            else if (act === 'all') { n = Math.max(1, most()); draw(); }
            else if (act === 'load' && most()) { b.disabled = true; post('coal_load', { n: n }); }
        });

        return { init: function (text) { T = text; }, show: show, side: side, open: open, close: close, fresh: fresh, loading: function () { return !!d; } };
    };
})();
