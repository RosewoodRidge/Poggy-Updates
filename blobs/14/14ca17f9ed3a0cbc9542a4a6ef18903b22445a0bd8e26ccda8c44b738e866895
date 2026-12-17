/* ==========================================================================
   poggy_police — the website link card (/mdtlink).

   The client sends { type = 'linkcard:set', card }. The card is a code with its
   steps and a countdown ({ title, steps, code, seconds, left, foot }), a short
   answer ({ title, text, kind, seconds }) or { hide: true }. It goes away by
   itself when its time is up. Never takes the mouse (duty.css).
   Text is written with textContent; no colour is named here.
   ========================================================================== */
(function () {
    'use strict';

    var PP = window.PP;
    if (!PP) return;
    var h = PP.h;
    var el = null, timer = null, left = null, until = 0;

    function clear() {
        if (timer) { clearInterval(timer); timer = null; }
        if (el) el.classList.add('hidden');
    }

    function tick() {
        var s = Math.ceil((until - Date.now()) / 1000);
        if (s <= 0) { clear(); return; }
        if (left) left.textContent = Math.floor(s / 60) + ':' + (s % 60 < 10 ? '0' : '') + (s % 60);
    }

    function set(c) {
        clear();
        if (c.hide) return;
        if (!el) {
            el = h('div.pp-linkcard', { id: 'linkcard' });
            document.body.appendChild(el);
        }
        PP.clear(el);
        left = null;
        el.className = 'pp-linkcard' + (c.kind === 'error' || c.kind === 'success' ? ' is-' + c.kind : '');
        el.appendChild(h('div.pp-linkcard__title', { text: c.title || '' }));
        if (c.text) el.appendChild(h('div', { text: c.text }));
        if (c.code) {
            el.appendChild(h('ol.pp-linkcard__steps', null, (c.steps || []).map(function (s) { return h('li', { text: s }); })));
            el.appendChild(h('div.pp-linkcard__code.pg-num', { text: c.code }));
            left = h('span.pg-num');
            var time = h('span', { text: (c.left || '') + ' ' });
            time.appendChild(left);
            el.appendChild(h('div.pp-linkcard__foot', null, [h('span', { text: c.foot || '' }), time]));
        }
        until = Date.now() + (Number(c.seconds) || 10) * 1000;
        tick();
        timer = setInterval(tick, 500);
    }

    // Routed by app.js: 'linkcard:set' -> message('set', m).
    PP.registerView('linkcard', {
        message: function (sub, m) { if (sub === 'set') set((m && m.card) || {}); }
    });
})();
