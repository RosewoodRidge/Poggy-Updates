/* ==========================================================================
   poggy_police — the event designer.

   Left: the events. Middle: the open event as five cards, WHEN / IF /
   WITNESS / THEN / AFTER, and a plain-English sentence made from it.
   Right: the alert exactly as the law will see it, a sample description,
   Test fire, Copy call and the event's last incidents.

   The definition (contract §2) is edited as one object with an undo stack.
   Every change is checked by the server (validate) and shown at the field it
   belongs to. Nothing is trusted from here: the server checks the owner's
   right to design on every call.

   Paths: fields carry data-path in the server's style, with list positions
   counted from 1 ("sources.listen.1.event"), so an error the server names
   lands on its field.
   ========================================================================== */
(function () {
    'use strict';

    var PP = window.PP, h = PP.h, t = PP.t, clear = PP.clear;

    var CATEGORIES = ['robbery', 'violence', 'theft', 'property', 'disorder', 'contraband', 'custom'];
    var DETECTORS = ['shooting', 'threatening', 'melee', 'lasso', 'trampling', 'hijacking', 'hostage', 'looting',
        'poaching', 'hogtie', 'explosion', 'disarm', 'wagon_loot'];
    var WHILES = ['weapon_drawn', 'aiming', 'masked', 'mounted', 'on_foot', 'carrying_hogtied'];
    var MODS = ['night', 'masked', 'in_town', 'interior', 'lantern_held', 'raining', 'mounted'];
    var CARDS = ['when', 'if', 'witness', 'then', 'after'];
    var CARD_OF = { sources: 'when', conditions: 'if', witness: 'witness', alert: 'then', consequences: 'after' };
    var BLIPS = ['blip_ambient_law', 'blip_robbery_bank', 'blip_ambient_bounty_target', 'blip_mp_attack_target'];

    var D = {
        list: [], meta: {}, q: '',
        curId: null, def: null, saved: null, isNew: false,
        undo: [], redo: [], lastPath: null, lastAt: 0,
        errors: [], cards: loadCards(),
        accuracy: 70, seed: 1, sample: '', sampleTitle: '',
        alsoLaw: false, copy: false, incidents: [],
        pick: null, dialog: null, changedElsewhere: false
    };
    var R = {};           // element references
    var timers = {};

    function loadCards() {
        try { var v = JSON.parse(window.localStorage.getItem('pp-designer-cards') || 'null'); if (v && typeof v === 'object') return v; } catch (e) { /* none */ }
        return { when: true, if: false, witness: true, then: true, after: false };
    }
    function saveCards() { try { window.localStorage.setItem('pp-designer-cards', JSON.stringify(D.cards)); } catch (e) { /* private */ } }

    // ================================================================ data helpers

    function copy(o) { return o === undefined ? undefined : JSON.parse(JSON.stringify(o)); }
    function snap() { return JSON.stringify(D.def); }
    function dirty() { return !!D.def && (D.isNew || snap() !== D.saved); }

    /** Lua hands back {} for an empty list and objects for sparse ones. */
    function arr(v) {
        if (Array.isArray(v)) return v;
        if (v && typeof v === 'object') {
            var keys = Object.keys(v);
            if (!keys.length) return [];
            if (keys.every(function (k) { return /^\d+$/.test(k); })) {
                return keys.sort(function (a, b) { return a - b; }).map(function (k) { return v[k]; });
            }
        }
        return [];
    }
    function vec(v, n) {
        if (v && !Array.isArray(v) && typeof v === 'object' && ('x' in v)) {
            return n === 2 ? [Number(v.x) || 0, Number(v.y) || 0] : [Number(v.x) || 0, Number(v.y) || 0, Number(v.z) || 0];
        }
        var a = arr(v).map(function (x) { return Number(x) || 0; });
        while (a.length < n) a.push(0);
        return a.slice(0, n);
    }
    function obj(v) { return (v && typeof v === 'object' && !Array.isArray(v)) ? v : {}; }

    /** Give a definition from the server the shape the page edits. */
    function shape(def) {
        def = obj(copy(def));
        var s = def.sources = obj(def.sources);
        s.resources = arr(s.resources);
        s.listen = arr(s.listen).map(function (l) {
            l = obj(l);
            l.match = arr(l.match);
            l.suspect = obj(l.suspect); if (!('arg' in l.suspect) && !l.suspect.source) l.suspect = { source: true };
            l.where = obj(l.where); if (!('arg' in l.where) && !l.where.suspect && !l.where.fixed) l.where = { suspect: true };
            if (l.raisedBy !== 'client') l.raisedBy = 'server';
            return l;
        });
        s.zones = arr(s.zones).map(function (z) {
            z = obj(z);
            z['while'] = arr(z['while']);
            if (z.shape === 'poly') z.points = arr(z.points).map(function (p) { return vec(p, 2); });
            else { z.shape = 'sphere'; z.center = vec(z.center, 3); }
            return z;
        });
        s.game = arr(s.game).map(function (g) { g = obj(g); if (g.options === undefined || Array.isArray(g.options)) g.options = {}; return g; });
        if (s.command && typeof s.command !== 'object') s.command = null;
        var c = def.conditions = obj(def.conditions);
        c.hours = (c.hours && arr(c.hours).length === 2) ? arr(c.hours) : null;
        c.towns = arr(c.towns);
        c.suspectJobsExempt = arr(c.suspectJobsExempt);
        c.cooldown = obj(c.cooldown);
        var w = def.witness = obj(def.witness);
        w.modifiers = arr(w.modifiers);
        w.reportDelay = vec(w.reportDelay, 2);
        w.silencing = obj(w.silencing);
        w.silencing.bribe = obj(w.silencing.bribe);
        w.silencing.bribe.price = vec(w.silencing.bribe.price, 2);
        var a = def.alert = obj(def.alert);
        a.jobs = arr(a.jobs);
        a.grades = a.grades ? arr(a.grades) : null;
        a.area = obj(a.area);
        a.blip = obj(a.blip);
        a.npcLaw = obj(a.npcLaw);
        var q = def.consequences = obj(def.consequences);
        q.evidence = arr(q.evidence);
        def.meta = obj(def.meta);
        return def;
    }

    function segs(path) { return String(path).split('.'); }
    function getp(o, path) {
        var p = segs(path);
        for (var i = 0; i < p.length; i++) {
            if (o === null || o === undefined) return undefined;
            o = o[p[i]];
        }
        return o;
    }
    function setp(o, path, v) {
        var p = segs(path);
        for (var i = 0; i < p.length - 1; i++) {
            var k = p[i];
            if (o[k] === null || o[k] === undefined || typeof o[k] !== 'object') o[k] = /^\d+$/.test(p[i + 1]) ? [] : {};
            o = o[k];
        }
        o[p[p.length - 1]] = v;
    }
    /** "sources.listen.0.event" (JS) -> "sources.listen.1.event" (Lua, as the server says it). */
    function lua(path) { return segs(path).map(function (s) { return /^\d+$/.test(s) ? String(Number(s) + 1) : s; }).join('.'); }
    function normErr(path) { return String(path || '').replace(/\[(\d+)\]/g, '.$1').replace(/^\./, ''); }

    // ================================================================ editing

    /** Change one value. opts.typing: coalesce with the last change of the same field. opts.render: rebuild the editor. */
    function commit(path, value, opts) {
        opts = opts || {};
        var now = Date.now();
        if (!(opts.typing && D.lastPath === path && now - D.lastAt < 1200)) {
            D.undo.push(snap());
            if (D.undo.length > 200) D.undo.shift();
            D.redo = [];
        }
        D.lastPath = opts.typing ? path : null;
        D.lastAt = now;
        setp(D.def, path, value);
        if (opts.render) renderEditor(); else live();
        later('validate', validate, 600);
        if (/^alert\.(message|title)$/.test(path) || path === 'label' || path === 'code') later('sample', sample, 250);
    }
    /** Change the whole definition through a function (adding or removing rows). */
    function mutate(fn) {
        D.undo.push(snap());
        D.redo = [];
        D.lastPath = null;
        fn(D.def);
        renderEditor();
        later('validate', validate, 600);
    }
    function undo() {
        if (!D.undo.length) return;
        D.redo.push(snap());
        D.def = JSON.parse(D.undo.pop());
        D.lastPath = null;
        renderEditor(); later('validate', validate, 300); later('sample', sample, 200);
    }
    function redo() {
        if (!D.redo.length) return;
        D.undo.push(snap());
        D.def = JSON.parse(D.redo.pop());
        D.lastPath = null;
        renderEditor(); later('validate', validate, 300); later('sample', sample, 200);
    }
    function later(name, fn, ms) { clearTimeout(timers[name]); timers[name] = setTimeout(fn, ms); }

    // ================================================================ server calls

    function ask(action, payload) { return PP.ask('designer', action, payload); }

    function refreshList() {
        return ask('list', {}).then(function (r) {
            if (r.ok === false) return;
            D.list = arr(r.events);
            if (r.meta) D.meta = r.meta;
            renderList();
        });
    }

    function load(id) {
        return ask('get', { id: id }).then(function (r) {
            if (!r.ok || !r.def) { PP.toast(r.message || t('d_err_load'), 'error'); return; }
            take(r.def, false);
        });
    }

    function take(def, isNew) {
        D.def = shape(def);
        D.saved = isNew ? null : snap();
        D.isNew = !!isNew;
        D.curId = isNew ? null : D.def.id;
        D.undo = []; D.redo = []; D.lastPath = null;
        D.errors = []; D.copy = false; D.incidents = []; D.changedElsewhere = false;
        renderList(); renderEditor(); renderSide();
        sample(); validate();
        if (!isNew) incidents();
    }

    function validate() {
        if (!D.def) return;
        var at = snap();
        ask('validate', { def: D.def }).then(function (r) {
            if (!D.def || snap() !== at) return;          // stale
            D.errors = arr(r.errors);
            showErrors();
        });
    }

    function sample() {
        if (!D.def) return;
        ask('sample', { template: D.def.alert.message || '', title: D.def.alert.title || '', accuracy: D.accuracy, seed: D.seed,
            id: D.def.id, label: D.def.label, code: D.def.code }).then(function (r) {
            D.sample = (r && typeof r.text === 'string') ? r.text : '';
            D.sampleTitle = (r && typeof r.title === 'string') ? r.title : '';
            renderPreview();
        });
    }

    function incidents() {
        if (!D.def || D.isNew) { D.incidents = []; renderIncidents(); return; }
        var id = D.def.id;
        ask('incidents', { id: id, n: 6 }).then(function (r) {
            if (!D.def || D.def.id !== id) return;
            D.incidents = arr(r.incidents);
            renderIncidents();
        });
    }

    function save() {
        if (!D.def) return Promise.resolve(false);
        var sending = snap();
        R.save.disabled = true;
        return ask('save', { def: D.def, isNew: D.isNew }).then(function (r) {
            R.save.disabled = false;
            if (!r.ok) {
                D.errors = arr(r.errors);
                showErrors(true);
                PP.toast(r.message || t('d_err_save'), 'error');
                return false;
            }
            var stillSame = snap() === sending;
            if (r.def && stillSame) D.def = shape(r.def);
            D.saved = stillSame ? snap() : sending;
            D.isNew = false;
            D.curId = D.def.id;
            D.errors = arr(r.warnings);
            PP.toast(t('d_saved', D.def.label || D.def.id), 'ok');
            refreshList();
            renderEditor(); renderSide(); incidents();
            return true;
        });
    }

    // ================================================================ building blocks

    function field(path, label, control, opts) {
        opts = opts || {};
        return h('div.pp-f', { 'data-path': lua(path), class: opts.cls || '', title: opts.tip || null }, [
            label ? h('span.pg-label', { text: label }) : null,
            control
        ]);
    }

    function fText(path, label, opts) {
        opts = opts || {};
        var v = getp(D.def, path);
        var input = h('input.pg-input', { type: 'text', value: v === null || v === undefined ? '' : String(v),
            placeholder: opts.placeholder || '', readOnly: !!opts.readonly, maxlength: opts.max || 200, spellcheck: 'false' });
        if (!opts.readonly) input.addEventListener('input', function () {
            var val = input.value;
            if (opts.nullIfEmpty && val.trim() === '') val = null;
            commit(path, val, { typing: true });
        });
        if (opts.ref) opts.ref(input);
        return field(path, label, input, opts);
    }

    function fNum(path, label, opts) {
        opts = opts || {};
        var v = getp(D.def, path);
        var input = h('input.pg-input.pg-num', { type: 'number', value: (v === null || v === undefined) ? '' : String(v),
            min: opts.min, max: opts.max, step: opts.step || 'any', placeholder: opts.placeholder || '' });
        input.addEventListener('input', function () {
            var s = input.value.trim();
            var n = s === '' ? null : Number(s);
            if (n !== null && isNaN(n)) return;
            commit(path, n, { typing: true });
        });
        var ctl = opts.unit ? h('span.pp-f__unit', null, [input, h('span', { text: opts.unit })]) : input;
        return field(path, label, ctl, opts);
    }

    function fArea(path, label, opts) {
        opts = opts || {};
        var v = getp(D.def, path);
        var ta = h('textarea.pg-textarea', { rows: opts.rows || 3, spellcheck: 'false', placeholder: opts.placeholder || '' });
        ta.value = v === null || v === undefined ? '' : String(v);
        ta.addEventListener('input', function () { commit(path, ta.value, { typing: true }); });
        if (opts.ref) opts.ref(ta);
        return field(path, label, ta, opts);
    }

    function switchEl(on, text, onToggle) {
        var b = h('button.pp-switch', { type: 'button', class: on ? 'is-on' : '', 'aria-pressed': on ? 'true' : 'false' }, [
            h('span.pp-switch__track'), h('span', { text: text })
        ]);
        b.addEventListener('click', function (e) { e.preventDefault(); onToggle(!on); });
        return b;
    }
    function fSwitch(path, label, opts) {
        opts = opts || {};
        var on = !!getp(D.def, path);
        return h('div.pp-f', { 'data-path': lua(path), title: opts.tip || null }, [
            switchEl(on, label, function (v) { commit(path, v, { render: opts.render !== false }); })
        ]);
    }

    function chipsEl(options, isOn, onPick) {
        return h('div.pp-chips', null, options.map(function (o) {
            var b = h('button.pp-chip', { type: 'button', class: isOn(o.v) ? 'is-on' : '', text: o.label, title: o.tip || null });
            b.addEventListener('click', function (e) { e.preventDefault(); onPick(o.v); });
            return b;
        }));
    }
    function fChoice(path, label, options, opts) {
        opts = opts || {};
        var cur = getp(D.def, path);
        return field(path, label, chipsEl(options, function (v) { return v === cur; }, function (v) {
            if (v !== cur) commit(path, v, { render: true });
        }), opts);
    }
    function fMulti(path, label, options, opts) {
        var list = arr(getp(D.def, path));
        return field(path, label, chipsEl(options, function (v) { return list.indexOf(v) >= 0; }, function (v) {
            var next = list.slice(), i = next.indexOf(v);
            if (i >= 0) next.splice(i, 1); else next.push(v);
            commit(path, next, { render: true });
        }), opts);
    }

    /** A list typed as chips. opts.numbers, opts.quick = [{v,label}], opts.placeholder */
    function fTags(path, label, opts) {
        opts = opts || {};
        var list = arr(getp(D.def, path));
        var input = h('input', { type: 'text', placeholder: opts.placeholder || t('d_tags_add'), spellcheck: 'false' });
        function add(raw) {
            var parts = String(raw).split(/[,\s]+/).map(function (s) { return s.trim(); }).filter(Boolean);
            if (!parts.length) return;
            var next = list.slice();
            parts.forEach(function (p) {
                var v = opts.numbers ? Number(p) : p;
                if (opts.numbers && isNaN(v)) return;
                if (next.indexOf(v) < 0) next.push(v);
            });
            commit(path, next, { render: true });
            focusLater('[data-path="' + lua(path) + '"] input');
        }
        input.addEventListener('keydown', function (e) {
            if (e.key === 'Enter' || e.key === ',' || e.key === 'Tab') {
                if (input.value.trim()) { e.preventDefault(); add(input.value); }
            } else if (e.key === 'Backspace' && !input.value && list.length) {
                var next = list.slice(0, -1);
                commit(path, next, { render: true });
                focusLater('[data-path="' + lua(path) + '"] input');
            }
        });
        input.addEventListener('blur', function () { if (input.value.trim()) add(input.value); });
        var box = h('div.pp-tags', null, list.map(function (v, i) {
            var x = h('button', { type: 'button', text: '×', title: t('d_remove') });
            x.addEventListener('click', function (e) {
                e.preventDefault();
                var next = list.slice(); next.splice(i, 1);
                commit(path, next, { render: true });
            });
            return h('span.pp-tag', null, [h('span', { class: opts.numbers ? 'pg-num' : '', text: tagLabel(v) }), x]);
        }).concat([input]));
        box.addEventListener('click', function (e) { if (e.target === box) input.focus(); });
        var quick = null;
        if (opts.quick && opts.quick.length) {
            quick = h('div.pp-quick', null, opts.quick.filter(function (q) { return list.indexOf(q.v) < 0; }).map(function (q) {
                var b = h('button.pp-chip.pp-chip--add', { type: 'button', text: '+ ' + q.label });
                b.addEventListener('click', function (e) { e.preventDefault(); add(q.v); });
                return b;
            }));
        }
        return h('div.pp-f', { 'data-path': lua(path), class: opts.cls || '' }, [
            label ? h('span.pg-label', { text: label }) : null, box, quick
        ]);
    }
    function tagLabel(v) {
        if (v === '@law') return t('d_jobs_law');
        if (v === '@medical') return t('d_jobs_medical');
        return String(v);
    }

    function fSelect(path, label, options, opts) {
        opts = opts || {};
        var cur = getp(D.def, path);
        var sel = h('select.pg-select', null, options.map(function (o) {
            return h('option', { value: o.v, text: o.label, selected: String(o.v) === String(cur) ? 'selected' : null });
        }));
        sel.value = cur === undefined || cur === null ? '' : String(cur);
        sel.addEventListener('change', function () { commit(path, sel.value, { render: opts.render !== false }); });
        return field(path, label, sel, opts);
    }

    function fPair(path, label, opts) {
        opts = opts || {};
        var v = vec(getp(D.def, path), 2);
        function inp(i) {
            var input = h('input.pg-input.pg-num', { type: 'number', value: String(v[i]), min: opts.min, max: opts.max, step: opts.step || 'any' });
            input.addEventListener('input', function () {
                var n = Number(input.value);
                if (input.value.trim() === '' || isNaN(n)) return;
                var cur = vec(getp(D.def, path), 2); cur[i] = n;
                commit(path, cur, { typing: true });
            });
            return input;
        }
        var ctl = h('span.pp-pair', null, [inp(0), h('span', { text: t('d_to') }), inp(1), opts.unit ? h('span', { text: opts.unit }) : null]);
        return field(path, label, ctl, opts);
    }

    function sec(title, hint, tools, kids) {
        return h('div.pp-sec', null, [
            h('div.pp-sec__title', null, [h('span.pg-label', { text: title }), tools && tools.length ? h('div.pp-sec__tools', null, tools) : null]),
            hint ? h('div.pp-sec__hint', { text: hint }) : null
        ].concat(kids || []));
    }
    function btn(text, cls, fn, attrs) {
        var b = h('button.pg-btn', Object.assign({ type: 'button', text: text, class: cls || '' }, attrs || {}));
        b.addEventListener('click', function (e) { e.preventDefault(); fn(e); });
        return b;
    }
    function xBtn(fn) {
        var b = h('button.pp-x', { type: 'button', text: '×', title: t('d_remove') });
        b.addEventListener('click', function (e) { e.preventDefault(); fn(); });
        return b;
    }
    function focusLater(sel) { setTimeout(function () { var el = R.mid && R.mid.querySelector(sel); if (el) el.focus(); }, 0); }
    function opts(list, prefix) { return list.map(function (v) { return { v: v, label: t(prefix + v) }; }); }
    function num(v, d) { var n = Number(v); return isNaN(n) || v === null || v === undefined ? d : n; }

    // ================================================================ the shell

    function build() {
        var root = PP.$('view-designer');
        clear(root);
        R.dirty = h('span.pp-dirty', { title: t('d_unsaved') });
        R.sub = h('span.pp-top__sub');
        R.undo = btn(t('d_undo'), 'pg-btn--quiet', undo, { title: 'Ctrl+Z' });
        R.redo = btn(t('d_redo'), 'pg-btn--quiet', redo, { title: 'Ctrl+Y' });
        R.save = btn(t('d_save'), 'pg-btn--primary', save, { title: 'Ctrl+S' });
        R.save.appendChild(h('span.pp-kbd', { text: 'Ctrl+S' }));
        var close = h('button.pg-close', { type: 'button', text: '×', title: t('d_close') });
        close.addEventListener('click', function () { tryClose(); });

        R.search = h('input.pg-input', { type: 'text', placeholder: t('d_search'), spellcheck: 'false' });
        R.search.addEventListener('input', function () { D.q = R.search.value; renderList(); });
        R.list = h('div.pp-list');
        R.mid = h('div.pp-col.pp-col--mid');
        R.side = h('div.pp-col.pp-col--right');

        var panel = h('div.pg-panel.pp-designer', null, [
            h('div.pp-top', null, [
                h('h1.pg-title', { text: t('d_title') }), R.dirty, R.sub,
                h('span.pp-top__gap'), R.undo, R.redo, R.save, close
            ]),
            h('div.pp-body', null, [
                h('div.pp-col.pp-col--left', null, [
                    h('div.pp-search', null, [R.search]),
                    R.list,
                    h('div.pp-list-foot', null, [
                        btn('+ ' + t('d_new'), 'pg-btn--primary', function () { guard(newWizard); }),
                        btn(t('d_import'), 'pg-btn--quiet', importDialog),
                        btn(t('d_export'), 'pg-btn--quiet', exportDialog)
                    ])
                ]),
                R.mid,
                R.side
            ])
        ]);
        root.appendChild(panel);
        R.panel = panel;
    }

    // ================================================================ the list

    function filtered() {
        var q = D.q.trim().toLowerCase();
        return D.list.filter(function (e) {
            return !q || String(e.label || '').toLowerCase().indexOf(q) >= 0 || String(e.id || '').toLowerCase().indexOf(q) >= 0;
        });
    }

    function renderList() {
        if (!R.list) return;
        clear(R.list);
        var rows = filtered();
        if (D.isNew && D.def) {
            R.list.appendChild(h('div.pg-row.pp-ev.is-selected.is-enabled', null, [
                h('span.pp-ev__dot'),
                h('div.pp-ev__main', null, [
                    h('div.pp-ev__label', { text: D.def.label || t('d_new_event') }),
                    h('div.pp-ev__meta', null, [h('span.pg-pill.pg-pill--accent', { text: t('d_badge_new') })])
                ])
            ]));
        }
        if (!rows.length && !D.isNew) {
            R.list.appendChild(h('div.pp-list-empty', { text: D.list.length ? t('d_list_nomatch') : t('d_list_empty') }));
        }
        rows.forEach(function (e) {
            var on = e.enabled !== false;
            var dot = h('span.pp-ev__dot', { title: on ? t('d_click_disable') : t('d_click_enable') });
            dot.addEventListener('click', function (ev) {
                ev.stopPropagation();
                ask('toggle', { id: e.id, on: !on }).then(function (r) {
                    if (!r.ok) { PP.toast(r.message || t('d_err_save'), 'error'); return; }
                    e.enabled = !on;
                    if (D.def && D.def.id === e.id && !D.isNew) {
                        var wasClean = !dirty();
                        D.def.enabled = !on;
                        if (wasClean) D.saved = snap(); else { var s = JSON.parse(D.saved); s.enabled = !on; D.saved = JSON.stringify(s); }
                        renderEditor();
                    }
                    renderList();
                });
            });
            var row = h('div.pg-row.pp-ev', { class: (on ? 'is-enabled' : 'is-disabled') + (!D.isNew && D.curId === e.id ? ' is-selected' : ''), 'data-id': e.id }, [
                dot,
                h('div.pp-ev__main', null, [
                    h('div.pp-ev__label', { text: e.label || e.id }),
                    h('div.pp-ev__meta', null, [
                        h('span.pp-ev__id', { text: e.id }),
                        e.builtin ? h('span.pg-pill', { text: t('d_badge_builtin') }) : null,
                        e.newerDefault ? h('span.pg-pill.pg-pill--warning', { text: t('d_badge_newer'), title: t('d_newer_tip') }) : null
                    ])
                ])
            ]);
            row.addEventListener('click', function () { open(e.id); });
            R.list.appendChild(row);
        });
        var sel = R.list.querySelector('.is-selected');
        if (sel && sel.scrollIntoView) sel.scrollIntoView({ block: 'nearest' });
    }

    function open(id) {
        if (!D.isNew && D.curId === id) return;
        guard(function () { load(id); });
    }

    function step(dir) {
        var rows = filtered();
        if (!rows.length) return;
        var i = -1;
        rows.forEach(function (e, n) { if (e.id === D.curId && !D.isNew) i = n; });
        var next = rows[Math.max(0, Math.min(rows.length - 1, i + dir))];
        if (next) open(next.id);
    }

    // ================================================================ the editor

    function renderEditor() {
        if (!R.mid) return;
        var top = R.mid.scrollTop;
        clear(R.mid);
        if (!D.def) {
            R.mid.appendChild(h('div.pp-empty', { text: D.list.length ? t('d_pick_one') : t('d_list_empty') }));
            live();
            return;
        }
        R.mid.appendChild(identity());
        R.notices = h('div');
        R.mid.appendChild(R.notices);
        R.cardEls = {};
        CARDS.forEach(function (c) { R.mid.appendChild(card(c)); });
        R.sentence = h('p');
        R.mid.appendChild(h('div.pp-sentence', null, [h('span.pg-label', { text: t('d_sentence') }), R.sentence]));
        R.mid.scrollTop = top;
        live();
        showErrors();
    }

    function identity() {
        var def = D.def;
        var m = obj(def.meta);
        var actions = [];
        if (!D.isNew) actions.push(btn(t('d_duplicate'), 'pg-btn--quiet', duplicate));
        if (!D.isNew && m.builtin) actions.push(btn(t('d_reset'), 'pg-btn--quiet', resetDefault));
        if (!D.isNew) actions.push(m.builtin
            ? btn(t('d_disable'), 'pg-btn--quiet pg-btn--danger', function () { commit('enabled', false, { render: true }); save(); })
            : btn(t('d_delete'), 'pg-btn--quiet pg-btn--danger', deleteEvent));
        var idInput = fText('id', t('d_f_id'), { readonly: !D.isNew, max: 64,
            tip: D.isNew ? t('d_id_tip_new') : t('d_id_tip_locked') });
        var el = h('div', null, [
            h('div.pp-ident', null, [
                fText('label', t('d_f_label'), { max: 64 }),
                idInput,
                fText('code', t('d_f_code'), { max: 12, nullIfEmpty: true })
            ]),
            h('div.pp-ident', null, [
                h('div.pp-ident__row2', null, [
                    fChoice('category', t('d_f_category'), opts(CATEGORIES, 'd_cat_')),
                    fChoice('priority', t('d_f_priority'), [0, 1, 2, 3].map(function (n) { return { v: n, label: t('a_pri_' + n) }; })),
                    fSwitch('enabled', t('d_f_enabled')),
                    h('div.pp-ident__actions', null, actions)
                ])
            ])
        ]);
        if (m.builtin) {
            var lead = arr(D.list).filter(function (e) { return e.id === def.id; })[0] || {};
            if (lead.newerDefault) {
                el.appendChild(h('div.pp-notice.pp-notice--warn', null, [
                    h('span', { text: t('d_newer_notice') }),
                    btn(t('d_reset'), 'pg-btn--quiet', resetDefault)
                ]));
            } else {
                el.appendChild(h('div.pp-notice.pp-notice--info', { text: t('d_builtin_notice') }));
            }
        }
        if (D.changedElsewhere) {
            el.appendChild(h('div.pp-notice.pp-notice--warn', null, [
                h('span', { text: t('d_changed_elsewhere') }),
                btn(t('d_reload'), 'pg-btn--quiet', function () { D.changedElsewhere = false; load(def.id); })
            ]));
        }
        return el;
    }

    function card(name) {
        var body = h('div.pp-card__body', null, CARD_BODY[name]());
        var sum = h('span.pp-card__sum');
        var head = h('button.pp-card__head', { type: 'button' }, [
            h('span.pp-card__arrow', { text: '▶' }),
            h('span.pp-card__name', { text: t('d_card_' + name) }),
            sum
        ]);
        var el = h('div.pp-card', { class: D.cards[name] ? 'is-open' : '', 'data-card': name }, [head, body]);
        head.addEventListener('click', function () {
            D.cards[name] = !D.cards[name];
            el.classList.toggle('is-open', D.cards[name]);
            saveCards();
        });
        R.cardEls[name] = { el: el, sum: sum };
        return el;
    }

    var CARD_BODY = {};

    // ---------------------------------------------------------------- WHEN

    CARD_BODY.when = function () {
        var s = D.def.sources;
        var out = [];

        // another script calls the export
        out.push(sec(t('d_src_export'), t('d_src_export_hint'), null, [
            h('div.pp-grid.pp-grid--2', null, [
                fSwitch('sources.export', t('d_src_export_on')),
                fSwitch('sources.client', t('d_src_client_on'), { tip: t('d_src_client_tip') })
            ]),
            s.client ? h('div.pp-sec__hint', { text: t('d_src_client_warn') }) : null,
            s.export ? fTags('sources.resources', t('d_src_resources'), { placeholder: t('d_src_resources_ph') }) : null
        ]));

        // events of other resources
        var listen = s.listen.map(function (l, i) { return listenRow(l, i); });
        out.push(sec(t('d_src_listen'), t('d_src_listen_hint'), [
            btn(t('d_from_preset'), 'pg-btn--quiet', presetDialog),
            btn('+ ' + t('d_add_listen'), 'pg-btn--quiet', function () {
                mutate(function (d) { d.sources.listen.push({ event: '', raisedBy: 'server', suspect: { source: true }, where: { suspect: true }, match: [] }); });
                focusLater('[data-path="sources.listen.' + s.listen.length + '.event"] input');
            })
        ], listen));

        // places
        out.push(sec(t('d_src_zones'), t('d_src_zones_hint'), [
            btn('+ ' + t('d_add_zone'), 'pg-btn--quiet', function () {
                mutate(function (d) { d.sources.zones.push({ shape: 'sphere', center: [0, 0, 0], radius: 6.0, 'while': [], forSeconds: 0 }); });
            })
        ], s.zones.map(zoneRow)));

        // game detectors
        out.push(sec(t('d_src_game'), t('d_src_game_hint'), [
            btn('+ ' + t('d_add_game'), 'pg-btn--quiet', function () {
                mutate(function (d) { d.sources.game.push({ detector: 'shooting', options: {} }); });
            })
        ], s.game.map(gameRow)));

        // command / tip
        var cmd = s.command;
        out.push(sec(t('d_src_command'), t('d_src_command_hint'), null, [
            h('div.pp-f', { 'data-path': 'sources.command' }, [switchEl(!!cmd, t('d_src_command_on'), function (on) {
                commit('sources.command', on ? { name: String(D.def.id || '').slice(0, 32), ace: null, tip: true } : null, { render: true });
            })]),
            cmd ? h('div.pp-grid.pp-grid--3', null, [
                fText('sources.command.name', t('d_f_cmd_name'), { placeholder: 'tipoff', max: 32 }),
                fText('sources.command.ace', t('d_f_cmd_ace'), { placeholder: t('d_f_cmd_ace_ph'), nullIfEmpty: true, max: 64 }),
                fSwitch('sources.command.tip', t('d_f_cmd_tip'), { tip: t('d_f_cmd_tip_tip') })
            ]) : null
        ]));
        return out;
    };

    function listenRow(l, i) {
        var base = 'sources.listen.' + i;
        var faked = l.raisedBy === 'client';
        var suspectArg = l.suspect && ('arg' in l.suspect);
        var whereArg = l.where && ('arg' in l.where);

        var suspectSel = h('select.pg-select.pp-w9', null, [
            h('option', { value: 'source', text: faked ? t('d_l_suspect_source') : t('d_l_suspect_nobody') }),
            h('option', { value: 'arg', text: t('d_l_arg') })
        ]);
        suspectSel.value = suspectArg ? 'arg' : 'source';
        suspectSel.addEventListener('change', function () {
            commit(base + '.suspect', suspectSel.value === 'arg' ? { arg: 1 } : { source: true }, { render: true });
        });
        var whereFixed = l.where && l.where.fixed;
        var whereSel = h('select.pg-select.pp-w9', null, [
            h('option', { value: 'suspect', text: t('d_l_where_suspect') }),
            h('option', { value: 'arg', text: t('d_l_arg') }),
            whereFixed ? h('option', { value: 'fixed', text: t('d_l_where_fixed') }) : null
        ]);
        whereSel.value = whereArg ? 'arg' : (whereFixed ? 'fixed' : 'suspect');
        whereSel.addEventListener('change', function () {
            if (whereSel.value === 'fixed') return;
            commit(base + '.where', whereSel.value === 'arg' ? { arg: 2 } : { suspect: true }, { render: true });
        });
        function argInput(path) {
            var input = h('input.pg-input.pg-num.pp-w4', { type: 'number', min: 1, max: 16, step: 1, value: String(num(getp(D.def, path), 1)) });
            input.addEventListener('input', function () { var n = Math.floor(Number(input.value)); if (n >= 1) commit(path, n, { typing: true }); });
            return input;
        }

        var matches = arr(l.match).map(function (m, j) {
            var mp = base + '.match.' + j;
            var val = h('input.pg-input.pp-grow', { type: 'text', value: m.equals === undefined || m.equals === null ? '' : String(m.equals), placeholder: t('d_l_value_ph') });
            val.addEventListener('input', function () { commit(mp + '.equals', parseValue(val.value), { typing: true }); });
            return h('div.pp-subrow', { 'data-path': lua(mp) }, [
                h('span', { text: t('d_l_only_when') }), argInput(mp + '.arg'), h('span', { text: t('d_l_is') }), val,
                xBtn(function () { mutate(function (d) { d.sources.listen[i].match.splice(j, 1); }); })
            ]);
        });

        return h('div.pp-item', { 'data-path': lua(base) }, [
            h('div.pp-item__head', null, [
                h('span.pp-item__title', { text: t('d_l_title', i + 1) }),
                faked ? h('span.pg-pill.pg-pill--warning', { text: t('d_can_be_faked'), title: t('d_can_be_faked_tip') }) : null,
                xBtn(function () { mutate(function (d) { d.sources.listen.splice(i, 1); }); })
            ]),
            h('div.pp-grid', { style: 'grid-template-columns: minmax(0,1fr) auto' }, [
                fText(base + '.event', t('d_l_event'), { placeholder: 'ox_doorlock:stateChanged', max: 128 }),
                fChoice(base + '.raisedBy', t('d_l_raised'), [{ v: 'server', label: t('d_l_server') }, { v: 'client', label: t('d_l_client') }])
            ]),
            h('div.pp-subrow', { 'data-path': lua(base + '.suspect') }, [h('span', { text: t('d_l_suspect') }), suspectSel, suspectArg ? argInput(base + '.suspect.arg') : null,
                h('span', { text: ' ' + t('d_l_where') }), whereSel, whereArg ? argInput(base + '.where.arg') : null]),
            h('div', null, matches),
            h('div.pp-subrow', null, [btn('+ ' + t('d_l_add_match'), 'pg-btn--quiet', function () {
                mutate(function (d) { d.sources.listen[i].match.push({ arg: 1, equals: '' }); });
            })])
        ]);
    }
    function parseValue(s) {
        var v = String(s).trim();
        if (v === 'true') return true;
        if (v === 'false') return false;
        if (v !== '' && !isNaN(Number(v))) return Number(v);
        return s;
    }

    function zoneRow(z, i) {
        var base = 'sources.zones.' + i;
        var kids = [];
        var shapeChips = chipsEl([{ v: 'sphere', label: t('d_z_sphere') }, { v: 'poly', label: t('d_z_poly') }],
            function (v) { return v === z.shape; }, function (v) {
                if (v === z.shape) return;
                mutate(function (d) {
                    var old = d.sources.zones[i];
                    d.sources.zones[i] = v === 'poly'
                        ? { shape: 'poly', points: [], minZ: null, maxZ: null, 'while': old['while'] || [], forSeconds: old.forSeconds || 0 }
                        : { shape: 'sphere', center: [0, 0, 0], radius: 6.0, 'while': old['while'] || [], forSeconds: old.forSeconds || 0 };
                });
            });
        if (z.shape === 'poly') {
            var pts = arr(z.points);
            kids.push(h('div.pp-f', { 'data-path': lua(base + '.points') }, [
                h('span.pg-label', null, [document.createTextNode(t('d_z_points') + ' '), h('span.pg-num', { text: '(' + pts.length + ')' })]),
                h('div.pp-points', null, pts.map(function (p, j) {
                    return h('div.pp-point', null, [
                        h('span.pg-num', { text: String(j + 1) }),
                        h('span.pg-num', { text: fmt(p[0]) + ', ' + fmt(p[1]) }),
                        xBtn(function () { mutate(function (d) { d.sources.zones[i].points.splice(j, 1); }); })
                    ]);
                })),
                h('div.pp-subrow', null, [btn(t('d_pick_points'), 'pg-btn--quiet', function () { startPick(base, 'many'); })])
            ]));
            kids.push(h('div.pp-grid.pp-grid--2', null, [
                fNum(base + '.minZ', t('d_z_minz'), { unit: 'm', placeholder: t('d_auto') }),
                fNum(base + '.maxZ', t('d_z_maxz'), { unit: 'm', placeholder: t('d_auto') })
            ]));
        } else {
            kids.push(h('div.pp-grid.pp-grid--4', null, [
                fNum(base + '.center.0', 'X'), fNum(base + '.center.1', 'Y'), fNum(base + '.center.2', 'Z'),
                fNum(base + '.radius', t('d_z_radius'), { min: 0.5, max: 150, unit: 'm' })
            ]));
            kids.push(h('div.pp-subrow', null, [btn(t('d_pick_here'), 'pg-btn--quiet', function () { startPick(base, 'one'); }),
                h('span', { text: t('d_pick_hint_short') })]));
        }
        kids.push(h('div.pp-grid', { style: 'grid-template-columns: minmax(0,1fr) 9rem' }, [
            fMulti(base + '.while', t('d_z_while'), opts(WHILES, 'd_while_')),
            fNum(base + '.forSeconds', t('d_z_for'), { min: 0, max: 600, unit: 's' })
        ]));
        return h('div.pp-item', { 'data-path': lua(base) }, [
            h('div.pp-item__head', null, [h('span.pp-item__title', { text: t('d_z_title', i + 1) }), shapeChips,
                xBtn(function () { mutate(function (d) { d.sources.zones.splice(i, 1); }); })])
        ].concat(kids));
    }
    function fmt(n) { return (Math.round(Number(n) * 100) / 100).toFixed(2); }

    function gameRow(g, i) {
        var base = 'sources.game.' + i;
        return h('div.pp-item', { 'data-path': lua(base) }, [
            h('div.pp-item__head', null, [
                h('span.pp-item__title', { text: t('d_g_title', i + 1) }),
                xBtn(function () { mutate(function (d) { d.sources.game.splice(i, 1); }); })
            ]),
            h('div.pp-grid.pp-grid--2', null, [
                fSelect(base + '.detector', t('d_g_detector'), opts(DETECTORS, 'd_det_')),
                h('div.pp-sec__hint', { style: 'margin:1.3rem 0 0', text: t('d_dethint_' + g.detector) })
            ])
        ]);
    }

    // ---------------------------------------------------------------- IF

    CARD_BODY['if'] = function () {
        var c = D.def.conditions;
        var towns = arr(D.meta.towns).map(function (x) {
            return typeof x === 'object' ? { v: String(x.id), label: String(x.label || x.id) } : { v: String(x), label: String(x) };
        });
        var hoursOn = !!c.hours;
        return [
            sec(t('d_c_when'), null, null, [
                h('div.pp-grid', { style: 'grid-template-columns: 14rem minmax(0,1fr)' }, [
                    h('div.pp-f', { 'data-path': 'conditions.hours' }, [switchEl(hoursOn, t('d_c_hours_on'), function (on) {
                        commit('conditions.hours', on ? [22, 5] : null, { render: true });
                    })]),
                    hoursOn ? fPair('conditions.hours', t('d_c_hours'), { min: 0, max: 23, step: 1, unit: t('d_c_hours_unit') }) : h('span')
                ])
            ]),
            sec(t('d_c_where'), null, null, [
                towns.length ? fMulti('conditions.towns', t('d_c_towns'), towns) : fTags('conditions.towns', t('d_c_towns'), { placeholder: t('d_c_towns_ph') }),
                h('div.pp-sec__hint', { style: 'margin-top:.3rem', text: t('d_c_towns_hint') }),
                fSwitch('conditions.outsideTownsOnly', t('d_c_outside'))
            ]),
            sec(t('d_c_who'), null, null, [
                h('div.pp-grid', { style: 'grid-template-columns: minmax(0,1fr) 11rem' }, [
                    fTags('conditions.suspectJobsExempt', t('d_c_exempt'), { quick: [{ v: '@law', label: t('d_jobs_law') }], placeholder: t('d_c_exempt_ph') }),
                    fNum('conditions.minLawOnDuty', t('d_c_minlaw'), { min: 0, max: 64, step: 1, tip: t('d_c_minlaw_tip') })
                ])
            ]),
            sec(t('d_c_cooldown'), t('d_c_cooldown_hint'), null, [
                h('div.pp-grid.pp-grid--3', null, [
                    fNum('conditions.cooldown.perSuspect', t('d_c_cd_suspect'), { min: 0, max: 86400, unit: 's' }),
                    fNum('conditions.cooldown.perPlace', t('d_c_cd_place'), { min: 0, max: 86400, unit: 's' }),
                    fNum('conditions.cooldown.global', t('d_c_cd_global'), { min: 0, max: 86400, unit: 's' })
                ])
            ])
        ];
    };

    // ---------------------------------------------------------------- WITNESS

    CARD_BODY.witness = function () {
        var w = D.def.witness;
        var out = [fChoice('witness.mode', t('d_w_mode'), [
            { v: 'npc', label: t('d_w_mode_npc'), tip: t('d_w_mode_npc_tip') },
            { v: 'force', label: t('d_w_mode_force'), tip: t('d_w_mode_force_tip') },
            { v: 'none', label: t('d_w_mode_none'), tip: t('d_w_mode_none_tip') }
        ])];
        if (w.mode === 'none') {
            out.push(h('div.pp-sec__hint', { style: 'margin-top:.5rem', text: t('d_w_none_hint') }));
            return out;
        }
        out.push(sec(t('d_w_who'), null, null, [
            h('div.pp-grid.pp-grid--4', null, [
                fNum('witness.chance', t('d_w_chance'), { min: 0, max: 100, step: 1, unit: '%' }),
                fNum('witness.radius', t('d_w_radius'), { min: 2, max: 150, unit: 'm' }),
                fNum('witness.hearingRadius', t('d_w_hearing'), { min: 0, max: 250, unit: 'm', tip: t('d_w_hearing_tip') }),
                fNum('witness.max', t('d_w_max'), { min: 1, max: 5, step: 1 })
            ]),
            fSwitch('witness.needsSight', t('d_w_sight'), { tip: t('d_w_sight_tip') })
        ]));

        var used = arr(w.modifiers).map(function (m) { return m.when; });
        var free = MODS.filter(function (m) { return used.indexOf(m) < 0; });
        var addSel = null;
        if (free.length) {
            addSel = h('select.pg-select', null, [h('option', { value: '', text: '+ ' + t('d_w_add_mod') })].concat(free.map(function (m) {
                return h('option', { value: m, text: t('d_mod_' + m) });
            })));
            addSel.addEventListener('change', function () {
                var v = addSel.value;
                if (v) mutate(function (d) { d.witness.modifiers.push({ when: v, x: 1.0 }); });
            });
        }
        out.push(sec(t('d_w_mods'), t('d_w_mods_hint'), null, [
            h('div.pp-mods', { 'data-path': 'witness.modifiers' }, arr(w.modifiers).map(function (m, i) {
                var base = 'witness.modifiers.' + i;
                function small(path, title) {
                    var v = getp(D.def, path);
                    var input = h('input.pg-input.pg-num', { type: 'number', step: 'any', value: v === undefined || v === null ? '' : String(v), title: title });
                    input.addEventListener('input', function () {
                        var s = input.value.trim();
                        commit(path, s === '' ? null : Number(s), { typing: true });
                    });
                    return input;
                }
                return h('span.pp-mod', { 'data-path': lua(base) }, [
                    h('span.pp-mod__when', { text: t('d_mod_' + m.when) }),
                    h('span', { text: t('d_w_mod_chance') }), small(base + '.x', t('d_w_mod_x_tip')),
                    h('span', { text: t('d_w_mod_acc') }), small(base + '.accuracy', t('d_w_mod_acc_tip')),
                    xBtn(function () { mutate(function (d) { d.witness.modifiers.splice(i, 1); }); })
                ]);
            }).concat(addSel ? [addSel] : []))
        ]));

        out.push(sec(t('d_w_report'), null, null, [
            h('div.pp-grid', { style: 'grid-template-columns: minmax(0,1fr) minmax(0,1fr)' }, [
                fChoice('witness.report', t('d_w_report_how'), [
                    { v: 'run', label: t('d_w_report_run'), tip: t('d_w_report_run_tip') },
                    { v: 'telegraph', label: t('d_w_report_telegraph'), tip: t('d_w_report_telegraph_tip') },
                    { v: 'shout', label: t('d_w_report_shout'), tip: t('d_w_report_shout_tip') }
                ]),
                fPair('witness.reportDelay', t('d_w_delay'), { min: 0, max: 600, unit: 's', tip: t('d_w_delay_tip') })
            ]),
            fChoice('witness.onOwnerLeft', t('d_w_owner_left'), [
                { v: 'report', label: t('d_w_owner_report') }, { v: 'silent', label: t('d_w_owner_silent') }
            ], { tip: t('d_w_owner_left_tip') })
        ]));

        var bribeOn = !!(w.silencing.bribe && w.silencing.bribe.enabled);
        out.push(sec(t('d_w_silencing'), t('d_w_silencing_hint'), null, [
            h('div.pp-grid', { style: 'grid-template-columns: 12rem 11rem minmax(0,1fr)' }, [
                fSwitch('witness.silencing.kill', t('d_w_kill')),
                fNum('witness.silencing.intimidate', t('d_w_intimidate'), { min: 0, max: 100, step: 1, unit: '%', tip: t('d_w_intimidate_tip') }),
                fSwitch('witness.silencing.bribe.enabled', t('d_w_bribe'))
            ]),
            bribeOn ? h('div.pp-grid.pp-grid--2', null, [
                fPair('witness.silencing.bribe.price', t('d_w_bribe_price'), { min: 0, step: 1, unit: '$' }),
                fNum('witness.silencing.bribe.chance', t('d_w_bribe_chance'), { min: 0, max: 100, step: 1, unit: '%' })
            ]) : null
        ]));
        return out;
    };

    // ---------------------------------------------------------------- THEN

    var PLACEHOLDERS = ['sex', 'build', 'hat', 'coat', 'mask', 'weapon', 'horse', 'direction', 'town', 'place', 'time', 'witness', 'code', 'label'];
    function placeholders() {
        var list = arr(D.meta.placeholders).map(function (p) { return String(p).replace(/[{}]/g, ''); }).filter(function (p) { return p && p.indexOf('extra.') !== 0; });
        return list.length ? list : PLACEHOLDERS;
    }

    CARD_BODY.then = function () {
        var a = D.def.alert;
        var msgArea = null;
        var gradesOn = Array.isArray(a.grades);
        var phChips = placeholders().concat(['extra.']).map(function (p) {
            var b = h('button.pp-chip.pp-chip--ph', { type: 'button', text: '{' + p + (p === 'extra.' ? '…' : '') + '}', title: t('d_ph_' + p.replace('.', '')) });
            b.addEventListener('mousedown', function (e) { e.preventDefault(); });
            b.addEventListener('click', function (e) { e.preventDefault(); insertAt(msgArea, '{' + p + '}', p === 'extra.' ? 1 : 0); });
            return b;
        });
        var blipList = h('datalist', { id: 'pp-blips' }, arr(D.meta.blips).concat(BLIPS).filter(function (v, i, all) { return all.indexOf(v) === i; })
            .map(function (b) { return h('option', { value: b }); }));
        return [
            sec(t('d_a_who'), null, null, [
                h('div.pp-grid', { style: 'grid-template-columns: minmax(0,1fr) 13rem' }, [
                    fTags('alert.jobs', t('d_a_jobs'), { quick: [{ v: '@law', label: t('d_jobs_law') }, { v: '@medical', label: t('d_jobs_medical') }], placeholder: t('d_a_jobs_ph') }),
                    h('div', null, [fSwitch('alert.onDutyOnly', t('d_a_onduty')),
                        h('div.pp-f', { 'data-path': 'alert.grades' }, [switchEl(!gradesOn, t('d_a_allgrades'), function (all) {
                            commit('alert.grades', all ? null : [], { render: true });
                        })])])
                ]),
                gradesOn ? fTags('alert.grades', t('d_a_grades'), { numbers: true, placeholder: t('d_a_grades_ph') }) : null
            ]),
            sec(t('d_a_text'), null, null, [
                fText('alert.title', t('d_a_title'), { max: 80 }),
                fArea('alert.message', t('d_a_message'), { rows: 3, ref: function (el) { msgArea = el; } }),
                h('div.pp-sec__hint', { style: 'margin:.35rem 0 .3rem', text: t('d_a_ph_hint') }),
                h('div.pp-chips', null, phChips)
            ]),
            sec(t('d_a_how'), null, null, [
                h('div.pp-grid.pp-grid--2', null, [
                    fChoice('alert.channel', t('d_a_channel'), [
                        { v: 'instant', label: t('d_a_ch_instant'), tip: t('d_a_ch_instant_tip') },
                        { v: 'telegram', label: t('d_a_ch_telegram'), tip: t('d_a_ch_telegram_tip') },
                        { v: 'both', label: t('d_a_ch_both') }
                    ]),
                    fChoice('alert.delay', t('d_a_delay'), [
                        { v: 'event', label: t('d_a_delay_event'), tip: t('d_a_delay_event_tip') },
                        { v: 'instant', label: t('d_a_delay_instant') },
                        { v: 'messenger', label: t('d_a_delay_messenger') },
                        { v: 'telegraph', label: t('d_a_delay_telegraph') }
                    ])
                ])
            ]),
            sec(t('d_a_map'), t('d_a_map_hint'), null, [
                h('div.pp-grid.pp-grid--3', null, [
                    fNum('alert.area.radius', t('d_a_area'), { min: 0, max: 500, unit: 'm' }),
                    fNum('alert.area.tightenPerWitness', t('d_a_tighten'), { min: 0.1, max: 1, step: 0.05, unit: '×', tip: t('d_a_tighten_tip') }),
                    fNum('alert.area.min', t('d_a_areamin'), { min: 0, max: 500, unit: 'm' })
                ]),
                h('div.pp-grid', { style: 'grid-template-columns: minmax(0,1.4fr) 8rem minmax(0,1fr)' }, [
                    (function () { var f = fText('alert.blip.sprite', t('d_a_sprite'), { placeholder: 'blip_ambient_law', max: 64 }); f.querySelector('input').setAttribute('list', 'pp-blips'); return f; })(),
                    fNum('alert.blip.seconds', t('d_a_blip_secs'), { min: 0, max: 3600, unit: 's' }),
                    h('div', null, [fSwitch('alert.blip.flash', t('d_a_flash')), fSwitch('alert.blip.waypoint', t('d_a_waypoint'))])
                ]),
                blipList
            ]),
            sec(t('d_a_more'), null, null, [
                h('div.pp-grid', { style: 'grid-template-columns: 10rem minmax(0,1fr)' }, [
                    fChoice('alert.sound', t('d_a_sound'), [{ v: 'alert', label: t('d_a_sound_alert') }, { v: 'none', label: t('d_a_sound_none') }]),
                    fText('alert.notifySuspect', t('d_a_notify'), { placeholder: t('d_a_notify_ph'), nullIfEmpty: true, max: 160 })
                ]),
                h('div.pp-grid', { style: 'grid-template-columns: 14rem minmax(0,1fr)' }, [
                    fSwitch('alert.npcLaw.respond', t('d_a_npclaw'), { tip: t('d_a_npclaw_tip') }),
                    a.npcLaw.respond ? fChoice('alert.npcLaw.severity', t('d_a_severity'), [
                        { v: 'LOW', label: t('d_sev_low') }, { v: 'MEDIUM', label: t('d_sev_medium') }, { v: 'HIGH', label: t('d_sev_high') }
                    ]) : h('span')
                ]),
                a.npcLaw.respond ? h('div.pp-grid', { style: 'grid-template-columns: 10rem 10rem minmax(0,1fr)' }, [
                    fNum('alert.npcLaw.chance', t('d_a_npc_chance'), { min: 0, max: 100, step: 1, unit: '%', placeholder: t('d_a_npc_bysev'), tip: t('d_a_npc_chance_tip') }),
                    fNum('alert.npcLaw.officers', t('d_a_npc_officers'), { min: 0, max: 12, step: 1, placeholder: t('d_a_npc_bysev'), tip: t('d_a_npc_officers_tip') }),
                    fSwitch('alert.npcLaw.noLawOnly', t('d_a_npc_nolaw'), { tip: t('d_a_npc_nolaw_tip') })
                ]) : h('span')
            ])
        ];
    };

    function insertAt(ta, text, back) {
        if (!ta) return;
        var s = ta.selectionStart === undefined ? ta.value.length : ta.selectionStart;
        var e = ta.selectionEnd === undefined ? s : ta.selectionEnd;
        ta.value = ta.value.slice(0, s) + text + ta.value.slice(e);
        var at = s + text.length - (back || 0);
        ta.focus();
        ta.setSelectionRange(at, at);
        commit('alert.message', ta.value);
    }

    // ---------------------------------------------------------------- AFTER

    CARD_BODY.after = function () {
        return [
            h('div.pp-sec__hint', { style: 'margin-top:.7rem', text: t('d_q_hint') }),
            h('div.pp-grid.pp-grid--3', null, [
                fNum('consequences.bountySuggest', t('d_q_bounty'), { min: 0, step: 1, unit: '$' }),
                fNum('consequences.fineSuggest', t('d_q_fine'), { min: 0, step: 1, unit: '$' }),
                fText('consequences.statute', t('d_q_statute'), { placeholder: 'PC-211', nullIfEmpty: true, max: 32 })
            ])
        ];
    };

    // ================================================================ summaries and the sentence

    function jobsText(jobs, prose) {
        jobs = arr(jobs);
        if (!jobs.length) return t('d_s_nobody');
        return jobs.map(function (j) {
            if (prose && j === '@law') return t('d_s_law');
            if (prose && j === '@medical') return t('d_s_medical');
            return tagLabel(j);
        }).join(', ');
    }

    function triggers() {
        var s = D.def.sources, out = [];
        if (s.export) out.push(t('d_s_export'));
        if (s.client) out.push(t('d_s_client'));
        arr(s.listen).forEach(function (l) { out.push(t('d_s_listen', l.event || '?')); });
        arr(s.zones).forEach(function (z) {
            var ws = arr(z['while']).map(function (w) { return t('d_while_' + w).toLowerCase(); });
            out.push(ws.length ? t('d_s_zone_while', ws.join(t('d_s_and'))) : t('d_s_zone'));
        });
        arr(s.game).forEach(function (g) { out.push(t('d_s_game', t('d_det_' + g.detector).toLowerCase())); });
        if (s.command && s.command.name) out.push(t('d_s_command', s.command.name));
        return out;
    }

    function summaries() {
        var def = D.def, c = def.conditions, w = def.witness, a = def.alert, q = def.consequences;
        var tr = triggers();
        var when = tr.length ? tr.join(' · ') : t('d_s_notrigger');
        var ifs = [];
        ifs.push(c.hours ? t('d_sum_hours', pad(c.hours[0]), pad(c.hours[1])) : t('d_sum_anytime'));
        ifs.push(arr(c.towns).length ? arr(c.towns).join(', ') : (c.outsideTownsOnly ? t('d_sum_outside') : t('d_sum_anywhere')));
        var cd = num(c.cooldown.perSuspect, 0);
        if (cd) ifs.push(t('d_sum_cd', cd));
        if (num(c.minLawOnDuty, 0) > 0) ifs.push(t('d_sum_minlaw', c.minLawOnDuty));
        var wit;
        if (w.mode === 'none') wit = t('d_sum_wit_none');
        else wit = t(w.mode === 'force' ? 'd_sum_wit_force' : 'd_sum_wit', num(w.chance, 0), num(w.radius, 0)) +
            (w.needsSight ? ', ' + t('d_sum_sight') : '') + ' · ' + t('d_w_report_' + (w.report || 'run')).toLowerCase();
        var then = jobsText(a.jobs) + ' · ' + t('d_a_ch_' + (a.channel || 'instant')).toLowerCase() +
            (a.blip && a.blip.sprite ? ' · ' + t('d_sum_blip') : '');
        var after = [];
        if (num(q.bountySuggest, 0) > 0) after.push(t('d_sum_bounty', q.bountySuggest));
        if (num(q.fineSuggest, 0) > 0) after.push(t('d_sum_fine', q.fineSuggest));
        if (q.statute) after.push(String(q.statute));
        return { when: when, 'if': ifs.join(' · '), witness: wit, then: then, after: after.length ? after.join(' · ') : t('d_sum_nothing') };
    }
    function pad(n) { n = Number(n) || 0; return (n < 10 ? '0' : '') + n + ':00'; }

    function sentence() {
        var def = D.def, c = def.conditions, w = def.witness, a = def.alert, q = def.consequences;
        var parts = [];
        var tr = triggers();
        var s = tr.length ? t('d_s_when', tr.join(t('d_s_or'))) : t('d_s_never');
        var cond = [];
        if (c.hours) cond.push(t('d_s_hours', pad(c.hours[0]), pad(c.hours[1])));
        if (arr(c.towns).length) cond.push(t('d_s_towns', arr(c.towns).join(', ')));
        else if (c.outsideTownsOnly) cond.push(t('d_s_outside'));
        if (num(c.minLawOnDuty, 0) > 0) cond.push(t('d_s_minlaw', c.minLawOnDuty));
        if (arr(c.suspectJobsExempt).length) cond.push(t('d_s_exempt', jobsText(c.suspectJobsExempt, true)));
        if (cond.length) s += ' ' + cond.join(', ');
        parts.push(s + ',');

        if (w.mode === 'none') parts.push(t('d_s_wit_none'));
        else {
            var ws = w.mode === 'force' ? t('d_s_wit_force', num(w.radius, 0)) : t('d_s_wit', num(w.chance, 0), num(w.radius, 0));
            if (w.needsSight) ws += ' ' + t('d_s_sight');
            if (num(w.hearingRadius, 0) > 0) ws += ' ' + t('d_s_hearing', w.hearingRadius);
            ws += ' ' + t('d_s_report_' + (w.report || 'run'), jobsText(a.jobs, true), num(w.reportDelay[0], 0), num(w.reportDelay[1], 0)) + '.';
            parts.push(ws);
            var sil = [];
            if (w.silencing.kill) sil.push(t('d_s_sil_kill'));
            if (num(w.silencing.intimidate, 0) > 0) sil.push(t('d_s_sil_intim', w.silencing.intimidate));
            if (w.silencing.bribe && w.silencing.bribe.enabled) sil.push(t('d_s_sil_bribe', num(w.silencing.bribe.price[0], 0), num(w.silencing.bribe.price[1], 0)));
            if (sil.length) parts.push(t('d_s_sil', sil.join(t('d_s_or'))) + '.');
            var masked = arr(w.modifiers).filter(function (m) { return m.when === 'masked' && num(m.accuracy, 0) < 0; });
            if (masked.length) parts.push(t('d_s_masked'));
        }
        parts.push(t('d_s_alert', jobsText(a.jobs, true) + (a.onDutyOnly ? ' ' + t('d_s_onduty') : ''), num(a.area.radius, 0)) + '.');
        if (a.npcLaw && a.npcLaw.respond) parts.push(t('d_s_npclaw'));
        if (num(q.bountySuggest, 0) > 0) parts.push(t('d_s_bounty', q.bountySuggest));
        if (def.enabled === false) parts.unshift(t('d_s_disabled'));
        // A capital after a full stop only: the first part ends with a comma.
        return parts.map(function (p, i) {
            var prev = i ? parts[i - 1] : '.';
            return p && /[.)]$/.test(prev) ? p.charAt(0).toUpperCase() + p.slice(1) : p;
        }).join(' ');
    }

    /** Everything that follows the definition without rebuilding the fields. */
    function live() {
        var isDirty = dirty();
        if (R.dirty) R.dirty.classList.toggle('is-on', isDirty);
        if (R.undo) { R.undo.disabled = !D.undo.length; R.redo.disabled = !D.redo.length; }
        if (R.save) R.save.disabled = !D.def;
        if (R.sub) R.sub.textContent = D.def ? (D.def.label || D.def.id || '') : '';
        if (!D.def) return;
        if (R.cardEls) {
            var sums = summaries();
            CARDS.forEach(function (c) { if (R.cardEls[c]) R.cardEls[c].sum.textContent = sums[c]; });
        }
        if (R.sentence) R.sentence.textContent = sentence();
        if (D.isNew) renderListNewLabel();
        renderPreview();
        renderCopy();
        if (R.test) R.test.textContent = isDirty ? t('d_test_save') : t('d_test');
    }
    function renderListNewLabel() {
        var el = R.list && R.list.querySelector('.pp-ev.is-selected .pp-ev__label');
        if (el) el.textContent = D.def.label || t('d_new_event');
    }

    // ================================================================ errors

    function showErrors(openCards) {
        if (!R.mid || !D.def) return;
        var nodes = R.mid.querySelectorAll('[data-path]');
        Array.prototype.forEach.call(R.mid.querySelectorAll('.pp-err'), function (e) { e.parentNode.removeChild(e); });
        Array.prototype.forEach.call(R.mid.querySelectorAll('.has-error'), function (e) { e.classList.remove('has-error'); });
        var byPath = {};
        Array.prototype.forEach.call(nodes, function (n) { byPath[n.getAttribute('data-path')] = n; });
        var loose = [];
        var bad = {};
        D.errors.forEach(function (e) {
            var p = normErr(e.path);
            var probe = p, node = null;
            while (probe) {
                if (byPath[probe]) { node = byPath[probe]; break; }
                var cut = probe.lastIndexOf('.');
                probe = cut > 0 ? probe.slice(0, cut) : '';
            }
            var top = p.split('.')[0];
            if (CARD_OF[top]) bad[CARD_OF[top]] = true;
            if (node) {
                node.classList.add('has-error');
                node.appendChild(h('div.pp-err', { text: String(e.msg || e.message || '') }));
            } else {
                loose.push(e);
            }
        });
        CARDS.forEach(function (c) {
            var ce = R.cardEls && R.cardEls[c];
            if (!ce) return;
            ce.el.classList.toggle('has-error', !!bad[c]);
            if (openCards && bad[c] && !D.cards[c]) { D.cards[c] = true; ce.el.classList.add('is-open'); }
        });
        if (openCards) {
            var first = R.mid.querySelector('.pp-f.has-error, .pp-item.has-error, .pp-notice--error');
            if (first && first.scrollIntoView) first.scrollIntoView({ block: 'center' });
        }
        if (R.notices) {
            clear(R.notices);
            if (loose.length) {
                R.notices.appendChild(h('div.pp-notice.pp-notice--error', null, [
                    h('span', { text: t('d_err_list') }),
                    h('ul', null, loose.map(function (e) {
                        return h('li', null, [e.path ? h('code', { text: normErr(e.path) + ' ' }) : null, document.createTextNode(String(e.msg || e.message || ''))]);
                    }))
                ]));
            }
        }
    }

    // ================================================================ the side: preview, test, copy, incidents

    function renderSide() {
        if (!R.side) return;
        clear(R.side);
        R.preview = h('div.pp-preview-card');
        R.sampleText = h('div.pp-sample');
        R.accNum = h('span.pg-num', { text: D.accuracy + '%' });
        var range = h('input', { type: 'range', min: 0, max: 100, step: 10, value: String(D.accuracy), title: t('d_acc_tip') });
        range.addEventListener('input', function () {
            D.accuracy = Number(range.value);
            R.accNum.textContent = D.accuracy + '%';
            later('sample', sample, 150);
        });
        var reroll = btn(t('d_reroll'), 'pg-btn--quiet', function () { D.seed = (D.seed % 100000) + 1; sample(); });

        R.test = btn(t('d_test'), 'pg-btn--primary', testFire);
        var also = switchEl(D.alsoLaw, t('d_test_law'), function (on) { D.alsoLaw = on; renderSide(); });
        R.copyBox = h('div.pp-copy');
        var copyBtn = btn(t('d_copy'), '', function () { D.copy = !D.copy; renderCopy(true); });
        R.inc = h('div.pp-inc');

        R.side.appendChild(h('div', null, [
            h('div.pp-side-title', null, [h('span.pg-label', { text: t('d_preview') })]),
            R.preview,
            h('div.pp-muted-small', { style: 'margin-top:.35rem', text: t('d_preview_hint') })
        ]));
        R.side.appendChild(h('div', null, [
            h('div.pp-side-title', null, [h('span.pg-label', { text: t('d_sample') })]),
            R.sampleText,
            h('div.pp-acc', null, [h('span.pg-label', { text: t('d_accuracy') }), range, R.accNum, reroll])
        ]));
        R.side.appendChild(h('div.pp-actions', null, [
            R.test, also,
            h('div.pp-muted-small', { text: t('d_test_hint') }),
            copyBtn, R.copyBox
        ]));
        R.side.appendChild(h('div', null, [
            h('div.pp-side-title', null, [h('span.pg-label', { text: t('d_incidents') }),
                btn(t('d_refresh'), 'pg-btn--quiet', incidents)]),
            R.inc
        ]));
        var off = !D.def;
        [R.test, copyBtn, reroll].forEach(function (b) { b.disabled = off; });
        renderPreview(); renderCopy(); renderIncidents();
        live();
    }

    function renderPreview() {
        if (!R.preview) return;
        clear(R.preview);
        if (!D.def) { R.sampleText.textContent = ''; return; }
        var a = D.def.alert;
        R.preview.appendChild(window.PPAlert.render({
            callId: 'preview', eventId: D.def.id, label: D.def.label, code: D.def.code, priority: D.def.priority,
            title: D.sampleTitle || a.title || D.def.label, message: D.sample, town: t('d_sample_town'),
            area: { radius: a.area && a.area.radius }, witnesses: D.def.witness.mode === 'none' ? 0 : 1, test: false,
            at: Math.floor(Date.now() / 1000)
        }, { preview: true }));
        R.sampleText.textContent = D.sample || t('d_sample_empty');
    }

    function renderCopy(focus) {
        if (!R.copyBox) return;
        clear(R.copyBox);
        if (!D.copy || !D.def) return;
        var res = D.meta.resource || PP.res;
        var id = String(D.def.id || '');
        var lines = [
            { label: t('d_copy_server'), code: 'exports.' + res + ":Report('" + id + "', { suspect = src })" }
        ];
        if (D.def.sources.client) lines.push({ label: t('d_copy_client'), code: 'exports.' + res + ":ReportLocal('" + id + "', {})" });
        var first = null;
        lines.forEach(function (l) {
            var input = h('textarea.pg-textarea.pp-copy__code', { rows: 2, readOnly: true, spellcheck: 'false' });
            input.value = l.code;
            input.addEventListener('focus', function () { input.select(); });
            input.addEventListener('click', function () { input.select(); });
            if (!first) first = input;
            R.copyBox.appendChild(h('div.pp-f', null, [h('span.pg-label', { text: l.label }), input]));
        });
        R.copyBox.appendChild(h('div.pp-copy__hint', { text: D.def.sources.export ? t('d_copy_hint') : t('d_copy_export_off') }));
        if (focus && first) setTimeout(function () { first.focus(); first.select(); }, 0);
    }

    var OUTCOME = { reported: 'pg-pill--warning', silenced: 'pg-pill--info', bribed: 'pg-pill--info', no_witness: '', dropped: '', test: 'pg-pill--accent' };
    function when(v) {
        if (typeof v === 'number') {
            var d = new Date(v * 1000);
            function p(n) { return (n < 10 ? '0' : '') + n; }
            return p(d.getDate()) + '/' + p(d.getMonth() + 1) + ' ' + p(d.getHours()) + ':' + p(d.getMinutes());
        }
        return String(v || '').replace(/:\d\d$/, '');
    }
    function renderIncidents() {
        if (!R.inc) return;
        clear(R.inc);
        if (!D.def || D.isNew || !D.incidents.length) {
            R.inc.appendChild(h('div.pp-muted-small', { text: D.isNew ? t('d_inc_new') : t('d_inc_none') }));
            return;
        }
        D.incidents.forEach(function (i) {
            var out = String(i.outcome || i.state || '');
            R.inc.appendChild(h('div.pp-inc__row', null, [
                h('span.pg-pill', { class: OUTCOME[out] || '', text: t('d_out_' + out) }),
                h('span.pp-inc__place', { text: i.town || t('a_wilds') }),
                h('span.pg-num', { text: when(i.at || i.createdAt || i.created_at) }),
                i.description ? h('span.pp-inc__desc', { text: String(i.description) }) : null
            ]));
        });
    }

    function testFire() {
        if (!D.def) return;
        var go = function () {
            R.test.disabled = true;
            ask('testfire', { id: D.def.id, alsoLaw: D.alsoLaw }).then(function (r) {
                R.test.disabled = false;
                if (!r.ok) { PP.toast(r.message || t('d_err_test'), 'error'); return; }
                PP.toast(r.incidentId ? t('d_test_done_id', r.incidentId) : t('d_test_done'), 'ok');
                setTimeout(incidents, 1500);
            });
        };
        if (dirty()) save().then(function (ok) { if (ok) go(); }); else go();
    }

    // ================================================================ pick here

    function startPick(base, mode) {
        D.pick = { base: base, mode: mode };
        PP.$('view-designer').classList.add('hidden');
        var hint = PP.$('pickhint');
        clear(hint);
        hint.appendChild(h('div.pp-pickhint__title', { text: t('d_pick_title') }));
        hint.appendChild(h('div.pp-pickhint__text', { text: mode === 'one' ? t('d_pick_text_one') : t('d_pick_text_many') }));
        hint.classList.remove('hidden');
        ask('pick', { mode: mode }).then(function (r) {
            if (r && r.ok === false) endPick({ cancelled: true });
        });
    }
    function pickCount(n) {
        var hint = PP.$('pickhint');
        var c = hint.querySelector('.pp-pickhint__count') || hint.appendChild(h('div.pp-pickhint__count'));
        c.textContent = t('d_pick_count', n);
    }
    function endPick(m) {
        var pick = D.pick;
        D.pick = null;
        PP.$('pickhint').classList.add('hidden');
        PP.$('view-designer').classList.remove('hidden');
        var pts = arr(m && m.points).map(function (p) { return vec(p, 3); });
        if (!pick || !D.def || (m && m.cancelled) || !pts.length) return;
        var i = Number(pick.base.split('.').pop());
        mutate(function (d) {
            var z = d.sources.zones[i];
            if (!z) return;
            if (pick.mode === 'one' || z.shape !== 'poly') {
                z.center = pts[0].map(function (v) { return Math.round(v * 100) / 100; });
            } else {
                var zs = pts.map(function (p) { return p[2]; });
                pts.forEach(function (p) { z.points.push([Math.round(p[0] * 100) / 100, Math.round(p[1] * 100) / 100]); });
                if (z.minZ === null || z.minZ === undefined) z.minZ = Math.floor(Math.min.apply(null, zs) - 2);
                if (z.maxZ === null || z.maxZ === undefined) z.maxZ = Math.ceil(Math.max.apply(null, zs) + 5);
            }
        });
    }

    // ================================================================ dialogs

    function dialog(o) {
        closeDialog();
        var body = h('div', null, [
            h('h2.pg-title', { text: o.title }),
            o.text ? h('div.pp-dialog__text', { text: o.text }) : null
        ].concat(o.body || []));
        var btns = h('div.pp-dialog__btns', null, (o.buttons || []).map(function (b) {
            return btn(b.label, b.cls || '', function () { if (!b.keep) closeDialog(); b.fn && b.fn(); });
        }));
        body.appendChild(btns);
        var veil = h('div.pg-veil.pp-dialog', { class: o.wide ? 'pp-dialog--wide' : '' }, [h('div.pg-modal', null, [body])]);
        veil.addEventListener('mousedown', function (e) { if (e.target === veil) closeDialog(); });
        PP.$('view-designer').appendChild(veil);
        D.dialog = { el: veil, onEnter: o.onEnter };
        setTimeout(function () {
            var f = veil.querySelector('input, textarea') || veil.querySelector('.pg-btn--primary');
            if (f) f.focus();
        }, 0);
        return veil;
    }
    function closeDialog() {
        if (D.dialog && D.dialog.el.parentNode) D.dialog.el.parentNode.removeChild(D.dialog.el);
        D.dialog = null;
    }

    /** Run then() now, or after the owner saved or dropped unsaved changes. */
    function guard(then) {
        if (!dirty()) { then(); return; }
        dialog({
            title: t('d_unsaved_title'), text: t('d_unsaved_text'),
            buttons: [
                { label: t('d_keep_editing'), cls: 'pg-btn--quiet' },
                { label: t('d_discard'), cls: 'pg-btn--danger', fn: function () { if (D.isNew) { D.isNew = false; D.def = null; } else D.saved = snap(); then(); } },
                { label: t('d_save'), cls: 'pg-btn--primary', fn: function () { save().then(function (ok) { if (ok) then(); }); } }
            ]
        });
    }

    function tryClose() {
        guard(function () {
            if (D.def && !D.isNew && dirty()) D.def = shape(JSON.parse(D.saved));
            closeDialog();
            document.body.classList.remove('pp-designer-open');
            PP.close();
        });
    }

    function slug(s) {
        var v = String(s || '').toLowerCase().replace(/[^a-z0-9]+/g, '_').replace(/^_+|_+$/g, '').slice(0, 60);
        if (!/^[a-z]/.test(v)) v = 'event_' + v;
        return v.replace(/_+$/, '');
    }

    function newWizard() {
        var st = { step: 1, label: '', id: '', idTouched: false, category: 'custom', trigger: 'export' };
        function draw() {
            var body = [h('div.pp-steps', null, [1, 2, 3].map(function (n) { return h('span', { class: n <= st.step ? 'is-on' : '' }); }))];
            var buttons = [{ label: t('d_cancel'), cls: 'pg-btn--quiet' }];
            if (st.step === 1) {
                var name = h('input.pg-input', { type: 'text', value: st.label, placeholder: t('d_wiz_name_ph'), maxlength: 80 });
                var idI = h('input.pg-input', { type: 'text', value: st.id, placeholder: 'bank_vault_breach', maxlength: 64, spellcheck: 'false' });
                name.addEventListener('input', function () { st.label = name.value; if (!st.idTouched) { st.id = slug(name.value); idI.value = st.id; } });
                idI.addEventListener('input', function () { st.idTouched = true; st.id = idI.value; });
                body.push(h('label.pp-f', null, [h('span.pg-label', { text: t('d_wiz_name') }), name]));
                body.push(h('label.pp-f', null, [h('span.pg-label', { text: t('d_f_id') }), idI, h('span.pp-sec__hint', { style: 'margin:.2rem 0 0', text: t('d_wiz_id_hint') })]));
                buttons.push({ label: t('d_next'), cls: 'pg-btn--primary', keep: true, fn: function () {
                    if (!st.label.trim()) { name.focus(); return; }
                    if (!/^[a-z][a-z0-9_]{2,63}$/.test(st.id)) { PP.toast(t('d_wiz_bad_id'), 'error'); idI.focus(); return; }
                    if (D.list.some(function (e) { return e.id === st.id; })) { PP.toast(t('d_wiz_taken'), 'error'); idI.focus(); return; }
                    st.step = 2; draw();
                } });
            } else if (st.step === 2) {
                body.push(h('div.pp-f', null, [h('span.pg-label', { text: t('d_f_category') }),
                    chipsEl(opts(CATEGORIES, 'd_cat_'), function (v) { return v === st.category; }, function (v) { st.category = v; draw(); })]));
                buttons.push({ label: t('d_back'), cls: 'pg-btn--quiet', keep: true, fn: function () { st.step = 1; draw(); } });
                buttons.push({ label: t('d_next'), cls: 'pg-btn--primary', keep: true, fn: function () { st.step = 3; draw(); } });
            } else {
                var choices = ['export', 'listen', 'zone', 'game', 'command'].map(function (k) {
                    var b = h('button.pp-chip', { type: 'button', class: st.trigger === k ? 'is-on' : '' }, [
                        h('span', { text: t('d_wiz_t_' + k) }), h('small', { text: t('d_wiz_t_' + k + '_hint') })
                    ]);
                    b.addEventListener('click', function () { st.trigger = k; draw(); });
                    return b;
                });
                body.push(h('div.pp-f', null, [h('span.pg-label', { text: t('d_wiz_trigger') }), h('div.pp-choice', null, choices)]));
                buttons.push({ label: t('d_back'), cls: 'pg-btn--quiet', keep: true, fn: function () { st.step = 2; draw(); } });
                buttons.push({ label: t('d_wiz_create'), cls: 'pg-btn--primary', fn: function () { create(st); } });
            }
            dialog({ title: t('d_wiz_title'), text: t('d_wiz_step' + st.step), body: body, buttons: buttons,
                onEnter: function () { var b = D.dialog.el.querySelector('.pp-dialog__btns .pg-btn--primary'); if (b) b.click(); } });
        }
        draw();
    }

    function blank() {
        var d = D.meta.defaults ? copy(D.meta.defaults) : {};
        return shape(d);
    }

    function create(st) {
        var d = blank();
        d.id = st.id; d.label = st.label.trim(); d.category = st.category;
        d.alert.title = d.label;
        d.enabled = true;
        d.meta = { builtin: false, schema: 1 };
        d.sources.export = st.trigger === 'export';
        d.sources.client = false;
        if (st.trigger === 'listen') d.sources.listen = [{ event: '', raisedBy: 'server', suspect: { source: true }, where: { suspect: true }, match: [] }];
        if (st.trigger === 'zone') d.sources.zones = [{ shape: 'sphere', center: [0, 0, 0], radius: 6.0, 'while': [], forSeconds: 0 }];
        if (st.trigger === 'game') d.sources.game = [{ detector: 'shooting', options: {} }];
        if (st.trigger === 'command') d.sources.command = { name: st.id.slice(0, 32), ace: null, tip: true };
        D.cards.when = true;
        take(d, true);
    }

    function duplicate() {
        guard(function () {
            var d = copy(D.def);
            var id = slug(d.id + '_copy'), n = 2;
            while (D.list.some(function (e) { return e.id === id; })) id = slug(d.id + '_copy' + (n++));
            d.id = id;
            d.label = t('d_copy_of', d.label || D.def.id);
            d.meta = { builtin: false, schema: (d.meta && d.meta.schema) || 1 };
            take(d, true);
        });
    }

    function deleteEvent() {
        var def = D.def;
        dialog({
            title: t('d_delete_title'), text: t('d_delete_text', def.label || def.id),
            buttons: [
                { label: t('d_cancel'), cls: 'pg-btn--quiet' },
                { label: t('d_delete'), cls: 'pg-btn--danger-fill', fn: function () {
                    ask('delete', { id: def.id }).then(function (r) {
                        if (!r.ok) { PP.toast(r.message || t('d_err_save'), 'error'); return; }
                        PP.toast(t('d_deleted', def.label || def.id), 'ok');
                        D.def = null; D.curId = null; D.isNew = false;
                        refreshList().then(function () { renderEditor(); renderSide(); });
                    });
                } }
            ]
        });
    }

    function resetDefault() {
        var def = D.def;
        dialog({
            title: t('d_reset_title'), text: t('d_reset_text', def.label || def.id),
            buttons: [
                { label: t('d_cancel'), cls: 'pg-btn--quiet' },
                { label: t('d_reset'), cls: 'pg-btn--primary', fn: function () {
                    ask('reset', { id: def.id }).then(function (r) {
                        if (!r.ok) { PP.toast(r.message || t('d_err_save'), 'error'); return; }
                        PP.toast(t('d_reset_done'), 'ok');
                        refreshList();
                        if (r.def) take(r.def, false); else load(def.id);
                    });
                } }
            ]
        });
    }

    function presetDialog() {
        ask('presets', {}).then(function (r) {
            var list = arr(r.presets);
            var rows = list.length ? list.map(function (p) {
                var b = h('div.pg-row.pp-ev', null, [
                    h('div.pp-ev__main', null, [
                        h('div.pp-ev__label', { text: p.label || p.event }),
                        h('div.pp-ev__meta', null, [h('span.pp-ev__id', { text: p.event || '' }),
                            p.resource ? h('span.pg-pill', { text: String(p.resource) }) : null,
                            p.raisedBy === 'client' ? h('span.pg-pill.pg-pill--warning', { text: t('d_can_be_faked') }) : null])
                    ])
                ]);
                b.addEventListener('click', function () {
                    closeDialog();
                    mutate(function (d) {
                        d.sources.listen.push(shape({ sources: { listen: [{
                            event: p.event, raisedBy: p.raisedBy, suspect: copy(p.suspect), where: copy(p.where), match: copy(p.match)
                        }] } }).sources.listen[0]);
                    });
                });
                return b;
            }) : [h('div.pp-list-empty', { text: t('d_presets_none') })];
            dialog({ title: t('d_presets_title'), text: t('d_presets_text'), wide: true,
                body: [h('div.pp-list', { style: 'max-height:24rem;padding:0' }, rows)],
                buttons: [{ label: t('d_close'), cls: 'pg-btn--quiet' }] });
        });
    }

    function importDialog() {
        var ta = h('textarea.pg-textarea', { placeholder: t('d_import_ph'), spellcheck: 'false' });
        dialog({ title: t('d_import_title'), text: t('d_import_text'), wide: true, body: [ta],
            buttons: [
                { label: t('d_cancel'), cls: 'pg-btn--quiet' },
                { label: t('d_import'), cls: 'pg-btn--primary', keep: true, fn: function () {
                    if (!ta.value.trim()) return;
                    ask('import', { json: ta.value }).then(function (r) {
                        var rep = r.report;
                        var text = Array.isArray(rep) ? rep.join('\n') : (typeof rep === 'string' ? rep : (r.message || ''));
                        if (!r.ok) { PP.toast(text || t('d_err_import'), 'error'); return; }
                        closeDialog();
                        PP.toast(text || t('d_import_done'), 'ok');
                        refreshList();
                    });
                } }
            ] });
    }

    function exportDialog() {
        var ta = h('textarea.pg-textarea', { readOnly: true, spellcheck: 'false' });
        function run(ids) {
            ask('export', { ids: ids }).then(function (r) {
                if (!r.ok) { PP.toast(r.message || t('d_err_export'), 'error'); return; }
                ta.value = String(r.json || '');
                ta.focus(); ta.select();
            });
        }
        var buttons = [{ label: t('d_close'), cls: 'pg-btn--quiet' },
            { label: t('d_export_all'), cls: 'pg-btn--quiet', keep: true, fn: function () { run(D.list.map(function (e) { return e.id; })); } }];
        if (D.def && !D.isNew) buttons.push({ label: t('d_export_this'), cls: 'pg-btn--primary', keep: true, fn: function () { run([D.def.id]); } });
        dialog({ title: t('d_export_title'), text: t('d_export_text'), wide: true, body: [ta, h('div.pp-copy__hint', { text: t('d_copy_hint') })], buttons: buttons });
        run(D.def && !D.isNew ? [D.def.id] : D.list.map(function (e) { return e.id; }));
    }

    // ================================================================ keys

    function typing(el) {
        if (!el) return false;
        var tag = el.tagName;
        return tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT';
    }

    function key(e) {
        if (D.pick) return;
        var ctrl = e.ctrlKey || e.metaKey;
        if (e.key === 'Escape') {
            e.preventDefault();
            if (D.dialog) closeDialog();
            else if (D.copy) { D.copy = false; renderCopy(); }
            else tryClose();
            return;
        }
        if (D.dialog) {
            if (e.key === 'Enter' && D.dialog.onEnter && document.activeElement && document.activeElement.tagName !== 'TEXTAREA') { e.preventDefault(); D.dialog.onEnter(); }
            return;
        }
        if (ctrl && (e.key === 's' || e.key === 'S')) { e.preventDefault(); save(); return; }
        if (ctrl && !e.shiftKey && (e.key === 'z' || e.key === 'Z')) { e.preventDefault(); undo(); return; }
        if (ctrl && (e.key === 'y' || e.key === 'Y' || (e.shiftKey && (e.key === 'z' || e.key === 'Z')))) { e.preventDefault(); redo(); return; }
        if (typing(document.activeElement)) return;
        if (e.key === 'ArrowDown') { e.preventDefault(); step(1); }
        else if (e.key === 'ArrowUp') { e.preventDefault(); step(-1); }
    }

    // ================================================================ messages from the client

    function message(kind, m) {
        if (kind === 'open') {
            PP.setStrings(m.strings);
            var data = obj(m.data);
            D.list = arr(data.events);
            D.meta = obj(data.meta);
            D.pick = null;
            PP.$('pickhint').classList.add('hidden');
            build();
            PP.show('designer');
            document.body.classList.add('pp-designer-open');
            renderList(); renderSide();
            var want = m.id || D.curId || (D.list[0] && D.list[0].id);
            if (D.def && D.isNew) { renderEditor(); renderSide(); }
            else if (want && D.list.some(function (e) { return e.id === want; })) { D.curId = null; load(want); }
            else { D.def = null; renderEditor(); }
        } else if (kind === 'picked') {
            endPick(m);
        } else if (kind === 'pickcount') {
            pickCount(Number(m.n) || 0);
        } else if (kind === 'changed') {
            if (PP.current !== 'designer') return;
            refreshList();
            if (D.def && !D.isNew && m.id === D.def.id && !m.mine) {
                if (dirty()) { D.changedElsewhere = true; renderEditor(); }
                else load(m.id);
            }
        }
    }

    PP.registerView('designer', { message: message, key: key, hide: function () { closeDialog(); document.body.classList.remove('pp-designer-open'); } });

    // For the theme preview and the mock.
    window.PPDesigner = { state: D, take: take, open: open, dialog: dialog, closeDialog: closeDialog, newWizard: newWizard, renderSide: renderSide };
})();
