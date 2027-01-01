// Poggy's Trains: the instrument for carrying goods level (Config.Cargo.Balance). img/balance.webp is the housing, drawn once;
// the dial's marks, the needle with its crate and the sparks move on top of it. client/cl_balance.lua does the sums.
(function () {
    'use strict';
    window.TrainBalance = function (esc, sound, money) {
        var $ = function (id) { return document.getElementById(id); };
        var T = {}, box = $('balance'), on = false, x = 0, seen = 0, v = 0, grade = '', near = false, last = 0, live = false, hideAt, ended = false, marks = null;
        var canvas = $('bl-sparks'), g = canvas.getContext('2d'), bits = [];
        var SWING = 47;                               // degrees of the needle at which it is dropped

        function at(r, deg) { var a = deg * Math.PI / 180; return (r * Math.sin(a)).toFixed(2) + ' ' + (-r * Math.cos(a)).toFixed(2); }
        function band(r0, r1, a, b, cls) {
            return '<path class="' + cls + '" d="M' + at(r1, a) + 'A' + r1 + ' ' + r1 + ' 0 0 1 ' + at(r1, b) + 'L' + at(r0, b) + 'A' + r0 + ' ' + r0 + ' 0 0 0 ' + at(r0, a) + 'Z"/>';
        }
        function face() {
            var s = '', level = 12.7, i;
            s += band(42.2, 46.8, -level, level, 'b-level') + band(42.2, 46.8, -34, -level - .6, 'b-fair') + band(42.2, 46.8, level + .6, 34, 'b-fair')
               + band(42.2, 46.8, -SWING, -34.6, 'b-bad') + band(42.2, 46.8, 34.6, SWING, 'b-bad');
            for (i = -12; i <= 12; i++) {
                var d = i / 12 * SWING, big = i % 3 === 0;
                s += '<path class="b-tick' + (big ? ' is-big' : '') + '" d="M' + at(41.4, d) + 'L' + at(big ? 38.4 : 40, d) + '"/>';
            }
            // the maker's plumb line, and the words on the paper
            s += '<path class="b-plumb" d="M0 -37V-22"/>';
            $('bl-face').innerHTML = s;
        }

        // ── sparks ───────────────────────────────────────────────────
        function burst(n, kind) {
            var css = getComputedStyle(document.documentElement), inks = (kind === 'chips' ? ['--ink-brass', '--ink-face', '--ink-warm'] : ['--ink-fire-5', '--ink-fire-4', '--ink-warm']).map(function (k) { return css.getPropertyValue(k); });
            var s = canvas.width / 140, a0 = x * SWING * Math.PI / 180, cx = (70 + 32 * Math.sin(a0)) * s, cy = (82 - 32 * Math.cos(a0)) * s;
            for (var i = 0; i < n; i++) {
                var a = Math.random() * Math.PI * 2, f = (.25 + Math.random()) * (kind === 'chips' ? 55 : 70) * s;
                bits.push({ x: cx, y: cy, vx: Math.cos(a) * f, vy: Math.sin(a) * f - 25 * s, r: (kind === 'chips' ? 1 : .5 + Math.random() * .8) * s, t: 0, life: .6 + Math.random() * .8, ink: inks[i % 3], spin: Math.random() * 6, chip: kind === 'chips' });
            }
        }
        function sparks(dt) {
            g.clearRect(0, 0, canvas.width, canvas.height);
            var fall = canvas.width * .9;
            bits = bits.filter(function (b) { return (b.t += dt) < b.life; });
            bits.forEach(function (b) {
                b.vy += fall * dt; b.vx *= 1 - 1.2 * dt; b.x += b.vx * dt; b.y += b.vy * dt;
                var k = 1 - b.t / b.life;
                g.fillStyle = 'rgba(' + b.ink + ',' + k.toFixed(2) + ')';
                if (b.chip) { g.save(); g.translate(b.x, b.y); g.rotate(b.spin + b.t * 9); g.fillRect(-b.r * 1.6, -b.r * .5, b.r * 3.2, b.r); g.restore(); return; }
                g.beginPath(); g.arc(b.x, b.y, b.r * (.4 + .6 * k), 0, 7); g.fill();
            });
        }

        // ── every picture ────────────────────────────────────────────
        function frame(now) {
            if (!live) return;
            var dt = Math.min(.05, (now - last) / 1000); last = now;
            if (!ended) {                             // the game says it thirty times a second: glide between
                v += ((x - seen) * 420 - v * 30) * dt; seen += v * dt;
            }
            var deg = Math.max(-1.08, Math.min(1.08, seen)) * SWING;
            $('bl-needle').setAttribute('transform', 'rotate(' + deg.toFixed(2) + ')');
            // the crate leans further than what it stands on
            $('bl-crate').setAttribute('transform', 'translate(0 -24) rotate(' + (seen * 13).toFixed(2) + ')');
            sparks(dt);
            requestAnimationFrame(frame);
        }
        function run(yes) {
            if (yes === live) return;
            live = yes;
            if (!yes) { bits = []; return; }
            canvas.width = Math.round(box.offsetWidth || 400); canvas.height = Math.round(canvas.width * 89 / 140);
            last = performance.now(); requestAnimationFrame(frame);
        }
        function flag(name, yes) { box.classList.toggle(name, !!yes); }
        function words() {
            var g = T.balance || {}, w = grade && Math.abs(x) <= .27 ? g.steady : g.level;
            if ($('bl-word').textContent !== w) $('bl-word').textContent = w || '';
        }
        function studs() {
            $('bl-studs').innerHTML = (marks || []).map(function (m) { return '<i class="is-' + esc(m) + '"></i>'; }).join('');
        }
        function hide() { clearTimeout(hideAt); on = false; ended = false; box.className = 'balance hidden'; run(false); }

        face();
        return {
            init: function (text) { T = text; },
            marks: function (m) { if (JSON.stringify(m) !== JSON.stringify(marks)) { marks = m || null; studs(); } },
            show: function (d) {
                if (d.on) {
                    clearTimeout(hideAt);
                    on = true; ended = false; near = false; grade = ''; x = seen = v = 0; bits = [];
                    box.className = 'balance'; studs(); words(); void box.offsetWidth; box.classList.add('is-in'); run(true);
                } else if (!d.wait) hide();
                else if (on && !ended) { clearTimeout(hideAt); hideAt = setTimeout(hide, 1500); }      // how it went is still to come
            },
            lean: function (d) {
                if (!on || ended) return;
                x = d.x; near = !!d.near; grade = d.g;
                var off = Math.abs(x);
                flag('is-level', off <= .27); flag('is-far', off > .72);
                flag('want-q', !near && x > .27); flag('want-e', !near && x < -.27);
                words();
            },
            tap: function (d) {
                var k = $(d.side < 0 ? 'bl-q' : 'bl-e');
                k.classList.remove('is-hit'); void k.offsetWidth; k.classList.add('is-hit');
            },
            end: function (d) {
                var g = T.balance || {}, good = d.grade === 'perfect' || d.grade === 'excellent', lost = d.grade === 'dropped' || d.grade === 'broken';
                clearTimeout(hideAt);
                box.className = 'balance is-in is-over is-' + d.grade + (d.load ? ' is-whole' : '');
                ended = true; on = true;
                if (!lost) x = seen = 0; else seen = (seen < 0 ? -1 : 1) * 1.08;
                run(true);
                $('bl-stamp').innerHTML = '<b>' + esc(d.load ? g.whole : g[d.grade]) + '</b>' + (lost ? '' : '<span>+' + money((d.pay || 0) + (d.load || 0)) + '</span>');
                $('bl-word').textContent = '';
                if (good) burst(d.load ? 120 : d.grade === 'perfect' ? 60 : 22);
                if (d.load) setTimeout(function () { if (ended) burst(90); }, 380);
                if (d.grade === 'broken') burst(46, 'chips');
                sound({ perfect: 'perfect', excellent: 'excellent', dropped: 'dropped', broken: 'broken' }[d.grade] || 'ding');
                hideAt = setTimeout(hide, d.load ? 3800 : 2300);
            },
            off: hide
        };
    };
})();
