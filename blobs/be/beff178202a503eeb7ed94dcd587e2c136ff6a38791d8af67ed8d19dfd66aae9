/* Built by tools/ui-vue from redm/poggy_screens/ui-src. Edit the source there, not this file. */
(function(ui, vue) {
  "use strict";
  const _hoisted_1$7 = { class: "ps-stepper" };
  const _hoisted_2$7 = {
    key: 0,
    class: "pg-label ps-stepper-label"
  };
  const _hoisted_3$7 = { class: "pg-switch-value pg-num" };
  const _sfc_main$8 = {
    __name: "Stepper",
    props: {
      label: { type: String, default: "" },
      shown: { type: [String, Number], default: "" }
    },
    emits: ["step"],
    setup(__props, { emit: __emit }) {
      const emit = __emit;
      function go(n, e) {
        emit("step", n * (e && e.shiftKey ? 5 : 1));
      }
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$7, [
          __props.label ? (vue.openBlock(), vue.createElementBlock(
            "span",
            _hoisted_2$7,
            vue.toDisplayString(__props.label),
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          vue.createElementVNode(
            "div",
            {
              class: "pg-switch",
              onWheel: _cache[4] || (_cache[4] = vue.withModifiers(($event) => go($event.deltaY < 0 ? 1 : -1, $event), ["prevent", "stop"]))
            },
            [
              vue.createElementVNode(
                "button",
                {
                  type: "button",
                  class: "pg-switch-btn",
                  "aria-label": "Less",
                  onMousedown: _cache[0] || (_cache[0] = vue.withModifiers(() => {
                  }, ["prevent"])),
                  onClick: _cache[1] || (_cache[1] = ($event) => go(-1, $event))
                },
                "◀",
                32
                /* NEED_HYDRATION */
              ),
              vue.createElementVNode(
                "span",
                _hoisted_3$7,
                vue.toDisplayString(__props.shown),
                1
                /* TEXT */
              ),
              vue.createElementVNode(
                "button",
                {
                  type: "button",
                  class: "pg-switch-btn",
                  "aria-label": "More",
                  onMousedown: _cache[2] || (_cache[2] = vue.withModifiers(() => {
                  }, ["prevent"])),
                  onClick: _cache[3] || (_cache[3] = ($event) => go(1, $event))
                },
                "▶",
                32
                /* NEED_HYDRATION */
              )
            ],
            32
            /* NEED_HYDRATION */
          )
        ]);
      };
    }
  };
  const _hoisted_1$6 = { class: "pg-label" };
  const _hoisted_2$6 = { class: "pg-text" };
  const _hoisted_3$6 = { class: "pg-text" };
  const _hoisted_4$5 = { class: "pg-text ps-hint" };
  const _hoisted_5$5 = { class: "pg-line ps-wrap" };
  const _hoisted_6$5 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_7$5 = { class: "pg-line" };
  const _hoisted_8$5 = {
    key: 2,
    class: "pg-line"
  };
  const _sfc_main$7 = {
    __name: "RentalBox",
    props: { id: { type: Number, required: true }, info: { type: Object, required: true }, t: { type: Function, required: true } },
    setup(__props) {
      const props = __props;
      const choosing = vue.ref(false);
      const days = vue.ref(0);
      const inDays = (n) => n < 1 ? props.t("ui_rent_under_day") : Math.floor(n * 10 + 0.01) / 10 + " " + props.t("ui_rent_days");
      const words = vue.computed(() => {
        const i = props.info;
        if (!i.rented) return props.t(i.closing ? "ui_rental_closed" : "ui_rental_empty");
        return props.t("ui_rental_by") + " " + i.renter + " · " + inDays(i.left) + " " + props.t("ui_rent_left_short");
      });
      const ending = (n, latest) => props.t("ui_rental_ends") + " " + inDays(n) + (latest ? " " + props.t("ui_rental_at_most") : "") + ".";
      const box = vue.ref(null);
      const show = () => vue.nextTick(() => {
        if (box.value) box.value.scrollIntoView({ block: "nearest" });
      });
      vue.onMounted(show);
      vue.watch(choosing, show);
      function step(n) {
        days.value = Math.max(0, Math.min(props.info.most, days.value + n));
      }
      function start() {
        if (props.info.rented) {
          days.value = 0;
          choosing.value = true;
        } else end();
      }
      function end() {
        ui.post("rental_set", { id: props.id, days: days.value });
        choosing.value = false;
      }
      function reopen() {
        ui.post("rental_set", { id: props.id, open: true });
      }
      vue.watch(() => [props.id, props.info.closing, props.info.rented], () => {
        choosing.value = false;
        days.value = 0;
      });
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock(
          "div",
          {
            ref_key: "box",
            ref: box,
            class: "pg-box pg-stack ps-rental"
          },
          [
            vue.createElementVNode(
              "span",
              _hoisted_1$6,
              vue.toDisplayString(__props.t("ui_rental")),
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "div",
              _hoisted_2$6,
              vue.toDisplayString(words.value),
              1
              /* TEXT */
            ),
            choosing.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createVNode(_sfc_main$8, {
                  id: "ps-rental-days",
                  label: __props.t("ui_rental_days"),
                  shown: days.value,
                  onStep: step
                }, null, 8, ["label", "shown"]),
                vue.createElementVNode(
                  "div",
                  _hoisted_3$6,
                  vue.toDisplayString(ending(__props.info.left + days.value, days.value > 0)),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "div",
                  _hoisted_4$5,
                  vue.toDisplayString(__props.t("ui_rental_note")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode("div", _hoisted_5$5, [
                  vue.createVNode(_component_PgButton, {
                    id: "ps-rental-yes",
                    variant: "danger",
                    onClick: end
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(__props.t("ui_rental_stop")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }),
                  vue.createVNode(_component_PgButton, {
                    onClick: _cache[0] || (_cache[0] = ($event) => choosing.value = false)
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(__props.t("ui_cancel")),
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
            )) : __props.info.closing ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                __props.info.rented ? (vue.openBlock(), vue.createElementBlock(
                  "div",
                  _hoisted_6$5,
                  vue.toDisplayString(ending(__props.info.ends, __props.info.ends > __props.info.left + 0.05)),
                  1
                  /* TEXT */
                )) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("div", _hoisted_7$5, [
                  vue.createVNode(_component_PgButton, {
                    id: "ps-rental-open",
                    onClick: reopen
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(__props.t(__props.info.rented ? "ui_rental_keep" : "ui_rental_open")),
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
            )) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_8$5, [
              vue.createVNode(_component_PgButton, {
                id: "ps-rental-stop",
                onClick: start
              }, {
                default: vue.withCtx(() => [
                  vue.createTextVNode(
                    vue.toDisplayString(__props.t(__props.info.rented ? "ui_rental_stop" : "ui_rental_close")),
                    1
                    /* TEXT */
                  )
                ]),
                _: 1
                /* STABLE */
              })
            ]))
          ],
          512
          /* NEED_PATCH */
        );
      };
    }
  };
  const _hoisted_1$5 = { class: "ps-slider-label" };
  const _hoisted_2$5 = ["min", "max", "step", "value"];
  const _hoisted_3$5 = ["step", "value"];
  const _sfc_main$6 = {
    __name: "SliderRow",
    props: {
      label: { type: String, default: "" },
      min: { type: Number, required: true },
      max: { type: Number, required: true },
      step: { type: Number, required: true },
      modelValue: { type: Number, default: 0 }
    },
    emits: ["update:modelValue"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      function set(v) {
        if (isNaN(v)) return;
        v = Math.min(props.max, Math.max(props.min, Math.round(v / props.step) * props.step));
        emit("update:modelValue", parseFloat(v.toFixed(2)));
      }
      function wheel(e) {
        set(props.modelValue + (e.deltaY < 0 ? props.step : -props.step) * (e.shiftKey ? 10 : 1));
      }
      function enter(e) {
        set(parseFloat(e.target.value));
        e.target.blur();
      }
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock(
          "div",
          {
            class: "ps-slider",
            onWheel: vue.withModifiers(wheel, ["prevent", "stop"])
          },
          [
            vue.createElementVNode(
              "span",
              _hoisted_1$5,
              vue.toDisplayString(__props.label),
              1
              /* TEXT */
            ),
            vue.createElementVNode("input", {
              type: "range",
              class: "ps-range",
              min: __props.min,
              max: __props.max,
              step: __props.step,
              value: __props.modelValue,
              onInput: _cache[0] || (_cache[0] = ($event) => set(parseFloat($event.target.value)))
            }, null, 40, _hoisted_2$5),
            vue.createElementVNode("input", {
              type: "number",
              class: "pg-input ps-slider-num pg-num",
              step: __props.step,
              value: __props.modelValue,
              onChange: _cache[1] || (_cache[1] = ($event) => set(parseFloat($event.target.value))),
              onKeydown: vue.withKeys(enter, ["enter"])
            }, null, 40, _hoisted_3$5)
          ],
          32
          /* NEED_HYDRATION */
        );
      };
    }
  };
  const _sfc_main$5 = {
    __name: "WordsBox",
    props: {
      lines: { type: Array, default: () => [] },
      fg: { type: String, default: "" },
      bg: { type: String, default: "" },
      align: { type: String, default: "centre" },
      symbols: { type: Array, default: () => [] }
    },
    emits: ["change", "line"],
    setup(__props, { expose: __expose, emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const box = vue.ref(null);
      let active = [];
      const esc = (t) => String(t).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
      const hex = (c) => "#" + [0, 1, 2].map((i) => Math.max(0, Math.min(255, Math.round(Number(c[i]) || 0))).toString(16).padStart(2, "0")).join("");
      function rgb(v) {
        v = String(v || "");
        let m = /^#?([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{2})$/i.exec(v);
        if (m) return [parseInt(m[1], 16), parseInt(m[2], 16), parseInt(m[3], 16)];
        m = /rgba?\(\s*(\d+)\s*,\s*(\d+)\s*,\s*(\d+)/.exec(v);
        return m ? [Number(m[1]), Number(m[2]), Number(m[3])] : null;
      }
      function symbolHtml(key, c) {
        const y = props.symbols.find((s) => s.key === key);
        if (!y) return "";
        return '<span class="ps-symw" contenteditable="false" data-y="' + key + '"' + (c ? ' style="color:' + hex(c) + '"' : "") + '><span class="ps-sym' + (y.flourish ? " is-flourish" : "") + '" style="aspect-ratio:' + y.w + ";-webkit-mask-image:url(sym_" + key + ".png);mask-image:url(sym_" + key + '.png)"></span></span>';
      }
      function runHtml(r) {
        if (r.y) return symbolHtml(r.y, r.c) + "​";
        return r.c ? '<span style="color:' + hex(r.c) + '">' + esc(r.t) + "</span>" : esc(r.t);
      }
      function lineAttrs(l) {
        const font = l.font === null || l.font === void 0 || l.font === "" ? null : Number(l.font);
        return ' data-size="' + (Number(l.size) || 0) + '"' + (Number.isFinite(font) ? ' data-font="' + font + '"' : "") + (l.bold ? ' data-bold="1"' : "") + (Number(l.track) > 0 ? ' data-track="' + Number(l.track) + '"' : "");
      }
      function lineOf(el, base) {
        const has = (k) => el && el.hasAttribute && el.hasAttribute(k);
        return {
          size: has("data-size") ? Number(el.getAttribute("data-size")) || 0 : base ? base.size : 0,
          font: has("data-font") ? Number(el.getAttribute("data-font")) : base ? base.font : null,
          bold: has("data-bold") ? true : base ? base.bold : false,
          track: has("data-track") ? Number(el.getAttribute("data-track")) || 0 : base ? base.track : 0
        };
      }
      const NONE = { size: 0, font: null, bold: false, track: 0 };
      function render(lines) {
        const list = lines && lines.length ? lines : [{ size: 0, runs: [] }];
        box.value.innerHTML = list.map((l) => "<div" + lineAttrs(l) + ">" + ((l.runs || []).length ? l.runs.map(runHtml).join("") : "<br>") + "</div>").join("");
        active = [];
      }
      const isBlock = (n) => n.nodeType === 1 && (n.tagName === "DIV" || n.tagName === "P");
      function colourOf(node) {
        for (let n = node.parentNode; n && n !== box.value; n = n.parentNode) {
          if (n.nodeType !== 1) continue;
          const c = n.style && n.style.color || n.tagName === "FONT" && n.getAttribute("color");
          if (c) return rgb(c);
        }
        return null;
      }
      function read() {
        const out = [];
        let cur = null;
        const start = (a) => {
          cur = { size: a.size, font: a.font, bold: a.bold, track: a.track, runs: [] };
          out.push(cur);
        };
        function walk(node, size) {
          if (node.nodeType === 3) {
            const t = node.textContent.replace(/​/g, "").replace(/ /g, " ");
            if (!t) return;
            if (!cur) start(size);
            const c = colourOf(node);
            const last = cur.runs[cur.runs.length - 1];
            if (last && String(last.c) === String(c)) last.t += t;
            else cur.runs.push({ t, c });
            return;
          }
          if (node.nodeType !== 1) return;
          if (node.hasAttribute("data-y")) {
            if (!cur) start(size);
            cur.runs.push({ y: node.getAttribute("data-y"), c: node.style && node.style.color && rgb(node.style.color) || colourOf(node) });
            return;
          }
          if (node.tagName === "BR") {
            if (node.nextSibling) {
              if (!cur) start(size);
              cur = null;
              start(size);
            }
            return;
          }
          if (isBlock(node)) {
            const own = lineOf(node, size);
            cur = null;
            if (!Array.from(node.childNodes).some(isBlock)) start(own);
            node.childNodes.forEach((child) => walk(child, own));
            cur = null;
            return;
          }
          node.childNodes.forEach((child) => walk(child, size));
        }
        box.value.childNodes.forEach((child) => walk(child, NONE));
        return out;
      }
      function tell() {
        const lines = read();
        emit("change", { lines, text: lines.map((l) => l.runs.map((r) => r.y ? "*" : r.t).join("")).join("\n") });
      }
      function selectedLines() {
        const sel = window.getSelection();
        if (!sel || !sel.rangeCount || !box.value || !box.value.contains(sel.anchorNode)) return null;
        const range = sel.getRangeAt(0);
        return Array.from(box.value.children).filter((el) => isBlock(el) && range.intersectsNode(el));
      }
      function pickedSymbols() {
        const sel = window.getSelection();
        if (!sel || !sel.rangeCount || sel.isCollapsed || !box.value || !box.value.contains(sel.anchorNode)) return [];
        const range = sel.getRangeAt(0);
        return Array.from(box.value.querySelectorAll(".ps-symw")).filter((el) => range.intersectsNode(el));
      }
      function markSymbols() {
        if (!box.value) return;
        const picked = pickedSymbols();
        box.value.querySelectorAll(".ps-symw").forEach((el) => el.classList.toggle("is-picked", picked.includes(el)));
      }
      function onClick(e) {
        const sym = e.target && e.target.closest ? e.target.closest(".ps-symw") : null;
        if (!sym || !box.value.contains(sym)) return;
        const range = document.createRange();
        range.selectNode(sym);
        const sel = window.getSelection();
        sel.removeAllRanges();
        sel.addRange(range);
      }
      function onSelection() {
        markSymbols();
        const lines = selectedLines();
        if (!lines) return;
        active = lines;
        if (lines[0]) emit("line", lineOf(lines[0], NONE));
      }
      function paintSelection(colour) {
        const sel = window.getSelection();
        if (!sel || sel.isCollapsed || !box.value.contains(sel.anchorNode) || !box.value.contains(sel.focusNode)) return false;
        const symbols = pickedSymbols();
        document.execCommand("styleWithCSS", false, true);
        document.execCommand("foreColor", false, colour);
        symbols.forEach((el) => {
          if (el.isConnected) el.style.color = colour;
        });
        tell();
        return true;
      }
      function unpaint() {
        render(read().map((l) => ({ ...l, runs: l.runs.map((r) => r.y ? { y: r.y, c: null } : { t: r.t, c: null }) })));
        tell();
      }
      function setLine(key, value) {
        if (Array.from(box.value.childNodes).some((c) => !isBlock(c))) render(read());
        let lines = active.filter((el) => el.parentNode === box.value);
        if (!lines.length) lines = Array.from(box.value.children);
        const off = value === null || value === void 0 || value === false || key === "track" && !Number(value);
        lines.forEach((el) => {
          if (off && key !== "size") el.removeAttribute("data-" + key);
          else el.setAttribute("data-" + key, key === "bold" ? "1" : String(value));
        });
        if (lines[0]) emit("line", lineOf(lines[0], NONE));
        tell();
      }
      function addSymbol(key) {
        const html = symbolHtml(key);
        if (!html) return;
        if (!box.value.children.length || Array.from(box.value.childNodes).some((c) => !isBlock(c))) render(read());
        const sel = window.getSelection();
        let range = sel && sel.rangeCount && box.value.contains(sel.anchorNode) ? sel.getRangeAt(0) : null;
        if (!range) {
          box.value.focus();
          range = document.createRange();
          range.selectNodeContents(box.value.lastElementChild || box.value);
          range.collapse(false);
        }
        range.deleteContents();
        let line = range.startContainer;
        while (line && line.parentNode !== box.value) line = line.parentNode;
        if (!line) {
          line = box.value.lastElementChild;
          range.selectNodeContents(line);
          range.collapse(false);
        }
        const holder = document.createElement("div");
        holder.innerHTML = html;
        const sym = holder.firstChild;
        const after = document.createTextNode("​");
        range.insertNode(after);
        range.insertNode(sym);
        Array.from(line.childNodes).forEach((c) => {
          if (c.nodeName === "BR") line.removeChild(c);
        });
        const caret = document.createRange();
        caret.setStart(after, 1);
        caret.collapse(true);
        sel.removeAllRanges();
        sel.addRange(caret);
        tell();
      }
      function onPaste(e) {
        e.preventDefault();
        const text = (e.clipboardData || window.clipboardData).getData("text") || "";
        document.execCommand("insertText", false, text.replace(/\r/g, ""));
      }
      vue.onMounted(() => {
        render(props.lines);
        document.execCommand("defaultParagraphSeparator", false, "div");
        document.addEventListener("selectionchange", onSelection);
      });
      vue.onBeforeUnmount(() => document.removeEventListener("selectionchange", onSelection));
      __expose({ paintSelection, unpaint, setLine, addSymbol });
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock(
          "div",
          {
            id: "ps-words",
            ref_key: "box",
            ref: box,
            class: vue.normalizeClass(["pg-input ps-rich", "is-" + __props.align]),
            contenteditable: "true",
            spellcheck: "false",
            style: vue.normalizeStyle({ color: __props.fg, background: __props.bg }),
            onInput: tell,
            onPaste,
            onClick
          },
          null,
          38
          /* CLASS, STYLE, NEED_HYDRATION */
        );
      };
    }
  };
  function singleTable(bits) {
    const n = 1 << bits;
    const expand = new Uint8Array(n);
    for (let i = 0; i < n; i++) expand[i] = bits === 5 ? i << 3 | i >> 2 : i << 2 | i >> 4;
    const t = new Uint8Array(512);
    for (let v = 0; v < 256; v++) {
      let best = 1e9, ba = 0, bb = 0;
      for (let a = 0; a < n; a++) {
        for (let b = 0; b < n; b++) {
          const mix = (2 * expand[a] + expand[b]) / 3 + 0.5 | 0;
          const err = Math.abs(mix - v) * 100 + Math.abs(expand[a] - expand[b]) * 3;
          if (err < best) {
            best = err;
            ba = a;
            bb = b;
          }
        }
      }
      t[v * 2] = ba;
      t[v * 2 + 1] = bb;
    }
    return t;
  }
  const SINGLE5 = singleTable(5);
  const SINGLE6 = singleTable(6);
  const px = new Float32Array(48);
  const pal = new Float32Array(12);
  const idx = new Uint8Array(16);
  const bestIdx = new Uint8Array(16);
  function to565(r, g, b) {
    let r5 = r * 31 / 255 + 0.5 | 0, g6 = g * 63 / 255 + 0.5 | 0, b5 = b * 31 / 255 + 0.5 | 0;
    if (r5 < 0) r5 = 0;
    else if (r5 > 31) r5 = 31;
    if (g6 < 0) g6 = 0;
    else if (g6 > 63) g6 = 63;
    if (b5 < 0) b5 = 0;
    else if (b5 > 31) b5 = 31;
    return r5 << 11 | g6 << 5 | b5;
  }
  function assign(c0, c1) {
    const r0 = c0 >> 11 << 3 | c0 >> 13, g0 = (c0 >> 5 & 63) << 2 | c0 >> 9 & 3, b0 = (c0 & 31) << 3 | (c0 & 31) >> 2;
    const r1 = c1 >> 11 << 3 | c1 >> 13, g1 = (c1 >> 5 & 63) << 2 | c1 >> 9 & 3, b1 = (c1 & 31) << 3 | (c1 & 31) >> 2;
    pal[0] = r0;
    pal[1] = g0;
    pal[2] = b0;
    pal[3] = r1;
    pal[4] = g1;
    pal[5] = b1;
    pal[6] = (2 * r0 + r1) / 3;
    pal[7] = (2 * g0 + g1) / 3;
    pal[8] = (2 * b0 + b1) / 3;
    pal[9] = (r0 + 2 * r1) / 3;
    pal[10] = (g0 + 2 * g1) / 3;
    pal[11] = (b0 + 2 * b1) / 3;
    let total = 0;
    for (let i = 0; i < 16; i++) {
      const r = px[i * 3], g = px[i * 3 + 1], b = px[i * 3 + 2];
      let best = 1e12, bi = 0;
      for (let k = 0; k < 4; k++) {
        const dr = r - pal[k * 3], dg = g - pal[k * 3 + 1], db = b - pal[k * 3 + 2];
        const e = dr * dr + dg * dg + db * db;
        if (e < best) {
          best = e;
          bi = k;
        }
      }
      idx[i] = bi;
      total += best;
    }
    return total;
  }
  const W0 = [1, 0, 2 / 3, 1 / 3];
  function encodeBC1(rgba, width, height) {
    if (width % 4 || height % 4) throw new Error("BC1 needs a width and height that divide by 4");
    if (rgba.length < width * height * 4) throw new Error("Not enough pixels for " + width + "x" + height);
    const bw = width >> 2, bh = height >> 2;
    const out = new Uint8Array(bw * bh * 8);
    let o = 0;
    for (let by = 0; by < bh; by++) {
      for (let bx = 0; bx < bw; bx++, o += 8) {
        let minR = 255, minG = 255, minB = 255, maxR = 0, maxG = 0, maxB = 0;
        let sumR = 0, sumG = 0, sumB = 0;
        for (let y = 0; y < 4; y++) {
          let s = ((by * 4 + y) * width + bx * 4) * 4;
          for (let x = 0; x < 4; x++, s += 4) {
            const r = rgba[s], g = rgba[s + 1], b = rgba[s + 2];
            const p = (y * 4 + x) * 3;
            px[p] = r;
            px[p + 1] = g;
            px[p + 2] = b;
            if (r < minR) minR = r;
            if (r > maxR) maxR = r;
            if (g < minG) minG = g;
            if (g > maxG) maxG = g;
            if (b < minB) minB = b;
            if (b > maxB) maxB = b;
            sumR += r;
            sumG += g;
            sumB += b;
          }
        }
        let c0, c1, bits = 0;
        if (minR === maxR && minG === maxG && minB === maxB) {
          c0 = SINGLE5[minR * 2] << 11 | SINGLE6[minG * 2] << 5 | SINGLE5[minB * 2];
          c1 = SINGLE5[minR * 2 + 1] << 11 | SINGLE6[minG * 2 + 1] << 5 | SINGLE5[minB * 2 + 1];
          if (c0 === c1) bits = 0;
          else if (c0 > c1) bits = 2863311530;
          else {
            const t = c0;
            c0 = c1;
            c1 = t;
            bits = 4294967295;
          }
        } else {
          const mR = sumR / 16, mG = sumG / 16, mB = sumB / 16;
          let cRR = 0, cRG = 0, cRB = 0, cGG = 0, cGB = 0, cBB = 0;
          for (let i = 0; i < 48; i += 3) {
            const dr = px[i] - mR, dg = px[i + 1] - mG, db = px[i + 2] - mB;
            cRR += dr * dr;
            cRG += dr * dg;
            cRB += dr * db;
            cGG += dg * dg;
            cGB += dg * db;
            cBB += db * db;
          }
          let ax = maxR - minR, ay = maxG - minG, az = maxB - minB;
          if (ax * (cRR * ax + cRG * ay + cRB * az) + ay * (cRG * ax + cGG * ay + cGB * az) + az * (cRB * ax + cGB * ay + cBB * az) < 1e-3) {
            ax = 1;
            ay = 1;
            az = 1;
          }
          for (let it = 0; it < 6; it++) {
            const nx = cRR * ax + cRG * ay + cRB * az;
            const ny = cRG * ax + cGG * ay + cGB * az;
            const nz = cRB * ax + cGB * ay + cBB * az;
            const m = Math.max(Math.abs(nx), Math.abs(ny), Math.abs(nz));
            if (m < 1e-9) break;
            ax = nx / m;
            ay = ny / m;
            az = nz / m;
          }
          const len = Math.sqrt(ax * ax + ay * ay + az * az) || 1;
          ax /= len;
          ay /= len;
          az /= len;
          let lo = 1e9, hi = -1e9;
          for (let i = 0; i < 48; i += 3) {
            const d = (px[i] - mR) * ax + (px[i + 1] - mG) * ay + (px[i + 2] - mB) * az;
            if (d < lo) lo = d;
            if (d > hi) hi = d;
          }
          c0 = to565(mR + ax * hi, mG + ay * hi, mB + az * hi);
          c1 = to565(mR + ax * lo, mG + ay * lo, mB + az * lo);
          let best = assign(c0, c1);
          bestIdx.set(idx);
          {
            const t0 = to565(maxR, maxG, maxB), t1 = to565(minR, minG, minB);
            if (t0 !== c0 || t1 !== c1) {
              const e = assign(t0, t1);
              if (e < best) {
                best = e;
                c0 = t0;
                c1 = t1;
                bestIdx.set(idx);
              }
            }
          }
          for (let pass = 0; pass < 3 && best > 0; pass++) {
            let a00 = 0, a01 = 0, a11 = 0;
            let r0 = 0, g0 = 0, b0 = 0, r1 = 0, g1 = 0, b1 = 0;
            for (let i = 0; i < 16; i++) {
              const w0 = W0[bestIdx[i]], w1 = 1 - w0;
              a00 += w0 * w0;
              a01 += w0 * w1;
              a11 += w1 * w1;
              const r = px[i * 3], g = px[i * 3 + 1], b = px[i * 3 + 2];
              r0 += w0 * r;
              g0 += w0 * g;
              b0 += w0 * b;
              r1 += w1 * r;
              g1 += w1 * g;
              b1 += w1 * b;
            }
            const det = a00 * a11 - a01 * a01;
            if (Math.abs(det) < 1e-6) break;
            const inv = 1 / det;
            const t0 = to565((r0 * a11 - r1 * a01) * inv, (g0 * a11 - g1 * a01) * inv, (b0 * a11 - b1 * a01) * inv);
            const t1 = to565((r1 * a00 - r0 * a01) * inv, (g1 * a00 - g0 * a01) * inv, (b1 * a00 - b0 * a01) * inv);
            if (t0 === c0 && t1 === c1) break;
            const e = assign(t0, t1);
            if (e < best) {
              best = e;
              c0 = t0;
              c1 = t1;
              bestIdx.set(idx);
            } else break;
          }
          if (c0 === c1) {
            bits = 0;
          } else {
            const swap = c0 < c1;
            if (swap) {
              const t = c0;
              c0 = c1;
              c1 = t;
            }
            bits = 0;
            for (let i = 15; i >= 0; i--) {
              let k = bestIdx[i];
              if (swap) k ^= 1;
              bits = bits << 2 | k;
            }
          }
        }
        out[o] = c0 & 255;
        out[o + 1] = c0 >> 8;
        out[o + 2] = c1 & 255;
        out[o + 3] = c1 >> 8;
        out[o + 4] = bits & 255;
        out[o + 5] = bits >>> 8 & 255;
        out[o + 6] = bits >>> 16 & 255;
        out[o + 7] = bits >>> 24 & 255;
      }
    }
    return out;
  }
  function hexToBytes(hex) {
    if (typeof hex !== "string" || hex.length % 2 || /[^0-9a-f]/i.test(hex)) throw new Error("Bad hex string");
    const out = new Uint8Array(hex.length / 2);
    for (let i = 0; i < out.length; i++) out[i] = parseInt(hex.substr(i * 2, 2), 16);
    return out;
  }
  function textureName(mould, index) {
    if (mould.textures.length === 1) return mould.textures[0].name;
    return "f" + String(index).padStart(2, "0");
  }
  function fillMould(mould, bin, textures) {
    if (!mould || !Array.isArray(mould.textures) || !mould.textures.length) throw new Error("Bad mould");
    if (bin.length !== mould.raw_size) throw new Error("Mould " + mould.name + " is " + bin.length + " bytes, expected " + mould.raw_size);
    if (!textures.length) throw new Error("Nothing to write");
    if (textures.length > mould.textures.length) throw new Error("Too many pictures for " + mould.name);
    const byName = /* @__PURE__ */ new Map();
    for (const t of mould.textures) byName.set(t.name, t);
    const raw = new Uint8Array(bin);
    for (let i = 0; i < mould.textures.length; i++) {
      const slot = byName.get(textureName(mould, i));
      if (!slot) throw new Error("Mould " + mould.name + " has no texture " + textureName(mould, i));
      const data = textures[Math.min(i, textures.length - 1)];
      if (data.length !== slot.size) throw new Error("Picture " + i + " is " + data.length + " bytes, the mould needs " + slot.size);
      if (slot.offset < 0 || slot.offset + slot.size > raw.length) throw new Error("Mould " + mould.name + " points outside itself");
      raw.set(data, slot.offset);
    }
    return raw;
  }
  function deflateStored(bytes) {
    const blocks = Math.max(1, Math.ceil(bytes.length / 65535));
    const out = new Uint8Array(bytes.length + blocks * 5);
    let o = 0;
    for (let i = 0; i < blocks; i++) {
      const start = i * 65535;
      const len = Math.min(65535, bytes.length - start);
      out[o++] = i === blocks - 1 ? 1 : 0;
      out[o++] = len & 255;
      out[o++] = len >> 8;
      out[o++] = ~len & 255;
      out[o++] = ~len >> 8 & 255;
      out.set(bytes.subarray(start, start + len), o);
      o += len;
    }
    return out;
  }
  function canCompress() {
    if (typeof CompressionStream === "undefined") return false;
    try {
      new CompressionStream("deflate-raw");
      return true;
    } catch (e) {
      return false;
    }
  }
  async function deflateRaw(bytes) {
    if (!canCompress()) return deflateStored(bytes);
    const stream = new Blob([bytes]).stream().pipeThrough(new CompressionStream("deflate-raw"));
    return new Uint8Array(await new Response(stream).arrayBuffer());
  }
  async function buildDictionary(mould, bin, textures, options) {
    const header = hexToBytes(mould.header);
    if (header.length !== 16) throw new Error("Mould " + mould.name + " has a bad header");
    const raw = fillMould(mould, bin, textures);
    const packed = await deflateRaw(raw);
    const out = new Uint8Array(16 + packed.length);
    out.set(header, 0);
    out.set(packed, 16);
    return out;
  }
  const HEADS = {
    pic512: "AAAAAAAAAADwAABQAAAAAAAAAAAAAAAAAQAAAAAAAAAwAQBQAAAAAAEAAQAAAAAAIAEAUAAAAAABAAEAAAAAALAAkUABAAAAACQAAAgAAAACgAAYAAAAAAACIAEBAAFIDQABAAAAAQBAAQBQAAAAAKgAAFAAAAAAAAAAYAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgACRQAEAAAAAAAAAAAAAAAEEAAAAAAAABQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAUAAAAAAAAAAAAAAAAPmAjAAAAAAAAAAAAAAAAABwAAAAAAAAAAAAAAAAAAAA",
    pic1024: "AAAAAAAAAADwAABQAAAAAAAAAAAAAAAAAQAAAAAAAAAwAQBQAAAAAAEAAQAAAAAAIAEAUAAAAAABAAEAAAAAALAAkUABAAAAAJAAAAgAAAACgAAYAAAAAAAEQAIBAAFIDQABAAAAAQBAAQBQAAAAAKgAAFAAAAAAAAAAYAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgACRQAEAAAAAAAAAAAAAAAEEAAAAAAAABQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAUAAAAAAAAAAAAAAAAPmAjAAAAAAAAAAAAAAAAABwAAAAAAAAAAAAAAAAAAAA"
  };
  const MOULDS = {
    "pic512": {
      "name": "pic512",
      "header": "52534338020000005001000002000200",
      "raw_size": 131408,
      "format": "BC1_SRGB",
      "mips": 1,
      "textures": [
        {
          "name": "p",
          "w": 512,
          "h": 288,
          "offset": 336,
          "size": 73728
        }
      ]
    },
    "pic1024": {
      "name": "pic1024",
      "header": "52534338020000005001000002000500",
      "raw_size": 328016,
      "format": "BC1_SRGB",
      "mips": 1,
      "textures": [
        {
          "name": "p",
          "w": 1024,
          "h": 576,
          "offset": 336,
          "size": 294912
        }
      ]
    }
  };
  function mouldBin(name) {
    const m = MOULDS[name];
    const bin = new Uint8Array(m.raw_size);
    const head = atob(HEADS[name]);
    for (let i = 0; i < head.length; i++) bin[i] = head.charCodeAt(i);
    return bin;
  }
  const PIECE = 6e4;
  let table = null;
  function crc32(bytes) {
    if (!table) {
      table = new Uint32Array(256);
      for (let i = 0; i < 256; i++) {
        let c = i;
        for (let k = 0; k < 8; k++) c = c & 1 ? 3988292384 ^ c >>> 1 : c >>> 1;
        table[i] = c >>> 0;
      }
    }
    let crc = 4294967295;
    for (let i = 0; i < bytes.length; i++) crc = table[(crc ^ bytes[i]) & 255] ^ crc >>> 8;
    return (crc ^ 4294967295) >>> 0;
  }
  function fromBase64(text) {
    const bin = atob(text);
    const out = new Uint8Array(bin.length);
    for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
    return out;
  }
  function toBase64Pieces(bytes) {
    const pieces = [];
    const step = PIECE / 4 * 3;
    for (let at = 0; at < bytes.length; at += step) {
      let bin = "";
      const end = Math.min(bytes.length, at + step);
      for (let i = at; i < end; i += 8192) bin += String.fromCharCode.apply(null, bytes.subarray(i, Math.min(end, i + 8192)));
      pieces.push(btoa(bin));
    }
    return pieces;
  }
  async function openPicture(blob) {
    if (typeof createImageBitmap === "function") {
      try {
        return await createImageBitmap(blob);
      } catch (e) {
      }
    }
    const url = URL.createObjectURL(blob);
    try {
      const img = new Image();
      await new Promise((res, rej) => {
        img.onload = res;
        img.onerror = () => rej(new Error("decode"));
        img.src = url;
      });
      return img;
    } finally {
      setTimeout(() => URL.revokeObjectURL(url), 3e4);
    }
  }
  function drawWhole(ctx, source, srcW, srcH, dw, dh) {
    const c = { sx: 0, sy: 0, sw: srcW, sh: srcH };
    let sx = c.sx, sy = c.sy, sw = c.sw, sh = c.sh, src = source, k = 0;
    const scratch = [document.createElement("canvas"), document.createElement("canvas")];
    while (sw > dw * 2 && sh > dh * 2 && k < 8) {
      const nw = Math.max(dw, Math.round(sw / 2)), nh = Math.max(dh, Math.round(sh / 2));
      const tmp = scratch[k % 2];
      tmp.width = nw;
      tmp.height = nh;
      const tc = tmp.getContext("2d");
      tc.imageSmoothingEnabled = true;
      tc.imageSmoothingQuality = "high";
      tc.drawImage(src, sx, sy, sw, sh, 0, 0, nw, nh);
      src = tmp;
      sx = 0;
      sy = 0;
      sw = nw;
      sh = nh;
      k++;
    }
    ctx.imageSmoothingEnabled = true;
    ctx.imageSmoothingQuality = "high";
    ctx.fillStyle = "#000";
    ctx.fillRect(0, 0, dw, dh);
    ctx.drawImage(src, sx, sy, sw, sh, 0, 0, dw, dh);
  }
  async function fileFromPixels(quality, rgba, options) {
    const mould = MOULDS[quality];
    if (!mould) throw new Error("quality");
    const t = mould.textures[0];
    const texture = encodeBC1(rgba, t.w, t.h);
    return buildDictionary(mould, mouldBin(quality), [texture]);
  }
  async function makePicture(bytes, mime, quality) {
    const mould = MOULDS[quality];
    if (!mould) throw new Error("quality");
    const t = mould.textures[0];
    const pic = await openPicture(new Blob([bytes], { type: mime || "image/png" }));
    const w = pic.width || pic.naturalWidth, h = pic.height || pic.naturalHeight;
    if (!w || !h) throw new Error("decode");
    const canvas = document.createElement("canvas");
    canvas.width = t.w;
    canvas.height = t.h;
    const ctx = canvas.getContext("2d");
    drawWhole(ctx, pic, w, h, t.w, t.h);
    if (pic.close) pic.close();
    const rgba = ctx.getImageData(0, 0, t.w, t.h).data;
    const ar = Math.max(0.2, Math.min(5, Math.round(w / h * 1e4) / 1e4));
    const file = await fileFromPixels(quality, rgba);
    let preview = "";
    try {
      preview = canvas.toDataURL("image/jpeg", 0.8);
    } catch (e) {
    }
    return { file, size: file.length, crc: crc32(file), pieces: toBase64Pieces(file), preview, ar };
  }
  const _hoisted_1$4 = { class: "pg-stack" };
  const _hoisted_2$4 = { class: "pg-text ps-hint" };
  const _hoisted_3$4 = { class: "pg-line ps-pair" };
  const _hoisted_4$4 = { class: "pg-line ps-pair" };
  const _hoisted_5$4 = { class: "pg-field pg-grow" };
  const _hoisted_6$4 = { class: "pg-label" };
  const _hoisted_7$4 = { class: "pg-field pg-grow" };
  const _hoisted_8$4 = { class: "pg-label" };
  const _hoisted_9$4 = { class: "pg-field" };
  const _hoisted_10$4 = { class: "pg-label" };
  const _hoisted_11$4 = ["src"];
  const _hoisted_12$4 = {
    key: 2,
    class: "pg-text ps-hint"
  };
  const _hoisted_13$4 = {
    key: 3,
    class: "pg-box pg-text ps-pack-note is-bad"
  };
  const _hoisted_14$4 = {
    key: 4,
    class: "pg-box pg-text ps-pack-note"
  };
  const _hoisted_15$4 = {
    key: 5,
    class: "pg-text ps-hint"
  };
  const _hoisted_16$4 = {
    key: 6,
    class: "pg-text ps-hint"
  };
  const _hoisted_17$4 = { class: "pg-num" };
  const _hoisted_18$2 = { class: "pg-label" };
  const _hoisted_19$2 = { class: "pg-num" };
  const _hoisted_20$2 = { class: "pg-scroll ps-list" };
  const _hoisted_21$2 = ["title", "disabled", "onClick"];
  const _hoisted_22$2 = { class: "pg-actions ps-wrap" };
  const _sfc_main$4 = {
    __name: "PackMaker",
    setup(__props) {
      const open = vue.ref(false);
      const text = vue.ref({});
      const list = vue.ref([]);
      const limits = vue.reactive({ max: 40, maxMB: 8, large: true, mine: 0, maxMine: 0 });
      const form = vue.reactive({
        url: "",
        id: "",
        title: "",
        quality: "pic512",
        background: "no",
        who: "everyone",
        jobs: "",
        characters: "",
        groups: ""
      });
      const busy = vue.ref(false);
      const stage = vue.ref("");
      const error = vue.ref("");
      const done = vue.ref("");
      const preview = vue.ref("");
      const previewShape = vue.ref("1.7778");
      const removing = vue.ref("");
      const t = (key) => text.value[key] || key;
      const qualityOptions = vue.computed(() => {
        const out = [{ value: "pic512", label: t("ui_pack_q512") }];
        if (limits.large) out.push({ value: "pic1024", label: t("ui_pack_q1024") });
        return out;
      });
      const yesNo = vue.computed(() => [{ value: "no", label: t("ui_no") }, { value: "yes", label: t("ui_yes") }]);
      const whoOptions = vue.computed(() => [{ value: "everyone", label: t("ui_pack_everyone") }, { value: "listed", label: t("ui_pack_listed") }]);
      const full = vue.computed(() => list.value.length >= limits.max || limits.maxMine > 0 && limits.mine >= limits.maxMine);
      function setId(v) {
        form.id = String(v || "");
        const clean = form.id.toLowerCase().replace(/[\s-]+/g, "_").replace(/[^a-z0-9_]/g, "").slice(0, 16);
        if (clean !== form.id) vue.nextTick(() => {
          form.id = clean;
        });
      }
      const words = (s) => String(s || "").split(",").map((w) => w.trim()).filter(Boolean);
      function allowFromForm() {
        const jobs = words(form.jobs).map((w) => {
          const m = /^(.*?)\s*[:=]\s*(\d+)$/.exec(w);
          return m ? { job: m[1].trim(), rank: Number(m[2]) } : { job: w, rank: 0 };
        });
        return { jobs, characters: words(form.characters), groups: words(form.groups) };
      }
      function whoLine(allow) {
        if (!allow) return t("ui_pack_everyone");
        const parts2 = [];
        if (allow.jobs && allow.jobs.length) parts2.push(allow.jobs.map((j) => j.job + (j.rank ? " " + j.rank + "+" : "")).join(", "));
        if (allow.characters && allow.characters.length) parts2.push(allow.characters.join(", "));
        if (allow.groups && allow.groups.length) parts2.push(allow.groups.join(", "));
        return parts2.join(" · ") || t("ui_pack_everyone");
      }
      function rowSub(p) {
        return p.key + " · " + p.w + " x " + p.h + (p.background ? " · " + t("ui_pack_bg_short") : "") + " · " + whoLine(p.allow);
      }
      function takeState(state) {
        if (!state) return;
        list.value = Array.isArray(state.list) ? state.list : [];
        limits.max = Number(state.max) || 40;
        limits.maxMB = Number(state.maxMB) || 8;
        limits.large = state.large !== false;
        limits.mine = Number(state.mine) || 0;
        limits.maxMine = Number(state.maxMine) || 0;
        if (!limits.large) form.quality = "pic512";
      }
      let parts = null;
      let watchdog = null;
      function alive() {
        clearTimeout(watchdog);
        if (busy.value) watchdog = setTimeout(() => stop2(t("ui_pack_timeout"), true), 15e4);
      }
      function stop2(why, tellServer) {
        clearTimeout(watchdog);
        busy.value = false;
        stage.value = "";
        parts = null;
        if (why) error.value = why;
        if (tellServer) ui.post("pack_cancel");
      }
      function make() {
        if (busy.value) return;
        error.value = "";
        done.value = "";
        preview.value = "";
        if (!form.url.trim() || !form.id) {
          error.value = t("ui_pack_need_link");
          return;
        }
        busy.value = true;
        stage.value = "fetch";
        parts = null;
        alive();
        ui.post("pack_fetch", {
          url: form.url.trim(),
          id: form.id,
          title: form.title.trim(),
          quality: form.quality,
          background: form.background === "yes",
          restricted: form.who === "listed",
          allow: allowFromForm()
        });
      }
      async function convert(got) {
        try {
          const chunks = got.pieces.map(fromBase64);
          let size = 0;
          for (const c of chunks) size += c.length;
          if (size !== got.info.size) throw new Error("size");
          const bytes = new Uint8Array(size);
          let at = 0;
          for (const c of chunks) {
            bytes.set(c, at);
            at += c.length;
          }
          const made = await makePicture(bytes, got.info.mime, got.info.quality);
          if (!busy.value) return;
          preview.value = made.preview;
          previewShape.value = String(made.ar);
          stage.value = "send";
          alive();
          for (let i = 0; i < made.pieces.length; i++) {
            await ui.post("pack_file", {
              job: got.job,
              index: i + 1,
              total: made.pieces.length,
              text: made.pieces[i],
              ar: made.ar,
              size: made.size,
              crc: made.crc
            });
          }
        } catch (e) {
          stop2(t("ui_pack_cannot_open"), true);
        }
      }
      function remove(p) {
        if (busy.value) return;
        if (removing.value !== p.id) {
          removing.value = p.id;
          return;
        }
        removing.value = "";
        error.value = "";
        done.value = "";
        preview.value = "";
        busy.value = true;
        stage.value = "reload";
        alive();
        ui.post("pack_remove", { id: p.id });
      }
      function close() {
        stop2("", false);
        open.value = false;
        ui.post("pack_close");
      }
      ui.onMessage({
        pack_open(msg) {
          text.value = msg.text || {};
          takeState(msg.state);
          error.value = "";
          done.value = "";
          preview.value = "";
          removing.value = "";
          busy.value = false;
          stage.value = "";
          open.value = true;
        },
        pack_state(msg) {
          takeState(msg.state);
          stop2("", false);
        },
        pack_close() {
          stop2("", false);
          open.value = false;
        },
        pack_data(msg) {
          if (!busy.value) return;
          if (!parts || parts.job !== msg.job) parts = { job: msg.job, total: Number(msg.total) || 0, got: 0, pieces: [], info: null };
          const i = Number(msg.index) || 0;
          if (i < 1 || i > parts.total || typeof msg.text !== "string" || parts.pieces[i - 1] !== void 0) return;
          parts.pieces[i - 1] = msg.text;
          parts.got += 1;
          if (msg.info) parts.info = msg.info;
          alive();
          if (parts.got === parts.total && parts.info) {
            const got = parts;
            parts = null;
            stage.value = "convert";
            convert(got);
          }
        },
        pack_status(msg) {
          if (busy.value) {
            stage.value = String(msg.stage || "");
            alive();
          }
        },
        pack_error(msg) {
          stop2(String(msg.words || ""), false);
        },
        pack_done(msg) {
          takeState(msg.state);
          stop2("", false);
          done.value = String(msg.words || "");
          form.url = "";
          form.id = "";
          form.title = "";
        }
      });
      ui.onKey("Escape", () => {
        if (open.value) close();
      });
      return (_ctx, _cache) => {
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        return open.value ? (vue.openBlock(), vue.createBlock(_component_PgWindow, {
          key: 0,
          class: "ps-panel",
          title: t("ui_pack_title"),
          width: "430px",
          onClose: close
        }, {
          default: vue.withCtx(() => [
            vue.createElementVNode("div", _hoisted_1$4, [
              vue.createElementVNode(
                "div",
                _hoisted_2$4,
                vue.toDisplayString(t("ui_pack_intro")) + " " + vue.toDisplayString(t("ui_pack_max_size")) + " " + vue.toDisplayString(limits.maxMB) + " MB.",
                1
                /* TEXT */
              ),
              vue.createVNode(_component_PgInput, {
                id: "ps-pack-url",
                modelValue: form.url,
                "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => form.url = $event),
                label: t("ui_pack_link"),
                placeholder: "https://",
                disabled: busy.value
              }, null, 8, ["modelValue", "label", "disabled"]),
              vue.createElementVNode("div", _hoisted_3$4, [
                vue.createVNode(_component_PgInput, {
                  id: "ps-pack-id",
                  class: "pg-grow",
                  "model-value": form.id,
                  "onUpdate:modelValue": setId,
                  label: t("ui_pack_id"),
                  placeholder: "poster_1",
                  disabled: busy.value
                }, null, 8, ["model-value", "label", "disabled"]),
                vue.createVNode(_component_PgInput, {
                  id: "ps-pack-name",
                  class: "pg-grow",
                  modelValue: form.title,
                  "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => form.title = $event),
                  label: t("ui_pack_name"),
                  disabled: busy.value
                }, null, 8, ["modelValue", "label", "disabled"])
              ]),
              vue.createElementVNode("div", _hoisted_4$4, [
                vue.createElementVNode("div", _hoisted_5$4, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_6$4,
                    vue.toDisplayString(t("ui_pack_quality")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    id: "ps-pack-quality",
                    modelValue: form.quality,
                    "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => form.quality = $event),
                    options: qualityOptions.value
                  }, null, 8, ["modelValue", "options"])
                ]),
                vue.createElementVNode("div", _hoisted_7$4, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_8$4,
                    vue.toDisplayString(t("ui_pack_background")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    id: "ps-pack-background",
                    modelValue: form.background,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => form.background = $event),
                    options: yesNo.value
                  }, null, 8, ["modelValue", "options"])
                ])
              ]),
              vue.createElementVNode("div", _hoisted_9$4, [
                vue.createElementVNode(
                  "span",
                  _hoisted_10$4,
                  vue.toDisplayString(t("ui_pack_who")),
                  1
                  /* TEXT */
                ),
                vue.createVNode(_component_PgSwitcher, {
                  id: "ps-pack-who",
                  modelValue: form.who,
                  "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => form.who = $event),
                  options: whoOptions.value
                }, null, 8, ["modelValue", "options"])
              ]),
              form.who === "listed" ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  vue.createVNode(_component_PgInput, {
                    id: "ps-pack-jobs",
                    modelValue: form.jobs,
                    "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => form.jobs = $event),
                    label: t("ui_pack_jobs"),
                    placeholder: "sheriff:2, doctor",
                    disabled: busy.value
                  }, null, 8, ["modelValue", "label", "disabled"]),
                  vue.createVNode(_component_PgInput, {
                    id: "ps-pack-characters",
                    modelValue: form.characters,
                    "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => form.characters = $event),
                    label: t("ui_pack_characters"),
                    placeholder: "John Marston, 57",
                    disabled: busy.value
                  }, null, 8, ["modelValue", "label", "disabled"]),
                  vue.createVNode(_component_PgInput, {
                    id: "ps-pack-groups",
                    modelValue: form.groups,
                    "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => form.groups = $event),
                    label: t("ui_pack_groups"),
                    placeholder: "admin",
                    disabled: busy.value
                  }, null, 8, ["modelValue", "label", "disabled"])
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true),
              preview.value ? (vue.openBlock(), vue.createElementBlock("img", {
                key: 1,
                class: "ps-pack-preview",
                src: preview.value,
                style: vue.normalizeStyle({ aspectRatio: previewShape.value }),
                alt: ""
              }, null, 12, _hoisted_11$4)) : vue.createCommentVNode("v-if", true),
              busy.value ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_12$4,
                vue.toDisplayString(t("ui_pack_stage_" + stage.value)),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              error.value ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_13$4,
                vue.toDisplayString(error.value),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              done.value ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_14$4,
                vue.toDisplayString(done.value),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              full.value && !busy.value ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_15$4,
                vue.toDisplayString(t(list.value.length >= limits.max ? "ui_pack_full" : "ui_pack_full_mine")),
                1
                /* TEXT */
              )) : limits.maxMine > 0 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_16$4, [
                vue.createTextVNode(
                  vue.toDisplayString(t("ui_pack_yours")) + " ",
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "span",
                  _hoisted_17$4,
                  vue.toDisplayString(limits.mine) + " / " + vue.toDisplayString(limits.maxMine),
                  1
                  /* TEXT */
                )
              ])) : vue.createCommentVNode("v-if", true),
              _cache[8] || (_cache[8] = vue.createElementVNode(
                "div",
                { class: "pg-rule" },
                null,
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("span", _hoisted_18$2, [
                vue.createTextVNode(
                  vue.toDisplayString(t("ui_pack_made")) + " ",
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "span",
                  _hoisted_19$2,
                  vue.toDisplayString(list.value.length) + " / " + vue.toDisplayString(limits.max),
                  1
                  /* TEXT */
                )
              ]),
              vue.createElementVNode("div", _hoisted_20$2, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(list.value, (p) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: p.id,
                      title: p.title,
                      sub: rowSub(p)
                    }, vue.createSlots({
                      _: 2
                      /* DYNAMIC */
                    }, [
                      p.canRemove !== false ? {
                        name: "actions",
                        fn: vue.withCtx(() => [
                          removing.value === p.id ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                            key: 0,
                            variant: "danger",
                            disabled: busy.value,
                            onClick: vue.withModifiers(($event) => remove(p), ["stop"])
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(t("ui_remove_sure")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["disabled", "onClick"])) : (vue.openBlock(), vue.createElementBlock("button", {
                            key: 1,
                            type: "button",
                            class: "pg-switch-btn ps-mini",
                            title: t("ui_remove"),
                            disabled: busy.value,
                            onClick: vue.withModifiers(($event) => remove(p), ["stop"])
                          }, "×", 8, _hoisted_21$2))
                        ]),
                        key: "0"
                      } : void 0
                    ]), 1032, ["title", "sub"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !list.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(t("ui_pack_none")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ]),
              vue.createElementVNode("div", _hoisted_22$2, [
                vue.createVNode(_component_PgButton, {
                  id: "ps-pack-close",
                  onClick: close
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(t("ui_pack_close")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  id: "ps-pack-make",
                  variant: "primary",
                  disabled: full.value,
                  busy: busy.value,
                  "busy-text": t("ui_pack_working"),
                  onClick: make
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(t("ui_pack_make")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["disabled", "busy", "busy-text"])
              ])
            ])
          ]),
          _: 1
          /* STABLE */
        }, 8, ["title"])) : vue.createCommentVNode("v-if", true);
      };
    }
  };
  const _hoisted_1$3 = { class: "ps-panel ps-gal" };
  const _hoisted_2$3 = { class: "pg-panel-head ps-gal-solid" };
  const _hoisted_3$3 = { class: "pg-title" };
  const _hoisted_4$3 = { class: "pg-window-head-extra" };
  const _hoisted_5$3 = { class: "ps-gal-solid ps-gal-tools" };
  const _hoisted_6$3 = {
    key: 0,
    class: "pg-field"
  };
  const _hoisted_7$3 = { class: "pg-label" };
  const _hoisted_8$3 = {
    key: 1,
    class: "pg-field"
  };
  const _hoisted_9$3 = { class: "pg-label" };
  const _hoisted_10$3 = {
    key: 2,
    class: "pg-field"
  };
  const _hoisted_11$3 = { class: "pg-label" };
  const _hoisted_12$3 = { class: "pg-field" };
  const _hoisted_13$3 = { class: "pg-label" };
  const _hoisted_14$3 = ["title", "onClick"];
  const _hoisted_15$3 = ["data-key"];
  const _hoisted_16$3 = { class: "ps-gal-name" };
  const _hoisted_17$3 = { class: "ps-gal-sub" };
  const _hoisted_18$1 = { class: "ps-gal-solid ps-gal-foot" };
  const _hoisted_19$1 = { class: "pg-line" };
  const _hoisted_20$1 = ["disabled"];
  const _hoisted_21$1 = { class: "pg-text pg-num" };
  const _hoisted_22$1 = ["disabled"];
  const _hoisted_23$1 = { class: "pg-text ps-hint pg-grow ps-gal-detail" };
  const _hoisted_24$1 = { class: "pg-actions ps-wrap" };
  const PER_PAGE = 12;
  const _sfc_main$3 = {
    __name: "Gallery",
    props: {
      items: { type: Array, default: () => [] },
      mode: { type: String, default: "browse" },
      t: { type: Function, required: true },
      canPlace: { type: Boolean, default: false },
      canUpload: { type: Boolean, default: false }
    },
    emits: ["pick", "place", "upload", "close"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const kind = vue.ref("all");
      const who = vue.ref("all");
      const pack = vue.ref("all");
      const sort = vue.ref("name");
      const search = vue.ref("");
      const page = vue.ref(0);
      const selKey = vue.ref("");
      const veil = vue.ref(null);
      const grid = vue.ref(null);
      const kindOptions = vue.computed(() => [
        { value: "all", label: props.t("ui_home_all") },
        { value: "picture", label: props.t("ui_home_pictures") },
        { value: "video", label: props.t("ui_home_videos") }
      ]);
      const whoOptions = vue.computed(() => [
        { value: "all", label: props.t("ui_gal_by_anyone") },
        { value: "mine", label: props.t("ui_gal_by_me") }
      ]);
      const sortOptions = vue.computed(() => [
        { value: "name", label: props.t("ui_gal_sort_name") },
        { value: "name_desc", label: props.t("ui_gal_sort_name_desc") },
        { value: "newest", label: props.t("ui_gal_sort_newest") },
        { value: "size", label: props.t("ui_gal_sort_size") },
        { value: "pack", label: props.t("ui_gal_sort_pack") }
      ]);
      const base = vue.computed(() => props.items.filter((m) => props.mode === "video" ? m.type === "video" : props.mode === "background" ? m.type === "picture" && m.background : props.mode === "picture" ? m.type === "picture" : true));
      const packOptions = vue.computed(() => [{ value: "all", label: props.t("ui_gal_all_packs") }].concat([...new Set(base.value.map((m) => m.pack))].sort().map((p) => ({ value: p, label: p }))));
      const hasMine = vue.computed(() => base.value.some((m) => m.mine));
      const byName = (a, b) => String(a.title).localeCompare(String(b.title), void 0, { sensitivity: "base" }) || (a.key < b.key ? -1 : 1);
      const shown = vue.computed(() => {
        const words = search.value.trim().toLowerCase();
        const list = base.value.filter((m) => (props.mode !== "browse" || kind.value === "all" || m.type === kind.value) && (who.value === "all" || m.mine) && (pack.value === "all" || m.pack === pack.value) && (!words || String(m.title).toLowerCase().includes(words) || m.key.includes(words)));
        const s = sort.value;
        return list.sort((a, b) => s === "name_desc" ? byName(b, a) : s === "newest" ? (b.at || 0) - (a.at || 0) || byName(a, b) : s === "size" ? b.w * b.h - a.w * a.h || byName(a, b) : s === "pack" ? a.pack < b.pack ? -1 : a.pack > b.pack ? 1 : byName(a, b) : byName(a, b));
      });
      const pages = vue.computed(() => Math.max(1, Math.ceil(shown.value.length / PER_PAGE)));
      const cells = vue.computed(() => shown.value.slice(page.value * PER_PAGE, page.value * PER_PAGE + PER_PAGE));
      const fillers = vue.computed(() => PER_PAGE - cells.value.length);
      const selected = vue.computed(() => props.items.find((m) => m.key === selKey.value) || null);
      function sub(m) {
        return (m.type === "video" ? props.t("ui_slide_video") + (m.seconds ? " · " + m.seconds + " s" : "") : m.w && m.h ? m.w + " x " + m.h : props.t("ui_slide_picture")) + (m.sound ? " · " + props.t("ui_with_sound") : "") + (m.mine ? " · " + props.t("ui_gal_mine") : "");
      }
      function detail(m) {
        return m.key + (m.by ? " · " + props.t("ui_gal_made_by") + " " + m.by : "");
      }
      function step(n) {
        page.value = Math.max(0, Math.min(pages.value - 1, page.value + n));
      }
      function press(m) {
        if (props.mode === "browse") {
          selKey.value = selKey.value === m.key ? "" : m.key;
          return;
        }
        emit("pick", m);
      }
      let last = "";
      function measure() {
        const box = veil.value && veil.value.getBoundingClientRect();
        const out = [];
        if (box && box.width > 0 && box.height > 0 && grid.value) {
          grid.value.querySelectorAll(".ps-gal-hole").forEach((el) => {
            const r = el.getBoundingClientRect();
            if (r.width < 2 || r.height < 2) return;
            out.push({
              key: el.dataset.key,
              x: (r.left - box.left) / box.width,
              y: (r.top - box.top) / box.height,
              w: r.width / box.width,
              h: r.height / box.height
            });
          });
        }
        const now = JSON.stringify(out);
        if (now === last) return;
        last = now;
        ui.post("gallery_cells", { cells: out });
      }
      function measureSoon() {
        vue.nextTick(() => requestAnimationFrame(measure));
      }
      vue.watch(cells, measureSoon);
      vue.watch([kind, who, pack, sort, search], () => {
        page.value = 0;
      });
      vue.watch(pages, (n) => {
        if (page.value > n - 1) page.value = n - 1;
      });
      let again = null;
      vue.onMounted(() => {
        measureSoon();
        again = setInterval(measure, 500);
        window.addEventListener("resize", measure);
      });
      vue.onBeforeUnmount(() => {
        clearInterval(again);
        window.removeEventListener("resize", measure);
        ui.post("gallery_cells", { cells: [] });
      });
      return (_ctx, _cache) => {
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock(
          "div",
          {
            ref_key: "veil",
            ref: veil,
            class: "ps-gal-veil"
          },
          [
            vue.createElementVNode("section", _hoisted_1$3, [
              vue.createElementVNode("header", _hoisted_2$3, [
                vue.createElementVNode(
                  "h1",
                  _hoisted_3$3,
                  vue.toDisplayString(__props.t(__props.mode === "browse" ? "ui_gal_title" : "ui_gal_title_" + __props.mode)),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode("div", _hoisted_4$3, [
                  vue.createElementVNode("button", {
                    type: "button",
                    class: "pg-close",
                    "aria-label": "Close",
                    onClick: _cache[0] || (_cache[0] = ($event) => emit("close"))
                  }, "×")
                ])
              ]),
              vue.createElementVNode("div", _hoisted_5$3, [
                vue.createVNode(_component_PgInput, {
                  id: "ps-gal-search",
                  modelValue: search.value,
                  "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => search.value = $event),
                  class: "ps-gal-search",
                  label: __props.t("ui_gal_search")
                }, null, 8, ["modelValue", "label"]),
                __props.mode === "browse" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_6$3, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_7$3,
                    vue.toDisplayString(__props.t("ui_gal_show")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    id: "ps-gal-kind",
                    modelValue: kind.value,
                    "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => kind.value = $event),
                    options: kindOptions.value
                  }, null, 8, ["modelValue", "options"])
                ])) : vue.createCommentVNode("v-if", true),
                hasMine.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_8$3, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_9$3,
                    vue.toDisplayString(__props.t("ui_gal_by")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    id: "ps-gal-who",
                    modelValue: who.value,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => who.value = $event),
                    options: whoOptions.value
                  }, null, 8, ["modelValue", "options"])
                ])) : vue.createCommentVNode("v-if", true),
                packOptions.value.length > 2 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_10$3, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_11$3,
                    vue.toDisplayString(__props.t("ui_gal_pack")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    id: "ps-gal-pack",
                    modelValue: pack.value,
                    "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => pack.value = $event),
                    options: packOptions.value
                  }, null, 8, ["modelValue", "options"])
                ])) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("div", _hoisted_12$3, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_13$3,
                    vue.toDisplayString(__props.t("ui_gal_sort")),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgSwitcher, {
                    id: "ps-gal-sort",
                    modelValue: sort.value,
                    "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => sort.value = $event),
                    options: sortOptions.value
                  }, null, 8, ["modelValue", "options"])
                ])
              ]),
              vue.createElementVNode(
                "div",
                {
                  ref_key: "grid",
                  ref: grid,
                  class: "ps-gal-grid"
                },
                [
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(cells.value, (m) => {
                      return vue.openBlock(), vue.createElementBlock("button", {
                        key: m.key,
                        type: "button",
                        class: vue.normalizeClass(["ps-gal-cell", { "is-selected": selKey.value === m.key }]),
                        title: m.key,
                        onClick: ($event) => press(m)
                      }, [
                        vue.createElementVNode("span", {
                          class: "ps-gal-hole",
                          "data-key": m.key
                        }, null, 8, _hoisted_15$3),
                        vue.createElementVNode(
                          "span",
                          _hoisted_16$3,
                          vue.toDisplayString(m.title),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_17$3,
                          vue.toDisplayString(sub(m)),
                          1
                          /* TEXT */
                        )
                      ], 10, _hoisted_14$3);
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  )),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(fillers.value, (n) => {
                      return vue.openBlock(), vue.createElementBlock("div", {
                        key: "f" + n,
                        class: "ps-gal-cell is-filler"
                      }, _cache[12] || (_cache[12] = [
                        vue.createElementVNode(
                          "span",
                          { class: "ps-gal-hole is-filled" },
                          null,
                          -1
                          /* HOISTED */
                        ),
                        vue.createElementVNode(
                          "span",
                          { class: "ps-gal-name" },
                          " ",
                          -1
                          /* HOISTED */
                        ),
                        vue.createElementVNode(
                          "span",
                          { class: "ps-gal-sub" },
                          " ",
                          -1
                          /* HOISTED */
                        )
                      ]));
                    }),
                    128
                    /* KEYED_FRAGMENT */
                  ))
                ],
                512
                /* NEED_PATCH */
              ),
              vue.createElementVNode("footer", _hoisted_18$1, [
                vue.createElementVNode("div", _hoisted_19$1, [
                  vue.createElementVNode("button", {
                    type: "button",
                    class: "pg-switch-btn ps-mini",
                    disabled: page.value <= 0,
                    onClick: _cache[6] || (_cache[6] = ($event) => step(-1))
                  }, "◀", 8, _hoisted_20$1),
                  vue.createElementVNode(
                    "span",
                    _hoisted_21$1,
                    vue.toDisplayString(page.value + 1) + " / " + vue.toDisplayString(pages.value),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("button", {
                    type: "button",
                    class: "pg-switch-btn ps-mini",
                    disabled: page.value >= pages.value - 1,
                    onClick: _cache[7] || (_cache[7] = ($event) => step(1))
                  }, "▶", 8, _hoisted_22$1),
                  vue.createElementVNode("span", _hoisted_23$1, [
                    !shown.value.length ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(__props.t(__props.items.length ? "ui_gal_none_match" : "ui_no_media")),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : selected.value ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(selected.value.title) + " · " + vue.toDisplayString(detail(selected.value)),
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
                          vue.toDisplayString(shown.value.length) + " " + vue.toDisplayString(__props.t("ui_gal_count")),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    ))
                  ])
                ]),
                vue.createElementVNode("div", _hoisted_24$1, [
                  __props.canUpload ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 0,
                    id: "ps-gal-upload",
                    onClick: _cache[8] || (_cache[8] = ($event) => emit("upload"))
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(__props.t("ui_home_upload")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true),
                  __props.mode === "background" ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 1,
                    id: "ps-gal-nobg",
                    onClick: _cache[9] || (_cache[9] = ($event) => emit("pick", null))
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(__props.t("ui_gal_no_background")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true),
                  __props.mode === "browse" && __props.canPlace ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 2,
                    id: "ps-gal-place",
                    variant: "primary",
                    disabled: !selected.value,
                    onClick: _cache[10] || (_cache[10] = ($event) => emit("place", selected.value))
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(__props.t("ui_home_put_on")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }, 8, ["disabled"])) : vue.createCommentVNode("v-if", true),
                  vue.createVNode(_component_PgButton, {
                    id: "ps-gal-close",
                    onClick: _cache[11] || (_cache[11] = ($event) => emit("close"))
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(__props.t(__props.mode === "browse" ? "ui_close" : "ui_cancel")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])
              ])
            ])
          ],
          512
          /* NEED_PATCH */
        );
      };
    }
  };
  const _hoisted_1$2 = { class: "pg-stack" };
  const _hoisted_2$2 = { class: "pg-line ps-wrap" };
  const _hoisted_3$2 = {
    key: 0,
    class: "pg-text ps-hint"
  };
  const _hoisted_4$2 = { class: "pg-label pg-grow" };
  const _hoisted_5$2 = { class: "pg-num" };
  const _hoisted_6$2 = {
    key: 1,
    class: "pg-text ps-hint"
  };
  const _hoisted_7$2 = { class: "pg-label" };
  const _hoisted_8$2 = { class: "pg-scroll ps-list" };
  const _hoisted_9$2 = { class: "pg-label" };
  const _hoisted_10$2 = { class: "pg-scroll ps-list" };
  const _hoisted_11$2 = {
    key: 1,
    class: "pg-text ps-hint"
  };
  const _hoisted_12$2 = { class: "pg-label" };
  const _hoisted_13$2 = { class: "pg-text" };
  const _hoisted_14$2 = { class: "pg-num" };
  const _hoisted_15$2 = { class: "pg-num" };
  const _hoisted_16$2 = { class: "pg-text ps-hint" };
  const _hoisted_17$2 = { class: "pg-actions" };
  const _sfc_main$2 = {
    __name: "Home",
    setup(__props) {
      const open = vue.ref(false);
      const text = vue.ref({});
      const tab = vue.ref("screens");
      const gallery = vue.ref(false);
      const removing = vue.ref(null);
      const rental = vue.ref(null);
      const s = vue.ref({
        here: false,
        mine: [],
        others: [],
        media: [],
        volume: 100,
        soundOn: true,
        total: 0,
        drawn: 0,
        limit: 0,
        command: "screen",
        rights: {},
        takings: []
      });
      const money = (n) => t("ui_rent_money").replace("%s", String(n));
      const t = (key) => text.value[key] || key;
      const tabs = vue.computed(() => [
        { value: "screens", label: t("ui_home_tab_screens") },
        { value: "me", label: t("ui_home_tab_me") }
      ]);
      const full = vue.computed(() => s.value.limit > 0 && s.value.mine.length >= s.value.limit);
      const mineLabel = vue.computed(() => t("ui_home_mine") + (s.value.limit > 0 ? " (" + s.value.mine.length + " " + t("ui_home_of") + " " + s.value.limit + ")" : ""));
      function rowSub(r) {
        const where = r.here ? t("ui_home_here") : r.dist + " " + t("ui_home_away");
        return where + " · " + r.slides + " " + t(r.slides === 1 ? "ui_home_slide" : "ui_home_slides") + " · " + t("ui_size_" + r.size) + (r.space ? " · " + t("ui_rent_a_space") : "") + rentWords(r);
      }
      function rentWords(r) {
        if (r.rent === "due") return " · " + t("ui_rent_due");
        if (r.rent === "vacant") return " · " + t(r.closing ? "ui_rental_closed_short" : "ui_rent_vacant");
        if (r.rent !== "paid") return "";
        return " · " + (r.left < 1 ? t("ui_rent_under_day") : Math.floor(r.left * 10) / 10 + " " + t("ui_rent_days")) + " " + t("ui_rent_left_short") + (r.closing ? " · " + t("ui_rental_last") : "");
      }
      function close() {
        if (!open.value) return;
        open.value = false;
        ui.post("home_close");
      }
      function act(name, data) {
        removing.value = null;
        ui.post(name, data);
      }
      function remove(r) {
        if (removing.value !== r.id) {
          removing.value = r.id;
          return;
        }
        removing.value = null;
        ui.post("home_remove", { id: r.id });
      }
      async function stepVolume(n) {
        const v = Math.max(0, Math.min(100, (Number(s.value.volume) || 0) + n * 5));
        s.value.volume = v;
        const r = await ui.post("home_volume", { pct: v });
        if (r && typeof r.volume === "number") s.value.volume = r.volume;
      }
      ui.onMessage({
        home_open(msg) {
          text.value = msg.text || {};
          if (msg.state) s.value = msg.state;
          tab.value = "screens";
          removing.value = null;
          rental.value = null;
          gallery.value = false;
          open.value = true;
        },
        home_state(msg) {
          if (!open.value || !msg.state) return;
          const vol = s.value.volume;
          s.value = msg.state;
          s.value.volume = vol;
        },
        home_close() {
          open.value = false;
        }
      });
      ui.onKey("Escape", () => {
        if (!open.value) return;
        if (gallery.value) gallery.value = false;
        else close();
      });
      return (_ctx, _cache) => {
        const _component_PgTabs = vue.resolveComponent("PgTabs");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        return vue.openBlock(), vue.createElementBlock(
          vue.Fragment,
          null,
          [
            open.value && gallery.value ? (vue.openBlock(), vue.createBlock(_sfc_main$3, {
              key: 0,
              items: s.value.media || [],
              mode: "browse",
              t,
              "can-place": s.value.rights.place && !full.value,
              "can-upload": !!s.value.rights.packs,
              onClose: _cache[0] || (_cache[0] = ($event) => gallery.value = false),
              onPlace: _cache[1] || (_cache[1] = ($event) => act("home_new", { media: $event.key })),
              onUpload: _cache[2] || (_cache[2] = ($event) => act("home_pack"))
            }, null, 8, ["items", "can-place", "can-upload"])) : vue.createCommentVNode("v-if", true),
            open.value && !gallery.value ? (vue.openBlock(), vue.createBlock(_component_PgWindow, {
              key: 1,
              class: "ps-panel ps-home",
              title: t("ui_home_title"),
              width: "480px",
              onClose: close
            }, {
              default: vue.withCtx(() => [
                vue.createElementVNode("div", _hoisted_1$2, [
                  vue.createVNode(_component_PgTabs, {
                    modelValue: tab.value,
                    "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => tab.value = $event),
                    tabs: tabs.value
                  }, null, 8, ["modelValue", "tabs"]),
                  vue.createCommentVNode(" ── Screens ─────────────────────────────────────────────── "),
                  tab.value === "screens" ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      vue.createElementVNode("div", _hoisted_2$2, [
                        s.value.here ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 0,
                          id: "ps-home-edit-here",
                          variant: "primary",
                          onClick: _cache[4] || (_cache[4] = ($event) => act("home_edit", { id: s.value.here }))
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(t("ui_home_edit_here")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })) : vue.createCommentVNode("v-if", true),
                        s.value.rights.place ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 1,
                          id: "ps-home-new",
                          variant: s.value.here ? "" : "primary",
                          disabled: full.value,
                          onClick: _cache[5] || (_cache[5] = ($event) => act("home_new"))
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(t("ui_home_new")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        }, 8, ["variant", "disabled"])) : vue.createCommentVNode("v-if", true),
                        vue.createVNode(_component_PgButton, {
                          id: "ps-home-gallery",
                          onClick: _cache[6] || (_cache[6] = ($event) => gallery.value = true)
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(t("ui_home_gallery")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        }),
                        s.value.rights.packs ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                          key: 2,
                          id: "ps-home-pack",
                          onClick: _cache[7] || (_cache[7] = ($event) => act("home_pack"))
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(t("ui_home_upload")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })) : vue.createCommentVNode("v-if", true)
                      ]),
                      s.value.rights.rentPay ? (vue.openBlock(), vue.createElementBlock(
                        "div",
                        _hoisted_3$2,
                        vue.toDisplayString(t("ui_rent_home_note")),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true),
                      vue.createCommentVNode(" rent paid for the spaces of a job this player runs spaces for "),
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(s.value.takings || [], (k) => {
                          return vue.openBlock(), vue.createElementBlock("div", {
                            key: k.job,
                            class: "pg-box pg-line"
                          }, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_4$2,
                              vue.toDisplayString(t("ui_takings")) + " · " + vue.toDisplayString(k.job),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "span",
                              _hoisted_5$2,
                              vue.toDisplayString(money(k.amount)),
                              1
                              /* TEXT */
                            ),
                            k.collect ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 0,
                              variant: "quiet",
                              disabled: k.amount <= 0,
                              onClick: ($event) => act("home_collect", { job: k.job })
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(t("ui_takings_collect")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["disabled", "onClick"])) : vue.createCommentVNode("v-if", true)
                          ]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !s.value.rights.place ? (vue.openBlock(), vue.createElementBlock(
                        "div",
                        _hoisted_6$2,
                        vue.toDisplayString(t("ui_home_cannot_place")),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true),
                      vue.createElementVNode(
                        "span",
                        _hoisted_7$2,
                        vue.toDisplayString(mineLabel.value),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_8$2, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(s.value.mine, (r) => {
                            return vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              {
                                key: r.id
                              },
                              [
                                vue.createVNode(_component_PgRow, {
                                  title: r.title,
                                  sub: rowSub(r),
                                  current: r.here
                                }, {
                                  actions: vue.withCtx(() => [
                                    r.near ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                      key: 0,
                                      variant: "quiet",
                                      onClick: ($event) => act("home_edit", { id: r.id })
                                    }, {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(t("ui_home_edit")),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                      key: 1,
                                      variant: "quiet",
                                      onClick: ($event) => act("home_route", { id: r.id })
                                    }, {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(t("ui_home_route")),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["onClick"])),
                                    r.canPay ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                      key: 2,
                                      variant: "quiet",
                                      onClick: ($event) => act("home_rent", { id: r.id })
                                    }, {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(t("ui_rent_add_days")),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true),
                                    !r.near && !r.space ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                      key: 3,
                                      variant: "quiet",
                                      onClick: ($event) => act("home_bring", { id: r.id })
                                    }, {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(t("ui_home_bring")),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true),
                                    r.rental ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                      key: 4,
                                      variant: "quiet",
                                      onClick: ($event) => rental.value = rental.value === r.id ? null : r.id
                                    }, {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(t("ui_rental")),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true),
                                    vue.createVNode(_component_PgButton, {
                                      variant: "quiet danger",
                                      onClick: ($event) => remove(r)
                                    }, {
                                      default: vue.withCtx(() => [
                                        vue.createTextVNode(
                                          vue.toDisplayString(removing.value === r.id ? t("ui_remove_sure") : t(r.space && !r.staff ? "ui_rent_give_up" : "ui_remove")),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["onClick"])
                                  ]),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["title", "sub", "current"]),
                                rental.value === r.id && r.rental ? (vue.openBlock(), vue.createBlock(_sfc_main$7, {
                                  key: 0,
                                  id: r.id,
                                  info: r.rental,
                                  t
                                }, null, 8, ["id", "info"])) : vue.createCommentVNode("v-if", true)
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            );
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        )),
                        !s.value.mine.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(t("ui_home_none_mine")),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 1
                          /* STABLE */
                        })) : vue.createCommentVNode("v-if", true)
                      ]),
                      s.value.others.length ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 2 },
                        [
                          vue.createElementVNode(
                            "span",
                            _hoisted_9$2,
                            vue.toDisplayString(t("ui_home_others")),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("div", _hoisted_10$2, [
                            (vue.openBlock(true), vue.createElementBlock(
                              vue.Fragment,
                              null,
                              vue.renderList(s.value.others, (r) => {
                                return vue.openBlock(), vue.createElementBlock(
                                  vue.Fragment,
                                  {
                                    key: r.id
                                  },
                                  [
                                    vue.createVNode(_component_PgRow, {
                                      title: r.title,
                                      sub: rowSub(r),
                                      current: r.here
                                    }, {
                                      actions: vue.withCtx(() => [
                                        r.near ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                          key: 0,
                                          variant: "quiet",
                                          onClick: ($event) => act("home_edit", { id: r.id })
                                        }, {
                                          default: vue.withCtx(() => [
                                            vue.createTextVNode(
                                              vue.toDisplayString(t("ui_home_edit")),
                                              1
                                              /* TEXT */
                                            )
                                          ]),
                                          _: 2
                                          /* DYNAMIC */
                                        }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                          key: 1,
                                          variant: "quiet",
                                          onClick: ($event) => act("home_route", { id: r.id })
                                        }, {
                                          default: vue.withCtx(() => [
                                            vue.createTextVNode(
                                              vue.toDisplayString(t("ui_home_route")),
                                              1
                                              /* TEXT */
                                            )
                                          ]),
                                          _: 2
                                          /* DYNAMIC */
                                        }, 1032, ["onClick"])),
                                        r.rental ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                                          key: 2,
                                          variant: "quiet",
                                          onClick: ($event) => rental.value = rental.value === r.id ? null : r.id
                                        }, {
                                          default: vue.withCtx(() => [
                                            vue.createTextVNode(
                                              vue.toDisplayString(t("ui_rental")),
                                              1
                                              /* TEXT */
                                            )
                                          ]),
                                          _: 2
                                          /* DYNAMIC */
                                        }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true),
                                        vue.createVNode(_component_PgButton, {
                                          variant: "quiet danger",
                                          onClick: ($event) => remove(r)
                                        }, {
                                          default: vue.withCtx(() => [
                                            vue.createTextVNode(
                                              vue.toDisplayString(removing.value === r.id ? t("ui_remove_sure") : t("ui_remove")),
                                              1
                                              /* TEXT */
                                            )
                                          ]),
                                          _: 2
                                          /* DYNAMIC */
                                        }, 1032, ["onClick"])
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["title", "sub", "current"]),
                                    rental.value === r.id && r.rental ? (vue.openBlock(), vue.createBlock(_sfc_main$7, {
                                      key: 0,
                                      id: r.id,
                                      info: r.rental,
                                      t
                                    }, null, 8, ["id", "info"])) : vue.createCommentVNode("v-if", true)
                                  ],
                                  64
                                  /* STABLE_FRAGMENT */
                                );
                              }),
                              128
                              /* KEYED_FRAGMENT */
                            ))
                          ])
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true)
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 1 },
                    [
                      vue.createCommentVNode(" ── Settings ────────────────────────────────────────────── "),
                      s.value.soundOn ? (vue.openBlock(), vue.createBlock(_sfc_main$8, {
                        key: 0,
                        id: "ps-home-volume",
                        label: t("ui_home_volume"),
                        shown: s.value.volume + "%",
                        onStep: stepVolume
                      }, null, 8, ["label", "shown"])) : (vue.openBlock(), vue.createElementBlock(
                        "div",
                        _hoisted_11$2,
                        vue.toDisplayString(t("ui_home_sound_off")),
                        1
                        /* TEXT */
                      )),
                      _cache[8] || (_cache[8] = vue.createElementVNode(
                        "div",
                        { class: "pg-rule" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode(
                        "span",
                        _hoisted_12$2,
                        vue.toDisplayString(t("ui_home_counts")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_13$2, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_14$2,
                          vue.toDisplayString(s.value.total),
                          1
                          /* TEXT */
                        ),
                        vue.createTextVNode(
                          " " + vue.toDisplayString(t("ui_home_total")) + " · ",
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_15$2,
                          vue.toDisplayString(s.value.drawn),
                          1
                          /* TEXT */
                        ),
                        vue.createTextVNode(
                          " " + vue.toDisplayString(t("ui_home_drawn")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _cache[9] || (_cache[9] = vue.createElementVNode(
                        "div",
                        { class: "pg-rule" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode(
                        "div",
                        _hoisted_16$2,
                        vue.toDisplayString(t("ui_home_commands")) + " /" + vue.toDisplayString(s.value.command) + " help",
                        1
                        /* TEXT */
                      )
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )),
                  vue.createElementVNode("div", _hoisted_17$2, [
                    vue.createVNode(_component_PgButton, {
                      id: "ps-home-close",
                      onClick: close
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(t("ui_close")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ])
                ])
              ]),
              _: 1
              /* STABLE */
            }, 8, ["title"])) : vue.createCommentVNode("v-if", true)
          ],
          64
          /* STABLE_FRAGMENT */
        );
      };
    }
  };
  const _hoisted_1$1 = { class: "pg-stack" };
  const _hoisted_2$1 = { class: "pg-text" };
  const _hoisted_3$1 = {
    key: 0,
    class: "pg-text ps-hint"
  };
  const _hoisted_4$1 = { class: "pg-box pg-stack" };
  const _hoisted_5$1 = { class: "pg-line" };
  const _hoisted_6$1 = { class: "pg-label pg-grow" };
  const _hoisted_7$1 = { class: "pg-num" };
  const _hoisted_8$1 = {
    key: 0,
    class: "pg-line"
  };
  const _hoisted_9$1 = { class: "pg-label pg-grow" };
  const _hoisted_10$1 = { class: "pg-num" };
  const _hoisted_11$1 = { class: "pg-line" };
  const _hoisted_12$1 = { class: "pg-label pg-grow" };
  const _hoisted_13$1 = { class: "pg-num" };
  const _hoisted_14$1 = {
    key: 1,
    class: "pg-text ps-hint"
  };
  const _hoisted_15$1 = {
    key: 2,
    class: "pg-text ps-hint"
  };
  const _hoisted_16$1 = {
    key: 3,
    class: "pg-text ps-hint"
  };
  const _hoisted_17$1 = { class: "pg-actions ps-wrap" };
  const _sfc_main$1 = {
    __name: "Rent",
    setup(__props) {
      const open = vue.ref(false);
      const text = vue.ref({});
      const busy = vue.ref(false);
      const r = vue.reactive({ id: null, mode: "rent", title: "", size: "m", price: 0, min: 1, max: 30, left: 0, hours: 24, room: null });
      const days = vue.ref(1);
      const t = (key) => text.value[key] || key;
      const money = (n) => t("ui_rent_money").replace("%s", String(n));
      const most = vue.computed(() => Math.max(0, Math.min(r.room === null ? Infinity : r.room, Math.floor(r.max - r.left + 1e-4))));
      const total = vue.computed(() => r.price * days.value);
      const leftWords = vue.computed(() => r.left <= 0 ? t("ui_rent_due") : r.left < 1 ? t("ui_rent_under_day") : Math.floor(r.left * 10) / 10 + " " + t("ui_rent_days"));
      function step(n) {
        days.value = Math.max(Math.min(r.min, most.value), Math.min(most.value, days.value + n));
      }
      function close() {
        if (!open.value) return;
        open.value = false;
        ui.post("rent_close");
      }
      function pay() {
        if (busy.value || most.value < 1) return;
        busy.value = true;
        ui.post("rent_pay", { id: r.id, days: days.value });
        setTimeout(() => {
          busy.value = false;
        }, 2500);
      }
      ui.onMessage({
        rent_open(msg) {
          text.value = msg.text || {};
          Object.assign(r, {
            id: msg.id,
            mode: msg.mode === "more" ? "more" : "rent",
            title: String(msg.title || ""),
            size: msg.size || "m",
            price: Number(msg.price) || 0,
            min: Number(msg.min) || 1,
            max: Number(msg.max) || 30,
            left: Math.max(0, Number(msg.left) || 0),
            hours: Number(msg.hours) || 24,
            room: typeof msg.room === "number" ? msg.room : null
            // a space that is closing: days that may still be added
          });
          days.value = Math.min(r.min, most.value);
          busy.value = false;
          open.value = true;
        },
        rent_close() {
          open.value = false;
        }
      });
      ui.onKey("Escape", () => {
        if (open.value) close();
      });
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        return open.value ? (vue.openBlock(), vue.createBlock(_component_PgWindow, {
          key: 0,
          class: "ps-panel ps-rent",
          title: t(r.mode === "rent" ? "ui_rent_title" : "ui_rent_title_more"),
          width: "380px",
          onClose: close
        }, {
          default: vue.withCtx(() => [
            vue.createElementVNode("div", _hoisted_1$1, [
              vue.createElementVNode(
                "div",
                _hoisted_2$1,
                vue.toDisplayString(r.title) + " · " + vue.toDisplayString(t("ui_size_" + r.size)),
                1
                /* TEXT */
              ),
              r.room === null ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_3$1,
                vue.toDisplayString(t(r.mode === "rent" ? "ui_rent_intro" : "ui_rent_intro_more")),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_4$1, [
                vue.createElementVNode("div", _hoisted_5$1, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_6$1,
                    vue.toDisplayString(t("ui_rent_price")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_7$1,
                    vue.toDisplayString(money(r.price)),
                    1
                    /* TEXT */
                  )
                ]),
                r.mode === "more" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_8$1, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_9$1,
                    vue.toDisplayString(t("ui_rent_left")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_10$1,
                    vue.toDisplayString(leftWords.value),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true),
                vue.createVNode(_sfc_main$8, {
                  id: "ps-rent-days",
                  label: t("ui_rent_days_label"),
                  shown: days.value,
                  onStep: step
                }, null, 8, ["label", "shown"]),
                vue.createElementVNode("div", _hoisted_11$1, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_12$1,
                    vue.toDisplayString(t("ui_rent_total")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_13$1,
                    vue.toDisplayString(money(total.value)),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              r.hours !== 24 ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_14$1,
                vue.toDisplayString(t("ui_rent_day_is")) + " " + vue.toDisplayString(r.hours) + " " + vue.toDisplayString(t("ui_rent_hours")),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              r.room !== null ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_15$1,
                vue.toDisplayString(r.room < 1 ? t("ui_rent_no_more") : t("ui_rent_last_days") + " " + r.room),
                1
                /* TEXT */
              )) : most.value < 1 ? (vue.openBlock(), vue.createElementBlock(
                "div",
                _hoisted_16$1,
                vue.toDisplayString(t("ui_rent_at_most")),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_17$1, [
                vue.createVNode(_component_PgButton, {
                  id: "ps-rent-close",
                  onClick: close
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(t("ui_cancel")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  id: "ps-rent-pay",
                  variant: "primary",
                  disabled: most.value < 1,
                  busy: busy.value,
                  "busy-text": t("ui_pack_working"),
                  onClick: pay
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(t(r.mode === "rent" ? "ui_rent_pay" : "ui_rent_pay_more")),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["disabled", "busy", "busy-text"])
              ])
            ])
          ]),
          _: 1
          /* STABLE */
        }, 8, ["title"])) : vue.createCommentVNode("v-if", true);
      };
    }
  };
  const players = /* @__PURE__ */ new Map();
  const DRIFT = 0.35;
  function stop(key) {
    const p = players.get(key);
    if (!p) return;
    try {
      p.audio.pause();
      p.audio.removeAttribute("src");
      p.audio.load();
    } catch (e) {
    }
    players.delete(key);
  }
  function playList(list) {
    const wanted = /* @__PURE__ */ new Set();
    for (const item of Array.isArray(list) ? list : []) {
      if (!item || !item.url) continue;
      const key = String(item.key);
      wanted.add(key);
      let p = players.get(key);
      if (p && p.url !== item.url) {
        stop(key);
        p = null;
      }
      if (!p) {
        const audio2 = new Audio();
        audio2.preload = "auto";
        audio2.src = item.url;
        p = { audio: audio2, url: item.url, failed: false };
        audio2.addEventListener("error", () => {
          p.failed = true;
        });
        players.set(key, p);
      }
      if (p.failed) continue;
      const audio = p.audio;
      audio.volume = Math.min(1, Math.max(0, Number(item.volume) || 0));
      const at = Math.max(0, Number(item.at) || 0);
      const ready = audio.readyState >= 1;
      if (ready && Math.abs(audio.currentTime - at) > DRIFT) {
        if (isFinite(audio.duration) && at >= audio.duration) {
          audio.pause();
          continue;
        }
        try {
          audio.currentTime = at;
        } catch (e) {
        }
      }
      if (audio.paused) {
        const started = audio.play();
        if (started && started.catch) started.catch(() => {
        });
      }
    }
    for (const key of Array.from(players.keys())) {
      if (!wanted.has(key)) stop(key);
    }
  }
  const _hoisted_1 = { class: "ps-dock" };
  const _hoisted_2 = {
    key: 1,
    class: "ps-aimbar pg-panel"
  };
  const _hoisted_3 = { class: "pg-stack" };
  const _hoisted_4 = { class: "pg-line ps-wrap" };
  const _hoisted_5 = {
    key: 0,
    class: "pg-text ps-hint"
  };
  const _hoisted_6 = { class: "pg-scroll ps-list" };
  const _hoisted_7 = ["title", "onClick"];
  const _hoisted_8 = ["title", "onClick"];
  const _hoisted_9 = ["title", "onClick"];
  const _hoisted_10 = {
    key: 1,
    class: "pg-box pg-stack ps-edit"
  };
  const _hoisted_11 = { class: "pg-field" };
  const _hoisted_12 = { class: "pg-label" };
  const _hoisted_13 = { class: "pg-text ps-hint" };
  const _hoisted_14 = { class: "pg-text ps-hint" };
  const _hoisted_15 = {
    id: "ps-symbols",
    class: "ps-symbols"
  };
  const _hoisted_16 = ["title", "onClick"];
  const _hoisted_17 = { class: "pg-line ps-pair" };
  const _hoisted_18 = { class: "pg-field pg-grow" };
  const _hoisted_19 = { class: "pg-label" };
  const _hoisted_20 = { class: "pg-field pg-grow" };
  const _hoisted_21 = { class: "pg-label" };
  const _hoisted_22 = { class: "pg-line ps-pair" };
  const _hoisted_23 = { class: "pg-field pg-grow" };
  const _hoisted_24 = { class: "pg-label" };
  const _hoisted_25 = { class: "pg-field pg-grow" };
  const _hoisted_26 = { class: "pg-label" };
  const _hoisted_27 = { class: "pg-text ps-hint" };
  const _hoisted_28 = { class: "pg-field" };
  const _hoisted_29 = { class: "pg-label" };
  const _hoisted_30 = { class: "ps-swatches" };
  const _hoisted_31 = ["title", "onMousedown"];
  const _hoisted_32 = { class: "pg-field" };
  const _hoisted_33 = { class: "pg-label" };
  const _hoisted_34 = { class: "ps-swatches" };
  const _hoisted_35 = ["title", "onMousedown"];
  const _hoisted_36 = { class: "pg-line" };
  const _hoisted_37 = { class: "pg-label pg-grow" };
  const _hoisted_38 = { class: "pg-line ps-pair" };
  const _hoisted_39 = { class: "pg-field pg-grow" };
  const _hoisted_40 = { class: "pg-label" };
  const _hoisted_41 = {
    key: 1,
    class: "pg-field"
  };
  const _hoisted_42 = { class: "pg-label" };
  const _hoisted_43 = { class: "pg-line ps-pair" };
  const _hoisted_44 = {
    key: 0,
    class: "pg-field pg-grow"
  };
  const _hoisted_45 = { class: "pg-label" };
  const _hoisted_46 = { class: "pg-field pg-grow" };
  const _hoisted_47 = { class: "pg-label" };
  const _hoisted_48 = {
    key: 0,
    class: "pg-field"
  };
  const _hoisted_49 = { class: "pg-label" };
  const _hoisted_50 = {
    key: 1,
    id: "ps-tints",
    class: "pg-field"
  };
  const _hoisted_51 = { class: "pg-label" };
  const _hoisted_52 = { class: "ps-swatches" };
  const _hoisted_53 = ["title"];
  const _hoisted_54 = ["title", "data-tint", "onMousedown"];
  const _hoisted_55 = ["title"];
  const _hoisted_56 = {
    key: 2,
    class: "pg-field"
  };
  const _hoisted_57 = { class: "pg-label" };
  const _hoisted_58 = { class: "pg-line ps-pair" };
  const _hoisted_59 = { class: "pg-field pg-grow" };
  const _hoisted_60 = { class: "pg-label" };
  const _hoisted_61 = { class: "pg-label" };
  const _hoisted_62 = { class: "pg-text ps-hint" };
  const _hoisted_63 = { class: "pg-text ps-hint" };
  const _hoisted_64 = { class: "pg-text ps-hint" };
  const _hoisted_65 = { class: "pg-line ps-pair" };
  const _hoisted_66 = { class: "pg-field pg-grow" };
  const _hoisted_67 = { class: "pg-label" };
  const _hoisted_68 = {
    key: 0,
    class: "pg-field"
  };
  const _hoisted_69 = { class: "pg-label" };
  const _hoisted_70 = {
    key: 1,
    class: "pg-text ps-hint"
  };
  const _hoisted_71 = { class: "pg-text ps-hint" };
  const _hoisted_72 = { class: "pg-text ps-hint" };
  const _hoisted_73 = { class: "pg-scroll ps-list" };
  const _hoisted_74 = ["title", "onClick"];
  const _hoisted_75 = { class: "pg-box pg-stack ps-edit" };
  const _hoisted_76 = { class: "pg-field" };
  const _hoisted_77 = { class: "pg-label" };
  const _hoisted_78 = { class: "pg-field" };
  const _hoisted_79 = { class: "pg-label" };
  const _hoisted_80 = {
    key: 3,
    class: "pg-box pg-line ps-pair"
  };
  const _hoisted_81 = { class: "pg-field pg-grow" };
  const _hoisted_82 = { class: "pg-label" };
  const _hoisted_83 = { class: "pg-text" };
  const _hoisted_84 = { class: "pg-num" };
  const _hoisted_85 = { class: "pg-actions ps-wrap" };
  const _sfc_main = {
    __name: "App",
    setup(__props) {
      const open = vue.ref(false);
      const isNew = vue.ref(false);
      const tab = vue.ref("slides");
      const sel = vue.ref(-1);
      const picking = vue.ref(null);
      const removeArmed = vue.ref(false);
      const media = vue.ref([]);
      const colours = vue.ref([]);
      const fonts = vue.ref([]);
      const symbols = vue.ref([]);
      const symbolsOpen = vue.ref(false);
      const words = vue.ref(null);
      const lineSize = vue.ref(0);
      const lineFont = vue.ref(null);
      const lineBold = vue.ref(false);
      const lineTrack = vue.ref(0);
      const shows = vue.ref([]);
      const text = vue.ref({});
      const rights = vue.reactive({ shows: false, packs: false });
      const packing = vue.ref(false);
      const limits = vue.reactive({
        maxSlides: 20,
        maxText: 300,
        minSeconds: 2,
        maxSeconds: 600,
        defaultSeconds: 8,
        minRange: 5,
        maxRange: 60,
        allowGlow: true,
        minEvery: 5
      });
      const draft = vue.reactive({
        id: null,
        x: 0,
        y: 0,
        z: 0,
        h: 0,
        tilt: 0,
        size: "m",
        kind: "l",
        lamp: false,
        range: 25,
        slides: [],
        shape: "",
        style: "plain",
        fit: "",
        tint: 0
      });
      const tints = vue.ref(null);
      const allTints = vue.ref(false);
      const props = vue.ref({ faces: {}, styles: [] });
      const rent = vue.reactive({ pay: false, prices: { s: 0, m: 0, l: 0 }, min: 1, max: 30, spaces: false, jobs: [] });
      const lock = vue.ref(false);
      const days = vue.ref(1);
      const space = vue.reactive({ on: false, price: 0, job: "" });
      const rental = vue.ref(null);
      const jobOptions = vue.computed(() => rent.jobs.map((j) => ({ value: j, label: j || t("ui_rent_job_none") })));
      const money = (n) => t("ui_rent_money").replace("%s", String(n));
      const paying = vue.computed(() => rent.pay && isNew.value && !space.on);
      const dayPrice = vue.computed(() => Number(rent.prices[draft.size]) || 0);
      function stepDays(n) {
        days.value = Math.max(rent.min, Math.min(rent.max, days.value + n));
      }
      function stepPrice(n) {
        space.price = Math.max(0, Math.min(1e6, space.price + n));
      }
      const yesNo = vue.computed(() => [{ value: false, label: t("ui_no") }, { value: true, label: t("ui_yes") }]);
      const show = vue.reactive({ media: "", title: "", mode: "daily", times: "18:00", every: 30, announce: 0 });
      const t = (key) => text.value[key] || key;
      const toHex = (c) => "#" + [0, 1, 2].map((i) => Math.max(0, Math.min(255, Math.round(Number(c && c[i]) || 0))).toString(16).padStart(2, "0")).join("");
      function toRgb(hex) {
        const m = /^#?([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{2})$/i.exec(String(hex || ""));
        return m ? [parseInt(m[1], 16), parseInt(m[2], 16), parseInt(m[3], 16)] : null;
      }
      const payload = () => ({
        x: draft.x,
        y: draft.y,
        z: draft.z,
        h: draft.h,
        tilt: draft.tilt || 0,
        size: draft.size,
        kind: draft.kind,
        lamp: draft.lamp,
        range: draft.range,
        slides: draft.slides,
        shape: draft.shape,
        style: draft.style,
        fit: draft.fit,
        tint: draft.tint,
        focus: sel.value >= 0 ? sel.value + 1 : null
      });
      let timer = null;
      function push() {
        clearTimeout(timer);
        timer = setTimeout(() => ui.post("draft", payload()), 60);
      }
      const slide = vue.computed(() => draft.slides[sel.value] || null);
      const full = vue.computed(() => draft.slides.length >= limits.maxSlides);
      const item = (key) => media.value.find((m) => m.key === key) || null;
      function slideTitle(s) {
        if (s.type === "text") {
          const first = String(s.text || "").split(/\r?\n/).map((l) => l.replace(/\*/g, " ").replace(/\s+/g, " ").trim()).filter(Boolean)[0];
          return first || t("ui_slide_text");
        }
        const m = item(s.media);
        return m ? m.title : s.media + " (" + t("ui_missing") + ")";
      }
      function slideSub(s) {
        if (s.type === "text") return t("ui_slide_text") + " · " + s.dur + " s";
        if (s.type === "picture") return t("ui_slide_picture") + " · " + s.dur + " s";
        const m = item(s.media);
        return t("ui_slide_video") + (m && m.seconds ? " · " + m.seconds * (s.loops || 1) + " s" : "") + (m && m.sound ? " · " + t("ui_with_sound") : "");
      }
      function select(i) {
        sel.value = sel.value === i ? -1 : i;
        picking.value = null;
        push();
      }
      function addText() {
        if (full.value) return;
        draft.slides.push({
          type: "text",
          text: "",
          lines: [],
          font: fonts.value.length ? fonts.value[0].id : 1,
          fg: [233, 196, 106],
          bg: [30, 22, 16],
          bgPic: null,
          align: "centre",
          valign: "middle",
          dur: limits.defaultSeconds
        });
        onLine(null);
        sel.value = draft.slides.length - 1;
        picking.value = null;
        push();
      }
      function startPick(kind) {
        picking.value = picking.value === kind ? null : kind;
      }
      function pick(m) {
        if (picking.value === "background") {
          if (slide.value) slide.value.bgPic = m ? m.key : null;
        } else if (m && !full.value) {
          draft.slides.push(m.type === "video" ? { type: "video", media: m.key, loops: 1 } : { type: "picture", media: m.key, dur: limits.defaultSeconds });
          sel.value = draft.slides.length - 1;
        }
        picking.value = null;
        push();
      }
      function move(i, d) {
        const j = i + d;
        if (j < 0 || j >= draft.slides.length) return;
        const [s] = draft.slides.splice(i, 1);
        draft.slides.splice(j, 0, s);
        if (sel.value === i) sel.value = j;
        else if (sel.value === j) sel.value = i;
        push();
      }
      function del(i) {
        draft.slides.splice(i, 1);
        if (sel.value === i) sel.value = -1;
        else if (sel.value > i) sel.value -= 1;
        push();
      }
      function stepSeconds(n) {
        const s = slide.value;
        s.dur = Math.max(limits.minSeconds, Math.min(limits.maxSeconds, Math.round((Number(s.dur) || 0) + n)));
        push();
      }
      function stepLoops(n) {
        const s = slide.value;
        s.loops = Math.max(1, Math.min(20, (Number(s.loops) || 1) + n));
        push();
      }
      function paint(which, hex) {
        const rgb = toRgb(hex);
        if (!rgb || !slide.value) return;
        if (which === "fg" && words.value) {
          if (words.value.paintSelection(hex)) return;
          slide.value.fg = rgb;
          words.value.unpaint();
          return;
        }
        slide.value[which] = rgb;
        push();
      }
      function onWords(v) {
        if (!slide.value) return;
        slide.value.lines = v.lines;
        slide.value.text = v.text;
        push();
      }
      function onLine(v) {
        v = v || {};
        lineSize.value = Number(v.size) || 0;
        lineFont.value = v.font === null || v.font === void 0 ? null : Number(v.font);
        lineBold.value = !!v.bold;
        lineTrack.value = Number(v.track) || 0;
      }
      function lum(c) {
        const f = (v) => {
          v /= 255;
          return v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4);
        };
        return 0.2126 * f(c[0]) + 0.7152 * f(c[1]) + 0.0722 * f(c[2]);
      }
      function contrast(a, b) {
        const x = lum(a), y = lum(b);
        return (Math.max(x, y) + 0.05) / (Math.min(x, y) + 0.05);
      }
      const boxBg = vue.computed(() => {
        const s = slide.value;
        if (!s) return "";
        const isRgb = (c) => Array.isArray(c) && c.length >= 3;
        const used = [isRgb(s.fg) ? s.fg : [255, 255, 255]];
        (s.lines || []).forEach((l) => (l.runs || []).forEach((r) => {
          if (isRgb(r.c)) used.push(r.c);
        }));
        const worst = (bg) => Math.min(...used.map((c) => contrast(c, bg)));
        const own = isRgb(s.bg) ? s.bg : [0, 0, 0];
        if (worst(own) >= 2.5) return toHex(own);
        let best = own, score = worst(own);
        [[30, 22, 16], [216, 205, 184], [120, 112, 104]].forEach((bg) => {
          const w = worst(bg);
          if (w > score) {
            best = bg;
            score = w;
          }
        });
        return toHex(best);
      });
      function setLine(key, value) {
        if (words.value) words.value.setLine(key, value);
      }
      function setLineSize(v) {
        setLine("size", v);
      }
      const weightOptions = vue.computed(() => [{ value: false, label: t("ui_weight_regular") }, { value: true, label: t("ui_weight_bold") }]);
      function setSlideNumber(key, v) {
        slide.value[key] = Number(v) || null;
        push();
      }
      function addSymbol(key) {
        if (words.value) words.value.addSymbol(key);
      }
      const symbolStyle = (y) => ({ aspectRatio: String(y.w), WebkitMaskImage: "url(sym_" + y.key + ".png)", maskImage: "url(sym_" + y.key + ".png)" });
      const fontOptions = vue.computed(() => fonts.value.map((f) => ({ value: f.id, label: f.name })));
      const lineSizeOptions = vue.computed(() => [0, 1, 2, 3, 4, 5, 6, 7, 8].map((v) => ({ value: v, label: t("ui_line_" + v) })));
      function setOn(obj, key, value) {
        obj[key] = value;
        push();
      }
      const fitOptions = vue.computed(() => [{ value: "fill", label: t("ui_fit_fill") }, { value: "whole", label: t("ui_fit_whole") }]);
      const alignOptions = vue.computed(() => [{ value: "centre", label: t("ui_centre") }, { value: "left", label: t("ui_left") }]);
      const valignOptions = vue.computed(() => [
        { value: "top", label: t("ui_top") },
        { value: "middle", label: t("ui_middle") },
        { value: "bottom", label: t("ui_bottom") }
      ]);
      const faceKey = vue.computed(() => draft.shape + draft.size);
      const face = vue.computed(() => (props.value.faces || {})[faceKey.value] || null);
      const hasFace = (shape, size) => !!(props.value.faces || {})[shape + size] || shape === "" && !Object.keys(props.value.faces || {}).length;
      const surround = vue.computed(() => {
        const st = (props.value.styles || []).find((s) => s.key === draft.style);
        return st && st.faces && st.faces[faceKey.value] || null;
      });
      const lampsOf = vue.computed(() => surround.value && Array.isArray(surround.value.lamps) ? surround.value.lamps : []);
      const shapeOptions = vue.computed(() => ["", "p", "q", "b", "n"].filter((s) => ["s", "m", "l"].some((z) => hasFace(s, z))).map((v) => ({ value: v, label: t("ui_shape_" + (v || "w")) })));
      const sizeOptions = vue.computed(() => ["s", "m", "l"].filter((z) => hasFace(draft.shape, z)).map((v) => {
        const f = (props.value.faces || {})[draft.shape + v];
        const span = f && (f.w < 1 && f.h < 1 ? Math.round(f.w * 100) + " x " + Math.round(f.h * 100) + " cm" : Math.round(f.w * 10) / 10 + " x " + Math.round(f.h * 10) / 10 + " m");
        return { value: v, label: t("ui_size_" + v) + (f ? " · " + span : "") };
      }));
      const styleOptions = vue.computed(() => [{ value: "plain", label: t("ui_style_plain") }].concat((props.value.styles || []).filter((s) => s.key !== "plain" && s.faces && s.faces[faceKey.value]).map((s) => ({ value: s.key, label: s.label }))));
      const tintable = vue.computed(() => !!(tints.value && tints.value.styles && tints.value.styles[draft.style]));
      const tintItems = vue.computed(() => (tintable.value ? tints.value.colours : []).filter((c) => allTints.value || !c.more || c.row === draft.tint));
      const kindOptions = vue.computed(() => {
        const kinds = face.value && Array.isArray(face.value.kinds) ? face.value.kinds : ["g", "l"];
        return ["l", "g"].filter((k) => kinds.includes(k) && (k === "l" || limits.allowGlow)).map((v) => ({ value: v, label: t("ui_kind_" + v) }));
      });
      const lightOptions = vue.computed(() => [{ value: "off", label: t("ui_off") }, { value: "on", label: t("ui_light_plain") }].concat(lampsOf.value.map((l) => ({ value: "fit:" + l.key, label: l.label }))));
      const lightValue = vue.computed(() => !draft.lamp ? "off" : draft.fit && lampsOf.value.some((l) => l.key === draft.fit) ? "fit:" + draft.fit : "on");
      function tidyLook() {
        if (!hasFace(draft.shape, draft.size)) draft.size = ["m", "s", "l"].find((z) => hasFace(draft.shape, z)) || "m";
        if (!kindOptions.value.some((k) => k.value === draft.kind)) draft.kind = "l";
        if (!styleOptions.value.some((s) => s.value === draft.style)) draft.style = "plain";
        if (!tintable.value) draft.tint = 0;
        if (!lampsOf.value.some((l) => l.key === draft.fit)) draft.fit = "";
      }
      function setLook(key, value) {
        draft[key] = value;
        tidyLook();
        push();
      }
      function setLight(v) {
        draft.lamp = v !== "off";
        draft.fit = v.indexOf("fit:") === 0 ? v.slice(4) : "";
        push();
      }
      const moved = vue.reactive({ side: 0, depth: 0, up: 0 });
      const aiming = vue.ref(false);
      const round3 = (v) => Math.round(v * 1e3) / 1e3;
      const cm = (v) => Math.round(v * 1e3) / 10;
      function nudge(side, depth, up) {
        const a = draft.h * Math.PI / 180;
        draft.x = round3(draft.x + -Math.cos(a) * side + -Math.sin(a) * depth);
        draft.y = round3(draft.y + -Math.sin(a) * side + Math.cos(a) * depth);
        draft.z = round3(draft.z + up);
        moved.side = round3(moved.side + side);
        moved.depth = round3(moved.depth + depth);
        moved.up = round3(moved.up + up);
        push();
      }
      function slideTo(axis, v) {
        const want = (Number(v) || 0) / 100;
        if (axis === "side") nudge(want - moved.side, 0, 0);
        else if (axis === "depth") nudge(0, -want - moved.depth, 0);
        else nudge(0, 0, want - moved.up);
      }
      function setTurn(v) {
        draft.h = ((Number(v) || 0) % 360 + 360) % 360;
        push();
      }
      function setTilt(v) {
        draft.tilt = Math.max(-90, Math.min(90, Number(v) || 0));
        push();
      }
      function placed(p) {
        if (!p || typeof p.x !== "number") return;
        draft.x = round3(p.x);
        draft.y = round3(p.y);
        draft.z = round3(p.z);
        draft.h = Math.round((Number(p.h) || 0) * 2) / 2;
        draft.tilt = Math.round((Number(p.tilt) || 0) * 2) / 2;
        moved.side = 0;
        moved.depth = 0;
        moved.up = 0;
      }
      function aim() {
        aiming.value = true;
        ui.post("aim");
      }
      function stepRange(n) {
        draft.range = Math.max(limits.minRange, Math.min(limits.maxRange, Math.round(draft.range + n * 5)));
        push();
      }
      async function inFront() {
        placed(await ui.post("infront"));
      }
      const showMedia = vue.computed(() => media.value.map((m) => ({ value: m.key, label: m.title })));
      const modeOptions = vue.computed(() => [{ value: "daily", label: t("ui_show_daily") }, { value: "every", label: t("ui_show_every") }]);
      function showWhen(s) {
        return s.mode === "every" ? t("ui_show_every_n") + " " + s.every + " " + t("ui_minutes") : t("ui_show_daily_at") + " " + (s.times || []).join(", ");
      }
      function openTab(v) {
        tab.value = v;
        picking.value = null;
        if (v === "shows" && draft.id) ui.post("shows_get");
      }
      function addShow() {
        const m = item(show.media) || media.value[0];
        if (!m) return;
        ui.post("show_save", { schedule: {
          title: show.title || m.title,
          mode: show.mode,
          times: String(show.times).split(/[\s,;]+/).filter(Boolean),
          every: show.every,
          announce: show.announce,
          slides: [m.type === "video" ? { type: "video", media: m.key, loops: 1 } : { type: "picture", media: m.key, dur: limits.maxSeconds < 60 ? limits.maxSeconds : 60 }]
        } });
        show.title = "";
      }
      const tabs = vue.computed(() => {
        const list = [{ value: "slides", label: t("ui_tab_slides") }];
        if (!lock.value) list.push({ value: "screen", label: t("ui_tab_screen") });
        if (rights.shows && !lock.value) list.push({ value: "shows", label: t("ui_tab_shows") });
        return list;
      });
      ui.onMessage({
        open(msg) {
          text.value = msg.text || {};
          media.value = Array.isArray(msg.media) ? msg.media : [];
          colours.value = (Array.isArray(msg.colours) ? msg.colours : []).filter((c) => c && toRgb(c.colour));
          fonts.value = (Array.isArray(msg.fonts) ? msg.fonts : []).filter((f) => f && Number.isFinite(Number(f.id))).map((f) => ({ id: Number(f.id), name: String(f.name || f.id) }));
          Object.assign(limits, msg.limits || {});
          rights.shows = !!(msg.rights && msg.rights.shows);
          rights.packs = !!(msg.rights && msg.rights.packs);
          packing.value = false;
          const d = msg.draft || {};
          moved.side = 0;
          moved.depth = 0;
          moved.up = 0;
          aiming.value = false;
          Object.assign(draft, {
            id: d.id || null,
            x: round3(Number(d.x) || 0),
            y: round3(Number(d.y) || 0),
            z: round3(Number(d.z) || 0),
            h: Math.round((Number(d.h) || 0) * 2) / 2,
            tilt: Math.round((Number(d.tilt) || 0) * 2) / 2,
            size: d.size || "m",
            kind: d.kind || "l",
            lamp: !!d.lamp,
            range: Math.round(Number(d.range) || 25),
            shape: d.shape || "",
            style: d.style || "plain",
            fit: d.fit || "",
            tint: Number(d.tint) || 0,
            slides: Array.isArray(d.slides) ? JSON.parse(JSON.stringify(d.slides)) : []
          });
          symbols.value = Array.isArray(msg.symbols) ? msg.symbols.filter((y) => y && y.key && Number(y.w) > 0) : [];
          props.value = msg.props && typeof msg.props === "object" ? msg.props : { faces: {}, styles: [] };
          tints.value = msg.tints && Array.isArray(msg.tints.colours) ? msg.tints : null;
          allTints.value = false;
          isNew.value = !!msg.isNew;
          const rn = msg.rent || {};
          Object.assign(rent, {
            pay: !!rn.pay,
            prices: Object.assign({ s: 0, m: 0, l: 0 }, rn.prices || {}),
            min: Number(rn.min) || 1,
            max: Number(rn.max) || 30,
            spaces: !!rn.spaces,
            jobs: Array.isArray(rn.jobs) ? rn.jobs.map(String) : []
          });
          lock.value = !!msg.lock;
          days.value = rent.min;
          space.on = !!d.space;
          rental.value = d.rental || null;
          space.price = Number(d.price) || 0;
          space.job = rent.jobs.includes(String(d.job || "")) ? String(d.job || "") : rent.jobs[0] || "";
          shows.value = [];
          show.media = (media.value.find((m) => m.type === "video") || media.value[0] || { key: "" }).key;
          sel.value = -1;
          picking.value = null;
          removeArmed.value = false;
          tab.value = "slides";
          open.value = true;
        },
        close() {
          open.value = false;
          aiming.value = false;
        },
        // the pictures and videos changed while the editor is open (a picture was just uploaded)
        media(msg) {
          media.value = Array.isArray(msg.media) ? msg.media : [];
        },
        pack_open() {
          if (open.value) packing.value = true;
        },
        pack_close() {
          packing.value = false;
        },
        // the mouse has set the screen (or put it back): the panel returns with where it now stands
        aimed(msg) {
          aiming.value = false;
          placed(msg);
        },
        shows(msg) {
          shows.value = Array.isArray(msg.list) ? msg.list : [];
        },
        audio(msg) {
          playList(msg.list);
        },
        // whoever runs this space ended its rental, or opened it again, and the server says so
        rental(msg) {
          if (open.value && msg.id === draft.id) rental.value = msg.rental || null;
        }
      });
      async function save() {
        clearTimeout(timer);
        const r = await ui.post("save", Object.assign(
          payload(),
          { days: paying.value ? days.value : null },
          rent.spaces ? { space: space.on, price: space.price, job: space.job } : {}
        ));
        if (r && r.refused) return;
        open.value = false;
      }
      function cancel() {
        clearTimeout(timer);
        open.value = false;
        ui.post("cancel");
      }
      function remove() {
        if (!removeArmed.value) {
          removeArmed.value = true;
          return;
        }
        open.value = false;
        ui.post("remove");
      }
      let cameraHeld = false;
      function onKey(e) {
        if (e.key !== "Escape" || !open.value || packing.value) return;
        if (picking.value) picking.value = null;
        else cancel();
      }
      function onDown(e) {
        if (!open.value || e.target.closest && e.target.closest(".ps-panel")) return;
        if (e.button === 0 || e.button === 2) {
          cameraHeld = true;
          ui.post("camera_hold", { holding: true });
        }
      }
      function onUp() {
        if (cameraHeld) {
          cameraHeld = false;
          ui.post("camera_hold", { holding: false });
        }
      }
      const noMenu = (e) => e.preventDefault();
      vue.onMounted(() => {
        document.addEventListener("keydown", onKey);
        document.addEventListener("mousedown", onDown);
        document.addEventListener("mouseup", onUp);
        document.addEventListener("contextmenu", noMenu);
      });
      vue.onBeforeUnmount(() => {
        document.removeEventListener("keydown", onKey);
        document.removeEventListener("mousedown", onDown);
        document.removeEventListener("mouseup", onUp);
        document.removeEventListener("contextmenu", noMenu);
      });
      return (_ctx, _cache) => {
        const _component_PgTabs = vue.resolveComponent("PgTabs");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgGroup = vue.resolveComponent("PgGroup");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1, [
          vue.createCommentVNode(" choosing a picture, a video or a background: the gallery stands in for the editor "),
          open.value && picking.value && !packing.value ? (vue.openBlock(), vue.createBlock(_sfc_main$3, {
            key: 0,
            items: media.value,
            mode: picking.value,
            t,
            "can-upload": rights.packs && picking.value !== "video",
            onPick: pick,
            onUpload: _cache[0] || (_cache[0] = ($event) => vue.unref(ui.post)("editor_pack")),
            onClose: _cache[1] || (_cache[1] = ($event) => picking.value = null)
          }, null, 8, ["items", "mode", "can-upload"])) : vue.createCommentVNode("v-if", true),
          open.value && aiming.value ? (vue.openBlock(), vue.createElementBlock(
            "div",
            _hoisted_2,
            vue.toDisplayString(t("ui_aim_bar")),
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          open.value ? vue.withDirectives((vue.openBlock(), vue.createBlock(_component_PgWindow, {
            key: 2,
            class: "ps-panel",
            title: isNew.value ? t("ui_title_new") : t("ui_title_edit"),
            width: "430px",
            onClose: cancel
          }, {
            default: vue.withCtx(() => [
              vue.createElementVNode("div", _hoisted_3, [
                vue.createVNode(_component_PgTabs, {
                  "model-value": tab.value,
                  tabs: tabs.value,
                  "onUpdate:modelValue": openTab
                }, null, 8, ["model-value", "tabs"]),
                vue.createCommentVNode(" ── Slides ─────────────────────────────────────────────── "),
                tab.value === "slides" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createElementVNode("div", _hoisted_4, [
                      vue.createVNode(_component_PgButton, {
                        id: "ps-add-text",
                        disabled: full.value,
                        onClick: addText
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(t("ui_add_text")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["disabled"]),
                      vue.createVNode(_component_PgButton, {
                        id: "ps-add-picture",
                        disabled: full.value,
                        onClick: _cache[2] || (_cache[2] = ($event) => startPick("picture"))
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(t("ui_add_picture")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["disabled"]),
                      vue.createVNode(_component_PgButton, {
                        id: "ps-add-video",
                        disabled: full.value,
                        onClick: _cache[3] || (_cache[3] = ($event) => startPick("video"))
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(t("ui_add_video")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["disabled"])
                    ]),
                    lock.value ? (vue.openBlock(), vue.createElementBlock(
                      "div",
                      _hoisted_5,
                      vue.toDisplayString(t("ui_rent_lock_note")),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("div", _hoisted_6, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(draft.slides, (s, i) => {
                          return vue.openBlock(), vue.createBlock(_component_PgRow, {
                            key: i,
                            title: slideTitle(s),
                            sub: slideSub(s),
                            selected: sel.value === i,
                            clickable: "",
                            onClick: ($event) => select(i)
                          }, {
                            actions: vue.withCtx(() => [
                              vue.createElementVNode("button", {
                                type: "button",
                                class: "pg-switch-btn ps-mini",
                                title: t("ui_up"),
                                onClick: vue.withModifiers(($event) => move(i, -1), ["stop"])
                              }, "▲", 8, _hoisted_7),
                              vue.createElementVNode("button", {
                                type: "button",
                                class: "pg-switch-btn ps-mini",
                                title: t("ui_down"),
                                onClick: vue.withModifiers(($event) => move(i, 1), ["stop"])
                              }, "▼", 8, _hoisted_8),
                              vue.createElementVNode("button", {
                                type: "button",
                                class: "pg-switch-btn ps-mini",
                                title: t("ui_delete"),
                                onClick: vue.withModifiers(($event) => del(i), ["stop"])
                              }, "×", 8, _hoisted_9)
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["title", "sub", "selected", "onClick"]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !draft.slides.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(t("ui_no_slides")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      })) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createCommentVNode(" the slide picked from the list "),
                    slide.value && !picking.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_10, [
                      slide.value.type === "text" ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          vue.createElementVNode("div", _hoisted_11, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_12,
                              vue.toDisplayString(t("ui_words")),
                              1
                              /* TEXT */
                            ),
                            (vue.openBlock(), vue.createBlock(_sfc_main$5, {
                              ref_key: "words",
                              ref: words,
                              key: sel.value,
                              lines: slide.value.lines || [],
                              fg: toHex(slide.value.fg),
                              bg: boxBg.value,
                              align: slide.value.align,
                              symbols: symbols.value,
                              onChange: onWords,
                              onLine
                            }, null, 8, ["lines", "fg", "bg", "align", "symbols"])),
                            vue.createElementVNode(
                              "div",
                              _hoisted_13,
                              vue.toDisplayString(t("ui_words_hint")),
                              1
                              /* TEXT */
                            )
                          ]),
                          symbols.value.length ? (vue.openBlock(), vue.createBlock(_component_PgGroup, {
                            key: 0,
                            open: symbolsOpen.value,
                            "onUpdate:open": _cache[5] || (_cache[5] = ($event) => symbolsOpen.value = $event),
                            class: "ps-sec",
                            title: t("ui_symbols")
                          }, {
                            default: vue.withCtx(() => [
                              vue.createElementVNode(
                                "div",
                                _hoisted_14,
                                vue.toDisplayString(t("ui_symbols_hint")),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode("div", _hoisted_15, [
                                (vue.openBlock(true), vue.createElementBlock(
                                  vue.Fragment,
                                  null,
                                  vue.renderList(symbols.value, (y) => {
                                    return vue.openBlock(), vue.createElementBlock("button", {
                                      key: y.key,
                                      type: "button",
                                      class: vue.normalizeClass(["ps-sym-btn", { "is-wide": y.flourish }]),
                                      title: y.label,
                                      onMousedown: _cache[4] || (_cache[4] = vue.withModifiers(() => {
                                      }, ["prevent"])),
                                      onClick: ($event) => addSymbol(y.key)
                                    }, [
                                      vue.createElementVNode(
                                        "span",
                                        {
                                          style: vue.normalizeStyle(symbolStyle(y))
                                        },
                                        null,
                                        4
                                        /* STYLE */
                                      )
                                    ], 42, _hoisted_16);
                                  }),
                                  128
                                  /* KEYED_FRAGMENT */
                                ))
                              ])
                            ]),
                            _: 1
                            /* STABLE */
                          }, 8, ["open", "title"])) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode("div", _hoisted_17, [
                            vue.createElementVNode("div", _hoisted_18, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_19,
                                vue.toDisplayString(t("ui_ln_font")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                id: "ps-font",
                                "model-value": lineFont.value === null ? slide.value.font : lineFont.value,
                                options: fontOptions.value,
                                "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => setLine("font", $event))
                              }, null, 8, ["model-value", "options"])
                            ]),
                            vue.createElementVNode("div", _hoisted_20, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_21,
                                vue.toDisplayString(t("ui_ln_size")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                id: "ps-line-size",
                                "model-value": lineSize.value,
                                options: lineSizeOptions.value,
                                "onUpdate:modelValue": setLineSize
                              }, null, 8, ["model-value", "options"])
                            ])
                          ]),
                          vue.createElementVNode("div", _hoisted_22, [
                            vue.createElementVNode("div", _hoisted_23, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_24,
                                vue.toDisplayString(t("ui_ln_weight")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                id: "ps-line-weight",
                                "model-value": lineBold.value,
                                options: weightOptions.value,
                                "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => setLine("bold", $event))
                              }, null, 8, ["model-value", "options"])
                            ]),
                            vue.createElementVNode("div", _hoisted_25, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_26,
                                vue.toDisplayString(t("ui_updown")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                "model-value": slide.value.valign,
                                options: valignOptions.value,
                                "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => setOn(slide.value, "valign", $event))
                              }, null, 8, ["model-value", "options"])
                            ])
                          ]),
                          vue.createElementVNode(
                            "div",
                            _hoisted_27,
                            vue.toDisplayString(t("ui_line_hint")),
                            1
                            /* TEXT */
                          ),
                          vue.createVNode(_sfc_main$6, {
                            id: "ps-line-track",
                            label: t("ui_ln_track"),
                            min: 0,
                            max: 8,
                            step: 1,
                            "model-value": lineTrack.value,
                            "onUpdate:modelValue": _cache[9] || (_cache[9] = ($event) => setLine("track", $event))
                          }, null, 8, ["label", "model-value"]),
                          vue.createVNode(_sfc_main$6, {
                            id: "ps-gap",
                            label: t("ui_line_gap"),
                            min: -40,
                            max: 200,
                            step: 5,
                            "model-value": Number(slide.value.gap) || 0,
                            "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => setSlideNumber("gap", $event))
                          }, null, 8, ["label", "model-value"]),
                          vue.createVNode(_sfc_main$6, {
                            id: "ps-shift",
                            label: t("ui_words_shift"),
                            min: -45,
                            max: 45,
                            step: 1,
                            "model-value": Number(slide.value.shift) || 0,
                            "onUpdate:modelValue": _cache[11] || (_cache[11] = ($event) => setSlideNumber("shift", $event))
                          }, null, 8, ["label", "model-value"]),
                          vue.createElementVNode("div", _hoisted_28, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_29,
                              vue.toDisplayString(t("ui_word_colour")),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("div", _hoisted_30, [
                              (vue.openBlock(true), vue.createElementBlock(
                                vue.Fragment,
                                null,
                                vue.renderList(colours.value, (c) => {
                                  return vue.openBlock(), vue.createElementBlock("span", {
                                    key: "f" + c.colour,
                                    class: vue.normalizeClass(["ps-swatch", { "is-active": toHex(slide.value.fg) === c.colour.toLowerCase() }]),
                                    title: c.name,
                                    style: vue.normalizeStyle({ background: c.colour }),
                                    onMousedown: vue.withModifiers(($event) => paint("fg", c.colour), ["prevent"])
                                  }, null, 46, _hoisted_31);
                                }),
                                128
                                /* KEYED_FRAGMENT */
                              ))
                            ])
                          ]),
                          vue.createElementVNode("div", _hoisted_32, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_33,
                              vue.toDisplayString(t("ui_back_colour")),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("div", _hoisted_34, [
                              (vue.openBlock(true), vue.createElementBlock(
                                vue.Fragment,
                                null,
                                vue.renderList(colours.value, (c) => {
                                  return vue.openBlock(), vue.createElementBlock("span", {
                                    key: "b" + c.colour,
                                    class: vue.normalizeClass(["ps-swatch", { "is-active": toHex(slide.value.bg) === c.colour.toLowerCase() }]),
                                    title: c.name,
                                    style: vue.normalizeStyle({ background: c.colour }),
                                    onMousedown: vue.withModifiers(($event) => paint("bg", c.colour), ["prevent"])
                                  }, null, 46, _hoisted_35);
                                }),
                                128
                                /* KEYED_FRAGMENT */
                              ))
                            ])
                          ]),
                          vue.createElementVNode("div", _hoisted_36, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_37,
                              vue.toDisplayString(t("ui_back_picture")) + ": " + vue.toDisplayString(slide.value.bgPic ? (item(slide.value.bgPic) || { title: slide.value.bgPic }).title : t("ui_none")),
                              1
                              /* TEXT */
                            ),
                            vue.createVNode(_component_PgButton, {
                              id: "ps-pick-background",
                              onClick: _cache[12] || (_cache[12] = ($event) => startPick("background"))
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(t("ui_pick")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 1
                              /* STABLE */
                            })
                          ]),
                          vue.createElementVNode("div", _hoisted_38, [
                            vue.createElementVNode("div", _hoisted_39, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_40,
                                vue.toDisplayString(t("ui_across")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                "model-value": slide.value.align,
                                options: alignOptions.value,
                                "onUpdate:modelValue": _cache[13] || (_cache[13] = ($event) => setOn(slide.value, "align", $event))
                              }, null, 8, ["model-value", "options"])
                            ])
                          ])
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true),
                      slide.value.type === "picture" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_41, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_42,
                          vue.toDisplayString(t("ui_fit")),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgSwitcher, {
                          id: "ps-fit",
                          "model-value": slide.value.fit === "whole" ? "whole" : "fill",
                          options: fitOptions.value,
                          "onUpdate:modelValue": _cache[14] || (_cache[14] = ($event) => setOn(slide.value, "fit", $event === "whole" ? "whole" : null))
                        }, null, 8, ["model-value", "options"])
                      ])) : vue.createCommentVNode("v-if", true),
                      slide.value.type !== "video" ? (vue.openBlock(), vue.createBlock(_sfc_main$8, {
                        key: 2,
                        label: t("ui_seconds"),
                        shown: slide.value.dur,
                        onStep: stepSeconds
                      }, null, 8, ["label", "shown"])) : (vue.openBlock(), vue.createBlock(_sfc_main$8, {
                        key: 3,
                        label: t("ui_times_played"),
                        shown: slide.value.loops || 1,
                        onStep: stepLoops
                      }, null, 8, ["label", "shown"]))
                    ])) : vue.createCommentVNode("v-if", true)
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : tab.value === "screen" ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 1 },
                  [
                    vue.createCommentVNode(" ── Screen ─────────────────────────────────────────────── "),
                    vue.createElementVNode("div", _hoisted_43, [
                      shapeOptions.value.length > 1 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_44, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_45,
                          vue.toDisplayString(t("ui_shape")),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgSwitcher, {
                          id: "ps-shape",
                          "model-value": draft.shape,
                          options: shapeOptions.value,
                          "onUpdate:modelValue": _cache[15] || (_cache[15] = ($event) => setLook("shape", $event))
                        }, null, 8, ["model-value", "options"])
                      ])) : vue.createCommentVNode("v-if", true),
                      vue.createElementVNode("div", _hoisted_46, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_47,
                          vue.toDisplayString(t("ui_size")),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgSwitcher, {
                          id: "ps-size",
                          "model-value": draft.size,
                          options: sizeOptions.value,
                          "onUpdate:modelValue": _cache[16] || (_cache[16] = ($event) => setLook("size", $event))
                        }, null, 8, ["model-value", "options"])
                      ])
                    ]),
                    styleOptions.value.length > 1 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_48, [
                      vue.createElementVNode(
                        "span",
                        _hoisted_49,
                        vue.toDisplayString(t("ui_style")),
                        1
                        /* TEXT */
                      ),
                      vue.createVNode(_component_PgSwitcher, {
                        id: "ps-style",
                        "model-value": draft.style,
                        options: styleOptions.value,
                        "onUpdate:modelValue": _cache[17] || (_cache[17] = ($event) => setLook("style", $event))
                      }, null, 8, ["model-value", "options"])
                    ])) : vue.createCommentVNode("v-if", true),
                    tintable.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_50, [
                      vue.createElementVNode(
                        "span",
                        _hoisted_51,
                        vue.toDisplayString(t("ui_tint")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_52, [
                        vue.createElementVNode("span", {
                          class: vue.normalizeClass(["ps-swatch is-own", { "is-active": !draft.tint }]),
                          title: t("ui_tint_own"),
                          onMousedown: _cache[18] || (_cache[18] = vue.withModifiers(($event) => setLook("tint", 0), ["prevent"]))
                        }, null, 42, _hoisted_53),
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(tintItems.value, (c) => {
                            return vue.openBlock(), vue.createElementBlock("span", {
                              key: c.row,
                              class: vue.normalizeClass(["ps-swatch", { "is-active": draft.tint === c.row }]),
                              title: c.label,
                              "data-tint": c.row,
                              style: vue.normalizeStyle({ background: c.hex }),
                              onMousedown: vue.withModifiers(($event) => setLook("tint", c.row), ["prevent"])
                            }, null, 46, _hoisted_54);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        )),
                        vue.createElementVNode("span", {
                          class: "ps-swatch is-more",
                          title: t(allTints.value ? "ui_tint_fewer" : "ui_tint_more"),
                          onMousedown: _cache[19] || (_cache[19] = vue.withModifiers(($event) => allTints.value = !allTints.value, ["prevent"]))
                        }, vue.toDisplayString(allTints.value ? "−" : "+"), 41, _hoisted_55)
                      ])
                    ])) : vue.createCommentVNode("v-if", true),
                    kindOptions.value.length > 1 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_56, [
                      vue.createElementVNode(
                        "span",
                        _hoisted_57,
                        vue.toDisplayString(t("ui_kind")),
                        1
                        /* TEXT */
                      ),
                      vue.createVNode(_component_PgSwitcher, {
                        "model-value": draft.kind,
                        options: kindOptions.value,
                        "onUpdate:modelValue": _cache[20] || (_cache[20] = ($event) => setLook("kind", $event))
                      }, null, 8, ["model-value", "options"])
                    ])) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("div", _hoisted_58, [
                      vue.createElementVNode("div", _hoisted_59, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_60,
                          vue.toDisplayString(t("ui_lamp")),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgSwitcher, {
                          id: "ps-light",
                          "model-value": lightValue.value,
                          options: lightOptions.value,
                          "onUpdate:modelValue": setLight
                        }, null, 8, ["model-value", "options"])
                      ]),
                      vue.createVNode(_sfc_main$8, {
                        class: "pg-grow",
                        label: t("ui_range_m"),
                        shown: draft.range,
                        onStep: stepRange
                      }, null, 8, ["label", "shown"])
                    ]),
                    _cache[33] || (_cache[33] = vue.createElementVNode(
                      "div",
                      { class: "pg-rule" },
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createElementVNode(
                      "span",
                      _hoisted_61,
                      vue.toDisplayString(t("ui_position")),
                      1
                      /* TEXT */
                    ),
                    vue.createVNode(_component_PgButton, {
                      id: "ps-aim",
                      variant: "primary",
                      onClick: aim
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(t("ui_aim")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }),
                    vue.createElementVNode(
                      "div",
                      _hoisted_62,
                      vue.toDisplayString(t("ui_aim_hint")),
                      1
                      /* TEXT */
                    ),
                    vue.createVNode(_sfc_main$6, {
                      id: "ps-move-side",
                      label: t("ui_move_side"),
                      min: -100,
                      max: 100,
                      step: 0.1,
                      "model-value": cm(moved.side),
                      "onUpdate:modelValue": _cache[21] || (_cache[21] = ($event) => slideTo("side", $event))
                    }, null, 8, ["label", "model-value"]),
                    vue.createVNode(_sfc_main$6, {
                      id: "ps-move-depth",
                      label: t("ui_move_depth"),
                      min: -100,
                      max: 100,
                      step: 0.1,
                      "model-value": cm(-moved.depth),
                      "onUpdate:modelValue": _cache[22] || (_cache[22] = ($event) => slideTo("depth", $event))
                    }, null, 8, ["label", "model-value"]),
                    vue.createVNode(_sfc_main$6, {
                      id: "ps-move-up",
                      label: t("ui_move_height"),
                      min: -100,
                      max: 100,
                      step: 0.1,
                      "model-value": cm(moved.up),
                      "onUpdate:modelValue": _cache[23] || (_cache[23] = ($event) => slideTo("up", $event))
                    }, null, 8, ["label", "model-value"]),
                    vue.createVNode(_sfc_main$6, {
                      id: "ps-turn",
                      label: t("ui_turn"),
                      min: 0,
                      max: 359.5,
                      step: 0.5,
                      "model-value": draft.h,
                      "onUpdate:modelValue": setTurn
                    }, null, 8, ["label", "model-value"]),
                    vue.createVNode(_sfc_main$6, {
                      id: "ps-tilt",
                      label: t("ui_tilt"),
                      min: -90,
                      max: 90,
                      step: 0.5,
                      "model-value": draft.tilt || 0,
                      "onUpdate:modelValue": setTilt
                    }, null, 8, ["label", "model-value"]),
                    vue.createElementVNode(
                      "div",
                      _hoisted_63,
                      vue.toDisplayString(t("ui_move_hint")),
                      1
                      /* TEXT */
                    ),
                    vue.createVNode(_component_PgButton, {
                      id: "ps-infront",
                      onClick: inFront
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(t("ui_infront")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }),
                    vue.createElementVNode(
                      "div",
                      _hoisted_64,
                      vue.toDisplayString(t("ui_hint_camera")),
                      1
                      /* TEXT */
                    ),
                    vue.createCommentVNode(" staff: make this screen a space players rent where it stands "),
                    rent.spaces ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 3 },
                      [
                        _cache[32] || (_cache[32] = vue.createElementVNode(
                          "div",
                          { class: "pg-rule" },
                          null,
                          -1
                          /* HOISTED */
                        )),
                        vue.createElementVNode("div", _hoisted_65, [
                          vue.createElementVNode("div", _hoisted_66, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_67,
                              vue.toDisplayString(t("ui_rent_is_space")),
                              1
                              /* TEXT */
                            ),
                            vue.createVNode(_component_PgSwitcher, {
                              id: "ps-space",
                              modelValue: space.on,
                              "onUpdate:modelValue": _cache[24] || (_cache[24] = ($event) => space.on = $event),
                              options: yesNo.value
                            }, null, 8, ["modelValue", "options"])
                          ]),
                          space.on ? (vue.openBlock(), vue.createBlock(_sfc_main$8, {
                            key: 0,
                            id: "ps-space-price",
                            class: "pg-grow",
                            label: t("ui_rent_space_price"),
                            shown: space.price > 0 ? money(space.price) : t("ui_rent_by_size"),
                            onStep: stepPrice
                          }, null, 8, ["label", "shown"])) : vue.createCommentVNode("v-if", true)
                        ]),
                        space.on && jobOptions.value.length > 1 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_68, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_69,
                            vue.toDisplayString(t("ui_rent_job")),
                            1
                            /* TEXT */
                          ),
                          vue.createVNode(_component_PgSwitcher, {
                            id: "ps-space-job",
                            modelValue: space.job,
                            "onUpdate:modelValue": _cache[25] || (_cache[25] = ($event) => space.job = $event),
                            options: jobOptions.value
                          }, null, 8, ["modelValue", "options"])
                        ])) : space.on && space.job ? (vue.openBlock(), vue.createElementBlock(
                          "div",
                          _hoisted_70,
                          vue.toDisplayString(t("ui_rent_job")) + ": " + vue.toDisplayString(space.job),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true),
                        vue.createElementVNode(
                          "div",
                          _hoisted_71,
                          vue.toDisplayString(t(space.on ? "ui_rent_space_hint" : "ui_rent_space_off_note")),
                          1
                          /* TEXT */
                        ),
                        space.on && rental.value ? (vue.openBlock(), vue.createBlock(_sfc_main$7, {
                          key: 2,
                          id: draft.id,
                          info: rental.value,
                          t
                        }, null, 8, ["id", "info"])) : vue.createCommentVNode("v-if", true)
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 2 },
                  [
                    vue.createCommentVNode(" ── Shows ──────────────────────────────────────────────── "),
                    vue.createElementVNode(
                      "div",
                      _hoisted_72,
                      vue.toDisplayString(t("ui_shows_intro")),
                      1
                      /* TEXT */
                    ),
                    !draft.id ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(t("ui_shows_new_first")),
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
                        vue.createElementVNode("div", _hoisted_73, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(shows.value, (s) => {
                              return vue.openBlock(), vue.createBlock(_component_PgRow, {
                                key: s.id,
                                title: s.title,
                                sub: showWhen(s)
                              }, {
                                actions: vue.withCtx(() => [
                                  vue.createElementVNode("button", {
                                    type: "button",
                                    class: "pg-switch-btn ps-mini",
                                    title: t("ui_delete"),
                                    onClick: vue.withModifiers(($event) => vue.unref(ui.post)("show_remove", { id: s.id }), ["stop"])
                                  }, "×", 8, _hoisted_74)
                                ]),
                                _: 2
                                /* DYNAMIC */
                              }, 1032, ["title", "sub"]);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          )),
                          !shows.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(t("ui_no_shows")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          })) : vue.createCommentVNode("v-if", true)
                        ]),
                        vue.createElementVNode("div", _hoisted_75, [
                          !showMedia.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(t("ui_no_media")),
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
                              vue.createElementVNode("div", _hoisted_76, [
                                vue.createElementVNode(
                                  "span",
                                  _hoisted_77,
                                  vue.toDisplayString(t("ui_show_what")),
                                  1
                                  /* TEXT */
                                ),
                                vue.createVNode(_component_PgSwitcher, {
                                  modelValue: show.media,
                                  "onUpdate:modelValue": _cache[26] || (_cache[26] = ($event) => show.media = $event),
                                  options: showMedia.value
                                }, null, 8, ["modelValue", "options"])
                              ]),
                              vue.createVNode(_component_PgInput, {
                                modelValue: show.title,
                                "onUpdate:modelValue": _cache[27] || (_cache[27] = ($event) => show.title = $event),
                                label: t("ui_show_title")
                              }, null, 8, ["modelValue", "label"]),
                              vue.createElementVNode("div", _hoisted_78, [
                                vue.createElementVNode(
                                  "span",
                                  _hoisted_79,
                                  vue.toDisplayString(t("ui_show_when")),
                                  1
                                  /* TEXT */
                                ),
                                vue.createVNode(_component_PgSwitcher, {
                                  modelValue: show.mode,
                                  "onUpdate:modelValue": _cache[28] || (_cache[28] = ($event) => show.mode = $event),
                                  options: modeOptions.value
                                }, null, 8, ["modelValue", "options"])
                              ]),
                              show.mode === "daily" ? (vue.openBlock(), vue.createBlock(_component_PgInput, {
                                key: 0,
                                modelValue: show.times,
                                "onUpdate:modelValue": _cache[29] || (_cache[29] = ($event) => show.times = $event),
                                label: t("ui_show_times"),
                                placeholder: "18:00, 21:30"
                              }, null, 8, ["modelValue", "label"])) : (vue.openBlock(), vue.createBlock(_sfc_main$8, {
                                key: 1,
                                label: t("ui_show_minutes"),
                                shown: show.every,
                                onStep: _cache[30] || (_cache[30] = ($event) => show.every = Math.max(limits.minEvery, Math.min(1440, show.every + $event * 5)))
                              }, null, 8, ["label", "shown"])),
                              vue.createVNode(_sfc_main$8, {
                                label: t("ui_show_notice"),
                                shown: show.announce,
                                onStep: _cache[31] || (_cache[31] = ($event) => show.announce = Math.max(0, Math.min(30, show.announce + $event)))
                              }, null, 8, ["label", "shown"]),
                              vue.createVNode(_component_PgButton, {
                                id: "ps-show-add",
                                variant: "primary",
                                onClick: addShow
                              }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(t("ui_show_add")),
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
                          ))
                        ])
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    ))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )),
                vue.createCommentVNode(" rent on a new screen: how many days are paid for when it is placed "),
                paying.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_80, [
                  vue.createVNode(_sfc_main$8, {
                    id: "ps-days",
                    class: "pg-grow",
                    label: t("ui_rent_days_label"),
                    shown: days.value,
                    onStep: stepDays
                  }, null, 8, ["label", "shown"]),
                  vue.createElementVNode("div", _hoisted_81, [
                    vue.createElementVNode(
                      "span",
                      _hoisted_82,
                      vue.toDisplayString(money(dayPrice.value)) + " " + vue.toDisplayString(t("ui_rent_a_day")),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("span", _hoisted_83, [
                      vue.createTextVNode(
                        vue.toDisplayString(t("ui_rent_total")) + ": ",
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "span",
                        _hoisted_84,
                        vue.toDisplayString(money(dayPrice.value * days.value)),
                        1
                        /* TEXT */
                      )
                    ])
                  ])
                ])) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("div", _hoisted_85, [
                  !isNew.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 0,
                    id: "ps-remove",
                    variant: "danger",
                    onClick: remove
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(removeArmed.value ? t("ui_remove_sure") : t(lock.value ? "ui_rent_give_up" : "ui_remove")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true),
                  vue.createVNode(_component_PgButton, {
                    id: "ps-cancel",
                    onClick: cancel
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(t("ui_cancel")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  }),
                  vue.createVNode(_component_PgButton, {
                    id: "ps-save",
                    variant: "primary",
                    onClick: save
                  }, {
                    default: vue.withCtx(() => [
                      vue.createTextVNode(
                        vue.toDisplayString(isNew.value ? t("ui_place") : t("ui_save")),
                        1
                        /* TEXT */
                      )
                    ]),
                    _: 1
                    /* STABLE */
                  })
                ])
              ])
            ]),
            _: 1
            /* STABLE */
          }, 8, ["title"])), [
            [vue.vShow, !picking.value && !aiming.value && !packing.value]
          ]) : vue.createCommentVNode("v-if", true),
          vue.createCommentVNode(" /screen pack: a window of its own (PackMaker.vue), never open with the editor "),
          vue.createCommentVNode(" renting a space, or paying for more days (Rent.vue) "),
          vue.createVNode(_sfc_main$1),
          vue.createVNode(_sfc_main$4),
          vue.createCommentVNode(" /screen: the screens panel (Home.vue), never open with the editor or the pack maker "),
          vue.createVNode(_sfc_main$2)
        ]);
      };
    }
  };
  ui.mount(_sfc_main);
})(PoggyUI, Vue);
