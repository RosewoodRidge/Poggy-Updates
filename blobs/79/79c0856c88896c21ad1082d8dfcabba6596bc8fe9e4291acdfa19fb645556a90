/* ==========================================================================
   poggy_police — the page shell.

   One page for everything the script draws: the alert cards lawmen see
   (alert.js, never takes the mouse), the event designer (designer.js) and,
   later, the Sheriff's Ledger. This file holds what they share: the one NUI
   channel ("ask"), the strings from translations.lua, a DOM builder, toasts,
   and which view has the mouse.

   Text anyone typed is written with textContent, never innerHTML. No colour
   is named here: state goes on classes and app.css colours them.
   ========================================================================== */
(function () {
    'use strict';

    var RES = (typeof GetParentResourceName === 'function') ? GetParentResourceName() : 'poggy_police';

    var PP = window.PP = {
        res: RES,
        strings: {},
        volume: 0.4,
        views: {},
        current: null
    };

    // ------------------------------------------------------------ transport

    // The browser mock (tools\police-mock) sets window.__ppPost; the game never does.
    PP.post = function (name, body) {
        if (typeof window.__ppPost === 'function') {
            return Promise.resolve(window.__ppPost(name, body || {}));
        }
        return fetch('https://' + RES + '/' + name, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json; charset=UTF-8' },
            body: JSON.stringify(body || {})
        }).then(function (r) { return r.json(); })
          .catch(function () { return { ok: false, message: PP.t('d_err_noanswer') }; });
    };

    /** channel "designer" (the Ledger later). Always resolves to a table. */
    PP.ask = function (channel, action, payload) {
        return PP.post('ask', { channel: channel, action: action, payload: payload || {} })
            .then(function (r) { return (r && typeof r === 'object') ? r : { ok: false }; });
    };

    // ------------------------------------------------------------ strings

    PP.setStrings = function (s) {
        if (!s || typeof s !== 'object') return;
        Object.keys(s).forEach(function (k) { PP.strings[k] = String(s[k]); });
    };

    /** A string from translations.lua; %s / %d filled from the arguments, %% is a percent sign. */
    PP.t = function (key) {
        var text = PP.strings[key];
        if (text === undefined) text = key;
        var args = Array.prototype.slice.call(arguments, 1), i = 0;
        return String(text).replace(/%([sd%])/g, function (_, c) {
            if (c === '%') return '%';
            return i < args.length ? String(args[i++]) : '';
        });
    };

    // ------------------------------------------------------------ DOM

    /** h('div.pg-row.pp-ev', { text, onclick, ... }, [children]) */
    PP.h = function (spec, attrs, kids) {
        var parts = spec.split('.'), el = document.createElement(parts[0] || 'div');
        if (parts.length > 1) el.className = parts.slice(1).join(' ');
        if (attrs) Object.keys(attrs).forEach(function (k) {
            var v = attrs[k];
            if (v === undefined || v === null || v === false) return;
            if (k === 'text') el.textContent = v;
            else if (k.slice(0, 2) === 'on') el.addEventListener(k.slice(2), v);
            else if (k === 'class') el.className += ' ' + v;
            else if (k === 'disabled' || k === 'value' || k === 'checked' || k === 'readOnly') el[k] = v;
            else el.setAttribute(k, v === true ? '' : v);
        });
        (kids || []).forEach(function (c) {
            if (c === null || c === undefined || c === false) return;
            el.appendChild(typeof c === 'string' ? document.createTextNode(c) : c);
        });
        return el;
    };
    PP.clear = function (el) { while (el && el.firstChild) el.removeChild(el.firstChild); };
    PP.$ = function (id) { return document.getElementById(id); };

    PP.toast = function (text, kind) {
        var box = PP.$('toasts');
        if (!box || !text) return;
        var el = PP.h('div.pp-toast', { text: text, class: kind === 'error' ? 'is-error' : (kind === 'ok' ? 'is-ok' : '') });
        box.appendChild(el);
        setTimeout(function () { if (el.parentNode) el.parentNode.removeChild(el); }, kind === 'error' ? 5200 : 3200);
    };

    // ------------------------------------------------------------ views

    /** view = { message(m), key(e) -> handled, hide() } */
    PP.registerView = function (name, view) { PP.views[name] = view; };

    PP.show = function (name) {
        Object.keys(PP.views).forEach(function (n) {
            var el = PP.$('view-' + n);
            if (el) el.classList.toggle('hidden', n !== name);
        });
        PP.current = name;
    };

    /** Hide the view here and give the mouse back to the game. */
    PP.close = function () {
        var name = PP.current;
        if (!name) return;
        var el = PP.$('view-' + name);
        if (el) el.classList.add('hidden');
        PP.current = null;
        PP.post('close', { view: name });
    };

    // ------------------------------------------------------------ messages

    window.addEventListener('message', function (e) {
        var m = e.data || {};
        var type = typeof m.type === 'string' ? m.type : '';
        if (type === 'strings') {
            PP.setStrings(m.strings);
            if (typeof m.volume === 'number') PP.volume = m.volume;
        } else if (type === 'alert') {
            if (window.PPAlert) window.PPAlert.show(m.alert, m);
        } else if (type === 'alert:update') {
            if (window.PPAlert) window.PPAlert.update(m.callId, m.patch);
        } else if (type === 'alert:notice') {
            if (window.PPAlert) window.PPAlert.notice(m.notice);
        } else if (type === 'alert:clear') {
            if (window.PPAlert) window.PPAlert.clear(m.callId);
        } else if (type === 'close') {
            var v = PP.current && PP.views[PP.current];
            if (v && v.hide) v.hide();
            var el = PP.current && PP.$('view-' + PP.current);
            if (el) el.classList.add('hidden');
            PP.current = null;
        } else {
            var cut = type.indexOf(':');
            var view = cut > 0 && PP.views[type.slice(0, cut)];
            if (view && view.message) view.message(type.slice(cut + 1), m);
        }
    });

    document.addEventListener('keydown', function (e) {
        var v = PP.current && PP.views[PP.current];
        if (v && v.key) v.key(e);
    });

    // Ask for the strings once the page is up (the client may have sent them
    // before the page could hear).
    function hello() {
        PP.post('uiReady', {}).then(function (r) {
            if (r && r.strings) PP.setStrings(r.strings);
            if (r && typeof r.volume === 'number') PP.volume = r.volume;
        });
    }
    if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', hello); else hello();
})();
