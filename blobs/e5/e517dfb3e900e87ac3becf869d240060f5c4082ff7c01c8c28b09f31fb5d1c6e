/* ==========================================================================
   poggy_police — the alert card.

   One component, two places: the card a lawman sees on his screen when a
   witness reports (the client sends { type = 'alert', alert = payload } and
   { type = 'alert:clear', callId }), and the designer's live preview, so the
   owner sees exactly what the law will see, in the current theme.

   The payload (contract §4): { callId, eventId, label, code, priority, title,
   message, town, area = { x, y, radius }, blip, sound, witnesses, test, at }.

   Cards never take the mouse (pointer-events: none in app.css).
   ========================================================================== */
(function () {
    'use strict';

    var PP = window.PP;
    var h = PP.h;
    var MAX = 4;              // cards on screen at once
    var SHOW = 14;            // seconds a card stays, unless the message says otherwise
    var cards = {};           // callId -> { el, timer }
    var order = [];

    var PRI_PILL = ['', 'pg-pill--info', 'pg-pill--warning', 'pg-pill--danger'];

    function pri(n) {
        n = Math.floor(Number(n));
        return (n >= 0 && n <= 3) ? n : 1;
    }

    function clock(at) {
        var d = (typeof at === 'number' && at > 0) ? new Date(at * 1000) : new Date();
        function p(n) { return (n < 10 ? '0' : '') + n; }
        return p(d.getHours()) + ':' + p(d.getMinutes());
    }

    /** Build a card. opts.preview: no timer, no sound. */
    function render(a, opts) {
        a = a || {};
        opts = opts || {};
        var p = pri(a.priority);
        var head = h('div.pp-alert__head', null, [
            a.code ? h('span.pg-pill.pg-pill--accent.pg-num', { text: String(a.code) }) : null,
            h('span.pg-pill', { class: PRI_PILL[p], text: PP.t('a_pri_' + p) }),
            a.test ? h('span.pg-pill.pg-pill--info', { text: PP.t('a_test') }) : null,
            h('span.pp-alert__time.pg-num', { text: clock(a.at) })
        ]);
        var foot = [];
        if (a.town) foot.push(h('span', { text: String(a.town) }));
        else foot.push(h('span', { text: PP.t('a_wilds') }));
        var n = Math.floor(Number(a.witnesses) || 0);
        if (n > 0) {
            foot.push(h('span', null, [
                h('span.pg-num', { text: String(n) }),
                document.createTextNode(' ' + (n === 1 ? PP.t('a_witness_one') : PP.t('a_witness_many')))
            ]));
        }
        if (a.area && Number(a.area.radius) > 0) {
            foot.push(h('span', null, [
                document.createTextNode(PP.t('a_area') + ' '),
                h('span.pg-num', { text: Math.round(Number(a.area.radius)) + ' m' })
            ]));
        }
        if (a.label && a.title && String(a.label) !== String(a.title)) foot.push(h('span', { text: String(a.label) }));

        var el = h('div.pp-alert', { class: 'pp-pri-' + p + (a.test ? ' is-test' : '') + (opts.preview ? '' : ' pp-alert--in') }, [
            head,
            h('div.pp-alert__title', { text: String(a.title || a.label || PP.t('a_default_title')) }),
            a.message ? h('div.pp-alert__msg', { text: String(a.message) }) : null,
            h('div.pp-alert__foot', null, foot)
        ]);
        return el;
    }

    var audio = null;
    var rangAt = 0;
    /** An event's sound: "whistle" for the law, "alert" is the bell, "none" is
        silence, anything else a file in ui/sfx. With the default volume (0.4)
        the bell plays at 10% of its file and the whistle, a quiet recording,
        at 40%. A caller who is also the one alerted hears only the first. */
    function sound(name) {
        if (!name || name === 'none') return;
        name = String(name);
        var gain = 1;
        if (name === 'alert') name = 'bell';
        if (name === 'bell' || name === 'whistle') {
            if (Date.now() - rangAt < 700) return;
            rangAt = Date.now();
            gain = name === 'bell' ? 0.25 : 1;
        }
        if (!/^[a-z0-9_]+$/i.test(name)) return;
        try {
            audio = new Audio('sfx/' + name + '.mp3');
            audio.volume = Math.max(0, Math.min(1, PP.volume * gain));
            var p = audio.play();
            if (p && p.catch) p.catch(function (e) { console.log('[poggy_police] sound "' + name + '" did not play: ' + e); });
        } catch (e) { /* no audio */ }
    }

    function remove(id) {
        var c = cards[id];
        if (!c) return;
        clearTimeout(c.timer);
        delete cards[id];
        order = order.filter(function (x) { return x !== id; });
        c.el.classList.add('pp-alert--out');
        setTimeout(function () { if (c.el.parentNode) c.el.parentNode.removeChild(c.el); }, 280);
    }

    function arm(id, seconds) {
        var c = cards[id];
        if (!c) return;
        clearTimeout(c.timer);
        c.timer = setTimeout(function () { remove(id); }, Math.max(3, seconds) * 1000);
    }

    /** A new call on the HUD (or a merged call: same callId replaces its card). */
    function show(a, m) {
        if (!a || typeof a !== 'object') return;
        var box = PP.$('alerts');
        if (!box) return;
        var id = String(a.callId !== undefined ? a.callId : ('c' + Date.now()));
        var seconds = Number(m && m.seconds) || SHOW;
        var el = render(a);
        if (cards[id]) {
            box.replaceChild(el, cards[id].el);
            cards[id].el = el;
            cards[id].data = a;
        } else {
            box.insertBefore(el, box.firstChild);
            cards[id] = { el: el, data: a };
            order.push(id);
            while (order.length > MAX) remove(order[0]);
            if (!(m && m.silent)) sound(a.sound);
        }
        arm(id, seconds);
    }

    /** More witnesses, a tighter area: redraw the card with the patch applied. */
    function update(callId, patch) {
        var id = String(callId), c = cards[id];
        if (!c || !patch || typeof patch !== 'object') return;
        var a = {};
        Object.keys(c.data || {}).forEach(function (k) { a[k] = c.data[k]; });
        Object.keys(patch).forEach(function (k) { a[k] = patch[k]; });
        var el = render(a, { preview: true });
        c.el.parentNode.replaceChild(el, c.el);
        c.el = el;
        c.data = a;
        arm(id, SHOW);
    }

    /** What a caller is told after /callpolice and the like. One at a time. */
    function notice(n) {
        var box = PP.$('alerts');
        if (!box || !n || !n.message) return;
        var id = 'notice';
        var kind = /^(sent|nobody|wait|refused)$/.test(n.kind) ? n.kind : 'sent';
        if (cards[id]) {
            clearTimeout(cards[id].timer);
            box.removeChild(cards[id].el);
            delete cards[id];
        }
        var el = h('div.pp-alert.pp-alert--in', { class: 'pp-notice-' + kind }, [
            h('div.pp-alert__title', { text: String(n.title || '') }),
            h('div.pp-alert__msg', { text: String(n.message) })
        ]);
        box.insertBefore(el, box.firstChild);
        cards[id] = { el: el };
        sound('bell');
        arm(id, 8);
    }

    window.PPAlert = {
        render: render,
        notice: notice,
        show: show,
        update: update,
        clear: function (callId) { if (callId === undefined || callId === null) Object.keys(cards).forEach(remove); else remove(String(callId)); }
    };
})();
