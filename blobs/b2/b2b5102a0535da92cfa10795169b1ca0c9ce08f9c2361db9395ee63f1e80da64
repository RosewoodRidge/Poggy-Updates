/* ==========================================================================
   poggy_police — the duty card.

   The client sends { type = 'dutycard:show', card, labels, hm } whenever the
   card changes and { type = 'dutycard:hide' } when you go off duty or hide
   it with /dutycard. The clock counts here from card.elapsed; the server
   never needs to send a tick. Never takes the mouse (pointer-events: none).
   Text is written with textContent; no colour is named here (duty.css).
   ========================================================================== */
(function () {
    'use strict';

    var PP = window.PP;
    if (!PP) return;
    var h = PP.h;
    var el = null, timer = null, state = null;

    function hm(sec, units) {
        sec = Math.max(0, Math.floor(Number(sec) || 0));
        var hrs = Math.floor(sec / 3600), min = Math.floor((sec % 3600) / 60);
        return hrs + ' ' + units.h + ' ' + (min < 10 ? '0' : '') + min + ' ' + units.m;
    }

    function clock(sec) {
        sec = Math.max(0, Math.floor(Number(sec) || 0));
        function p(n) { return (n < 10 ? '0' : '') + n; }
        return Math.floor(sec / 3600) + ':' + p(Math.floor((sec % 3600) / 60)) + ':' + p(sec % 60);
    }

    function row(label, valueEl) {
        return h('div.pp-dutycard__row', null, [h('span.pp-dutycard__label', { text: label }), valueEl]);
    }

    function render() {
        if (!state) return;
        var c = state.card || {}, L = state.labels || {}, units = state.hm || { h: 'h', m: 'm' };
        var gone = (Date.now() - state.at) / 1000;
        if (!el) {
            el = h('div.pp-dutycard', { id: 'dutycard' });
            document.body.appendChild(el);
        }
        PP.clear(el);
        el.classList.remove('hidden');
        el.classList.toggle('is-help', !!c.help);
        el.classList.toggle('is-afk', !!c.afk);
        ['top-left', 'right', 'bottom-right'].forEach(function (p) { el.classList.toggle('at-' + p, state.pos === p); });
        el.appendChild(h('div.pp-dutycard__head', null, [
            h('span', { text: c.callsign || L.title || '' }),
            h('span.pp-dutycard__rank', { text: c.rank || '' })
        ]));
        el.appendChild(row(L.status || '', h('span.pp-dutycard__value.pp-dutycard__status', { text: c.status || '' })));
        if (c.call) el.appendChild(row(L.call || '', h('span.pp-dutycard__value', { text: c.call })));
        el.appendChild(row(L.since || '', h('span.pp-dutycard__value.pg-num', { text: clock(c.elapsed + gone) })));
        if (c.paidShift) el.appendChild(row(L.shift || '', h('span.pp-dutycard__value.pg-num', { text: c.paidShift })));
        var week = hm(c.weekSeconds + gone, units) + (c.weekPaid ? ' · ' + c.weekPaid : '');
        el.appendChild(row(L.week || '', h('span.pp-dutycard__value.pg-num', { text: week })));
        el.appendChild(h('div.pp-dutycard__afk', { text: L.afk || '', class: c.afk ? '' : 'hidden' }));
    }

    function show(m) {
        state = { card: m.card || {}, labels: m.labels || {}, hm: m.hm, pos: m.position || 'top-right', at: Date.now() };
        render();
        if (!timer) timer = setInterval(render, 1000);
    }

    function hide() {
        state = null;
        if (timer) { clearInterval(timer); timer = null; }
        if (el) el.classList.add('hidden');
    }

    // Routed by app.js: 'dutycard:show' -> message('show', m). Not a mouse view,
    // so it is never passed to PP.show.
    PP.registerView('dutycard', {
        message: function (sub, m) {
            if (sub === 'show') show(m || {});
            else if (sub === 'hide') hide();
        }
    });
})();
