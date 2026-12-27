/* Built by tools/ui-vue from redm/poggy_pawnshop/ui-src. Edit the source there, not this file. */
(function(ui, vue) {
  "use strict";
  const _hoisted_1$4 = { class: "n" };
  const _hoisted_2$4 = { class: "u" };
  const _sfc_main$4 = {
    __name: "Countdown",
    props: { left: { type: Number, required: true }, words: { type: Function, required: true }, small: { type: Boolean, default: false }, tone: { type: String, default: "" } },
    setup(__props) {
      const props = __props;
      const parts = vue.computed(() => {
        const s = Math.max(0, props.left);
        return [["days", Math.floor(s / 86400)], ["hours", Math.floor(s / 3600) % 24], ["minutes", Math.floor(s / 60) % 60], ["seconds", s % 60]];
      });
      const two = (n) => String(n).padStart(2, "0");
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock(
          "div",
          {
            class: vue.normalizeClass(["count", [{ "is-small": __props.small }, __props.tone && "is-" + __props.tone]])
          },
          [
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(parts.value, ([k, n]) => {
                return vue.openBlock(), vue.createElementBlock("div", {
                  key: k,
                  class: "part"
                }, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_1$4,
                    vue.toDisplayString(k === "days" ? n : two(n)),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_2$4,
                    vue.toDisplayString(__props.words(k)),
                    1
                    /* TEXT */
                  )
                ]);
              }),
              128
              /* KEYED_FRAGMENT */
            ))
          ],
          2
          /* CLASS */
        );
      };
    }
  };
  const _hoisted_1$3 = ["disabled"];
  const _hoisted_2$3 = ["value"];
  const _hoisted_3$3 = ["disabled"];
  const _hoisted_4$3 = ["disabled"];
  const _sfc_main$3 = {
    __name: "Step",
    props: { modelValue: { type: Number, default: 0 }, min: { type: Number, default: 0 }, max: { type: Number, required: true }, allLabel: { type: String, default: "" } },
    emits: ["update:modelValue"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const set = (v) => emit("update:modelValue", Math.max(props.min, Math.min(props.max, Math.floor(Number(v) || 0))));
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("div", {
          class: "step",
          onClick: _cache[5] || (_cache[5] = vue.withModifiers(() => {
          }, ["stop"]))
        }, [
          vue.createElementVNode("button", {
            type: "button",
            class: "pg-btn",
            disabled: __props.modelValue <= __props.min,
            "aria-label": "Fewer",
            onClick: _cache[0] || (_cache[0] = ($event) => set(__props.modelValue - 1))
          }, "−", 8, _hoisted_1$3),
          vue.createElementVNode("input", {
            class: "pg-input",
            type: "text",
            inputmode: "numeric",
            value: __props.modelValue,
            onChange: _cache[1] || (_cache[1] = ($event) => {
              set($event.target.value);
              $event.target.value = __props.modelValue;
            }),
            onFocus: _cache[2] || (_cache[2] = ($event) => $event.target.select())
          }, null, 40, _hoisted_2$3),
          vue.createElementVNode("button", {
            type: "button",
            class: "pg-btn",
            disabled: __props.modelValue >= __props.max,
            "aria-label": "More",
            onClick: _cache[3] || (_cache[3] = ($event) => set(__props.modelValue + 1))
          }, "+", 8, _hoisted_3$3),
          __props.allLabel ? (vue.openBlock(), vue.createElementBlock("button", {
            key: 0,
            type: "button",
            class: "pg-btn all",
            disabled: __props.modelValue >= __props.max,
            onClick: _cache[4] || (_cache[4] = ($event) => set(__props.max))
          }, vue.toDisplayString(__props.allLabel), 9, _hoisted_4$3)) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$2 = { class: "pg-slot" };
  const _hoisted_2$2 = ["src"];
  const _hoisted_3$2 = {
    key: 1,
    class: "letter"
  };
  const _hoisted_4$2 = {
    key: 2,
    class: "pg-slot-count"
  };
  const _hoisted_5$2 = { class: "words" };
  const _hoisted_6$1 = { class: "pg-row-title" };
  const _hoisted_7$1 = {
    key: 0,
    class: "pg-row-sub"
  };
  const _hoisted_8$1 = {
    key: 1,
    class: "pg-row-sub about"
  };
  const _sfc_main$2 = {
    __name: "Thing",
    props: { thing: { type: Object, required: true }, sub: { type: String, default: "" }, big: { type: Boolean, default: false }, count: { type: Number, default: 0 } },
    setup(__props) {
      const broken = vue.ref(false);
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock(
          "div",
          {
            class: vue.normalizeClass(["thing", { "is-big": __props.big }])
          },
          [
            vue.createElementVNode("div", _hoisted_1$2, [
              __props.thing.image && !broken.value ? (vue.openBlock(), vue.createElementBlock("img", {
                key: 0,
                src: __props.thing.image,
                alt: "",
                onError: _cache[0] || (_cache[0] = ($event) => broken.value = true)
              }, null, 40, _hoisted_2$2)) : (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_3$2,
                vue.toDisplayString(String(__props.thing.label || "?").charAt(0)),
                1
                /* TEXT */
              )),
              __props.count > 1 ? (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_4$2,
                vue.toDisplayString(__props.count),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createElementVNode("div", _hoisted_5$2, [
              vue.createElementVNode(
                "div",
                _hoisted_6$1,
                vue.toDisplayString(__props.thing.label),
                1
                /* TEXT */
              ),
              __props.sub ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_7$1,
                vue.toDisplayString(__props.sub),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              __props.thing.about ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_8$1,
                vue.toDisplayString(__props.thing.about),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              vue.renderSlot(_ctx.$slots, "default")
            ])
          ],
          2
          /* CLASS */
        );
      };
    }
  };
  const _hoisted_1$1 = ["stroke-dashoffset"];
  const _hoisted_2$1 = ["y2", "transform"];
  const _hoisted_3$1 = ["transform"];
  const _hoisted_4$1 = ["transform"];
  const _hoisted_5$1 = ["transform"];
  const _sfc_main$1 = {
    __name: "Watch",
    props: { left: { type: Number, required: true }, term: { type: Number, required: true }, tone: { type: String, default: "" } },
    setup(__props) {
      const props = __props;
      const ROUND = 2 * Math.PI * 82;
      const share = vue.computed(() => Math.max(0, Math.min(1, props.left / Math.max(1, props.term))));
      const ticks = Array.from({ length: 60 }, (_, i) => i);
      const sec = vue.computed(() => props.left % 60 * 6);
      const min = vue.computed(() => props.left / 60 % 60 * 6);
      const hour = vue.computed(() => props.left / 3600 % 12 * 30);
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock(
          "svg",
          {
            class: vue.normalizeClass(["watch", __props.tone && "is-" + __props.tone]),
            viewBox: "0 0 220 262",
            "aria-hidden": "true"
          },
          [
            _cache[3] || (_cache[3] = vue.createStaticVNode('<circle class="line" cx="110" cy="18" r="13"></circle><rect class="metal" x="101" y="29" width="18" height="15" rx="3"></rect><circle class="metal" cx="110" cy="146" r="104"></circle><circle class="face" cx="110" cy="146" r="93"></circle><circle class="ring-back" cx="110" cy="146" r="82"></circle>', 5)),
            vue.createElementVNode("circle", {
              class: "ring",
              cx: "110",
              cy: "146",
              r: "82",
              "stroke-dasharray": ROUND,
              "stroke-dashoffset": ROUND * (1 - share.value),
              transform: "rotate(-90 110 146)"
            }, null, 8, _hoisted_1$1),
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(vue.unref(ticks), (t) => {
                return vue.openBlock(), vue.createElementBlock("line", {
                  key: t,
                  class: vue.normalizeClass(["tick", { "is-long": t % 5 === 0 }]),
                  x1: "110",
                  x2: "110",
                  y1: "74",
                  y2: t % 5 === 0 ? 84 : 79,
                  transform: `rotate(${t * 6} 110 146)`
                }, null, 10, _hoisted_2$1);
              }),
              128
              /* KEYED_FRAGMENT */
            )),
            vue.createElementVNode("g", {
              class: "hand hour",
              transform: `rotate(${hour.value} 110 146)`
            }, _cache[0] || (_cache[0] = [
              vue.createElementVNode(
                "path",
                { d: "M107 148 L110 104 L113 148 Z" },
                null,
                -1
                /* HOISTED */
              )
            ]), 8, _hoisted_3$1),
            vue.createElementVNode("g", {
              class: "hand",
              transform: `rotate(${min.value} 110 146)`
            }, _cache[1] || (_cache[1] = [
              vue.createElementVNode(
                "path",
                { d: "M108 150 L110 84 L112 150 Z" },
                null,
                -1
                /* HOISTED */
              )
            ]), 8, _hoisted_4$1),
            vue.createElementVNode("g", {
              class: "hand sec",
              transform: `rotate(${sec.value} 110 146)`
            }, _cache[2] || (_cache[2] = [
              vue.createElementVNode(
                "line",
                {
                  x1: "110",
                  x2: "110",
                  y1: "162",
                  y2: "80"
                },
                null,
                -1
                /* HOISTED */
              )
            ]), 8, _hoisted_5$1),
            _cache[4] || (_cache[4] = vue.createElementVNode(
              "circle",
              {
                class: "pin",
                cx: "110",
                cy: "146",
                r: "4.5"
              },
              null,
              -1
              /* HOISTED */
            ))
          ],
          2
          /* CLASS */
        );
      };
    }
  };
  const _hoisted_1 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_2 = { class: "pg-price" };
  const _hoisted_3 = { class: "chips" };
  const _hoisted_4 = { class: "pg-list pg-scroll pg-grow" };
  const _hoisted_5 = ["data-item"];
  const _hoisted_6 = {
    key: 0,
    class: "pg-row-sub"
  };
  const _hoisted_7 = { class: "price" };
  const _hoisted_8 = { class: "pg-price" };
  const _hoisted_9 = { class: "pg-row-sub" };
  const _hoisted_10 = { class: "price sum" };
  const _hoisted_11 = {
    key: 0,
    class: "pg-price"
  };
  const _hoisted_12 = { class: "foot" };
  const _hoisted_13 = { class: "pg-text" };
  const _hoisted_14 = { class: "big pg-price" };
  const _hoisted_15 = { class: "pg-text" };
  const _hoisted_16 = { class: "big" };
  const _hoisted_17 = {
    key: 1,
    class: "pg-split"
  };
  const _hoisted_18 = { class: "clock pg-box" };
  const _hoisted_19 = { class: "pg-row-title" };
  const _hoisted_20 = { class: "pg-text" };
  const _hoisted_21 = { class: "pg-list pg-scroll pg-grow" };
  const _hoisted_22 = ["data-ticket", "onClick"];
  const _hoisted_23 = { class: "pg-row-sub" };
  const _hoisted_24 = {
    key: 1,
    class: "pg-row-sub pg-loss"
  };
  const _hoisted_25 = { class: "price sum" };
  const _hoisted_26 = { class: "pg-price" };
  const _hoisted_27 = { class: "pg-list pg-scroll pg-grow" };
  const _hoisted_28 = ["data-goods"];
  const _hoisted_29 = { class: "price" };
  const _hoisted_30 = { class: "pg-price" };
  const _hoisted_31 = {
    key: 0,
    class: "pg-row-sub"
  };
  const _hoisted_32 = { class: "many" };
  const _hoisted_33 = { class: "price sum" };
  const _hoisted_34 = {
    key: 0,
    class: "pg-price"
  };
  const _hoisted_35 = { class: "pg-text intro" };
  const _hoisted_36 = { class: "pieces pg-scroll pg-grow" };
  const _hoisted_37 = ["data-piece"];
  const _hoisted_38 = {
    key: 0,
    class: "pg-row-sub"
  };
  const _hoisted_39 = {
    key: 1,
    class: "pg-row-sub"
  };
  const _hoisted_40 = { class: "worth" };
  const _hoisted_41 = { class: "pg-text" };
  const _hoisted_42 = { class: "big pg-price" };
  const _hoisted_43 = {
    key: 0,
    class: "pg-gain"
  };
  const _hoisted_44 = { key: 0 };
  const _hoisted_45 = { class: "pg-text" };
  const _hoisted_46 = {
    key: 1,
    class: "pg-text"
  };
  const _hoisted_47 = { class: "pg-row-sub" };
  const _hoisted_48 = { class: "pg-text" };
  const _hoisted_49 = {
    key: 1,
    class: "pg-text"
  };
  const _hoisted_50 = { class: "pg-text" };
  const _hoisted_51 = { class: "notes" };
  const _sfc_main = {
    __name: "App",
    setup(__props) {
      const show = vue.ref(false);
      const words = vue.ref({});
      const label = vue.ref("");
      const data = vue.ref(null);
      const tab = vue.ref("pawn");
      const busy = vue.ref("");
      const notes = vue.ref([]);
      let noteId = 0;
      const w = (k, fill) => Object.entries(fill || {}).reduce((s, [a, b]) => s.split(`{${a}}`).join(b), String(words.value[k] || k));
      const usd = (v) => "$" + (Number(v) || 0).toLocaleString("en-US", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
      const list = (v) => Array.isArray(v) ? v : [];
      function say(text, kind2) {
        if (!text) return;
        const id = ++noteId;
        notes.value = notes.value.concat({ id, text, kind: kind2 || "info" }).slice(-3);
        setTimeout(() => {
          notes.value = notes.value.filter((n) => n.id !== id);
        }, 7e3);
      }
      let ahead = 0;
      const now = vue.ref(0);
      const tick = () => {
        now.value = Math.floor(Date.now() / 1e3 + ahead);
      };
      let timer = 0;
      vue.onMounted(() => {
        timer = setInterval(() => {
          if (show.value) {
            tick();
            expired();
          }
        }, 250);
      });
      vue.onBeforeUnmount(() => clearInterval(timer));
      const left = (t) => Math.max(0, t - now.value);
      const tone = (s) => s < 3600 ? "danger" : s < 86400 ? "warning" : "";
      let looked = 0;
      function expired() {
        if (!data.value || busy.value || now.value - looked < 5) return;
        const due = list(data.value.tickets).some((t) => t.due <= now.value) || list(data.value.collectors).some((c) => (c.next || c.from || Infinity) <= now.value);
        if (due) {
          looked = now.value;
          act("open", {});
        }
      }
      function take(res) {
        if (!res) return say(w("try_again"), "error");
        if (res.words) say(res.words, res.kind || (res.ok ? "success" : "error"));
        if (!res.data) return;
        data.value = res.data;
        ahead = res.data.now - Date.now() / 1e3;
        tick();
        const next = {};
        for (const p of list(res.data.pawn)) if (picked.value[p.key]) next[p.key] = Math.min(p.qty, picked.value[p.key]);
        picked.value = next;
      }
      async function act(name, body, mark) {
        if (busy.value) return null;
        busy.value = mark || name;
        let res = null;
        try {
          res = await ui.post(name, body);
          take(res);
        } finally {
          busy.value = "";
        }
        return res;
      }
      ui.onMessage({
        show(m) {
          words.value = m.words || {};
          label.value = m.label || "";
          data.value = null;
          picked.value = {};
          amounts.value = {};
          find.value = "";
          kind.value = "all";
          tab.value = "pawn";
          watched.value = null;
          notes.value = [];
          show.value = true;
        },
        data(m) {
          take(m.res);
        },
        hide() {
          show.value = false;
        }
      });
      const close = () => {
        show.value = false;
        ui.post("close");
      };
      ui.onKey("Escape", () => {
        if (show.value) close();
      });
      const tabs = vue.computed(() => {
        const d = data.value || {};
        return ["pawn", "tickets", "shelf"].concat(list(d.collectors).length ? "collectors" : []).map((k) => ({ value: k, label: w("tab_" + k) }));
      });
      const KINDS = ["collectors", "jewelry", "gems", "metal", "guns", "tools", "furniture", "goods"];
      const picked = vue.ref({});
      const kind = vue.ref("all");
      const goods = vue.computed(() => list(data.value && data.value.pawn).slice().sort((a, b) => KINDS.indexOf(a.kind) - KINDS.indexOf(b.kind) || a.label.localeCompare(b.label)));
      const kinds = vue.computed(() => ["all"].concat(KINDS.filter((k) => goods.value.some((g) => g.kind === k))));
      const shown = vue.computed(() => kinds.value.includes(kind.value) && kind.value !== "all" ? goods.value.filter((g) => g.kind === kind.value) : goods.value);
      const round = (v) => Math.round(v * 100) / 100;
      const runOf = (g, n) => list(g.run).slice(0, n);
      const total = (g, n) => round(g.run ? runOf(g, n).reduce((s, p) => s + p, 0) : g.pay * n);
      const cost = (g, n) => round(g.run ? runOf(g, n).reduce((s, p) => s + Math.ceil(p * (100 + g.markup) - 1e-6) / 100, 0) : g.back * n);
      const most = (g) => g.run ? Math.min(g.qty, g.run.length) : g.qty;
      const lines = vue.computed(() => goods.value.filter((g) => picked.value[g.key] > 0).map((g) => ({ g, n: picked.value[g.key] })));
      const sum = vue.computed(() => round(lines.value.reduce((s, l) => s + total(l.g, l.n), 0)));
      const sumBack = vue.computed(() => round(lines.value.reduce((s, l) => s + cost(l.g, l.n), 0)));
      const pick = (g, n) => {
        picked.value = { ...picked.value, [g.key]: n };
      };
      const pickAll = () => {
        const p = { ...picked.value };
        for (const g of shown.value) p[g.key] = most(g);
        picked.value = p;
      };
      async function pawn() {
        const res = await act("pawn", { lines: lines.value.map((l) => ({ key: l.g.key, qty: l.n, total: total(l.g, l.n) })) });
        if (res && res.ok) {
          picked.value = {};
          watched.value = null;
          tab.value = "tickets";
        }
      }
      const amounts = vue.ref({});
      const amount = (k, qty) => Math.min(qty, amounts.value[k] || 1);
      const setAmount = (k, n) => {
        amounts.value = { ...amounts.value, [k]: n };
      };
      const tickets = vue.computed(() => list(data.value && data.value.tickets));
      const watched = vue.ref(null);
      const ticket = vue.computed(() => tickets.value.find((t) => t.id === watched.value) || tickets.value[0]);
      const ticketAmount = (t) => amounts.value["t" + t.id] ? amount("t" + t.id, t.qty) : t.qty;
      const collect = (t) => act("collect", { id: t.id, qty: ticketAmount(t) }, "t" + t.id);
      const find = vue.ref("");
      const shelf = vue.computed(() => {
        const q = find.value.trim().toLowerCase();
        return list(data.value && data.value.shelf).filter((g) => !q || g.label.toLowerCase().includes(q));
      });
      const buy = (g) => act("buy", { id: g.id, qty: amount("s" + g.id, g.qty), price: g.price }, "s" + g.id);
      const pieces = vue.computed(() => list(data.value && data.value.collectors).map((c) => ({
        ...c,
        mine: goods.value.filter((g) => g.item === c.item).reduce((s, g) => s + g.qty, 0),
        onShelf: list(data.value.shelf).filter((g) => g.item === c.item).reduce((s, g) => s + g.qty, 0),
        up: c.on ? Math.round((c.pays / c.price - 1) * 100) : 0
      })));
      function pawnThese(c) {
        kind.value = "collectors";
        tab.value = "pawn";
        const g = goods.value.find((x) => x.item === c.item);
        if (g && !picked.value[g.key]) pick(g, 1);
      }
      return (_ctx, _cache) => {
        const _component_PgTabs = vue.resolveComponent("PgTabs");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        const _component_PgScreen = vue.resolveComponent("PgScreen");
        return vue.openBlock(), vue.createBlock(_component_PgScreen, { show: show.value }, {
          default: vue.withCtx(() => [
            vue.createVNode(_component_PgWindow, {
              title: label.value,
              width: "min(1120px, 94vw)",
              height: "min(760px, 90vh)",
              onClose: close
            }, {
              head: vue.withCtx(() => [
                data.value ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_1, [
                  vue.createTextVNode(
                    vue.toDisplayString(w("your_money")) + " ",
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "b",
                    _hoisted_2,
                    vue.toDisplayString(usd(data.value.money)),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true)
              ]),
              default: vue.withCtx(() => [
                vue.createVNode(_component_PgTabs, {
                  modelValue: tab.value,
                  "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => tab.value = $event),
                  tabs: tabs.value
                }, null, 8, ["modelValue", "tabs"]),
                data.value && tab.value === "pawn" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    !goods.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, {
                      key: 0,
                      class: "bare"
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(w("pawn_empty")),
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
                        vue.createElementVNode("div", _hoisted_3, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(kinds.value, (k) => {
                              return vue.openBlock(), vue.createBlock(_component_PgButton, {
                                key: k,
                                variant: (kinds.value.includes(kind.value) ? kind.value : "all") === k ? "primary quiet" : "quiet",
                                "data-kind": k,
                                onClick: ($event) => kind.value = k
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(k === "all" ? w("all") : w("kind_" + k)),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["variant", "data-kind", "onClick"]);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          )),
                          _cache[3] || (_cache[3] = vue.createElementVNode(
                            "span",
                            { class: "pg-grow" },
                            null,
                            -1
                            /* HOISTED */
                          )),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            "data-do": "everything",
                            onClick: pickAll
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(w("pawn_everything")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          }),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            "data-do": "none",
                            disabled: !lines.value.length,
                            onClick: _cache[1] || (_cache[1] = ($event) => picked.value = {})
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(w("pawn_none")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          }, 8, ["disabled"])
                        ]),
                        vue.createElementVNode("div", _hoisted_4, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(shown.value, (g) => {
                              return vue.openBlock(), vue.createElementBlock("div", {
                                key: g.key,
                                class: vue.normalizeClass(["pg-row", { "is-selected": picked.value[g.key] > 0 }]),
                                "data-item": g.item
                              }, [
                                vue.createVNode(_sfc_main$2, {
                                  thing: g,
                                  sub: w("you_have", { n: g.qty })
                                }, {
                                  default: vue.withCtx(() => [
                                    g.run && g.run.length > 1 ? (vue.openBlock(), vue.createElementBlock(
                                      "div",
                                      _hoisted_6,
                                      vue.toDisplayString(w("falls")),
                                      1
                                      /* TEXT */
                                    )) : vue.createCommentVNode("v-if", true)
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["thing", "sub"]),
                                vue.createElementVNode("div", _hoisted_7, [
                                  vue.createElementVNode(
                                    "b",
                                    _hoisted_8,
                                    vue.toDisplayString(usd(g.pay)),
                                    1
                                    /* TEXT */
                                  ),
                                  vue.createElementVNode(
                                    "span",
                                    _hoisted_9,
                                    vue.toDisplayString(w("each")),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                vue.createVNode(_sfc_main$3, {
                                  "model-value": picked.value[g.key] || 0,
                                  max: most(g),
                                  "all-label": w("pawn_all"),
                                  "onUpdate:modelValue": ($event) => pick(g, $event)
                                }, null, 8, ["model-value", "max", "all-label", "onUpdate:modelValue"]),
                                vue.createElementVNode("div", _hoisted_10, [
                                  picked.value[g.key] > 0 ? (vue.openBlock(), vue.createElementBlock(
                                    "b",
                                    _hoisted_11,
                                    vue.toDisplayString(usd(total(g, picked.value[g.key]))),
                                    1
                                    /* TEXT */
                                  )) : vue.createCommentVNode("v-if", true)
                                ])
                              ], 10, _hoisted_5);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          ))
                        ]),
                        vue.createElementVNode("div", _hoisted_12, [
                          vue.createElementVNode("div", null, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_13,
                              vue.toDisplayString(w("you_get")),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "b",
                              _hoisted_14,
                              vue.toDisplayString(usd(sum.value)),
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode("div", null, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_15,
                              vue.toDisplayString(w("to_get_back", { days: data.value.days })),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "b",
                              _hoisted_16,
                              vue.toDisplayString(usd(sumBack.value)),
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createVNode(_component_PgButton, {
                            variant: "primary",
                            "data-do": "pawn",
                            disabled: !lines.value.length || !!busy.value,
                            busy: busy.value === "pawn",
                            "busy-text": w("pawning"),
                            onClick: pawn
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(w("pawn")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          }, 8, ["disabled", "busy", "busy-text"])
                        ])
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    ))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : data.value && tab.value === "tickets" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 1 },
                  [
                    vue.createCommentVNode(" buy back "),
                    !ticket.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, {
                      key: 0,
                      class: "bare"
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(w("tickets_empty")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_17, [
                      vue.createElementVNode("div", _hoisted_18, [
                        vue.createVNode(_sfc_main$1, {
                          left: left(ticket.value.due),
                          term: data.value.days * 86400,
                          tone: tone(left(ticket.value.due))
                        }, null, 8, ["left", "term", "tone"]),
                        vue.createElementVNode(
                          "div",
                          _hoisted_19,
                          vue.toDisplayString(ticket.value.label),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_sfc_main$4, {
                          left: left(ticket.value.due),
                          words: w,
                          tone: tone(left(ticket.value.due))
                        }, null, 8, ["left", "tone"]),
                        vue.createElementVNode(
                          "div",
                          _hoisted_20,
                          vue.toDisplayString(w("tick")),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode("div", _hoisted_21, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(tickets.value, (t) => {
                            return vue.openBlock(), vue.createElementBlock("div", {
                              key: t.id,
                              class: vue.normalizeClass(["pg-row is-clickable", { "is-current": t.id === ticket.value.id }]),
                              "data-ticket": t.id,
                              onClick: ($event) => watched.value = t.id
                            }, [
                              vue.createVNode(_sfc_main$2, {
                                thing: t,
                                count: t.qty
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createElementVNode(
                                    "div",
                                    _hoisted_23,
                                    vue.toDisplayString(w("was_paid", { price: usd(t.paid * ticketAmount(t)) })),
                                    1
                                    /* TEXT */
                                  ),
                                  left(t.due) > 0 ? (vue.openBlock(), vue.createBlock(_sfc_main$4, {
                                    key: 0,
                                    small: "",
                                    left: left(t.due),
                                    words: w,
                                    tone: tone(left(t.due))
                                  }, null, 8, ["left", "tone"])) : (vue.openBlock(), vue.createElementBlock(
                                    "div",
                                    _hoisted_24,
                                    vue.toDisplayString(w("time_up")),
                                    1
                                    /* TEXT */
                                  ))
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["thing", "count"]),
                              t.qty > 1 ? (vue.openBlock(), vue.createBlock(_sfc_main$3, {
                                key: 0,
                                "model-value": ticketAmount(t),
                                min: 1,
                                max: t.qty,
                                "onUpdate:modelValue": ($event) => setAmount("t" + t.id, $event)
                              }, null, 8, ["model-value", "max", "onUpdate:modelValue"])) : vue.createCommentVNode("v-if", true),
                              vue.createElementVNode("div", _hoisted_25, [
                                vue.createElementVNode(
                                  "b",
                                  _hoisted_26,
                                  vue.toDisplayString(t.back > 0 ? usd(t.back * ticketAmount(t)) : w("free")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              vue.createVNode(_component_PgButton, {
                                variant: "primary",
                                "data-do": "collect",
                                disabled: !!busy.value || left(t.due) <= 0,
                                busy: busy.value === "t" + t.id,
                                onClick: vue.withModifiers(($event) => collect(t), ["stop"])
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(t.back > 0 ? w("collect") : w("collect_free")),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["disabled", "busy", "onClick"])
                            ], 10, _hoisted_22);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        ))
                      ])
                    ]))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : data.value && tab.value === "shelf" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 2 },
                  [
                    vue.createCommentVNode(" the shelf "),
                    !list(data.value.shelf).length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, {
                      key: 0,
                      class: "bare"
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(w("shelf_empty")),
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
                        vue.createVNode(_component_PgInput, {
                          modelValue: find.value,
                          "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => find.value = $event),
                          class: "find",
                          placeholder: w("search")
                        }, null, 8, ["modelValue", "placeholder"]),
                        !shelf.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(w("shelf_none")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })) : vue.createCommentVNode("v-if", true),
                        vue.createElementVNode("div", _hoisted_27, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(shelf.value, (g) => {
                              return vue.openBlock(), vue.createElementBlock("div", {
                                key: g.id,
                                class: "pg-row",
                                "data-goods": g.id
                              }, [
                                vue.createVNode(_sfc_main$2, {
                                  thing: g,
                                  sub: w("in_stock", { n: g.qty })
                                }, {
                                  default: vue.withCtx(() => [
                                    g.collector ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                                      key: 0,
                                      variant: "accent"
                                    }, {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(w("collector")),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 1
                                      /* STABLE */
                                    })) : vue.createCommentVNode("v-if", true)
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["thing", "sub"]),
                                vue.createElementVNode("div", _hoisted_29, [
                                  vue.createElementVNode(
                                    "b",
                                    _hoisted_30,
                                    vue.toDisplayString(usd(g.price)),
                                    1
                                    /* TEXT */
                                  ),
                                  g.new ? (vue.openBlock(), vue.createElementBlock(
                                    "span",
                                    _hoisted_31,
                                    vue.toDisplayString(w("new_price", { price: usd(g.new) })),
                                    1
                                    /* TEXT */
                                  )) : vue.createCommentVNode("v-if", true)
                                ]),
                                vue.createElementVNode("div", _hoisted_32, [
                                  g.qty > 1 ? (vue.openBlock(), vue.createBlock(_sfc_main$3, {
                                    key: 0,
                                    "model-value": amount("s" + g.id, g.qty),
                                    min: 1,
                                    max: g.qty,
                                    "onUpdate:modelValue": ($event) => setAmount("s" + g.id, $event)
                                  }, null, 8, ["model-value", "max", "onUpdate:modelValue"])) : vue.createCommentVNode("v-if", true)
                                ]),
                                vue.createElementVNode("div", _hoisted_33, [
                                  amount("s" + g.id, g.qty) > 1 ? (vue.openBlock(), vue.createElementBlock(
                                    "b",
                                    _hoisted_34,
                                    vue.toDisplayString(usd(g.price * amount("s" + g.id, g.qty))),
                                    1
                                    /* TEXT */
                                  )) : vue.createCommentVNode("v-if", true)
                                ]),
                                vue.createVNode(_component_PgButton, {
                                  variant: "primary",
                                  "data-do": "buy",
                                  disabled: !!busy.value,
                                  busy: busy.value === "s" + g.id,
                                  onClick: ($event) => buy(g)
                                }, {
                                  default: vue.withCtx(() => [
                                    vue.createTextVNode(
                                      vue.toDisplayString(w("buy")),
                                      1
                                      /* TEXT */
                                    )
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["disabled", "busy", "onClick"])
                              ], 8, _hoisted_28);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          ))
                        ])
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    ))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : data.value && tab.value === "collectors" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 3 },
                  [
                    vue.createCommentVNode(" collectors "),
                    vue.createElementVNode(
                      "p",
                      _hoisted_35,
                      vue.toDisplayString(w("collectors_intro")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("div", _hoisted_36, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(pieces.value, (c) => {
                          return vue.openBlock(), vue.createElementBlock("article", {
                            key: c.item,
                            class: "pg-box piece",
                            "data-piece": c.item
                          }, [
                            vue.createVNode(_sfc_main$2, {
                              thing: c,
                              big: "",
                              sub: w(c.on ? "sold_new" : "new_price", { price: usd(c.price) })
                            }, {
                              default: vue.withCtx(() => [
                                c.mine ? (vue.openBlock(), vue.createElementBlock(
                                  "div",
                                  _hoisted_38,
                                  vue.toDisplayString(w("you_own", { n: c.mine })),
                                  1
                                  /* TEXT */
                                )) : vue.createCommentVNode("v-if", true),
                                c.onShelf ? (vue.openBlock(), vue.createElementBlock(
                                  "div",
                                  _hoisted_39,
                                  vue.toDisplayString(w("see_shelf", { n: c.onShelf })),
                                  1
                                  /* TEXT */
                                )) : vue.createCommentVNode("v-if", true)
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["thing", "sub"]),
                            c.on ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                vue.createElementVNode("div", _hoisted_40, [
                                  vue.createElementVNode(
                                    "span",
                                    _hoisted_41,
                                    vue.toDisplayString(w("pays_now")),
                                    1
                                    /* TEXT */
                                  ),
                                  vue.createElementVNode(
                                    "b",
                                    _hoisted_42,
                                    vue.toDisplayString(usd(c.pays)),
                                    1
                                    /* TEXT */
                                  ),
                                  c.up > 0 ? (vue.openBlock(), vue.createElementBlock(
                                    "span",
                                    _hoisted_43,
                                    vue.toDisplayString(w("up_since", { n: c.up })),
                                    1
                                    /* TEXT */
                                  )) : vue.createCommentVNode("v-if", true)
                                ]),
                                c.step > 0 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_44, [
                                  vue.createElementVNode(
                                    "div",
                                    _hoisted_45,
                                    vue.toDisplayString(w("goes_up", { price: usd(c.step) })),
                                    1
                                    /* TEXT */
                                  ),
                                  vue.createVNode(_sfc_main$4, {
                                    small: "",
                                    left: left(c.next),
                                    words: w
                                  }, null, 8, ["left"])
                                ])) : (vue.openBlock(), vue.createElementBlock(
                                  "div",
                                  _hoisted_46,
                                  vue.toDisplayString(w("at_top")),
                                  1
                                  /* TEXT */
                                )),
                                vue.createElementVNode(
                                  "div",
                                  _hoisted_47,
                                  vue.toDisplayString(w("drops", { n: c.drops })) + ". " + vue.toDisplayString(w("costs_from", { price: usd(c.cost) })) + ".",
                                  1
                                  /* TEXT */
                                ),
                                c.mine ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                  key: 2,
                                  "data-do": "pawn-this",
                                  onClick: ($event) => pawnThese(c)
                                }, {
                                  default: vue.withCtx(() => [
                                    vue.createTextVNode(
                                      vue.toDisplayString(w("pawn_this")),
                                      1
                                      /* TEXT */
                                    )
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true)
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 1 },
                              [
                                c.from ? (vue.openBlock(), vue.createElementBlock(
                                  vue.Fragment,
                                  { key: 0 },
                                  [
                                    vue.createElementVNode(
                                      "div",
                                      _hoisted_48,
                                      vue.toDisplayString(w("stops")),
                                      1
                                      /* TEXT */
                                    ),
                                    vue.createVNode(_sfc_main$4, {
                                      small: "",
                                      left: left(c.from),
                                      words: w
                                    }, null, 8, ["left"])
                                  ],
                                  64
                                  /* STABLE_FRAGMENT */
                                )) : (vue.openBlock(), vue.createElementBlock(
                                  "div",
                                  _hoisted_49,
                                  vue.toDisplayString(w("still_sold")),
                                  1
                                  /* TEXT */
                                )),
                                vue.createElementVNode(
                                  "div",
                                  _hoisted_50,
                                  vue.toDisplayString(w("hold_on", { days: c.days })),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            ))
                          ], 8, _hoisted_37);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ])
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("div", _hoisted_51, [
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(notes.value, (n) => {
                      return vue.openBlock(), vue.createElementBlock(
                        "div",
                        {
                          key: n.id,
                          class: vue.normalizeClass(["note", "is-" + n.kind])
                        },
                        vue.toDisplayString(n.text),
                        3
                        /* TEXT, CLASS */
                      );
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  ))
                ])
              ]),
              _: 1
              /* STABLE */
            }, 8, ["title"])
          ]),
          _: 1
          /* STABLE */
        }, 8, ["show"]);
      };
    }
  };
  ui.mount(_sfc_main);
})(PoggyUI, Vue);
