/* Built by tools/ui-vue from redm/poggy_police/ui-src. Edit the source there, not this file. */
(function(ui, vue) {
  "use strict";
  const S = vue.reactive({
    open: false,
    loading: false,
    seq: 0,
    // counts each opening: pages start afresh
    hello: null,
    // ledger.hello: me, can, mode, statutes, sentencing ...
    view: "ledger",
    // ledger | belt (the Lawman's Belt, Belt.vue) | records (the Records Office)
    belt: null,
    // belt.hello: me, duty, near (the person, the buttons, the office), can
    records: null,
    // records.hello: the Records Office (Records.vue)
    strings: {},
    tab: "daybook",
    page: null,
    // a detail page over the tab: { name: 'person'|'report'|'case'|'warrant', arg }
    back: [],
    // pages to go back to
    push: { n: 0, topic: "", data: null },
    toast: { text: "", ok: false, info: false, on: false },
    q: "",
    // the search box in the header
    openedAt: Date.now(),
    reason: { open: false, text: "", done: null }
    // the "why this change" box (Config.Ledger.EditReason)
  });
  const EDITS = /* @__PURE__ */ new Set(["report.save", "report.name", "case.save", "statement.save", "circular.save", "person.note", "med.save", "med.case.save"]);
  function askReason() {
    return new Promise((resolve) => {
      if (S.reason.done) S.reason.done(null);
      S.reason.text = "";
      S.reason.open = true;
      S.reason.done = (v) => {
        S.reason.open = false;
        S.reason.done = null;
        resolve(v);
      };
    });
  }
  function ask(action, payload) {
    if (typeof window.__ldMock === "function") {
      return Promise.resolve(window.__ldMock(action, payload || {}));
    }
    return ui.post("ledger", { action, payload: payload || {} }).then((r) => r && typeof r === "object" ? r : { ok: false, err: "noanswer" });
  }
  async function act(action, payload, okText) {
    payload = payload || {};
    if (S.hello && S.hello.editReason && EDITS.has(action) && (payload.id || action === "person.note") && !payload.reason) {
      const why = await askReason();
      if (why === null) return null;
      payload = Object.assign({}, payload, { reason: why });
    }
    const r = await ask(action, payload);
    if (!r.ok) {
      toast(r.message || t("ld_err_failed"));
      return null;
    }
    if (okText) toast(okText, true);
    return r.value === void 0 ? true : r.value;
  }
  function t(key, ...args) {
    let text = S.strings[key];
    if (text === void 0) text = key;
    let i = 0;
    return String(text).replace(/%([sd%])/g, (_, c) => c === "%" ? "%" : i < args.length ? String(args[i++]) : "");
  }
  const can = (p) => !!(S.hello && S.hello.can && S.hello.can[p]);
  function money(n) {
    n = Number(n) || 0;
    return (n < 0 ? "-" : "") + "$" + Math.abs(n).toLocaleString("en-US");
  }
  function when(ts, dateOnly) {
    if (!ts) return "";
    const d = new Date(Number(ts) * 1e3);
    const offset = S.hello ? S.hello.year - new Date((S.hello.now || ts) * 1e3).getFullYear() : 0;
    const date = d.toLocaleDateString("en-US", { month: "short", day: "numeric" }) + ", " + (d.getFullYear() + offset);
    if (dateOnly) return date;
    return date + " " + d.toLocaleTimeString("en-US", { hour: "numeric", minute: "2-digit" });
  }
  function ago(ts) {
    if (!ts) return "";
    const now = S.hello && S.hello.now ? S.hello.now + Math.floor((Date.now() - S.openedAt) / 1e3) : Math.floor(Date.now() / 1e3);
    const s = Math.max(0, now - Number(ts));
    if (s < 60) return t("ld_ago_now");
    if (s < 3600) return t("ld_ago_min", Math.floor(s / 60));
    if (s < 86400) return t("ld_ago_hour", Math.floor(s / 3600));
    return t("ld_ago_day", Math.floor(s / 86400));
  }
  const plural = (n, one, many) => `${n} ${n === 1 ? one : many}`;
  function tone(status) {
    return {
      requested: "warning",
      active: "danger",
      served: "success",
      expired: "",
      recalled: "",
      denied: "",
      draft: "",
      filed: "info",
      processed: "success",
      owed: "warning",
      overdue: "danger",
      paid: "success",
      void: "",
      serving: "danger",
      held: "warning",
      released: "success",
      escaped: "danger",
      not_jailed: "warning",
      open: "info",
      review: "warning",
      closed: "success",
      cold: "",
      cancelled: "",
      referred: "warning",
      transferred: "info",
      paying: "warning",
      critical: "danger",
      high: "warning",
      medium: "info",
      low: ""
    }[status] || "";
  }
  function go(name, arg) {
    if (S.page) S.back.push(S.page);
    S.page = { name, arg };
  }
  function back() {
    S.page = S.back.pop() || null;
  }
  function toTab(tab) {
    S.page = null;
    S.back = [];
    S.tab = tab;
  }
  let toastTimer = null;
  function toast(text, ok) {
    S.toast.text = text;
    S.toast.ok = !!ok;
    S.toast.info = false;
    S.toast.on = true;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => {
      S.toast.on = false;
    }, 4200);
  }
  let actx = null;
  function audio() {
    try {
      actx = actx || new (window.AudioContext || window.webkitAudioContext)();
      if (actx.state === "suspended") actx.resume();
      return actx;
    } catch (e) {
      return null;
    }
  }
  function hiss(a, dur) {
    const b = a.createBuffer(1, Math.floor(a.sampleRate * dur), a.sampleRate), d = b.getChannelData(0);
    for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
    const s = a.createBufferSource();
    s.buffer = b;
    return s;
  }
  function sndStamp() {
    const a = audio();
    if (!a) return;
    const tt = a.currentTime;
    const o = a.createOscillator(), g = a.createGain();
    o.type = "sine";
    o.frequency.setValueAtTime(150, tt);
    o.frequency.exponentialRampToValueAtTime(40, tt + 0.18);
    g.gain.setValueAtTime(0.8, tt);
    g.gain.exponentialRampToValueAtTime(1e-3, tt + 0.32);
    o.connect(g);
    g.connect(a.destination);
    o.start(tt);
    o.stop(tt + 0.34);
  }
  function sndPen() {
    const a = audio();
    if (!a) return;
    const tt = a.currentTime;
    const n = hiss(a, 0.7), f = a.createBiquadFilter(), g = a.createGain();
    f.type = "bandpass";
    f.frequency.value = 3200;
    f.Q.value = 0.9;
    g.gain.setValueAtTime(1e-4, tt);
    [0, 0.16, 0.3, 0.47].forEach((at, i) => {
      g.gain.linearRampToValueAtTime(0.09 + i % 2 * 0.04, tt + at + 0.05);
      g.gain.linearRampToValueAtTime(0.01, tt + at + 0.12);
    });
    g.gain.linearRampToValueAtTime(1e-4, tt + 0.7);
    n.connect(f);
    f.connect(g);
    g.connect(a.destination);
    n.start(tt);
  }
  const COLOURS = ["danger", "danger_soft", "warning", "accent", "highlight", "info", "success", "muted", "plain"];
  const cats = () => S.hello && S.hello.classes || [];
  const catOf = (id) => cats().find((c) => c.id === id) || null;
  const catLabel = (id) => {
    const c = catOf(id);
    return c ? c.label : id || "";
  };
  const catTone = (id) => {
    const c = catOf(id);
    return "ld-cat ld-cat--" + (c && COLOURS.includes(c.colour) ? c.colour : "plain");
  };
  const catRank = (id) => {
    const c = catOf(id);
    return c ? c.sort : 9999;
  };
  const chargeable = (id) => {
    const c = catOf(id);
    return !c || c.chargeable !== false;
  };
  const mods = () => S.hello && S.hello.modifiers || [];
  function modDesc(m) {
    if (!m) return "";
    return m.kind === "fixed" ? t("ld_mod_fixed_desc", m.days, money(m.fine)) : t("ld_mod_pct_desc", m.days, m.fine);
  }
  const byCode = (a, b) => String(a.code).localeCompare(String(b.code), "en", { numeric: true });
  function sortStatutes(list, by) {
    const out = list.slice();
    if (by === "code") out.sort(byCode);
    else if (by === "name") out.sort((a, b) => String(a.title).localeCompare(String(b.title)) || byCode(a, b));
    else if (by === "time") out.sort((a, b) => b.decision - a.decision || b.daysMax - a.daysMax || b.fineMax - a.fineMax || byCode(a, b));
    else out.sort((a, b) => catRank(a.class) - catRank(b.class) || byCode(a, b));
    return out;
  }
  function groupStatutes(list) {
    const groups = /* @__PURE__ */ new Map();
    for (const s of sortStatutes(list, "category")) {
      if (!groups.has(s.class)) groups.set(s.class, { id: s.class, cat: catOf(s.class), rows: [] });
      groups.get(s.class).rows.push(s);
    }
    return [...groups.values()];
  }
  let bookTimer = null;
  function refreshBook() {
    clearTimeout(bookTimer);
    bookTimer = setTimeout(async () => {
      if (!S.hello) return;
      const [a, b] = await Promise.all([ask("statute.list", {}), ask("statute.book", {})]);
      if (!S.hello) return;
      if (a.ok) S.hello.statutes = a.value;
      if (b.ok && b.value) {
        S.hello.classes = b.value.classes || [];
        S.hello.modifiers = b.value.modifiers || [];
      }
    }, 400);
  }
  const _hoisted_1$y = { class: "ld-page" };
  const _hoisted_2$x = { class: "ld-facts" };
  const _hoisted_3$w = { class: "pg-label" };
  const _hoisted_4$w = { class: "pg-num" };
  const _hoisted_5$w = { class: "pg-label" };
  const _hoisted_6$v = { class: "pg-label" };
  const _hoisted_7$v = { class: "pg-num" };
  const _hoisted_8$u = { class: "pg-label" };
  const _hoisted_9$u = { class: "pg-num" };
  const _hoisted_10$u = { class: "pg-muted ld-small pg-num" };
  const _hoisted_11$u = {
    key: 0,
    class: "pg-box ld-fact ld-duty",
    "data-duty": ""
  };
  const _hoisted_12$p = { class: "pg-label" };
  const _hoisted_13$o = { class: "pg-muted ld-small" };
  const _hoisted_14$m = { class: "pg-num" };
  const _hoisted_15$l = { class: "ld-cols" };
  const _hoisted_16$k = { class: "ld-col" };
  const _hoisted_17$k = { class: "pg-label" };
  const _hoisted_18$k = { class: "pg-stack" };
  const _hoisted_19$k = { class: "pg-muted ld-small" };
  const _hoisted_20$k = { class: "pg-label ld-gap" };
  const _hoisted_21$k = { class: "pg-stack" };
  const _hoisted_22$h = { class: "pg-muted ld-small" };
  const _hoisted_23$h = { class: "pg-label ld-gap" };
  const _hoisted_24$h = { class: "pg-table ld-table" };
  const _hoisted_25$h = { class: "pg-muted" };
  const _hoisted_26$g = { class: "pg-num pg-muted" };
  const _hoisted_27$g = { class: "ld-col" };
  const _hoisted_28$g = { class: "pg-label" };
  const _hoisted_29$f = { class: "pg-stack" };
  const _hoisted_30$e = ["data-circular"];
  const _hoisted_31$e = { class: "ld-note-head" };
  const _hoisted_32$e = { class: "ld-line" };
  const _hoisted_33$d = { class: "pg-label ld-gap" };
  const _hoisted_34$d = { class: "pg-stack" };
  const _hoisted_35$c = { class: "pg-label ld-gap" };
  const _hoisted_36$a = { class: "pg-table ld-table" };
  const _hoisted_37$9 = ["data-report", "onClick"];
  const _hoisted_38$9 = { class: "pg-num" };
  const _hoisted_39$9 = { class: "pg-muted" };
  const _hoisted_40$8 = { key: 0 };
  const _hoisted_41$7 = {
    colspan: "4",
    class: "pg-empty"
  };
  const _sfc_main$y = {
    __name: "DayBook",
    setup(__props) {
      const d = vue.ref(null);
      const duty = vue.ref(null);
      const roster = vue.ref([]);
      async function load() {
        const r = await ask("ledger.daybook", {});
        if (r.ok) d.value = r.value;
        const p = S.hello.parts || {};
        if (p.duty) {
          const m = await ask("duty.me", {});
          if (m.ok) duty.value = m.value;
        }
        if (p.roster && (can("roster_view") || can("roster_view_all"))) {
          const ro = await ask("roster.live", { watch: false });
          if (ro.ok) roster.value = Array.isArray(ro.value) ? ro.value : ro.value.officers || ro.value.rows || [];
        }
      }
      vue.onMounted(load);
      vue.watch(() => S.push.n, () => {
        const p = S.push;
        if (p.topic === "roster" && p.data) {
          roster.value = Array.isArray(p.data) ? p.data : p.data.officers || [];
          return;
        }
        if (p.topic === "duty" && p.data) {
          duty.value = p.data;
          return;
        }
        load();
      });
      function openIncident(i) {
        go("report", { kind: "occurrence", incident: i });
      }
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$y, [
          !d.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_loading")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              vue.createElementVNode("div", _hoisted_2$x, [
                vue.createElementVNode("button", {
                  class: "pg-box ld-fact",
                  type: "button",
                  "data-act": "db-warrants",
                  onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(toTab)("warrants"))
                }, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_3$w,
                    vue.toDisplayString(vue.unref(t)("ld_db_active_warrants")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "b",
                    _hoisted_4$w,
                    vue.toDisplayString(d.value.activeWarrants),
                    1
                    /* TEXT */
                  )
                ]),
                vue.createElementVNode("button", {
                  class: "pg-box ld-fact",
                  type: "button",
                  "data-act": "db-pending",
                  onClick: _cache[1] || (_cache[1] = ($event) => vue.unref(toTab)("warrants"))
                }, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_5$w,
                    vue.toDisplayString(vue.unref(t)("ld_db_awaiting")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "b",
                    {
                      class: vue.normalizeClass(["pg-num", d.value.pending.length ? "ld-warn" : ""])
                    },
                    vue.toDisplayString(d.value.pending.length),
                    3
                    /* TEXT, CLASS */
                  )
                ]),
                vue.createElementVNode("button", {
                  class: "pg-box ld-fact",
                  type: "button",
                  "data-act": "db-roll",
                  onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(toTab)("roll"))
                }, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_6$v,
                    vue.toDisplayString(vue.unref(t)("ld_db_roll")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "b",
                    _hoisted_7$v,
                    vue.toDisplayString(d.value.roll),
                    1
                    /* TEXT */
                  )
                ]),
                vue.createElementVNode("button", {
                  class: "pg-box ld-fact",
                  type: "button",
                  "data-act": "db-fines",
                  onClick: _cache[3] || (_cache[3] = ($event) => vue.unref(toTab)("roll"))
                }, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_8$u,
                    vue.toDisplayString(vue.unref(t)("ld_db_fines")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "b",
                    _hoisted_9$u,
                    vue.toDisplayString(vue.unref(money)(d.value.finesOwed.total)),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_10$u,
                    vue.toDisplayString(vue.unref(plural)(d.value.finesOwed.count, vue.unref(t)("ld_fine_one"), vue.unref(t)("ld_fine_many"))),
                    1
                    /* TEXT */
                  )
                ]),
                duty.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_11$u, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_12$p,
                    vue.toDisplayString(vue.unref(t)("ld_db_duty")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "b",
                    null,
                    vue.toDisplayString(duty.value.statusLabel || duty.value.status || ""),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("span", _hoisted_13$o, [
                    duty.value.since ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_db_since", vue.unref(ago)(duty.value.since))) + " · ",
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode(
                      "span",
                      _hoisted_14$m,
                      vue.toDisplayString(vue.unref(money)(duty.value.paidShift || 0)),
                      1
                      /* TEXT */
                    ),
                    vue.createTextVNode(
                      " " + vue.toDisplayString(vue.unref(t)("ld_db_paid_shift")),
                      1
                      /* TEXT */
                    )
                  ])
                ])) : vue.createCommentVNode("v-if", true)
              ]),
              vue.createElementVNode("div", _hoisted_15$l, [
                vue.createElementVNode("div", _hoisted_16$k, [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_17$k,
                    vue.toDisplayString(vue.unref(t)("ld_db_waiting_sig")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_18$k, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(d.value.pending, (w) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: w.id,
                          clickable: "",
                          title: w.subject.name,
                          sub: w.counts.map((c) => c.code + " " + c.title).join(", "),
                          "data-warrant": w.id,
                          onClick: ($event) => vue.unref(go)("warrant", { id: w.id })
                        }, {
                          actions: vue.withCtx(() => [
                            vue.createElementVNode(
                              "span",
                              _hoisted_19$k,
                              vue.toDisplayString(vue.unref(t)("ld_by", w.requestedBy.name)) + " · " + vue.toDisplayString(vue.unref(ago)(w.createdAt)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["title", "sub", "data-warrant", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !d.value.pending.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_db_none_waiting")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_20$k,
                    vue.toDisplayString(vue.unref(t)("ld_db_calls")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_21$k, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(d.value.incidents, (i) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: i.id,
                          title: i.label + (i.town ? " · " + i.town : ""),
                          sub: i.description || ""
                        }, {
                          actions: vue.withCtx(() => [
                            vue.createElementVNode(
                              "span",
                              _hoisted_22$h,
                              vue.toDisplayString(vue.unref(ago)(i.at)),
                              1
                              /* TEXT */
                            ),
                            vue.unref(can)("records_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 0,
                              variant: "quiet",
                              "data-act": "db-inc-" + i.id,
                              onClick: ($event) => openIncident(i)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_write_up")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["data-act", "onClick"])) : vue.createCommentVNode("v-if", true)
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["title", "sub"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !d.value.incidents.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_db_no_calls")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  roster.value.length ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      vue.createElementVNode(
                        "h2",
                        _hoisted_23$h,
                        vue.toDisplayString(vue.unref(t)("ld_db_on_duty")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("table", _hoisted_24$h, [
                        vue.createElementVNode("tbody", null, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(roster.value, (o) => {
                              return vue.openBlock(), vue.createElementBlock("tr", {
                                key: o.charId
                              }, [
                                vue.createElementVNode(
                                  "td",
                                  null,
                                  vue.toDisplayString(o.name),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "td",
                                  _hoisted_25$h,
                                  vue.toDisplayString(o.rankLabel || ""),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "td",
                                  null,
                                  vue.toDisplayString(o.callsign || ""),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode("td", null, [
                                  vue.createVNode(
                                    _component_PgPill,
                                    null,
                                    {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(o.statusLabel || o.status || ""),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    },
                                    1024
                                    /* DYNAMIC_SLOTS */
                                  )
                                ]),
                                vue.createElementVNode(
                                  "td",
                                  _hoisted_26$g,
                                  vue.toDisplayString(vue.unref(ago)(o.since)),
                                  1
                                  /* TEXT */
                                )
                              ]);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          ))
                        ])
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : vue.createCommentVNode("v-if", true)
                ]),
                vue.createElementVNode("div", _hoisted_27$g, [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_28$g,
                    vue.toDisplayString(vue.unref(t)("ld_db_circulars")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_29$f, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(d.value.circulars, (c) => {
                        return vue.openBlock(), vue.createElementBlock("div", {
                          key: c.id,
                          class: "ld-note pg-box",
                          "data-circular": c.id
                        }, [
                          vue.createElementVNode("div", _hoisted_31$e, [
                            vue.createElementVNode(
                              "b",
                              null,
                              vue.toDisplayString(c.title),
                              1
                              /* TEXT */
                            ),
                            vue.createVNode(
                              _component_PgPill,
                              { variant: "info" },
                              {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_circ_" + c.kind)),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              },
                              1024
                              /* DYNAMIC_SLOTS */
                            )
                          ]),
                          vue.createElementVNode(
                            "div",
                            _hoisted_32$e,
                            vue.toDisplayString(c.description),
                            1
                            /* TEXT */
                          )
                        ], 8, _hoisted_30$e);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !d.value.circulars.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_db_no_circulars")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_33$d,
                    vue.toDisplayString(vue.unref(t)("ld_db_my_drafts")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_34$d, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(d.value.drafts, (r) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: r.id,
                          clickable: "",
                          title: r.title,
                          sub: r.number,
                          onClick: ($event) => vue.unref(go)("report", { id: r.id })
                        }, null, 8, ["title", "sub", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !d.value.drafts.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_db_no_drafts")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_35$c,
                    vue.toDisplayString(vue.unref(t)("ld_db_recent")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("table", _hoisted_36$a, [
                    vue.createElementVNode("tbody", null, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(d.value.recent, (r) => {
                          return vue.openBlock(), vue.createElementBlock("tr", {
                            key: r.id,
                            class: "ld-click",
                            "data-report": r.id,
                            onClick: ($event) => vue.unref(go)("report", { id: r.id })
                          }, [
                            vue.createElementVNode(
                              "td",
                              _hoisted_38$9,
                              vue.toDisplayString(r.number),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              null,
                              vue.toDisplayString(r.title),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              _hoisted_39$9,
                              vue.toDisplayString(r.author.name),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("td", null, [
                              vue.createVNode(_component_PgPill, {
                                variant: vue.unref(tone)(r.status)
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_st_" + r.status)),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["variant"])
                            ])
                          ], 8, _hoisted_37$9);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !d.value.recent.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_40$8, [
                        vue.createElementVNode(
                          "td",
                          _hoisted_41$7,
                          vue.toDisplayString(vue.unref(t)("ld_none")),
                          1
                          /* TEXT */
                        )
                      ])) : vue.createCommentVNode("v-if", true)
                    ])
                  ])
                ])
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          ))
        ]);
      };
    }
  };
  function usePaged(action, payload, kinds) {
    const rows = vue.ref([]);
    const more = vue.ref(false);
    const busy = vue.ref(false);
    let cursor = null;
    let again = false;
    let timer = null;
    async function load(reset) {
      if (busy.value) {
        if (reset) again = true;
        return;
      }
      busy.value = true;
      if (reset) {
        cursor = null;
      }
      const p = Object.assign({}, typeof payload === "function" ? payload() : payload || {});
      if (cursor) Object.assign(p, cursor);
      const r = await ask(action, p);
      busy.value = false;
      if (r.ok) {
        const v = r.value || {};
        const list = Array.isArray(v) ? v : v.rows || [];
        rows.value = reset ? list : rows.value.concat(list);
        more.value = !!v.more;
        cursor = v.before ? { before: v.before } : v.after ? { after: v.after } : null;
      } else {
        toast(r.message);
      }
      if (again) {
        again = false;
        load(true);
      }
    }
    function soon() {
      clearTimeout(timer);
      timer = setTimeout(() => load(true), 400);
    }
    if (kinds && kinds.length) {
      vue.watch(() => S.push.n, () => {
        const p = S.push;
        const kind = p.data && p.data.kind || p.topic;
        if (kinds.includes(kind) || kinds.includes(p.topic)) soon();
      });
    }
    return { rows, more, busy, load };
  }
  const _hoisted_1$x = { class: "ld-page" };
  const _hoisted_2$w = { class: "pg-line ld-toolbar" };
  const _hoisted_3$v = ["placeholder"];
  const _hoisted_4$v = { class: "pg-label" };
  const _hoisted_5$v = { class: "pg-stack" };
  const _hoisted_6$u = {
    key: 1,
    class: "pg-label ld-gap"
  };
  const _hoisted_7$u = { class: "pg-table-wrap pg-grow" };
  const _hoisted_8$t = {
    key: 0,
    class: "pg-table ld-table"
  };
  const _hoisted_9$t = ["data-person", "onClick"];
  const _hoisted_10$t = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_11$t = { class: "pg-num" };
  const _hoisted_12$o = { class: "pg-num pg-muted" };
  const _hoisted_13$n = { key: 0 };
  const _hoisted_14$l = {
    colspan: "4",
    class: "pg-empty"
  };
  const _hoisted_15$k = {
    key: 2,
    class: "pg-line"
  };
  const _sfc_main$x = {
    __name: "Persons",
    setup(__props) {
      const q = vue.ref(S.q || "");
      const go$1 = (name, id) => go(S.hello && S.hello.book === "medical" ? "patient" : name, id);
      const near = vue.ref([]);
      const list = usePaged("person.search", () => ({ q: q.value }));
      const searched = vue.ref(false);
      function find() {
        if (q.value.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        S.q = q.value;
        searched.value = true;
        list.load(true);
      }
      async function nearby() {
        const r = await ask("person.nearby", {});
        if (r.ok) {
          near.value = r.value;
          if (!r.value.length) toast(t("ld_nobody_near"));
        }
      }
      vue.onMounted(() => {
        if (q.value.trim().length >= 2) find();
      });
      vue.watch(() => S.q, (v) => {
        if (v !== q.value) {
          q.value = v;
          find();
        }
      });
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$x, [
          vue.createElementVNode("div", _hoisted_2$w, [
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_search_ph"),
              "data-field": "per-q",
              onKeydown: vue.withKeys(find, ["enter"])
            }, null, 40, _hoisted_3$v), [
              [vue.vModelText, q.value]
            ]),
            vue.createVNode(_component_PgButton, {
              "data-act": "per-find",
              onClick: find
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_find")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "per-near",
              onClick: nearby
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_who_near")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ]),
          near.value.length ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 0 },
            [
              vue.createElementVNode(
                "h2",
                _hoisted_4$v,
                vue.toDisplayString(vue.unref(t)("ld_near_you")),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_5$v, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(near.value, (p) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: p.charId,
                      clickable: "",
                      title: p.name,
                      sub: vue.unref(t)("ld_metres", p.distance),
                      onClick: ($event) => go$1("person", p.charId)
                    }, null, 8, ["title", "sub", "onClick"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          )) : vue.createCommentVNode("v-if", true),
          searched.value ? (vue.openBlock(), vue.createElementBlock(
            "h2",
            _hoisted_6$u,
            vue.toDisplayString(vue.unref(t)("ld_register")),
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          vue.createElementVNode("div", _hoisted_7$u, [
            searched.value ? (vue.openBlock(), vue.createElementBlock("table", _hoisted_8$t, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_name")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_born")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_marks")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_seen")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(list).rows.value, (p) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: p.charId,
                      class: "ld-click",
                      "data-person": p.charId,
                      onClick: ($event) => go$1("person", p.charId)
                    }, [
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(p.name),
                          1
                          /* TEXT */
                        ),
                        p.aliases.length ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_10$t,
                          " · " + vue.toDisplayString(vue.unref(t)("ld_alias")) + " " + vue.toDisplayString(p.aliases.join(", ")),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode(
                        "td",
                        _hoisted_11$t,
                        vue.toDisplayString(p.dob || ""),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(p.flags, (f) => {
                            return vue.openBlock(), vue.createBlock(
                              _component_PgPill,
                              {
                                key: f,
                                variant: "warning"
                              },
                              {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(f),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              },
                              1024
                              /* DYNAMIC_SLOTS */
                            );
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        ))
                      ]),
                      vue.createElementVNode(
                        "td",
                        _hoisted_12$o,
                        vue.toDisplayString(p.lastSeen ? vue.unref(ago)(p.lastSeen) : ""),
                        1
                        /* TEXT */
                      )
                    ], 8, _hoisted_9$t);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_13$n, [
                  vue.createElementVNode(
                    "td",
                    _hoisted_14$l,
                    vue.toDisplayString(vue.unref(t)("ld_no_match")),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ])) : (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_register_help")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }))
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_15$k, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "per-more",
              onClick: _cache[1] || (_cache[1] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$w = { class: "ld-page" };
  const _hoisted_2$v = { class: "pg-num" };
  const _hoisted_3$u = { class: "pg-num" };
  const _hoisted_4$u = { class: "ld-person-head" };
  const _hoisted_5$u = { class: "ld-name" };
  const _hoisted_6$t = { class: "ld-line" };
  const _hoisted_7$t = { class: "pg-num" };
  const _hoisted_8$s = { class: "ld-line" };
  const _hoisted_9$s = { class: "ld-facts ld-facts-small" };
  const _hoisted_10$s = { class: "pg-box ld-fact" };
  const _hoisted_11$s = { class: "pg-label" };
  const _hoisted_12$n = { class: "pg-box ld-fact" };
  const _hoisted_13$m = { class: "pg-label" };
  const _hoisted_14$k = { class: "pg-num" };
  const _hoisted_15$j = { class: "pg-box ld-fact" };
  const _hoisted_16$j = { class: "pg-label" };
  const _hoisted_17$j = { class: "pg-num" };
  const _hoisted_18$j = { class: "pg-line ld-toolbar" };
  const _hoisted_19$j = {
    key: 0,
    class: "ld-sheet pg-stack"
  };
  const _hoisted_20$j = { class: "pg-field" };
  const _hoisted_21$j = { class: "pg-label" };
  const _hoisted_22$g = { class: "pg-line" };
  const _hoisted_23$g = {
    key: 1,
    class: "ld-sheet ld-prose"
  };
  const _hoisted_24$g = { class: "ld-cols" };
  const _hoisted_25$g = { class: "ld-col" };
  const _hoisted_26$f = { class: "pg-label" };
  const _hoisted_27$f = { class: "pg-table ld-table" };
  const _hoisted_28$f = ["onClick"];
  const _hoisted_29$e = { class: "pg-num" };
  const _hoisted_30$d = { key: 0 };
  const _hoisted_31$d = { class: "pg-empty" };
  const _hoisted_32$d = { class: "pg-label ld-gap" };
  const _hoisted_33$c = { class: "pg-table ld-table" };
  const _hoisted_34$c = ["onClick"];
  const _hoisted_35$b = { class: "pg-num" };
  const _hoisted_36$9 = { class: "pg-muted" };
  const _hoisted_37$8 = { class: "pg-num pg-muted" };
  const _hoisted_38$8 = { key: 0 };
  const _hoisted_39$8 = { class: "pg-empty" };
  const _hoisted_40$7 = { class: "pg-label ld-gap" };
  const _hoisted_41$6 = { class: "pg-stack" };
  const _hoisted_42$6 = { class: "ld-col" };
  const _hoisted_43$6 = { class: "pg-label" };
  const _hoisted_44$5 = { class: "pg-table ld-table" };
  const _hoisted_45$5 = { class: "pg-num" };
  const _hoisted_46$5 = { class: "pg-num" };
  const _hoisted_47$5 = { key: 0 };
  const _hoisted_48$5 = { class: "pg-empty" };
  const _hoisted_49$4 = { class: "pg-label ld-gap" };
  const _hoisted_50$4 = { class: "pg-table ld-table" };
  const _hoisted_51$4 = { class: "pg-num" };
  const _hoisted_52$3 = { class: "pg-num" };
  const _hoisted_53$3 = { class: "ld-r" };
  const _hoisted_54$3 = { key: 0 };
  const _hoisted_55$3 = { class: "pg-empty" };
  const _hoisted_56$3 = { class: "pg-label ld-gap" };
  const _hoisted_57$3 = { class: "pg-table ld-table" };
  const _hoisted_58$3 = ["data-seized"];
  const _hoisted_59$2 = { class: "pg-muted ld-small" };
  const _hoisted_60$1 = { class: "ld-r" };
  const _hoisted_61$1 = { class: "pg-label ld-gap" };
  const _hoisted_62$1 = { class: "pg-stack" };
  const _hoisted_63$1 = { class: "pg-num pg-muted ld-small" };
  const _sfc_main$w = {
    __name: "PersonPage",
    props: { charId: { type: String, required: true } },
    setup(__props) {
      const props = __props;
      const p = vue.ref(null);
      const editing = vue.ref(false);
      const notes = vue.ref("");
      const aliases = vue.ref("");
      const flags = vue.ref("");
      async function load() {
        const r = await ask("person.get", { charId: props.charId });
        if (r.ok) p.value = r.value;
      }
      vue.onMounted(load);
      vue.watch(() => S.push.n, load);
      const wanted = vue.computed(() => p.value ? p.value.warrants.filter((w) => w.status === "active") : []);
      function edit() {
        notes.value = p.value.notes || "";
        aliases.value = (p.value.aliases || []).join(", ");
        flags.value = (p.value.flags || []).join(", ");
        editing.value = true;
      }
      async function save() {
        const split = (s) => s.split(",").map((x) => x.trim()).filter(Boolean);
        const v = await act("person.note", { charId: props.charId, notes: notes.value, aliases: split(aliases.value), flags: split(flags.value) }, t("ld_saved"));
        if (v) {
          p.value = v;
          editing.value = false;
          sndPen();
        }
      }
      async function giveBack(x) {
        const v = await act("person.return", { id: x.id, charId: props.charId }, t("ld_returned"));
        if (v && typeof v === "object") p.value = v;
        else if (v) load();
      }
      const held = (x) => x.kind === "money" ? money(x.amount || 0) : x.qty && x.qty > 1 ? x.qty + " × " + x.label : x.label;
      async function collect(f) {
        const v = await act("fine.collect", { id: f.id }, t("ld_fine_collected"));
        if (v) load();
      }
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgRow = vue.resolveComponent("PgRow");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$w, [
          !p.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_loading")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(wanted.value, (w) => {
                  return vue.openBlock(), vue.createElementBlock("div", {
                    key: w.id,
                    class: "ld-wanted",
                    "data-wanted": ""
                  }, [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_wanted")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("span", null, [
                      vue.createTextVNode(
                        vue.toDisplayString(w.counts.map((c) => c.title).join(", ")),
                        1
                        /* TEXT */
                      ),
                      w.deadOrAlive ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          vue.createTextVNode(
                            " · " + vue.toDisplayString(vue.unref(t)("ld_dead_or_alive")),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true),
                      w.bounty ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 1 },
                        [
                          vue.createTextVNode(
                            " · " + vue.toDisplayString(vue.unref(t)("ld_bounty")) + " ",
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "span",
                            _hoisted_2$v,
                            vue.toDisplayString(vue.unref(money)(w.bounty)),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      onClick: ($event) => vue.unref(go)("warrant", { id: w.id })
                    }, {
                      default: vue.withCtx(() => [
                        vue.createElementVNode(
                          "span",
                          _hoisted_3$u,
                          vue.toDisplayString(w.number),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 2
                      /* DYNAMIC */
                    }, 1032, ["onClick"])
                  ]);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              vue.createElementVNode("div", _hoisted_4$u, [
                vue.createElementVNode("div", null, [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_5$u,
                    vue.toDisplayString(p.value.name),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_6$t, [
                    p.value.dob ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_born")) + " ",
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_7$t,
                          vue.toDisplayString(p.value.dob),
                          1
                          /* TEXT */
                        ),
                        _cache[7] || (_cache[7] = vue.createTextVNode(" · "))
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    p.value.gender ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(p.value.gender) + " · ",
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createVNode(_component_PgPill, {
                      variant: p.value.online ? "success" : ""
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(p.value.online ? vue.unref(t)("ld_in_town") : vue.unref(t)("ld_away")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["variant"]),
                    p.value.aliases.length ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 2 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(vue.unref(t)("ld_alias")) + " " + vue.toDisplayString(p.value.aliases.join(", ")),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode("div", _hoisted_8$s, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(p.value.flags, (f) => {
                        return vue.openBlock(), vue.createBlock(
                          _component_PgPill,
                          {
                            key: f,
                            variant: "warning"
                          },
                          {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(f),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          },
                          1024
                          /* DYNAMIC_SLOTS */
                        );
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])
                ]),
                vue.createElementVNode("div", _hoisted_9$s, [
                  vue.createElementVNode("div", _hoisted_10$s, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_11$s,
                      vue.toDisplayString(vue.unref(t)("ld_owes")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "b",
                      {
                        class: vue.normalizeClass(["pg-num", p.value.owed > 0 ? "ld-warn" : ""])
                      },
                      vue.toDisplayString(vue.unref(money)(p.value.owed)),
                      3
                      /* TEXT, CLASS */
                    )
                  ]),
                  vue.createElementVNode("div", _hoisted_12$n, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_13$m,
                      vue.toDisplayString(vue.unref(t)("ld_tab_reports")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "b",
                      _hoisted_14$k,
                      vue.toDisplayString(p.value.reports.length),
                      1
                      /* TEXT */
                    )
                  ]),
                  vue.createElementVNode("div", _hoisted_15$j, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_16$j,
                      vue.toDisplayString(vue.unref(t)("ld_sentences")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "b",
                      _hoisted_17$j,
                      vue.toDisplayString(p.value.sentences.length),
                      1
                      /* TEXT */
                    )
                  ])
                ])
              ]),
              vue.createElementVNode("div", _hoisted_18$j, [
                vue.unref(can)("records_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  "data-act": "pp-arrest",
                  onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("report", { kind: "arrest", charId: p.value.charId }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_new_arrest")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                vue.unref(can)("fine") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 1,
                  variant: "quiet",
                  "data-act": "pp-fine",
                  onClick: _cache[1] || (_cache[1] = ($event) => vue.unref(go)("report", { kind: "fine", charId: p.value.charId }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_new_fine")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                vue.unref(can)("warrant_request") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 2,
                  variant: "quiet",
                  "data-act": "pp-warrant",
                  onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(go)("warrant", { request: true, charId: p.value.charId }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_request_warrant")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                vue.unref(can)("records_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 3,
                  variant: "quiet",
                  "data-act": "pp-notes",
                  onClick: edit
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_edit_notes")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ]),
              editing.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_19$j, [
                vue.createVNode(_component_PgInput, {
                  modelValue: aliases.value,
                  "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => aliases.value = $event),
                  label: vue.unref(t)("ld_aliases_label"),
                  "data-field": "pp-aliases"
                }, null, 8, ["modelValue", "label"]),
                vue.createVNode(_component_PgInput, {
                  modelValue: flags.value,
                  "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => flags.value = $event),
                  label: vue.unref(t)("ld_flags_label"),
                  "data-field": "pp-flags"
                }, null, 8, ["modelValue", "label"]),
                vue.createElementVNode("label", _hoisted_20$j, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_21$j,
                    vue.toDisplayString(vue.unref(t)("ld_notes")),
                    1
                    /* TEXT */
                  ),
                  vue.withDirectives(vue.createElementVNode(
                    "textarea",
                    {
                      "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => notes.value = $event),
                      class: "pg-input ld-text",
                      rows: "4",
                      "data-field": "pp-notes"
                    },
                    null,
                    512
                    /* NEED_PATCH */
                  ), [
                    [vue.vModelText, notes.value]
                  ])
                ]),
                vue.createElementVNode("div", _hoisted_22$g, [
                  vue.createVNode(_component_PgButton, {
                    variant: "primary",
                    "data-act": "pp-save",
                    onClick: save
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_save")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: _cache[6] || (_cache[6] = ($event) => editing.value = false)
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_cancel")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])
              ])) : p.value.notes ? (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_23$g,
                vue.toDisplayString(p.value.notes),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_24$g, [
                vue.createElementVNode("div", _hoisted_25$g, [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_26$f,
                    vue.toDisplayString(vue.unref(t)("ld_tab_warrants")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("table", _hoisted_27$f, [
                    vue.createElementVNode("tbody", null, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(p.value.warrants, (w) => {
                          return vue.openBlock(), vue.createElementBlock("tr", {
                            key: w.id,
                            class: "ld-click",
                            onClick: ($event) => vue.unref(go)("warrant", { id: w.id })
                          }, [
                            vue.createElementVNode(
                              "td",
                              _hoisted_29$e,
                              vue.toDisplayString(w.number),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              null,
                              vue.toDisplayString(w.counts.map((c) => c.code).join(", ")),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("td", null, [
                              vue.createVNode(_component_PgPill, {
                                variant: vue.unref(tone)(w.status)
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_ws_" + w.status)),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["variant"])
                            ])
                          ], 8, _hoisted_28$f);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !p.value.warrants.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_30$d, [
                        vue.createElementVNode(
                          "td",
                          _hoisted_31$d,
                          vue.toDisplayString(vue.unref(t)("ld_none")),
                          1
                          /* TEXT */
                        )
                      ])) : vue.createCommentVNode("v-if", true)
                    ])
                  ]),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_32$d,
                    vue.toDisplayString(vue.unref(t)("ld_tab_reports")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("table", _hoisted_33$c, [
                    vue.createElementVNode("tbody", null, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(p.value.reports, (r) => {
                          return vue.openBlock(), vue.createElementBlock("tr", {
                            key: r.id,
                            class: "ld-click",
                            onClick: ($event) => vue.unref(go)("report", { id: r.id })
                          }, [
                            vue.createElementVNode(
                              "td",
                              _hoisted_35$b,
                              vue.toDisplayString(r.number),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              null,
                              vue.toDisplayString(r.title),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              _hoisted_36$9,
                              vue.toDisplayString(vue.unref(t)("ld_role_" + r.role)),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              _hoisted_37$8,
                              vue.toDisplayString(vue.unref(when)(r.createdAt, true)),
                              1
                              /* TEXT */
                            )
                          ], 8, _hoisted_34$c);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !p.value.reports.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_38$8, [
                        vue.createElementVNode(
                          "td",
                          _hoisted_39$8,
                          vue.toDisplayString(vue.unref(t)("ld_none")),
                          1
                          /* TEXT */
                        )
                      ])) : vue.createCommentVNode("v-if", true)
                    ])
                  ]),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_40$7,
                    vue.toDisplayString(vue.unref(t)("ld_tab_cases")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_41$6, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(p.value.cases, (c) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: c.id,
                          clickable: "",
                          title: c.title,
                          sub: c.number,
                          onClick: ($event) => vue.unref(go)("case", { id: c.id })
                        }, null, 8, ["title", "sub", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !p.value.cases.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_none")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ])
                ]),
                vue.createElementVNode("div", _hoisted_42$6, [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_43$6,
                    vue.toDisplayString(vue.unref(t)("ld_sentences")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("table", _hoisted_44$5, [
                    vue.createElementVNode("tbody", null, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(p.value.sentences, (s) => {
                          return vue.openBlock(), vue.createElementBlock("tr", {
                            key: s.id
                          }, [
                            vue.createElementVNode(
                              "td",
                              _hoisted_45$5,
                              vue.toDisplayString(vue.unref(when)(s.createdAt, true)),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              null,
                              vue.toDisplayString(vue.unref(t)("ld_disp_" + s.disposition)),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              _hoisted_46$5,
                              vue.toDisplayString(s.days ? vue.unref(t)("ld_days_n", s.days) : "") + " " + vue.toDisplayString(s.fine ? vue.unref(money)(s.fine) : ""),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("td", null, [
                              vue.createVNode(_component_PgPill, {
                                variant: vue.unref(tone)(s.status)
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_ss_" + s.status)),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["variant"])
                            ])
                          ]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !p.value.sentences.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_47$5, [
                        vue.createElementVNode(
                          "td",
                          _hoisted_48$5,
                          vue.toDisplayString(vue.unref(t)("ld_none")),
                          1
                          /* TEXT */
                        )
                      ])) : vue.createCommentVNode("v-if", true)
                    ])
                  ]),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_49$4,
                    vue.toDisplayString(vue.unref(t)("ld_fines")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("table", _hoisted_50$4, [
                    vue.createElementVNode("tbody", null, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(p.value.fines, (f) => {
                          return vue.openBlock(), vue.createElementBlock("tr", {
                            key: f.id
                          }, [
                            vue.createElementVNode(
                              "td",
                              _hoisted_51$4,
                              vue.toDisplayString(f.number),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              _hoisted_52$3,
                              vue.toDisplayString(vue.unref(money)(f.amount)),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("td", null, [
                              vue.createVNode(_component_PgPill, {
                                variant: vue.unref(tone)(f.status)
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_fs_" + f.status)),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["variant"])
                            ]),
                            vue.createElementVNode("td", _hoisted_53$3, [
                              vue.unref(can)("fine") && (f.status === "owed" || f.status === "overdue") && p.value.online ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                key: 0,
                                variant: "quiet",
                                "data-act": "pp-collect-" + f.id,
                                onClick: ($event) => collect(f)
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_collect")),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["data-act", "onClick"])) : vue.createCommentVNode("v-if", true)
                            ])
                          ]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !p.value.fines.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_54$3, [
                        vue.createElementVNode(
                          "td",
                          _hoisted_55$3,
                          vue.toDisplayString(vue.unref(t)("ld_none")),
                          1
                          /* TEXT */
                        )
                      ])) : vue.createCommentVNode("v-if", true)
                    ])
                  ]),
                  p.value.seized && p.value.seized.length ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      vue.createElementVNode(
                        "h2",
                        _hoisted_56$3,
                        vue.toDisplayString(vue.unref(t)("ld_property_held")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("table", _hoisted_57$3, [
                        vue.createElementVNode("tbody", null, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(p.value.seized, (x) => {
                              return vue.openBlock(), vue.createElementBlock("tr", {
                                key: x.id,
                                "data-seized": x.id
                              }, [
                                vue.createElementVNode(
                                  "td",
                                  null,
                                  vue.toDisplayString(held(x)),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "td",
                                  _hoisted_59$2,
                                  vue.toDisplayString(vue.unref(t)("ld_taken_by", x.by || "")) + ", " + vue.toDisplayString(vue.unref(when)(x.at, true)),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode("td", _hoisted_60$1, [
                                  vue.unref(can)("search") && p.value.online ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                    key: 0,
                                    variant: "quiet",
                                    "data-act": "pp-return-" + x.id,
                                    onClick: ($event) => giveBack(x)
                                  }, {
                                    default: vue.withCtx(() => [
                                      vue.createTextVNode(
                                        vue.toDisplayString(vue.unref(t)("ld_give_back")),
                                        1
                                        /* TEXT */
                                      )
                                    ]),
                                    _: 2
                                    /* DYNAMIC */
                                  }, 1032, ["data-act", "onClick"])) : vue.createCommentVNode("v-if", true)
                                ])
                              ], 8, _hoisted_58$3);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          ))
                        ])
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : vue.createCommentVNode("v-if", true),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_61$1,
                    vue.toDisplayString(vue.unref(t)("ld_tab_statements")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_62$1, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(p.value.statements, (s) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: s.id,
                          title: s.title || vue.unref(t)("ld_statement")
                        }, {
                          actions: vue.withCtx(() => [
                            vue.createElementVNode(
                              "span",
                              _hoisted_63$1,
                              vue.toDisplayString(s.number) + " · " + vue.toDisplayString(vue.unref(when)(s.createdAt, true)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["title"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !p.value.statements.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_none")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ])
                ])
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$v = { class: "ld-page" };
  const _hoisted_2$u = { class: "pg-line ld-toolbar ld-wrap" };
  const _hoisted_3$t = ["placeholder"];
  const _hoisted_4$t = { class: "pg-table-wrap pg-grow" };
  const _hoisted_5$t = { class: "pg-table ld-table" };
  const _hoisted_6$s = ["data-report", "onClick"];
  const _hoisted_7$s = { class: "pg-num" };
  const _hoisted_8$r = { class: "pg-muted" };
  const _hoisted_9$r = { class: "pg-num" };
  const _hoisted_10$r = { key: 0 };
  const _hoisted_11$r = {
    colspan: "7",
    class: "pg-empty"
  };
  const _hoisted_12$m = {
    key: 0,
    class: "pg-line"
  };
  const _sfc_main$v = {
    __name: "Reports",
    setup(__props) {
      const kind = vue.ref("all");
      const status = vue.ref("all");
      const whose = vue.ref("all");
      const shelf = vue.ref("book");
      const q = vue.ref("");
      const kinds = ["all", "occurrence", "arrest", "fine", "warning"].map((k) => ({ value: k, label: t("ld_kind_" + k) }));
      const states = ["all", "draft", "filed", "processed"].map((k) => ({ value: k, label: t("ld_st_" + k) }));
      const whoses = [{ value: "all", label: t("ld_everyone") }, { value: "mine", label: t("ld_mine") }];
      const shelves = [{ value: "book", label: t("ld_in_book") }, { value: "archived", label: t("ld_archived") }];
      const list = usePaged("report.list", () => ({
        kind: kind.value === "all" ? null : kind.value,
        status: status.value === "all" ? null : status.value,
        mine: whose.value === "mine",
        archived: shelf.value === "archived",
        q: q.value
      }), ["report"]);
      vue.onMounted(() => list.load(true));
      vue.watch([kind, status, whose, shelf], () => list.load(true));
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$v, [
          vue.createElementVNode("div", _hoisted_2$u, [
            vue.unref(can)("records_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              "data-act": "rp-new",
              onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("report", { kind: "occurrence" }))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_new_report")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: kind.value,
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => kind.value = $event),
              options: vue.unref(kinds),
              "data-field": "rp-kind"
            }, null, 8, ["modelValue", "options"]),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: status.value,
              "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => status.value = $event),
              options: vue.unref(states),
              "data-field": "rp-status"
            }, null, 8, ["modelValue", "options"]),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: whose.value,
              "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => whose.value = $event),
              options: whoses,
              "data-field": "rp-whose"
            }, null, 8, ["modelValue"]),
            vue.unref(can)("records_delete") ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
              key: 1,
              modelValue: shelf.value,
              "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => shelf.value = $event),
              options: shelves,
              "data-field": "rp-shelf"
            }, null, 8, ["modelValue"])) : vue.createCommentVNode("v-if", true),
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_report_q_ph"),
              "data-field": "rp-q",
              onKeydown: _cache[6] || (_cache[6] = vue.withKeys(($event) => vue.unref(list).load(true), ["enter"]))
            }, null, 40, _hoisted_3$t), [
              [vue.vModelText, q.value]
            ])
          ]),
          vue.createElementVNode("div", _hoisted_4$t, [
            vue.createElementVNode("table", _hoisted_5$t, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_number")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_kind")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_title")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_people")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_by")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_date")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_status")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(list).rows.value, (r) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: r.id,
                      class: "ld-click",
                      "data-report": r.id,
                      onClick: ($event) => vue.unref(go)("report", { id: r.id })
                    }, [
                      vue.createElementVNode(
                        "td",
                        _hoisted_7$s,
                        vue.toDisplayString(r.number),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(vue.unref(t)("ld_kind_" + r.kind)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(r.title),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        _hoisted_8$r,
                        vue.toDisplayString((r.names || []).join(", ")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(r.author.name),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        _hoisted_9$r,
                        vue.toDisplayString(vue.unref(when)(r.createdAt)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createVNode(_component_PgPill, {
                          variant: vue.unref(tone)(r.status)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_st_" + r.status)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"])
                      ])
                    ], 8, _hoisted_6$s);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_10$r, [
                  vue.createElementVNode(
                    "td",
                    _hoisted_11$r,
                    vue.toDisplayString(vue.unref(t)("ld_none")),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_12$m, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "rp-more",
              onClick: _cache[7] || (_cache[7] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$u = { class: "ld-counts" };
  const _hoisted_2$t = {
    key: 0,
    class: "ld-count-find"
  };
  const _hoisted_3$s = { class: "ld-count-filter" };
  const _hoisted_4$s = ["placeholder"];
  const _hoisted_5$s = {
    key: 0,
    class: "ld-count-list pg-panel"
  };
  const _hoisted_6$r = ["data-statute", "onClick"];
  const _hoisted_7$r = { class: "pg-num ld-code" };
  const _hoisted_8$q = ["title"];
  const _hoisted_9$q = { class: "pg-muted ld-small" };
  const _hoisted_10$q = { class: "ld-cat-tag" };
  const _hoisted_11$q = { class: "pg-num" };
  const _hoisted_12$l = { class: "pg-num" };
  const _hoisted_13$l = {
    key: 1,
    class: "pg-table ld-table"
  };
  const _hoisted_14$j = ["data-count"];
  const _hoisted_15$i = { class: "pg-num ld-code" };
  const _hoisted_16$i = ["title"];
  const _hoisted_17$i = { class: "ld-cat-tag" };
  const _hoisted_18$i = { class: "ld-nowrap" };
  const _hoisted_19$i = ["onClick"];
  const _hoisted_20$i = { class: "pg-num" };
  const _hoisted_21$i = ["onClick"];
  const _hoisted_22$f = ["value", "min", "max", "disabled", "data-field", "onChange"];
  const _hoisted_23$f = { class: "pg-muted ld-small pg-num" };
  const _hoisted_24$f = ["value", "min", "max", "disabled", "data-field", "onChange"];
  const _hoisted_25$f = { class: "pg-muted ld-small pg-num" };
  const _hoisted_26$e = { class: "ld-r" };
  const _hoisted_27$e = ["aria-label", "onClick"];
  const _hoisted_28$e = { colspan: 5 };
  const _hoisted_29$d = { class: "pg-line" };
  const _hoisted_30$c = { class: "pg-label" };
  const _hoisted_31$c = { key: 1 };
  const _hoisted_32$c = {
    key: 2,
    class: "pg-muted ld-small pg-num"
  };
  const _sfc_main$u = {
    __name: "CountPicker",
    props: {
      modelValue: { type: Array, required: true },
      ranges: { type: Boolean, default: false },
      disabled: { type: Boolean, default: false }
    },
    emits: ["update:modelValue"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const q = vue.ref("");
      const cat = vue.ref("all");
      const book = vue.computed(() => (S.hello && S.hello.statutes || []).filter((s) => s.active && chargeable(s.class)));
      const byCode2 = vue.computed(() => Object.fromEntries((S.hello && S.hello.statutes || []).map((s) => [s.code, s])));
      const catOpts = vue.computed(() => {
        const used = new Set(book.value.map((s) => s.class));
        return [{ value: "all", label: t("ld_all_categories") }].concat(cats().filter((c) => c.chargeable !== false && used.has(c.id)).map((c) => ({ value: c.id, label: c.label })));
      });
      const found = vue.computed(() => {
        const w = q.value.trim().toLowerCase();
        if (!w && cat.value === "all") return [];
        const list = book.value.filter((s) => (cat.value === "all" || s.class === cat.value) && (!w || s.code.toLowerCase().startsWith(w) || s.title.toLowerCase().includes(w)));
        return sortStatutes(list, "category").slice(0, w && cat.value === "all" ? 12 : 80);
      });
      const modOpts = vue.computed(() => [{ value: "", label: t("ld_modifier_none") }].concat(mods().map((m) => ({ value: m.id, label: m.label }))));
      function set(list) {
        emit("update:modelValue", list);
      }
      function add(s) {
        const list = props.modelValue.slice();
        const have = list.find((c) => c.code === s.code && !c.mod);
        if (have) have.n = Math.min(20, (have.n || 1) + 1);
        else list.push({ code: s.code, n: 1, days: s.daysMin, fine: s.fineMin, mod: "" });
        q.value = "";
        set(list);
      }
      function remove(i) {
        const list = props.modelValue.slice();
        list.splice(i, 1);
        set(list);
      }
      function bump(i, d) {
        const list = props.modelValue.slice();
        list[i] = Object.assign({}, list[i], { n: Math.max(1, Math.min(20, (list[i].n || 1) + d)) });
        set(list);
      }
      function field(i, key, v) {
        const list = props.modelValue.slice();
        list[i] = Object.assign({}, list[i], { [key]: v === "" ? null : Number(v) });
        set(list);
      }
      function setMod(i, v) {
        const list = props.modelValue.slice();
        list[i] = Object.assign({}, list[i], { mod: v || "" });
        set(list);
      }
      const st = (c) => byCode2.value[c.code] || c;
      const modId = (c) => c.mod && typeof c.mod === "object" ? c.mod.id : c.mod || "";
      const hasModRow = (c) => props.ranges && (!!modShown(c) || !props.disabled && modOpts.value.length > 1);
      const modShown = (c) => c.mod && typeof c.mod === "object" ? c.mod : mods().find((m) => m.id === c.mod) || null;
      return (_ctx, _cache) => {
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$u, [
          !__props.disabled ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_2$t, [
            vue.createElementVNode("div", _hoisted_3$s, [
              vue.withDirectives(vue.createElementVNode("input", {
                "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => q.value = $event),
                class: "pg-input",
                type: "text",
                placeholder: vue.unref(t)("ld_count_ph"),
                "data-field": "count-q"
              }, null, 8, _hoisted_4$s), [
                [vue.vModelText, q.value]
              ]),
              vue.createVNode(_component_PgSwitcher, {
                modelValue: cat.value,
                "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => cat.value = $event),
                options: catOpts.value,
                "data-field": "count-cat"
              }, null, 8, ["modelValue", "options"])
            ]),
            found.value.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_5$s, [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(found.value, (s) => {
                  return vue.openBlock(), vue.createElementBlock("button", {
                    key: s.code,
                    type: "button",
                    class: vue.normalizeClass(["ld-count-opt", vue.unref(catTone)(s.class)]),
                    "data-statute": s.code,
                    onClick: ($event) => add(s)
                  }, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_7$r,
                      vue.toDisplayString(s.code),
                      1
                      /* TEXT */
                    ),
                    vue.createTextVNode(
                      " " + vue.toDisplayString(s.title) + " ",
                      1
                      /* TEXT */
                    ),
                    s.decision ? (vue.openBlock(), vue.createElementBlock("span", {
                      key: 0,
                      class: "ld-cd",
                      title: vue.unref(t)("ld_decision_tip")
                    }, vue.toDisplayString(vue.unref(t)("ld_decision_short")), 9, _hoisted_8$q)) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("span", _hoisted_9$q, [
                      _cache[4] || (_cache[4] = vue.createTextVNode("· ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_10$q,
                        vue.toDisplayString(vue.unref(catLabel)(s.class)),
                        1
                        /* TEXT */
                      ),
                      s.daysMax || s.fineMax ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          _cache[2] || (_cache[2] = vue.createTextVNode(" · ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_11$q,
                            vue.toDisplayString(vue.unref(t)("ld_days_range", s.daysMin, s.daysMax)),
                            1
                            /* TEXT */
                          ),
                          _cache[3] || (_cache[3] = vue.createTextVNode(" · ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_12$l,
                            vue.toDisplayString(vue.unref(money)(s.fineMin)) + "–" + vue.toDisplayString(vue.unref(money)(s.fineMax)),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true)
                    ])
                  ], 10, _hoisted_6$r);
                }),
                128
                /* KEYED_FRAGMENT */
              ))
            ])) : vue.createCommentVNode("v-if", true)
          ])) : vue.createCommentVNode("v-if", true),
          __props.modelValue.length ? (vue.openBlock(), vue.createElementBlock("table", _hoisted_13$l, [
            vue.createElementVNode("thead", null, [
              vue.createElementVNode("tr", null, [
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_col_count")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_col_times")),
                  1
                  /* TEXT */
                ),
                __props.ranges ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_col_days_each")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_col_fine_each")),
                      1
                      /* TEXT */
                    )
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true),
                _cache[5] || (_cache[5] = vue.createElementVNode(
                  "th",
                  null,
                  null,
                  -1
                  /* HOISTED */
                ))
              ])
            ]),
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(__props.modelValue, (c, i) => {
                return vue.openBlock(), vue.createElementBlock("tbody", {
                  key: i + ":" + c.code
                }, [
                  vue.createElementVNode("tr", {
                    class: vue.normalizeClass([vue.unref(catTone)(st(c).class), "ld-cat-row", { "has-mod": hasModRow(c) }]),
                    "data-count": c.code
                  }, [
                    vue.createElementVNode("td", null, [
                      vue.createElementVNode(
                        "span",
                        _hoisted_15$i,
                        vue.toDisplayString(c.code),
                        1
                        /* TEXT */
                      ),
                      vue.createTextVNode(
                        " " + vue.toDisplayString(st(c).title) + " ",
                        1
                        /* TEXT */
                      ),
                      c.decision || st(c).decision ? (vue.openBlock(), vue.createElementBlock("span", {
                        key: 0,
                        class: "ld-cd",
                        title: vue.unref(t)("ld_decision_tip")
                      }, vue.toDisplayString(vue.unref(t)("ld_decision_short")), 9, _hoisted_16$i)) : vue.createCommentVNode("v-if", true),
                      vue.createElementVNode("div", null, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_17$i,
                          vue.toDisplayString(vue.unref(catLabel)(st(c).class)),
                          1
                          /* TEXT */
                        )
                      ])
                    ]),
                    vue.createElementVNode("td", _hoisted_18$i, [
                      !__props.disabled ? (vue.openBlock(), vue.createElementBlock("button", {
                        key: 0,
                        type: "button",
                        class: "ld-step",
                        onClick: ($event) => bump(i, -1)
                      }, "−", 8, _hoisted_19$i)) : vue.createCommentVNode("v-if", true),
                      vue.createElementVNode(
                        "span",
                        _hoisted_20$i,
                        "× " + vue.toDisplayString(c.n || 1),
                        1
                        /* TEXT */
                      ),
                      !__props.disabled ? (vue.openBlock(), vue.createElementBlock("button", {
                        key: 1,
                        type: "button",
                        class: "ld-step",
                        onClick: ($event) => bump(i, 1)
                      }, "+", 8, _hoisted_21$i)) : vue.createCommentVNode("v-if", true)
                    ]),
                    __props.ranges ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createElementVNode("td", null, [
                          vue.createElementVNode("input", {
                            class: "pg-input ld-narrow",
                            type: "number",
                            value: c.days,
                            min: st(c).daysMin,
                            max: st(c).daysMax,
                            disabled: __props.disabled,
                            "data-field": "count-days-" + c.code,
                            onChange: ($event) => field(i, "days", $event.target.value)
                          }, null, 40, _hoisted_22$f),
                          vue.createElementVNode(
                            "span",
                            _hoisted_23$f,
                            vue.toDisplayString(st(c).daysMin) + "–" + vue.toDisplayString(st(c).daysMax),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("td", null, [
                          vue.createElementVNode("input", {
                            class: "pg-input ld-narrow",
                            type: "number",
                            value: c.fine,
                            min: st(c).fineMin,
                            max: st(c).fineMax,
                            disabled: __props.disabled,
                            "data-field": "count-fine-" + c.code,
                            onChange: ($event) => field(i, "fine", $event.target.value)
                          }, null, 40, _hoisted_24$f),
                          vue.createElementVNode(
                            "span",
                            _hoisted_25$f,
                            vue.toDisplayString(st(c).fineMin) + "–" + vue.toDisplayString(st(c).fineMax),
                            1
                            /* TEXT */
                          )
                        ])
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("td", _hoisted_26$e, [
                      !__props.disabled ? (vue.openBlock(), vue.createElementBlock("button", {
                        key: 0,
                        type: "button",
                        class: "pg-close",
                        "aria-label": vue.unref(t)("ld_remove"),
                        onClick: ($event) => remove(i)
                      }, "×", 8, _hoisted_27$e)) : vue.createCommentVNode("v-if", true)
                    ])
                  ], 10, _hoisted_14$j),
                  vue.createCommentVNode(" the count's modifier (attempt, aiding ...), on its own line under it "),
                  hasModRow(c) ? (vue.openBlock(), vue.createElementBlock(
                    "tr",
                    {
                      key: 0,
                      class: vue.normalizeClass([vue.unref(catTone)(st(c).class), "ld-cat-row", "ld-mod-row"])
                    },
                    [
                      vue.createElementVNode("td", _hoisted_28$e, [
                        vue.createElementVNode("div", _hoisted_29$d, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_30$c,
                            vue.toDisplayString(vue.unref(t)("ld_modifier")),
                            1
                            /* TEXT */
                          ),
                          !__props.disabled && modOpts.value.length > 1 ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                            key: 0,
                            "model-value": modId(c),
                            options: modOpts.value,
                            "data-field": "count-mod-" + c.code,
                            "onUpdate:modelValue": ($event) => setMod(i, $event)
                          }, null, 8, ["model-value", "options", "data-field", "onUpdate:modelValue"])) : (vue.openBlock(), vue.createElementBlock(
                            "b",
                            _hoisted_31$c,
                            vue.toDisplayString(modShown(c).label),
                            1
                            /* TEXT */
                          )),
                          modShown(c) ? (vue.openBlock(), vue.createElementBlock(
                            "span",
                            _hoisted_32$c,
                            vue.toDisplayString(vue.unref(modDesc)(modShown(c))),
                            1
                            /* TEXT */
                          )) : vue.createCommentVNode("v-if", true)
                        ])
                      ])
                    ],
                    2
                    /* CLASS */
                  )) : vue.createCommentVNode("v-if", true)
                ]);
              }),
              128
              /* KEYED_FRAGMENT */
            ))
          ])) : (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 2 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_no_counts")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          }))
        ]);
      };
    }
  };
  const _hoisted_1$t = { class: "pg-line ld-wrap" };
  const _hoisted_2$s = ["placeholder", "data-field"];
  const _sfc_main$t = {
    __name: "WriteName",
    props: { field: { type: String, required: true }, start: { type: String, default: "" } },
    emits: ["name"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const text = vue.ref(props.start);
      vue.watch(() => props.start, (v) => {
        if (v) text.value = v;
      });
      function use() {
        const n = text.value.trim();
        if (!n) return;
        text.value = "";
        emit("name", n);
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$t, [
          vue.withDirectives(vue.createElementVNode("input", {
            "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => text.value = $event),
            class: "pg-input pg-grow",
            type: "text",
            maxlength: "128",
            placeholder: vue.unref(t)("ld_write_name_ph"),
            "data-field": __props.field,
            onKeydown: vue.withKeys(use, ["enter"])
          }, null, 40, _hoisted_2$s), [
            [vue.vModelText, text.value]
          ]),
          vue.createVNode(_component_PgButton, {
            "data-act": __props.field + "-use",
            onClick: use
          }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_write_name_add")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          }, 8, ["data-act"]),
          vue.createVNode(_component_PgButton, {
            variant: "quiet",
            "data-act": __props.field + "-unknown",
            onClick: _cache[1] || (_cache[1] = ($event) => emit("name", vue.unref(t)("ld_unknown_suspect")))
          }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_unknown_suspect")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          }, 8, ["data-act"])
        ]);
      };
    }
  };
  const _hoisted_1$s = { class: "ld-page" };
  const _hoisted_2$r = { class: "ld-report-head" };
  const _hoisted_3$r = { class: "ld-name" };
  const _hoisted_4$r = {
    key: 0,
    class: "pg-num"
  };
  const _hoisted_5$r = {
    key: 2,
    class: "pg-muted ld-small"
  };
  const _hoisted_6$q = { class: "ld-cols ld-cols-wide" };
  const _hoisted_7$q = { class: "ld-col" };
  const _hoisted_8$p = { class: "ld-sheet pg-stack" };
  const _hoisted_9$p = { class: "ld-two" };
  const _hoisted_10$p = { class: "pg-line" };
  const _hoisted_11$p = { class: "pg-label" };
  const _hoisted_12$k = { key: 1 };
  const _hoisted_13$k = { class: "pg-field" };
  const _hoisted_14$i = { class: "pg-label" };
  const _hoisted_15$h = ["disabled", "placeholder"];
  const _hoisted_16$h = { class: "ld-col" };
  const _hoisted_17$h = { class: "pg-line" };
  const _hoisted_18$h = { class: "pg-label pg-grow" };
  const _hoisted_19$h = {
    key: 0,
    class: "ld-sheet pg-stack",
    "data-picker": ""
  };
  const _hoisted_20$h = {
    key: 0,
    class: "pg-label"
  };
  const _hoisted_21$h = { class: "pg-line" };
  const _hoisted_22$e = ["placeholder"];
  const _hoisted_23$e = ["data-on-report"];
  const _hoisted_24$e = { class: "ld-note-head" };
  const _hoisted_25$e = ["onClick"];
  const _hoisted_26$d = ["aria-label", "onClick"];
  const _hoisted_27$d = { class: "pg-line ld-wrap" };
  const _hoisted_28$d = { class: "pg-label" };
  const _hoisted_29$c = { key: 1 };
  const _hoisted_30$b = { class: "pg-label" };
  const _hoisted_31$b = {
    key: 3,
    class: "pg-num"
  };
  const _hoisted_32$b = {
    key: 0,
    class: "ld-sentence",
    "data-preview": ""
  };
  const _hoisted_33$b = { class: "pg-label" };
  const _hoisted_34$b = { class: "pg-num" };
  const _hoisted_35$a = { class: "pg-muted pg-num" };
  const _hoisted_36$8 = { class: "pg-num" };
  const _hoisted_37$7 = { class: "pg-muted ld-small" };
  const _hoisted_38$7 = {
    key: 1,
    class: "ld-line ld-warn",
    "data-decision": ""
  };
  const _hoisted_39$7 = { class: "ld-cd" };
  const _hoisted_40$6 = {
    key: 2,
    class: "ld-line ld-warn"
  };
  const _hoisted_41$5 = {
    key: 3,
    class: "ld-book"
  };
  const _hoisted_42$5 = { class: "pg-label" };
  const _hoisted_43$5 = {
    key: 1,
    class: "pg-muted ld-small"
  };
  const _hoisted_44$4 = {
    key: 0,
    class: "pg-muted ld-small pg-num"
  };
  const _hoisted_45$4 = {
    key: 2,
    class: "ld-sheet pg-stack"
  };
  const _hoisted_46$4 = { class: "pg-label" };
  const _hoisted_47$4 = { class: "ld-line" };
  const _hoisted_48$4 = { class: "pg-line" };
  const _sfc_main$s = {
    __name: "ReportEdit",
    props: { arg: { type: Object, default: () => ({}) } },
    setup(__props) {
      const props = __props;
      const rep = vue.ref(null);
      const f = vue.reactive({ id: null, kind: "occurrence", title: "", location: "", narrative: "", caseId: null, incidentId: null, people: [] });
      const busy = vue.ref(false);
      const previews = vue.reactive({});
      const pick = vue.reactive({ q: "", rows: [], open: false, written: "", change: null });
      const disp = vue.reactive({});
      const jailAt = vue.ref("");
      const typed = vue.ref("");
      const editable = vue.computed(() => !rep.value || rep.value.status === "draft" && !rep.value.archived && (rep.value.author.charId === S.hello.me.charId || can("records_edit_any")));
      const kinds = ["occurrence", "arrest", "fine", "warning"].map((k) => ({ value: k, label: t("ld_kind_" + k) }));
      const roles = ["suspect", "victim", "witness", "other"].map((k) => ({ value: k, label: t("ld_role_" + k) }));
      const pleas = ["none", "guilty", "not_guilty", "no_contest"].map((k) => ({ value: k, label: t("ld_plea_" + k) }));
      const reductions = vue.computed(() => {
        const max = S.hello.sentencing && S.hello.sentencing.maxReduction || 0;
        const out = [];
        for (let v = 0; v <= max; v += 5) out.push({ value: v, label: v + "%" });
        return out;
      });
      const dispositions = vue.computed(() => [
        can("jail") && "jail",
        can("jail") && can("fine") && "jail_fine",
        can("fine") && "fine",
        can("jail") && "hold",
        "warning",
        can("warrant_request") && "warrant"
      ].filter(Boolean).map((k) => ({ value: k, label: t("ld_disp_" + k) })));
      function fill(r) {
        rep.value = r;
        if (!jailAt.value && r.jail) jailAt.value = r.jail;
        Object.assign(f, { id: r.id, kind: r.kind, title: r.title, location: r.location, narrative: r.narrative, caseId: r.caseId || null, incidentId: r.incidentId || null });
        f.people = r.people.map((p) => ({
          id: p.id,
          charId: p.charId || null,
          name: p.name,
          role: p.role,
          plea: p.plea,
          reduction: p.reduction,
          counts: p.counts.map((c) => ({
            code: c.code,
            n: c.n,
            days: c.days,
            fine: c.fine,
            title: c.title,
            daysMin: c.daysMin,
            daysMax: c.daysMax,
            fineMin: c.fineMin,
            fineMax: c.fineMax,
            class: c.class,
            decision: c.decision,
            mod: c.mod || ""
          })),
          processedAt: p.processedAt,
          disposition: p.disposition
        }));
        f.people.forEach((p) => {
          if (!disp[p.id]) disp[p.id] = dispositions.value.length ? dispositions.value[0].value : "warning";
        });
      }
      function closePick() {
        Object.assign(pick, { open: false, q: "", rows: [], written: "", change: null });
      }
      function openPick(i) {
        const same = pick.open && pick.change === i;
        closePick();
        if (!same) {
          pick.open = true;
          pick.change = i;
        }
      }
      async function addPerson(charId, name) {
        if (f.people.some((p, i) => p.charId && p.charId === charId && i !== pick.change)) {
          toast(t("ld_err_on_report"));
          return;
        }
        if (pick.change === null) f.people.push({ charId, name, role: "suspect", plea: "none", reduction: 0, counts: [] });
        else if (editable.value) Object.assign(f.people[pick.change], { charId, name });
        else {
          const v = await act("report.name", { id: rep.value.id, personId: f.people[pick.change].id, charId, name }, t("ld_name_changed"));
          if (!v) return;
          fill(v);
          sndPen();
        }
        closePick();
      }
      const mayRename = (p) => editable.value || rep.value && rep.value.status === "filed" && !rep.value.archived && p.id && !p.processedAt && can("records_write") && (rep.value.author.charId === S.hello.me.charId || can("records_edit_any"));
      vue.onMounted(async () => {
        const a = props.arg || {};
        if (a.id) {
          const r = await ask("report.get", { id: a.id });
          if (r.ok) fill(r.value);
          else toast(r.message);
          return;
        }
        f.kind = a.kind || "occurrence";
        if (a.caseId) f.caseId = a.caseId;
        if (a.incident) {
          const i = a.incident;
          f.incidentId = i.id;
          f.title = i.label + (i.town ? " · " + i.town : "");
          f.location = i.town || "";
          f.narrative = i.description || "";
          if (i.unknownSuspect) await addPerson(null, t("ld_unknown_person"));
          else if (i.suspectCharId && i.suspect) await addPerson(i.suspectCharId, i.suspect);
          if (f.people.length) {
            if (i.statute) {
              const st = S.hello.statutes.find((s) => s.code === i.statute);
              if (st) f.people[0].counts.push({ code: st.code, n: 1, days: st.daysMin, fine: st.fineMin });
            }
          }
        }
        if (a.charId) {
          const r = await ask("person.get", { charId: a.charId });
          if (r.ok) await addPerson(r.value.charId, r.value.name);
        }
      });
      async function findPeople() {
        if (pick.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: pick.q });
        pick.rows = r.ok ? r.value.rows : [];
        if (r.ok && !pick.rows.length) {
          pick.written = pick.q.trim();
          toast(t("ld_no_such_name"));
        }
      }
      async function nearby() {
        const r = await ask("person.nearby", {});
        pick.rows = r.ok ? r.value : [];
        if (r.ok && !r.value.length) toast(t("ld_nobody_near"));
      }
      let timer = null;
      vue.watch(() => JSON.stringify(f.people.map((p) => [p.counts, p.plea, p.reduction, p.role, p.charId])), () => {
        clearTimeout(timer);
        timer = setTimeout(async () => {
          for (let i = 0; i < f.people.length; i++) {
            const p = f.people[i];
            if (p.role !== "suspect" || !p.counts.length) {
              previews[i] = null;
              continue;
            }
            const r = await ask("sentence.preview", { counts: p.counts.map(countOut), plea: p.plea, reduction: p.reduction, charId: p.charId });
            previews[i] = r.ok ? r.value : { error: r.message };
          }
        }, 250);
      }, { immediate: true });
      const countOut = (c) => ({ code: c.code, n: c.n, days: c.days, fine: c.fine, mod: c.mod && typeof c.mod === "object" ? c.mod.id : c.mod || "" });
      function payload() {
        return {
          id: f.id,
          kind: f.kind,
          title: f.title,
          location: f.location,
          narrative: f.narrative,
          caseId: f.caseId,
          incidentId: f.incidentId,
          people: f.people.map((p) => ({
            charId: p.charId,
            description: p.charId ? null : p.name,
            role: p.role,
            plea: p.plea,
            reduction: p.reduction,
            counts: p.counts.map(countOut)
          }))
        };
      }
      async function save() {
        if (!f.title.trim()) {
          toast(t("ld_err_title"));
          return;
        }
        busy.value = true;
        const v = await act("report.save", payload(), t("ld_saved"));
        busy.value = false;
        if (v) {
          fill(v);
          sndPen();
        }
      }
      async function file() {
        await save();
        if (!rep.value) return;
        const v = await act("report.file", { id: rep.value.id }, t("ld_filed"));
        if (v) {
          fill(v);
          sndStamp();
        }
      }
      async function book(p) {
        busy.value = true;
        const v = await act("report.process", {
          id: rep.value.id,
          personId: p.id,
          disposition: disp[p.id],
          jail: disp[p.id] === "jail" || disp[p.id] === "jail_fine" ? jailAt.value : ""
        });
        busy.value = false;
        if (!v) return;
        sndStamp();
        const s = v.sentence;
        let line = t("ld_booked", p.name);
        if (s.minutes) line += " " + (v.jailed ? t("ld_booked_jail", s.days, s.minutes) : t("ld_booked_notjailed"));
        if (s.fine) line += " " + (v.finePaid ? t("ld_booked_fine_paid", money(s.fine)) : t("ld_booked_fine_owed", money(s.fine)));
        toast(line, true);
        fill(v.report);
      }
      async function archive(restore) {
        const v = await act("report.archive", { id: rep.value.id, restore }, restore ? t("ld_restored") : t("ld_archived_done"));
        if (v) {
          const r = await ask("report.get", { id: rep.value.id });
          if (r.ok) fill(r.value);
        }
      }
      async function purge() {
        const v = await act("report.purge", { id: rep.value.id, typed: typed.value }, t("ld_purged"));
        if (v) back();
      }
      const sentenceFor = (p) => rep.value ? rep.value.sentences.find((s) => s.personId === p.id) : null;
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$s, [
          vue.createElementVNode("div", _hoisted_2$r, [
            vue.createElementVNode("h2", _hoisted_3$r, [
              rep.value ? (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_4$r,
                vue.toDisplayString(rep.value.number),
                1
                /* TEXT */
              )) : (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_new_report")),
                    1
                    /* TEXT */
                  )
                ],
                64
                /* STABLE_FRAGMENT */
              ))
            ]),
            rep.value ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
              key: 0,
              variant: vue.unref(tone)(rep.value.status)
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_st_" + rep.value.status)),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["variant"])) : vue.createCommentVNode("v-if", true),
            rep.value && rep.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgPill, { key: 1 }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_archived")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            rep.value ? (vue.openBlock(), vue.createElementBlock(
              "span",
              _hoisted_5$r,
              vue.toDisplayString(vue.unref(t)("ld_written_by", rep.value.author.name, vue.unref(when)(rep.value.createdAt))),
              1
              /* TEXT */
            )) : vue.createCommentVNode("v-if", true),
            _cache[12] || (_cache[12] = vue.createElementVNode(
              "span",
              { class: "pg-grow" },
              null,
              -1
              /* HOISTED */
            )),
            editable.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 3 },
              [
                vue.createVNode(_component_PgButton, {
                  busy: busy.value,
                  "data-act": "re-save",
                  onClick: save
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_save_draft")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["busy"]),
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  busy: busy.value,
                  "data-act": "re-file",
                  onClick: file
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_file")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["busy"])
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true),
            rep.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 4,
              variant: "quiet",
              "data-act": "re-print",
              onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("print", { type: "report", id: rep.value.id }))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_print")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            rep.value && vue.unref(can)("records_delete") ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 5 },
              [
                !rep.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "quiet",
                  "data-act": "re-archive",
                  onClick: _cache[1] || (_cache[1] = ($event) => archive(false))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_archive")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 1,
                  variant: "quiet",
                  "data-act": "re-restore",
                  onClick: _cache[2] || (_cache[2] = ($event) => archive(true))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_restore")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }))
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ]),
          vue.createElementVNode("div", _hoisted_6$q, [
            vue.createElementVNode("div", _hoisted_7$q, [
              vue.createElementVNode("div", _hoisted_8$p, [
                vue.createElementVNode("div", _hoisted_9$p, [
                  vue.createVNode(_component_PgInput, {
                    modelValue: f.title,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => f.title = $event),
                    label: vue.unref(t)("ld_col_title"),
                    disabled: !editable.value,
                    "data-field": "re-title"
                  }, null, 8, ["modelValue", "label", "disabled"]),
                  vue.createVNode(_component_PgInput, {
                    modelValue: f.location,
                    "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => f.location = $event),
                    label: vue.unref(t)("ld_location"),
                    disabled: !editable.value,
                    "data-field": "re-location"
                  }, null, 8, ["modelValue", "label", "disabled"])
                ]),
                vue.createElementVNode("div", _hoisted_10$p, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_11$p,
                    vue.toDisplayString(vue.unref(t)("ld_col_kind")),
                    1
                    /* TEXT */
                  ),
                  editable.value ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                    key: 0,
                    modelValue: f.kind,
                    "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => f.kind = $event),
                    options: vue.unref(kinds),
                    "data-field": "re-kind"
                  }, null, 8, ["modelValue", "options"])) : (vue.openBlock(), vue.createElementBlock(
                    "b",
                    _hoisted_12$k,
                    vue.toDisplayString(vue.unref(t)("ld_kind_" + f.kind)),
                    1
                    /* TEXT */
                  ))
                ]),
                vue.createElementVNode("label", _hoisted_13$k, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_14$i,
                    vue.toDisplayString(vue.unref(t)("ld_narrative")),
                    1
                    /* TEXT */
                  ),
                  vue.withDirectives(vue.createElementVNode("textarea", {
                    "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => f.narrative = $event),
                    class: "pg-input ld-text ld-ruled",
                    rows: "12",
                    disabled: !editable.value,
                    placeholder: vue.unref(t)("ld_narrative_ph"),
                    "data-field": "re-narrative"
                  }, null, 8, _hoisted_15$h), [
                    [vue.vModelText, f.narrative]
                  ])
                ])
              ])
            ]),
            vue.createElementVNode("div", _hoisted_16$h, [
              vue.createElementVNode("div", _hoisted_17$h, [
                vue.createElementVNode(
                  "h2",
                  _hoisted_18$h,
                  vue.toDisplayString(vue.unref(t)("ld_people_on")),
                  1
                  /* TEXT */
                ),
                editable.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "quiet",
                  "data-act": "re-add-person",
                  onClick: _cache[7] || (_cache[7] = ($event) => openPick(null))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_add_person")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ]),
              pick.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_19$h, [
                pick.change !== null && f.people[pick.change] ? (vue.openBlock(), vue.createElementBlock(
                  "span",
                  _hoisted_20$h,
                  vue.toDisplayString(vue.unref(t)("ld_name_for", f.people[pick.change].name)),
                  1
                  /* TEXT */
                )) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("div", _hoisted_21$h, [
                  vue.withDirectives(vue.createElementVNode("input", {
                    "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => pick.q = $event),
                    class: "pg-input pg-grow",
                    type: "text",
                    placeholder: vue.unref(t)("ld_search_ph"),
                    "data-field": "re-pick-q",
                    onKeydown: vue.withKeys(findPeople, ["enter"])
                  }, null, 40, _hoisted_22$e), [
                    [vue.vModelText, pick.q]
                  ]),
                  vue.createVNode(_component_PgButton, {
                    "data-act": "re-pick-find",
                    onClick: findPeople
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_find")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    "data-act": "re-pick-near",
                    onClick: nearby
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_who_near")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ]),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(pick.rows, (r) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: r.charId,
                      clickable: "",
                      title: r.name,
                      sub: r.dob || "",
                      "data-pick": r.charId,
                      onClick: ($event) => addPerson(r.charId, r.name)
                    }, null, 8, ["title", "sub", "data-pick", "onClick"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                vue.createVNode(_sfc_main$t, {
                  field: "re-write",
                  start: pick.written,
                  onName: _cache[9] || (_cache[9] = (n) => addPerson(null, n))
                }, null, 8, ["start"])
              ])) : vue.createCommentVNode("v-if", true),
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(f.people, (p, i) => {
                  return vue.openBlock(), vue.createElementBlock("div", {
                    key: (p.id || "") + p.name + i,
                    class: "ld-note pg-box",
                    "data-on-report": p.charId || p.name
                  }, [
                    vue.createElementVNode("div", _hoisted_24$e, [
                      vue.createElementVNode("b", {
                        class: "ld-click",
                        onClick: ($event) => p.charId && vue.unref(go)("person", p.charId)
                      }, vue.toDisplayString(p.name), 9, _hoisted_25$e),
                      mayRename(p) ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                        key: 0,
                        variant: "quiet",
                        "data-act": "re-name-" + i,
                        onClick: ($event) => openPick(i)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_change")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["data-act", "onClick"])) : vue.createCommentVNode("v-if", true),
                      _cache[13] || (_cache[13] = vue.createElementVNode(
                        "span",
                        { class: "pg-grow" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      editable.value ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                        key: 1,
                        modelValue: p.role,
                        "onUpdate:modelValue": ($event) => p.role = $event,
                        options: vue.unref(roles)
                      }, null, 8, ["modelValue", "onUpdate:modelValue", "options"])) : (vue.openBlock(), vue.createBlock(
                        _component_PgPill,
                        { key: 2 },
                        {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_role_" + p.role)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        },
                        1024
                        /* DYNAMIC_SLOTS */
                      )),
                      editable.value ? (vue.openBlock(), vue.createElementBlock("button", {
                        key: 3,
                        type: "button",
                        class: "pg-close",
                        "aria-label": vue.unref(t)("ld_remove"),
                        onClick: ($event) => {
                          closePick();
                          f.people.splice(i, 1);
                        }
                      }, "×", 8, _hoisted_26$d)) : vue.createCommentVNode("v-if", true)
                    ]),
                    p.role === "suspect" ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createVNode(_sfc_main$u, {
                          modelValue: p.counts,
                          "onUpdate:modelValue": ($event) => p.counts = $event,
                          ranges: "",
                          disabled: !editable.value
                        }, null, 8, ["modelValue", "onUpdate:modelValue", "disabled"]),
                        vue.createElementVNode("div", _hoisted_27$d, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_28$d,
                            vue.toDisplayString(vue.unref(t)("ld_plea")),
                            1
                            /* TEXT */
                          ),
                          editable.value ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                            key: 0,
                            modelValue: p.plea,
                            "onUpdate:modelValue": ($event) => p.plea = $event,
                            options: vue.unref(pleas)
                          }, null, 8, ["modelValue", "onUpdate:modelValue", "options"])) : (vue.openBlock(), vue.createElementBlock(
                            "b",
                            _hoisted_29$c,
                            vue.toDisplayString(vue.unref(t)("ld_plea_" + p.plea)),
                            1
                            /* TEXT */
                          )),
                          vue.createElementVNode(
                            "span",
                            _hoisted_30$b,
                            vue.toDisplayString(vue.unref(t)("ld_reduction")),
                            1
                            /* TEXT */
                          ),
                          editable.value && reductions.value.length > 1 ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                            key: 2,
                            modelValue: p.reduction,
                            "onUpdate:modelValue": ($event) => p.reduction = $event,
                            options: reductions.value
                          }, null, 8, ["modelValue", "onUpdate:modelValue", "options"])) : (vue.openBlock(), vue.createElementBlock(
                            "b",
                            _hoisted_31$b,
                            vue.toDisplayString(p.reduction) + "%",
                            1
                            /* TEXT */
                          ))
                        ]),
                        previews[i] && !previews[i].error ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_32$b, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_33$b,
                            vue.toDisplayString(vue.unref(t)("ld_sentence")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "b",
                            _hoisted_34$b,
                            vue.toDisplayString(vue.unref(t)("ld_days_n", previews[i].days)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "span",
                            _hoisted_35$a,
                            "(" + vue.toDisplayString(vue.unref(t)("ld_minutes_n", previews[i].minutes)) + ")",
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "b",
                            _hoisted_36$8,
                            vue.toDisplayString(vue.unref(money)(previews[i].fine)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("span", _hoisted_37$7, [
                            previews[i].pleaPct ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                vue.createTextVNode(
                                  "· " + vue.toDisplayString(vue.unref(t)("ld_off_plea", previews[i].pleaPct)),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : vue.createCommentVNode("v-if", true),
                            previews[i].repeatX > 1 ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 1 },
                              [
                                vue.createTextVNode(
                                  "· " + vue.toDisplayString(vue.unref(t)("ld_repeat", previews[i].repeatX)),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : vue.createCommentVNode("v-if", true),
                            vue.createTextVNode(
                              " · " + vue.toDisplayString(previews[i].noBail ? vue.unref(t)("ld_no_bail") : vue.unref(t)("ld_bond", vue.unref(money)(previews[i].bond))),
                              1
                              /* TEXT */
                            )
                          ]),
                          previews[i].capped ? (vue.openBlock(), vue.createBlock(
                            _component_PgPill,
                            {
                              key: 0,
                              variant: "warning"
                            },
                            {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(previews[i].capDays == null ? vue.unref(t)("ld_capped_fine", vue.unref(money)(previews[i].capFine)) : vue.unref(t)("ld_capped", previews[i].capDays, vue.unref(money)(previews[i].capFine))),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            },
                            1024
                            /* DYNAMIC_SLOTS */
                          )) : vue.createCommentVNode("v-if", true)
                        ])) : vue.createCommentVNode("v-if", true),
                        previews[i] && previews[i].decision ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_38$7, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_39$7,
                            vue.toDisplayString(vue.unref(t)("ld_decision_short")),
                            1
                            /* TEXT */
                          ),
                          vue.createTextVNode(
                            " " + vue.toDisplayString(vue.unref(t)("ld_decision_needed", previews[i].decisionCodes.join(", "))),
                            1
                            /* TEXT */
                          )
                        ])) : previews[i] && previews[i].error ? (vue.openBlock(), vue.createElementBlock(
                          "div",
                          _hoisted_40$6,
                          vue.toDisplayString(previews[i].error),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true),
                        vue.createCommentVNode(" booking, once filed "),
                        rep.value && rep.value.status !== "draft" && !rep.value.archived && p.id ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_41$5, [
                          !p.processedAt ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              vue.createElementVNode(
                                "span",
                                _hoisted_42$5,
                                vue.toDisplayString(vue.unref(t)("ld_book_as")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                modelValue: disp[p.id],
                                "onUpdate:modelValue": ($event) => disp[p.id] = $event,
                                options: dispositions.value,
                                "data-field": "re-disp-" + p.id
                              }, null, 8, ["modelValue", "onUpdate:modelValue", "options", "data-field"]),
                              rep.value.jails && (disp[p.id] === "jail" || disp[p.id] === "jail_fine") ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                                key: 0,
                                modelValue: jailAt.value,
                                "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => jailAt.value = $event),
                                options: rep.value.jails.map((j) => ({ value: j.id, label: j.label })),
                                "data-field": "re-jail-" + p.id
                              }, null, 8, ["modelValue", "options", "data-field"])) : vue.createCommentVNode("v-if", true),
                              vue.createVNode(_component_PgButton, {
                                variant: "primary",
                                busy: busy.value,
                                "data-act": "re-book-" + p.id,
                                onClick: ($event) => book(p)
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_book")),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["busy", "data-act", "onClick"]),
                              !p.charId && ["jail", "jail_fine", "fine"].includes(disp[p.id]) ? (vue.openBlock(), vue.createElementBlock(
                                "span",
                                _hoisted_43$5,
                                vue.toDisplayString(vue.unref(t)("ld_book_written")),
                                1
                                /* TEXT */
                              )) : vue.createCommentVNode("v-if", true)
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 1 },
                            [
                              vue.createVNode(
                                _component_PgPill,
                                { variant: "success" },
                                {
                                  default: vue.withCtx(() => [
                                    vue.createTextVNode(
                                      vue.toDisplayString(vue.unref(t)("ld_disp_" + p.disposition)),
                                      1
                                      /* TEXT */
                                    )
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                },
                                1024
                                /* DYNAMIC_SLOTS */
                              ),
                              sentenceFor(p) ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_44$4, [
                                sentenceFor(p).releaseAt ? (vue.openBlock(), vue.createElementBlock(
                                  vue.Fragment,
                                  { key: 0 },
                                  [
                                    vue.createTextVNode(
                                      vue.toDisplayString(vue.unref(t)("ld_release_at", vue.unref(when)(sentenceFor(p).releaseAt))),
                                      1
                                      /* TEXT */
                                    )
                                  ],
                                  64
                                  /* STABLE_FRAGMENT */
                                )) : vue.createCommentVNode("v-if", true),
                                sentenceFor(p).fine ? (vue.openBlock(), vue.createElementBlock(
                                  vue.Fragment,
                                  { key: 1 },
                                  [
                                    vue.createTextVNode(
                                      "· " + vue.toDisplayString(vue.unref(money)(sentenceFor(p).fine)),
                                      1
                                      /* TEXT */
                                    )
                                  ],
                                  64
                                  /* STABLE_FRAGMENT */
                                )) : vue.createCommentVNode("v-if", true)
                              ])) : vue.createCommentVNode("v-if", true)
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          ))
                        ])) : vue.createCommentVNode("v-if", true)
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ], 8, _hoisted_23$e);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              !f.people.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_nobody_on")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })) : vue.createCommentVNode("v-if", true),
              rep.value && rep.value.archived && vue.unref(S).hello.can.purge ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_45$4, [
                vue.createElementVNode(
                  "span",
                  _hoisted_46$4,
                  vue.toDisplayString(vue.unref(t)("ld_purge_title")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "span",
                  _hoisted_47$4,
                  vue.toDisplayString(vue.unref(t)("ld_purge_help", rep.value.number)),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode("div", _hoisted_48$4, [
                  vue.withDirectives(vue.createElementVNode(
                    "input",
                    {
                      "onUpdate:modelValue": _cache[11] || (_cache[11] = ($event) => typed.value = $event),
                      class: "pg-input pg-grow",
                      type: "text",
                      "data-field": "re-purge"
                    },
                    null,
                    512
                    /* NEED_PATCH */
                  ), [
                    [vue.vModelText, typed.value]
                  ]),
                  vue.createVNode(_component_PgButton, {
                    variant: "danger-fill",
                    "data-act": "re-purge",
                    onClick: purge
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_purge")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])
              ])) : vue.createCommentVNode("v-if", true)
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$r = { class: "ld-page" };
  const _hoisted_2$q = { class: "pg-line ld-toolbar" };
  const _hoisted_3$q = ["placeholder"];
  const _hoisted_4$q = { class: "pg-table-wrap pg-grow" };
  const _hoisted_5$q = { class: "pg-table ld-table" };
  const _hoisted_6$p = ["data-warrant", "onClick"];
  const _hoisted_7$p = { class: "pg-num" };
  const _hoisted_8$o = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_9$o = { class: "pg-num" };
  const _hoisted_10$o = { class: "pg-num" };
  const _hoisted_11$o = { key: 0 };
  const _hoisted_12$j = {
    colspan: "7",
    class: "pg-empty"
  };
  const _hoisted_13$j = {
    key: 0,
    class: "pg-line"
  };
  const _sfc_main$r = {
    __name: "Warrants",
    setup(__props) {
      const status = vue.ref("requested");
      const states = ["requested", "active", "served", "expired", "recalled", "denied"].map((k) => ({ value: k, label: t("ld_ws_" + k) }));
      const q = vue.ref("");
      const list = usePaged("warrant.list", () => ({ status: q.value.trim() ? null : status.value, q: q.value.trim() || null }), ["warrant"]);
      vue.onMounted(() => list.load(true));
      vue.watch(status, () => list.load(true));
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$r, [
          vue.createElementVNode("div", _hoisted_2$q, [
            vue.unref(can)("warrant_request") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              "data-act": "wr-new",
              onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("warrant", { request: true }))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_request_warrant")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: status.value,
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => status.value = $event),
              options: vue.unref(states),
              "data-field": "wr-status"
            }, null, 8, ["modelValue", "options"]),
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_find_words"),
              "data-field": "wr-q",
              onKeydown: _cache[3] || (_cache[3] = vue.withKeys(($event) => vue.unref(list).load(true), ["enter"]))
            }, null, 40, _hoisted_3$q), [
              [vue.vModelText, q.value]
            ])
          ]),
          vue.createElementVNode("div", _hoisted_4$q, [
            vue.createElementVNode("table", _hoisted_5$q, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_number")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_subject")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_counts")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_bounty")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_by")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_date")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_status")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(list).rows.value, (w) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: w.id,
                      class: "ld-click",
                      "data-warrant": w.id,
                      onClick: ($event) => vue.unref(go)("warrant", { id: w.id })
                    }, [
                      vue.createElementVNode(
                        "td",
                        _hoisted_7$p,
                        vue.toDisplayString(w.number),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(w.subject.name),
                          1
                          /* TEXT */
                        ),
                        w.others && w.others.length ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_8$o,
                          vue.toDisplayString(vue.unref(t)("ld_and_more", w.others.length)),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode("td", null, [
                        vue.createTextVNode(
                          vue.toDisplayString(w.counts.map((c) => c.code).join(", ")),
                          1
                          /* TEXT */
                        ),
                        w.deadOrAlive ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · " + vue.toDisplayString(vue.unref(t)("ld_dead_or_alive")),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode(
                        "td",
                        _hoisted_9$o,
                        vue.toDisplayString(w.bounty ? vue.unref(money)(w.bounty) : ""),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(w.requestedBy.name),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        _hoisted_10$o,
                        vue.toDisplayString(vue.unref(when)(w.createdAt, true)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createVNode(_component_PgPill, {
                          variant: vue.unref(tone)(w.status)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_ws_" + w.status)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"])
                      ])
                    ], 8, _hoisted_6$p);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_11$o, [
                  vue.createElementVNode(
                    "td",
                    _hoisted_12$j,
                    vue.toDisplayString(vue.unref(t)("ld_none")),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_13$j, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[4] || (_cache[4] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$q = { class: "ld-page" };
  const _hoisted_2$p = { class: "ld-name" };
  const _hoisted_3$p = { class: "ld-cols" };
  const _hoisted_4$p = { class: "ld-col ld-sheet pg-stack" };
  const _hoisted_5$p = { class: "pg-label" };
  const _hoisted_6$o = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_7$o = { class: "pg-line" };
  const _hoisted_8$n = ["placeholder"];
  const _hoisted_9$n = { class: "pg-line" };
  const _hoisted_10$n = { class: "pg-label" };
  const _hoisted_11$n = { class: "pg-grow" };
  const _hoisted_12$i = { class: "pg-line" };
  const _hoisted_13$i = ["placeholder"];
  const _hoisted_14$h = { class: "pg-field" };
  const _hoisted_15$g = { class: "pg-label" };
  const _hoisted_16$g = {
    key: 2,
    class: "pg-line ld-check"
  };
  const _hoisted_17$g = { class: "ld-col" };
  const _hoisted_18$g = { class: "pg-label" };
  const _hoisted_19$g = { class: "pg-line" };
  const _hoisted_20$g = { class: "pg-muted ld-small" };
  const _hoisted_21$g = { class: "ld-warrant-head" };
  const _hoisted_22$d = { class: "pg-label" };
  const _hoisted_23$d = { class: "pg-num" };
  const _hoisted_24$d = {
    key: 0,
    class: "ld-line"
  };
  const _hoisted_25$d = ["onClick"];
  const _hoisted_26$c = { class: "ld-list" };
  const _hoisted_27$c = { class: "pg-num ld-code" };
  const _hoisted_28$c = { class: "pg-num" };
  const _hoisted_29$b = {
    key: 1,
    class: "ld-prose"
  };
  const _hoisted_30$a = { class: "ld-line" };
  const _hoisted_31$a = { class: "pg-num" };
  const _hoisted_32$a = {
    key: 2,
    class: "ld-line"
  };
  const _hoisted_33$a = {
    key: 3,
    class: "ld-line"
  };
  const _hoisted_34$a = { class: "pg-line ld-toolbar ld-wrap" };
  const _hoisted_35$9 = ["placeholder"];
  const _hoisted_36$7 = {
    key: 2,
    class: "pg-muted ld-small"
  };
  const _sfc_main$q = {
    __name: "WarrantPage",
    props: { arg: { type: Object, default: () => ({}) } },
    setup(__props) {
      const props = __props;
      const w = vue.ref(null);
      const f = vue.reactive({ charId: null, name: "", description: "", counts: [], deadOrAlive: false, caseId: null, others: [] });
      const pick2 = vue.reactive({ q: "", rows: [] });
      const pick = vue.reactive({ q: "", rows: [] });
      const note = vue.ref("");
      const busy = vue.ref(false);
      async function load(id) {
        const r = await ask("warrant.get", { id });
        if (r.ok) w.value = r.value;
        else toast(r.message);
      }
      vue.onMounted(async () => {
        if (props.arg.id) return load(props.arg.id);
        f.caseId = props.arg.caseId || null;
        if (props.arg.charId) {
          const r = await ask("person.get", { charId: props.arg.charId });
          if (r.ok) {
            f.charId = r.value.charId;
            f.name = r.value.name;
          }
        }
      });
      vue.watch(() => S.push.n, () => {
        if (w.value && S.push.topic === "warrant") load(w.value.id);
      });
      async function find() {
        if (pick.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: pick.q });
        pick.rows = r.ok ? r.value.rows : [];
      }
      async function find2() {
        if (pick2.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: pick2.q });
        pick2.rows = r.ok ? r.value.rows : [];
      }
      function addOther(p) {
        if (f.others.length >= 8) return;
        if (p.charId && (p.charId === f.charId || f.others.some((x) => x.charId === p.charId))) return;
        f.others.push({ charId: p.charId || null, name: p.name });
        pick2.rows = [];
        pick2.q = "";
      }
      async function request() {
        if (!f.charId && !f.name.trim()) {
          toast(t("ld_err_person"));
          return;
        }
        busy.value = true;
        const v = await act("warrant.request", {
          charId: f.charId,
          name: f.charId ? null : f.name,
          description: f.description,
          counts: f.counts.map((c) => ({ code: c.code, n: c.n })),
          deadOrAlive: f.deadOrAlive,
          caseId: f.caseId,
          subjects: f.others.map((x) => ({ charId: x.charId, name: x.charId ? null : x.name }))
        }, t("ld_warrant_requested"));
        busy.value = false;
        if (v) {
          sndPen();
          w.value = v;
        }
      }
      async function step(action, okText) {
        busy.value = true;
        const v = await act(action, { id: w.value.id, note: note.value, reason: note.value }, okText);
        busy.value = false;
        if (v) {
          w.value = v;
          note.value = "";
          if (action === "warrant.sign") sndStamp();
        }
      }
      async function archive(restore) {
        const v = await act("warrant.archive", { id: w.value.id, restore }, restore ? t("ld_restored") : t("ld_archived_done"));
        if (v) load(w.value.id);
      }
      const mine = vue.computed(() => w.value && w.value.requestedBy.charId === S.hello.me.charId);
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$q, [
          vue.createCommentVNode(" the request form "),
          !w.value ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 0 },
            [
              vue.createElementVNode(
                "h2",
                _hoisted_2$p,
                vue.toDisplayString(vue.unref(t)("ld_request_warrant")),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_3$p, [
                vue.createElementVNode("div", _hoisted_4$p, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_5$p,
                    vue.toDisplayString(vue.unref(t)("ld_col_subject")),
                    1
                    /* TEXT */
                  ),
                  f.charId ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_6$o, [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(f.name),
                      1
                      /* TEXT */
                    ),
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      onClick: _cache[0] || (_cache[0] = ($event) => {
                        f.charId = null;
                        f.name = "";
                      })
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_change")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ])) : (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 1 },
                    [
                      vue.createElementVNode("div", _hoisted_7$o, [
                        vue.withDirectives(vue.createElementVNode("input", {
                          "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => pick.q = $event),
                          class: "pg-input pg-grow",
                          type: "text",
                          placeholder: vue.unref(t)("ld_search_ph"),
                          "data-field": "wp-q",
                          onKeydown: vue.withKeys(find, ["enter"])
                        }, null, 40, _hoisted_8$n), [
                          [vue.vModelText, pick.q]
                        ]),
                        vue.createVNode(_component_PgButton, { onClick: find }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_find")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })
                      ]),
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(pick.rows, (r) => {
                          return vue.openBlock(), vue.createBlock(_component_PgRow, {
                            key: r.charId,
                            clickable: "",
                            title: r.name,
                            "data-pick": r.charId,
                            onClick: ($event) => {
                              f.charId = r.charId;
                              f.name = r.name;
                              pick.rows = [];
                            }
                          }, null, 8, ["title", "data-pick", "onClick"]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      vue.createVNode(_component_PgInput, {
                        modelValue: f.name,
                        "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => f.name = $event),
                        label: vue.unref(t)("ld_write_name_ph"),
                        "data-field": "wp-name"
                      }, null, 8, ["modelValue", "label"]),
                      vue.createElementVNode("div", _hoisted_9$n, [
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          "data-act": "wp-unknown",
                          onClick: _cache[3] || (_cache[3] = ($event) => f.name = vue.unref(t)("ld_unknown_suspect"))
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_unknown_suspect")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )),
                  vue.createElementVNode(
                    "span",
                    _hoisted_10$n,
                    vue.toDisplayString(vue.unref(t)("ld_also_named")),
                    1
                    /* TEXT */
                  ),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(f.others, (x, i) => {
                      return vue.openBlock(), vue.createElementBlock("div", {
                        key: i,
                        class: "pg-line"
                      }, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_11$n,
                          vue.toDisplayString(x.name),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          onClick: ($event) => f.others.splice(i, 1)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_remove")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])
                      ]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  vue.createElementVNode("div", _hoisted_12$i, [
                    vue.withDirectives(vue.createElementVNode("input", {
                      "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => pick2.q = $event),
                      class: "pg-input pg-grow",
                      type: "text",
                      placeholder: vue.unref(t)("ld_search_ph"),
                      "data-field": "wp-q2",
                      onKeydown: vue.withKeys(find2, ["enter"])
                    }, null, 40, _hoisted_13$i), [
                      [vue.vModelText, pick2.q]
                    ]),
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      onClick: find2
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_find")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(pick2.rows, (r) => {
                      return vue.openBlock(), vue.createBlock(_component_PgRow, {
                        key: r.charId,
                        clickable: "",
                        title: r.name,
                        onClick: ($event) => addOther(r)
                      }, null, 8, ["title", "onClick"]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  vue.createVNode(_sfc_main$t, {
                    field: "wp-write2",
                    onName: _cache[5] || (_cache[5] = (n) => addOther({ name: n }))
                  }),
                  vue.createElementVNode("label", _hoisted_14$h, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_15$g,
                      vue.toDisplayString(vue.unref(t)("ld_grounds")),
                      1
                      /* TEXT */
                    ),
                    vue.withDirectives(vue.createElementVNode(
                      "textarea",
                      {
                        "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => f.description = $event),
                        class: "pg-input ld-text ld-ruled",
                        rows: "6",
                        "data-field": "wp-desc"
                      },
                      null,
                      512
                      /* NEED_PATCH */
                    ), [
                      [vue.vModelText, f.description]
                    ])
                  ]),
                  vue.unref(S).hello.deadOrAlive ? (vue.openBlock(), vue.createElementBlock("label", _hoisted_16$g, [
                    vue.withDirectives(vue.createElementVNode(
                      "input",
                      {
                        "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => f.deadOrAlive = $event),
                        type: "checkbox",
                        "data-field": "wp-doa"
                      },
                      null,
                      512
                      /* NEED_PATCH */
                    ), [
                      [vue.vModelCheckbox, f.deadOrAlive]
                    ]),
                    vue.createTextVNode(
                      " " + vue.toDisplayString(vue.unref(t)("ld_dead_or_alive")),
                      1
                      /* TEXT */
                    )
                  ])) : vue.createCommentVNode("v-if", true)
                ]),
                vue.createElementVNode("div", _hoisted_17$g, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_18$g,
                    vue.toDisplayString(vue.unref(t)("ld_col_counts")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_sfc_main$u, {
                    modelValue: f.counts,
                    "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => f.counts = $event)
                  }, null, 8, ["modelValue"]),
                  vue.createElementVNode("div", _hoisted_19$g, [
                    vue.createVNode(_component_PgButton, {
                      variant: "primary",
                      busy: busy.value,
                      "data-act": "wp-request",
                      onClick: request
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_send_request")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["busy"])
                  ]),
                  vue.createElementVNode(
                    "p",
                    _hoisted_20$g,
                    vue.toDisplayString(vue.unref(t)("ld_request_help")),
                    1
                    /* TEXT */
                  )
                ])
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          )) : (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              vue.createCommentVNode(" a warrant "),
              vue.createElementVNode(
                "div",
                {
                  class: vue.normalizeClass(["ld-warrant pg-box", "is-" + w.value.status]),
                  "data-warrant-sheet": ""
                },
                [
                  vue.createElementVNode("div", _hoisted_21$g, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_22$d,
                      vue.toDisplayString(vue.unref(t)("ld_warrant_of_arrest")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      _hoisted_23$d,
                      vue.toDisplayString(w.value.number),
                      1
                      /* TEXT */
                    ),
                    vue.createVNode(_component_PgPill, {
                      variant: vue.unref(tone)(w.value.status)
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_ws_" + w.value.status)),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["variant"]),
                    w.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgPill, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_archived")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode(
                    "h2",
                    {
                      class: "ld-name ld-click",
                      onClick: _cache[9] || (_cache[9] = ($event) => w.value.subject.charId && vue.unref(go)("person", w.value.subject.charId))
                    },
                    vue.toDisplayString(w.value.subject.name),
                    1
                    /* TEXT */
                  ),
                  w.value.others && w.value.others.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_24$d, [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_also_named")) + ": ",
                      1
                      /* TEXT */
                    ),
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(w.value.others, (x, i) => {
                        return vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: i },
                          [
                            vue.createElementVNode("span", {
                              class: vue.normalizeClass({ "ld-click": x.charId }),
                              onClick: ($event) => x.charId && vue.unref(go)("person", x.charId)
                            }, vue.toDisplayString(x.name), 11, _hoisted_25$d),
                            i < w.value.others.length - 1 ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                vue.createTextVNode(", ")
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : vue.createCommentVNode("v-if", true)
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        );
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])) : vue.createCommentVNode("v-if", true),
                  vue.createElementVNode("ul", _hoisted_26$c, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(w.value.counts, (c) => {
                        return vue.openBlock(), vue.createElementBlock("li", {
                          key: c.code
                        }, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_27$c,
                            vue.toDisplayString(c.code),
                            1
                            /* TEXT */
                          ),
                          vue.createTextVNode(
                            " " + vue.toDisplayString(c.title) + " ",
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "span",
                            _hoisted_28$c,
                            "× " + vue.toDisplayString(c.n),
                            1
                            /* TEXT */
                          )
                        ]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ]),
                  w.value.description ? (vue.openBlock(), vue.createElementBlock(
                    "p",
                    _hoisted_29$b,
                    vue.toDisplayString(w.value.description),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true),
                  vue.createElementVNode("div", _hoisted_30$a, [
                    w.value.deadOrAlive ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(vue.unref(t)("ld_dead_or_alive")),
                          1
                          /* TEXT */
                        ),
                        _cache[18] || (_cache[18] = vue.createTextVNode(" · "))
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    w.value.bounty ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_bounty")) + " ",
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_31$a,
                          vue.toDisplayString(vue.unref(money)(w.value.bounty)),
                          1
                          /* TEXT */
                        ),
                        _cache[19] || (_cache[19] = vue.createTextVNode(" · "))
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createTextVNode(
                      " " + vue.toDisplayString(vue.unref(t)("ld_requested_by", w.value.requestedBy.name, vue.unref(when)(w.value.createdAt))),
                      1
                      /* TEXT */
                    )
                  ]),
                  w.value.signedBy ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_32$a, [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_signed_by", w.value.signedBy, vue.unref(when)(w.value.signedAt))) + " ",
                      1
                      /* TEXT */
                    ),
                    w.value.expiresAt ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(vue.unref(t)("ld_expires", vue.unref(when)(w.value.expiresAt))),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ])) : vue.createCommentVNode("v-if", true),
                  w.value.servedBy && w.value.status !== "active" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_33$a, [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_closed_by", w.value.servedBy, vue.unref(when)(w.value.servedAt))) + " ",
                      1
                      /* TEXT */
                    ),
                    w.value.closedNote ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          " · “" + vue.toDisplayString(w.value.closedNote) + "”",
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ])) : vue.createCommentVNode("v-if", true)
                ],
                2
                /* CLASS */
              ),
              vue.createElementVNode("div", _hoisted_34$a, [
                w.value.status === "requested" || w.value.status === "active" ? vue.withDirectives((vue.openBlock(), vue.createElementBlock("input", {
                  key: 0,
                  "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => note.value = $event),
                  class: "pg-input ld-search",
                  type: "text",
                  placeholder: vue.unref(t)("ld_note_ph"),
                  "data-field": "wp-note"
                }, null, 8, _hoisted_35$9)), [
                  [vue.vModelText, note.value]
                ]) : vue.createCommentVNode("v-if", true),
                w.value.status === "requested" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 1 },
                  [
                    vue.unref(can)("warrant_sign") && !mine.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 0,
                      variant: "primary",
                      busy: busy.value,
                      "data-act": "wp-sign",
                      onClick: _cache[11] || (_cache[11] = ($event) => step("warrant.sign", vue.unref(t)("ld_warrant_signed")))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_sign")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["busy"])) : vue.createCommentVNode("v-if", true),
                    vue.unref(can)("warrant_sign") && !mine.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 1,
                      variant: "danger",
                      busy: busy.value,
                      "data-act": "wp-deny",
                      onClick: _cache[12] || (_cache[12] = ($event) => step("warrant.deny", vue.unref(t)("ld_warrant_denied")))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_deny")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["busy"])) : vue.createCommentVNode("v-if", true),
                    mine.value ? (vue.openBlock(), vue.createElementBlock(
                      "span",
                      _hoisted_36$7,
                      vue.toDisplayString(vue.unref(t)("ld_cannot_sign_own")),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true)
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true),
                w.value.status === "active" && vue.unref(can)("records_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 2,
                  variant: "primary",
                  busy: busy.value,
                  "data-act": "wp-serve",
                  onClick: _cache[13] || (_cache[13] = ($event) => step("warrant.serve", vue.unref(t)("ld_warrant_served")))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_serve")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["busy"])) : vue.createCommentVNode("v-if", true),
                (w.value.status === "requested" || w.value.status === "active") && (mine.value || vue.unref(can)("warrant_sign")) ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 3,
                  variant: "quiet",
                  busy: busy.value,
                  "data-act": "wp-recall",
                  onClick: _cache[14] || (_cache[14] = ($event) => step("warrant.recall", vue.unref(t)("ld_warrant_recalled")))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_recall")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["busy"])) : vue.createCommentVNode("v-if", true),
                _cache[20] || (_cache[20] = vue.createElementVNode(
                  "span",
                  { class: "pg-grow" },
                  null,
                  -1
                  /* HOISTED */
                )),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  "data-act": "wp-print",
                  onClick: _cache[15] || (_cache[15] = ($event) => vue.unref(go)("print", { type: "warrant", id: w.value.id }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_print")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.unref(can)("records_delete") ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 4 },
                  [
                    !w.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 0,
                      variant: "quiet",
                      onClick: _cache[16] || (_cache[16] = ($event) => archive(false))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_archive")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 1,
                      variant: "quiet",
                      onClick: _cache[17] || (_cache[17] = ($event) => archive(true))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_restore")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$p = { class: "ld-page" };
  const _hoisted_2$o = { class: "pg-line ld-toolbar" };
  const _hoisted_3$o = {
    key: 0,
    class: "ld-sheet pg-stack",
    "data-circ-form": ""
  };
  const _hoisted_4$o = { class: "pg-line" };
  const _hoisted_5$o = { class: "pg-label" };
  const _hoisted_6$n = { class: "pg-field" };
  const _hoisted_7$n = { class: "pg-label" };
  const _hoisted_8$m = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_9$m = { "data-circ-who": "" };
  const _hoisted_10$m = {
    key: 1,
    class: "pg-line"
  };
  const _hoisted_11$m = ["placeholder"];
  const _hoisted_12$h = { class: "pg-line" };
  const _hoisted_13$h = { class: "pg-stack pg-grow ld-scroll" };
  const _hoisted_14$g = ["data-circular"];
  const _hoisted_15$f = { class: "ld-note-head" };
  const _hoisted_16$f = { class: "pg-num pg-muted ld-small" };
  const _hoisted_17$f = { class: "ld-line" };
  const _hoisted_18$f = { class: "ld-line pg-muted" };
  const _hoisted_19$f = ["onClick"];
  const _hoisted_20$f = {
    key: 0,
    class: "ld-note-actions"
  };
  const _hoisted_21$f = {
    key: 1,
    class: "pg-line"
  };
  const _sfc_main$p = {
    __name: "Circulars",
    setup(__props) {
      const shelf = vue.ref("active");
      const shelves = [{ value: "active", label: t("ld_circ_current") }, { value: "all", label: t("ld_circ_all") }];
      const list = usePaged("circular.list", () => ({ all: shelf.value === "all" }), ["circular"]);
      vue.onMounted(() => list.load(true));
      vue.watch(shelf, () => list.load(true));
      const form = vue.reactive({ open: false, id: null, kind: "person", title: "", description: "", charId: null, name: "", q: "", rows: [] });
      const kinds = ["person", "horse", "wagon", "gun", "other"].map((k) => ({ value: k, label: t("ld_circ_" + k) }));
      function edit(c) {
        Object.assign(form, {
          open: true,
          id: c ? c.id : null,
          kind: c ? c.kind : "person",
          title: c ? c.title : "",
          description: c ? c.description : "",
          charId: c ? c.subject.charId : null,
          name: c ? c.subject.name : "",
          q: "",
          rows: []
        });
      }
      async function find() {
        if (form.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: form.q });
        form.rows = r.ok ? r.value.rows : [];
      }
      async function save() {
        const v = await act("circular.save", {
          id: form.id,
          kind: form.kind,
          title: form.title,
          description: form.description,
          charId: form.charId,
          name: form.kind === "person" && !form.charId ? form.name : ""
        }, t("ld_circ_sent"));
        if (v) {
          form.open = false;
          sndPen();
          list.load(true);
        }
      }
      async function cancel(c) {
        if (await act("circular.cancel", { id: c.id }, t("ld_circ_cancelled"))) list.load(true);
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$p, [
          vue.createElementVNode("div", _hoisted_2$o, [
            vue.unref(can)("records_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              "data-act": "ci-new",
              onClick: _cache[0] || (_cache[0] = ($event) => edit(null))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_circ_new")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: shelf.value,
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => shelf.value = $event),
              options: shelves,
              "data-field": "ci-shelf"
            }, null, 8, ["modelValue"])
          ]),
          form.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_3$o, [
            vue.createElementVNode("div", _hoisted_4$o, [
              vue.createElementVNode(
                "span",
                _hoisted_5$o,
                vue.toDisplayString(vue.unref(t)("ld_circ_about")),
                1
                /* TEXT */
              ),
              vue.createVNode(_component_PgSwitcher, {
                modelValue: form.kind,
                "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => form.kind = $event),
                options: vue.unref(kinds),
                "data-field": "ci-kind"
              }, null, 8, ["modelValue", "options"])
            ]),
            vue.createVNode(_component_PgInput, {
              modelValue: form.title,
              "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => form.title = $event),
              label: vue.unref(t)("ld_col_title"),
              "data-field": "ci-title"
            }, null, 8, ["modelValue", "label"]),
            vue.createElementVNode("label", _hoisted_6$n, [
              vue.createElementVNode(
                "span",
                _hoisted_7$n,
                vue.toDisplayString(vue.unref(t)("ld_description")),
                1
                /* TEXT */
              ),
              vue.withDirectives(vue.createElementVNode(
                "textarea",
                {
                  "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => form.description = $event),
                  class: "pg-input ld-text",
                  rows: "4",
                  "data-field": "ci-desc"
                },
                null,
                512
                /* NEED_PATCH */
              ), [
                [vue.vModelText, form.description]
              ])
            ]),
            form.kind === "person" ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                form.name ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_8$m, [
                  vue.createElementVNode(
                    "b",
                    _hoisted_9$m,
                    vue.toDisplayString(form.name),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: _cache[5] || (_cache[5] = ($event) => {
                      form.charId = null;
                      form.name = "";
                    })
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_change")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_10$m, [
                  vue.withDirectives(vue.createElementVNode("input", {
                    "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => form.q = $event),
                    class: "pg-input pg-grow",
                    type: "text",
                    placeholder: vue.unref(t)("ld_circ_person_ph"),
                    onKeydown: vue.withKeys(find, ["enter"])
                  }, null, 40, _hoisted_11$m), [
                    [vue.vModelText, form.q]
                  ]),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: find
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_find")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(form.rows, (r) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: r.charId,
                      clickable: "",
                      title: r.name,
                      onClick: ($event) => {
                        form.charId = r.charId;
                        form.name = r.name;
                        form.rows = [];
                      }
                    }, null, 8, ["title", "onClick"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !form.name ? (vue.openBlock(), vue.createBlock(_sfc_main$t, {
                  key: 2,
                  field: "ci-write",
                  onName: _cache[7] || (_cache[7] = (n) => {
                    form.charId = null;
                    form.name = n;
                    form.rows = [];
                  })
                })) : vue.createCommentVNode("v-if", true)
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true),
            vue.createElementVNode("div", _hoisted_12$h, [
              vue.createVNode(_component_PgButton, {
                variant: "primary",
                "data-act": "ci-save",
                onClick: save
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_circ_send")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              }),
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                onClick: _cache[8] || (_cache[8] = ($event) => form.open = false)
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_cancel")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ])
          ])) : vue.createCommentVNode("v-if", true),
          vue.createElementVNode("div", _hoisted_13$h, [
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(vue.unref(list).rows.value, (c) => {
                return vue.openBlock(), vue.createElementBlock("div", {
                  key: c.id,
                  class: vue.normalizeClass(["ld-note pg-box", { "is-dim": c.status !== "active" }]),
                  "data-circular": c.id
                }, [
                  vue.createElementVNode("div", _hoisted_15$f, [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(c.title),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      _hoisted_16$f,
                      vue.toDisplayString(c.number),
                      1
                      /* TEXT */
                    ),
                    _cache[10] || (_cache[10] = vue.createElementVNode(
                      "span",
                      { class: "pg-grow" },
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createVNode(
                      _component_PgPill,
                      { variant: "info" },
                      {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_circ_" + c.kind)),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      },
                      1024
                      /* DYNAMIC_SLOTS */
                    ),
                    c.status !== "active" ? (vue.openBlock(), vue.createBlock(
                      _component_PgPill,
                      { key: 0 },
                      {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_cs_" + c.status)),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      },
                      1024
                      /* DYNAMIC_SLOTS */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode(
                    "div",
                    _hoisted_17$f,
                    vue.toDisplayString(c.description),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_18$f, [
                    c.subject.charId ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createElementVNode("span", {
                          class: "ld-click",
                          onClick: ($event) => vue.unref(go)("person", c.subject.charId)
                        }, vue.toDisplayString(c.subject.name), 9, _hoisted_19$f),
                        _cache[11] || (_cache[11] = vue.createTextVNode(" · "))
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : c.subject.name ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(c.subject.name) + " · ",
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createTextVNode(
                      " " + vue.toDisplayString(vue.unref(t)("ld_by", c.author)) + " · " + vue.toDisplayString(vue.unref(ago)(c.createdAt)),
                      1
                      /* TEXT */
                    ),
                    c.expiresAt && c.status === "active" ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 2 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(vue.unref(t)("ld_until", vue.unref(when)(c.expiresAt))),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  c.status === "active" && vue.unref(can)("records_write") ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_20$f, [
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      onClick: ($event) => edit(c)
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_edit")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 2
                      /* DYNAMIC */
                    }, 1032, ["onClick"]),
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      "data-act": "ci-cancel-" + c.id,
                      onClick: ($event) => cancel(c)
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_cancel_circ")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 2
                      /* DYNAMIC */
                    }, 1032, ["data-act", "onClick"])
                  ])) : vue.createCommentVNode("v-if", true)
                ], 10, _hoisted_14$g);
              }),
              128
              /* KEYED_FRAGMENT */
            )),
            !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_db_no_circulars")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true)
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_21$f, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[9] || (_cache[9] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$o = { class: "ld-page" };
  const _hoisted_2$n = { class: "pg-line ld-toolbar" };
  const _hoisted_3$n = ["placeholder"];
  const _hoisted_4$n = { class: "pg-table-wrap pg-grow" };
  const _hoisted_5$n = { class: "pg-table ld-table" };
  const _hoisted_6$m = ["data-case", "onClick"];
  const _hoisted_7$m = { class: "pg-num" };
  const _hoisted_8$l = { class: "pg-num pg-muted" };
  const _hoisted_9$l = { key: 0 };
  const _hoisted_10$l = {
    colspan: "7",
    class: "pg-empty"
  };
  const _hoisted_11$l = {
    key: 0,
    class: "pg-line"
  };
  const _sfc_main$o = {
    __name: "Cases",
    setup(__props) {
      const status = vue.ref("current");
      const whose = vue.ref("all");
      const states = ["current", "open", "active", "review", "closed", "cold"].map((k) => ({ value: k, label: t("ld_cs_" + k) }));
      const whoses = [{ value: "all", label: t("ld_everyone") }, { value: "mine", label: t("ld_mine_lead") }];
      const q = vue.ref("");
      const list = usePaged("case.list", () => ({ status: status.value === "current" ? null : status.value, mine: whose.value === "mine", q: q.value.trim() || null }), ["case"]);
      vue.onMounted(() => list.load(true));
      vue.watch([status, whose], () => list.load(true));
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$o, [
          vue.createElementVNode("div", _hoisted_2$n, [
            vue.unref(can)("investigate") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              "data-act": "cs-new",
              onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("case", { create: true }))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_case_new")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: status.value,
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => status.value = $event),
              options: vue.unref(states),
              "data-field": "cs-status"
            }, null, 8, ["modelValue", "options"]),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: whose.value,
              "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => whose.value = $event),
              options: whoses,
              "data-field": "cs-whose"
            }, null, 8, ["modelValue"]),
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_find_words"),
              "data-field": "cs-q",
              onKeydown: _cache[4] || (_cache[4] = vue.withKeys(($event) => vue.unref(list).load(true), ["enter"]))
            }, null, 40, _hoisted_3$n), [
              [vue.vModelText, q.value]
            ])
          ]),
          vue.createElementVNode("div", _hoisted_4$n, [
            vue.createElementVNode("table", _hoisted_5$n, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_number")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_title")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_kind")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_case_lead")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_case_priority")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_status")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_case_touched")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(list).rows.value, (c) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: c.id,
                      class: "ld-click",
                      "data-case": c.id,
                      onClick: ($event) => vue.unref(go)("case", { id: c.id })
                    }, [
                      vue.createElementVNode(
                        "td",
                        _hoisted_7$m,
                        vue.toDisplayString(c.number),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(c.title),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(vue.unref(t)("ld_ck_" + c.kind)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(c.lead.name),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createVNode(_component_PgPill, {
                          variant: vue.unref(tone)(c.priority)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_cp_" + c.priority)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"])
                      ]),
                      vue.createElementVNode("td", null, [
                        vue.createVNode(_component_PgPill, {
                          variant: vue.unref(tone)(c.status)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_cs_" + c.status)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"])
                      ]),
                      vue.createElementVNode(
                        "td",
                        _hoisted_8$l,
                        vue.toDisplayString(vue.unref(ago)(c.updatedAt)),
                        1
                        /* TEXT */
                      )
                    ], 8, _hoisted_6$m);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_9$l, [
                  vue.createElementVNode(
                    "td",
                    _hoisted_10$l,
                    vue.toDisplayString(vue.unref(t)("ld_none")),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_11$l, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[5] || (_cache[5] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$n = { class: "ld-page" };
  const _hoisted_2$m = { class: "ld-name" };
  const _hoisted_3$m = { class: "ld-sheet pg-stack" };
  const _hoisted_4$m = { class: "pg-line ld-wrap" };
  const _hoisted_5$m = { class: "pg-label" };
  const _hoisted_6$l = { class: "pg-label" };
  const _hoisted_7$l = { class: "pg-label" };
  const _hoisted_8$k = { class: "pg-field" };
  const _hoisted_9$k = { class: "pg-label" };
  const _hoisted_10$k = { class: "pg-line" };
  const _hoisted_11$k = { class: "ld-report-head" };
  const _hoisted_12$g = { class: "ld-name" };
  const _hoisted_13$g = { class: "pg-num pg-muted" };
  const _hoisted_14$f = { class: "ld-line" };
  const _hoisted_15$e = {
    key: 0,
    class: "ld-sheet ld-prose"
  };
  const _hoisted_16$e = { class: "ld-cols ld-cols-wide" };
  const _hoisted_17$e = { class: "ld-col" };
  const _hoisted_18$e = { class: "pg-label" };
  const _hoisted_19$e = { class: "ld-timeline" };
  const _hoisted_20$e = ["data-link"];
  const _hoisted_21$e = { class: "pg-num pg-muted ld-small" };
  const _hoisted_22$c = {
    key: 0,
    class: "ld-prose"
  };
  const _hoisted_23$c = { key: 1 };
  const _hoisted_24$c = { key: 2 };
  const _hoisted_25$c = { class: "pg-label" };
  const _hoisted_26$b = { key: 0 };
  const _hoisted_27$b = ["onClick"];
  const _hoisted_28$b = { class: "pg-muted ld-small" };
  const _hoisted_29$a = ["aria-label", "onClick"];
  const _hoisted_30$9 = {
    key: 0,
    class: "ld-col"
  };
  const _hoisted_31$9 = { class: "pg-label" };
  const _hoisted_32$9 = { class: "pg-line" };
  const _hoisted_33$9 = { class: "pg-label ld-gap" };
  const _hoisted_34$9 = { class: "pg-line" };
  const _hoisted_35$8 = ["placeholder"];
  const _sfc_main$n = {
    __name: "CasePage",
    props: { arg: { type: Object, default: () => ({}) } },
    setup(__props) {
      const props = __props;
      const c = vue.ref(null);
      const editing = vue.ref(false);
      const f = vue.reactive({ title: "", kind: "other", status: "open", priority: "medium", summary: "" });
      const note = vue.ref("");
      const link = vue.reactive({ type: "report", q: "", rows: [] });
      const kinds = ["homicide", "robbery", "assault", "theft", "fraud", "missing", "arson", "rustling", "other"].map((k) => ({ value: k, label: t("ld_ck_" + k) }));
      const states = ["open", "active", "review", "closed", "cold"].map((k) => ({ value: k, label: t("ld_cs_" + k) }));
      const prios = ["low", "medium", "high", "critical"].map((k) => ({ value: k, label: t("ld_cp_" + k) }));
      const linkTypes = ["report", "warrant", "statement", "person", "circular"].map((k) => ({ value: k, label: t("ld_lt_" + k) }));
      async function load(id) {
        const r = await ask("case.get", { id });
        if (r.ok) c.value = r.value;
        else toast(r.message);
      }
      vue.onMounted(() => {
        if (props.arg.id) return load(props.arg.id);
        editing.value = true;
      });
      vue.watch(() => S.push.n, () => {
        if (c.value && S.push.data && S.push.data.kind === "case" && S.push.data.id === c.value.id) load(c.value.id);
      });
      function edit() {
        Object.assign(f, { title: c.value.title, kind: c.value.kind, status: c.value.status, priority: c.value.priority, summary: c.value.summary });
        editing.value = true;
      }
      async function save() {
        const v = await act("case.save", Object.assign({ id: c.value ? c.value.id : null }, f), t("ld_saved"));
        if (v) {
          c.value = v;
          editing.value = false;
          sndPen();
        }
      }
      async function addNote() {
        if (!note.value.trim()) return;
        const v = await act("case.note", { id: c.value.id, text: note.value });
        if (v) {
          c.value = v;
          note.value = "";
          sndPen();
        }
      }
      async function findLink() {
        link.rows = [];
        if (link.type === "person") {
          if (link.q.trim().length < 2) {
            toast(t("ld_search_short"));
            return;
          }
          const r2 = await ask("person.search", { q: link.q });
          link.rows = r2.ok ? r2.value.rows.map((p) => ({ id: p.charId, label: p.name })) : [];
          return;
        }
        const action = { report: "report.list", warrant: "warrant.list", statement: "statement.list", circular: "circular.list" }[link.type];
        const r = await ask(action, link.type === "report" ? { q: link.q } : { all: true });
        const rows = r.ok ? r.value.rows || [] : [];
        const w = link.q.trim().toLowerCase();
        link.rows = rows.map((x) => ({ id: x.id, label: `${x.number} ${x.title || x.subject && x.subject.name || x.giver && x.giver.name || ""}` })).filter((x) => !w || x.label.toLowerCase().includes(w)).slice(0, 10);
      }
      async function addLink(row) {
        const v = await act("case.link", { id: c.value.id, type: link.type, linkId: row.id, name: row.name });
        if (v) {
          c.value = v;
          link.rows = [];
          link.q = "";
        }
      }
      async function unlink(l) {
        const v = await act("case.unlink", { linkId: l.id });
        if (v) c.value = v;
      }
      function openLink(l) {
        if (l.type === "report") go("report", { id: Number(l.linkId) });
        else if (l.type === "warrant") go("warrant", { id: Number(l.linkId) });
        else if (l.type === "person" && l.linkId) go("person", l.linkId);
      }
      async function archive(restore) {
        const v = await act("case.archive", { id: c.value.id, restore }, restore ? t("ld_restored") : t("ld_archived_done"));
        if (v) load(c.value.id);
      }
      return (_ctx, _cache) => {
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgRow = vue.resolveComponent("PgRow");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$n, [
          editing.value ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 0 },
            [
              vue.createElementVNode(
                "h2",
                _hoisted_2$m,
                vue.toDisplayString(c.value ? c.value.number : vue.unref(t)("ld_case_new")),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_3$m, [
                vue.createVNode(_component_PgInput, {
                  modelValue: f.title,
                  "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => f.title = $event),
                  label: vue.unref(t)("ld_col_title"),
                  "data-field": "cp-title"
                }, null, 8, ["modelValue", "label"]),
                vue.createElementVNode("div", _hoisted_4$m, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_5$m,
                    vue.toDisplayString(vue.unref(t)("ld_col_kind")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: f.kind,
                    "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => f.kind = $event),
                    options: vue.unref(kinds),
                    "data-field": "cp-kind"
                  }, null, 8, ["modelValue", "options"]),
                  vue.createElementVNode(
                    "span",
                    _hoisted_6$l,
                    vue.toDisplayString(vue.unref(t)("ld_col_status")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: f.status,
                    "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => f.status = $event),
                    options: vue.unref(states),
                    "data-field": "cp-status"
                  }, null, 8, ["modelValue", "options"]),
                  vue.createElementVNode(
                    "span",
                    _hoisted_7$l,
                    vue.toDisplayString(vue.unref(t)("ld_case_priority")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: f.priority,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => f.priority = $event),
                    options: vue.unref(prios),
                    "data-field": "cp-prio"
                  }, null, 8, ["modelValue", "options"])
                ]),
                vue.createElementVNode("label", _hoisted_8$k, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_9$k,
                    vue.toDisplayString(vue.unref(t)("ld_case_summary")),
                    1
                    /* TEXT */
                  ),
                  vue.withDirectives(vue.createElementVNode(
                    "textarea",
                    {
                      "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => f.summary = $event),
                      class: "pg-input ld-text ld-ruled",
                      rows: "6",
                      "data-field": "cp-summary"
                    },
                    null,
                    512
                    /* NEED_PATCH */
                  ), [
                    [vue.vModelText, f.summary]
                  ])
                ]),
                vue.createElementVNode("div", _hoisted_10$k, [
                  vue.createVNode(_component_PgButton, {
                    variant: "primary",
                    "data-act": "cp-save",
                    onClick: save
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_save")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: _cache[5] || (_cache[5] = ($event) => c.value ? editing.value = false : vue.unref(back)())
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_cancel")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          )) : c.value ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              vue.createElementVNode("div", _hoisted_11$k, [
                vue.createElementVNode(
                  "h2",
                  _hoisted_12$g,
                  vue.toDisplayString(c.value.title),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "span",
                  _hoisted_13$g,
                  vue.toDisplayString(c.value.number),
                  1
                  /* TEXT */
                ),
                vue.createVNode(_component_PgPill, {
                  variant: vue.unref(tone)(c.value.status)
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_cs_" + c.value.status)),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["variant"]),
                vue.createVNode(_component_PgPill, {
                  variant: vue.unref(tone)(c.value.priority)
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_cp_" + c.value.priority)),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["variant"]),
                c.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgPill, { key: 0 }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_archived")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                _cache[14] || (_cache[14] = vue.createElementVNode(
                  "span",
                  { class: "pg-grow" },
                  null,
                  -1
                  /* HOISTED */
                )),
                vue.unref(can)("investigate") && !c.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 1,
                  variant: "quiet",
                  "data-act": "cp-edit",
                  onClick: edit
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_edit")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                vue.unref(can)("records_write") && !c.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 2,
                  variant: "quiet",
                  onClick: _cache[6] || (_cache[6] = ($event) => vue.unref(go)("report", { kind: "occurrence", caseId: c.value.id }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_new_report")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  "data-act": "cp-print",
                  onClick: _cache[7] || (_cache[7] = ($event) => vue.unref(go)("print", { type: "case", id: c.value.id }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_print")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.unref(can)("records_delete") ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 3 },
                  [
                    !c.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 0,
                      variant: "quiet",
                      onClick: _cache[8] || (_cache[8] = ($event) => archive(false))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_archive")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 1,
                      variant: "quiet",
                      onClick: _cache[9] || (_cache[9] = ($event) => archive(true))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_restore")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ]),
              vue.createElementVNode(
                "div",
                _hoisted_14$f,
                vue.toDisplayString(vue.unref(t)("ld_case_led_by", c.value.lead.name)) + " · " + vue.toDisplayString(vue.unref(t)("ld_ck_" + c.value.kind)) + " · " + vue.toDisplayString(vue.unref(t)("ld_opened", vue.unref(when)(c.value.createdAt, true))),
                1
                /* TEXT */
              ),
              c.value.summary ? (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_15$e,
                vue.toDisplayString(c.value.summary),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_16$e, [
                vue.createElementVNode("div", _hoisted_17$e, [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_18$e,
                    vue.toDisplayString(vue.unref(t)("ld_timeline")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("ol", _hoisted_19$e, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(c.value.timeline, (l) => {
                        return vue.openBlock(), vue.createElementBlock("li", {
                          key: l.id,
                          class: vue.normalizeClass("is-" + l.type),
                          "data-link": l.type
                        }, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_21$e,
                            vue.toDisplayString(vue.unref(when)(l.at)),
                            1
                            /* TEXT */
                          ),
                          l.type === "note" ? (vue.openBlock(), vue.createElementBlock(
                            "span",
                            _hoisted_22$c,
                            vue.toDisplayString(l.note),
                            1
                            /* TEXT */
                          )) : l.type === "status" ? (vue.openBlock(), vue.createElementBlock(
                            "span",
                            _hoisted_23$c,
                            vue.toDisplayString(l.label),
                            1
                            /* TEXT */
                          )) : (vue.openBlock(), vue.createElementBlock("span", _hoisted_24$c, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_25$c,
                              vue.toDisplayString(vue.unref(t)("ld_lt_" + l.type)),
                              1
                              /* TEXT */
                            ),
                            l.type === "person" && !l.linkId ? (vue.openBlock(), vue.createElementBlock(
                              "span",
                              _hoisted_26$b,
                              vue.toDisplayString(l.label),
                              1
                              /* TEXT */
                            )) : (vue.openBlock(), vue.createElementBlock("a", {
                              key: 1,
                              class: "ld-click",
                              onClick: ($event) => openLink(l)
                            }, vue.toDisplayString(l.label), 9, _hoisted_27$b))
                          ])),
                          vue.createElementVNode(
                            "span",
                            _hoisted_28$b,
                            "— " + vue.toDisplayString(l.by),
                            1
                            /* TEXT */
                          ),
                          vue.unref(can)("investigate") && l.type !== "status" && l.type !== "note" && !c.value.archived ? (vue.openBlock(), vue.createElementBlock("button", {
                            key: 3,
                            type: "button",
                            class: "pg-close ld-unlink",
                            "aria-label": vue.unref(t)("ld_remove"),
                            onClick: ($event) => unlink(l)
                          }, "×", 8, _hoisted_29$a)) : vue.createCommentVNode("v-if", true)
                        ], 10, _hoisted_20$e);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])
                ]),
                vue.unref(can)("investigate") && !c.value.archived ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_30$9, [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_31$9,
                    vue.toDisplayString(vue.unref(t)("ld_case_add_note")),
                    1
                    /* TEXT */
                  ),
                  vue.withDirectives(vue.createElementVNode(
                    "textarea",
                    {
                      "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => note.value = $event),
                      class: "pg-input ld-text",
                      rows: "4",
                      "data-field": "cp-note"
                    },
                    null,
                    512
                    /* NEED_PATCH */
                  ), [
                    [vue.vModelText, note.value]
                  ]),
                  vue.createElementVNode("div", _hoisted_32$9, [
                    vue.createVNode(_component_PgButton, {
                      "data-act": "cp-note",
                      onClick: addNote
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_case_write")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  vue.createElementVNode(
                    "h2",
                    _hoisted_33$9,
                    vue.toDisplayString(vue.unref(t)("ld_case_link")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_34$9, [
                    vue.createVNode(_component_PgSwitcher, {
                      modelValue: link.type,
                      "onUpdate:modelValue": _cache[11] || (_cache[11] = ($event) => link.type = $event),
                      options: vue.unref(linkTypes),
                      "data-field": "cp-ltype"
                    }, null, 8, ["modelValue", "options"]),
                    vue.withDirectives(vue.createElementVNode("input", {
                      "onUpdate:modelValue": _cache[12] || (_cache[12] = ($event) => link.q = $event),
                      class: "pg-input pg-grow",
                      type: "text",
                      placeholder: vue.unref(t)("ld_case_link_ph"),
                      "data-field": "cp-lq",
                      onKeydown: vue.withKeys(findLink, ["enter"])
                    }, null, 40, _hoisted_35$8), [
                      [vue.vModelText, link.q]
                    ]),
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      "data-act": "cp-lfind",
                      onClick: findLink
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_find")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(link.rows, (r) => {
                      return vue.openBlock(), vue.createBlock(_component_PgRow, {
                        key: r.id,
                        clickable: "",
                        title: r.label,
                        onClick: ($event) => addLink(r)
                      }, null, 8, ["title", "onClick"]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  link.type === "person" ? (vue.openBlock(), vue.createBlock(_sfc_main$t, {
                    key: 0,
                    field: "cp-write",
                    onName: _cache[13] || (_cache[13] = (n) => addLink({ id: "", name: n }))
                  })) : vue.createCommentVNode("v-if", true)
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          )) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$m = { class: "ld-page" };
  const _hoisted_2$l = { class: "pg-line ld-toolbar" };
  const _hoisted_3$l = ["placeholder"];
  const _hoisted_4$l = {
    key: 0,
    class: "ld-sheet pg-stack",
    "data-statement-form": ""
  };
  const _hoisted_5$l = { class: "pg-label" };
  const _hoisted_6$k = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_7$k = { class: "pg-line" };
  const _hoisted_8$j = ["placeholder"];
  const _hoisted_9$j = { class: "ld-two" };
  const _hoisted_10$j = { class: "pg-field" };
  const _hoisted_11$j = { class: "pg-label" };
  const _hoisted_12$f = { class: "pg-field" };
  const _hoisted_13$f = { class: "pg-label" };
  const _hoisted_14$e = { class: "pg-field" };
  const _hoisted_15$d = { class: "pg-label" };
  const _hoisted_16$d = { class: "pg-line ld-check" };
  const _hoisted_17$d = { class: "pg-line" };
  const _hoisted_18$d = { class: "pg-stack pg-grow ld-scroll" };
  const _hoisted_19$d = ["data-statement"];
  const _hoisted_20$d = ["onClick"];
  const _hoisted_21$d = { class: "pg-num pg-muted ld-small" };
  const _hoisted_22$b = { class: "pg-muted ld-small" };
  const _hoisted_23$b = { class: "ld-line" };
  const _hoisted_24$b = ["onClick"];
  const _hoisted_25$b = { key: 1 };
  const _hoisted_26$a = {
    key: 0,
    class: "pg-muted"
  };
  const _hoisted_27$a = {
    key: 0,
    class: "ld-line"
  };
  const _hoisted_28$a = { class: "pg-label" };
  const _hoisted_29$9 = {
    key: 1,
    class: "ld-line"
  };
  const _hoisted_30$8 = { class: "pg-label" };
  const _hoisted_31$8 = { class: "ld-prose" };
  const _hoisted_32$8 = { class: "pg-line ld-wrap" };
  const _hoisted_33$8 = {
    key: 2,
    class: "pg-muted ld-small"
  };
  const _hoisted_34$8 = {
    key: 3,
    class: "pg-muted ld-small"
  };
  const _hoisted_35$7 = {
    key: 4,
    class: "pg-muted ld-small"
  };
  const _hoisted_36$6 = {
    key: 2,
    class: "pg-stack"
  };
  const _hoisted_37$6 = { class: "pg-line" };
  const _hoisted_38$6 = ["placeholder"];
  const _hoisted_39$6 = { class: "pg-num pg-muted ld-small" };
  const _hoisted_40$5 = {
    key: 1,
    class: "pg-line"
  };
  const _sfc_main$m = {
    __name: "Statements",
    setup(__props) {
      const q = vue.ref("");
      const list = usePaged("statement.list", () => ({ q: q.value.trim() || null }), ["statement"]);
      vue.onMounted(() => list.load(true));
      const f = vue.reactive({
        open: false,
        id: null,
        giverCharId: null,
        giverName: "",
        title: "",
        location: "",
        body: "",
        witnessInfo: "",
        suspectDescription: "",
        redacted: false,
        q: "",
        rows: []
      });
      const shown = vue.reactive({});
      const link = vue.reactive({ id: null, type: "report", q: "", rows: [] });
      const linkTypes = ["report", "warrant", "case"].map((k) => ({ value: k, label: t("ld_lt_" + k) }));
      function start() {
        Object.assign(f, {
          open: true,
          id: null,
          giverCharId: null,
          giverName: "",
          title: "",
          location: "",
          body: "",
          witnessInfo: "",
          suspectDescription: "",
          redacted: false,
          q: "",
          rows: []
        });
      }
      function editSt(s) {
        Object.assign(f, {
          open: true,
          id: s.id,
          giverCharId: s.giver.charId || null,
          giverName: s.giver.name,
          title: s.title,
          location: s.location,
          body: s.body,
          witnessInfo: s.witnessInfo,
          suspectDescription: s.suspectDescription,
          redacted: s.redacted,
          q: "",
          rows: []
        });
      }
      const mayEdit = (s) => !s.archived && !s.withheld && can("records_write") && (s.takenById === S.hello.me.charId || can("records_edit_any"));
      async function findTarget() {
        const action = { report: "report.list", warrant: "warrant.list", case: "case.list" }[link.type];
        const r = await ask(action, { q: link.q.trim() || null, all: true });
        link.rows = r.ok ? r.value.rows || [] : [];
      }
      async function doLink(s, target) {
        const v = await act("statement.link", { id: s.id, type: link.type, targetId: target.id }, t("ld_linked"));
        if (v) {
          link.id = null;
          link.rows = [];
          list.load(true);
        }
      }
      async function find() {
        if (f.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: f.q });
        f.rows = r.ok ? r.value.rows : [];
      }
      async function nearby() {
        const r = await ask("person.nearby", {});
        f.rows = r.ok ? r.value : [];
      }
      async function save() {
        const v = await act("statement.save", {
          id: f.id,
          giverCharId: f.giverCharId,
          giverName: f.giverName,
          title: f.title,
          location: f.location,
          body: f.body,
          witnessInfo: f.witnessInfo,
          suspectDescription: f.suspectDescription,
          redacted: f.redacted
        }, t("ld_statement_taken"));
        if (v) {
          f.open = false;
          sndPen();
          list.load(true);
        }
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$m, [
          vue.createElementVNode("div", _hoisted_2$l, [
            vue.unref(can)("records_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              "data-act": "st-new",
              onClick: start
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_statement_new")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_find_words"),
              "data-field": "st-find",
              onKeydown: _cache[1] || (_cache[1] = vue.withKeys(($event) => vue.unref(list).load(true), ["enter"]))
            }, null, 40, _hoisted_3$l), [
              [vue.vModelText, q.value]
            ]),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(list).load(true))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_find")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ]),
          f.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_4$l, [
            vue.createElementVNode(
              "span",
              _hoisted_5$l,
              vue.toDisplayString(vue.unref(t)("ld_statement_giver")),
              1
              /* TEXT */
            ),
            f.giverCharId ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_6$k, [
              vue.createElementVNode(
                "b",
                null,
                vue.toDisplayString(f.giverName),
                1
                /* TEXT */
              ),
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                onClick: _cache[3] || (_cache[3] = ($event) => f.giverCharId = null)
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_change")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ])) : (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                vue.createElementVNode("div", _hoisted_7$k, [
                  vue.withDirectives(vue.createElementVNode("input", {
                    "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => f.q = $event),
                    class: "pg-input pg-grow",
                    type: "text",
                    placeholder: vue.unref(t)("ld_search_ph"),
                    "data-field": "st-q",
                    onKeydown: vue.withKeys(find, ["enter"])
                  }, null, 40, _hoisted_8$j), [
                    [vue.vModelText, f.q]
                  ]),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: find
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_find")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: nearby
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_who_near")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ]),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(f.rows, (r) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: r.charId,
                      clickable: "",
                      title: r.name,
                      onClick: ($event) => {
                        f.giverCharId = r.charId;
                        f.giverName = r.name;
                        f.rows = [];
                      }
                    }, null, 8, ["title", "onClick"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                vue.createVNode(_component_PgInput, {
                  modelValue: f.giverName,
                  "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => f.giverName = $event),
                  label: vue.unref(t)("ld_or_name"),
                  "data-field": "st-name"
                }, null, 8, ["modelValue", "label"])
              ],
              64
              /* STABLE_FRAGMENT */
            )),
            vue.createElementVNode("div", _hoisted_9$j, [
              vue.createVNode(_component_PgInput, {
                modelValue: f.title,
                "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => f.title = $event),
                label: vue.unref(t)("ld_col_title"),
                "data-field": "st-title"
              }, null, 8, ["modelValue", "label"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.location,
                "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => f.location = $event),
                label: vue.unref(t)("ld_location"),
                "data-field": "st-location"
              }, null, 8, ["modelValue", "label"])
            ]),
            vue.createElementVNode("label", _hoisted_10$j, [
              vue.createElementVNode(
                "span",
                _hoisted_11$j,
                vue.toDisplayString(vue.unref(t)("ld_st_witness_info")),
                1
                /* TEXT */
              ),
              vue.withDirectives(vue.createElementVNode(
                "textarea",
                {
                  "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => f.witnessInfo = $event),
                  class: "pg-input ld-text",
                  rows: "2",
                  "data-field": "st-witness"
                },
                null,
                512
                /* NEED_PATCH */
              ), [
                [vue.vModelText, f.witnessInfo]
              ])
            ]),
            vue.createElementVNode("label", _hoisted_12$f, [
              vue.createElementVNode(
                "span",
                _hoisted_13$f,
                vue.toDisplayString(vue.unref(t)("ld_st_suspect")),
                1
                /* TEXT */
              ),
              vue.withDirectives(vue.createElementVNode(
                "textarea",
                {
                  "onUpdate:modelValue": _cache[9] || (_cache[9] = ($event) => f.suspectDescription = $event),
                  class: "pg-input ld-text",
                  rows: "2",
                  "data-field": "st-suspect"
                },
                null,
                512
                /* NEED_PATCH */
              ), [
                [vue.vModelText, f.suspectDescription]
              ])
            ]),
            vue.createElementVNode("label", _hoisted_14$e, [
              vue.createElementVNode(
                "span",
                _hoisted_15$d,
                vue.toDisplayString(vue.unref(t)("ld_statement_words")),
                1
                /* TEXT */
              ),
              vue.withDirectives(vue.createElementVNode(
                "textarea",
                {
                  "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => f.body = $event),
                  class: "pg-input ld-text ld-ruled",
                  rows: "8",
                  "data-field": "st-body"
                },
                null,
                512
                /* NEED_PATCH */
              ), [
                [vue.vModelText, f.body]
              ])
            ]),
            vue.createElementVNode("label", _hoisted_16$d, [
              vue.withDirectives(vue.createElementVNode(
                "input",
                {
                  "onUpdate:modelValue": _cache[11] || (_cache[11] = ($event) => f.redacted = $event),
                  type: "checkbox",
                  "data-field": "st-redacted"
                },
                null,
                512
                /* NEED_PATCH */
              ), [
                [vue.vModelCheckbox, f.redacted]
              ]),
              vue.createTextVNode(
                " " + vue.toDisplayString(vue.unref(t)("ld_redact")),
                1
                /* TEXT */
              )
            ]),
            vue.createElementVNode("div", _hoisted_17$d, [
              vue.createVNode(_component_PgButton, {
                variant: "primary",
                "data-act": "st-save",
                onClick: save
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_statement_take")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              }),
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                onClick: _cache[12] || (_cache[12] = ($event) => f.open = false)
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_cancel")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ])
          ])) : vue.createCommentVNode("v-if", true),
          vue.createElementVNode("div", _hoisted_18$d, [
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(vue.unref(list).rows.value, (s) => {
                return vue.openBlock(), vue.createElementBlock("div", {
                  key: s.id,
                  class: "ld-note pg-box",
                  "data-statement": s.id
                }, [
                  vue.createElementVNode("div", {
                    class: "ld-note-head ld-click",
                    onClick: ($event) => shown[s.id] = !shown[s.id]
                  }, [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(s.title || vue.unref(t)("ld_statement")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      _hoisted_21$d,
                      vue.toDisplayString(s.number),
                      1
                      /* TEXT */
                    ),
                    s.redacted ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                      key: 0,
                      variant: "warning"
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_redacted")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true),
                    _cache[16] || (_cache[16] = vue.createElementVNode(
                      "span",
                      { class: "pg-grow" },
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createElementVNode(
                      "span",
                      _hoisted_22$b,
                      vue.toDisplayString(vue.unref(when)(s.createdAt)),
                      1
                      /* TEXT */
                    )
                  ], 8, _hoisted_20$d),
                  vue.createElementVNode("div", _hoisted_23$b, [
                    s.giver.charId ? (vue.openBlock(), vue.createElementBlock("span", {
                      key: 0,
                      class: "ld-click",
                      onClick: ($event) => vue.unref(go)("person", s.giver.charId)
                    }, vue.toDisplayString(s.giver.name), 9, _hoisted_24$b)) : (vue.openBlock(), vue.createElementBlock(
                      "span",
                      _hoisted_25$b,
                      vue.toDisplayString(s.giver.name),
                      1
                      /* TEXT */
                    )),
                    vue.createTextVNode(
                      " · " + vue.toDisplayString(vue.unref(t)("ld_taken_by", s.takenBy)),
                      1
                      /* TEXT */
                    ),
                    s.location ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 2 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(s.location),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  shown[s.id] ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      s.withheld ? (vue.openBlock(), vue.createElementBlock(
                        "p",
                        _hoisted_26$a,
                        vue.toDisplayString(vue.unref(t)("ld_withheld")),
                        1
                        /* TEXT */
                      )) : (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 1 },
                        [
                          s.witnessInfo ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_27$a, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_28$a,
                              vue.toDisplayString(vue.unref(t)("ld_st_witness_info")),
                              1
                              /* TEXT */
                            ),
                            vue.createTextVNode(
                              " " + vue.toDisplayString(s.witnessInfo),
                              1
                              /* TEXT */
                            )
                          ])) : vue.createCommentVNode("v-if", true),
                          s.suspectDescription ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_29$9, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_30$8,
                              vue.toDisplayString(vue.unref(t)("ld_st_suspect")),
                              1
                              /* TEXT */
                            ),
                            vue.createTextVNode(
                              " " + vue.toDisplayString(s.suspectDescription),
                              1
                              /* TEXT */
                            )
                          ])) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode(
                            "p",
                            _hoisted_31$8,
                            vue.toDisplayString(s.body),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )),
                      vue.createElementVNode("div", _hoisted_32$8, [
                        mayEdit(s) ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 0,
                          variant: "quiet",
                          onClick: ($event) => editSt(s)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_edit")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true),
                        vue.unref(can)("records_write") && !s.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 1,
                          variant: "quiet",
                          onClick: ($event) => {
                            link.id = link.id === s.id ? null : s.id;
                            link.rows = [];
                          }
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_link_to")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true),
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          onClick: ($event) => vue.unref(go)("print", { type: "statement", id: s.id })
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_print")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]),
                        s.reportId ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_33$8,
                          vue.toDisplayString(vue.unref(t)("ld_lt_report")),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true),
                        s.warrantId ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_34$8,
                          vue.toDisplayString(vue.unref(t)("ld_lt_warrant")),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true),
                        s.caseId ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_35$7,
                          vue.toDisplayString(vue.unref(t)("ld_lt_case")),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      link.id === s.id ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_36$6, [
                        vue.createElementVNode("div", _hoisted_37$6, [
                          vue.createVNode(_component_PgSwitcher, {
                            modelValue: link.type,
                            "onUpdate:modelValue": _cache[13] || (_cache[13] = ($event) => link.type = $event),
                            options: vue.unref(linkTypes),
                            "data-field": "st-ltype"
                          }, null, 8, ["modelValue", "options"]),
                          vue.withDirectives(vue.createElementVNode("input", {
                            "onUpdate:modelValue": _cache[14] || (_cache[14] = ($event) => link.q = $event),
                            class: "pg-input pg-grow",
                            type: "text",
                            placeholder: vue.unref(t)("ld_find_words"),
                            "data-field": "st-lq",
                            onKeydown: vue.withKeys(findTarget, ["enter"])
                          }, null, 40, _hoisted_38$6), [
                            [vue.vModelText, link.q]
                          ]),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            onClick: findTarget
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_find")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          })
                        ]),
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(link.rows, (r) => {
                            return vue.openBlock(), vue.createBlock(_component_PgRow, {
                              key: r.id,
                              clickable: "",
                              title: r.title || r.subject && r.subject.name || "",
                              onClick: ($event) => doLink(s, r)
                            }, {
                              actions: vue.withCtx(() => [
                                vue.createElementVNode(
                                  "span",
                                  _hoisted_39$6,
                                  vue.toDisplayString(r.number),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["title", "onClick"]);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        ))
                      ])) : vue.createCommentVNode("v-if", true)
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : vue.createCommentVNode("v-if", true)
                ], 8, _hoisted_19$d);
              }),
              128
              /* KEYED_FRAGMENT */
            )),
            !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_none")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true)
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_40$5, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[15] || (_cache[15] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$l = { class: "ld-page" };
  const _hoisted_2$k = { class: "ld-cols" };
  const _hoisted_3$k = {
    key: 0,
    class: "ld-col"
  };
  const _hoisted_4$k = { class: "pg-label" };
  const _hoisted_5$k = { class: "pg-table ld-table" };
  const _hoisted_6$j = ["data-roll"];
  const _hoisted_7$j = ["onClick"];
  const _hoisted_8$i = { class: "pg-num" };
  const _hoisted_9$i = { class: "pg-muted" };
  const _hoisted_10$i = { class: "pg-num" };
  const _hoisted_11$i = { class: "ld-r" };
  const _hoisted_12$e = { key: 0 };
  const _hoisted_13$e = {
    colspan: "4",
    class: "pg-empty"
  };
  const _hoisted_14$d = { class: "ld-col" };
  const _hoisted_15$c = { class: "pg-line" };
  const _hoisted_16$c = { class: "pg-label pg-grow" };
  const _hoisted_17$c = { class: "pg-table ld-table" };
  const _hoisted_18$c = { class: "ld-r" };
  const _hoisted_19$c = ["data-fine"];
  const _hoisted_20$c = { class: "pg-num" };
  const _hoisted_21$c = ["onClick"];
  const _hoisted_22$a = { class: "ld-r pg-num" };
  const _hoisted_23$a = { class: "pg-num" };
  const _hoisted_24$a = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_25$a = { class: "ld-r" };
  const _hoisted_26$9 = { key: 0 };
  const _hoisted_27$9 = {
    colspan: "5",
    class: "pg-empty"
  };
  const _hoisted_28$9 = {
    key: 0,
    class: "pg-line"
  };
  const _sfc_main$l = {
    __name: "JailRoll",
    setup(__props) {
      const roll = vue.ref([]);
      async function loadRoll() {
        const r = await ask("jail.roll", {});
        if (r.ok) roll.value = r.value;
      }
      const status = vue.ref("owed");
      const states = ["owed", "overdue", "paid", "void"].map((k) => ({ value: k, label: t("ld_fs_" + k) }));
      const fines = usePaged("fine.list", () => ({ status: status.value }), ["fine"]);
      vue.onMounted(() => {
        loadRoll();
        fines.load(true);
      });
      vue.watch(status, () => fines.load(true));
      vue.watch(() => S.push.n, () => {
        if (S.push.data && (S.push.data.kind === "sentence" || S.push.data.kind === "report")) loadRoll();
      });
      async function release(s) {
        if (await act("jail.release", { id: s.id }, t("ld_released_done"))) loadRoll();
      }
      async function transfer(s) {
        if (await act("sentence.mark", { id: s.id, status: "transferred" }, t("ld_transferred_done"))) loadRoll();
      }
      async function collect(f) {
        if (await act("fine.collect", { id: f.id }, t("ld_fine_collected"))) fines.load(true);
      }
      async function voidFine(f) {
        if (await act("fine.void", { id: f.id, reason: "" }, t("ld_fine_voided"))) fines.load(true);
      }
      const casebook = () => S.hello && S.hello.mode === "casebook";
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$l, [
          vue.createElementVNode("div", _hoisted_2$k, [
            !casebook() ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_3$k, [
              vue.createElementVNode(
                "h2",
                _hoisted_4$k,
                vue.toDisplayString(vue.unref(t)("ld_tab_roll")),
                1
                /* TEXT */
              ),
              vue.createElementVNode("table", _hoisted_5$k, [
                vue.createElementVNode("thead", null, [
                  vue.createElementVNode("tr", null, [
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_col_name")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_sentence")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_release")),
                      1
                      /* TEXT */
                    ),
                    _cache[2] || (_cache[2] = vue.createElementVNode(
                      "th",
                      null,
                      null,
                      -1
                      /* HOISTED */
                    ))
                  ])
                ]),
                vue.createElementVNode("tbody", null, [
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(roll.value, (s) => {
                      return vue.openBlock(), vue.createElementBlock("tr", {
                        key: s.id,
                        "data-roll": s.id
                      }, [
                        vue.createElementVNode("td", {
                          class: vue.normalizeClass({ "ld-click": s.charId }),
                          onClick: ($event) => s.charId && vue.unref(go)("person", s.charId)
                        }, [
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(s.name),
                            1
                            /* TEXT */
                          )
                        ], 10, _hoisted_7$j),
                        vue.createElementVNode("td", _hoisted_8$i, [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_days_n", s.days)) + " ",
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "span",
                            _hoisted_9$i,
                            "(" + vue.toDisplayString(vue.unref(t)("ld_minutes_n", s.minutes)) + ")",
                            1
                            /* TEXT */
                          ),
                          vue.createVNode(_component_PgPill, {
                            variant: vue.unref(tone)(s.status)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_ss_" + s.status)),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["variant"])
                        ]),
                        vue.createElementVNode(
                          "td",
                          _hoisted_10$i,
                          vue.toDisplayString(s.releaseAt ? vue.unref(when)(s.releaseAt) : s.bond ? vue.unref(t)("ld_bond", vue.unref(money)(s.bond)) : ""),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("td", _hoisted_11$i, [
                          vue.unref(can)("jail") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                            key: 0,
                            variant: "quiet",
                            "data-act": "jr-release-" + s.id,
                            onClick: ($event) => release(s)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_release_now")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["data-act", "onClick"])) : vue.createCommentVNode("v-if", true),
                          vue.unref(can)("jail") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                            key: 1,
                            variant: "quiet",
                            "data-act": "jr-transfer-" + s.id,
                            onClick: ($event) => transfer(s)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_transfer")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["data-act", "onClick"])) : vue.createCommentVNode("v-if", true)
                        ])
                      ], 8, _hoisted_6$j);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  !roll.value.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_12$e, [
                    vue.createElementVNode(
                      "td",
                      _hoisted_13$e,
                      vue.toDisplayString(vue.unref(t)("ld_roll_empty")),
                      1
                      /* TEXT */
                    )
                  ])) : vue.createCommentVNode("v-if", true)
                ])
              ])
            ])) : vue.createCommentVNode("v-if", true),
            vue.createElementVNode("div", _hoisted_14$d, [
              vue.createElementVNode("div", _hoisted_15$c, [
                vue.createElementVNode(
                  "h2",
                  _hoisted_16$c,
                  vue.toDisplayString(vue.unref(t)("ld_fines")),
                  1
                  /* TEXT */
                ),
                vue.createVNode(_component_PgSwitcher, {
                  modelValue: status.value,
                  "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => status.value = $event),
                  options: vue.unref(states),
                  "data-field": "jr-fstatus"
                }, null, 8, ["modelValue", "options"])
              ]),
              vue.createElementVNode("table", _hoisted_17$c, [
                vue.createElementVNode("thead", null, [
                  vue.createElementVNode("tr", null, [
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_col_number")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_col_name")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      _hoisted_18$c,
                      vue.toDisplayString(vue.unref(t)("ld_amount")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_due")),
                      1
                      /* TEXT */
                    ),
                    _cache[3] || (_cache[3] = vue.createElementVNode(
                      "th",
                      null,
                      null,
                      -1
                      /* HOISTED */
                    ))
                  ])
                ]),
                vue.createElementVNode("tbody", null, [
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(vue.unref(fines).rows.value, (f) => {
                      return vue.openBlock(), vue.createElementBlock("tr", {
                        key: f.id,
                        "data-fine": f.id
                      }, [
                        vue.createElementVNode(
                          "td",
                          _hoisted_20$c,
                          vue.toDisplayString(f.number),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("td", {
                          class: vue.normalizeClass({ "ld-click": f.charId }),
                          onClick: ($event) => f.charId && vue.unref(go)("person", f.charId)
                        }, vue.toDisplayString(f.name), 11, _hoisted_21$c),
                        vue.createElementVNode(
                          "td",
                          _hoisted_22$a,
                          vue.toDisplayString(vue.unref(money)(f.amount - f.paid)),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("td", _hoisted_23$a, [
                          vue.createTextVNode(
                            vue.toDisplayString(f.status === "paid" ? vue.unref(when)(f.paidAt, true) : vue.unref(when)(f.dueAt, true)) + " ",
                            1
                            /* TEXT */
                          ),
                          f.status === "paid" ? (vue.openBlock(), vue.createElementBlock(
                            "span",
                            _hoisted_24$a,
                            vue.toDisplayString(f.credited ? vue.unref(t)("ld_to_account", f.account) : vue.unref(t)("ld_kept")),
                            1
                            /* TEXT */
                          )) : vue.createCommentVNode("v-if", true)
                        ]),
                        vue.createElementVNode("td", _hoisted_25$a, [
                          vue.unref(can)("fine") && (f.status === "owed" || f.status === "overdue") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                            key: 0,
                            variant: "quiet",
                            onClick: ($event) => collect(f)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_collect")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true),
                          vue.unref(can)("records_delete") && f.status !== "paid" && f.status !== "void" ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                            key: 1,
                            variant: "quiet",
                            onClick: ($event) => voidFine(f)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_void")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true)
                        ])
                      ], 8, _hoisted_19$c);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  !vue.unref(fines).rows.value.length && !vue.unref(fines).busy.value ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_26$9, [
                    vue.createElementVNode(
                      "td",
                      _hoisted_27$9,
                      vue.toDisplayString(vue.unref(t)("ld_none")),
                      1
                      /* TEXT */
                    )
                  ])) : vue.createCommentVNode("v-if", true)
                ])
              ]),
              vue.unref(fines).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_28$9, [
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: _cache[1] || (_cache[1] = ($event) => vue.unref(fines).load(false))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_more")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })
              ])) : vue.createCommentVNode("v-if", true)
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$k = { class: "ld-page" };
  const _hoisted_2$j = { class: "pg-line ld-toolbar ld-wrap" };
  const _hoisted_3$j = ["placeholder"];
  const _hoisted_4$j = { class: "pg-label" };
  const _hoisted_5$j = {
    key: 0,
    class: "ld-sheet pg-stack",
    "data-panel": "categories"
  };
  const _hoisted_6$i = { class: "ld-line" };
  const _hoisted_7$i = { class: "pg-table ld-table" };
  const _hoisted_8$h = ["data-class"];
  const _hoisted_9$h = { class: "ld-cat-tag" };
  const _hoisted_10$h = { class: "pg-muted ld-small" };
  const _hoisted_11$h = { class: "ld-r ld-nowrap" };
  const _hoisted_12$d = ["disabled", "title", "aria-label", "onClick"];
  const _hoisted_13$d = ["disabled", "title", "aria-label", "onClick"];
  const _hoisted_14$c = {
    key: 0,
    class: "pg-stack",
    "data-class-form": ""
  };
  const _hoisted_15$b = { class: "ld-two" };
  const _hoisted_16$b = { class: "pg-line" };
  const _hoisted_17$b = { class: "pg-label" };
  const _hoisted_18$b = { class: "pg-line ld-check" };
  const _hoisted_19$b = { class: "pg-line" };
  const _hoisted_20$b = {
    key: 1,
    class: "pg-line"
  };
  const _hoisted_21$b = {
    key: 1,
    class: "ld-sheet pg-stack",
    "data-panel": "modifiers"
  };
  const _hoisted_22$9 = { class: "ld-line" };
  const _hoisted_23$9 = {
    key: 0,
    class: "pg-table ld-table"
  };
  const _hoisted_24$9 = ["data-modifier"];
  const _hoisted_25$9 = { class: "pg-muted ld-small" };
  const _hoisted_26$8 = { class: "ld-nowrap pg-num" };
  const _hoisted_27$8 = { class: "ld-r ld-nowrap" };
  const _hoisted_28$8 = {
    key: 2,
    class: "pg-stack",
    "data-modifier-form": ""
  };
  const _hoisted_29$8 = { class: "ld-two" };
  const _hoisted_30$7 = { class: "pg-line" };
  const _hoisted_31$7 = { class: "pg-label" };
  const _hoisted_32$7 = { class: "ld-two" };
  const _hoisted_33$7 = { class: "pg-field" };
  const _hoisted_34$7 = { class: "pg-label" };
  const _hoisted_35$6 = { class: "pg-line" };
  const _hoisted_36$5 = {
    key: 3,
    class: "pg-line"
  };
  const _hoisted_37$5 = {
    key: 2,
    class: "ld-sheet pg-stack",
    "data-panel": "import"
  };
  const _hoisted_38$5 = { class: "ld-line" };
  const _hoisted_39$5 = { class: "ld-two" };
  const _hoisted_40$4 = { class: "pg-line" };
  const _hoisted_41$4 = {
    key: 0,
    class: "ld-import-out",
    "data-import-result": ""
  };
  const _hoisted_42$4 = { key: 0 };
  const _hoisted_43$4 = { class: "pg-num" };
  const _hoisted_44$3 = { key: 1 };
  const _hoisted_45$3 = {
    key: 2,
    class: "pg-num"
  };
  const _hoisted_46$3 = { key: 3 };
  const _hoisted_47$3 = { key: 4 };
  const _hoisted_48$3 = { class: "pg-label ld-gap" };
  const _hoisted_49$3 = {
    key: 3,
    class: "ld-sheet pg-stack",
    "data-statute-form": ""
  };
  const _hoisted_50$3 = { class: "ld-two" };
  const _hoisted_51$3 = { class: "ld-two" };
  const _hoisted_52$2 = { class: "pg-line" };
  const _hoisted_53$2 = { class: "pg-label" };
  const _hoisted_54$2 = { class: "ld-four" };
  const _hoisted_55$2 = { class: "pg-line ld-check" };
  const _hoisted_56$2 = { class: "pg-line ld-check" };
  const _hoisted_57$2 = ["title"];
  const _hoisted_58$2 = { class: "pg-field" };
  const _hoisted_59$1 = { class: "pg-label" };
  const _hoisted_60 = { class: "pg-line" };
  const _hoisted_61 = { class: "pg-table-wrap pg-grow" };
  const _hoisted_62 = {
    class: "pg-table ld-table",
    "data-statute-table": ""
  };
  const _hoisted_63 = { key: 0 };
  const _hoisted_64 = { class: "ld-r" };
  const _hoisted_65 = { class: "ld-r" };
  const _hoisted_66 = { class: "ld-r" };
  const _hoisted_67 = { class: "ld-r" };
  const _hoisted_68 = ["data-group"];
  const _hoisted_69 = { colspan: "7" };
  const _hoisted_70 = { class: "pg-muted ld-small pg-num" };
  const _hoisted_71 = ["data-statute"];
  const _hoisted_72 = { class: "pg-num" };
  const _hoisted_73 = ["title"];
  const _hoisted_74 = {
    key: 0,
    class: "ld-r",
    colspan: "2"
  };
  const _hoisted_75 = ["title"];
  const _hoisted_76 = { class: "ld-r pg-num" };
  const _hoisted_77 = { class: "ld-r pg-num" };
  const _hoisted_78 = { class: "ld-r pg-num" };
  const _hoisted_79 = { class: "ld-r pg-num" };
  const _hoisted_80 = { class: "ld-r ld-nowrap" };
  const _hoisted_81 = { key: 1 };
  const _hoisted_82 = ["data-statute"];
  const _hoisted_83 = { class: "pg-num" };
  const _hoisted_84 = ["title"];
  const _hoisted_85 = { class: "ld-cat-tag" };
  const _hoisted_86 = {
    key: 0,
    class: "ld-r",
    colspan: "2"
  };
  const _hoisted_87 = ["title"];
  const _hoisted_88 = { class: "ld-r pg-num" };
  const _hoisted_89 = { class: "ld-r pg-num" };
  const _hoisted_90 = { class: "ld-r pg-num" };
  const _hoisted_91 = { class: "ld-r pg-num" };
  const _hoisted_92 = { class: "ld-r ld-nowrap" };
  const _hoisted_93 = { class: "pg-label ld-defences" };
  const _hoisted_94 = {
    class: "pg-table ld-table",
    "data-defences": ""
  };
  const _hoisted_95 = ["data-statute"];
  const _hoisted_96 = { class: "pg-num" };
  const _hoisted_97 = { class: "pg-muted ld-small" };
  const _hoisted_98 = { class: "ld-cat-tag" };
  const _hoisted_99 = { class: "ld-r ld-nowrap" };
  const _sfc_main$k = {
    __name: "Statutes",
    setup(__props) {
      const rows = vue.ref([]);
      const classes = vue.ref([]);
      const modifiers = vue.ref([]);
      const q = vue.ref("");
      const showArchived = vue.ref("no");
      const sortBy = vue.ref("category");
      const panel = vue.ref("");
      const f = vue.reactive({
        open: false,
        isNew: false,
        code: "",
        title: "",
        category: "",
        class: "misdemeanour",
        daysMin: 0,
        daysMax: 0,
        fineMin: 0,
        fineMax: 0,
        bond: 0,
        noBail: false,
        bounty: 0,
        decision: false,
        description: "",
        active: true
      });
      const cf = vue.reactive({ open: false, isNew: false, id: "", label: "", colour: "plain", chargeable: true });
      const mf = vue.reactive({ open: false, isNew: false, id: "", label: "", kind: "percent", days: 100, fine: 100, description: "" });
      const imp = vue.reactive({ from: "", modifiers: "", result: null, busy: false });
      const yesno = [{ value: "no", label: t("ld_in_force") }, { value: "yes", label: t("ld_with_archived") }];
      const sorts = ["category", "code", "name", "time"].map((k) => ({ value: k, label: t("ld_sort_" + k) }));
      const colours = COLOURS.map((c) => ({ value: c, label: t("ld_tone_" + c) }));
      const kinds = [{ value: "percent", label: t("ld_mod_percent") }, { value: "fixed", label: t("ld_mod_fixed") }];
      const classOpts = vue.computed(() => classes.value.filter((c) => !c.archived || c.id === f.class).map((c) => ({ value: c.id, label: c.label })));
      async function load() {
        const [a, b] = await Promise.all([ask("statute.list", { all: true }), ask("statute.book", { all: true })]);
        if (a.ok) rows.value = a.value;
        if (b.ok && b.value) {
          classes.value = b.value.classes || [];
          modifiers.value = b.value.modifiers || [];
        }
        if (S.hello) {
          S.hello.statutes = rows.value.filter((s) => !s.archived);
          S.hello.classes = classes.value.filter((c) => !c.archived);
          S.hello.modifiers = modifiers.value.filter((m) => !m.archived);
        }
      }
      vue.onMounted(load);
      const shown = vue.computed(() => {
        const w = q.value.trim().toLowerCase();
        return rows.value.filter((s) => (showArchived.value === "yes" || !s.archived) && (!w || s.code.toLowerCase().startsWith(w) || s.title.toLowerCase().includes(w)));
      });
      const charges = vue.computed(() => shown.value.filter((s) => chargeable(s.class)));
      const defences = vue.computed(() => sortStatutes(shown.value.filter((s) => !chargeable(s.class)), sortBy.value === "category" ? "code" : sortBy.value));
      const groups = vue.computed(() => groupStatutes(charges.value));
      const flat = vue.computed(() => sortStatutes(charges.value, sortBy.value));
      function toggle(name) {
        panel.value = panel.value === name ? "" : name;
      }
      function edit(s) {
        const first = (classes.value.find((c) => !c.archived && c.chargeable) || { id: "misdemeanour" }).id;
        Object.assign(f, s ? Object.assign({}, s, { open: true, isNew: false }) : {
          open: true,
          isNew: true,
          code: "",
          title: "",
          category: "",
          class: first,
          daysMin: 0,
          daysMax: 0,
          fineMin: 0,
          fineMax: 0,
          bond: 0,
          noBail: false,
          bounty: 0,
          decision: false,
          description: "",
          active: true
        });
      }
      async function save() {
        const v = await act("statute.save", Object.assign({}, f), t("ld_saved"));
        if (v) {
          f.open = false;
          load();
        }
      }
      async function archive(s, restore) {
        if (await act("statute.archive", { code: s.code, restore })) load();
      }
      async function reset(s) {
        if (await act("statute.reset", { code: s.code }, t("ld_reset_done"))) load();
      }
      function editClass(c) {
        Object.assign(cf, c ? { open: true, isNew: false, id: c.id, label: c.label, colour: c.colour, chargeable: c.chargeable } : { open: true, isNew: true, id: "", label: "", colour: "plain", chargeable: true });
      }
      async function saveClass() {
        if (await act("statute.class.save", Object.assign({}, cf), t("ld_saved"))) {
          cf.open = false;
          load();
        }
      }
      async function moveClass(c, dir) {
        if (await act("statute.class.move", { id: c.id, dir })) load();
      }
      async function archiveClass(c, restore) {
        if (await act("statute.class.archive", { id: c.id, restore })) load();
      }
      const toneOf = (colour) => "ld-cat ld-cat--" + (COLOURS.includes(colour) ? colour : "plain");
      function editMod(m) {
        Object.assign(mf, m ? { open: true, isNew: false, id: m.id, label: m.label, kind: m.kind, days: m.days, fine: m.fine, description: m.description } : { open: true, isNew: true, id: "", label: "", kind: "percent", days: 100, fine: 100, description: "" });
      }
      async function saveMod() {
        if (await act("statute.modifier.save", Object.assign({}, mf), t("ld_saved"))) {
          mf.open = false;
          load();
        }
      }
      async function archiveMod(m, restore) {
        if (await act("statute.modifier.archive", { id: m.id, restore })) load();
      }
      async function runImport(dry) {
        if (imp.busy) return;
        imp.busy = true;
        const v = await act("statute.import", { from: imp.from, modifiers: imp.modifiers, dry }, dry ? null : t("ld_import_done"));
        imp.busy = false;
        if (v) {
          imp.result = v;
          if (!dry) load();
        }
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$k, [
          vue.createElementVNode("div", _hoisted_2$j, [
            vue.createVNode(_component_PgButton, {
              variant: "primary",
              "data-act": "sa-new",
              onClick: _cache[0] || (_cache[0] = ($event) => edit(null))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_statute_new")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }),
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_statute_q_ph"),
              "data-field": "sa-q"
            }, null, 8, _hoisted_3$j), [
              [vue.vModelText, q.value]
            ]),
            vue.createElementVNode(
              "span",
              _hoisted_4$j,
              vue.toDisplayString(vue.unref(t)("ld_sort")),
              1
              /* TEXT */
            ),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: sortBy.value,
              "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => sortBy.value = $event),
              options: vue.unref(sorts),
              "data-field": "sa-sort"
            }, null, 8, ["modelValue", "options"]),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: showArchived.value,
              "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => showArchived.value = $event),
              options: yesno,
              "data-field": "sa-arch"
            }, null, 8, ["modelValue"]),
            vue.createVNode(_component_PgButton, {
              variant: panel.value === "categories" ? "primary" : "quiet",
              "data-act": "sa-cats",
              onClick: _cache[4] || (_cache[4] = ($event) => toggle("categories"))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_categories")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["variant"]),
            vue.createVNode(_component_PgButton, {
              variant: panel.value === "modifiers" ? "primary" : "quiet",
              "data-act": "sa-mods",
              onClick: _cache[5] || (_cache[5] = ($event) => toggle("modifiers"))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_modifiers")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["variant"]),
            vue.createVNode(_component_PgButton, {
              variant: panel.value === "import" ? "primary" : "quiet",
              "data-act": "sa-import",
              onClick: _cache[6] || (_cache[6] = ($event) => toggle("import"))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_import")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["variant"])
          ]),
          vue.createCommentVNode(" the categories "),
          panel.value === "categories" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_5$j, [
            vue.createElementVNode(
              "p",
              _hoisted_6$i,
              vue.toDisplayString(vue.unref(t)("ld_categories_help")),
              1
              /* TEXT */
            ),
            vue.createElementVNode("table", _hoisted_7$i, [
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(classes.value, (c, i) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: c.id,
                      class: vue.normalizeClass([toneOf(c.colour), "ld-cat-row", { "is-dim": c.archived }]),
                      "data-class": c.id
                    }, [
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_9$h,
                          vue.toDisplayString(c.label),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode("td", _hoisted_10$h, [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_tone_" + c.colour)),
                          1
                          /* TEXT */
                        ),
                        !c.chargeable ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · " + vue.toDisplayString(vue.unref(t)("ld_not_chargeable")),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode("td", _hoisted_11$h, [
                        vue.createElementVNode("button", {
                          type: "button",
                          class: "ld-step",
                          disabled: i === 0,
                          title: vue.unref(t)("ld_cat_up"),
                          "aria-label": vue.unref(t)("ld_cat_up"),
                          onClick: ($event) => moveClass(c, "up")
                        }, "▲", 8, _hoisted_12$d),
                        vue.createElementVNode("button", {
                          type: "button",
                          class: "ld-step",
                          disabled: i === classes.value.length - 1,
                          title: vue.unref(t)("ld_cat_down"),
                          "aria-label": vue.unref(t)("ld_cat_down"),
                          onClick: ($event) => moveClass(c, "down")
                        }, "▼", 8, _hoisted_13$d),
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          onClick: ($event) => editClass(c)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_edit")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]),
                        !c.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 0,
                          variant: "quiet",
                          onClick: ($event) => archiveClass(c, false)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_archive")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 1,
                          variant: "quiet",
                          onClick: ($event) => archiveClass(c, true)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_restore")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]))
                      ])
                    ], 10, _hoisted_8$h);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ])
            ]),
            cf.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_14$c, [
              vue.createElementVNode("div", _hoisted_15$b, [
                vue.createVNode(_component_PgInput, {
                  modelValue: cf.label,
                  "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => cf.label = $event),
                  label: vue.unref(t)("ld_cat_label"),
                  "data-field": "cat-label"
                }, null, 8, ["modelValue", "label"]),
                vue.createElementVNode("div", _hoisted_16$b, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_17$b,
                    vue.toDisplayString(vue.unref(t)("ld_cat_colour")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    {
                      class: vue.normalizeClass(toneOf(cf.colour))
                    },
                    _cache[38] || (_cache[38] = [
                      vue.createElementVNode(
                        "span",
                        { class: "ld-swatch" },
                        null,
                        -1
                        /* HOISTED */
                      )
                    ]),
                    2
                    /* CLASS */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: cf.colour,
                    "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => cf.colour = $event),
                    options: vue.unref(colours),
                    "data-field": "cat-colour"
                  }, null, 8, ["modelValue", "options"])
                ])
              ]),
              vue.createElementVNode("label", _hoisted_18$b, [
                vue.withDirectives(vue.createElementVNode(
                  "input",
                  {
                    "onUpdate:modelValue": _cache[9] || (_cache[9] = ($event) => cf.chargeable = $event),
                    type: "checkbox",
                    "data-field": "cat-charge"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ), [
                  [vue.vModelCheckbox, cf.chargeable]
                ]),
                vue.createTextVNode(
                  " " + vue.toDisplayString(vue.unref(t)("ld_cat_chargeable")),
                  1
                  /* TEXT */
                )
              ]),
              vue.createElementVNode("div", _hoisted_19$b, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "cat-save",
                  onClick: saveClass
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_save")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: _cache[10] || (_cache[10] = ($event) => cf.open = false)
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_cancel")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })
              ])
            ])) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_20$b, [
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                "data-act": "cat-new",
                onClick: _cache[11] || (_cache[11] = ($event) => editClass(null))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_category_new")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ]))
          ])) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" the modifiers "),
          panel.value === "modifiers" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_21$b, [
            vue.createElementVNode(
              "p",
              _hoisted_22$9,
              vue.toDisplayString(vue.unref(t)("ld_modifiers_help")),
              1
              /* TEXT */
            ),
            modifiers.value.length ? (vue.openBlock(), vue.createElementBlock("table", _hoisted_23$9, [
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(modifiers.value, (m) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: m.id,
                      class: vue.normalizeClass({ "is-dim": m.archived }),
                      "data-modifier": m.id
                    }, [
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(m.label),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "div",
                          _hoisted_25$9,
                          vue.toDisplayString(m.description),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode(
                        "td",
                        _hoisted_26$8,
                        vue.toDisplayString(vue.unref(modDesc)(m)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", _hoisted_27$8, [
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          onClick: ($event) => editMod(m)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_edit")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]),
                        !m.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 0,
                          variant: "quiet",
                          onClick: ($event) => archiveMod(m, false)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_archive")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 1,
                          variant: "quiet",
                          onClick: ($event) => archiveMod(m, true)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_restore")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]))
                      ])
                    ], 10, _hoisted_24$9);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ])
            ])) : (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_no_modifiers")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })),
            mf.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_28$8, [
              vue.createElementVNode("div", _hoisted_29$8, [
                vue.createVNode(_component_PgInput, {
                  modelValue: mf.label,
                  "onUpdate:modelValue": _cache[12] || (_cache[12] = ($event) => mf.label = $event),
                  label: vue.unref(t)("ld_cat_label"),
                  "data-field": "mod-label"
                }, null, 8, ["modelValue", "label"]),
                vue.createElementVNode("div", _hoisted_30$7, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_31$7,
                    vue.toDisplayString(vue.unref(t)("ld_mod_kind")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: mf.kind,
                    "onUpdate:modelValue": _cache[13] || (_cache[13] = ($event) => mf.kind = $event),
                    options: kinds,
                    "data-field": "mod-kind"
                  }, null, 8, ["modelValue"])
                ])
              ]),
              vue.createElementVNode("div", _hoisted_32$7, [
                vue.createVNode(_component_PgInput, {
                  modelValue: mf.days,
                  "onUpdate:modelValue": _cache[14] || (_cache[14] = ($event) => mf.days = $event),
                  type: "number",
                  min: "0",
                  label: vue.unref(t)(mf.kind === "fixed" ? "ld_mod_days_add" : "ld_mod_days_pct"),
                  "data-field": "mod-days"
                }, null, 8, ["modelValue", "label"]),
                vue.createVNode(_component_PgInput, {
                  modelValue: mf.fine,
                  "onUpdate:modelValue": _cache[15] || (_cache[15] = ($event) => mf.fine = $event),
                  type: "number",
                  min: "0",
                  label: vue.unref(t)(mf.kind === "fixed" ? "ld_mod_fine_add" : "ld_mod_fine_pct"),
                  "data-field": "mod-fine"
                }, null, 8, ["modelValue", "label"])
              ]),
              vue.createElementVNode("label", _hoisted_33$7, [
                vue.createElementVNode(
                  "span",
                  _hoisted_34$7,
                  vue.toDisplayString(vue.unref(t)("ld_description")),
                  1
                  /* TEXT */
                ),
                vue.withDirectives(vue.createElementVNode(
                  "textarea",
                  {
                    "onUpdate:modelValue": _cache[16] || (_cache[16] = ($event) => mf.description = $event),
                    class: "pg-input ld-text",
                    rows: "2",
                    "data-field": "mod-desc"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ), [
                  [vue.vModelText, mf.description]
                ])
              ]),
              vue.createElementVNode("div", _hoisted_35$6, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "mod-save",
                  onClick: saveMod
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_save")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: _cache[17] || (_cache[17] = ($event) => mf.open = false)
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_cancel")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })
              ])
            ])) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_36$5, [
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                "data-act": "mod-new",
                onClick: _cache[18] || (_cache[18] = ($event) => editMod(null))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_modifier_new")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ]))
          ])) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" importing a penal code "),
          panel.value === "import" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_37$5, [
            vue.createElementVNode(
              "p",
              _hoisted_38$5,
              vue.toDisplayString(vue.unref(t)("ld_import_help")),
              1
              /* TEXT */
            ),
            vue.createElementVNode("div", _hoisted_39$5, [
              vue.createVNode(_component_PgInput, {
                modelValue: imp.from,
                "onUpdate:modelValue": _cache[19] || (_cache[19] = ($event) => imp.from = $event),
                label: vue.unref(t)("ld_import_from"),
                placeholder: vue.unref(t)("ld_import_ph"),
                "data-field": "imp-from"
              }, null, 8, ["modelValue", "label", "placeholder"]),
              vue.createVNode(_component_PgInput, {
                modelValue: imp.modifiers,
                "onUpdate:modelValue": _cache[20] || (_cache[20] = ($event) => imp.modifiers = $event),
                label: vue.unref(t)("ld_import_mods"),
                placeholder: vue.unref(t)("ld_import_ph"),
                "data-field": "imp-mods"
              }, null, 8, ["modelValue", "label", "placeholder"])
            ]),
            vue.createElementVNode("div", _hoisted_40$4, [
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                disabled: imp.busy || !imp.from,
                "data-act": "imp-check",
                onClick: _cache[21] || (_cache[21] = ($event) => runImport(true))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_import_check")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              }, 8, ["disabled"]),
              vue.createVNode(_component_PgButton, {
                variant: "primary",
                disabled: imp.busy || !imp.from,
                "data-act": "imp-run",
                onClick: _cache[22] || (_cache[22] = ($event) => runImport(false))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_import_run")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              }, 8, ["disabled"])
            ]),
            imp.result ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_41$4, [
              imp.result.dry ? (vue.openBlock(), vue.createElementBlock(
                "b",
                _hoisted_42$4,
                vue.toDisplayString(vue.unref(t)("ld_import_dry")),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode(
                "span",
                _hoisted_43$4,
                vue.toDisplayString(vue.unref(t)("ld_import_result", imp.result.total, imp.result.added.length, imp.result.updated.length, imp.result.unchanged)),
                1
                /* TEXT */
              ),
              imp.result.classes.length ? (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_44$3,
                vue.toDisplayString(vue.unref(t)("ld_import_cats", imp.result.classes.join(", "))),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              imp.result.modifiers.added.length + imp.result.modifiers.updated.length + imp.result.modifiers.unchanged ? (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_45$3,
                vue.toDisplayString(vue.unref(t)("ld_import_mods_res", imp.result.modifiers.added.length, imp.result.modifiers.updated.length, imp.result.modifiers.unchanged)),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              imp.result.archived.length ? (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_46$3,
                vue.toDisplayString(vue.unref(t)("ld_import_archived", imp.result.archived.join(", "))),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              imp.result.kept.length ? (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_47$3,
                vue.toDisplayString(vue.unref(t)("ld_import_kept", imp.result.kept.join(", "))),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              imp.result.notes.length ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 5 },
                [
                  vue.createElementVNode(
                    "span",
                    _hoisted_48$3,
                    vue.toDisplayString(vue.unref(t)("ld_import_notes")),
                    1
                    /* TEXT */
                  ),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(imp.result.notes, (n, i) => {
                      return vue.openBlock(), vue.createElementBlock(
                        "span",
                        {
                          key: i,
                          class: "ld-warn"
                        },
                        vue.toDisplayString(n),
                        1
                        /* TEXT */
                      );
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  ))
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true)
            ])) : vue.createCommentVNode("v-if", true)
          ])) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" one law "),
          f.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_49$3, [
            vue.createElementVNode("div", _hoisted_50$3, [
              vue.createVNode(_component_PgInput, {
                modelValue: f.code,
                "onUpdate:modelValue": _cache[23] || (_cache[23] = ($event) => f.code = $event),
                label: vue.unref(t)("ld_code"),
                disabled: !f.isNew,
                "data-field": "sa-code"
              }, null, 8, ["modelValue", "label", "disabled"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.title,
                "onUpdate:modelValue": _cache[24] || (_cache[24] = ($event) => f.title = $event),
                label: vue.unref(t)("ld_col_title"),
                "data-field": "sa-title"
              }, null, 8, ["modelValue", "label"])
            ]),
            vue.createElementVNode("div", _hoisted_51$3, [
              vue.createElementVNode("div", _hoisted_52$2, [
                vue.createElementVNode(
                  "span",
                  _hoisted_53$2,
                  vue.toDisplayString(vue.unref(t)("ld_class")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "span",
                  {
                    class: vue.normalizeClass(vue.unref(catTone)(f.class))
                  },
                  _cache[39] || (_cache[39] = [
                    vue.createElementVNode(
                      "span",
                      { class: "ld-swatch" },
                      null,
                      -1
                      /* HOISTED */
                    )
                  ]),
                  2
                  /* CLASS */
                ),
                vue.createVNode(_component_PgSwitcher, {
                  modelValue: f.class,
                  "onUpdate:modelValue": _cache[25] || (_cache[25] = ($event) => f.class = $event),
                  options: classOpts.value,
                  "data-field": "sa-class"
                }, null, 8, ["modelValue", "options"])
              ]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.category,
                "onUpdate:modelValue": _cache[26] || (_cache[26] = ($event) => f.category = $event),
                label: vue.unref(t)("ld_category"),
                "data-field": "sa-cat"
              }, null, 8, ["modelValue", "label"])
            ]),
            vue.createElementVNode("div", _hoisted_54$2, [
              vue.createVNode(_component_PgInput, {
                modelValue: f.daysMin,
                "onUpdate:modelValue": _cache[27] || (_cache[27] = ($event) => f.daysMin = $event),
                type: "number",
                min: "0",
                label: vue.unref(t)("ld_days_min"),
                "data-field": "sa-dmin"
              }, null, 8, ["modelValue", "label"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.daysMax,
                "onUpdate:modelValue": _cache[28] || (_cache[28] = ($event) => f.daysMax = $event),
                type: "number",
                min: "0",
                label: vue.unref(t)("ld_days_max"),
                "data-field": "sa-dmax"
              }, null, 8, ["modelValue", "label"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.fineMin,
                "onUpdate:modelValue": _cache[29] || (_cache[29] = ($event) => f.fineMin = $event),
                type: "number",
                min: "0",
                label: vue.unref(t)("ld_fine_min"),
                "data-field": "sa-fmin"
              }, null, 8, ["modelValue", "label"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.fineMax,
                "onUpdate:modelValue": _cache[30] || (_cache[30] = ($event) => f.fineMax = $event),
                type: "number",
                min: "0",
                label: vue.unref(t)("ld_fine_max"),
                "data-field": "sa-fmax"
              }, null, 8, ["modelValue", "label"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.bond,
                "onUpdate:modelValue": _cache[31] || (_cache[31] = ($event) => f.bond = $event),
                type: "number",
                min: "0",
                label: vue.unref(t)("ld_bond_label"),
                disabled: f.noBail,
                "data-field": "sa-bond"
              }, null, 8, ["modelValue", "label", "disabled"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.bounty,
                "onUpdate:modelValue": _cache[32] || (_cache[32] = ($event) => f.bounty = $event),
                type: "number",
                min: "0",
                label: vue.unref(t)("ld_bounty"),
                "data-field": "sa-bounty"
              }, null, 8, ["modelValue", "label"]),
              vue.createElementVNode("label", _hoisted_55$2, [
                vue.withDirectives(vue.createElementVNode(
                  "input",
                  {
                    "onUpdate:modelValue": _cache[33] || (_cache[33] = ($event) => f.noBail = $event),
                    type: "checkbox",
                    "data-field": "sa-nobail"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ), [
                  [vue.vModelCheckbox, f.noBail]
                ]),
                vue.createTextVNode(
                  " " + vue.toDisplayString(vue.unref(t)("ld_no_bail")),
                  1
                  /* TEXT */
                )
              ]),
              vue.createElementVNode("label", _hoisted_56$2, [
                vue.withDirectives(vue.createElementVNode(
                  "input",
                  {
                    "onUpdate:modelValue": _cache[34] || (_cache[34] = ($event) => f.active = $event),
                    type: "checkbox",
                    "data-field": "sa-active"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ), [
                  [vue.vModelCheckbox, f.active]
                ]),
                vue.createTextVNode(
                  " " + vue.toDisplayString(vue.unref(t)("ld_in_force")),
                  1
                  /* TEXT */
                )
              ])
            ]),
            vue.createElementVNode("label", {
              class: "pg-line ld-check",
              title: vue.unref(t)("ld_decision_tip")
            }, [
              vue.withDirectives(vue.createElementVNode(
                "input",
                {
                  "onUpdate:modelValue": _cache[35] || (_cache[35] = ($event) => f.decision = $event),
                  type: "checkbox",
                  "data-field": "sa-decision"
                },
                null,
                512
                /* NEED_PATCH */
              ), [
                [vue.vModelCheckbox, f.decision]
              ]),
              vue.createTextVNode(
                " " + vue.toDisplayString(vue.unref(t)("ld_decision")),
                1
                /* TEXT */
              )
            ], 8, _hoisted_57$2),
            vue.createElementVNode("label", _hoisted_58$2, [
              vue.createElementVNode(
                "span",
                _hoisted_59$1,
                vue.toDisplayString(vue.unref(t)("ld_description")),
                1
                /* TEXT */
              ),
              vue.withDirectives(vue.createElementVNode(
                "textarea",
                {
                  "onUpdate:modelValue": _cache[36] || (_cache[36] = ($event) => f.description = $event),
                  class: "pg-input ld-text",
                  rows: "3",
                  "data-field": "sa-desc"
                },
                null,
                512
                /* NEED_PATCH */
              ), [
                [vue.vModelText, f.description]
              ])
            ]),
            vue.createElementVNode("div", _hoisted_60, [
              vue.createVNode(_component_PgButton, {
                variant: "primary",
                "data-act": "sa-save",
                onClick: save
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_save")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              }),
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                onClick: _cache[37] || (_cache[37] = ($event) => f.open = false)
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_cancel")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ])
          ])) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" the book "),
          vue.createElementVNode("div", _hoisted_61, [
            vue.createElementVNode("table", _hoisted_62, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_code")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_title")),
                    1
                    /* TEXT */
                  ),
                  sortBy.value !== "category" ? (vue.openBlock(), vue.createElementBlock(
                    "th",
                    _hoisted_63,
                    vue.toDisplayString(vue.unref(t)("ld_class")),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true),
                  vue.createElementVNode(
                    "th",
                    _hoisted_64,
                    vue.toDisplayString(vue.unref(t)("ld_days")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    _hoisted_65,
                    vue.toDisplayString(vue.unref(t)("ld_fine")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    _hoisted_66,
                    vue.toDisplayString(vue.unref(t)("ld_bond_label")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    _hoisted_67,
                    vue.toDisplayString(vue.unref(t)("ld_bounty")),
                    1
                    /* TEXT */
                  ),
                  _cache[40] || (_cache[40] = vue.createElementVNode(
                    "th",
                    null,
                    null,
                    -1
                    /* HOISTED */
                  ))
                ])
              ]),
              sortBy.value === "category" ? (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                vue.renderList(groups.value, (g) => {
                  return vue.openBlock(), vue.createElementBlock("tbody", {
                    key: g.id,
                    "data-group": g.id
                  }, [
                    vue.createElementVNode(
                      "tr",
                      {
                        class: vue.normalizeClass([vue.unref(catTone)(g.id), "ld-cat-head"])
                      },
                      [
                        vue.createElementVNode("td", _hoisted_69, [
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(vue.unref(catLabel)(g.id)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "span",
                            _hoisted_70,
                            " · " + vue.toDisplayString(vue.unref(t)("ld_statute_n", g.rows.length)),
                            1
                            /* TEXT */
                          )
                        ])
                      ],
                      2
                      /* CLASS */
                    ),
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(g.rows, (s) => {
                        return vue.openBlock(), vue.createElementBlock("tr", {
                          key: s.code,
                          class: vue.normalizeClass([vue.unref(catTone)(s.class), "ld-cat-row", { "is-dim": s.archived || !s.active }]),
                          "data-statute": s.code
                        }, [
                          vue.createElementVNode(
                            "td",
                            _hoisted_72,
                            vue.toDisplayString(s.code),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("td", null, [
                            vue.createTextVNode(
                              vue.toDisplayString(s.title) + " ",
                              1
                              /* TEXT */
                            ),
                            s.decision ? (vue.openBlock(), vue.createElementBlock("span", {
                              key: 0,
                              class: "ld-cd",
                              title: vue.unref(t)("ld_decision_tip")
                            }, vue.toDisplayString(vue.unref(t)("ld_decision_short")), 9, _hoisted_73)) : vue.createCommentVNode("v-if", true)
                          ]),
                          s.decision && !s.daysMax && !s.fineMax ? (vue.openBlock(), vue.createElementBlock("td", _hoisted_74, [
                            vue.createElementVNode("span", {
                              class: "ld-cd",
                              title: vue.unref(t)("ld_decision_tip")
                            }, vue.toDisplayString(vue.unref(t)("ld_decision")), 9, _hoisted_75)
                          ])) : (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 1 },
                            [
                              vue.createElementVNode(
                                "td",
                                _hoisted_76,
                                vue.toDisplayString(s.daysMin) + "–" + vue.toDisplayString(s.daysMax),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode(
                                "td",
                                _hoisted_77,
                                vue.toDisplayString(vue.unref(money)(s.fineMin)) + "–" + vue.toDisplayString(vue.unref(money)(s.fineMax)),
                                1
                                /* TEXT */
                              )
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )),
                          vue.createElementVNode(
                            "td",
                            _hoisted_78,
                            vue.toDisplayString(s.noBail ? vue.unref(t)("ld_none_bail") : s.bond ? vue.unref(money)(s.bond) : ""),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            _hoisted_79,
                            vue.toDisplayString(s.bounty ? vue.unref(money)(s.bounty) : ""),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("td", _hoisted_80, [
                            vue.createVNode(_component_PgButton, {
                              variant: "quiet",
                              onClick: ($event) => edit(s)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_edit")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["onClick"]),
                            vue.createVNode(_component_PgButton, {
                              variant: "quiet",
                              onClick: ($event) => reset(s)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_reset")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["onClick"]),
                            !s.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 0,
                              variant: "quiet",
                              onClick: ($event) => archive(s, false)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_archive")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 1,
                              variant: "quiet",
                              onClick: ($event) => archive(s, true)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_restore")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["onClick"]))
                          ])
                        ], 10, _hoisted_71);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ], 8, _hoisted_68);
                }),
                128
                /* KEYED_FRAGMENT */
              )) : (vue.openBlock(), vue.createElementBlock("tbody", _hoisted_81, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(flat.value, (s) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: s.code,
                      class: vue.normalizeClass([vue.unref(catTone)(s.class), "ld-cat-row", { "is-dim": s.archived || !s.active }]),
                      "data-statute": s.code
                    }, [
                      vue.createElementVNode(
                        "td",
                        _hoisted_83,
                        vue.toDisplayString(s.code),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createTextVNode(
                          vue.toDisplayString(s.title) + " ",
                          1
                          /* TEXT */
                        ),
                        s.decision ? (vue.openBlock(), vue.createElementBlock("span", {
                          key: 0,
                          class: "ld-cd",
                          title: vue.unref(t)("ld_decision_tip")
                        }, vue.toDisplayString(vue.unref(t)("ld_decision_short")), 9, _hoisted_84)) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_85,
                          vue.toDisplayString(vue.unref(catLabel)(s.class)),
                          1
                          /* TEXT */
                        )
                      ]),
                      s.decision && !s.daysMax && !s.fineMax ? (vue.openBlock(), vue.createElementBlock("td", _hoisted_86, [
                        vue.createElementVNode("span", {
                          class: "ld-cd",
                          title: vue.unref(t)("ld_decision_tip")
                        }, vue.toDisplayString(vue.unref(t)("ld_decision")), 9, _hoisted_87)
                      ])) : (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 1 },
                        [
                          vue.createElementVNode(
                            "td",
                            _hoisted_88,
                            vue.toDisplayString(s.daysMin) + "–" + vue.toDisplayString(s.daysMax),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            _hoisted_89,
                            vue.toDisplayString(vue.unref(money)(s.fineMin)) + "–" + vue.toDisplayString(vue.unref(money)(s.fineMax)),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )),
                      vue.createElementVNode(
                        "td",
                        _hoisted_90,
                        vue.toDisplayString(s.noBail ? vue.unref(t)("ld_none_bail") : s.bond ? vue.unref(money)(s.bond) : ""),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        _hoisted_91,
                        vue.toDisplayString(s.bounty ? vue.unref(money)(s.bounty) : ""),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", _hoisted_92, [
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          onClick: ($event) => edit(s)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_edit")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]),
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          onClick: ($event) => reset(s)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_reset")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]),
                        !s.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 0,
                          variant: "quiet",
                          onClick: ($event) => archive(s, false)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_archive")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 1,
                          variant: "quiet",
                          onClick: ($event) => archive(s, true)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_restore")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]))
                      ])
                    ], 10, _hoisted_82);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ]))
            ]),
            vue.createCommentVNode(" defences and justifications: listed, never charged "),
            defences.value.length ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createElementVNode(
                  "h2",
                  _hoisted_93,
                  vue.toDisplayString(vue.unref(t)("ld_defences")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode("table", _hoisted_94, [
                  vue.createElementVNode("tbody", null, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(defences.value, (s) => {
                        return vue.openBlock(), vue.createElementBlock("tr", {
                          key: s.code,
                          class: vue.normalizeClass([vue.unref(catTone)(s.class), "ld-cat-row", { "is-dim": s.archived || !s.active }]),
                          "data-statute": s.code
                        }, [
                          vue.createElementVNode(
                            "td",
                            _hoisted_96,
                            vue.toDisplayString(s.code),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("td", null, [
                            vue.createTextVNode(
                              vue.toDisplayString(s.title),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "div",
                              _hoisted_97,
                              vue.toDisplayString(s.description),
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode("td", null, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_98,
                              vue.toDisplayString(vue.unref(catLabel)(s.class)),
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode("td", _hoisted_99, [
                            vue.createVNode(_component_PgButton, {
                              variant: "quiet",
                              onClick: ($event) => edit(s)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_edit")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["onClick"]),
                            !s.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 0,
                              variant: "quiet",
                              onClick: ($event) => archive(s, false)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_archive")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 1,
                              variant: "quiet",
                              onClick: ($event) => archive(s, true)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_restore")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["onClick"]))
                          ])
                        ], 10, _hoisted_95);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])
                ])
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ])
        ]);
      };
    }
  };
  const _hoisted_1$j = {
    key: 0,
    class: "ld-page pc-edit"
  };
  const _hoisted_2$i = { class: "pg-line pc-editbar" };
  const _hoisted_3$i = {
    key: 1,
    class: "ld-page pc",
    "data-penal-code": ""
  };
  const _hoisted_4$i = { class: "pc-top" };
  const _hoisted_5$i = { class: "pc-title" };
  const _hoisted_6$h = { class: "pg-muted pg-num" };
  const _hoisted_7$h = { class: "pg-line" };
  const _hoisted_8$g = ["placeholder"];
  const _hoisted_9$g = ["data-group"];
  const _hoisted_10$g = { class: "ld-cat-tag" };
  const _hoisted_11$g = { class: "pg-muted ld-small pg-num" };
  const _hoisted_12$c = ["data-statute"];
  const _hoisted_13$c = { class: "pc-head" };
  const _hoisted_14$b = { class: "pc-code pg-num" };
  const _hoisted_15$a = { class: "pc-name" };
  const _hoisted_16$a = ["title"];
  const _hoisted_17$a = { class: "pc-words" };
  const _hoisted_18$a = { class: "pc-terms" };
  const _hoisted_19$a = {
    key: 0,
    class: "ld-cd"
  };
  const _hoisted_20$a = { class: "pg-label" };
  const _hoisted_21$a = { class: "pg-num" };
  const _hoisted_22$8 = { class: "pg-label" };
  const _hoisted_23$8 = { class: "pg-num" };
  const _hoisted_24$8 = { class: "pg-label" };
  const _hoisted_25$8 = { class: "pg-num" };
  const _hoisted_26$7 = { key: 2 };
  const _hoisted_27$7 = { class: "pg-label" };
  const _hoisted_28$7 = { class: "pg-num" };
  const _hoisted_29$7 = {
    key: 1,
    class: "pc-group",
    "data-defences": ""
  };
  const _hoisted_30$6 = { class: "pc-cat" };
  const _hoisted_31$6 = { class: "pg-label" };
  const _hoisted_32$6 = ["data-statute"];
  const _hoisted_33$6 = { class: "pc-head" };
  const _hoisted_34$6 = { class: "pc-code pg-num" };
  const _hoisted_35$5 = { class: "pc-name" };
  const _hoisted_36$4 = { class: "pc-words" };
  const _hoisted_37$4 = {
    key: 2,
    class: "pc-group",
    "data-modifiers": ""
  };
  const _hoisted_38$4 = { class: "pc-cat" };
  const _hoisted_39$4 = { class: "pg-label" };
  const _hoisted_40$3 = { class: "pc-head" };
  const _hoisted_41$3 = { class: "pc-name" };
  const _hoisted_42$3 = { class: "pg-muted pg-num" };
  const _hoisted_43$3 = {
    key: 0,
    class: "pc-words"
  };
  const _sfc_main$j = {
    __name: "PenalCode",
    setup(__props) {
      const editing = vue.ref(false);
      const q = vue.ref("");
      const laws = vue.computed(() => S.hello && S.hello.statutes || []);
      const terms = vue.computed(() => q.value.toLowerCase().split(/\s+/).filter(Boolean));
      function hit(s) {
        if (!terms.value.length) return true;
        const text = [s.code, s.title, s.description, catLabel(s.class)].join(" ").toLowerCase();
        return terms.value.every((w) => text.includes(w));
      }
      const shown = vue.computed(() => laws.value.filter((s) => s.active !== false && !s.archived && hit(s)));
      const groups = vue.computed(() => groupStatutes(shown.value.filter((s) => chargeable(s.class))));
      const defences = vue.computed(() => shown.value.filter((s) => !chargeable(s.class)));
      const modifiers = vue.computed(() => terms.value.length ? [] : mods().filter((m) => !m.archived));
      const count = (n) => n === 1 ? t("ld_pc_one") : t("ld_statute_n", n);
      const decided = (s) => s.decision && !s.daysMax && !s.fineMax;
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return editing.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_1$j, [
          vue.createElementVNode("div", _hoisted_2$i, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "pc-back",
              onClick: _cache[0] || (_cache[0] = ($event) => editing.value = false)
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_pc_back")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ]),
          vue.createVNode(_sfc_main$k)
        ])) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_3$i, [
          vue.createElementVNode("header", _hoisted_4$i, [
            vue.createElementVNode("div", _hoisted_5$i, [
              vue.createElementVNode(
                "h2",
                null,
                vue.toDisplayString(vue.unref(t)("ld_pc_title")),
                1
                /* TEXT */
              ),
              vue.createElementVNode(
                "span",
                _hoisted_6$h,
                vue.toDisplayString(count(shown.value.length)),
                1
                /* TEXT */
              )
            ]),
            vue.createElementVNode("div", _hoisted_7$h, [
              vue.withDirectives(vue.createElementVNode("input", {
                "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => q.value = $event),
                class: "pg-input pc-q",
                type: "text",
                maxlength: "80",
                placeholder: vue.unref(t)("ld_pc_search"),
                "data-field": "pc-q"
              }, null, 8, _hoisted_8$g), [
                [vue.vModelText, q.value]
              ]),
              q.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                key: 0,
                variant: "quiet",
                "data-act": "pc-clear",
                onClick: _cache[2] || (_cache[2] = ($event) => q.value = "")
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_sop_clear")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })) : vue.createCommentVNode("v-if", true),
              vue.unref(can)("admin") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                key: 1,
                variant: "primary",
                "data-act": "pc-edit",
                onClick: _cache[3] || (_cache[3] = ($event) => editing.value = true)
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_pc_edit")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })) : vue.createCommentVNode("v-if", true)
            ])
          ]),
          !shown.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_pc_none")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : vue.createCommentVNode("v-if", true),
          (vue.openBlock(true), vue.createElementBlock(
            vue.Fragment,
            null,
            vue.renderList(groups.value, (g) => {
              return vue.openBlock(), vue.createElementBlock("section", {
                key: g.id,
                class: "pc-group",
                "data-group": g.id
              }, [
                vue.createElementVNode(
                  "h3",
                  {
                    class: vue.normalizeClass([vue.unref(catTone)(g.id), "pc-cat"])
                  },
                  [
                    vue.createElementVNode(
                      "span",
                      _hoisted_10$g,
                      vue.toDisplayString(vue.unref(catLabel)(g.id)),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      _hoisted_11$g,
                      vue.toDisplayString(count(g.rows.length)),
                      1
                      /* TEXT */
                    )
                  ],
                  2
                  /* CLASS */
                ),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(g.rows, (s) => {
                    return vue.openBlock(), vue.createElementBlock("article", {
                      key: s.code,
                      class: vue.normalizeClass([vue.unref(catTone)(s.class), "pc-law"]),
                      "data-statute": s.code
                    }, [
                      vue.createElementVNode("div", _hoisted_13$c, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_14$b,
                          vue.toDisplayString(s.code),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "b",
                          _hoisted_15$a,
                          vue.toDisplayString(s.title),
                          1
                          /* TEXT */
                        ),
                        s.decision ? (vue.openBlock(), vue.createElementBlock("span", {
                          key: 0,
                          class: "ld-cd",
                          title: vue.unref(t)("ld_decision_tip")
                        }, vue.toDisplayString(vue.unref(t)("ld_decision_short")), 9, _hoisted_16$a)) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode(
                        "p",
                        _hoisted_17$a,
                        vue.toDisplayString(s.description || vue.unref(t)("ld_pc_nowords")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_18$a, [
                        decided(s) ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_19$a,
                          vue.toDisplayString(vue.unref(t)("ld_decision")),
                          1
                          /* TEXT */
                        )) : (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 1 },
                          [
                            vue.createElementVNode("span", null, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_20$a,
                                vue.toDisplayString(vue.unref(t)("ld_days")),
                                1
                                /* TEXT */
                              ),
                              _cache[4] || (_cache[4] = vue.createTextVNode()),
                              vue.createElementVNode(
                                "span",
                                _hoisted_21$a,
                                vue.toDisplayString(s.daysMin) + "–" + vue.toDisplayString(s.daysMax),
                                1
                                /* TEXT */
                              )
                            ]),
                            vue.createElementVNode("span", null, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_22$8,
                                vue.toDisplayString(vue.unref(t)("ld_fine")),
                                1
                                /* TEXT */
                              ),
                              _cache[5] || (_cache[5] = vue.createTextVNode()),
                              vue.createElementVNode(
                                "span",
                                _hoisted_23$8,
                                vue.toDisplayString(vue.unref(money)(s.fineMin)) + "–" + vue.toDisplayString(vue.unref(money)(s.fineMax)),
                                1
                                /* TEXT */
                              )
                            ])
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )),
                        vue.createElementVNode("span", null, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_24$8,
                            vue.toDisplayString(vue.unref(t)("ld_bond_label")),
                            1
                            /* TEXT */
                          ),
                          _cache[6] || (_cache[6] = vue.createTextVNode()),
                          vue.createElementVNode(
                            "span",
                            _hoisted_25$8,
                            vue.toDisplayString(s.noBail ? vue.unref(t)("ld_none_bail") : s.bond ? vue.unref(money)(s.bond) : "–"),
                            1
                            /* TEXT */
                          )
                        ]),
                        s.bounty ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_26$7, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_27$7,
                            vue.toDisplayString(vue.unref(t)("ld_bounty")),
                            1
                            /* TEXT */
                          ),
                          _cache[7] || (_cache[7] = vue.createTextVNode()),
                          vue.createElementVNode(
                            "span",
                            _hoisted_28$7,
                            vue.toDisplayString(vue.unref(money)(s.bounty)),
                            1
                            /* TEXT */
                          )
                        ])) : vue.createCommentVNode("v-if", true)
                      ])
                    ], 10, _hoisted_12$c);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ], 8, _hoisted_9$g);
            }),
            128
            /* KEYED_FRAGMENT */
          )),
          defences.value.length ? (vue.openBlock(), vue.createElementBlock("section", _hoisted_29$7, [
            vue.createElementVNode("h3", _hoisted_30$6, [
              vue.createElementVNode(
                "span",
                _hoisted_31$6,
                vue.toDisplayString(vue.unref(t)("ld_defences")),
                1
                /* TEXT */
              )
            ]),
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(defences.value, (s) => {
                return vue.openBlock(), vue.createElementBlock("article", {
                  key: s.code,
                  class: vue.normalizeClass([vue.unref(catTone)(s.class), "pc-law"]),
                  "data-statute": s.code
                }, [
                  vue.createElementVNode("div", _hoisted_33$6, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_34$6,
                      vue.toDisplayString(s.code),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "b",
                      _hoisted_35$5,
                      vue.toDisplayString(s.title),
                      1
                      /* TEXT */
                    )
                  ]),
                  vue.createElementVNode(
                    "p",
                    _hoisted_36$4,
                    vue.toDisplayString(s.description || vue.unref(t)("ld_pc_nowords")),
                    1
                    /* TEXT */
                  )
                ], 10, _hoisted_32$6);
              }),
              128
              /* KEYED_FRAGMENT */
            ))
          ])) : vue.createCommentVNode("v-if", true),
          modifiers.value.length ? (vue.openBlock(), vue.createElementBlock("section", _hoisted_37$4, [
            vue.createElementVNode("h3", _hoisted_38$4, [
              vue.createElementVNode(
                "span",
                _hoisted_39$4,
                vue.toDisplayString(vue.unref(t)("ld_pc_mods")),
                1
                /* TEXT */
              )
            ]),
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(modifiers.value, (m) => {
                return vue.openBlock(), vue.createElementBlock("article", {
                  key: m.id,
                  class: "pc-law pc-mod"
                }, [
                  vue.createElementVNode("div", _hoisted_40$3, [
                    vue.createElementVNode(
                      "b",
                      _hoisted_41$3,
                      vue.toDisplayString(m.label),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      _hoisted_42$3,
                      vue.toDisplayString(vue.unref(modDesc)(m)),
                      1
                      /* TEXT */
                    )
                  ]),
                  m.description ? (vue.openBlock(), vue.createElementBlock(
                    "p",
                    _hoisted_43$3,
                    vue.toDisplayString(m.description),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true)
                ]);
              }),
              128
              /* KEYED_FRAGMENT */
            ))
          ])) : vue.createCommentVNode("v-if", true)
        ]));
      };
    }
  };
  const _hoisted_1$i = { class: "ld-col of" };
  const _hoisted_2$h = { class: "pg-line" };
  const _hoisted_3$h = {
    key: 0,
    class: "ld-sheet pg-stack",
    "data-dept-form": ""
  };
  const _hoisted_4$h = { class: "ld-two" };
  const _hoisted_5$h = { class: "ld-two" };
  const _hoisted_6$g = { class: "sop-field" };
  const _hoisted_7$g = { class: "pg-muted ld-small" };
  const _hoisted_8$f = { class: "pg-line ld-wrap" };
  const _hoisted_9$f = {
    key: 0,
    class: "sop-note",
    "data-of-rename": ""
  };
  const _hoisted_10$f = { class: "pg-line" };
  const _hoisted_11$f = ["data-dept"];
  const _hoisted_12$b = { class: "ld-note-head ld-wrap" };
  const _hoisted_13$b = { class: "pg-muted ld-small" };
  const _hoisted_14$a = ["onClick"];
  const _hoisted_15$9 = {
    key: 1,
    class: "pg-table ld-table"
  };
  const _hoisted_16$9 = { class: "pg-num" };
  const _hoisted_17$9 = { class: "ld-nowrap" };
  const _hoisted_18$9 = { class: "pg-muted ld-small" };
  const _hoisted_19$9 = { class: "pg-muted ld-small" };
  const _hoisted_20$9 = { class: "ld-r ld-nowrap" };
  const _hoisted_21$9 = { class: "pg-num" };
  const _hoisted_22$7 = { class: "ld-r" };
  const _hoisted_23$7 = {
    key: 2,
    class: "ld-sheet pg-stack",
    "data-rank-form": ""
  };
  const _hoisted_24$7 = { class: "ld-two" };
  const _hoisted_25$7 = { class: "ld-four" };
  const _hoisted_26$6 = { class: "pg-label" };
  const _hoisted_27$6 = { class: "ld-ticks" };
  const _hoisted_28$6 = ["data-power", "onClick"];
  const _hoisted_29$6 = { class: "pg-line" };
  const _sfc_main$i = {
    __name: "Offices",
    props: { everywhere: { type: Boolean, default: false } },
    setup(__props) {
      const props = __props;
      const depts = vue.ref([]);
      const powerList = vue.ref([]);
      const over = vue.ref({});
      const jailLimits = vue.computed(() => !(S.hello && S.hello.sentencing && S.hello.sentencing.rankJailLimits === false));
      const admin = vue.computed(() => !!(S.hello && S.hello.sopAdmin));
      async function load() {
        const r = await ask("dept.list", {});
        if (!r.ok) return;
        const v = r.value || {};
        depts.value = v.departments || [];
        powerList.value = v.powers || [];
      }
      async function loadOver() {
        if (!props.everywhere) return;
        const r = await ask("sop.roles", {});
        if (r.ok) over.value = Object.fromEntries((r.value.depts || []).map((d) => [d.id, d]));
      }
      vue.onMounted(() => {
        load();
        loadOver();
      });
      vue.watch(() => S.push.n, () => {
        if (S.push.topic === "jobsync") {
          load();
          loadOver();
        }
      });
      const pwLabel = (id) => {
        const f = powerList.value.find((p) => p.id === id);
        return f ? f.label : id;
      };
      const openOnes = vue.computed(() => depts.value.filter((d) => !d.archived));
      const closed = vue.computed(() => depts.value.filter((d) => d.archived));
      const ranksOf = (d) => (d.ranks || []).filter((r) => !r.archived).slice().sort((a, b) => b.grade - a.grade);
      const oldRanks = (d) => (d.ranks || []).filter((r) => r.archived);
      const kinds = ["law", "medical", "judge"].map((k) => ({ value: k, label: t("ld_of_kind_" + k) }));
      const places = ["town", "county", "state", "federal", "agency"].map((k) => ({ value: k, label: t("ld_of_place_" + k) }));
      const dEdit = vue.reactive({ at: null, d: null, job: "" });
      const rEdit = vue.reactive({ at: null, r: null });
      function editDept(d) {
        rEdit.at = null;
        dEdit.d = d ? Object.assign({}, d, { ranks: void 0 }) : { job: "", label: "", short: "", kind: "law", jurisdiction: "county" };
        dEdit.job = d ? d.job : "";
        dEdit.at = d ? d.id : "";
      }
      const jobShut = vue.computed(() => !admin.value && dEdit.job !== "");
      const newJob = vue.computed(() => String(dEdit.d && dEdit.d.job || "").trim());
      const renames = vue.computed(() => dEdit.job !== "" && newJob.value !== "" && newJob.value !== dEdit.job);
      async function saveDept() {
        if (!await act("dept.save", dEdit.d, t("ld_saved"))) return;
        dEdit.at = null;
        load();
        loadOver();
      }
      async function archiveDept(d, archived) {
        if (await act("dept.archive", { id: d.id, archived }, t(archived ? "ld_archived_done" : "ld_of_restored"))) {
          load();
          loadOver();
        }
      }
      async function setEverywhere(d) {
        await act("sop.roles.everywhere", { id: d.id, on: !over.value[d.id].everywhere }, t("ld_of_working"));
      }
      function editRank(d, r) {
        dEdit.at = null;
        const top = Math.max(-1, ...(d.ranks || []).map((x) => x.grade));
        rEdit.r = r ? Object.assign({}, r, { powers: (r.powers || []).slice() }) : { deptId: d.id, label: "", grade: top + 1, powers: [], pay: 0, maxJailDays: 0, maxFine: 0, hireMaxGrade: null };
        rEdit.at = d.id;
      }
      function tick(p) {
        const i = rEdit.r.powers.indexOf(p);
        if (i >= 0) rEdit.r.powers.splice(i, 1);
        else rEdit.r.powers.push(p);
      }
      async function saveRank() {
        const r = Object.assign({ deptId: rEdit.at }, rEdit.r);
        for (const k of ["pay", "maxJailDays", "maxFine"]) if (r[k] === "") r[k] = 0;
        if (r.hireMaxGrade === "" || r.hireMaxGrade === null) delete r.hireMaxGrade;
        if (await act("rank.save", r, t("ld_saved"))) {
          rEdit.at = null;
          load();
        }
      }
      async function archiveRank(r, archived) {
        if (await act("rank.archive", { id: r.id, archived }, t(archived ? "ld_archived_done" : "ld_of_restored"))) load();
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$i, [
          vue.createElementVNode("div", _hoisted_2$h, [
            vue.createVNode(_component_PgButton, {
              variant: "primary",
              "data-act": "mg-dnew",
              onClick: _cache[0] || (_cache[0] = ($event) => editDept(null))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_mg_dept_new")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ]),
          (vue.openBlock(true), vue.createElementBlock(
            vue.Fragment,
            null,
            vue.renderList([{ id: "" }, ...openOnes.value], (d) => {
              return vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                {
                  key: d.id
                },
                [
                  dEdit.at === d.id ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_3$h, [
                    vue.createElementVNode("div", _hoisted_4$h, [
                      vue.createVNode(_component_PgInput, {
                        modelValue: dEdit.d.label,
                        "onUpdate:modelValue": ($event) => dEdit.d.label = $event,
                        label: vue.unref(t)("ld_mg_dept_name"),
                        "data-field": "of-label"
                      }, null, 8, ["modelValue", "onUpdate:modelValue", "label"]),
                      vue.createVNode(_component_PgInput, {
                        modelValue: dEdit.d.short,
                        "onUpdate:modelValue": ($event) => dEdit.d.short = $event,
                        label: vue.unref(t)("ld_of_short")
                      }, null, 8, ["modelValue", "onUpdate:modelValue", "label"])
                    ]),
                    vue.createElementVNode("div", _hoisted_5$h, [
                      vue.createElementVNode("div", _hoisted_6$g, [
                        vue.createVNode(_component_PgInput, {
                          modelValue: dEdit.d.job,
                          "onUpdate:modelValue": ($event) => dEdit.d.job = $event,
                          label: vue.unref(t)("ld_of_job"),
                          disabled: jobShut.value,
                          "data-field": "of-job"
                        }, null, 8, ["modelValue", "onUpdate:modelValue", "label", "disabled"]),
                        vue.createElementVNode(
                          "span",
                          _hoisted_7$g,
                          vue.toDisplayString(vue.unref(t)(!jobShut.value ? "ld_of_job_help" : "ld_of_admin_only")),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode("div", _hoisted_8$f, [
                        vue.createVNode(_component_PgSwitcher, {
                          modelValue: dEdit.d.kind,
                          "onUpdate:modelValue": ($event) => dEdit.d.kind = $event,
                          options: vue.unref(kinds),
                          "data-field": "of-kind"
                        }, null, 8, ["modelValue", "onUpdate:modelValue", "options"]),
                        vue.createVNode(_component_PgSwitcher, {
                          modelValue: dEdit.d.jurisdiction,
                          "onUpdate:modelValue": ($event) => dEdit.d.jurisdiction = $event,
                          options: vue.unref(places),
                          "data-field": "of-place"
                        }, null, 8, ["modelValue", "onUpdate:modelValue", "options"])
                      ])
                    ]),
                    renames.value ? (vue.openBlock(), vue.createElementBlock(
                      "div",
                      _hoisted_9$f,
                      vue.toDisplayString(vue.unref(t)("ld_of_rename", dEdit.job, newJob.value)),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("div", _hoisted_10$f, [
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        "data-act": "of-save",
                        onClick: saveDept
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_save")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }),
                      vue.createVNode(_component_PgButton, {
                        variant: "quiet",
                        onClick: _cache[1] || (_cache[1] = ($event) => dEdit.at = null)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_cancel")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })
                    ])
                  ])) : d.id ? (vue.openBlock(), vue.createElementBlock("div", {
                    key: 1,
                    class: "ld-note pg-box",
                    "data-dept": d.id
                  }, [
                    vue.createElementVNode("div", _hoisted_12$b, [
                      vue.createElementVNode(
                        "b",
                        null,
                        vue.toDisplayString(d.label),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("span", _hoisted_13$b, [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_mg_job")) + ": " + vue.toDisplayString(d.job) + " · " + vue.toDisplayString(vue.unref(t)("ld_of_kind_" + (d.kind || "law"))),
                          1
                          /* TEXT */
                        ),
                        over.value[d.id] ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · " + vue.toDisplayString(vue.unref(t)("ld_of_people", over.value[d.id].people)),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      _cache[9] || (_cache[9] = vue.createElementVNode(
                        "span",
                        { class: "pg-grow" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgButton, {
                        variant: "quiet",
                        "data-act": "of-edit",
                        onClick: ($event) => editDept(d)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_edit")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["onClick"]),
                      vue.createVNode(_component_PgButton, {
                        variant: "quiet",
                        "data-act": "of-rank-new",
                        onClick: ($event) => editRank(d, null)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_mg_rank_new")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["onClick"]),
                      vue.createVNode(_component_PgButton, {
                        variant: "quiet",
                        "data-act": "of-archive",
                        onClick: ($event) => archiveDept(d, true)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_archive")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["onClick"])
                    ]),
                    __props.everywhere && over.value[d.id] && d.kind !== "judge" ? (vue.openBlock(), vue.createElementBlock("button", {
                      key: 0,
                      type: "button",
                      class: vue.normalizeClass(["ld-tick", { "is-on": over.value[d.id].everywhere }]),
                      "data-act": "of-everywhere",
                      onClick: ($event) => setEverywhere(d)
                    }, [
                      _cache[10] || (_cache[10] = vue.createElementVNode(
                        "span",
                        { class: "ld-box" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)(d.kind === "medical" ? "ld_of_everywhere_med" : "ld_of_everywhere")),
                        1
                        /* TEXT */
                      )
                    ], 10, _hoisted_14$a)) : vue.createCommentVNode("v-if", true),
                    (d.ranks || []).length ? (vue.openBlock(), vue.createElementBlock("table", _hoisted_15$9, [
                      vue.createElementVNode("thead", null, [
                        vue.createElementVNode("tr", null, [
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_mg_grade")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_mg_rank")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_mg_powers")),
                            1
                            /* TEXT */
                          ),
                          _cache[11] || (_cache[11] = vue.createElementVNode(
                            "th",
                            null,
                            null,
                            -1
                            /* HOISTED */
                          ))
                        ])
                      ]),
                      vue.createElementVNode("tbody", null, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(ranksOf(d), (r) => {
                            return vue.openBlock(), vue.createElementBlock("tr", {
                              key: r.id
                            }, [
                              vue.createElementVNode(
                                "td",
                                _hoisted_16$9,
                                vue.toDisplayString(r.grade),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode("td", _hoisted_17$9, [
                                vue.createElementVNode(
                                  "b",
                                  null,
                                  vue.toDisplayString(r.label),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "div",
                                  _hoisted_18$9,
                                  vue.toDisplayString(jailLimits.value ? vue.unref(t)("ld_of_limits", r.maxJailDays || 0, vue.unref(money)(r.maxFine)) : vue.unref(t)("ld_of_limits_free", vue.unref(money)(r.maxFine))),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              vue.createElementVNode(
                                "td",
                                _hoisted_19$9,
                                vue.toDisplayString((r.powers || []).map(pwLabel).join(", ")),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode("td", _hoisted_20$9, [
                                vue.createVNode(_component_PgButton, {
                                  variant: "quiet",
                                  "data-rank": r.id,
                                  onClick: ($event) => editRank(d, r)
                                }, {
                                  default: vue.withCtx(() => [
                                    vue.createTextVNode(
                                      vue.toDisplayString(vue.unref(t)("ld_edit")),
                                      1
                                      /* TEXT */
                                    )
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["data-rank", "onClick"]),
                                vue.createVNode(_component_PgButton, {
                                  variant: "quiet",
                                  onClick: ($event) => archiveRank(r, true)
                                }, {
                                  default: vue.withCtx(() => [
                                    vue.createTextVNode(
                                      vue.toDisplayString(vue.unref(t)("ld_archive")),
                                      1
                                      /* TEXT */
                                    )
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["onClick"])
                              ])
                            ]);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        )),
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(oldRanks(d), (r) => {
                            return vue.openBlock(), vue.createElementBlock("tr", {
                              key: r.id,
                              class: "is-dim"
                            }, [
                              vue.createElementVNode(
                                "td",
                                _hoisted_21$9,
                                vue.toDisplayString(r.grade),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode(
                                "td",
                                null,
                                vue.toDisplayString(r.label),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode(
                                "td",
                                null,
                                vue.toDisplayString(vue.unref(t)("ld_archived")),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode("td", _hoisted_22$7, [
                                vue.createVNode(_component_PgButton, {
                                  variant: "quiet",
                                  onClick: ($event) => archiveRank(r, false)
                                }, {
                                  default: vue.withCtx(() => [
                                    vue.createTextVNode(
                                      vue.toDisplayString(vue.unref(t)("ld_of_restore")),
                                      1
                                      /* TEXT */
                                    )
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["onClick"])
                              ])
                            ]);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        ))
                      ])
                    ])) : vue.createCommentVNode("v-if", true)
                  ], 8, _hoisted_11$f)) : vue.createCommentVNode("v-if", true),
                  d.id && rEdit.at === d.id ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_23$7, [
                    vue.createElementVNode("div", _hoisted_24$7, [
                      vue.createVNode(_component_PgInput, {
                        modelValue: rEdit.r.label,
                        "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => rEdit.r.label = $event),
                        label: vue.unref(t)("ld_mg_rank_name"),
                        "data-field": "of-rank"
                      }, null, 8, ["modelValue", "label"]),
                      vue.createVNode(_component_PgInput, {
                        modelValue: rEdit.r.grade,
                        "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => rEdit.r.grade = $event),
                        type: "number",
                        min: "0",
                        label: vue.unref(t)("ld_mg_grade")
                      }, null, 8, ["modelValue", "label"])
                    ]),
                    vue.createElementVNode("div", _hoisted_25$7, [
                      vue.createVNode(_component_PgInput, {
                        modelValue: rEdit.r.pay,
                        "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => rEdit.r.pay = $event),
                        type: "number",
                        min: "0",
                        label: vue.unref(t)("ld_mg_pay_rate")
                      }, null, 8, ["modelValue", "label"]),
                      jailLimits.value ? (vue.openBlock(), vue.createBlock(_component_PgInput, {
                        key: 0,
                        modelValue: rEdit.r.maxJailDays,
                        "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => rEdit.r.maxJailDays = $event),
                        type: "number",
                        min: "0",
                        label: vue.unref(t)("ld_mg_max_jail")
                      }, null, 8, ["modelValue", "label"])) : vue.createCommentVNode("v-if", true),
                      vue.createVNode(_component_PgInput, {
                        modelValue: rEdit.r.maxFine,
                        "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => rEdit.r.maxFine = $event),
                        type: "number",
                        min: "0",
                        label: vue.unref(t)("ld_mg_max_fine")
                      }, null, 8, ["modelValue", "label"]),
                      vue.createVNode(_component_PgInput, {
                        modelValue: rEdit.r.hireMaxGrade,
                        "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => rEdit.r.hireMaxGrade = $event),
                        type: "number",
                        min: "0",
                        label: vue.unref(t)("ld_mg_hire_max")
                      }, null, 8, ["modelValue", "label"])
                    ]),
                    vue.createElementVNode(
                      "span",
                      _hoisted_26$6,
                      vue.toDisplayString(vue.unref(t)("ld_mg_powers")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("div", _hoisted_27$6, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(powerList.value, (p) => {
                          return vue.openBlock(), vue.createElementBlock("button", {
                            key: p.id,
                            type: "button",
                            class: vue.normalizeClass(["ld-tick", { "is-on": rEdit.r.powers.includes(p.id) }]),
                            "data-power": p.id,
                            onClick: ($event) => tick(p.id)
                          }, [
                            _cache[12] || (_cache[12] = vue.createElementVNode(
                              "span",
                              { class: "ld-box" },
                              null,
                              -1
                              /* HOISTED */
                            )),
                            vue.createTextVNode(
                              vue.toDisplayString(p.label),
                              1
                              /* TEXT */
                            )
                          ], 10, _hoisted_28$6);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ]),
                    vue.createElementVNode("div", _hoisted_29$6, [
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        "data-act": "of-rank-save",
                        onClick: saveRank
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_save")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }),
                      vue.createVNode(_component_PgButton, {
                        variant: "quiet",
                        onClick: _cache[8] || (_cache[8] = ($event) => rEdit.at = null)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_cancel")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })
                    ])
                  ])) : vue.createCommentVNode("v-if", true)
                ],
                64
                /* STABLE_FRAGMENT */
              );
            }),
            128
            /* KEYED_FRAGMENT */
          )),
          !openOnes.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_mg_no_depts")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : vue.createCommentVNode("v-if", true),
          (vue.openBlock(true), vue.createElementBlock(
            vue.Fragment,
            null,
            vue.renderList(closed.value, (d) => {
              return vue.openBlock(), vue.createElementBlock("div", {
                key: d.id,
                class: "pg-line is-dim"
              }, [
                vue.createElementVNode(
                  "span",
                  null,
                  vue.toDisplayString(d.label) + " · " + vue.toDisplayString(vue.unref(t)("ld_archived")),
                  1
                  /* TEXT */
                ),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: ($event) => archiveDept(d, false)
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_of_restore")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 2
                  /* DYNAMIC */
                }, 1032, ["onClick"])
              ]);
            }),
            128
            /* KEYED_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$h = { class: "ld-page" };
  const _hoisted_2$g = { class: "ld-chips" };
  const _hoisted_3$g = ["data-sub", "onClick"];
  const _hoisted_4$g = {
    key: 1,
    class: "pg-table ld-table"
  };
  const _hoisted_5$g = ["data-roster"];
  const _hoisted_6$f = { class: "pg-num" };
  const _hoisted_7$f = { class: "ld-r" };
  const _hoisted_8$e = { key: 0 };
  const _hoisted_9$e = {
    colspan: "7",
    class: "pg-empty"
  };
  const _hoisted_10$e = { class: "pg-line" };
  const _hoisted_11$e = { class: "pg-table ld-table" };
  const _hoisted_12$a = { class: "ld-r" };
  const _hoisted_13$a = { class: "ld-r" };
  const _hoisted_14$9 = { class: "ld-r" };
  const _hoisted_15$8 = { class: "ld-r" };
  const _hoisted_16$8 = { class: "ld-r pg-num" };
  const _hoisted_17$8 = { class: "pg-num" };
  const _hoisted_18$8 = { class: "ld-r pg-num" };
  const _hoisted_19$8 = { class: "ld-r pg-num" };
  const _hoisted_20$8 = { class: "ld-r pg-num" };
  const _hoisted_21$8 = { key: 0 };
  const _hoisted_22$6 = {
    colspan: "6",
    class: "pg-empty"
  };
  const _hoisted_23$6 = {
    key: 3,
    class: "ld-sheet pg-stack"
  };
  const _hoisted_24$6 = { class: "pg-label" };
  const _hoisted_25$6 = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_26$5 = { class: "pg-line" };
  const _hoisted_27$5 = ["placeholder"];
  const _hoisted_28$5 = { class: "pg-line ld-wrap" };
  const _hoisted_29$5 = { class: "pg-label" };
  const _hoisted_30$5 = { class: "pg-label" };
  const _hoisted_31$5 = { class: "pg-line ld-wrap" };
  const _hoisted_32$5 = { class: "ld-sheet pg-stack" };
  const _hoisted_33$5 = { class: "pg-muted ld-small" };
  const _hoisted_34$5 = ["data-hiring"];
  const _hoisted_35$4 = { class: "ld-note-head" };
  const _hoisted_36$3 = { class: "pg-table ld-table" };
  const _hoisted_37$3 = ["data-rank"];
  const _hoisted_38$3 = { class: "pg-num" };
  const _hoisted_39$3 = { class: "ld-nowrap" };
  const _hoisted_40$2 = {
    key: 0,
    colspan: "4",
    class: "pg-muted ld-small"
  };
  const _hoisted_41$2 = ["data-power", "onClick"];
  const _hoisted_42$2 = { class: "ld-sheet pg-stack" };
  const _hoisted_43$2 = { class: "pg-label" };
  const _hoisted_44$2 = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_45$2 = { class: "pg-line" };
  const _hoisted_46$2 = ["placeholder"];
  const _hoisted_47$2 = { class: "pg-line ld-wrap" };
  const _hoisted_48$2 = { class: "pg-table ld-table" };
  const _hoisted_49$2 = { class: "ld-r" };
  const _hoisted_50$2 = { key: 0 };
  const _hoisted_51$2 = { class: "pg-empty" };
  const _sfc_main$h = {
    __name: "Manage",
    setup(__props) {
      const sub = vue.ref("roster");
      const subs = vue.computed(() => [
        (can("roster_view") || can("roster_view_all")) && { value: "roster", label: t("ld_mg_roster") },
        can("roster_manage") && { value: "time", label: t("ld_mg_time") },
        (can("hire") || can("fire") || can("promote")) && { value: "staff", label: t("ld_mg_staff") },
        can("set_hiring") && { value: "hiring", label: t("ld_mg_hiring") },
        can("admin") && { value: "depts", label: t("ld_mg_depts") },
        can("admin") && { value: "grants", label: t("ld_mg_grants") }
      ].filter(Boolean));
      vue.onMounted(() => {
        if (subs.value.length && !subs.value.some((s) => s.value === sub.value)) sub.value = subs.value[0].value;
      });
      const depts = vue.ref([]);
      const powerList = vue.ref([]);
      const FALLBACK_POWERS = [
        "cuff",
        "search",
        "jail",
        "fine",
        "warrant_request",
        "warrant_sign",
        "bounty_post",
        "records_write",
        "records_delete",
        "records_purge",
        "evidence_process",
        "investigate",
        "deputise",
        "hire",
        "fire",
        "promote",
        "armoury",
        "designer",
        "roster_view",
        "roster_view_all",
        "roster_hidden",
        "roster_manage",
        "admin",
        "ai_assist"
      ];
      async function loadDepts() {
        const r = await ask("dept.list", {});
        if (!r.ok) return;
        const v = r.value || {};
        depts.value = Array.isArray(v) ? v : v.departments || [];
        const pw = Array.isArray(v) ? null : v.powers;
        if (!h.deptId && depts.value.length) h.deptId = depts.value[0].id;
        powerList.value = (pw && pw.length ? pw : FALLBACK_POWERS).map((p) => typeof p === "string" ? { name: p, label: t("ld_pw_" + p) } : { name: p.id || p.name, label: p.label || t("ld_pw_" + (p.id || p.name)) });
      }
      const pwLabel = (id) => {
        const f = powerList.value.find((p) => p.name === id);
        return f ? f.label : t("ld_pw_" + id);
      };
      const grants = vue.ref([]);
      const g = vue.reactive({ q: "", rows: [], charId: null, name: "", power: "warrant_sign", allow: "yes" });
      async function loadGrants() {
        const r = await ask("grant.list", {});
        if (r.ok) grants.value = Array.isArray(r.value) ? r.value : r.value.rows || [];
      }
      async function findG() {
        if (g.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: g.q });
        g.rows = r.ok ? r.value.rows : [];
      }
      const powerOpts = vue.computed(() => powerList.value.map((p) => ({ value: p.name, label: p.label })));
      const allowOpts = [{ value: "yes", label: t("ld_mg_give") }, { value: "no", label: t("ld_mg_take") }];
      async function setGrant() {
        if (!g.charId) {
          toast(t("ld_err_person"));
          return;
        }
        if (await act("grant.set", { charId: g.charId, power: g.power, allow: g.allow === "yes" }, t("ld_saved"))) loadGrants();
      }
      async function clearGrant(x) {
        if (await act("grant.clear", { charId: x.charId, power: x.power })) loadGrants();
      }
      const roster = vue.ref([]);
      const officersOf = (v) => Array.isArray(v) ? v : v && (v.officers || v.rows) || [];
      async function loadRoster() {
        const r = await ask("roster.live", {});
        if (r.ok) roster.value = officersOf(r.value);
      }
      vue.watch(() => S.push.n, () => {
        if (S.push.topic === "roster" && S.push.data) roster.value = officersOf(S.push.data);
      });
      vue.onUnmounted(() => {
        ask("roster.unwatch", {});
      });
      async function endShift(o) {
        if (await act("roster.endshift", { charId: o.charId }, t("ld_mg_ended"))) loadRoster();
      }
      const week = vue.ref(0);
      const weeks = [0, -1, -2, -3].map((w) => ({ value: w, label: w === 0 ? t("ld_mg_this_week") : t("ld_mg_weeks_ago", -w) }));
      const sheet = vue.ref([]);
      async function loadSheet() {
        const r = await ask("roster.timesheet", { week: week.value });
        sheet.value = r.ok ? officersOf(r.value) : [];
      }
      vue.watch(week, loadSheet);
      const lastOn = (s) => {
        const sh = s.shifts || [];
        return sh.length ? when(sh[sh.length - 1].on) : "";
      };
      const hours = (s) => (Math.round((Number(s) || 0) / 360) / 10).toFixed(1);
      const h = vue.reactive({ q: "", rows: [], charId: null, name: "", deptId: null, grade: null, callsign: "" });
      const deptOpts = vue.computed(() => depts.value.map((d) => ({ value: d.id, label: d.label })));
      const rankOpts = vue.computed(() => {
        const d = depts.value.find((x) => x.id === h.deptId);
        return d ? (d.ranks || []).filter((r) => !r.archived).map((r) => ({ value: r.grade, label: r.label })) : [];
      });
      vue.watch(() => h.deptId, () => {
        h.grade = rankOpts.value.length ? rankOpts.value[0].value : null;
      });
      async function findH() {
        if (h.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: h.q });
        h.rows = r.ok ? r.value.rows : [];
      }
      async function staff(action, okText) {
        if (!h.charId) {
          toast(t("ld_err_person"));
          return;
        }
        await act(action, { charId: h.charId, deptId: h.deptId, grade: h.grade, callsign: h.callsign }, okText);
      }
      const myRank = vue.computed(() => S.hello && S.hello.me && S.hello.me.rankId || null);
      const lawOffices = vue.computed(() => depts.value.filter((d) => !d.archived && (d.kind || "law") === "law"));
      const rankRows = (d) => (d.ranks || []).filter((r) => !r.archived).slice().sort((a, b) => b.grade - a.grade);
      const upToOpts = (d) => [
        { value: -1, label: t("ld_mg_hiring_own") },
        ...(d.ranks || []).filter((r) => !r.archived).slice().sort((a, b) => a.grade - b.grade).map((r) => ({ value: r.grade, label: r.grade + " · " + r.label }))
      ];
      const has = (r, p) => (r.powers || []).includes(p);
      async function saveHiring(r, change) {
        const next = {
          id: r.id,
          hire: has(r, "hire"),
          fire: has(r, "fire"),
          promote: has(r, "promote"),
          hireMaxGrade: r.hireMaxGrade === null || r.hireMaxGrade === void 0 ? null : r.hireMaxGrade
        };
        Object.assign(next, change);
        if (next.hireMaxGrade === -1) next.hireMaxGrade = null;
        if (await act("rank.hiring", next, t("ld_saved"))) loadDepts();
      }
      const upTo = (r) => r.hireMaxGrade === null || r.hireMaxGrade === void 0 ? -1 : r.hireMaxGrade;
      vue.watch(sub, (s) => {
        if (s === "staff" || s === "grants" || s === "hiring") loadDepts();
        if (s === "grants") loadGrants();
        if (s === "roster") loadRoster();
        if (s === "time") loadSheet();
      }, { immediate: true });
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$h, [
          vue.createElementVNode("div", _hoisted_2$g, [
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(subs.value, (s) => {
                return vue.openBlock(), vue.createElementBlock("button", {
                  key: s.value,
                  type: "button",
                  class: vue.normalizeClass(["ld-chip", { "is-on": sub.value === s.value }]),
                  "data-sub": s.value,
                  onClick: ($event) => sub.value = s.value
                }, vue.toDisplayString(s.label), 11, _hoisted_3$g);
              }),
              128
              /* KEYED_FRAGMENT */
            ))
          ]),
          !subs.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_err_no_power")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" roster "),
          sub.value === "roster" ? (vue.openBlock(), vue.createElementBlock("table", _hoisted_4$g, [
            vue.createElementVNode("thead", null, [
              vue.createElementVNode("tr", null, [
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_col_name")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_mg_dept")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_mg_rank")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_mg_callsign")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_col_status")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_mg_since")),
                  1
                  /* TEXT */
                ),
                _cache[14] || (_cache[14] = vue.createElementVNode(
                  "th",
                  null,
                  null,
                  -1
                  /* HOISTED */
                ))
              ])
            ]),
            vue.createElementVNode("tbody", null, [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(roster.value, (o) => {
                  return vue.openBlock(), vue.createElementBlock("tr", {
                    key: o.charId,
                    "data-roster": o.charId
                  }, [
                    vue.createElementVNode("td", null, [
                      vue.createElementVNode(
                        "b",
                        null,
                        vue.toDisplayString(o.name),
                        1
                        /* TEXT */
                      )
                    ]),
                    vue.createElementVNode(
                      "td",
                      null,
                      vue.toDisplayString(o.deptLabel || ""),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "td",
                      null,
                      vue.toDisplayString(o.rankLabel || ""),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "td",
                      null,
                      vue.toDisplayString(o.callsign || ""),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("td", null, [
                      vue.createVNode(
                        _component_PgPill,
                        null,
                        {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(o.statusLabel || o.status || ""),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        },
                        1024
                        /* DYNAMIC_SLOTS */
                      )
                    ]),
                    vue.createElementVNode(
                      "td",
                      _hoisted_6$f,
                      vue.toDisplayString(vue.unref(ago)(o.since)),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("td", _hoisted_7$f, [
                      vue.unref(can)("roster_manage") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                        key: 0,
                        variant: "quiet",
                        onClick: ($event) => endShift(o)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_mg_end_shift")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true)
                    ])
                  ], 8, _hoisted_5$g);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              !roster.value.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_8$e, [
                vue.createElementVNode(
                  "td",
                  _hoisted_9$e,
                  vue.toDisplayString(vue.unref(t)("ld_mg_nobody_on")),
                  1
                  /* TEXT */
                )
              ])) : vue.createCommentVNode("v-if", true)
            ])
          ])) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" timesheets "),
          sub.value === "time" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 2 },
            [
              vue.createElementVNode("div", _hoisted_10$e, [
                vue.createVNode(_component_PgSwitcher, {
                  modelValue: week.value,
                  "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => week.value = $event),
                  options: vue.unref(weeks),
                  "data-field": "mg-week"
                }, null, 8, ["modelValue", "options"])
              ]),
              vue.createElementVNode("table", _hoisted_11$e, [
                vue.createElementVNode("thead", null, [
                  vue.createElementVNode("tr", null, [
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_col_name")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      _hoisted_12$a,
                      vue.toDisplayString(vue.unref(t)("ld_mg_shifts")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      null,
                      vue.toDisplayString(vue.unref(t)("ld_mg_last")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      _hoisted_13$a,
                      vue.toDisplayString(vue.unref(t)("ld_mg_hours")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      _hoisted_14$9,
                      vue.toDisplayString(vue.unref(t)("ld_mg_idle")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "th",
                      _hoisted_15$8,
                      vue.toDisplayString(vue.unref(t)("ld_mg_pay")),
                      1
                      /* TEXT */
                    )
                  ])
                ]),
                vue.createElementVNode("tbody", null, [
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(sheet.value, (s, i) => {
                      return vue.openBlock(), vue.createElementBlock("tr", {
                        key: s.id || i
                      }, [
                        vue.createElementVNode(
                          "td",
                          null,
                          vue.toDisplayString(s.name || ""),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "td",
                          _hoisted_16$8,
                          vue.toDisplayString((s.shifts || []).length),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "td",
                          _hoisted_17$8,
                          vue.toDisplayString(lastOn(s)),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "td",
                          _hoisted_18$8,
                          vue.toDisplayString(hours(s.seconds)),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "td",
                          _hoisted_19$8,
                          vue.toDisplayString(hours(s.idle)),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "td",
                          _hoisted_20$8,
                          vue.toDisplayString(vue.unref(money)(s.paid || 0)),
                          1
                          /* TEXT */
                        )
                      ]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  !sheet.value.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_21$8, [
                    vue.createElementVNode(
                      "td",
                      _hoisted_22$6,
                      vue.toDisplayString(vue.unref(t)("ld_none")),
                      1
                      /* TEXT */
                    )
                  ])) : vue.createCommentVNode("v-if", true)
                ])
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          )) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" staff "),
          sub.value === "staff" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_23$6, [
            vue.createElementVNode(
              "span",
              _hoisted_24$6,
              vue.toDisplayString(vue.unref(t)("ld_mg_who")),
              1
              /* TEXT */
            ),
            h.charId ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_25$6, [
              vue.createElementVNode(
                "b",
                null,
                vue.toDisplayString(h.name),
                1
                /* TEXT */
              ),
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                onClick: _cache[1] || (_cache[1] = ($event) => h.charId = null)
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_change")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ])) : (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                vue.createElementVNode("div", _hoisted_26$5, [
                  vue.withDirectives(vue.createElementVNode("input", {
                    "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => h.q = $event),
                    class: "pg-input pg-grow",
                    type: "text",
                    placeholder: vue.unref(t)("ld_search_ph"),
                    "data-field": "mg-hq",
                    onKeydown: vue.withKeys(findH, ["enter"])
                  }, null, 40, _hoisted_27$5), [
                    [vue.vModelText, h.q]
                  ]),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: findH
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_find")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ]),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(h.rows, (r) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: r.charId,
                      clickable: "",
                      title: r.name,
                      onClick: ($event) => {
                        h.charId = r.charId;
                        h.name = r.name;
                        h.rows = [];
                      }
                    }, null, 8, ["title", "onClick"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ],
              64
              /* STABLE_FRAGMENT */
            )),
            vue.createElementVNode("div", _hoisted_28$5, [
              vue.createElementVNode(
                "span",
                _hoisted_29$5,
                vue.toDisplayString(vue.unref(t)("ld_mg_dept")),
                1
                /* TEXT */
              ),
              deptOpts.value.length ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                key: 0,
                modelValue: h.deptId,
                "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => h.deptId = $event),
                options: deptOpts.value,
                "data-field": "mg-dept"
              }, null, 8, ["modelValue", "options"])) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode(
                "span",
                _hoisted_30$5,
                vue.toDisplayString(vue.unref(t)("ld_mg_rank")),
                1
                /* TEXT */
              ),
              rankOpts.value.length ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                key: 1,
                modelValue: h.grade,
                "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => h.grade = $event),
                options: rankOpts.value,
                "data-field": "mg-rank"
              }, null, 8, ["modelValue", "options"])) : vue.createCommentVNode("v-if", true),
              vue.createVNode(_component_PgInput, {
                modelValue: h.callsign,
                "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => h.callsign = $event),
                label: vue.unref(t)("ld_mg_callsign"),
                "data-field": "mg-callsign"
              }, null, 8, ["modelValue", "label"])
            ]),
            vue.createElementVNode("div", _hoisted_31$5, [
              vue.unref(can)("hire") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                key: 0,
                variant: "primary",
                "data-act": "mg-hire",
                onClick: _cache[6] || (_cache[6] = ($event) => staff("officer.hire", vue.unref(t)("ld_mg_hired")))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_mg_hire")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })) : vue.createCommentVNode("v-if", true),
              vue.unref(can)("promote") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                key: 1,
                "data-act": "mg-promote",
                onClick: _cache[7] || (_cache[7] = ($event) => staff("officer.promote", vue.unref(t)("ld_saved")))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_mg_promote")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })) : vue.createCommentVNode("v-if", true),
              vue.createVNode(_component_PgButton, {
                variant: "quiet",
                "data-act": "mg-callsign",
                onClick: _cache[8] || (_cache[8] = ($event) => staff("officer.callsign", vue.unref(t)("ld_saved")))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_mg_set_callsign")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              }),
              vue.unref(can)("fire") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                key: 2,
                variant: "danger",
                "data-act": "mg-fire",
                onClick: _cache[9] || (_cache[9] = ($event) => staff("officer.fire", vue.unref(t)("ld_mg_fired")))
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_mg_fire")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })) : vue.createCommentVNode("v-if", true)
            ])
          ])) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" hiring: the top rank sets who hires in every law office "),
          sub.value === "hiring" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 4 },
            [
              vue.createElementVNode("div", _hoisted_32$5, [
                vue.createElementVNode(
                  "span",
                  _hoisted_33$5,
                  vue.toDisplayString(vue.unref(t)("ld_mg_hiring_help")),
                  1
                  /* TEXT */
                )
              ]),
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(lawOffices.value, (d) => {
                  return vue.openBlock(), vue.createElementBlock("div", {
                    key: d.id,
                    class: "ld-note pg-box",
                    "data-hiring": d.id
                  }, [
                    vue.createElementVNode("div", _hoisted_35$4, [
                      vue.createElementVNode(
                        "b",
                        null,
                        vue.toDisplayString(d.label),
                        1
                        /* TEXT */
                      )
                    ]),
                    vue.createElementVNode("table", _hoisted_36$3, [
                      vue.createElementVNode("thead", null, [
                        vue.createElementVNode("tr", null, [
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_mg_grade")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_mg_rank")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_pw_hire")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_pw_fire")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_pw_promote")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "th",
                            null,
                            vue.toDisplayString(vue.unref(t)("ld_mg_hiring_up_to")),
                            1
                            /* TEXT */
                          )
                        ])
                      ]),
                      vue.createElementVNode("tbody", null, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(rankRows(d), (r) => {
                            return vue.openBlock(), vue.createElementBlock("tr", {
                              key: r.id,
                              "data-rank": r.id
                            }, [
                              vue.createElementVNode(
                                "td",
                                _hoisted_38$3,
                                vue.toDisplayString(r.grade),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode("td", _hoisted_39$3, [
                                vue.createElementVNode(
                                  "b",
                                  null,
                                  vue.toDisplayString(r.label),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              r.id === myRank.value ? (vue.openBlock(), vue.createElementBlock(
                                "td",
                                _hoisted_40$2,
                                vue.toDisplayString(vue.unref(t)("ld_mg_hiring_yours")),
                                1
                                /* TEXT */
                              )) : (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 1 },
                                [
                                  (vue.openBlock(), vue.createElementBlock(
                                    vue.Fragment,
                                    null,
                                    vue.renderList(["hire", "fire", "promote"], (p) => {
                                      return vue.createElementVNode("td", { key: p }, [
                                        vue.createElementVNode("button", {
                                          type: "button",
                                          class: vue.normalizeClass(["ld-tick", { "is-on": has(r, p) }]),
                                          "data-power": p,
                                          onClick: ($event) => saveHiring(r, { [p]: !has(r, p) })
                                        }, _cache[15] || (_cache[15] = [
                                          vue.createElementVNode(
                                            "span",
                                            { class: "ld-box" },
                                            null,
                                            -1
                                            /* HOISTED */
                                          )
                                        ]), 10, _hoisted_41$2)
                                      ]);
                                    }),
                                    64
                                    /* STABLE_FRAGMENT */
                                  )),
                                  vue.createElementVNode("td", null, [
                                    has(r, "hire") || has(r, "promote") ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                                      key: 0,
                                      "model-value": upTo(r),
                                      options: upToOpts(d),
                                      "data-field": "hire-upto",
                                      "onUpdate:modelValue": (v) => saveHiring(r, { hireMaxGrade: v })
                                    }, null, 8, ["model-value", "options", "onUpdate:modelValue"])) : vue.createCommentVNode("v-if", true)
                                  ])
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              ))
                            ], 8, _hoisted_37$3);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        ))
                      ])
                    ])
                  ], 8, _hoisted_34$5);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              !lawOffices.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_mg_no_depts")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })) : vue.createCommentVNode("v-if", true)
            ],
            64
            /* STABLE_FRAGMENT */
          )) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" departments and ranks: the one editor, also in the SOP editor "),
          sub.value === "depts" ? (vue.openBlock(), vue.createBlock(_sfc_main$i, { key: 5 })) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" grants by name "),
          sub.value === "grants" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 6 },
            [
              vue.createElementVNode("div", _hoisted_42$2, [
                vue.createElementVNode(
                  "span",
                  _hoisted_43$2,
                  vue.toDisplayString(vue.unref(t)("ld_mg_grant_help")),
                  1
                  /* TEXT */
                ),
                g.charId ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_44$2, [
                  vue.createElementVNode(
                    "b",
                    null,
                    vue.toDisplayString(g.name),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgButton, {
                    variant: "quiet",
                    onClick: _cache[10] || (_cache[10] = ($event) => g.charId = null)
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_change")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])) : (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 1 },
                  [
                    vue.createElementVNode("div", _hoisted_45$2, [
                      vue.withDirectives(vue.createElementVNode("input", {
                        "onUpdate:modelValue": _cache[11] || (_cache[11] = ($event) => g.q = $event),
                        class: "pg-input pg-grow",
                        type: "text",
                        placeholder: vue.unref(t)("ld_search_ph"),
                        "data-field": "mg-gq",
                        onKeydown: vue.withKeys(findG, ["enter"])
                      }, null, 40, _hoisted_46$2), [
                        [vue.vModelText, g.q]
                      ]),
                      vue.createVNode(_component_PgButton, {
                        variant: "quiet",
                        onClick: findG
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_find")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })
                    ]),
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(g.rows, (r) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: r.charId,
                          clickable: "",
                          title: r.name,
                          onClick: ($event) => {
                            g.charId = r.charId;
                            g.name = r.name;
                            g.rows = [];
                          }
                        }, null, 8, ["title", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )),
                vue.createElementVNode("div", _hoisted_47$2, [
                  powerOpts.value.length ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                    key: 0,
                    modelValue: g.power,
                    "onUpdate:modelValue": _cache[12] || (_cache[12] = ($event) => g.power = $event),
                    options: powerOpts.value,
                    "data-field": "mg-gpower"
                  }, null, 8, ["modelValue", "options"])) : vue.createCommentVNode("v-if", true),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: g.allow,
                    "onUpdate:modelValue": _cache[13] || (_cache[13] = ($event) => g.allow = $event),
                    options: allowOpts,
                    "data-field": "mg-gallow"
                  }, null, 8, ["modelValue"]),
                  vue.createVNode(_component_PgButton, {
                    variant: "primary",
                    "data-act": "mg-grant",
                    onClick: setGrant
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_save")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])
              ]),
              vue.createElementVNode("table", _hoisted_48$2, [
                vue.createElementVNode("tbody", null, [
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(grants.value, (x) => {
                      return vue.openBlock(), vue.createElementBlock("tr", {
                        key: x.charId + x.power
                      }, [
                        vue.createElementVNode("td", null, [
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(x.name),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode(
                          "td",
                          null,
                          vue.toDisplayString(pwLabel(x.power)),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("td", null, [
                          vue.createVNode(_component_PgPill, {
                            variant: x.allow ? "success" : "danger"
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(x.allow ? vue.unref(t)("ld_mg_given") : vue.unref(t)("ld_mg_taken")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["variant"])
                        ]),
                        vue.createElementVNode("td", _hoisted_49$2, [
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            onClick: ($event) => clearGrant(x)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_remove")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["onClick"])
                        ])
                      ]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  !grants.value.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_50$2, [
                    vue.createElementVNode(
                      "td",
                      _hoisted_51$2,
                      vue.toDisplayString(vue.unref(t)("ld_none")),
                      1
                      /* TEXT */
                    )
                  ])) : vue.createCommentVNode("v-if", true)
                ])
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          )) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$g = { class: "ld-page" };
  const _hoisted_2$f = {
    key: 1,
    class: "pg-table-wrap pg-grow"
  };
  const _hoisted_3$f = { class: "pg-table ld-table" };
  const _hoisted_4$f = ["onClick"];
  const _hoisted_5$f = { class: "pg-num" };
  const _hoisted_6$e = { class: "pg-num" };
  const _hoisted_7$e = { key: 0 };
  const _hoisted_8$d = {
    colspan: "4",
    class: "ld-small pg-muted ld-pre"
  };
  const _hoisted_9$d = { key: 0 };
  const _hoisted_10$d = {
    colspan: "4",
    class: "pg-empty"
  };
  const _hoisted_11$d = {
    key: 2,
    class: "pg-line"
  };
  const _sfc_main$g = {
    __name: "Audit",
    setup(__props) {
      const rows = vue.ref([]);
      const more = vue.ref(false);
      const missing = vue.ref(false);
      let before = null;
      const open = vue.ref({});
      async function load(reset) {
        if (reset) before = null;
        const r = await ask("ledger.audit", before ? { before } : {});
        if (!r.ok) {
          toast(r.message);
          return;
        }
        missing.value = !!r.value.missing;
        rows.value = reset ? r.value.rows : rows.value.concat(r.value.rows);
        more.value = !!r.value.more;
        before = r.value.before || null;
      }
      vue.onMounted(() => load(true));
      const pick = (r, ...keys) => {
        for (const k of keys) if (r[k] !== void 0 && r[k] !== null && r[k] !== "") return r[k];
        return "";
      };
      const at = (r) => {
        const v = pick(r, "created_at", "at", "time");
        return typeof v === "number" ? when(v) : String(v);
      };
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$g, [
          missing.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_audit_missing")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_2$f, [
            vue.createElementVNode("table", _hoisted_3$f, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_date")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_audit_who")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_audit_what")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_audit_record")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(rows.value, (r) => {
                    return vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      {
                        key: r.id
                      },
                      [
                        vue.createElementVNode("tr", {
                          class: "ld-click",
                          onClick: ($event) => open.value[r.id] = !open.value[r.id]
                        }, [
                          vue.createElementVNode(
                            "td",
                            _hoisted_5$f,
                            vue.toDisplayString(at(r)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            null,
                            vue.toDisplayString(pick(r, "actor_name", "actor", "who")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            null,
                            vue.toDisplayString(pick(r, "action")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            _hoisted_6$e,
                            vue.toDisplayString(pick(r, "entity_type", "entity")) + " " + vue.toDisplayString(pick(r, "entity_id")),
                            1
                            /* TEXT */
                          )
                        ], 8, _hoisted_4$f),
                        open.value[r.id] ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_7$e, [
                          vue.createElementVNode(
                            "td",
                            _hoisted_8$d,
                            vue.toDisplayString(pick(r, "before", "before_json")) + " → " + vue.toDisplayString(pick(r, "after", "after_json", "details")),
                            1
                            /* TEXT */
                          )
                        ])) : vue.createCommentVNode("v-if", true)
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    );
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !rows.value.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_9$d, [
                  vue.createElementVNode(
                    "td",
                    _hoisted_10$d,
                    vue.toDisplayString(vue.unref(t)("ld_none")),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ])),
          more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_11$d, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[0] || (_cache[0] = ($event) => load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$f = { class: "ld-page" };
  const _hoisted_2$e = { class: "pg-line ld-toolbar" };
  const _hoisted_3$e = { class: "pg-label pg-grow" };
  const _hoisted_4$e = { class: "pg-num" };
  const _hoisted_5$e = ["value"];
  const _sfc_main$f = {
    __name: "PrintView",
    props: { arg: { type: Object, default: () => ({}) } },
    setup(__props) {
      const props = __props;
      const doc = vue.ref(null);
      const box = vue.ref(null);
      vue.onMounted(async () => {
        const r = await ask("record.export", { type: props.arg.type, id: props.arg.id });
        if (r.ok) doc.value = r.value;
        else toast(r.message);
      });
      function copy() {
        const el = box.value;
        if (!el) return;
        el.select();
        let done = false;
        try {
          done = document.execCommand("copy");
        } catch (e) {
          done = false;
        }
        toast(done ? t("ld_copied") : t("ld_copy_hint"), done);
      }
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$f, [
          !doc.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_loading")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              vue.createElementVNode("div", _hoisted_2$e, [
                vue.createElementVNode("span", _hoisted_3$e, [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_print_view")) + " · ",
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_4$e,
                    vue.toDisplayString(doc.value.title),
                    1
                    /* TEXT */
                  )
                ]),
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "pv-copy",
                  onClick: copy
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_copy")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })
              ]),
              vue.createElementVNode("textarea", {
                ref_key: "box",
                ref: box,
                class: "pg-input ld-text ld-print pg-grow",
                readonly: "",
                value: doc.value.text,
                "data-field": "pv-text"
              }, null, 8, _hoisted_5$e)
            ],
            64
            /* STABLE_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$e = { class: "ld-page" };
  const _hoisted_2$d = { class: "pg-line ld-toolbar" };
  const _hoisted_3$d = ["placeholder"];
  const _hoisted_4$d = { class: "pg-table-wrap pg-grow" };
  const _hoisted_5$d = { class: "pg-table ld-table" };
  const _hoisted_6$d = ["data-med", "onClick"];
  const _hoisted_7$d = { class: "pg-num" };
  const _hoisted_8$c = { class: "pg-num" };
  const _hoisted_9$c = { key: 0 };
  const _hoisted_10$c = {
    colspan: "6",
    class: "pg-empty"
  };
  const _hoisted_11$c = {
    key: 0,
    class: "pg-line"
  };
  const _sfc_main$e = {
    __name: "MedRecords",
    props: { kind: { type: String, default: "report" } },
    setup(__props) {
      const props = __props;
      const q = vue.ref("");
      const list = usePaged("med.list", () => ({ kind: props.kind, q: q.value.trim() || null }), ["med_report", "med_procedure", "death_cert"]);
      vue.onMounted(() => list.load(true));
      vue.watch(() => props.kind, () => list.load(true));
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$e, [
          vue.createElementVNode("div", _hoisted_2$d, [
            vue.unref(can)("medical_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              "data-act": "md-new",
              onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("med", { create: true, kind: __props.kind }))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_med_new_" + __props.kind)),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_find_words"),
              "data-field": "md-q",
              onKeydown: _cache[2] || (_cache[2] = vue.withKeys(($event) => vue.unref(list).load(true), ["enter"]))
            }, null, 40, _hoisted_3$d), [
              [vue.vModelText, q.value]
            ]),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[3] || (_cache[3] = ($event) => vue.unref(list).load(true))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_find")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ]),
          vue.createElementVNode("div", _hoisted_4$d, [
            vue.createElementVNode("table", _hoisted_5$d, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_number")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_med_patient")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_med_title_" + __props.kind)),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_med_outcome_" + __props.kind)),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_by")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_date")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(list).rows.value, (r) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: r.id,
                      class: "ld-click",
                      "data-med": r.id,
                      onClick: ($event) => vue.unref(go)("med", { id: r.id })
                    }, [
                      vue.createElementVNode(
                        "td",
                        _hoisted_7$d,
                        vue.toDisplayString(r.number),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(r.patient.name),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(r.title),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        r.outcome ? (vue.openBlock(), vue.createBlock(
                          _component_PgPill,
                          { key: 0 },
                          {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_mo_" + r.outcome)),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          },
                          1024
                          /* DYNAMIC_SLOTS */
                        )) : vue.createCommentVNode("v-if", true),
                        r.redacted ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                          key: 1,
                          variant: "warning"
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_redacted")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(r.author.name),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        _hoisted_8$c,
                        vue.toDisplayString(vue.unref(when)(r.occurredAt, true)),
                        1
                        /* TEXT */
                      )
                    ], 8, _hoisted_6$d);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_9$c, [
                  vue.createElementVNode(
                    "td",
                    _hoisted_10$c,
                    vue.toDisplayString(vue.unref(t)("ld_none")),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_11$c, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[4] || (_cache[4] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$d = { class: "ld-page ld-scroll" };
  const _hoisted_2$c = { class: "pg-line" };
  const _hoisted_3$c = { class: "ld-name pg-grow" };
  const _hoisted_4$c = { class: "pg-num pg-muted" };
  const _hoisted_5$c = {
    key: 0,
    class: "ld-line"
  };
  const _hoisted_6$c = { class: "ld-cols" };
  const _hoisted_7$c = { class: "ld-col ld-sheet pg-stack" };
  const _hoisted_8$b = { class: "pg-label" };
  const _hoisted_9$b = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_10$b = { class: "pg-line" };
  const _hoisted_11$b = ["placeholder"];
  const _hoisted_12$9 = { class: "pg-field" };
  const _hoisted_13$9 = { class: "pg-label" };
  const _hoisted_14$8 = { key: 1 };
  const _hoisted_15$7 = { class: "pg-line ld-check" };
  const _hoisted_16$7 = ["disabled"];
  const _hoisted_17$7 = {
    key: 3,
    class: "pg-line ld-check"
  };
  const _hoisted_18$7 = ["disabled"];
  const _hoisted_19$7 = { class: "pg-line ld-check" };
  const _hoisted_20$7 = ["disabled"];
  const _hoisted_21$7 = { class: "ld-col pg-stack" };
  const _hoisted_22$5 = {
    key: 0,
    class: "pg-field"
  };
  const _hoisted_23$5 = { class: "pg-label" };
  const _hoisted_24$5 = ["readonly"];
  const _hoisted_25$5 = {
    key: 1,
    class: "pg-field"
  };
  const _hoisted_26$4 = { class: "pg-label" };
  const _hoisted_27$4 = ["readonly"];
  const _hoisted_28$4 = { class: "pg-field" };
  const _hoisted_29$4 = { class: "pg-label" };
  const _hoisted_30$4 = ["readonly"];
  const _hoisted_31$4 = {
    key: 2,
    class: "pg-field"
  };
  const _hoisted_32$4 = { class: "pg-label" };
  const _hoisted_33$4 = ["readonly"];
  const _hoisted_34$4 = { class: "pg-line ld-toolbar" };
  const _sfc_main$d = {
    __name: "MedRecord",
    props: { arg: { type: Object, default: () => ({}) } },
    setup(__props) {
      const props = __props;
      const rec = vue.ref(null);
      const f = vue.reactive({
        kind: "report",
        charId: null,
        name: "",
        location: "",
        title: "",
        body: "",
        diagnosis: "",
        outcome: "",
        followUp: false,
        followUpNotes: "",
        dob: "",
        circumstances: "",
        lawNotified: false,
        lawOfficer: "",
        redacted: false,
        caseId: null
      });
      const pick = vue.reactive({ q: "", rows: [] });
      const busy = vue.ref(false);
      const OUTCOMES = {
        report: ["stable", "critical", "deceased", "transferred", "absconded"],
        procedure: ["successful", "complications", "unsuccessful"],
        death: ["natural", "accident", "homicide", "suicide", "undetermined"]
      };
      const outcomes = vue.computed(() => [{ value: "", label: "—" }].concat(OUTCOMES[f.kind].map((k) => ({ value: k, label: t("ld_mo_" + k) }))));
      function fill(v) {
        rec.value = v;
        Object.assign(f, {
          kind: v.kind,
          charId: v.patient.charId || null,
          name: v.patient.name,
          location: v.location,
          title: v.title,
          body: v.body,
          diagnosis: v.diagnosis,
          outcome: v.outcome,
          followUp: v.followUp,
          followUpNotes: v.followUpNotes,
          dob: v.dob,
          circumstances: v.circumstances,
          lawNotified: v.lawNotified,
          lawOfficer: v.lawOfficer,
          redacted: v.redacted,
          caseId: v.caseId || null
        });
      }
      async function load(id) {
        const r = await ask("med.get", { id });
        if (r.ok) fill(r.value);
        else toast(r.message);
      }
      vue.onMounted(async () => {
        if (props.arg.id) return load(props.arg.id);
        f.kind = props.arg.kind || "report";
        f.caseId = props.arg.caseId || null;
        if (props.arg.charId) {
          const r = await ask("med.patient", { charId: props.arg.charId });
          if (r.ok) {
            f.charId = r.value.charId;
            f.name = r.value.name;
          }
        }
      });
      const mayEdit = vue.computed(() => can("medical_write") && (!rec.value || !rec.value.archived && !rec.value.withheld && (rec.value.author.charId === S.hello.me.charId || can("records_edit_any"))));
      async function find() {
        if (pick.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: pick.q });
        pick.rows = r.ok ? r.value.rows : [];
      }
      async function save() {
        busy.value = true;
        const p = Object.assign({}, f, { id: rec.value ? rec.value.id : null, name: f.charId ? null : f.name });
        const v = await act("med.save", p, t("ld_saved"));
        busy.value = false;
        if (v) {
          sndPen();
          fill(v);
        }
      }
      async function archive(restore) {
        const v = await act("med.archive", { id: rec.value.id, restore }, restore ? t("ld_restored") : t("ld_archived_done"));
        if (v) load(rec.value.id);
      }
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$d, [
          vue.createElementVNode("div", _hoisted_2$c, [
            vue.createElementVNode(
              "h2",
              _hoisted_3$c,
              vue.toDisplayString(rec.value ? rec.value.title : vue.unref(t)("ld_med_new_" + f.kind)),
              1
              /* TEXT */
            ),
            rec.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createElementVNode(
                  "span",
                  _hoisted_4$c,
                  vue.toDisplayString(rec.value.number),
                  1
                  /* TEXT */
                ),
                rec.value.redacted ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                  key: 0,
                  variant: "warning"
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_redacted")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                rec.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgPill, { key: 1 }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_archived")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ]),
          rec.value ? (vue.openBlock(), vue.createElementBlock(
            "div",
            _hoisted_5$c,
            vue.toDisplayString(vue.unref(t)("ld_written_by", rec.value.author.name, vue.unref(when)(rec.value.createdAt))),
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          rec.value && rec.value.withheld ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_withheld")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : vue.createCommentVNode("v-if", true),
          vue.createElementVNode("div", _hoisted_6$c, [
            vue.createElementVNode("div", _hoisted_7$c, [
              vue.createElementVNode(
                "span",
                _hoisted_8$b,
                vue.toDisplayString(f.kind === "death" ? vue.unref(t)("ld_med_deceased") : vue.unref(t)("ld_med_patient")),
                1
                /* TEXT */
              ),
              f.charId || rec.value && !mayEdit.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_9$b, [
                vue.createElementVNode(
                  "b",
                  {
                    class: "ld-click",
                    onClick: _cache[0] || (_cache[0] = ($event) => f.charId && vue.unref(go)("patient", f.charId))
                  },
                  vue.toDisplayString(f.name),
                  1
                  /* TEXT */
                ),
                mayEdit.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "quiet",
                  onClick: _cache[1] || (_cache[1] = ($event) => {
                    f.charId = null;
                    f.name = "";
                  })
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_change")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])) : mayEdit.value ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  vue.createElementVNode("div", _hoisted_10$b, [
                    vue.withDirectives(vue.createElementVNode("input", {
                      "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => pick.q = $event),
                      class: "pg-input pg-grow",
                      type: "text",
                      placeholder: vue.unref(t)("ld_search_ph"),
                      "data-field": "mr-q",
                      onKeydown: vue.withKeys(find, ["enter"])
                    }, null, 40, _hoisted_11$b), [
                      [vue.vModelText, pick.q]
                    ]),
                    vue.createVNode(_component_PgButton, { onClick: find }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_find")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(pick.rows, (r) => {
                      return vue.openBlock(), vue.createBlock(_component_PgRow, {
                        key: r.charId,
                        clickable: "",
                        title: r.name,
                        onClick: ($event) => {
                          f.charId = r.charId;
                          f.name = r.name;
                          pick.rows = [];
                        }
                      }, null, 8, ["title", "onClick"]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  vue.createVNode(_component_PgInput, {
                    modelValue: f.name,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => f.name = $event),
                    label: vue.unref(t)("ld_or_name"),
                    "data-field": "mr-name"
                  }, null, 8, ["modelValue", "label"])
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true),
              vue.createVNode(_component_PgInput, {
                modelValue: f.title,
                "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => f.title = $event),
                label: vue.unref(t)("ld_med_title_" + f.kind),
                disabled: !mayEdit.value,
                "data-field": "mr-title"
              }, null, 8, ["modelValue", "label", "disabled"]),
              vue.createVNode(_component_PgInput, {
                modelValue: f.location,
                "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => f.location = $event),
                label: vue.unref(t)("ld_location"),
                disabled: !mayEdit.value,
                "data-field": "mr-location"
              }, null, 8, ["modelValue", "label", "disabled"]),
              vue.createElementVNode("label", _hoisted_12$9, [
                vue.createElementVNode(
                  "span",
                  _hoisted_13$9,
                  vue.toDisplayString(vue.unref(t)("ld_med_outcome_" + f.kind)),
                  1
                  /* TEXT */
                ),
                mayEdit.value ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                  key: 0,
                  modelValue: f.outcome,
                  "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => f.outcome = $event),
                  options: outcomes.value,
                  "data-field": "mr-outcome"
                }, null, 8, ["modelValue", "options"])) : (vue.openBlock(), vue.createElementBlock(
                  "span",
                  _hoisted_14$8,
                  vue.toDisplayString(f.outcome ? vue.unref(t)("ld_mo_" + f.outcome) : ""),
                  1
                  /* TEXT */
                ))
              ]),
              f.kind === "death" ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 2 },
                [
                  vue.createVNode(_component_PgInput, {
                    modelValue: f.dob,
                    "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => f.dob = $event),
                    label: vue.unref(t)("ld_col_born"),
                    disabled: !mayEdit.value,
                    "data-field": "mr-dob"
                  }, null, 8, ["modelValue", "label", "disabled"]),
                  vue.createElementVNode("label", _hoisted_15$7, [
                    vue.withDirectives(vue.createElementVNode("input", {
                      "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => f.lawNotified = $event),
                      type: "checkbox",
                      disabled: !mayEdit.value,
                      "data-field": "mr-law"
                    }, null, 8, _hoisted_16$7), [
                      [vue.vModelCheckbox, f.lawNotified]
                    ]),
                    vue.createTextVNode(
                      " " + vue.toDisplayString(vue.unref(t)("ld_med_law_notified")),
                      1
                      /* TEXT */
                    )
                  ]),
                  f.lawNotified ? (vue.openBlock(), vue.createBlock(_component_PgInput, {
                    key: 0,
                    modelValue: f.lawOfficer,
                    "onUpdate:modelValue": _cache[9] || (_cache[9] = ($event) => f.lawOfficer = $event),
                    label: vue.unref(t)("ld_med_law_officer"),
                    disabled: !mayEdit.value,
                    "data-field": "mr-officer"
                  }, null, 8, ["modelValue", "label", "disabled"])) : vue.createCommentVNode("v-if", true)
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true),
              f.kind === "report" ? (vue.openBlock(), vue.createElementBlock("label", _hoisted_17$7, [
                vue.withDirectives(vue.createElementVNode("input", {
                  "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => f.followUp = $event),
                  type: "checkbox",
                  disabled: !mayEdit.value,
                  "data-field": "mr-follow"
                }, null, 8, _hoisted_18$7), [
                  [vue.vModelCheckbox, f.followUp]
                ]),
                vue.createTextVNode(
                  " " + vue.toDisplayString(vue.unref(t)("ld_med_follow_up")),
                  1
                  /* TEXT */
                )
              ])) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("label", _hoisted_19$7, [
                vue.withDirectives(vue.createElementVNode("input", {
                  "onUpdate:modelValue": _cache[11] || (_cache[11] = ($event) => f.redacted = $event),
                  type: "checkbox",
                  disabled: !mayEdit.value,
                  "data-field": "mr-redacted"
                }, null, 8, _hoisted_20$7), [
                  [vue.vModelCheckbox, f.redacted]
                ]),
                vue.createTextVNode(
                  " " + vue.toDisplayString(vue.unref(t)("ld_redact")),
                  1
                  /* TEXT */
                )
              ])
            ]),
            vue.createElementVNode("div", _hoisted_21$7, [
              f.kind === "report" ? (vue.openBlock(), vue.createElementBlock("label", _hoisted_22$5, [
                vue.createElementVNode(
                  "span",
                  _hoisted_23$5,
                  vue.toDisplayString(vue.unref(t)("ld_med_diagnosis")),
                  1
                  /* TEXT */
                ),
                vue.withDirectives(vue.createElementVNode("textarea", {
                  "onUpdate:modelValue": _cache[12] || (_cache[12] = ($event) => f.diagnosis = $event),
                  class: "pg-input ld-text",
                  rows: "3",
                  readonly: !mayEdit.value,
                  "data-field": "mr-diag"
                }, null, 8, _hoisted_24$5), [
                  [vue.vModelText, f.diagnosis]
                ])
              ])) : vue.createCommentVNode("v-if", true),
              f.kind === "death" ? (vue.openBlock(), vue.createElementBlock("label", _hoisted_25$5, [
                vue.createElementVNode(
                  "span",
                  _hoisted_26$4,
                  vue.toDisplayString(vue.unref(t)("ld_med_circumstances")),
                  1
                  /* TEXT */
                ),
                vue.withDirectives(vue.createElementVNode("textarea", {
                  "onUpdate:modelValue": _cache[13] || (_cache[13] = ($event) => f.circumstances = $event),
                  class: "pg-input ld-text",
                  rows: "3",
                  readonly: !mayEdit.value,
                  "data-field": "mr-circ"
                }, null, 8, _hoisted_27$4), [
                  [vue.vModelText, f.circumstances]
                ])
              ])) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("label", _hoisted_28$4, [
                vue.createElementVNode(
                  "span",
                  _hoisted_29$4,
                  vue.toDisplayString(vue.unref(t)("ld_med_notes")),
                  1
                  /* TEXT */
                ),
                vue.withDirectives(vue.createElementVNode("textarea", {
                  "onUpdate:modelValue": _cache[14] || (_cache[14] = ($event) => f.body = $event),
                  class: "pg-input ld-text ld-ruled",
                  rows: "8",
                  readonly: !mayEdit.value,
                  "data-field": "mr-body"
                }, null, 8, _hoisted_30$4), [
                  [vue.vModelText, f.body]
                ])
              ]),
              f.kind === "report" && f.followUp ? (vue.openBlock(), vue.createElementBlock("label", _hoisted_31$4, [
                vue.createElementVNode(
                  "span",
                  _hoisted_32$4,
                  vue.toDisplayString(vue.unref(t)("ld_med_follow_notes")),
                  1
                  /* TEXT */
                ),
                vue.withDirectives(vue.createElementVNode("textarea", {
                  "onUpdate:modelValue": _cache[15] || (_cache[15] = ($event) => f.followUpNotes = $event),
                  class: "pg-input ld-text",
                  rows: "3",
                  readonly: !mayEdit.value,
                  "data-field": "mr-fnotes"
                }, null, 8, _hoisted_33$4), [
                  [vue.vModelText, f.followUpNotes]
                ])
              ])) : vue.createCommentVNode("v-if", true)
            ])
          ]),
          vue.createElementVNode("div", _hoisted_34$4, [
            mayEdit.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              busy: busy.value,
              "data-act": "mr-save",
              onClick: save
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(rec.value ? vue.unref(t)("ld_save") : vue.unref(t)("ld_med_write")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["busy"])) : vue.createCommentVNode("v-if", true),
            rec.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 1,
              variant: "quiet",
              "data-act": "mr-print",
              onClick: _cache[16] || (_cache[16] = ($event) => vue.unref(go)("print", { type: "med", id: rec.value.id }))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_print")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            _cache[19] || (_cache[19] = vue.createElementVNode(
              "span",
              { class: "pg-grow" },
              null,
              -1
              /* HOISTED */
            )),
            rec.value && vue.unref(can)("records_delete") ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 2 },
              [
                !rec.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "quiet",
                  onClick: _cache[17] || (_cache[17] = ($event) => archive(false))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_archive")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 1,
                  variant: "quiet",
                  onClick: _cache[18] || (_cache[18] = ($event) => archive(true))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_restore")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }))
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ])
        ]);
      };
    }
  };
  const _hoisted_1$c = { class: "ld-page" };
  const _hoisted_2$b = { class: "pg-line ld-toolbar" };
  const _hoisted_3$b = ["placeholder"];
  const _hoisted_4$b = { class: "pg-table-wrap pg-grow" };
  const _hoisted_5$b = { class: "pg-table ld-table" };
  const _hoisted_6$b = ["data-medcase", "onClick"];
  const _hoisted_7$b = { class: "pg-num" };
  const _hoisted_8$a = { class: "pg-num pg-muted" };
  const _hoisted_9$a = { key: 0 };
  const _hoisted_10$a = {
    colspan: "6",
    class: "pg-empty"
  };
  const _hoisted_11$a = {
    key: 0,
    class: "pg-line"
  };
  const _sfc_main$c = {
    __name: "MedCases",
    setup(__props) {
      const status = vue.ref("open");
      const states = ["open", "referred", "closed"].map((k) => ({ value: k, label: t("ld_mcs_" + k) }));
      const q = vue.ref("");
      const list = usePaged("med.case.list", () => ({ status: status.value, q: q.value.trim() || null }), ["med_case"]);
      vue.onMounted(() => list.load(true));
      vue.watch(status, () => list.load(true));
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$c, [
          vue.createElementVNode("div", _hoisted_2$b, [
            vue.unref(can)("medical_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "primary",
              "data-act": "mc-new",
              onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("medcase", { create: true }))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_med_case_new")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: status.value,
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => status.value = $event),
              options: vue.unref(states),
              "data-field": "mc-status"
            }, null, 8, ["modelValue", "options"]),
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => q.value = $event),
              class: "pg-input ld-search",
              type: "text",
              placeholder: vue.unref(t)("ld_find_words"),
              "data-field": "mc-q",
              onKeydown: _cache[3] || (_cache[3] = vue.withKeys(($event) => vue.unref(list).load(true), ["enter"]))
            }, null, 40, _hoisted_3$b), [
              [vue.vModelText, q.value]
            ])
          ]),
          vue.createElementVNode("div", _hoisted_4$b, [
            vue.createElementVNode("table", _hoisted_5$b, [
              vue.createElementVNode("thead", null, [
                vue.createElementVNode("tr", null, [
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_number")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_med_patient")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_title")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_case_lead")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_col_status")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "th",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_case_touched")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(list).rows.value, (c) => {
                    return vue.openBlock(), vue.createElementBlock("tr", {
                      key: c.id,
                      class: "ld-click",
                      "data-medcase": c.id,
                      onClick: ($event) => vue.unref(go)("medcase", { id: c.id })
                    }, [
                      vue.createElementVNode(
                        "td",
                        _hoisted_7$b,
                        vue.toDisplayString(c.number),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(c.patient.name),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(c.title),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(c.lead.name),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("td", null, [
                        vue.createVNode(_component_PgPill, {
                          variant: vue.unref(tone)(c.status)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_mcs_" + c.status)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"])
                      ]),
                      vue.createElementVNode(
                        "td",
                        _hoisted_8$a,
                        vue.toDisplayString(vue.unref(ago)(c.updatedAt)),
                        1
                        /* TEXT */
                      )
                    ], 8, _hoisted_6$b);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !vue.unref(list).rows.value.length && !vue.unref(list).busy.value ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_9$a, [
                  vue.createElementVNode(
                    "td",
                    _hoisted_10$a,
                    vue.toDisplayString(vue.unref(t)("ld_none")),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ]),
          vue.unref(list).more.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_11$a, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              onClick: _cache[4] || (_cache[4] = ($event) => vue.unref(list).load(false))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_more")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$b = { class: "ld-page ld-scroll" };
  const _hoisted_2$a = { class: "pg-line" };
  const _hoisted_3$a = { class: "ld-name pg-grow" };
  const _hoisted_4$a = { class: "pg-num pg-muted" };
  const _hoisted_5$a = { class: "ld-cols" };
  const _hoisted_6$a = { class: "ld-col ld-sheet pg-stack" };
  const _hoisted_7$a = { class: "pg-label" };
  const _hoisted_8$9 = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_9$9 = { class: "pg-line" };
  const _hoisted_10$9 = ["placeholder"];
  const _hoisted_11$9 = { class: "pg-field" };
  const _hoisted_12$8 = { class: "pg-label" };
  const _hoisted_13$8 = { class: "pg-field" };
  const _hoisted_14$7 = { class: "pg-label" };
  const _hoisted_15$6 = { class: "pg-line" };
  const _hoisted_16$6 = {
    key: 0,
    class: "ld-col pg-stack"
  };
  const _hoisted_17$6 = { class: "pg-line" };
  const _hoisted_18$6 = { class: "pg-label pg-grow" };
  const _hoisted_19$6 = { class: "pg-num pg-muted ld-small" };
  const _hoisted_20$6 = { class: "pg-label ld-gap" };
  const _hoisted_21$6 = { class: "ld-note-head" };
  const _hoisted_22$4 = { class: "pg-num pg-muted ld-small" };
  const _hoisted_23$4 = { class: "ld-prose" };
  const _hoisted_24$4 = ["placeholder"];
  const _hoisted_25$4 = { class: "pg-line" };
  const _sfc_main$b = {
    __name: "MedCase",
    props: { arg: { type: Object, default: () => ({}) } },
    setup(__props) {
      const props = __props;
      const c = vue.ref(null);
      const f = vue.reactive({ charId: null, name: "", title: "", summary: "", status: "open" });
      const pick = vue.reactive({ q: "", rows: [] });
      const note = vue.ref("");
      const states = ["open", "referred", "closed"].map((k) => ({ value: k, label: t("ld_mcs_" + k) }));
      function fill(v) {
        c.value = v;
        Object.assign(f, { charId: v.patient.charId || null, name: v.patient.name, title: v.title, summary: v.summary, status: v.status });
      }
      async function load(id) {
        const r = await ask("med.case.get", { id });
        if (r.ok) fill(r.value);
        else toast(r.message);
      }
      vue.onMounted(async () => {
        if (props.arg.id) return load(props.arg.id);
        if (props.arg.charId) {
          const r = await ask("med.patient", { charId: props.arg.charId });
          if (r.ok) {
            f.charId = r.value.charId;
            f.name = r.value.name;
          }
        }
      });
      vue.watch(() => S.push.n, () => {
        if (c.value && S.push.data && S.push.data.kind === "med_case" && S.push.data.id === c.value.id) load(c.value.id);
      });
      async function find() {
        if (pick.q.trim().length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        const r = await ask("person.search", { q: pick.q });
        pick.rows = r.ok ? r.value.rows : [];
      }
      async function save() {
        const v = await act("med.case.save", {
          id: c.value ? c.value.id : null,
          charId: f.charId,
          name: f.charId ? null : f.name,
          title: f.title,
          summary: f.summary,
          status: f.status
        }, t("ld_saved"));
        if (v) {
          sndPen();
          fill(v);
        }
      }
      async function addNote() {
        if (!note.value.trim()) return;
        const v = await act("med.case.note", { id: c.value.id, text: note.value });
        if (v) {
          fill(v);
          note.value = "";
          sndPen();
        }
      }
      async function archive(restore) {
        const v = await act("med.case.archive", { id: c.value.id, restore }, restore ? t("ld_restored") : t("ld_archived_done"));
        if (v) load(c.value.id);
      }
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$b, [
          vue.createElementVNode("div", _hoisted_2$a, [
            vue.createElementVNode(
              "h2",
              _hoisted_3$a,
              vue.toDisplayString(c.value ? c.value.title || c.value.patient.name : vue.unref(t)("ld_med_case_new")),
              1
              /* TEXT */
            ),
            c.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createElementVNode(
                  "span",
                  _hoisted_4$a,
                  vue.toDisplayString(c.value.number),
                  1
                  /* TEXT */
                ),
                vue.createVNode(_component_PgPill, {
                  variant: vue.unref(tone)(c.value.status)
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_mcs_" + c.value.status)),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["variant"]),
                c.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgPill, { key: 0 }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_archived")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ]),
          vue.createElementVNode("div", _hoisted_5$a, [
            vue.createElementVNode("div", _hoisted_6$a, [
              vue.createElementVNode(
                "span",
                _hoisted_7$a,
                vue.toDisplayString(vue.unref(t)("ld_med_patient")),
                1
                /* TEXT */
              ),
              f.charId ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_8$9, [
                vue.createElementVNode(
                  "b",
                  {
                    class: "ld-click",
                    onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("patient", f.charId))
                  },
                  vue.toDisplayString(f.name),
                  1
                  /* TEXT */
                ),
                vue.unref(can)("medical_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "quiet",
                  onClick: _cache[1] || (_cache[1] = ($event) => {
                    f.charId = null;
                    f.name = "";
                  })
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_change")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])) : (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  vue.createElementVNode("div", _hoisted_9$9, [
                    vue.withDirectives(vue.createElementVNode("input", {
                      "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => pick.q = $event),
                      class: "pg-input pg-grow",
                      type: "text",
                      placeholder: vue.unref(t)("ld_search_ph"),
                      "data-field": "mc-pq",
                      onKeydown: vue.withKeys(find, ["enter"])
                    }, null, 40, _hoisted_10$9), [
                      [vue.vModelText, pick.q]
                    ]),
                    vue.createVNode(_component_PgButton, { onClick: find }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_find")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(pick.rows, (r) => {
                      return vue.openBlock(), vue.createBlock(_component_PgRow, {
                        key: r.charId,
                        clickable: "",
                        title: r.name,
                        onClick: ($event) => {
                          f.charId = r.charId;
                          f.name = r.name;
                          pick.rows = [];
                        }
                      }, null, 8, ["title", "onClick"]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  vue.createVNode(_component_PgInput, {
                    modelValue: f.name,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => f.name = $event),
                    label: vue.unref(t)("ld_or_name"),
                    "data-field": "mc-name"
                  }, null, 8, ["modelValue", "label"])
                ],
                64
                /* STABLE_FRAGMENT */
              )),
              vue.createVNode(_component_PgInput, {
                modelValue: f.title,
                "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => f.title = $event),
                label: vue.unref(t)("ld_col_title"),
                "data-field": "mc-title"
              }, null, 8, ["modelValue", "label"]),
              vue.createElementVNode("label", _hoisted_11$9, [
                vue.createElementVNode(
                  "span",
                  _hoisted_12$8,
                  vue.toDisplayString(vue.unref(t)("ld_col_status")),
                  1
                  /* TEXT */
                ),
                vue.createVNode(_component_PgSwitcher, {
                  modelValue: f.status,
                  "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => f.status = $event),
                  options: vue.unref(states),
                  "data-field": "mc-st"
                }, null, 8, ["modelValue", "options"])
              ]),
              vue.createElementVNode("label", _hoisted_13$8, [
                vue.createElementVNode(
                  "span",
                  _hoisted_14$7,
                  vue.toDisplayString(vue.unref(t)("ld_case_summary")),
                  1
                  /* TEXT */
                ),
                vue.withDirectives(vue.createElementVNode(
                  "textarea",
                  {
                    "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => f.summary = $event),
                    class: "pg-input ld-text ld-ruled",
                    rows: "5",
                    "data-field": "mc-summary"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ), [
                  [vue.vModelText, f.summary]
                ])
              ]),
              vue.createElementVNode("div", _hoisted_15$6, [
                vue.unref(can)("medical_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "primary",
                  "data-act": "mc-save",
                  onClick: save
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(c.value ? vue.unref(t)("ld_save") : vue.unref(t)("ld_med_case_open")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                c.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 1,
                  variant: "quiet",
                  onClick: _cache[7] || (_cache[7] = ($event) => vue.unref(go)("print", { type: "med_case", id: c.value.id }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_print")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                _cache[13] || (_cache[13] = vue.createElementVNode(
                  "span",
                  { class: "pg-grow" },
                  null,
                  -1
                  /* HOISTED */
                )),
                c.value && vue.unref(can)("records_delete") ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 2 },
                  [
                    !c.value.archived ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 0,
                      variant: "quiet",
                      onClick: _cache[8] || (_cache[8] = ($event) => archive(false))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_archive")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 1,
                      variant: "quiet",
                      onClick: _cache[9] || (_cache[9] = ($event) => archive(true))
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_restore")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ])
            ]),
            c.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_16$6, [
              vue.createElementVNode("div", _hoisted_17$6, [
                vue.createElementVNode(
                  "span",
                  _hoisted_18$6,
                  vue.toDisplayString(vue.unref(t)("ld_med_records")),
                  1
                  /* TEXT */
                ),
                vue.unref(can)("medical_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "quiet",
                  onClick: _cache[10] || (_cache[10] = ($event) => vue.unref(go)("med", { create: true, kind: "report", charId: c.value.patient.charId, caseId: c.value.id }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_med_new_report")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true),
                vue.unref(can)("medical_write") ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 1,
                  variant: "quiet",
                  onClick: _cache[11] || (_cache[11] = ($event) => vue.unref(go)("med", { create: true, kind: "procedure", charId: c.value.patient.charId, caseId: c.value.id }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_med_new_procedure")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ]),
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(c.value.records, (r) => {
                  return vue.openBlock(), vue.createBlock(_component_PgRow, {
                    key: r.id,
                    clickable: "",
                    title: r.title,
                    onClick: ($event) => vue.unref(go)("med", { id: r.id })
                  }, {
                    actions: vue.withCtx(() => [
                      vue.createElementVNode(
                        "span",
                        _hoisted_19$6,
                        vue.toDisplayString(r.number) + " · " + vue.toDisplayString(vue.unref(when)(r.occurredAt, true)),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 2
                    /* DYNAMIC */
                  }, 1032, ["title", "onClick"]);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              vue.createElementVNode(
                "span",
                _hoisted_20$6,
                vue.toDisplayString(vue.unref(t)("ld_med_notes")),
                1
                /* TEXT */
              ),
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(c.value.notes, (n) => {
                  return vue.openBlock(), vue.createElementBlock("div", {
                    key: n.id,
                    class: "ld-note pg-box"
                  }, [
                    vue.createElementVNode("div", _hoisted_21$6, [
                      vue.createElementVNode(
                        "b",
                        null,
                        vue.toDisplayString(n.by),
                        1
                        /* TEXT */
                      ),
                      _cache[14] || (_cache[14] = vue.createElementVNode(
                        "span",
                        { class: "pg-grow" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode(
                        "span",
                        _hoisted_22$4,
                        vue.toDisplayString(vue.unref(when)(n.at)),
                        1
                        /* TEXT */
                      )
                    ]),
                    vue.createElementVNode(
                      "p",
                      _hoisted_23$4,
                      vue.toDisplayString(n.body),
                      1
                      /* TEXT */
                    )
                  ]);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              vue.unref(can)("medical_write") && !c.value.archived ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  vue.withDirectives(vue.createElementVNode("textarea", {
                    "onUpdate:modelValue": _cache[12] || (_cache[12] = ($event) => note.value = $event),
                    class: "pg-input ld-text",
                    rows: "3",
                    placeholder: vue.unref(t)("ld_note_ph"),
                    "data-field": "mc-note"
                  }, null, 8, _hoisted_24$4), [
                    [vue.vModelText, note.value]
                  ]),
                  vue.createElementVNode("div", _hoisted_25$4, [
                    vue.createVNode(_component_PgButton, {
                      "data-act": "mc-addnote",
                      onClick: addNote
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_add_note")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ])
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true)
            ])) : vue.createCommentVNode("v-if", true)
          ])
        ]);
      };
    }
  };
  const _hoisted_1$a = { class: "ld-page ld-scroll" };
  const _hoisted_2$9 = { class: "ld-name" };
  const _hoisted_3$9 = { class: "ld-line" };
  const _hoisted_4$9 = { class: "pg-num" };
  const _hoisted_5$9 = {
    key: 0,
    class: "pg-line ld-toolbar ld-wrap"
  };
  const _hoisted_6$9 = { class: "ld-cols" };
  const _hoisted_7$9 = { class: "ld-col pg-stack" };
  const _hoisted_8$8 = { class: "pg-label" };
  const _hoisted_9$8 = { class: "pg-num pg-muted ld-small" };
  const _hoisted_10$8 = { class: "ld-col pg-stack" };
  const _hoisted_11$8 = { class: "pg-label" };
  const _sfc_main$a = {
    __name: "MedPatient",
    props: { charId: { type: String, required: true } },
    setup(__props) {
      const props = __props;
      const p = vue.ref(null);
      vue.onMounted(async () => {
        const r = await ask("med.patient", { charId: props.charId });
        if (r.ok) p.value = r.value;
        else toast(r.message);
      });
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$a, [
          !p.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_loading")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              vue.createElementVNode(
                "h2",
                _hoisted_2$9,
                vue.toDisplayString(p.value.name),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_3$9, [
                p.value.dob ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_col_born")) + " ",
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      _hoisted_4$9,
                      vue.toDisplayString(p.value.dob),
                      1
                      /* TEXT */
                    )
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ]),
              vue.unref(can)("medical_write") ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_5$9, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(go)("med", { create: true, kind: "report", charId: p.value.charId }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_med_new_report")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: _cache[1] || (_cache[1] = ($event) => vue.unref(go)("med", { create: true, kind: "procedure", charId: p.value.charId }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_med_new_procedure")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(go)("med", { create: true, kind: "death", charId: p.value.charId }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_med_new_death")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: _cache[3] || (_cache[3] = ($event) => vue.unref(go)("medcase", { create: true, charId: p.value.charId }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_med_case_new")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })
              ])) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_6$9, [
                vue.createElementVNode("div", _hoisted_7$9, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_8$8,
                    vue.toDisplayString(vue.unref(t)("ld_med_records")),
                    1
                    /* TEXT */
                  ),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(p.value.records, (r) => {
                      return vue.openBlock(), vue.createBlock(_component_PgRow, {
                        key: r.id,
                        clickable: "",
                        title: vue.unref(t)("ld_mk_" + r.kind) + ": " + r.title,
                        onClick: ($event) => vue.unref(go)("med", { id: r.id })
                      }, {
                        actions: vue.withCtx(() => [
                          vue.createElementVNode(
                            "span",
                            _hoisted_9$8,
                            vue.toDisplayString(r.number) + " · " + vue.toDisplayString(vue.unref(when)(r.occurredAt, true)),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["title", "onClick"]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  !p.value.records.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_none")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true)
                ]),
                vue.createElementVNode("div", _hoisted_10$8, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_11$8,
                    vue.toDisplayString(vue.unref(t)("ld_tab_med_cases")),
                    1
                    /* TEXT */
                  ),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(p.value.cases, (c) => {
                      return vue.openBlock(), vue.createBlock(_component_PgRow, {
                        key: c.id,
                        clickable: "",
                        title: c.title || vue.unref(t)("ld_med_case"),
                        onClick: ($event) => vue.unref(go)("medcase", { id: c.id })
                      }, {
                        actions: vue.withCtx(() => [
                          vue.createVNode(_component_PgPill, {
                            variant: vue.unref(tone)(c.status)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_mcs_" + c.status)),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["variant"])
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["title", "onClick"]);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  !p.value.cases.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_none")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true)
                ])
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$9 = {
    class: "bt-tiles pg-scroll",
    role: "listbox"
  };
  const _hoisted_2$8 = ["aria-selected", "title", "data-tile", "onClick"];
  const _hoisted_3$8 = { class: "bt-tile-pic" };
  const _hoisted_4$8 = ["src", "onError"];
  const _hoisted_5$8 = {
    key: 1,
    class: "bt-tile-glyph"
  };
  const _hoisted_6$8 = { class: "bt-tile-name" };
  const _hoisted_7$8 = {
    key: 0,
    class: "bt-tile-n pg-num"
  };
  const _sfc_main$9 = {
    __name: "ItemTiles",
    props: {
      // [{ key, kind: item|weapon|money, name, label, count, dim }]
      tiles: { type: Array, required: true },
      imageBase: { type: String, default: "" },
      modelValue: { type: [String, Number], default: null }
    },
    emits: ["update:modelValue"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const broken = vue.reactive({});
      function src(tile) {
        if (!props.imageBase || !tile.name || tile.kind === "money" || broken[tile.key]) return "";
        return props.imageBase + encodeURIComponent(String(tile.name)) + ".png";
      }
      function glyph(tile) {
        if (tile.kind === "money") return "$";
        return String(tile.label || tile.name || "?").trim().charAt(0).toUpperCase() || "?";
      }
      function pick(tile) {
        emit("update:modelValue", props.modelValue === tile.key ? null : tile.key);
      }
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$9, [
          (vue.openBlock(true), vue.createElementBlock(
            vue.Fragment,
            null,
            vue.renderList(__props.tiles, (tile) => {
              return vue.openBlock(), vue.createElementBlock("button", {
                key: tile.key,
                type: "button",
                role: "option",
                class: vue.normalizeClass(["bt-tile", { "is-on": __props.modelValue === tile.key, "is-dim": tile.dim }]),
                "aria-selected": __props.modelValue === tile.key,
                title: tile.label,
                "data-tile": tile.key,
                onClick: ($event) => pick(tile)
              }, [
                vue.createElementVNode("span", _hoisted_3$8, [
                  src(tile) ? (vue.openBlock(), vue.createElementBlock("img", {
                    key: 0,
                    src: src(tile),
                    alt: "",
                    draggable: "false",
                    onError: ($event) => broken[tile.key] = true
                  }, null, 40, _hoisted_4$8)) : (vue.openBlock(), vue.createElementBlock(
                    "span",
                    _hoisted_5$8,
                    vue.toDisplayString(glyph(tile)),
                    1
                    /* TEXT */
                  ))
                ]),
                vue.createElementVNode(
                  "span",
                  _hoisted_6$8,
                  vue.toDisplayString(tile.label),
                  1
                  /* TEXT */
                ),
                tile.count ? (vue.openBlock(), vue.createElementBlock(
                  "span",
                  _hoisted_7$8,
                  vue.toDisplayString(tile.count),
                  1
                  /* TEXT */
                )) : vue.createCommentVNode("v-if", true)
              ], 10, _hoisted_2$8);
            }),
            128
            /* KEYED_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$8 = {
    class: "jp",
    "data-jail": ""
  };
  const _hoisted_2$7 = { class: "jp-head" };
  const _hoisted_3$7 = { class: "pg-title jp-title" };
  const _hoisted_4$7 = { class: "bt-name" };
  const _hoisted_5$7 = {
    key: 1,
    class: "pg-muted"
  };
  const _hoisted_6$7 = {
    key: 0,
    class: "jp-body"
  };
  const _hoisted_7$7 = { class: "jp-nav pg-scroll" };
  const _hoisted_8$7 = { class: "pg-num jp-n" };
  const _hoisted_9$7 = { class: "pg-label jp-sep" };
  const _hoisted_10$7 = ["data-place", "title", "onClick"];
  const _hoisted_11$7 = {
    key: 0,
    class: "jp-here"
  };
  const _hoisted_12$7 = { class: "pg-num jp-n" };
  const _hoisted_13$7 = { class: "pg-num jp-n" };
  const _hoisted_14$6 = { class: "jp-main" };
  const _hoisted_15$5 = {
    key: 1,
    class: "jp-list pg-scroll"
  };
  const _hoisted_16$5 = ["data-held"];
  const _hoisted_17$5 = { class: "jp-row-main" };
  const _hoisted_18$5 = { class: "pg-muted ld-small" };
  const _hoisted_19$5 = { class: "pg-num jp-left" };
  const _hoisted_20$5 = {
    class: "jp-cards pg-scroll",
    role: "listbox"
  };
  const _hoisted_21$5 = ["aria-selected", "data-jail-id", "onClick"];
  const _hoisted_22$3 = { class: "jp-card-name" };
  const _hoisted_23$3 = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_24$3 = { class: "jp-card-foot pg-num" };
  const _hoisted_25$3 = ["aria-selected", "data-jail-id", "onClick"];
  const _hoisted_26$3 = { class: "jp-card-name" };
  const _hoisted_27$3 = { class: "bt-why" };
  const _hoisted_28$3 = { class: "jp-foot" };
  const _hoisted_29$3 = { class: "jp-form" };
  const _hoisted_30$3 = { class: "pg-field" };
  const _hoisted_31$3 = { class: "pg-label" };
  const _hoisted_32$3 = { class: "jp-time" };
  const _hoisted_33$3 = ["data-min", "onClick"];
  const _hoisted_34$3 = ["max"];
  const _hoisted_35$3 = {
    key: 0,
    class: "pg-field jp-reason"
  };
  const _hoisted_36$2 = { class: "pg-label" };
  const _hoisted_37$2 = ["placeholder"];
  const _hoisted_38$2 = { class: "jp-go" };
  const _hoisted_39$2 = {
    class: "bt-why pg-grow",
    "data-why": "jail"
  };
  const _sfc_main$8 = {
    __name: "JailPicker",
    props: {
      stateLabel: { type: Function, required: true },
      stateTone: { type: Function, required: true }
    },
    emits: ["back"],
    setup(__props, { emit: __emit }) {
      const emit = __emit;
      const L = vue.ref(null);
      const place = vue.ref("");
      const choice = vue.ref("");
      const minutes = vue.ref(15);
      const reason = vue.ref("");
      const busy = vue.ref("");
      const sure = vue.ref(null);
      const arr = (v) => Array.isArray(v) ? v : [];
      const person = vue.computed(() => L.value && L.value.person || null);
      const prisons = vue.computed(() => arr(L.value && L.value.prisons));
      const towns = vue.computed(() => arr(L.value && L.value.towns));
      const held = vue.computed(() => arr(L.value && L.value.held));
      const townName = (x) => x.name || t("ld_jp_other");
      const town = vue.computed(() => towns.value.find((x) => "town:" + x.name === place.value) || null);
      const cell = vue.computed(() => {
        for (const x of towns.value) {
          const c = arr(x.cells).find((y) => y.id === choice.value);
          if (c) return c;
        }
        return null;
      });
      const prison = vue.computed(() => prisons.value.find((p) => p.id === choice.value) || null);
      const picked = vue.computed(() => prison.value || cell.value);
      async function load() {
        if (busy.value) return;
        const r = await ask("belt.jail.list", { key: person.value ? person.value.key : null });
        if (!r.ok) return;
        if (!r.value.done) {
          toast(r.value.why || t("ld_err_failed"));
          emit("back");
          return;
        }
        take(r.value.list);
      }
      function take(list) {
        if (!list) return;
        const first = !L.value;
        L.value = list;
        if (first) start();
      }
      function start() {
        for (const x of towns.value) {
          const c = arr(x.cells).find((y) => y.near && y.ok);
          if (c) {
            place.value = "town:" + x.name;
            choose(c.id);
            return;
          }
        }
        if (prisons.value.length) {
          place.value = "prisons";
          choose((prisons.value.find((p) => p.default) || prisons.value[0]).id);
        } else place.value = towns.value.length ? "town:" + towns.value[0].name : "held";
      }
      const kindMinutes = vue.computed(() => L.value && L.value.minutes && L.value.minutes[cell.value ? "cell" : "prison"] || { max: 60 });
      const maxMinutes = vue.computed(() => Math.max(1, Math.floor(kindMinutes.value.max || 60)));
      function capMinutes() {
        const n = Math.floor(Number(minutes.value));
        if (Number.isFinite(n) && n > maxMinutes.value) minutes.value = maxMinutes.value;
      }
      function fixMinutes() {
        const n = Math.floor(Number(minutes.value));
        minutes.value = Number.isFinite(n) ? Math.min(maxMinutes.value, Math.max(1, n)) : 1;
      }
      const chips = vue.computed(() => [5, 10, 15, 30, 60, 120].filter((m) => m <= (kindMinutes.value.max || 60)));
      vue.watch(kindMinutes, (k) => {
        if (minutes.value > k.max) minutes.value = Math.floor(k.max);
      });
      function choose(id) {
        choice.value = id;
      }
      function open(p) {
        place.value = p;
        sure.value = null;
        if (p === "prisons") choose((prisons.value.find((x) => x.default) || prisons.value[0]).id);
        else if (p !== "held") {
          const c = town.value && arr(town.value.cells).find((x) => x.ok);
          choose(c ? c.id : "");
        }
      }
      const why = vue.computed(() => {
        if (!person.value) return t("ld_bt_nobody");
        if (!person.value.ok) return person.value.why || "";
        if (cell.value && !cell.value.ok) return cell.value.why || "";
        if (!picked.value) return town.value ? (arr(town.value.cells)[0] || {}).why || t("ld_jp_choose") : t("ld_jp_choose");
        return "";
      });
      const action = vue.computed(() => picked.value ? t(cell.value ? "ld_jp_hold" : "ld_jp_send", picked.value.label, minutes.value) : t("ld_jp_choose"));
      async function send() {
        if (busy.value || why.value) return;
        busy.value = "send";
        const where = picked.value.label;
        fixMinutes();
        const r = await ask("belt.jail.send", { key: person.value.key, place: choice.value, minutes: minutes.value, reason: reason.value });
        busy.value = "";
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        if (r.value.done) {
          const v = r.value.value || {};
          toast(t("ld_jp_sent", v.name, v.place || where, v.minutes || minutes.value), true);
          reason.value = "";
        } else if (r.value.why) toast(r.value.why);
        take(r.value.list);
      }
      function clock(s) {
        s = Math.max(0, Math.floor(Number(s) || 0));
        const h = Math.floor(s / 3600), m = Math.floor(s % 3600 / 60);
        return (h ? h + ":" + String(m).padStart(2, "0") : m) + ":" + String(s % 60).padStart(2, "0");
      }
      async function change(what, h, n) {
        if (busy.value) return;
        if (what === "out" && sure.value !== h.key) {
          sure.value = h.key;
          return;
        }
        sure.value = null;
        busy.value = what + h.key;
        const r = await ask("belt.jail." + what, { held: h.key, minutes: n, key: person.value ? person.value.key : null });
        busy.value = "";
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        if (!r.value.done) {
          if (r.value.why) toast(r.value.why);
        } else if (what === "out") toast(t("ld_jp_out_done", h.name), true);
        take(r.value.list);
      }
      let poll = null, tick = null;
      vue.onMounted(() => {
        load();
        poll = setInterval(load, 2e3);
        tick = setInterval(() => {
          held.value.forEach((h) => {
            if (h.left > 0) h.left -= 1;
          });
        }, 1e3);
      });
      vue.onUnmounted(() => {
        clearInterval(poll);
        clearInterval(tick);
      });
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$8, [
          vue.createElementVNode("header", _hoisted_2$7, [
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "jp-back",
              onClick: _cache[0] || (_cache[0] = ($event) => emit("back"))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  "‹ " + vue.toDisplayString(vue.unref(t)("ld_back")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }),
            vue.createElementVNode(
              "h2",
              _hoisted_3$7,
              vue.toDisplayString(vue.unref(t)("ld_jp_title")),
              1
              /* TEXT */
            ),
            _cache[7] || (_cache[7] = vue.createElementVNode(
              "span",
              { class: "pg-grow" },
              null,
              -1
              /* HOISTED */
            )),
            person.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createElementVNode(
                  "b",
                  _hoisted_4$7,
                  vue.toDisplayString(person.value.name),
                  1
                  /* TEXT */
                ),
                vue.createVNode(_component_PgPill, {
                  variant: __props.stateTone(person.value.state)
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(__props.stateLabel(person.value.state)),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["variant"])
              ],
              64
              /* STABLE_FRAGMENT */
            )) : L.value ? (vue.openBlock(), vue.createElementBlock(
              "span",
              _hoisted_5$7,
              vue.toDisplayString(vue.unref(t)("ld_bt_nobody")),
              1
              /* TEXT */
            )) : vue.createCommentVNode("v-if", true)
          ]),
          L.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_6$7, [
            vue.createElementVNode("nav", _hoisted_7$7, [
              prisons.value.length ? (vue.openBlock(), vue.createElementBlock(
                "button",
                {
                  key: 0,
                  type: "button",
                  class: vue.normalizeClass(["jp-tab", { "is-on": place.value === "prisons" }]),
                  "data-place": "prisons",
                  onClick: _cache[1] || (_cache[1] = ($event) => open("prisons"))
                },
                [
                  vue.createElementVNode(
                    "span",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_jp_prisons")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_8$7,
                    vue.toDisplayString(prisons.value.length),
                    1
                    /* TEXT */
                  )
                ],
                2
                /* CLASS */
              )) : vue.createCommentVNode("v-if", true),
              towns.value.length ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  vue.createElementVNode(
                    "span",
                    _hoisted_9$7,
                    vue.toDisplayString(vue.unref(t)("ld_jp_cells")),
                    1
                    /* TEXT */
                  ),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(towns.value, (x) => {
                      return vue.openBlock(), vue.createElementBlock("button", {
                        key: x.name,
                        type: "button",
                        class: vue.normalizeClass(["jp-tab", { "is-on": place.value === "town:" + x.name }]),
                        "data-place": "town:" + x.name,
                        title: x.here ? vue.unref(t)("ld_jp_here") : null,
                        onClick: ($event) => open("town:" + x.name)
                      }, [
                        vue.createElementVNode("span", null, [
                          vue.createTextVNode(
                            vue.toDisplayString(townName(x)),
                            1
                            /* TEXT */
                          ),
                          x.here ? (vue.openBlock(), vue.createElementBlock("i", _hoisted_11$7)) : vue.createCommentVNode("v-if", true)
                        ]),
                        vue.createElementVNode(
                          "span",
                          _hoisted_12$7,
                          vue.toDisplayString(x.free) + "/" + vue.toDisplayString(arr(x.cells).length),
                          1
                          /* TEXT */
                        )
                      ], 10, _hoisted_10$7);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  ))
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true),
              _cache[8] || (_cache[8] = vue.createElementVNode(
                "span",
                { class: "pg-grow" },
                null,
                -1
                /* HOISTED */
              )),
              vue.createElementVNode(
                "button",
                {
                  type: "button",
                  class: vue.normalizeClass(["jp-tab jp-tab--held", { "is-on": place.value === "held" }]),
                  "data-place": "held",
                  onClick: _cache[2] || (_cache[2] = ($event) => open("held"))
                },
                [
                  vue.createElementVNode(
                    "span",
                    null,
                    vue.toDisplayString(vue.unref(t)("ld_jp_held")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_13$7,
                    vue.toDisplayString(held.value.length),
                    1
                    /* TEXT */
                  )
                ],
                2
                /* CLASS */
              )
            ]),
            vue.createElementVNode("section", _hoisted_14$6, [
              vue.createCommentVNode(" who is held, and for how long "),
              place.value === "held" ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  !held.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)(prisons.value.length || towns.value.length ? "ld_jp_held_none" : "ld_jp_none")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_15$5, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(held.value, (h) => {
                        return vue.openBlock(), vue.createElementBlock("div", {
                          key: h.key,
                          class: "jp-row",
                          "data-held": h.key
                        }, [
                          vue.createElementVNode("div", _hoisted_17$5, [
                            vue.createElementVNode(
                              "b",
                              null,
                              vue.toDisplayString(h.name),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("span", _hoisted_18$5, [
                              vue.createTextVNode(
                                vue.toDisplayString(h.place),
                                1
                                /* TEXT */
                              ),
                              h.by ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 0 },
                                [
                                  vue.createTextVNode(
                                    " · " + vue.toDisplayString(vue.unref(t)("ld_jp_by", h.by)),
                                    1
                                    /* TEXT */
                                  )
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : vue.createCommentVNode("v-if", true),
                              h.reason ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 1 },
                                [
                                  vue.createTextVNode(
                                    " · " + vue.toDisplayString(h.reason),
                                    1
                                    /* TEXT */
                                  )
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : vue.createCommentVNode("v-if", true)
                            ])
                          ]),
                          vue.createElementVNode(
                            "span",
                            _hoisted_19$5,
                            vue.toDisplayString(clock(h.left)),
                            1
                            /* TEXT */
                          ),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            class: "pg-num",
                            "data-act": "jp-less",
                            busy: busy.value === "time" + h.key,
                            onClick: ($event) => change("time", h, -5)
                          }, {
                            default: vue.withCtx(() => _cache[9] || (_cache[9] = [
                              vue.createTextVNode("−5")
                            ])),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["busy", "onClick"]),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            class: "pg-num",
                            "data-act": "jp-more",
                            busy: busy.value === "time" + h.key,
                            onClick: ($event) => change("time", h, 5)
                          }, {
                            default: vue.withCtx(() => _cache[10] || (_cache[10] = [
                              vue.createTextVNode("+5")
                            ])),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["busy", "onClick"]),
                          vue.createVNode(_component_PgButton, {
                            variant: sure.value === h.key ? "danger" : "",
                            "data-act": "jp-out",
                            busy: busy.value === "out" + h.key,
                            onClick: ($event) => change("out", h)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)(sure.value === h.key ? "ld_jp_sure" : "ld_jp_out")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["variant", "busy", "onClick"])
                        ], 8, _hoisted_16$5);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ]))
                ],
                64
                /* STABLE_FRAGMENT */
              )) : (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  vue.createCommentVNode(" the places to pick from, then the sentence "),
                  vue.createElementVNode("div", _hoisted_20$5, [
                    place.value === "prisons" ? (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      vue.renderList(prisons.value, (p) => {
                        return vue.openBlock(), vue.createElementBlock("button", {
                          key: p.id,
                          type: "button",
                          role: "option",
                          "aria-selected": choice.value === p.id,
                          "data-jail-id": p.id,
                          class: vue.normalizeClass(["jp-card jp-card--wide", { "is-on": choice.value === p.id }]),
                          onClick: ($event) => choose(p.id)
                        }, [
                          vue.createElementVNode(
                            "b",
                            _hoisted_22$3,
                            vue.toDisplayString(p.label),
                            1
                            /* TEXT */
                          ),
                          p.note ? (vue.openBlock(), vue.createElementBlock(
                            "span",
                            _hoisted_23$3,
                            vue.toDisplayString(p.note),
                            1
                            /* TEXT */
                          )) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode(
                            "span",
                            _hoisted_24$3,
                            vue.toDisplayString(vue.unref(t)("ld_jp_inside", p.inside)),
                            1
                            /* TEXT */
                          )
                        ], 10, _hoisted_21$5);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )) : town.value ? (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      vue.renderList(arr(town.value.cells), (c) => {
                        return vue.openBlock(), vue.createElementBlock("button", {
                          key: c.id,
                          type: "button",
                          role: "option",
                          "aria-selected": choice.value === c.id,
                          "data-jail-id": c.id,
                          class: vue.normalizeClass(["jp-card", { "is-on": choice.value === c.id, "is-off": !c.ok }]),
                          onClick: ($event) => choose(c.id)
                        }, [
                          vue.createElementVNode(
                            "b",
                            _hoisted_26$3,
                            vue.toDisplayString(c.label),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "span",
                            {
                              class: vue.normalizeClass(["jp-card-foot", c.inside >= c.capacity ? "is-full" : "is-free"])
                            },
                            [
                              c.inside >= c.capacity ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 0 },
                                [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_jp_full")),
                                    1
                                    /* TEXT */
                                  )
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : c.capacity > 1 ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 1 },
                                [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_jp_of", c.capacity - c.inside, c.capacity)),
                                    1
                                    /* TEXT */
                                  )
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 2 },
                                [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_jp_free")),
                                    1
                                    /* TEXT */
                                  )
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              ))
                            ],
                            2
                            /* CLASS */
                          )
                        ], 10, _hoisted_25$3);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode(
                    "p",
                    _hoisted_27$3,
                    vue.toDisplayString(vue.unref(t)(place.value === "prisons" ? "ld_jp_prisons_note" : "ld_jp_cells_note")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_28$3, [
                    vue.createElementVNode("div", _hoisted_29$3, [
                      vue.createElementVNode("div", _hoisted_30$3, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_31$3,
                          vue.toDisplayString(vue.unref(t)("ld_jp_time")),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("div", _hoisted_32$3, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(chips.value, (m) => {
                              return vue.openBlock(), vue.createElementBlock("button", {
                                key: m,
                                type: "button",
                                class: vue.normalizeClass(["jp-chip pg-num", { "is-on": minutes.value === m }]),
                                "data-min": m,
                                onClick: ($event) => minutes.value = m
                              }, vue.toDisplayString(m), 11, _hoisted_33$3);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          )),
                          vue.withDirectives(vue.createElementVNode("input", {
                            "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => minutes.value = $event),
                            class: "pg-input pg-num jp-minutes",
                            type: "number",
                            min: "1",
                            max: maxMinutes.value,
                            step: "1",
                            "data-field": "jp-minutes",
                            onFocus: _cache[4] || (_cache[4] = ($event) => $event.target.select()),
                            onMouseup: _cache[5] || (_cache[5] = vue.withModifiers(() => {
                            }, ["prevent"])),
                            onInput: capMinutes,
                            onChange: fixMinutes,
                            onBlur: fixMinutes
                          }, null, 40, _hoisted_34$3), [
                            [
                              vue.vModelText,
                              minutes.value,
                              void 0,
                              { number: true }
                            ]
                          ])
                        ])
                      ]),
                      !cell.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_35$3, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_36$2,
                          vue.toDisplayString(vue.unref(t)("ld_jp_reason")),
                          1
                          /* TEXT */
                        ),
                        vue.withDirectives(vue.createElementVNode("input", {
                          "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => reason.value = $event),
                          class: "pg-input",
                          type: "text",
                          maxlength: "200",
                          placeholder: vue.unref(t)("ld_jp_reason_ph"),
                          "data-field": "jp-reason"
                        }, null, 8, _hoisted_37$2), [
                          [vue.vModelText, reason.value]
                        ])
                      ])) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createElementVNode("div", _hoisted_38$2, [
                      vue.createElementVNode(
                        "span",
                        _hoisted_39$2,
                        vue.toDisplayString(why.value),
                        1
                        /* TEXT */
                      ),
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        disabled: !!why.value,
                        busy: busy.value === "send",
                        "data-act": "jp-send",
                        onClick: send
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(action.value),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["disabled", "busy"])
                    ])
                  ])
                ],
                64
                /* STABLE_FRAGMENT */
              ))
            ])
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$7 = {
    key: 1,
    class: "bt-belt",
    "data-belt": ""
  };
  const _hoisted_2$6 = { class: "bt-col" };
  const _hoisted_3$6 = {
    class: "bt-card bt-duty",
    "data-bt": "duty"
  };
  const _hoisted_4$6 = { class: "pg-title bt-h" };
  const _hoisted_5$6 = { class: "pg-line" };
  const _hoisted_6$6 = {
    key: 0,
    class: "pg-field"
  };
  const _hoisted_7$6 = { class: "pg-label" };
  const _hoisted_8$6 = {
    key: 1,
    class: "pg-field"
  };
  const _hoisted_9$6 = { class: "pg-label" };
  const _hoisted_10$6 = { class: "pg-line" };
  const _hoisted_11$6 = ["placeholder"];
  const _hoisted_12$6 = {
    key: 2,
    class: "bt-figures"
  };
  const _hoisted_13$6 = { class: "pg-label" };
  const _hoisted_14$5 = { class: "pg-num" };
  const _hoisted_15$4 = { key: 0 };
  const _hoisted_16$4 = { class: "pg-label" };
  const _hoisted_17$4 = { class: "pg-num" };
  const _hoisted_18$4 = { class: "pg-label" };
  const _hoisted_19$4 = { class: "pg-num" };
  const _hoisted_20$4 = {
    key: 3,
    class: "ld-warn ld-small"
  };
  const _hoisted_21$4 = {
    key: 1,
    class: "pg-muted ld-small bt-p"
  };
  const _hoisted_22$2 = {
    key: 0,
    class: "bt-card bt-office",
    "data-bt": "office"
  };
  const _hoisted_23$2 = { class: "pg-title bt-h" };
  const _hoisted_24$2 = { class: "pg-line" };
  const _hoisted_25$2 = { class: "bt-name" };
  const _hoisted_26$2 = {
    key: 0,
    class: "bt-pick",
    "data-pick": "give"
  };
  const _hoisted_27$2 = { class: "bt-pick-main" };
  const _hoisted_28$2 = { class: "bt-pick-name" };
  const _hoisted_29$2 = {
    key: 0,
    class: "pg-muted ld-small pg-num"
  };
  const _hoisted_30$2 = {
    key: 1,
    class: "bt-why"
  };
  const _hoisted_31$2 = {
    key: 0,
    class: "bt-grid"
  };
  const _hoisted_32$2 = {
    key: 1,
    class: "bt-why",
    "data-why": "office"
  };
  const _hoisted_33$2 = {
    key: 2,
    class: "bt-why",
    "data-why": "office"
  };
  const _hoisted_34$2 = {
    key: 3,
    class: "bt-cells",
    "data-bt": "cells"
  };
  const _hoisted_35$2 = { class: "pg-label" };
  const _hoisted_36$1 = { class: "ld-small" };
  const _hoisted_37$1 = { class: "pg-num" };
  const _hoisted_38$1 = { class: "bt-col" };
  const _hoisted_39$1 = {
    class: "bt-card bt-person",
    "data-bt": "person"
  };
  const _hoisted_40$1 = { class: "pg-title bt-h" };
  const _hoisted_41$1 = { class: "pg-line" };
  const _hoisted_42$1 = { class: "bt-name" };
  const _hoisted_43$1 = ["data-pocket"];
  const _hoisted_44$1 = { class: "bt-pick-main" };
  const _hoisted_45$1 = { class: "bt-pick-name" };
  const _hoisted_46$1 = { class: "pg-muted ld-small pg-num" };
  const _hoisted_47$1 = {
    key: 1,
    class: "pg-muted ld-small"
  };
  const _hoisted_48$1 = {
    key: 1,
    class: "bt-why"
  };
  const _hoisted_49$1 = { class: "pg-line bt-who" };
  const _hoisted_50$1 = { class: "bt-name" };
  const _hoisted_51$1 = {
    key: 1,
    class: "pg-muted"
  };
  const _hoisted_52$1 = {
    key: 2,
    class: "pg-muted ld-small"
  };
  const _hoisted_53$1 = {
    key: 0,
    class: "bt-grid"
  };
  const _hoisted_54$1 = {
    key: 1,
    class: "bt-why",
    "data-why": "person"
  };
  const _hoisted_55$1 = {
    class: "bt-card bt-books",
    "data-bt": "books"
  };
  const _hoisted_56$1 = { class: "pg-title bt-h" };
  const _hoisted_57$1 = {
    key: 0,
    class: "bt-grid"
  };
  const _hoisted_58$1 = {
    key: 1,
    class: "pg-muted ld-small bt-p"
  };
  const _hoisted_59 = { class: "pg-muted ld-small bt-p" };
  const _sfc_main$7 = {
    __name: "Belt",
    emits: ["ledger", "close"],
    setup(__props, { emit: __emit }) {
      const cash = (n) => "$" + (Number(n) || 0).toFixed(2);
      const emit = __emit;
      const B = vue.computed(() => S.belt || {});
      const near = vue.computed(() => B.value.near || {});
      const duty = vue.computed(() => B.value.duty || null);
      const person = vue.computed(() => near.value.person || null);
      const busy = vue.ref("");
      const callsign = vue.ref(B.value.duty && B.value.duty.callsign || B.value.me && B.value.me.callsign || "");
      const statuses = vue.computed(() => (duty.value && duty.value.statuses || []).filter((s) => s.id !== "off").map((s) => ({ value: s.id, label: s.label })));
      const clock = vue.ref(0);
      let tick = null;
      const elapsed = vue.computed(() => duty.value && duty.value.onDuty ? (Number(duty.value.elapsed) || 0) + clock.value : 0);
      const weekSecs = vue.computed(() => duty.value && duty.value.week ? (Number(duty.value.week.seconds) || 0) + clock.value : 0);
      const paid = vue.computed(() => duty.value && duty.value.payMode === "poggy");
      function hm(s) {
        s = Math.max(0, Math.floor(s));
        const h = Math.floor(s / 3600), m = Math.floor(s % 3600 / 60);
        return h + "h " + String(m).padStart(2, "0") + "m";
      }
      function setCard(card) {
        if (!card || typeof card !== "object") return;
        S.belt.duty = card;
        clock.value = 0;
        if (card.callsign) callsign.value = card.callsign;
      }
      async function toggleDuty() {
        if (busy.value) return;
        busy.value = "duty";
        const on = !(duty.value && duty.value.onDuty);
        const r = await ask("duty.toggle", { on });
        busy.value = "";
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        setCard(r.value);
        toast(t(on ? "ld_bt_on_duty" : "ld_bt_off_duty"), true);
        refresh();
      }
      async function setStatus(id) {
        const r = await ask("duty.status", { status: id });
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        const card = await ask("duty.me", {});
        if (card.ok) setCard(card.value);
      }
      async function saveCallsign() {
        const v = callsign.value.trim();
        if (!v) return;
        const r = await ask("officer.callsign", { charId: B.value.me.charId, callsign: v });
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        toast(t("ld_bt_callsign_saved"), true);
        const card = await ask("duty.me", {});
        if (card.ok) setCard(card.value);
      }
      const jail = vue.ref(false);
      const search = vue.ref(null);
      const qty = vue.ref({});
      const imageBase = vue.ref("");
      const pocketKey = vue.ref(null);
      async function refresh() {
        if (busy.value === "search" || search.value || jail.value) return;
        const r = await ask("belt.near", {});
        if (r.ok && S.belt) S.belt.near = r.value;
      }
      async function press(b) {
        if (!b.on || busy.value) return;
        if (b.id === "book") {
          emit("ledger", { form: "arrest", charId: person.value && person.value.charId });
          return;
        }
        if (b.id === "search") {
          startSearch();
          return;
        }
        if (b.id === "jail") {
          jail.value = true;
          return;
        }
        busy.value = b.id;
        const payload = { action: b.id };
        const r = await ask("belt.act", payload);
        busy.value = "";
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        if (r.value && r.value.message) toast(r.value.message);
        if (r.value && r.value.near) S.belt.near = r.value.near;
      }
      function leaveJail() {
        jail.value = false;
        refresh();
      }
      async function startSearch() {
        busy.value = "search";
        const r = await ask("belt.search.begin", {});
        busy.value = "";
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        if (!r.value.done) {
          refresh();
          return;
        }
        pocketKey.value = null;
        showPockets(r.value.search, r.value.imageBase);
      }
      function showPockets(v, base) {
        if (typeof base === "string") imageBase.value = base;
        search.value = v;
        const q = {};
        for (const p of v.pockets || []) {
          const had = qty.value[p.key];
          q[p.key] = p.kind === "item" ? Math.max(1, Math.min(Number(had) || 1, Math.floor(Number(p.amount) || 1))) : p.amount;
        }
        qty.value = q;
        if (pocketKey.value && !(v.pockets || []).some((p) => p.key === pocketKey.value)) pocketKey.value = null;
      }
      const pocketTiles = vue.computed(() => (search.value && search.value.pockets || []).map((p) => ({
        key: p.key,
        kind: p.kind,
        name: p.name,
        label: p.label,
        dim: !p.seize,
        count: p.kind === "money" ? cash(p.amount) : p.kind === "weapon" ? "" : "×" + p.amount
      })));
      const pocket = vue.computed(() => (search.value && search.value.pockets || []).find((p) => p.key === pocketKey.value) || null);
      function qtyOptions(p) {
        const n = Math.max(1, Math.floor(Number(p.amount) || 1));
        const out = [];
        for (let i = 1; i <= Math.min(n, 200); i++) out.push({ value: i, label: String(i) });
        if (n > 200) out.push({ value: n, label: String(n) });
        return out;
      }
      async function seize(p) {
        if (busy.value) return;
        busy.value = "seize:" + p.key;
        const r = await ask("belt.search.take", { key: p.key, qty: qty.value[p.key] });
        busy.value = "";
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        if (r.value.done) {
          showPockets(r.value.search, r.value.imageBase);
          return;
        }
        if (r.value.ended) {
          search.value = null;
          pocketKey.value = null;
          refresh();
        }
      }
      async function endSearch() {
        search.value = null;
        pocketKey.value = null;
        await ask("belt.search.end", {});
        refresh();
      }
      const office = vue.computed(() => near.value.office || {});
      const officeButtons = vue.computed(() => Array.isArray(office.value.buttons) ? office.value.buttons : []);
      const giveback = vue.ref(null);
      const giveKey = vue.ref(null);
      const giveTiles = vue.computed(() => (giveback.value && giveback.value.rows || []).map((r) => ({
        key: r.id,
        kind: r.kind,
        name: r.name,
        label: r.label,
        count: r.kind === "weapon" ? "" : (r.right || "").replace(/^x/, "×")
      })));
      const giveRow = vue.computed(() => (giveback.value && giveback.value.rows || []).find((r) => r.id === giveKey.value) || null);
      function showGiveback(list, base) {
        if (typeof base === "string") imageBase.value = base;
        giveback.value = list;
        if (giveKey.value != null && !(list && list.rows || []).some((r) => r.id === giveKey.value)) giveKey.value = null;
      }
      async function pressOffice(b) {
        if (!b.on || busy.value) return;
        if (b.id === "giveback") {
          busy.value = "giveback";
          const r = await ask("belt.return.list", {});
          busy.value = "";
          if (!r.ok) {
            toast(r.message || t("ld_err_failed"));
            return;
          }
          if (r.value.done) {
            giveKey.value = null;
            showGiveback(r.value.list, r.value.imageBase);
          }
          return;
        }
        await ask("belt.office", { what: b.id });
      }
      async function giveBack(row) {
        if (busy.value) return;
        busy.value = "give:" + row.id;
        const r = await ask("belt.return.give", { id: row.id });
        busy.value = "";
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        if (r.value.list) showGiveback(r.value.list, r.value.imageBase);
      }
      function firstWhy(buttons) {
        const list = buttons || [];
        const b = list.find((x) => !x.on && x.why);
        if (!b) return "";
        return list.some((x) => x.on) ? t(b.label) + ": " + b.why : b.why;
      }
      const personButtons = vue.computed(() => Array.isArray(near.value.buttons) ? near.value.buttons : []);
      const personWhy = vue.computed(() => firstWhy(personButtons.value));
      const officeWhy = vue.computed(() => firstWhy(officeButtons.value));
      const hasCells = vue.computed(() => !!(near.value.cells && near.value.cells.count));
      const showOffice = vue.computed(() => !!giveback.value || officeButtons.value.length > 0 || hasCells.value);
      const stateLabel = (s) => t("ld_bt_st_" + (s || "free"));
      const stateTone = (s) => ({ cuffed: "warning", escorted: "warning", seated: "info", detained: "danger", jailed: "danger", hogtied: "warning", down: "danger", handsup: "info" })[s] || "";
      const boss = vue.computed(() => {
        const c = B.value.can || {};
        return B.value.ledger && B.value.parts && B.value.parts.departments && (c.admin || c.hire || c.fire || c.promote || c.roster_manage);
      });
      let poll = null;
      vue.onMounted(() => {
        tick = setInterval(() => {
          clock.value += 1;
        }, 1e3);
        poll = setInterval(refresh, 1500);
      });
      vue.onUnmounted(() => {
        clearInterval(tick);
        clearInterval(poll);
      });
      function showPick(which) {
        vue.nextTick(() => {
          const el = document.querySelector('[data-pick="' + which + '"]');
          if (el && el.scrollIntoView) el.scrollIntoView({ block: "nearest" });
        });
      }
      vue.watch(pocketKey, (k) => {
        if (k != null) showPick("pocket");
      });
      vue.watch(giveKey, (k) => {
        if (k != null) showPick("give");
      });
      vue.watch(() => S.push.n, () => {
        if (S.push.topic === "duty") setCard(S.push.data);
      });
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return jail.value ? (vue.openBlock(), vue.createBlock(_sfc_main$8, {
          key: 0,
          "state-label": stateLabel,
          "state-tone": stateTone,
          onBack: leaveJail
        })) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_1$7, [
          vue.createElementVNode("div", _hoisted_2$6, [
            vue.createCommentVNode(" Duty "),
            vue.createElementVNode("section", _hoisted_3$6, [
              vue.createElementVNode(
                "h2",
                _hoisted_4$6,
                vue.toDisplayString(vue.unref(t)("ld_bt_duty")),
                1
                /* TEXT */
              ),
              duty.value && B.value.parts && B.value.parts.duty && duty.value.ownDuty !== false ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  vue.createElementVNode("div", _hoisted_5$6, [
                    vue.createVNode(_component_PgPill, {
                      variant: duty.value.onDuty ? "success" : ""
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(duty.value.onDuty ? vue.unref(t)("ld_bt_on_duty") : vue.unref(t)("ld_bt_off_duty")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["variant"]),
                    _cache[9] || (_cache[9] = vue.createElementVNode(
                      "span",
                      { class: "pg-grow" },
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createVNode(_component_PgButton, {
                      variant: duty.value.onDuty ? "danger" : "primary",
                      busy: busy.value === "duty",
                      "data-act": "bt-duty",
                      onClick: toggleDuty
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(duty.value.onDuty ? vue.unref(t)("ld_bt_go_off") : vue.unref(t)("ld_bt_go_on")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["variant", "busy"])
                  ]),
                  duty.value.onDuty && statuses.value.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_6$6, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_7$6,
                      vue.toDisplayString(vue.unref(t)("ld_bt_status")),
                      1
                      /* TEXT */
                    ),
                    vue.createVNode(_component_PgSwitcher, {
                      "model-value": duty.value.status,
                      options: statuses.value,
                      "data-field": "bt-status",
                      "onUpdate:modelValue": setStatus
                    }, null, 8, ["model-value", "options"])
                  ])) : vue.createCommentVNode("v-if", true),
                  B.value.parts.callsign && B.value.selfCallsign ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_8$6, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_9$6,
                      vue.toDisplayString(vue.unref(t)("ld_bt_callsign")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("div", _hoisted_10$6, [
                      vue.withDirectives(vue.createElementVNode("input", {
                        "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => callsign.value = $event),
                        class: "pg-input pg-grow",
                        type: "text",
                        maxlength: "24",
                        placeholder: vue.unref(t)("ld_bt_callsign_ph"),
                        "data-field": "bt-callsign",
                        onKeydown: vue.withKeys(saveCallsign, ["enter"])
                      }, null, 40, _hoisted_11$6), [
                        [vue.vModelText, callsign.value]
                      ]),
                      vue.createVNode(_component_PgButton, {
                        "data-act": "bt-callsign",
                        onClick: saveCallsign
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_bt_callsign_set")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })
                    ])
                  ])) : vue.createCommentVNode("v-if", true),
                  duty.value.onDuty ? (vue.openBlock(), vue.createElementBlock("dl", _hoisted_12$6, [
                    vue.createElementVNode("div", null, [
                      vue.createElementVNode(
                        "dt",
                        _hoisted_13$6,
                        vue.toDisplayString(vue.unref(t)("ld_bt_shift")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "dd",
                        _hoisted_14$5,
                        vue.toDisplayString(hm(elapsed.value)),
                        1
                        /* TEXT */
                      )
                    ]),
                    paid.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_15$4, [
                      vue.createElementVNode(
                        "dt",
                        _hoisted_16$4,
                        vue.toDisplayString(vue.unref(t)("ld_bt_paid")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "dd",
                        _hoisted_17$4,
                        vue.toDisplayString(cash(duty.value.paidShift)),
                        1
                        /* TEXT */
                      )
                    ])) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("div", null, [
                      vue.createElementVNode(
                        "dt",
                        _hoisted_18$4,
                        vue.toDisplayString(vue.unref(t)("ld_bt_week")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("dd", _hoisted_19$4, [
                        vue.createTextVNode(
                          vue.toDisplayString(hm(weekSecs.value)),
                          1
                          /* TEXT */
                        ),
                        paid.value ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · " + vue.toDisplayString(cash(duty.value.week && duty.value.week.paid)),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ])
                    ])
                  ])) : vue.createCommentVNode("v-if", true),
                  duty.value.afk ? (vue.openBlock(), vue.createElementBlock(
                    "span",
                    _hoisted_20$4,
                    vue.toDisplayString(vue.unref(t)("ld_bt_afk")),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true)
                ],
                64
                /* STABLE_FRAGMENT */
              )) : (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_21$4,
                vue.toDisplayString(vue.unref(t)("ld_bt_no_duty")),
                1
                /* TEXT */
              ))
            ]),
            vue.createCommentVNode(" The office: only when this server has something there "),
            showOffice.value ? (vue.openBlock(), vue.createElementBlock("section", _hoisted_22$2, [
              vue.createElementVNode("h2", _hoisted_23$2, [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_bt_office")),
                  1
                  /* TEXT */
                ),
                typeof office.value.at === "string" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createTextVNode(
                      " · " + vue.toDisplayString(office.value.at),
                      1
                      /* TEXT */
                    )
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ]),
              giveback.value ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  vue.createElementVNode("div", _hoisted_24$2, [
                    vue.createElementVNode(
                      "b",
                      _hoisted_25$2,
                      vue.toDisplayString(vue.unref(t)("ld_bt_giveback_of", giveback.value.name)),
                      1
                      /* TEXT */
                    ),
                    _cache[10] || (_cache[10] = vue.createElementVNode(
                      "span",
                      { class: "pg-grow" },
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      onClick: _cache[1] || (_cache[1] = ($event) => {
                        giveback.value = null;
                        giveKey.value = null;
                      })
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          "‹ " + vue.toDisplayString(vue.unref(t)("ld_back")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  !giveback.value.rows.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_bt_giveback_none")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 1 },
                    [
                      vue.createVNode(_sfc_main$9, {
                        modelValue: giveKey.value,
                        "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => giveKey.value = $event),
                        tiles: giveTiles.value,
                        "image-base": imageBase.value,
                        "data-field": "bt-give-tiles"
                      }, null, 8, ["modelValue", "tiles", "image-base"]),
                      giveRow.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_26$2, [
                        vue.createElementVNode("div", _hoisted_27$2, [
                          vue.createElementVNode(
                            "b",
                            _hoisted_28$2,
                            vue.toDisplayString(giveRow.value.label),
                            1
                            /* TEXT */
                          ),
                          giveRow.value.right ? (vue.openBlock(), vue.createElementBlock(
                            "span",
                            _hoisted_29$2,
                            vue.toDisplayString(giveRow.value.right),
                            1
                            /* TEXT */
                          )) : vue.createCommentVNode("v-if", true)
                        ]),
                        vue.createVNode(_component_PgButton, {
                          busy: busy.value === "give:" + giveRow.value.id,
                          "data-act": "bt-give",
                          onClick: _cache[3] || (_cache[3] = ($event) => giveBack(giveRow.value))
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_bt_give")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        }, 8, ["busy"])
                      ])) : (vue.openBlock(), vue.createElementBlock(
                        "p",
                        _hoisted_30$2,
                        vue.toDisplayString(vue.unref(t)("ld_bt_pick_tile")),
                        1
                        /* TEXT */
                      ))
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  ))
                ],
                64
                /* STABLE_FRAGMENT */
              )) : (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  officeButtons.value.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_31$2, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(officeButtons.value, (b) => {
                        return vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: b.id,
                          disabled: !b.on,
                          busy: busy.value === b.id,
                          title: !b.on && b.why ? b.why : null,
                          "data-act": "bt-" + b.id,
                          onClick: ($event) => pressOffice(b)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)(b.label)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["disabled", "busy", "title", "data-act", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])) : vue.createCommentVNode("v-if", true),
                  officeWhy.value ? (vue.openBlock(), vue.createElementBlock(
                    "p",
                    _hoisted_32$2,
                    vue.toDisplayString(officeWhy.value),
                    1
                    /* TEXT */
                  )) : !office.value.at && officeButtons.value.length ? (vue.openBlock(), vue.createElementBlock(
                    "p",
                    _hoisted_33$2,
                    vue.toDisplayString(vue.unref(t)("ld_bt_not_office")),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true),
                  hasCells.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_34$2, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_35$2,
                      vue.toDisplayString(vue.unref(t)("ld_bt_cells")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("span", _hoisted_36$1, [
                      vue.createElementVNode(
                        "span",
                        _hoisted_37$1,
                        vue.toDisplayString(vue.unref(t)("ld_bt_cell_count", near.value.cells.count)),
                        1
                        /* TEXT */
                      ),
                      vue.createTextVNode(
                        " · " + vue.toDisplayString(near.value.cells.near ? vue.unref(t)("ld_bt_cell_near", near.value.cells.near) : vue.unref(t)("ld_bt_cell_far")),
                        1
                        /* TEXT */
                      )
                    ])
                  ])) : vue.createCommentVNode("v-if", true)
                ],
                64
                /* STABLE_FRAGMENT */
              ))
            ])) : vue.createCommentVNode("v-if", true)
          ]),
          vue.createElementVNode("div", _hoisted_38$1, [
            vue.createCommentVNode(" The person in front of you "),
            vue.createElementVNode("section", _hoisted_39$1, [
              vue.createElementVNode(
                "h2",
                _hoisted_40$1,
                vue.toDisplayString(vue.unref(t)("ld_bt_person")),
                1
                /* TEXT */
              ),
              search.value ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  vue.createElementVNode("div", _hoisted_41$1, [
                    vue.createElementVNode(
                      "b",
                      _hoisted_42$1,
                      vue.toDisplayString(vue.unref(t)("ld_bt_pockets_of", search.value.name)),
                      1
                      /* TEXT */
                    ),
                    _cache[11] || (_cache[11] = vue.createElementVNode(
                      "span",
                      { class: "pg-grow" },
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createVNode(_component_PgButton, {
                      variant: "primary",
                      "data-act": "bt-search-done",
                      onClick: endSearch
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_bt_done")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  !search.value.pockets.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_bt_empty")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 1 },
                    [
                      vue.createVNode(_sfc_main$9, {
                        modelValue: pocketKey.value,
                        "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => pocketKey.value = $event),
                        tiles: pocketTiles.value,
                        "image-base": imageBase.value,
                        "data-field": "bt-pockets"
                      }, null, 8, ["modelValue", "tiles", "image-base"]),
                      pocket.value ? (vue.openBlock(), vue.createElementBlock("div", {
                        key: 0,
                        class: "bt-pick",
                        "data-pick": "pocket",
                        "data-pocket": pocket.value.key
                      }, [
                        vue.createElementVNode("div", _hoisted_44$1, [
                          vue.createElementVNode(
                            "b",
                            _hoisted_45$1,
                            vue.toDisplayString(pocket.value.label),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("span", _hoisted_46$1, [
                            pocket.value.kind === "money" ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                vue.createTextVNode(
                                  vue.toDisplayString(cash(pocket.value.amount)),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : pocket.value.kind === "weapon" ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 1 },
                              [
                                vue.createTextVNode(
                                  vue.toDisplayString(pocket.value.serial || ""),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 2 },
                              [
                                vue.createTextVNode(
                                  "×" + vue.toDisplayString(pocket.value.amount),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            ))
                          ])
                        ]),
                        pocket.value.seize ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            pocket.value.kind === "item" && pocket.value.amount > 1 ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                              key: 0,
                              modelValue: qty.value[pocket.value.key],
                              "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => qty.value[pocket.value.key] = $event),
                              class: "bt-count pg-num",
                              options: qtyOptions(pocket.value),
                              "data-field": "bt-qty"
                            }, null, 8, ["modelValue", "options"])) : vue.createCommentVNode("v-if", true),
                            vue.createVNode(_component_PgButton, {
                              variant: "danger",
                              busy: busy.value === "seize:" + pocket.value.key,
                              "data-act": "bt-seize",
                              onClick: _cache[6] || (_cache[6] = ($event) => seize(pocket.value))
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_bt_seize")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 1
                              /* STABLE */
                            }, 8, ["busy"])
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_47$1,
                          vue.toDisplayString(vue.unref(t)("ld_bt_keep")),
                          1
                          /* TEXT */
                        ))
                      ], 8, _hoisted_43$1)) : (vue.openBlock(), vue.createElementBlock(
                        "p",
                        _hoisted_48$1,
                        vue.toDisplayString(vue.unref(t)("ld_bt_pick_tile")),
                        1
                        /* TEXT */
                      ))
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  ))
                ],
                64
                /* STABLE_FRAGMENT */
              )) : (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  vue.createElementVNode("div", _hoisted_49$1, [
                    person.value ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createElementVNode(
                          "b",
                          _hoisted_50$1,
                          vue.toDisplayString(person.value.name),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgPill, {
                          variant: stateTone(person.value.state),
                          "data-field": "bt-state"
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(stateLabel(person.value.state)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        }, 8, ["variant"]),
                        person.value.ankles ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                          key: 0,
                          variant: "warning"
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_bt_irons")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })) : vue.createCommentVNode("v-if", true),
                        person.value.led ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                          key: 1,
                          variant: "info"
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_bt_leading")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })) : vue.createCommentVNode("v-if", true)
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : (vue.openBlock(), vue.createElementBlock(
                      "span",
                      _hoisted_51$1,
                      vue.toDisplayString(vue.unref(t)("ld_bt_nobody")),
                      1
                      /* TEXT */
                    )),
                    busy.value === "search" ? (vue.openBlock(), vue.createElementBlock(
                      "span",
                      _hoisted_52$1,
                      vue.toDisplayString(vue.unref(t)("ld_bt_searching")),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  personButtons.value.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_53$1, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(personButtons.value, (b) => {
                        return vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: b.id,
                          class: vue.normalizeClass({ "bt-wide": b.id === "book" }),
                          variant: b.id === "book" ? "primary" : "",
                          disabled: !b.on,
                          busy: busy.value === b.id,
                          title: !b.on && b.why ? b.why : null,
                          "data-act": "bt-" + b.id,
                          onClick: ($event) => press(b)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)(b.label)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["class", "variant", "disabled", "busy", "title", "data-act", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])) : vue.createCommentVNode("v-if", true),
                  person.value && personWhy.value ? (vue.openBlock(), vue.createElementBlock(
                    "p",
                    _hoisted_54$1,
                    vue.toDisplayString(personWhy.value),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true)
                ],
                64
                /* STABLE_FRAGMENT */
              ))
            ]),
            vue.createCommentVNode(" The books "),
            vue.createElementVNode("section", _hoisted_55$1, [
              vue.createElementVNode(
                "h2",
                _hoisted_56$1,
                vue.toDisplayString(vue.unref(t)("ld_bt_books")),
                1
                /* TEXT */
              ),
              B.value.ledger ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_57$1, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "bt-ledger",
                  onClick: _cache[7] || (_cache[7] = ($event) => emit("ledger", {}))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_bt_ledger")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                boss.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  "data-act": "bt-depts",
                  onClick: _cache[8] || (_cache[8] = ($event) => emit("ledger", { tab: "manage" }))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_bt_depts")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])) : (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_58$1,
                vue.toDisplayString(vue.unref(t)("ld_bt_ledger_off")),
                1
                /* TEXT */
              )),
              vue.createElementVNode(
                "p",
                _hoisted_59,
                vue.toDisplayString(vue.unref(t)("ld_bt_key_hint")),
                1
                /* TEXT */
              )
            ])
          ])
        ]));
      };
    }
  };
  const _hoisted_1$6 = { class: "sop-text" };
  const _sfc_main$6 = {
    __name: "SopText",
    props: { text: { type: [String, Number], default: "" }, terms: { type: Array, default: () => [] } },
    setup(__props) {
      const props = __props;
      const pieces = vue.computed(() => {
        const out = [];
        const marks = props.terms.map((w) => w.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")).filter(Boolean);
        const re = marks.length ? new RegExp("(" + marks.join("|") + ")", "gi") : null;
        String(props.text === void 0 || props.text === null ? "" : props.text).split("**").forEach((part, i) => {
          (re ? part.split(re) : [part]).forEach((x, j) => {
            if (x) out.push({ x, b: i % 2 === 1, m: j % 2 === 1 });
          });
        });
        return out;
      });
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("span", _hoisted_1$6, [
          (vue.openBlock(true), vue.createElementBlock(
            vue.Fragment,
            null,
            vue.renderList(pieces.value, (p, i) => {
              return vue.openBlock(), vue.createElementBlock(
                "span",
                {
                  key: i,
                  class: vue.normalizeClass({ "is-b": p.b, "is-mark": p.m })
                },
                vue.toDisplayString(p.x),
                3
                /* TEXT, CLASS */
              );
            }),
            128
            /* KEYED_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$5 = { class: "sop-blocks" };
  const _hoisted_2$5 = {
    key: 0,
    class: "sop-h"
  };
  const _hoisted_3$5 = {
    key: 1,
    class: "sop-p"
  };
  const _hoisted_4$5 = {
    key: 2,
    class: "sop-note"
  };
  const _hoisted_5$5 = {
    key: 3,
    class: "sop-list"
  };
  const _hoisted_6$5 = {
    key: 4,
    class: "sop-list"
  };
  const _hoisted_7$5 = {
    key: 5,
    class: "sop-chain"
  };
  const _hoisted_8$5 = {
    key: 0,
    class: "sop-chain-of"
  };
  const _hoisted_9$5 = {
    key: 0,
    class: "sop-arrow"
  };
  const _hoisted_10$5 = {
    key: 6,
    class: "sop-table"
  };
  const _hoisted_11$5 = {
    key: 0,
    class: "sop-table-head"
  };
  const _hoisted_12$5 = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_13$5 = { key: 0 };
  const _sfc_main$5 = {
    __name: "SopBlocks",
    props: { blocks: { type: Array, default: () => [] }, terms: { type: Array, default: () => [] } },
    setup(__props) {
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$5, [
          (vue.openBlock(true), vue.createElementBlock(
            vue.Fragment,
            null,
            vue.renderList(__props.blocks, (b, i) => {
              return vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: i },
                [
                  b.t === "h" ? (vue.openBlock(), vue.createElementBlock("h4", _hoisted_2$5, [
                    vue.createVNode(_sfc_main$6, {
                      text: b.x,
                      terms: __props.terms
                    }, null, 8, ["text", "terms"])
                  ])) : b.t === "p" ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_3$5, [
                    vue.createVNode(_sfc_main$6, {
                      text: b.x,
                      terms: __props.terms
                    }, null, 8, ["text", "terms"])
                  ])) : b.t === "note" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_4$5, [
                    vue.createVNode(_sfc_main$6, {
                      text: b.x,
                      terms: __props.terms
                    }, null, 8, ["text", "terms"])
                  ])) : b.t === "ul" ? (vue.openBlock(), vue.createElementBlock("ul", _hoisted_5$5, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(b.items, (x, j) => {
                        return vue.openBlock(), vue.createElementBlock("li", { key: j }, [
                          vue.createVNode(_sfc_main$6, {
                            text: x,
                            terms: __props.terms
                          }, null, 8, ["text", "terms"])
                        ]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])) : b.t === "ol" ? (vue.openBlock(), vue.createElementBlock("ol", _hoisted_6$5, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(b.items, (x, j) => {
                        return vue.openBlock(), vue.createElementBlock("li", { key: j }, [
                          vue.createVNode(_sfc_main$6, {
                            text: x,
                            terms: __props.terms
                          }, null, 8, ["text", "terms"])
                        ]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])) : b.t === "chain" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_7$5, [
                    b.title ? (vue.openBlock(), vue.createElementBlock("b", _hoisted_8$5, [
                      vue.createVNode(_sfc_main$6, {
                        text: b.title,
                        terms: __props.terms
                      }, null, 8, ["text", "terms"])
                    ])) : vue.createCommentVNode("v-if", true),
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(b.items, (x, j) => {
                        return vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: j },
                          [
                            j ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_9$5, "›")) : vue.createCommentVNode("v-if", true),
                            vue.createElementVNode(
                              "span",
                              {
                                class: vue.normalizeClass(["sop-step", { "is-top": j === 0 }])
                              },
                              [
                                vue.createVNode(_sfc_main$6, {
                                  text: x,
                                  terms: __props.terms
                                }, null, 8, ["text", "terms"])
                              ],
                              2
                              /* CLASS */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        );
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])) : b.t === "table" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_10$5, [
                    b.title ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_11$5, [
                      vue.createElementVNode("b", null, [
                        vue.createVNode(_sfc_main$6, {
                          text: b.title,
                          terms: __props.terms
                        }, null, 8, ["text", "terms"])
                      ]),
                      b.note ? (vue.openBlock(), vue.createElementBlock(
                        "span",
                        _hoisted_12$5,
                        vue.toDisplayString(b.note),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true)
                    ])) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode(
                      "table",
                      {
                        class: vue.normalizeClass(["pg-table ld-table", b.kind ? "is-" + b.kind : ""])
                      },
                      [
                        b.head && b.head.length ? (vue.openBlock(), vue.createElementBlock("thead", _hoisted_13$5, [
                          vue.createElementVNode("tr", null, [
                            (vue.openBlock(true), vue.createElementBlock(
                              vue.Fragment,
                              null,
                              vue.renderList(b.head, (h, j) => {
                                return vue.openBlock(), vue.createElementBlock("th", { key: j }, [
                                  vue.createVNode(_sfc_main$6, { text: h }, null, 8, ["text"])
                                ]);
                              }),
                              128
                              /* KEYED_FRAGMENT */
                            ))
                          ])
                        ])) : vue.createCommentVNode("v-if", true),
                        vue.createElementVNode("tbody", null, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(b.rows, (r, j) => {
                              return vue.openBlock(), vue.createElementBlock("tr", { key: j }, [
                                (vue.openBlock(true), vue.createElementBlock(
                                  vue.Fragment,
                                  null,
                                  vue.renderList(r, (c, k) => {
                                    return vue.openBlock(), vue.createElementBlock("td", { key: k }, [
                                      vue.createVNode(_sfc_main$6, {
                                        text: c,
                                        terms: __props.terms
                                      }, null, 8, ["text", "terms"])
                                    ]);
                                  }),
                                  128
                                  /* KEYED_FRAGMENT */
                                ))
                              ]);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          ))
                        ])
                      ],
                      2
                      /* CLASS */
                    )
                  ])) : vue.createCommentVNode("v-if", true)
                ],
                64
                /* STABLE_FRAGMENT */
              );
            }),
            128
            /* KEYED_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$4 = {
    class: "ld-col",
    "data-joblinks": ""
  };
  const _hoisted_2$4 = { class: "sop-section-title" };
  const _hoisted_3$4 = { class: "pg-muted sop-p" };
  const _hoisted_4$4 = {
    key: 0,
    class: "sop-note",
    "data-jl": "busy"
  };
  const _hoisted_5$4 = {
    key: 1,
    class: "sop-note",
    "data-jl": "last"
  };
  const _hoisted_6$4 = {
    key: 0,
    class: "ld-warn"
  };
  const _hoisted_7$4 = { key: 0 };
  const _hoisted_8$4 = { key: 1 };
  const _hoisted_9$4 = {
    key: 2,
    class: "pg-muted ld-small"
  };
  const _hoisted_10$4 = {
    key: 2,
    class: "ld-note pg-box",
    "data-jl": "restart"
  };
  const _hoisted_11$4 = { class: "ld-line" };
  const _hoisted_12$4 = { class: "ld-line" };
  const _hoisted_13$4 = { class: "ld-note-actions" };
  const _hoisted_14$4 = {
    key: 3,
    class: "pg-line ld-wrap"
  };
  const _hoisted_15$3 = { class: "pg-muted ld-small" };
  const _hoisted_16$3 = {
    key: 6,
    class: "pg-table ld-table"
  };
  const _hoisted_17$3 = ["data-usage"];
  const _hoisted_18$3 = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_19$3 = {
    key: 0,
    class: "pg-muted"
  };
  const _hoisted_20$3 = { class: "ld-r ld-nowrap" };
  const _hoisted_21$3 = {
    key: 2,
    class: "pg-muted ld-small"
  };
  const _sfc_main$4 = {
    __name: "JobLinks",
    setup(__props) {
      const o = vue.ref(null);
      const last = vue.ref(null);
      const busy = vue.ref(false);
      const sure = vue.ref(false);
      async function load() {
        const r = await ask("sop.roles", {});
        if (!r.ok) return;
        o.value = r.value;
        busy.value = !!r.value.busy;
        if (r.value.last && !last.value) last.value = r.value.last;
      }
      vue.onMounted(load);
      vue.watch(() => S.push.n, () => {
        if (S.push.topic !== "jobsync") return;
        if (S.push.data && !S.push.data.none) last.value = S.push.data;
        load();
      });
      const usage = vue.computed(() => o.value && o.value.usage || []);
      const scripts = vue.computed(() => {
        const by = /* @__PURE__ */ new Map();
        for (const u of usage.value) {
          if (!by.has(u.id)) by.set(u.id, { id: u.id, name: u.name || u.id, running: u.running, rows: [] });
          by.get(u.id).rows.push(u);
        }
        return [...by.values()];
      });
      const free = vue.computed(() => usage.value.filter((u) => u.linkable && !u.role));
      const restart = vue.computed(() => o.value && o.value.restart || []);
      const oldNames = vue.computed(() => o.value && o.value.oldNames || []);
      const nameOf = (id) => {
        const s = scripts.value.find((x) => x.id === id);
        return s ? s.name : id;
      };
      const names = (list) => (list || []).map((x) => nameOf(x.id || x)).filter((x, i, a) => a.indexOf(x) === i).join(", ");
      const reason = (s) => s.reason === "locked" ? t("ld_jl_locked", s.by || "?") : s.reason === "stopped" ? t("ld_jl_stopped") : s.reason;
      async function run(action, payload) {
        if (!await act(action, payload || {})) return;
        busy.value = true;
        last.value = null;
      }
      const link = (list) => run("sop.roles.link", { links: list.map((u) => ({ id: u.id, file: u.file, path: u.path })) });
      function restartAll() {
        if (!sure.value) {
          sure.value = true;
          return;
        }
        sure.value = false;
        run("sop.roles.restart");
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$4, [
          vue.createElementVNode(
            "h3",
            _hoisted_2$4,
            vue.toDisplayString(vue.unref(t)("ld_jl_title")),
            1
            /* TEXT */
          ),
          vue.createElementVNode(
            "p",
            _hoisted_3$4,
            vue.toDisplayString(vue.unref(t)("ld_jl_help")),
            1
            /* TEXT */
          ),
          busy.value ? (vue.openBlock(), vue.createElementBlock(
            "div",
            _hoisted_4$4,
            vue.toDisplayString(vue.unref(t)("ld_jl_busy")),
            1
            /* TEXT */
          )) : last.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_5$4, [
            last.value.failed ? (vue.openBlock(), vue.createElementBlock(
              "span",
              _hoisted_6$4,
              vue.toDisplayString(vue.unref(t)("ld_jl_failed", last.value.failed)),
              1
              /* TEXT */
            )) : (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                last.value.restarted ? (vue.openBlock(), vue.createElementBlock(
                  "span",
                  _hoisted_7$4,
                  vue.toDisplayString(vue.unref(t)("ld_jl_restarted", names(last.value.restarted))),
                  1
                  /* TEXT */
                )) : (vue.openBlock(), vue.createElementBlock(
                  "span",
                  _hoisted_8$4,
                  vue.toDisplayString(vue.unref(t)("ld_jl_done", last.value.changed || 0, (last.value.scripts || []).length, last.value.people || 0)),
                  1
                  /* TEXT */
                )),
                (last.value.scripts || []).length ? (vue.openBlock(), vue.createElementBlock(
                  "div",
                  _hoisted_9$4,
                  vue.toDisplayString(names(last.value.scripts)),
                  1
                  /* TEXT */
                )) : vue.createCommentVNode("v-if", true)
              ],
              64
              /* STABLE_FRAGMENT */
            )),
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(last.value.skipped || [], (s, i) => {
                return vue.openBlock(), vue.createElementBlock(
                  "div",
                  {
                    key: i,
                    class: "ld-warn ld-small"
                  },
                  vue.toDisplayString(vue.unref(t)("ld_jl_skipped", nameOf(s.id), reason(s))),
                  1
                  /* TEXT */
                );
              }),
              128
              /* KEYED_FRAGMENT */
            ))
          ])) : vue.createCommentVNode("v-if", true),
          restart.value.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_10$4, [
            vue.createElementVNode(
              "b",
              null,
              vue.toDisplayString(vue.unref(t)("ld_jl_restart")),
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "span",
              _hoisted_11$4,
              vue.toDisplayString(names(restart.value)),
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "span",
              _hoisted_12$4,
              vue.toDisplayString(vue.unref(t)("ld_jl_restart_help")),
              1
              /* TEXT */
            ),
            vue.createElementVNode("div", _hoisted_13$4, [
              vue.createVNode(_component_PgButton, {
                variant: "danger",
                "data-act": "jl-restart",
                disabled: busy.value,
                onClick: restartAll
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)(sure.value ? "ld_jl_restart_sure" : "ld_jl_restart_go")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              }, 8, ["disabled"])
            ])
          ])) : vue.createCommentVNode("v-if", true),
          free.value.length || oldNames.value.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_14$4, [
            free.value.length ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              "data-act": "jl-all",
              disabled: busy.value,
              onClick: _cache[0] || (_cache[0] = ($event) => link(free.value))
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_jl_link_all")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["disabled"])) : vue.createCommentVNode("v-if", true),
            oldNames.value.length ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  "data-act": "jl-again",
                  disabled: busy.value,
                  onClick: _cache[1] || (_cache[1] = ($event) => run("sop.roles.again"))
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_jl_again")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["disabled"]),
                vue.createElementVNode(
                  "span",
                  _hoisted_15$3,
                  vue.toDisplayString(vue.unref(t)("ld_jl_again_help")),
                  1
                  /* TEXT */
                )
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ])) : vue.createCommentVNode("v-if", true),
          o.value && !o.value.ok ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 4 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_jl_failed", o.value.err || "")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : o.value && !usage.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 5 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(vue.unref(t)("ld_jl_none")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : o.value ? (vue.openBlock(), vue.createElementBlock("table", _hoisted_16$3, [
            vue.createElementVNode("thead", null, [
              vue.createElementVNode("tr", null, [
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_jl_script")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_jl_setting")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "th",
                  null,
                  vue.toDisplayString(vue.unref(t)("ld_jl_jobs")),
                  1
                  /* TEXT */
                ),
                _cache[2] || (_cache[2] = vue.createElementVNode(
                  "th",
                  null,
                  null,
                  -1
                  /* HOISTED */
                ))
              ])
            ]),
            vue.createElementVNode("tbody", null, [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(scripts.value, (s) => {
                  return vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    {
                      key: s.id
                    },
                    [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(s.rows, (u, i) => {
                          return vue.openBlock(), vue.createElementBlock("tr", {
                            key: u.file + u.path,
                            "data-usage": u.id + ":" + u.path
                          }, [
                            vue.createElementVNode("td", null, [
                              !i ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 0 },
                                [
                                  vue.createElementVNode(
                                    "b",
                                    null,
                                    vue.toDisplayString(s.name),
                                    1
                                    /* TEXT */
                                  ),
                                  s.running === false ? (vue.openBlock(), vue.createElementBlock(
                                    "div",
                                    _hoisted_18$3,
                                    vue.toDisplayString(vue.unref(t)("ld_jl_stopped")),
                                    1
                                    /* TEXT */
                                  )) : vue.createCommentVNode("v-if", true)
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : vue.createCommentVNode("v-if", true)
                            ]),
                            vue.createElementVNode(
                              "td",
                              null,
                              vue.toDisplayString(u.label || u.path),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              {
                                class: vue.normalizeClass(["ld-small", { "ld-warn": u.old }])
                              },
                              [
                                vue.createTextVNode(
                                  vue.toDisplayString((u.jobs || []).join(", ")),
                                  1
                                  /* TEXT */
                                ),
                                u.total > (u.jobs || []).length ? (vue.openBlock(), vue.createElementBlock(
                                  "span",
                                  _hoisted_19$3,
                                  vue.toDisplayString(" " + vue.unref(t)("ld_jl_more", u.total - u.jobs.length)),
                                  1
                                  /* TEXT */
                                )) : vue.createCommentVNode("v-if", true)
                              ],
                              2
                              /* CLASS */
                            ),
                            vue.createElementVNode("td", _hoisted_20$3, [
                              u.role ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                                key: 0,
                                variant: "success"
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_jl_linked")),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 1
                                /* STABLE */
                              })) : u.linkable ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                key: 1,
                                variant: "quiet",
                                disabled: busy.value,
                                "data-act": "jl-link",
                                onClick: ($event) => link([u])
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(vue.unref(t)("ld_jl_link")),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["disabled", "onClick"])) : (vue.openBlock(), vue.createElementBlock(
                                "span",
                                _hoisted_21$3,
                                vue.toDisplayString(vue.unref(t)(u.editable === false ? "ld_jl_byhand" : "ld_jl_renames")),
                                1
                                /* TEXT */
                              ))
                            ])
                          ], 8, _hoisted_17$3);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  );
                }),
                128
                /* KEYED_FRAGMENT */
              ))
            ])
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$3 = { class: "ld-page sop" };
  const _hoisted_2$3 = { class: "pg-line ld-toolbar" };
  const _hoisted_3$3 = { class: "ld-chips" };
  const _hoisted_4$3 = ["data-sub", "onClick"];
  const _hoisted_5$3 = { class: "sop-form" };
  const _hoisted_6$3 = { class: "pg-muted sop-p" };
  const _hoisted_7$3 = { class: "sop-section-title" };
  const _hoisted_8$3 = { class: "sop-fields" };
  const _hoisted_9$3 = ["data-sop-field"];
  const _hoisted_10$3 = { class: "pg-muted ld-small" };
  const _hoisted_11$3 = { class: "pg-line sop-savebar" };
  const _hoisted_12$3 = {
    key: 1,
    class: "ld-warn ld-small"
  };
  const _hoisted_13$3 = { class: "sop-body" };
  const _hoisted_14$3 = { class: "sop-nav" };
  const _hoisted_15$2 = { class: "pg-label sop-chapter" };
  const _hoisted_16$2 = ["data-sop-link", "onClick"];
  const _hoisted_17$2 = {
    key: 0,
    class: "sop-tag"
  };
  const _hoisted_18$2 = {
    key: 1,
    class: "sop-editor"
  };
  const _hoisted_19$2 = { class: "sop-write" };
  const _hoisted_20$2 = { class: "pg-line ld-wrap" };
  const _hoisted_21$2 = { class: "ld-chips" };
  const _hoisted_22$1 = ["onClick"];
  const _hoisted_23$1 = { class: "pg-line ld-wrap" };
  const _hoisted_24$1 = {
    key: 1,
    class: "ld-warn ld-small"
  };
  const _hoisted_25$1 = {
    key: 2,
    class: "pg-muted ld-small"
  };
  const _hoisted_26$1 = { class: "pg-label" };
  const _hoisted_27$1 = { class: "ld-chips" };
  const _hoisted_28$1 = ["onClick"];
  const _hoisted_29$1 = { class: "pg-label" };
  const _hoisted_30$1 = { class: "ld-chips" };
  const _hoisted_31$1 = ["onClick"];
  const _hoisted_32$1 = {
    class: "sop-pane sop-preview",
    "data-sop-preview": ""
  };
  const _hoisted_33$1 = { class: "pg-label" };
  const _hoisted_34$1 = { class: "sop-section-title" };
  const _hoisted_35$1 = { class: "pg-muted sop-p" };
  const _sfc_main$3 = {
    __name: "SopEdit",
    emits: ["done"],
    setup(__props, { emit: __emit }) {
      const emit = __emit;
      const sub = vue.ref("form");
      const subs = [{ value: "form", label: t("ld_sop_form") }, { value: "sections", label: t("ld_sop_sections") }, { value: "roles", label: t("ld_sop_roles") }];
      const v = vue.ref(null);
      const why = vue.ref("");
      function take(x) {
        if (x && x.fields) v.value = x;
      }
      vue.onMounted(async () => {
        const r = await ask("sop.edit", {});
        if (!r.ok) {
          why.value = r.message || t("ld_err_failed");
          return;
        }
        take(r.value);
        fillForm();
      });
      const form = vue.reactive({});
      const str = (x) => x === void 0 || x === null ? "" : String(x);
      function fillForm() {
        for (const f of v.value.fields) form[f.id] = f.value;
      }
      const groups = vue.computed(() => ["book", "signing", "service"].map((g) => ({ id: g, label: t("ld_sop_g_" + g), fields: v.value.fields.filter((f) => f.group === g) })));
      const formDirty = vue.computed(() => !!v.value && v.value.fields.some((f) => str(form[f.id]) !== str(f.value)));
      async function saveForm() {
        const values = {};
        for (const f of v.value.fields) values[f.id] = str(form[f.id]);
        const r = await act("sop.fields.save", { values }, t("ld_sop_saved"));
        if (r) {
          take(r);
          fillForm();
        }
      }
      const ed = vue.reactive({ open: false, id: null, title: "", body: "", chapter: "", was: "" });
      const preview = vue.ref(null);
      const sure = vue.ref("");
      const now = vue.computed(() => ed.id ? v.value.sections.find((s) => s.id === ed.id) : null);
      const chapterOpts = vue.computed(() => v.value.chapters.map((c) => ({ value: c.id, label: c.label })));
      const byChapter = vue.computed(() => v.value.chapters.map((c) => ({ id: c.id, label: c.label, sections: v.value.sections.filter((s) => s.chapter === c.id) })));
      const key = () => JSON.stringify([ed.title, ed.body, ed.chapter]);
      const dirty = vue.computed(() => ed.open && key() !== ed.was);
      let leaveTo = null;
      function openSection(s) {
        const to = s ? s.id : "+";
        if (dirty.value && leaveTo !== to) {
          leaveTo = to;
          toast(t("ld_sop_unsaved"));
          return;
        }
        leaveTo = null;
        sure.value = "";
        Object.assign(ed, s ? { open: true, id: s.id, title: s.title, body: s.body, chapter: s.chapter } : { open: true, id: null, title: "", body: "", chapter: ed.chapter || v.value.chapters[0].id });
        ed.was = key();
        look();
      }
      async function saveSection() {
        const r = await act("sop.section.save", { id: ed.id || void 0, title: ed.title, body: ed.body, chapter: ed.chapter }, t("ld_sop_saved"));
        if (!r) return;
        take(r.edit);
        ed.id = r.id;
        const s = now.value;
        if (s) Object.assign(ed, { title: s.title, body: s.body, chapter: s.chapter });
        ed.was = key();
      }
      async function reset() {
        const s = now.value;
        if (sure.value !== s.id) {
          sure.value = s.id;
          return;
        }
        sure.value = "";
        const r = await act("sop.section.reset", { id: s.id }, t(s.custom ? "ld_sop_removed" : "ld_sop_reset_done"));
        if (!r) return;
        take(r);
        ed.open = false;
        const back2 = v.value.sections.find((x) => x.id === s.id);
        if (back2) openSection(back2);
      }
      async function hide(s) {
        take(await act("sop.section.hide", { id: s.id, hidden: !s.hidden }, t(s.hidden ? "ld_sop_shown" : "ld_sop_hidden_done")));
      }
      async function move(s, dir) {
        take(await act("sop.section.move", { id: s.id, dir }));
      }
      let pv = null, asked = 0;
      async function look() {
        if (!ed.open) return;
        asked += 1;
        const n = asked;
        const r = await ask("sop.preview", { title: ed.title, body: ed.body });
        if (n === asked && r.ok) preview.value = r.value;
      }
      vue.watch(() => [ed.title, ed.body], () => {
        clearTimeout(pv);
        pv = setTimeout(look, 700);
      });
      vue.onUnmounted(() => clearTimeout(pv));
      const area = vue.ref(null);
      function put(text) {
        const el = area.value;
        const a = el ? el.selectionStart : ed.body.length, b = el ? el.selectionEnd : ed.body.length;
        const before = ed.body.slice(0, a), picked = ed.body.slice(a, b);
        let ins = text;
        if (text === "**") ins = "**" + (picked || t("ld_sop_m_b")) + "**";
        else if (/^(\{\{|## |- |1\. |> )/.test(text)) ins = (before && !before.endsWith("\n") ? "\n" : "") + text + (text.startsWith("{{") ? "" : picked);
        ed.body = before + ins + ed.body.slice(b);
        setTimeout(() => {
          if (el) {
            el.focus();
            el.selectionStart = el.selectionEnd = a + ins.length;
          }
        }, 0);
      }
      const marks = [["## ", "ld_sop_m_h"], ["- ", "ld_sop_m_ul"], ["1. ", "ld_sop_m_ol"], ["> ", "ld_sop_m_note"], ["**", "ld_sop_m_b"]];
      let doneAsked = false;
      function done() {
        if ((dirty.value || formDirty.value) && !doneAsked) {
          doneAsked = true;
          toast(t("ld_sop_unsaved"));
          return;
        }
        emit("done");
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$3, [
          vue.createElementVNode("div", _hoisted_2$3, [
            vue.createElementVNode("div", _hoisted_3$3, [
              (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(subs, (s) => {
                  return vue.createElementVNode("button", {
                    key: s.value,
                    type: "button",
                    class: vue.normalizeClass(["ld-chip", { "is-on": sub.value === s.value }]),
                    "data-sub": s.value,
                    onClick: ($event) => sub.value = s.value
                  }, vue.toDisplayString(s.label), 11, _hoisted_4$3);
                }),
                64
                /* STABLE_FRAGMENT */
              ))
            ]),
            _cache[7] || (_cache[7] = vue.createElementVNode(
              "span",
              { class: "pg-grow" },
              null,
              -1
              /* HOISTED */
            )),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "sop-done",
              onClick: done
            }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("ld_sop_read")),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            })
          ]),
          !v.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(why.value || vue.unref(t)("ld_loading")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : sub.value === "form" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              vue.createCommentVNode(" the form "),
              vue.createElementVNode("div", _hoisted_5$3, [
                vue.createElementVNode(
                  "p",
                  _hoisted_6$3,
                  vue.toDisplayString(vue.unref(t)("ld_sop_form_help")),
                  1
                  /* TEXT */
                ),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(groups.value, (g) => {
                    return vue.openBlock(), vue.createElementBlock("div", {
                      key: g.id,
                      class: "ld-col"
                    }, [
                      vue.createElementVNode(
                        "h3",
                        _hoisted_7$3,
                        vue.toDisplayString(g.label),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_8$3, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(g.fields, (f) => {
                            return vue.openBlock(), vue.createElementBlock("div", {
                              key: f.id,
                              class: "sop-field",
                              "data-sop-field": f.id
                            }, [
                              vue.createVNode(_component_PgInput, {
                                modelValue: form[f.id],
                                "onUpdate:modelValue": ($event) => form[f.id] = $event,
                                label: f.label,
                                type: f.type === "number" ? "number" : "text",
                                min: f.min,
                                max: f.max,
                                placeholder: str(f.auto)
                              }, null, 8, ["modelValue", "onUpdate:modelValue", "label", "type", "min", "max", "placeholder"]),
                              vue.createElementVNode(
                                "span",
                                _hoisted_10$3,
                                vue.toDisplayString(f.help),
                                1
                                /* TEXT */
                              )
                            ], 8, _hoisted_9$3);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        ))
                      ])
                    ]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                vue.createElementVNode("div", _hoisted_11$3, [
                  vue.createVNode(_component_PgButton, {
                    variant: "primary",
                    "data-act": "sop-form-save",
                    disabled: !formDirty.value,
                    onClick: saveForm
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_save")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }, 8, ["disabled"]),
                  formDirty.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 0,
                    variant: "quiet",
                    onClick: fillForm
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_sop_undo")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true),
                  formDirty.value ? (vue.openBlock(), vue.createElementBlock(
                    "span",
                    _hoisted_12$3,
                    vue.toDisplayString(vue.unref(t)("ld_sop_not_saved")),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true)
                ])
              ])
            ],
            2112
            /* STABLE_FRAGMENT, DEV_ROOT_FRAGMENT */
          )) : sub.value === "sections" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 2 },
            [
              vue.createCommentVNode(" the sections "),
              vue.createElementVNode("div", _hoisted_13$3, [
                vue.createElementVNode("nav", _hoisted_14$3, [
                  vue.createVNode(_component_PgButton, {
                    "data-act": "sop-new",
                    onClick: _cache[0] || (_cache[0] = ($event) => openSection(null))
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_sop_new")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(byChapter.value, (c) => {
                      return vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        {
                          key: c.id
                        },
                        [
                          vue.createElementVNode(
                            "span",
                            _hoisted_15$2,
                            vue.toDisplayString(c.label),
                            1
                            /* TEXT */
                          ),
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(c.sections, (s) => {
                              return vue.openBlock(), vue.createElementBlock("button", {
                                key: s.id,
                                type: "button",
                                class: vue.normalizeClass(["sop-link", { "is-on": ed.open && ed.id === s.id, "is-dim": s.hidden }]),
                                "data-sop-link": s.id,
                                onClick: ($event) => openSection(s)
                              }, [
                                vue.createTextVNode(
                                  vue.toDisplayString(s.title),
                                  1
                                  /* TEXT */
                                ),
                                s.hidden || s.custom || s.changed ? (vue.openBlock(), vue.createElementBlock(
                                  "span",
                                  _hoisted_17$2,
                                  vue.toDisplayString(vue.unref(t)(s.hidden ? "ld_sop_t_hidden" : s.custom ? "ld_sop_t_yours" : "ld_sop_t_changed")),
                                  1
                                  /* TEXT */
                                )) : vue.createCommentVNode("v-if", true)
                              ], 10, _hoisted_16$2);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          ))
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      );
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  ))
                ]),
                !ed.open ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_sop_pick")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_18$2, [
                  vue.createElementVNode("div", _hoisted_19$2, [
                    vue.createVNode(_component_PgInput, {
                      modelValue: ed.title,
                      "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => ed.title = $event),
                      label: vue.unref(t)("ld_sop_title"),
                      "data-field": "sop-title"
                    }, null, 8, ["modelValue", "label"]),
                    vue.createElementVNode("div", _hoisted_20$2, [
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: ed.chapter,
                        "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => ed.chapter = $event),
                        options: chapterOpts.value,
                        "data-field": "sop-chapter"
                      }, null, 8, ["modelValue", "options"]),
                      now.value ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            "data-act": "sop-up",
                            onClick: _cache[3] || (_cache[3] = ($event) => move(now.value, "up"))
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                "▲ " + vue.toDisplayString(vue.unref(t)("ld_sop_up")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          }),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            "data-act": "sop-down",
                            onClick: _cache[4] || (_cache[4] = ($event) => move(now.value, "down"))
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                "▼ " + vue.toDisplayString(vue.unref(t)("ld_sop_down")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          }),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            "data-act": "sop-hide",
                            onClick: _cache[5] || (_cache[5] = ($event) => hide(now.value))
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)(now.value.hidden ? "ld_sop_show" : "ld_sop_hide")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          })
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createElementVNode("div", _hoisted_21$2, [
                      (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(marks, (m) => {
                          return vue.createElementVNode("button", {
                            key: m[1],
                            type: "button",
                            class: "ld-chip",
                            onClick: ($event) => put(m[0])
                          }, vue.toDisplayString(vue.unref(t)(m[1])), 9, _hoisted_22$1);
                        }),
                        64
                        /* STABLE_FRAGMENT */
                      ))
                    ]),
                    vue.withDirectives(vue.createElementVNode(
                      "textarea",
                      {
                        ref_key: "area",
                        ref: area,
                        "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => ed.body = $event),
                        class: "pg-input sop-area",
                        spellcheck: "false",
                        maxlength: "12000",
                        "data-field": "sop-body"
                      },
                      null,
                      512
                      /* NEED_PATCH */
                    ), [
                      [vue.vModelText, ed.body]
                    ]),
                    vue.createElementVNode("div", _hoisted_23$1, [
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        "data-act": "sop-save",
                        disabled: !dirty.value,
                        onClick: saveSection
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_save")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["disabled"]),
                      now.value && (now.value.custom || now.value.changed) ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                        key: 0,
                        variant: "danger",
                        "data-act": "sop-reset",
                        onClick: reset
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)(sure.value === now.value.id ? "ld_sop_sure" : now.value.custom ? "ld_sop_remove" : "ld_sop_reset")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })) : vue.createCommentVNode("v-if", true),
                      dirty.value ? (vue.openBlock(), vue.createElementBlock(
                        "span",
                        _hoisted_24$1,
                        vue.toDisplayString(vue.unref(t)("ld_sop_not_saved")),
                        1
                        /* TEXT */
                      )) : now.value && now.value.by ? (vue.openBlock(), vue.createElementBlock(
                        "span",
                        _hoisted_25$1,
                        vue.toDisplayString(vue.unref(t)("ld_sop_by", now.value.by, vue.unref(when)(now.value.at))),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createElementVNode(
                      "span",
                      _hoisted_26$1,
                      vue.toDisplayString(vue.unref(t)("ld_sop_put_form")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("div", _hoisted_27$1, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(v.value.fields, (f) => {
                          return vue.openBlock(), vue.createElementBlock("button", {
                            key: f.id,
                            type: "button",
                            class: "ld-chip",
                            onClick: ($event) => put("{" + f.id + "}")
                          }, vue.toDisplayString(f.label), 9, _hoisted_28$1);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ]),
                    vue.createElementVNode(
                      "span",
                      _hoisted_29$1,
                      vue.toDisplayString(vue.unref(t)("ld_sop_put_live")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("div", _hoisted_30$1, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(v.value.live, (l) => {
                          return vue.openBlock(), vue.createElementBlock("button", {
                            key: l,
                            type: "button",
                            class: "ld-chip",
                            onClick: ($event) => put("{{" + l + "}}")
                          }, vue.toDisplayString(vue.unref(t)("ld_sop_l_" + l)), 9, _hoisted_31$1);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ])
                  ]),
                  vue.createElementVNode("div", _hoisted_32$1, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_33$1,
                      vue.toDisplayString(vue.unref(t)("ld_sop_preview")),
                      1
                      /* TEXT */
                    ),
                    preview.value ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createElementVNode(
                          "h3",
                          _hoisted_34$1,
                          vue.toDisplayString(preview.value.title),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_sfc_main$5, {
                          blocks: preview.value.blocks
                        }, null, 8, ["blocks"])
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ])
                ]))
              ])
            ],
            2112
            /* STABLE_FRAGMENT, DEV_ROOT_FRAGMENT */
          )) : (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 3 },
            [
              vue.createCommentVNode(" the roles "),
              vue.createElementVNode(
                "p",
                _hoisted_35$1,
                vue.toDisplayString(vue.unref(t)("ld_sop_roles_help")),
                1
                /* TEXT */
              ),
              vue.createVNode(_sfc_main$i, { everywhere: "" }),
              vue.createVNode(_sfc_main$4)
            ],
            64
            /* STABLE_FRAGMENT */
          ))
        ]);
      };
    }
  };
  const _hoisted_1$2 = {
    key: 1,
    class: "ld-page sop"
  };
  const _hoisted_2$2 = { class: "sop-top" };
  const _hoisted_3$2 = { class: "sop-title" };
  const _hoisted_4$2 = { class: "pg-muted" };
  const _hoisted_5$2 = { class: "pg-line" };
  const _hoisted_6$2 = ["placeholder"];
  const _hoisted_7$2 = { class: "sop-body" };
  const _hoisted_8$2 = { class: "sop-nav" };
  const _hoisted_9$2 = {
    key: 0,
    class: "pg-muted ld-small",
    "data-sop-count": ""
  };
  const _hoisted_10$2 = { class: "pg-label sop-chapter" };
  const _hoisted_11$2 = ["data-sop-link", "onClick"];
  const _hoisted_12$2 = ["data-sop"];
  const _hoisted_13$2 = {
    key: 0,
    class: "pg-label"
  };
  const _hoisted_14$2 = { class: "sop-section-title" };
  const _sfc_main$2 = {
    __name: "Sop",
    setup(__props) {
      const book = vue.ref(null);
      const why = vue.ref("");
      const q = vue.ref("");
      const at = vue.ref("");
      const pane = vue.ref(null);
      const editing = vue.ref(false);
      const mayEdit = vue.computed(() => !!(S.hello && S.hello.sopAdmin && S.hello.mode !== "casebook"));
      async function load() {
        const r = await ask("sop.get", {});
        if (r.ok) {
          book.value = r.value;
          if (!at.value && r.value.sections.length) at.value = r.value.sections[0].id;
        } else if (!book.value) why.value = r.message || t("ld_err_failed");
      }
      vue.onMounted(load);
      let timer = null;
      vue.watch(() => S.push.n, () => {
        if (S.push.topic !== "sop") return;
        clearTimeout(timer);
        timer = setTimeout(load, 500);
      });
      const terms = vue.computed(() => q.value.toLowerCase().split(/\s+/).filter((w) => w.length > 1));
      function textOf(s) {
        const out = [s.title];
        for (const b of s.blocks) {
          out.push(b.x, b.title, b.note);
          if (b.items) out.push(...b.items);
          if (b.head) out.push(...b.head);
          for (const r of b.rows || []) out.push(...r);
        }
        return out.filter(Boolean).join(" ").replace(/\*\*/g, "").toLowerCase();
      }
      const index = vue.computed(() => {
        const labels = {};
        for (const c of book.value && book.value.chapters || []) labels[c.id] = c.label;
        return (book.value && book.value.sections || []).map((s) => ({ s, text: textOf(s) + " " + String(labels[s.chapter] || "").toLowerCase() }));
      });
      const found = vue.computed(() => index.value.filter((x) => terms.value.every((w) => x.text.includes(w))).map((x) => x.s));
      const chapters = vue.computed(() => (book.value && book.value.chapters || []).map((c) => ({ id: c.id, label: c.label, sections: found.value.filter((s) => s.chapter === c.id) })).filter((c) => c.sections.length));
      let jumping = 0;
      const topOf = (el) => el.offsetTop;
      function jump(id) {
        at.value = id;
        jumping = Date.now() + 250;
        vue.nextTick(() => {
          const el = pane.value && [...pane.value.querySelectorAll("[data-sop]")].find((x) => x.dataset.sop === id);
          if (el) pane.value.scrollTop = topOf(el);
        });
      }
      function scrolled() {
        if (Date.now() < jumping || !pane.value) return;
        let now = null;
        for (const el of pane.value.querySelectorAll("[data-sop]")) {
          if (topOf(el) <= pane.value.scrollTop + 60) now = el.dataset.sop;
          else break;
        }
        if (now) at.value = now;
      }
      vue.watch(q, () => {
        if (pane.value) pane.value.scrollTop = 0;
        if (found.value.length) at.value = found.value[0].id;
      });
      const signed = vue.computed(() => {
        const h = book.value && book.value.head || {};
        const by = h.signedBy ? " " + t("ld_sop_signed_by", h.signedBy + (h.signedTitle ? ", " + h.signedTitle : "")) : "";
        return t("ld_sop_signed", h.signedYear || "") + by;
      });
      function closeEditor() {
        editing.value = false;
        load();
      }
      function clearQ() {
        q.value = "";
      }
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return editing.value ? (vue.openBlock(), vue.createBlock(_sfc_main$3, {
          key: 0,
          onDone: closeEditor
        })) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_1$2, [
          !book.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
            default: vue.withCtx(() => [
              vue.createTextVNode(
                vue.toDisplayString(why.value || vue.unref(t)("ld_loading")),
                1
                /* TEXT */
              )
            ]),
            _: 1
            /* STABLE */
          })) : (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 1 },
            [
              vue.createElementVNode("header", _hoisted_2$2, [
                vue.createElementVNode("div", _hoisted_3$2, [
                  vue.createElementVNode(
                    "h2",
                    null,
                    vue.toDisplayString(book.value.head.title),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_4$2,
                    vue.toDisplayString(book.value.head.server) + " · " + vue.toDisplayString(book.value.head.year) + " · " + vue.toDisplayString(signed.value),
                    1
                    /* TEXT */
                  )
                ]),
                vue.createElementVNode("div", _hoisted_5$2, [
                  vue.withDirectives(vue.createElementVNode("input", {
                    "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => q.value = $event),
                    class: "pg-input sop-q",
                    type: "text",
                    maxlength: "80",
                    placeholder: vue.unref(t)("ld_sop_search"),
                    "data-field": "sop-q"
                  }, null, 8, _hoisted_6$2), [
                    [vue.vModelText, q.value]
                  ]),
                  q.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 0,
                    variant: "quiet",
                    "data-act": "sop-clear",
                    onClick: clearQ
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_sop_clear")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true),
                  mayEdit.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 1,
                    variant: "primary",
                    "data-act": "sop-edit",
                    onClick: _cache[1] || (_cache[1] = ($event) => editing.value = true)
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_sop_edit")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true)
                ])
              ]),
              vue.createElementVNode("div", _hoisted_7$2, [
                vue.createElementVNode("nav", _hoisted_8$2, [
                  terms.value.length ? (vue.openBlock(), vue.createElementBlock(
                    "span",
                    _hoisted_9$2,
                    vue.toDisplayString(vue.unref(t)("ld_sop_found", found.value.length)),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(chapters.value, (c) => {
                      return vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        {
                          key: c.id
                        },
                        [
                          vue.createElementVNode(
                            "span",
                            _hoisted_10$2,
                            vue.toDisplayString(c.label),
                            1
                            /* TEXT */
                          ),
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(c.sections, (s) => {
                              return vue.openBlock(), vue.createElementBlock("button", {
                                key: s.id,
                                type: "button",
                                class: vue.normalizeClass(["sop-link", { "is-on": at.value === s.id }]),
                                "data-sop-link": s.id,
                                onClick: ($event) => jump(s.id)
                              }, vue.toDisplayString(s.title), 11, _hoisted_11$2);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          ))
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      );
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  ))
                ]),
                vue.createElementVNode(
                  "div",
                  {
                    ref_key: "pane",
                    ref: pane,
                    class: "sop-pane",
                    onScrollPassive: scrolled
                  },
                  [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(chapters.value, (c) => {
                        return vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          {
                            key: c.id
                          },
                          [
                            (vue.openBlock(true), vue.createElementBlock(
                              vue.Fragment,
                              null,
                              vue.renderList(c.sections, (s, i) => {
                                return vue.openBlock(), vue.createElementBlock("section", {
                                  key: s.id,
                                  class: "sop-section",
                                  "data-sop": s.id
                                }, [
                                  !i ? (vue.openBlock(), vue.createElementBlock(
                                    "span",
                                    _hoisted_13$2,
                                    vue.toDisplayString(c.label),
                                    1
                                    /* TEXT */
                                  )) : vue.createCommentVNode("v-if", true),
                                  vue.createElementVNode("h3", _hoisted_14$2, [
                                    vue.createVNode(_sfc_main$6, {
                                      text: s.title,
                                      terms: terms.value
                                    }, null, 8, ["text", "terms"])
                                  ]),
                                  vue.createVNode(_sfc_main$5, {
                                    blocks: s.blocks,
                                    terms: terms.value
                                  }, null, 8, ["blocks", "terms"])
                                ], 8, _hoisted_12$2);
                              }),
                              128
                              /* KEYED_FRAGMENT */
                            ))
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        );
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !found.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("ld_sop_nothing", q.value)),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ],
                  544
                  /* NEED_HYDRATION, NEED_PATCH */
                )
              ])
            ],
            64
            /* STABLE_FRAGMENT */
          ))
        ]));
      };
    }
  };
  const _hoisted_1$1 = { class: "rc pg-stack" };
  const _hoisted_2$1 = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_3$1 = {
    key: 1,
    class: "rc-page pg-stack"
  };
  const _hoisted_4$1 = { class: "rc-now" };
  const _hoisted_5$1 = { class: "pg-label" };
  const _hoisted_6$1 = {
    key: 0,
    class: "rc-note"
  };
  const _hoisted_7$1 = { class: "rc-two" };
  const _hoisted_8$1 = { class: "pg-muted ld-small" };
  const _hoisted_9$1 = { class: "pg-line" };
  const _hoisted_10$1 = { class: "pg-grow rc-fee" };
  const _hoisted_11$1 = { class: "pg-label" };
  const _hoisted_12$1 = { class: "pg-num" };
  const _hoisted_13$1 = {
    key: 1,
    class: "pg-label"
  };
  const _hoisted_14$1 = { class: "rc-page pg-stack" };
  const _hoisted_15$1 = { class: "pg-line" };
  const _hoisted_16$1 = { class: "pg-label pg-grow" };
  const _hoisted_17$1 = {
    key: 0,
    class: "pg-muted"
  };
  const _hoisted_18$1 = { class: "pg-stack" };
  const _hoisted_19$1 = { class: "pg-label" };
  const _hoisted_20$1 = ["maxlength"];
  const _hoisted_21$1 = { class: "pg-muted ld-small" };
  const _hoisted_22 = { class: "pg-line" };
  const _hoisted_23 = { class: "pg-grow rc-fee" };
  const _hoisted_24 = { class: "pg-label" };
  const _hoisted_25 = { class: "pg-num" };
  const _hoisted_26 = {
    key: 1,
    class: "pg-label"
  };
  const _hoisted_27 = { class: "rc-page pg-scroll" };
  const _hoisted_28 = ["data-mine"];
  const _hoisted_29 = { class: "pg-grow" };
  const _hoisted_30 = { class: "pg-muted ld-small" };
  const _hoisted_31 = { class: "rc-text" };
  const _hoisted_32 = {
    key: 0,
    class: "rc-answer"
  };
  const _hoisted_33 = { class: "pg-muted ld-small" };
  const _hoisted_34 = { class: "rc-side" };
  const _hoisted_35 = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_36 = { class: "rc-page pg-stack pg-grow" };
  const _hoisted_37 = { class: "pg-line" };
  const _hoisted_38 = { class: "pg-scroll pg-grow" };
  const _hoisted_39 = ["data-req"];
  const _hoisted_40 = ["onClick"];
  const _hoisted_41 = { class: "pg-muted ld-small" };
  const _hoisted_42 = { class: "rc-text" };
  const _hoisted_43 = {
    key: 0,
    class: "rc-answer"
  };
  const _hoisted_44 = { class: "pg-muted ld-small" };
  const _hoisted_45 = { class: "rc-side" };
  const _hoisted_46 = {
    key: 0,
    class: "pg-muted ld-small"
  };
  const _hoisted_47 = {
    key: 0,
    class: "rc-act pg-stack"
  };
  const _hoisted_48 = ["placeholder"];
  const _hoisted_49 = { class: "pg-line" };
  const _hoisted_50 = { class: "rc-page pg-stack pg-grow" };
  const _hoisted_51 = { class: "pg-line" };
  const _hoisted_52 = { class: "pg-label pg-grow" };
  const _hoisted_53 = { class: "pg-muted ld-small" };
  const _hoisted_54 = { class: "pg-scroll pg-grow pg-stack" };
  const _hoisted_55 = { class: "pg-label" };
  const _hoisted_56 = { class: "ld-ticks" };
  const _hoisted_57 = ["data-rank", "onClick"];
  const _hoisted_58 = { class: "pg-line" };
  const _sfc_main$1 = {
    __name: "Records",
    setup(__props) {
      const R = vue.computed(() => S.records || {});
      const N = vue.computed(() => R.value.name || {});
      const Q = vue.computed(() => R.value.requests || {});
      const fileable = vue.computed(() => (R.value.kinds || []).filter((k) => !k.name));
      const tabs = vue.computed(() => [
        R.value.here && N.value.enabled && { value: "name", label: t("ld_rc_tab_name") },
        R.value.here && Q.value.enabled && fileable.value.length && { value: "request", label: t("ld_rc_tab_request") },
        { value: "mine", label: t("ld_rc_tab_mine") },
        R.value.answers && { value: "answer", label: t("ld_rc_tab_answer") },
        R.value.admin && { value: "who", label: t("ld_rc_tab_who") }
      ].filter(Boolean));
      const tab = vue.ref(tabs.value[0] ? tabs.value[0].value : "mine");
      const busy = vue.ref(false);
      const first = vue.ref("");
      const last = vue.ref("");
      const sure = vue.ref(false);
      vue.watch([first, last], () => {
        sure.value = false;
      });
      const nameBlocked = vue.computed(() => {
        if (!N.value.supported) return t("ld_rc_name_off");
        if (N.value.pending) return t("ld_rc_name_pending");
        if (N.value.waitDays > 0) return t("ld_rc_name_wait", N.value.waitDays);
        return "";
      });
      async function changeName() {
        if (busy.value || nameBlocked.value) return;
        if (!first.value.trim() || !last.value.trim()) {
          toast(t("ld_rc_err_name_empty"));
          return;
        }
        if (!sure.value) {
          sure.value = true;
          return;
        }
        busy.value = true;
        const r = await ask("records.name", { first: first.value, last: last.value });
        busy.value = false;
        sure.value = false;
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        S.records.mine = r.value.mine || S.records.mine;
        if (r.value.done) {
          toast(t("ld_rc_name_done", r.value.name), true);
          S.records.me.name = r.value.name;
          const parts = r.value.name.split(" ");
          S.records.name.first = parts.shift();
          S.records.name.last = parts.join(" ");
          S.records.name.waitDays = N.value.waitDays;
        } else {
          toast(t("ld_rc_name_filed"), true);
          S.records.name.pending = true;
        }
        first.value = "";
        last.value = "";
      }
      const kind = vue.ref(fileable.value[0] ? fileable.value[0].id : "");
      const kindOpts = vue.computed(() => fileable.value.map((k) => ({ value: k.id, label: k.label })));
      const kindNow = vue.computed(() => fileable.value.find((k) => k.id === kind.value) || {});
      const details = vue.ref("");
      async function file() {
        if (busy.value) return;
        busy.value = true;
        const r = await ask("records.file", { kind: kind.value, details: details.value });
        busy.value = false;
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        S.records.mine = r.value.mine || S.records.mine;
        details.value = "";
        toast(t("ld_rc_filed"), true);
      }
      async function loadMine() {
        const r = await ask("records.mine", {});
        if (r.ok) S.records.mine = r.value;
      }
      async function withdraw(q) {
        const r = await ask("records.withdraw", { id: q.id });
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        S.records.mine = r.value.mine;
        toast(t("ld_rc_withdrawn"), true);
      }
      const tone2 = (s) => ({ open: "warning", approved: "success", done: "success", denied: "danger" })[s] || "";
      const which = vue.ref("open");
      const whichOpts = [{ value: "open", label: t("ld_rc_q_open") }, { value: "answered", label: t("ld_rc_q_answered") }];
      const queue = vue.ref([]);
      const picked = vue.ref(null);
      const reason = vue.ref("");
      async function loadQueue() {
        if (!R.value.answers) return;
        const r = await ask("records.queue", { which: which.value });
        if (r.ok) queue.value = r.value;
        if (picked.value && !queue.value.some((q) => q.id === picked.value)) picked.value = null;
      }
      vue.watch(which, () => {
        picked.value = null;
        loadQueue();
      });
      function pick(q) {
        picked.value = picked.value === q.id ? null : q.id;
        reason.value = "";
      }
      async function answer(q, approve) {
        if (busy.value) return;
        if (!approve && reason.value.trim().length < 3) {
          toast(t("ld_rc_err_reason"));
          return;
        }
        busy.value = true;
        const r = await ask("records.answer", { id: q.id, approve, reason: reason.value });
        busy.value = false;
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          loadQueue();
          return;
        }
        toast(r.value.note || t(approve ? "ld_rc_approved" : "ld_rc_denied"), true);
        picked.value = null;
        reason.value = "";
        loadQueue();
      }
      const who = vue.ref(null);
      const whoKind = vue.ref("");
      const ticks = vue.ref({ ranks: [], admins: false });
      const whoOpts = vue.computed(() => (who.value && who.value.kinds || []).map((k) => ({ value: k.id, label: k.label })));
      const whoNow = vue.computed(() => (who.value && who.value.kinds || []).find((k) => k.id === whoKind.value) || null);
      async function loadWho() {
        const r = await ask("records.who", {});
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        who.value = r.value;
        if (!whoKind.value && r.value.kinds.length) whoKind.value = r.value.kinds[0].id;
        setTicks();
      }
      function setTicks() {
        const k = whoNow.value;
        ticks.value = { ranks: k ? k.ranks.slice() : [], admins: !!(k && k.admins) };
      }
      vue.watch(whoKind, setTicks);
      function tickRank(id) {
        const i = ticks.value.ranks.indexOf(id);
        if (i >= 0) ticks.value.ranks.splice(i, 1);
        else ticks.value.ranks.push(id);
      }
      async function saveWho() {
        const r = await ask("records.who.save", { kind: whoKind.value, ranks: ticks.value.ranks, admins: ticks.value.admins });
        if (!r.ok) {
          toast(r.message || t("ld_err_failed"));
          return;
        }
        toast(t("ld_rc_who_saved"), true);
        loadWho();
      }
      vue.watch(tab, (v) => {
        if (v === "mine") loadMine();
        if (v === "answer") loadQueue();
        if (v === "who" && !who.value) loadWho();
      });
      vue.watch(() => S.push.n, () => {
        if (S.push.topic !== "records") return;
        if (tab.value === "answer") loadQueue();
        if (tab.value === "mine") loadMine();
      });
      vue.onMounted(() => {
        if (tab.value === "answer") loadQueue();
        if (tab.value === "who") loadWho();
      });
      return (_ctx, _cache) => {
        const _component_PgTabs = vue.resolveComponent("PgTabs");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$1, [
          vue.createVNode(_component_PgTabs, {
            modelValue: tab.value,
            "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => tab.value = $event),
            tabs: tabs.value
          }, null, 8, ["modelValue", "tabs"]),
          !R.value.here ? (vue.openBlock(), vue.createElementBlock(
            "p",
            _hoisted_2$1,
            vue.toDisplayString(vue.unref(t)("ld_rc_away")),
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" change of name "),
          tab.value === "name" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_3$1, [
            vue.createElementVNode("div", _hoisted_4$1, [
              vue.createElementVNode(
                "span",
                _hoisted_5$1,
                vue.toDisplayString(vue.unref(t)("ld_rc_now")),
                1
                /* TEXT */
              ),
              vue.createElementVNode(
                "b",
                null,
                vue.toDisplayString(R.value.me && R.value.me.name),
                1
                /* TEXT */
              )
            ]),
            nameBlocked.value ? (vue.openBlock(), vue.createElementBlock(
              "p",
              _hoisted_6$1,
              vue.toDisplayString(nameBlocked.value),
              1
              /* TEXT */
            )) : (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                vue.createElementVNode("div", _hoisted_7$1, [
                  vue.createVNode(_component_PgInput, {
                    modelValue: first.value,
                    "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => first.value = $event),
                    label: vue.unref(t)("ld_rc_first"),
                    placeholder: vue.unref(t)("ld_rc_name_ph"),
                    "data-field": "rc-first",
                    maxlength: N.value.max
                  }, null, 8, ["modelValue", "label", "placeholder", "maxlength"]),
                  vue.createVNode(_component_PgInput, {
                    modelValue: last.value,
                    "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => last.value = $event),
                    label: vue.unref(t)("ld_rc_last"),
                    placeholder: vue.unref(t)("ld_rc_name_ph"),
                    "data-field": "rc-last",
                    maxlength: N.value.max
                  }, null, 8, ["modelValue", "label", "placeholder", "maxlength"])
                ]),
                vue.createElementVNode(
                  "p",
                  _hoisted_8$1,
                  vue.toDisplayString(vue.unref(t)(N.value.approval ? "ld_rc_name_note_ask" : "ld_rc_name_note_now")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode("div", _hoisted_9$1, [
                  vue.createElementVNode("span", _hoisted_10$1, [
                    N.value.price > 0 ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createElementVNode(
                          "span",
                          _hoisted_11$1,
                          vue.toDisplayString(vue.unref(t)("ld_rc_fee")),
                          1
                          /* TEXT */
                        ),
                        _cache[9] || (_cache[9] = vue.createTextVNode()),
                        vue.createElementVNode(
                          "b",
                          _hoisted_12$1,
                          vue.toDisplayString(vue.unref(money)(N.value.price)),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : (vue.openBlock(), vue.createElementBlock(
                      "span",
                      _hoisted_13$1,
                      vue.toDisplayString(vue.unref(t)("ld_rc_free")),
                      1
                      /* TEXT */
                    ))
                  ]),
                  vue.createVNode(_component_PgButton, {
                    variant: "primary",
                    busy: busy.value,
                    "data-act": "rc-name",
                    onClick: changeName
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(sure.value ? vue.unref(t)("ld_rc_sure", N.value.price > 0 ? vue.unref(money)(N.value.price) : first.value.trim() + " " + last.value.trim()) : vue.unref(t)(N.value.approval ? "ld_rc_name_ask" : "ld_rc_name_go")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }, 8, ["busy"])
                ])
              ],
              64
              /* STABLE_FRAGMENT */
            ))
          ])) : tab.value === "request" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 2 },
            [
              vue.createCommentVNode(" a request "),
              vue.createElementVNode("div", _hoisted_14$1, [
                vue.createElementVNode("div", _hoisted_15$1, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_16$1,
                    vue.toDisplayString(vue.unref(t)("ld_rc_kind")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: kind.value,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => kind.value = $event),
                    options: kindOpts.value,
                    "data-field": "rc-kind"
                  }, null, 8, ["modelValue", "options"])
                ]),
                kindNow.value.hint ? (vue.openBlock(), vue.createElementBlock(
                  "p",
                  _hoisted_17$1,
                  vue.toDisplayString(kindNow.value.hint),
                  1
                  /* TEXT */
                )) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("label", _hoisted_18$1, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_19$1,
                    vue.toDisplayString(vue.unref(t)("ld_rc_details")),
                    1
                    /* TEXT */
                  ),
                  vue.withDirectives(vue.createElementVNode("textarea", {
                    "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => details.value = $event),
                    class: "pg-input ld-text ld-ruled",
                    rows: "7",
                    maxlength: Q.value.max,
                    "data-field": "rc-details"
                  }, null, 8, _hoisted_20$1), [
                    [vue.vModelText, details.value]
                  ])
                ]),
                vue.createElementVNode("p", _hoisted_21$1, [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("ld_rc_limits", Q.value.min, Q.value.max, Q.value.maxOpen)),
                    1
                    /* TEXT */
                  ),
                  kindNow.value.price > 0 && Q.value.refund ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      vue.createTextVNode(
                        vue.toDisplayString(" " + vue.unref(t)("ld_rc_refund_note")),
                        1
                        /* TEXT */
                      )
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : vue.createCommentVNode("v-if", true)
                ]),
                vue.createElementVNode("div", _hoisted_22, [
                  vue.createElementVNode("span", _hoisted_23, [
                    kindNow.value.price > 0 ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createElementVNode(
                          "span",
                          _hoisted_24,
                          vue.toDisplayString(vue.unref(t)("ld_rc_fee")),
                          1
                          /* TEXT */
                        ),
                        _cache[10] || (_cache[10] = vue.createTextVNode()),
                        vue.createElementVNode(
                          "b",
                          _hoisted_25,
                          vue.toDisplayString(vue.unref(money)(kindNow.value.price)),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : (vue.openBlock(), vue.createElementBlock(
                      "span",
                      _hoisted_26,
                      vue.toDisplayString(vue.unref(t)("ld_rc_free")),
                      1
                      /* TEXT */
                    ))
                  ]),
                  vue.createVNode(_component_PgButton, {
                    variant: "primary",
                    busy: busy.value,
                    "data-act": "rc-file",
                    onClick: file
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_rc_file")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }, 8, ["busy"])
                ])
              ])
            ],
            2112
            /* STABLE_FRAGMENT, DEV_ROOT_FRAGMENT */
          )) : tab.value === "mine" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 3 },
            [
              vue.createCommentVNode(" mine "),
              vue.createElementVNode("div", _hoisted_27, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(R.value.mine || [], (q) => {
                    return vue.openBlock(), vue.createElementBlock("div", {
                      key: q.id,
                      class: "rc-row",
                      "data-mine": q.id
                    }, [
                      vue.createElementVNode("div", _hoisted_29, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(q.kindLabel),
                          1
                          /* TEXT */
                        ),
                        _cache[11] || (_cache[11] = vue.createTextVNode()),
                        vue.createElementVNode(
                          "span",
                          _hoisted_30,
                          vue.toDisplayString(vue.unref(when)(q.createdAt)),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "p",
                          _hoisted_31,
                          vue.toDisplayString(q.details),
                          1
                          /* TEXT */
                        ),
                        q.status === "approved" || q.status === "denied" ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_32, [
                          q.answer ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              vue.createTextVNode(
                                vue.toDisplayString(q.answer),
                                1
                                /* TEXT */
                              )
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode(
                            "span",
                            _hoisted_33,
                            vue.toDisplayString(vue.unref(t)("ld_rc_by", q.answeredBy || "")),
                            1
                            /* TEXT */
                          )
                        ])) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode("div", _hoisted_34, [
                        vue.createVNode(_component_PgPill, {
                          variant: tone2(q.status)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_rc_st_" + q.status)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"]),
                        q.fee ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_35,
                          vue.toDisplayString(vue.unref(money)(q.fee)),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true),
                        q.status === "open" ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 1,
                          variant: "quiet",
                          "data-act": "rc-withdraw-" + q.id,
                          onClick: ($event) => withdraw(q)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("ld_rc_withdraw")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["data-act", "onClick"])) : vue.createCommentVNode("v-if", true)
                      ])
                    ], 8, _hoisted_28);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !(R.value.mine || []).length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_rc_mine_none")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])
            ],
            2112
            /* STABLE_FRAGMENT, DEV_ROOT_FRAGMENT */
          )) : tab.value === "answer" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 4 },
            [
              vue.createCommentVNode(" to answer "),
              vue.createElementVNode("div", _hoisted_36, [
                vue.createElementVNode("div", _hoisted_37, [
                  _cache[12] || (_cache[12] = vue.createElementVNode(
                    "span",
                    { class: "pg-grow" },
                    null,
                    -1
                    /* HOISTED */
                  )),
                  vue.createVNode(_component_PgSwitcher, {
                    modelValue: which.value,
                    "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => which.value = $event),
                    options: whichOpts,
                    "data-field": "rc-which"
                  }, null, 8, ["modelValue"])
                ]),
                vue.createElementVNode("div", _hoisted_38, [
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(queue.value, (q) => {
                      return vue.openBlock(), vue.createElementBlock("div", {
                        key: q.id,
                        class: vue.normalizeClass(["rc-row is-click", { "is-on": picked.value === q.id }]),
                        "data-req": q.id
                      }, [
                        vue.createElementVNode("div", {
                          class: "pg-grow",
                          onClick: ($event) => pick(q)
                        }, [
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(q.kindLabel) + " · " + vue.toDisplayString(q.name),
                            1
                            /* TEXT */
                          ),
                          _cache[13] || (_cache[13] = vue.createTextVNode()),
                          vue.createElementVNode("span", _hoisted_41, [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(when)(q.createdAt)),
                              1
                              /* TEXT */
                            ),
                            q.office ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                vue.createTextVNode(
                                  " · " + vue.toDisplayString(q.office),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : vue.createCommentVNode("v-if", true)
                          ]),
                          vue.createElementVNode(
                            "p",
                            _hoisted_42,
                            vue.toDisplayString(q.details),
                            1
                            /* TEXT */
                          ),
                          which.value === "answered" ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_43, [
                            vue.createTextVNode(
                              vue.toDisplayString(q.answer) + " ",
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "span",
                              _hoisted_44,
                              vue.toDisplayString(vue.unref(t)("ld_rc_by", q.answeredBy || "")),
                              1
                              /* TEXT */
                            )
                          ])) : vue.createCommentVNode("v-if", true)
                        ], 8, _hoisted_40),
                        vue.createElementVNode("div", _hoisted_45, [
                          vue.createVNode(_component_PgPill, {
                            variant: tone2(q.status)
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(vue.unref(t)("ld_rc_st_" + q.status)),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["variant"]),
                          q.fee ? (vue.openBlock(), vue.createElementBlock(
                            "span",
                            _hoisted_46,
                            vue.toDisplayString(vue.unref(money)(q.fee)),
                            1
                            /* TEXT */
                          )) : vue.createCommentVNode("v-if", true)
                        ]),
                        picked.value === q.id && q.status === "open" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_47, [
                          vue.withDirectives(vue.createElementVNode("input", {
                            "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => reason.value = $event),
                            class: "pg-input",
                            type: "text",
                            maxlength: "500",
                            placeholder: vue.unref(t)("ld_rc_reason_ph"),
                            "data-field": "rc-reason"
                          }, null, 8, _hoisted_48), [
                            [vue.vModelText, reason.value]
                          ]),
                          vue.createElementVNode("div", _hoisted_49, [
                            vue.createVNode(_component_PgButton, {
                              variant: "success-fill",
                              busy: busy.value,
                              "data-act": "rc-approve-" + q.id,
                              onClick: ($event) => answer(q, true)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_rc_approve")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["busy", "data-act", "onClick"]),
                            vue.createVNode(_component_PgButton, {
                              variant: "danger",
                              busy: busy.value,
                              "data-act": "rc-deny-" + q.id,
                              onClick: ($event) => answer(q, false)
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(vue.unref(t)("ld_rc_deny")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["busy", "data-act", "onClick"])
                          ])
                        ])) : vue.createCommentVNode("v-if", true)
                      ], 10, _hoisted_39);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  !queue.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_rc_q_none")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true)
                ])
              ])
            ],
            2112
            /* STABLE_FRAGMENT, DEV_ROOT_FRAGMENT */
          )) : tab.value === "who" ? (vue.openBlock(), vue.createElementBlock(
            vue.Fragment,
            { key: 5 },
            [
              vue.createCommentVNode(" who is told "),
              vue.createElementVNode("div", _hoisted_50, [
                who.value ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createElementVNode("div", _hoisted_51, [
                      vue.createElementVNode(
                        "span",
                        _hoisted_52,
                        vue.toDisplayString(vue.unref(t)("ld_rc_kind")),
                        1
                        /* TEXT */
                      ),
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: whoKind.value,
                        "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => whoKind.value = $event),
                        options: whoOpts.value,
                        "data-field": "rc-who-kind"
                      }, null, 8, ["modelValue", "options"])
                    ]),
                    vue.createElementVNode("p", _hoisted_53, [
                      vue.createTextVNode(
                        vue.toDisplayString(vue.unref(t)("ld_rc_who_note")),
                        1
                        /* TEXT */
                      ),
                      whoNow.value && whoNow.value.default ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          vue.createTextVNode(
                            vue.toDisplayString(" " + vue.unref(t)("ld_rc_who_default")),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createElementVNode("div", _hoisted_54, [
                      vue.createElementVNode(
                        "button",
                        {
                          type: "button",
                          class: vue.normalizeClass(["ld-tick", { "is-on": ticks.value.admins }]),
                          "data-act": "rc-who-admins",
                          onClick: _cache[8] || (_cache[8] = ($event) => ticks.value.admins = !ticks.value.admins)
                        },
                        [
                          _cache[14] || (_cache[14] = vue.createElementVNode(
                            "span",
                            { class: "ld-box" },
                            null,
                            -1
                            /* HOISTED */
                          )),
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_rc_who_admins")),
                            1
                            /* TEXT */
                          )
                        ],
                        2
                        /* CLASS */
                      ),
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(who.value.offices, (d) => {
                          return vue.openBlock(), vue.createElementBlock("div", {
                            key: d.id,
                            class: "pg-stack rc-office"
                          }, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_55,
                              vue.toDisplayString(d.label),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("div", _hoisted_56, [
                              (vue.openBlock(true), vue.createElementBlock(
                                vue.Fragment,
                                null,
                                vue.renderList(d.ranks, (r) => {
                                  return vue.openBlock(), vue.createElementBlock("button", {
                                    key: r.id,
                                    type: "button",
                                    class: vue.normalizeClass(["ld-tick", { "is-on": ticks.value.ranks.includes(r.id) }]),
                                    "data-rank": r.id,
                                    onClick: ($event) => tickRank(r.id)
                                  }, [
                                    _cache[15] || (_cache[15] = vue.createElementVNode(
                                      "span",
                                      { class: "ld-box" },
                                      null,
                                      -1
                                      /* HOISTED */
                                    )),
                                    vue.createTextVNode(
                                      vue.toDisplayString(r.label),
                                      1
                                      /* TEXT */
                                    )
                                  ], 10, _hoisted_57);
                                }),
                                128
                                /* KEYED_FRAGMENT */
                              ))
                            ])
                          ]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !who.value.offices.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_rc_who_none")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createElementVNode("div", _hoisted_58, [
                      _cache[16] || (_cache[16] = vue.createElementVNode(
                        "span",
                        { class: "pg-grow" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        "data-act": "rc-who-save",
                        onClick: saveWho
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_save")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })
                    ])
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ])
            ],
            2112
            /* STABLE_FRAGMENT, DEV_ROOT_FRAGMENT */
          )) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1 = {
    key: 0,
    class: "pg-panel ld-loading"
  };
  const _hoisted_2 = { class: "pg-label" };
  const _hoisted_3 = { class: "ld-me" };
  const _hoisted_4 = { class: "pg-label" };
  const _hoisted_5 = { class: "ld-foot" };
  const _hoisted_6 = { class: "pg-muted ld-small" };
  const _hoisted_7 = { class: "ld-me" };
  const _hoisted_8 = { class: "pg-label" };
  const _hoisted_9 = { class: "ld-foot" };
  const _hoisted_10 = { class: "pg-muted ld-small" };
  const _hoisted_11 = ["placeholder"];
  const _hoisted_12 = { class: "ld-me" };
  const _hoisted_13 = { class: "pg-label" };
  const _hoisted_14 = { class: "pg-line ld-crumb" };
  const _hoisted_15 = {
    key: 0,
    class: "ld-reason",
    "data-reason": ""
  };
  const _hoisted_16 = { class: "pg-panel pg-stack" };
  const _hoisted_17 = { class: "pg-label" };
  const _hoisted_18 = ["placeholder"];
  const _hoisted_19 = { class: "pg-line" };
  const _hoisted_20 = { class: "ld-foot" };
  const _hoisted_21 = { class: "pg-muted ld-small" };
  const _sfc_main = {
    __name: "App",
    setup(__props) {
      const casebook = vue.computed(() => S.hello && S.hello.mode === "casebook");
      const medical = vue.computed(() => S.hello && S.hello.book === "medical");
      const books = vue.computed(() => (S.hello && S.hello.books || []).map((b) => ({ value: b, label: t("ld_book_" + b) })));
      const tabs = vue.computed(() => {
        const h = S.hello || {}, p = h.parts || {};
        if (medical.value) {
          return [
            { value: "persons", label: t("ld_tab_patients") },
            { value: "med_report", label: t("ld_tab_med_reports") },
            { value: "med_procedure", label: t("ld_tab_med_procedures") },
            { value: "med_death", label: t("ld_tab_med_deaths") },
            { value: "med_cases", label: t("ld_tab_med_cases") },
            !casebook.value && (p.departments || p.roster) && (can("admin") || can("set_hiring") || can("hire") || can("fire") || can("promote") || can("roster_view") || can("roster_view_all") || can("roster_manage")) && { value: "manage", label: t("ld_tab_manage") }
          ].filter(Boolean);
        }
        if (casebook.value) {
          return [
            { value: "persons", label: t("ld_tab_persons") },
            { value: "reports", label: t("ld_tab_reports") },
            { value: "statements", label: t("ld_tab_statements") },
            { value: "cases", label: t("ld_tab_cases") },
            { value: "roll", label: t("ld_tab_fines") },
            { value: "sop", label: t("ld_tab_sop") }
          ];
        }
        return [
          { value: "daybook", label: t("ld_tab_daybook") },
          { value: "persons", label: t("ld_tab_persons") },
          { value: "reports", label: t("ld_tab_reports") },
          { value: "warrants", label: t("ld_tab_warrants") },
          { value: "circulars", label: t("ld_tab_circulars") },
          { value: "cases", label: t("ld_tab_cases") },
          { value: "statements", label: t("ld_tab_statements") },
          { value: "roll", label: t("ld_tab_roll") },
          { value: "sop", label: t("ld_tab_sop") },
          { value: "statutes", label: t("ld_tab_statutes") },
          (p.departments || p.roster) && (can("admin") || can("set_hiring") || can("hire") || can("fire") || can("promote") || can("roster_view") || can("roster_view_all") || can("roster_manage")) && { value: "manage", label: t("ld_tab_manage") },
          (can("admin") || can("records_delete") || can("roster_manage")) && { value: "audit", label: t("ld_tab_audit") }
        ].filter(Boolean);
      });
      async function openBelt() {
        S.open = true;
        S.loading = true;
        S.page = null;
        S.back = [];
        S.view = "belt";
        S.hello = null;
        const r = await ask("belt.hello", {});
        if (!r.ok) {
          S.open = false;
          S.loading = false;
          S.view = "ledger";
          ui.post("ledgerClose", { message: r.message || "" });
          return;
        }
        S.belt = r.value;
        S.strings = r.value.strings || {};
        S.openedAt = Date.now();
        S.seq += 1;
        S.loading = false;
      }
      async function beltToLedger(o) {
        o = o || {};
        await ask("belt.bye", {});
        S.belt = null;
        await open({ mode: "field", form: o.form, charId: o.charId });
        if (S.open && S.hello && o.tab && tabs.value.some((x) => x.value === o.tab)) toTab(o.tab);
      }
      async function openRecords() {
        S.open = true;
        S.loading = true;
        S.page = null;
        S.back = [];
        S.view = "records";
        S.hello = null;
        S.belt = null;
        S.records = null;
        const r = await ask("records.hello", {});
        if (!r.ok) {
          S.open = false;
          S.loading = false;
          S.view = "ledger";
          ui.post("ledgerClose", { message: r.message || "" });
          return;
        }
        S.records = r.value;
        S.strings = r.value.strings || {};
        S.openedAt = Date.now();
        S.seq += 1;
        S.loading = false;
      }
      async function open(m) {
        if (m.mode === "belt") {
          openBelt();
          return;
        }
        if (m.mode === "records") {
          openRecords();
          return;
        }
        S.open = true;
        S.loading = true;
        S.page = null;
        S.back = [];
        S.view = "ledger";
        const r = await ask("ledger.hello", { mode: m.mode || "field" });
        if (!r.ok) {
          S.open = false;
          S.loading = false;
          ui.post("ledgerClose", { message: r.message || "" });
          return;
        }
        S.hello = r.value;
        S.strings = r.value.strings || {};
        S.openedAt = Date.now();
        S.seq += 1;
        S.loading = false;
        S.tab = S.hello.mode === "casebook" || S.hello.book === "medical" ? S.hello.book === "medical" ? "med_report" : "persons" : "daybook";
        if (S.hello.book === "medical") return;
        if (m.form === "arrest" || m.form === "incident" || m.form === "fine") {
          S.tab = "reports";
          go("report", { kind: m.form === "arrest" ? "arrest" : m.form === "fine" ? "fine" : "occurrence", charId: m.charId || null });
        } else if (m.form === "warrant") {
          S.tab = "warrants";
          go("warrant", { request: true, charId: m.charId || null });
        }
      }
      async function setBook(b) {
        if (!S.hello || b === S.hello.book) return;
        const r = await ask("ledger.book", { book: b });
        if (!r.ok) {
          toast(r.message);
          return;
        }
        S.hello.book = r.value.book;
        S.page = null;
        S.back = [];
        S.seq += 1;
        S.tab = S.hello.book === "medical" ? "med_report" : casebook.value ? "persons" : "daybook";
      }
      function reasonOk() {
        const v = S.reason.text.trim();
        if (v.length < 3) {
          toast(t("ld_err_reason"));
          return;
        }
        if (S.reason.done) S.reason.done(v);
      }
      function reasonCancel() {
        if (S.reason.done) S.reason.done(null);
      }
      function shut() {
        if (S.reason.done) S.reason.done(null);
        if (!S.open) return;
        const was = S.view;
        S.open = false;
        S.hello = null;
        S.page = null;
        S.belt = null;
        S.records = null;
        S.view = "ledger";
        ask(was === "belt" ? "belt.bye" : was === "records" ? "records.bye" : "ledger.bye", {});
      }
      function jobsDone(d) {
        if (!S.open || !d || d.none) return;
        if (d.failed) {
          toast(t("ld_jl_failed", d.failed));
          return;
        }
        const text = d.restarted ? t("ld_jl_finished") : t("ld_jl_done", d.changed || 0, (d.scripts || []).length, d.people || 0);
        toast(text + ((d.skipped || []).length ? " " + t("ld_jl_some_left") : ""), !(d.skipped || []).length);
      }
      ui.onMessage({
        "ledger:open": open,
        "ledger:close": shut,
        "ledger:push": (m) => {
          S.push = { n: S.push.n + 1, topic: m.topic, data: m.data };
          if (m.topic === "statutes") refreshBook();
          if (m.topic === "jobsync") jobsDone(m.data);
        },
        "ledger:msg": (m) => {
          if (!S.open || !m || !m.text) return;
          toast(String(m.text), m.kind === "success");
          S.toast.info = m.kind !== "success" && m.kind !== "error" && m.kind !== "warning";
        }
      });
      function close() {
        shut();
        ui.post("ledgerClose", {});
      }
      ui.onKey("Escape", () => {
        if (!S.open) return;
        if (S.view === "belt" || S.view === "records") {
          close();
          return;
        }
        if (S.reason.open) {
          reasonCancel();
          return;
        }
        if (S.page) {
          back();
          return;
        }
        close();
      });
      ui.onKey("k", (e) => {
        if (!S.open || !e.ctrlKey) return;
        e.preventDefault();
        const el = document.querySelector('[data-field="ld-q"]');
        if (el) el.focus();
      });
      function search() {
        const q = S.q.trim();
        if (q.length < 2) {
          toast(t("ld_search_short"));
          return;
        }
        toTab("persons");
      }
      const title = vue.computed(() => medical.value ? t("ld_title_medical") : S.hello && S.hello.mode === "casebook" ? t("ld_title_casebook") : t("ld_title"));
      return (_ctx, _cache) => {
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgTabs = vue.resolveComponent("PgTabs");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgScreen = vue.resolveComponent("PgScreen");
        return vue.openBlock(), vue.createBlock(_component_PgScreen, {
          show: vue.unref(S).open
        }, {
          default: vue.withCtx(() => [
            vue.unref(S).loading || !vue.unref(S).hello && !vue.unref(S).belt && !vue.unref(S).records ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_1, [
              vue.createElementVNode(
                "span",
                _hoisted_2,
                vue.toDisplayString(vue.unref(t)("ld_loading")),
                1
                /* TEXT */
              )
            ])) : vue.unref(S).view === "belt" && vue.unref(S).belt ? (vue.openBlock(), vue.createBlock(_component_PgWindow, {
              key: 1,
              class: "ld-window bt-window",
              title: vue.unref(t)("ld_bt_title"),
              width: "64rem",
              height: "40rem",
              onClose: close
            }, {
              head: vue.withCtx(() => [
                vue.createElementVNode("span", _hoisted_3, [
                  vue.createElementVNode("span", _hoisted_4, [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(S).belt.me.dept || ""),
                      1
                      /* TEXT */
                    ),
                    vue.unref(S).belt.me.rank ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(vue.unref(S).belt.me.rank),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode("b", null, [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(S).belt.me.name),
                      1
                      /* TEXT */
                    ),
                    vue.unref(S).belt.duty && vue.unref(S).belt.duty.callsign ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(vue.unref(S).belt.duty.callsign),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ])
                ])
              ]),
              default: vue.withCtx(() => [
                (vue.openBlock(), vue.createBlock(_sfc_main$7, {
                  key: vue.unref(S).seq,
                  class: "pg-grow",
                  onLedger: beltToLedger
                })),
                vue.createElementVNode("footer", _hoisted_5, [
                  vue.createElementVNode(
                    "span",
                    {
                      class: vue.normalizeClass(["ld-toast", { "is-on": vue.unref(S).toast.on, "is-ok": vue.unref(S).toast.ok, "is-info": vue.unref(S).toast.info }]),
                      "data-toast": ""
                    },
                    vue.toDisplayString(vue.unref(S).toast.text),
                    3
                    /* TEXT, CLASS */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_6,
                    vue.toDisplayString(vue.unref(t)("ld_brand")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              _: 1
              /* STABLE */
            }, 8, ["title"])) : vue.unref(S).view === "records" && vue.unref(S).records ? (vue.openBlock(), vue.createBlock(_component_PgWindow, {
              key: 2,
              class: vue.normalizeClass(["ld-window", "rc-window", { "ld-paper": vue.unref(S).records.paper }]),
              title: vue.unref(S).records.office || vue.unref(t)("ld_rc_title"),
              width: "60rem",
              height: "42rem",
              onClose: close
            }, {
              head: vue.withCtx(() => [
                vue.createElementVNode("span", _hoisted_7, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_8,
                    vue.toDisplayString(vue.unref(t)("ld_rc_title")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "b",
                    null,
                    vue.toDisplayString(vue.unref(S).records.me.name),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              default: vue.withCtx(() => [
                (vue.openBlock(), vue.createBlock(_sfc_main$1, {
                  key: vue.unref(S).seq,
                  class: "pg-grow"
                })),
                vue.createElementVNode("footer", _hoisted_9, [
                  vue.createElementVNode(
                    "span",
                    {
                      class: vue.normalizeClass(["ld-toast", { "is-on": vue.unref(S).toast.on, "is-ok": vue.unref(S).toast.ok, "is-info": vue.unref(S).toast.info }]),
                      "data-toast": ""
                    },
                    vue.toDisplayString(vue.unref(S).toast.text),
                    3
                    /* TEXT, CLASS */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_10,
                    vue.toDisplayString(vue.unref(t)("ld_brand")),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              _: 1
              /* STABLE */
            }, 8, ["class", "title"])) : vue.unref(S).hello ? (vue.openBlock(), vue.createBlock(_component_PgWindow, {
              key: 3,
              class: vue.normalizeClass(["ld-window", { "ld-paper": vue.unref(S).hello.paper }]),
              title: title.value,
              width: "84rem",
              height: "52rem",
              onClose: close
            }, {
              head: vue.withCtx(() => [
                books.value.length > 1 ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                  key: 0,
                  "model-value": vue.unref(S).hello.book,
                  options: books.value,
                  "data-field": "ld-book",
                  "onUpdate:modelValue": setBook
                }, null, 8, ["model-value", "options"])) : vue.createCommentVNode("v-if", true),
                vue.withDirectives(vue.createElementVNode("input", {
                  "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => vue.unref(S).q = $event),
                  class: "pg-input ld-q",
                  type: "text",
                  placeholder: vue.unref(t)("ld_search_ph"),
                  "data-field": "ld-q",
                  onKeydown: vue.withKeys(search, ["enter"])
                }, null, 40, _hoisted_11), [
                  [vue.vModelText, vue.unref(S).q]
                ]),
                vue.createElementVNode("span", _hoisted_12, [
                  vue.createElementVNode("span", _hoisted_13, [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(S).hello.me.dept || ""),
                      1
                      /* TEXT */
                    ),
                    vue.unref(S).hello.me.rank ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(vue.unref(S).hello.me.rank),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode("b", null, [
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(S).hello.me.name),
                      1
                      /* TEXT */
                    ),
                    vue.unref(S).hello.me.callsign ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(vue.unref(S).hello.me.callsign),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ])
                ])
              ]),
              default: vue.withCtx(() => [
                vue.createVNode(_component_PgTabs, {
                  "model-value": vue.unref(S).tab,
                  tabs: tabs.value,
                  "onUpdate:modelValue": vue.unref(toTab)
                }, null, 8, ["model-value", "tabs", "onUpdate:modelValue"]),
                (vue.openBlock(), vue.createElementBlock("div", {
                  key: vue.unref(S).seq,
                  class: "ld-pages pg-grow"
                }, [
                  vue.unref(S).page ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      vue.createElementVNode("div", _hoisted_14, [
                        vue.createVNode(_component_PgButton, {
                          variant: "quiet",
                          "data-act": "ld-back",
                          onClick: vue.unref(back)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              "‹ " + vue.toDisplayString(vue.unref(t)("ld_back")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        }, 8, ["onClick"])
                      ]),
                      vue.unref(S).page.name === "person" ? (vue.openBlock(), vue.createBlock(_sfc_main$w, {
                        key: "p" + vue.unref(S).page.arg,
                        "char-id": vue.unref(S).page.arg
                      }, null, 8, ["char-id"])) : vue.unref(S).page.name === "report" ? (vue.openBlock(), vue.createBlock(_sfc_main$s, {
                        key: "r" + JSON.stringify(vue.unref(S).page.arg),
                        arg: vue.unref(S).page.arg
                      }, null, 8, ["arg"])) : vue.unref(S).page.name === "warrant" ? (vue.openBlock(), vue.createBlock(_sfc_main$q, {
                        key: "w" + JSON.stringify(vue.unref(S).page.arg),
                        arg: vue.unref(S).page.arg
                      }, null, 8, ["arg"])) : vue.unref(S).page.name === "case" ? (vue.openBlock(), vue.createBlock(_sfc_main$n, {
                        key: "c" + JSON.stringify(vue.unref(S).page.arg),
                        arg: vue.unref(S).page.arg
                      }, null, 8, ["arg"])) : vue.unref(S).page.name === "print" ? (vue.openBlock(), vue.createBlock(_sfc_main$f, {
                        key: "x" + JSON.stringify(vue.unref(S).page.arg),
                        arg: vue.unref(S).page.arg
                      }, null, 8, ["arg"])) : vue.unref(S).page.name === "med" ? (vue.openBlock(), vue.createBlock(_sfc_main$d, {
                        key: "m" + JSON.stringify(vue.unref(S).page.arg),
                        arg: vue.unref(S).page.arg
                      }, null, 8, ["arg"])) : vue.unref(S).page.name === "medcase" ? (vue.openBlock(), vue.createBlock(_sfc_main$b, {
                        key: "mc" + JSON.stringify(vue.unref(S).page.arg),
                        arg: vue.unref(S).page.arg
                      }, null, 8, ["arg"])) : vue.unref(S).page.name === "patient" ? (vue.openBlock(), vue.createBlock(_sfc_main$a, {
                        key: "mp" + vue.unref(S).page.arg,
                        "char-id": vue.unref(S).page.arg
                      }, null, 8, ["char-id"])) : vue.createCommentVNode("v-if", true)
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 1 },
                    [
                      vue.unref(S).tab === "daybook" ? (vue.openBlock(), vue.createBlock(_sfc_main$y, { key: 0 })) : vue.unref(S).tab === "persons" ? (vue.openBlock(), vue.createBlock(_sfc_main$x, { key: 1 })) : vue.unref(S).tab === "reports" ? (vue.openBlock(), vue.createBlock(_sfc_main$v, { key: 2 })) : vue.unref(S).tab === "warrants" ? (vue.openBlock(), vue.createBlock(_sfc_main$r, { key: 3 })) : vue.unref(S).tab === "circulars" ? (vue.openBlock(), vue.createBlock(_sfc_main$p, { key: 4 })) : vue.unref(S).tab === "cases" ? (vue.openBlock(), vue.createBlock(_sfc_main$o, { key: 5 })) : vue.unref(S).tab === "statements" ? (vue.openBlock(), vue.createBlock(_sfc_main$m, { key: 6 })) : vue.unref(S).tab === "roll" ? (vue.openBlock(), vue.createBlock(_sfc_main$l, { key: 7 })) : vue.unref(S).tab === "statutes" ? (vue.openBlock(), vue.createBlock(_sfc_main$j, { key: 8 })) : vue.unref(S).tab === "manage" ? (vue.openBlock(), vue.createBlock(_sfc_main$h, { key: 9 })) : vue.unref(S).tab === "audit" ? (vue.openBlock(), vue.createBlock(_sfc_main$g, { key: 10 })) : vue.unref(S).tab === "sop" ? (vue.openBlock(), vue.createBlock(_sfc_main$2, { key: 11 })) : vue.unref(S).tab === "med_report" ? (vue.openBlock(), vue.createBlock(_sfc_main$e, {
                        key: 12,
                        kind: "report"
                      })) : vue.unref(S).tab === "med_procedure" ? (vue.openBlock(), vue.createBlock(_sfc_main$e, {
                        key: 13,
                        kind: "procedure"
                      })) : vue.unref(S).tab === "med_death" ? (vue.openBlock(), vue.createBlock(_sfc_main$e, {
                        key: 14,
                        kind: "death"
                      })) : vue.unref(S).tab === "med_cases" ? (vue.openBlock(), vue.createBlock(_sfc_main$c, { key: 15 })) : vue.createCommentVNode("v-if", true)
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  ))
                ])),
                vue.unref(S).reason.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_15, [
                  vue.createElementVNode("div", _hoisted_16, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_17,
                      vue.toDisplayString(vue.unref(t)("ld_reason_title")),
                      1
                      /* TEXT */
                    ),
                    vue.withDirectives(vue.createElementVNode("input", {
                      "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => vue.unref(S).reason.text = $event),
                      class: "pg-input",
                      type: "text",
                      maxlength: "255",
                      placeholder: vue.unref(t)("ld_reason_ph"),
                      "data-field": "ld-reason",
                      onKeydown: vue.withKeys(reasonOk, ["enter"])
                    }, null, 40, _hoisted_18), [
                      [vue.vModelText, vue.unref(S).reason.text]
                    ]),
                    vue.createElementVNode("div", _hoisted_19, [
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        "data-act": "ld-reason-ok",
                        onClick: reasonOk
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_save")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }),
                      vue.createVNode(_component_PgButton, {
                        variant: "quiet",
                        onClick: reasonCancel
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(vue.unref(t)("ld_cancel")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })
                    ])
                  ])
                ])) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("footer", _hoisted_20, [
                  vue.createElementVNode(
                    "span",
                    {
                      class: vue.normalizeClass(["ld-toast", { "is-on": vue.unref(S).toast.on, "is-ok": vue.unref(S).toast.ok }]),
                      "data-toast": ""
                    },
                    vue.toDisplayString(vue.unref(S).toast.text),
                    3
                    /* TEXT, CLASS */
                  ),
                  vue.createElementVNode("span", _hoisted_21, [
                    vue.unref(S).hello.desk ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(S).hello.desk) + " · ",
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createTextVNode(
                      vue.toDisplayString(vue.unref(t)("ld_brand")),
                      1
                      /* TEXT */
                    )
                  ])
                ])
              ]),
              _: 1
              /* STABLE */
            }, 8, ["class", "title"])) : vue.createCommentVNode("v-if", true)
          ]),
          _: 1
          /* STABLE */
        }, 8, ["show"]);
      };
    }
  };
  const NOT_TEXT = ["checkbox", "radio", "button", "submit", "reset", "range", "color", "file", "image"];
  function inTextBox() {
    const el = document.activeElement;
    if (!el) return false;
    if (el.isContentEditable) return true;
    if (el.tagName === "TEXTAREA") return !el.readOnly && !el.disabled;
    return el.tagName === "INPUT" && !el.readOnly && !el.disabled && !NOT_TEXT.includes(el.type);
  }
  function watchTyping() {
    let last = false, open = false;
    const look = () => {
      if (!open) return;
      const now = inTextBox();
      if (now === last) return;
      last = now;
      ui.post("ledgerTyping", { typing: now });
    };
    window.addEventListener("message", (e) => {
      const type = e.data && e.data.type;
      if (type === "ledger:open") {
        open = true;
        last = false;
        look();
      }
      if (type === "ledger:close") open = false;
    });
    document.addEventListener("focusin", look);
    document.addEventListener("focusout", () => setTimeout(look, 0));
    setInterval(look, 250);
  }
  window.addEventListener("message", (e) => {
    if (e.source && e.source !== window.parent && e.source !== window) e.stopImmediatePropagation();
  }, true);
  watchTyping();
  ui.mount(_sfc_main);
})(PoggyUI, Vue);
