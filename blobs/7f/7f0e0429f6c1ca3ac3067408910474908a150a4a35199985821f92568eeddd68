/* Built by tools/ui-vue from redm/poggy_crafting/ui-src. Edit the source there, not this file. */
(function(ui, vue) {
  "use strict";
  const DEFAULTS = {
    // ---- the same words as translations.lua
    still_title: "The Still",
    still_cellar: "The Cellar",
    still_cellar_hint: "Your own store at this still. Orders take their ingredients from here, and what you make lands here.",
    still_bags: "Your Bags",
    still_bags_hint: "What you carry that this still can use",
    still_recipe_book: "Recipe Book",
    still_orders: "Orders",
    still_room_of: "%s of %s",
    still_empty_cellar: "The cellar is empty",
    still_empty_bags: "You carry nothing this still can use",
    still_no_recipes: "This still has no recipes",
    still_makes: "Makes",
    still_run_time: "Runs %s",
    still_how_many: "How many batches?",
    still_stranger: "Not your trade",
    still_stranger_note: "This is not your trade. You may still run it, but the fire is harder to hold.",
    still_order_running: "On the still",
    still_order_queued: "Waiting its turn",
    still_order_full: "Ready, waiting for room in the cellar",
    still_ready_in: "Ready in %s",
    still_purity: "Purity",
    still_extra: "+%s extra",
    still_extra_most: "Up to +%s for a clean run",
    still_extra_next: "Next extra at %s purity",
    still_parts_help: "Every run gives the first runnings, then the heart of the run, then the last runnings. Keep only the heart: swing the spout to the jug when the drip runs clear and gold, and back to the pail when it turns slow and oily.",
    still_progress: "The run",
    still_drip: "The drip",
    still_drip_none: "Nothing running",
    still_drip_thin: "Thin and quick, bluish, with a sharp sting",
    still_drip_clear: "Clear and steady, with a warm gold glint",
    still_drip_oily: "Slow, cloudy and oily",
    still_fire: "The fire",
    still_fire_cold: "Too cold",
    still_fire_good: "Good",
    still_fire_over: "Scorching",
    still_fire_wait: "Waiting for the first stoke",
    still_fire_help: "Keep the fire in the green band and the run goes faster. Too hot and it scorches the spirit.",
    still_gust: "A gust of wind!",
    still_speed: "%s× as fast",
    still_spout: "The spout",
    still_spout_jug: "The jug (keep)",
    still_spout_pail: "The slop pail (throw away)",
    still_key_stoke: "E / Space: stoke the fire",
    still_key_spout: "Q / Tab: swing the spout",
    still_key_close: "Esc / Backspace: close",
    still_make: "Make",
    still_make_x: "Make ×%s",
    still_cancel: "Cancel",
    still_stock: "Stock the cellar",
    still_take: "Take",
    still_put: "Put",
    still_close: "Close",
    still_time_s: "%ss",
    still_time_ms: "%sm %ss",
    still_time_hm: "%sh %sm",
    still_too_many: "The still already has %s orders",
    // ---- words the page needs that translations.lua does not carry yet (STRINGS.md)
    still_of: "of %s",
    still_one: "One",
    still_half: "Half",
    still_all: "All",
    still_count: "%s / %s",
    still_choose: "Choose a recipe",
    still_not_enough: "Not enough in the cellar",
    still_short: "%s short",
    still_locked: "Not for you",
    still_next: "Next",
    still_free: "Free place",
    still_done: "Done",
    still_kept: "Purity %s%%",
    still_extra_none: "No extra yet",
    still_make_hint: "Pick how many, then make it",
    still_t_idle: "The still is cold",
    still_d_idle: "Choose a recipe on the right and make it. It runs by itself; tend it and it runs faster and purer.",
    still_t_alone: "It is running by itself",
    still_d_alone: "Come back when it is ready. It carries on while you are away.",
    still_wait_d: "Stoke it (E) to keep it in the green before it cools.",
    still_cold: "The fire is low",
    still_cold_d: "Press E to stoke it up into the green.",
    still_good: "The fire is just right",
    still_good_d: "Running %s times as fast. Keep it in the green.",
    still_over: "Scorching!",
    still_over_d: "Let the fire die back. A scorched run loses purity.",
    still_gust_d: "The wind knocked the fire. Stoke it back into the green.",
    still_tip_take: "Click to take some. Shift and click takes all.",
    still_tip_put: "Click to put some in. Shift and click puts in all.",
    still_tip_cellar: "%s in the cellar",
    still_tip_bags: "%s in your bags",
    still_tip_used: "Used in: %s",
    still_tip_stock: "Moves everything the still uses from your bags into the cellar.",
    still_tip_cancel: "Cancels it. The ingredients go back to the cellar.",
    still_tip_queued: "Starts when the one before it is done.",
    still_tip_purity: "How much of this order was run well: the fire in the green and the spout right. The purer it is, the more extra you get.",
    still_tip_any: "Any of these will do: %s",
    still_tip_tool: "Not used up"
  };
  const SOFT = 0.7;
  let volume = 0.6 * SOFT;
  let nextDrip = 0;
  let ctx = null, noise = null, master = null, unlocked = false;
  const clamp = (v) => Math.max(0, Math.min(1, Number(v) || 0));
  function audio() {
    if (!unlocked || volume <= 0) return null;
    const AC = window.AudioContext || window.webkitAudioContext;
    if (!AC) return null;
    if (!ctx) {
      try {
        ctx = new AC();
      } catch (e) {
        return null;
      }
      master = ctx.createGain();
      master.gain.value = volume;
      master.connect(ctx.destination);
      noise = ctx.createBuffer(1, ctx.sampleRate * 2, ctx.sampleRate);
      const d = noise.getChannelData(0);
      for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
    }
    if (ctx.state === "suspended") ctx.resume();
    return ctx;
  }
  function burst({ at = 0, dur = 0.05, type = "bandpass", freq = 2e3, f1 = 0, q = 1, gain = 0.2, attack = 2e-3 }) {
    const c = audio();
    if (!c) return;
    const t = c.currentTime + at;
    const src = c.createBufferSource();
    src.buffer = noise;
    src.loop = true;
    const f = c.createBiquadFilter();
    f.type = type;
    f.Q.value = q;
    f.frequency.setValueAtTime(freq, t);
    if (f1) f.frequency.exponentialRampToValueAtTime(f1, t + dur);
    const g = c.createGain();
    g.gain.setValueAtTime(1e-4, t);
    g.gain.exponentialRampToValueAtTime(Math.max(2e-4, gain), t + attack);
    g.gain.exponentialRampToValueAtTime(1e-4, t + dur);
    src.connect(f);
    f.connect(g);
    g.connect(master);
    src.start(t, Math.random() * 1.5);
    src.stop(t + dur + 0.05);
  }
  function tone({ at = 0, freq = 800, f1 = 0, dur = 0.12, gain = 0.15, type = "sine" }) {
    const c = audio();
    if (!c) return;
    const t = c.currentTime + at;
    const o = c.createOscillator();
    o.type = type;
    o.frequency.setValueAtTime(freq, t);
    if (f1) o.frequency.exponentialRampToValueAtTime(f1, t + dur);
    const g = c.createGain();
    g.gain.setValueAtTime(1e-4, t);
    g.gain.exponentialRampToValueAtTime(Math.max(2e-4, gain), t + 4e-3);
    g.gain.exponentialRampToValueAtTime(1e-4, t + dur);
    o.connect(g);
    g.connect(master);
    o.start(t);
    o.stop(t + dur + 0.03);
  }
  let home = "";
  const kept = {};
  const gone = /* @__PURE__ */ new Set();
  function setHome(res) {
    const next = typeof res === "string" ? res : "";
    if (next === home) return;
    home = next;
    for (const k of Object.keys(kept)) delete kept[k];
    gone.clear();
    if (loops.fire) {
      loops.fire.pause();
      loops.fire = null;
    }
    if (loops.scorch) {
      loops.scorch.pause();
      loops.scorch = null;
    }
  }
  const url = (name) => home ? `https://cfx-nui-${home}/ui/${name}.mp3` : `${name}.mp3`;
  function recording(name) {
    if (kept[name]) return kept[name];
    const a = new Audio();
    a.preload = "auto";
    a.addEventListener("error", () => {
      gone.add(name);
    });
    a.src = url(name);
    kept[name] = a;
    return a;
  }
  const has = (name) => unlocked && volume > 0 && !gone.has(name);
  function shot(name, gain = 1, rate = 1) {
    if (!has(name)) return false;
    const base = recording(name);
    const a = base.readyState >= 2 && !base.paused ? base.cloneNode() : base;
    a.loop = false;
    a.volume = clamp(volume * gain);
    a.playbackRate = rate;
    try {
      a.currentTime = 0;
    } catch (e) {
    }
    const p = a.play();
    if (p && p.catch) p.catch(() => {
    });
    return true;
  }
  const loops = { fire: null, scorch: null };
  function loopFor(name) {
    if (!has(name)) return null;
    if (!loops[name]) {
      const a = new Audio();
      a.preload = "auto";
      a.loop = true;
      a.volume = 0;
      a.addEventListener("error", () => {
        gone.add(name);
        loops[name] = null;
      });
      a.src = url(name);
      loops[name] = a;
    }
    return loops[name];
  }
  function fade(a, to, done) {
    if (!a) return;
    const step = () => {
      const d = to - a.volume;
      a.volume = clamp(Math.abs(d) < 0.02 ? to : a.volume + d * 0.25);
      if (Math.abs(to - a.volume) < 0.02 && done) done();
    };
    step();
  }
  let fireOn = false, fireHeat = 0, fireOver = false, fireT = 0;
  let bed = null, bedGain = null, hissGain = null;
  function bedStart() {
    const c = audio();
    if (!c || bed) return;
    bed = c.createBufferSource();
    bed.buffer = noise;
    bed.loop = true;
    const lp = c.createBiquadFilter();
    lp.type = "lowpass";
    lp.frequency.value = 320;
    bedGain = c.createGain();
    bedGain.gain.value = 1e-4;
    bed.connect(lp);
    lp.connect(bedGain);
    bedGain.connect(master);
    const hp = c.createBiquadFilter();
    hp.type = "highpass";
    hp.frequency.value = 4200;
    hissGain = c.createGain();
    hissGain.gain.value = 1e-4;
    bed.connect(hp);
    hp.connect(hissGain);
    hissGain.connect(master);
    bed.start();
  }
  function stopBed() {
    if (bed) {
      try {
        bed.stop();
      } catch (e) {
      }
      bed = null;
      bedGain = null;
      hissGain = null;
    }
  }
  function fireTick() {
    if (has("still_fire")) {
      stopBed();
      const f = loopFor("still_fire");
      if (f) {
        if (fireOn && f.paused) {
          const p = f.play();
          if (p && p.catch) p.catch(() => {
          });
        }
        fade(f, fireOn ? volume * (0.18 + fireHeat * 0.62) : 0, () => {
          if (!fireOn) f.pause();
        });
        f.playbackRate = 0.92 + fireHeat * 0.26;
      }
      const s = loopFor("still_scorch");
      if (s) {
        const want = fireOn && fireOver ? volume * 0.45 : 0;
        if (want > 0 && s.paused) {
          const p = s.play();
          if (p && p.catch) p.catch(() => {
          });
        }
        fade(s, want, () => {
          if (want <= 0) s.pause();
        });
      }
      if (!fireOn && (!f || f.paused)) {
        clearInterval(fireT);
        fireT = 0;
      }
      return;
    }
    const c = audio();
    if (!c) return;
    if (!bed) bedStart();
    if (!bed) return;
    const t = c.currentTime;
    bedGain.gain.setTargetAtTime(fireOn ? 0.05 + fireHeat * 0.22 : 1e-4, t, 0.25);
    hissGain.gain.setTargetAtTime(fireOn && fireOver ? 0.06 : 1e-4, t, fireOver ? 0.12 : 0.3);
    if (!fireOn) return;
    const rate = 1.5 + fireHeat * 9 + (fireOver ? 7 : 0);
    const n = Math.random() < rate * 0.1 % 1 ? Math.ceil(rate * 0.1) : Math.floor(rate * 0.1);
    for (let i = 0; i < n; i++) {
      const big = Math.random() < 0.18;
      burst({ at: Math.random() * 0.1, dur: big ? 0.045 : 0.012 + Math.random() * 0.02, freq: big ? 900 + Math.random() * 900 : 2200 + Math.random() * 3200, q: big ? 1.2 : 2.5, gain: (big ? 0.22 : 0.12) * (0.5 + fireHeat * 0.6) });
    }
  }
  function fire(on, heat, over) {
    fireOn = !!on;
    fireHeat = clamp(heat);
    fireOver = !!over;
    if (!fireT && (fireOn || bed || loops.fire)) fireT = setInterval(fireTick, 100);
    if (!fireOn && bed) setTimeout(() => {
      if (!fireOn) stopFire();
    }, 1600);
  }
  function stopFire() {
    clearInterval(fireT);
    fireT = 0;
    stopBed();
    for (const k of ["fire", "scorch"]) {
      const a = loops[k];
      if (a) {
        a.pause();
        a.volume = 0;
      }
    }
  }
  const sound = {
    /** A drop landing: in the jug (stoneware, a hollow plink) or the pail (wood and slops, duller). */
    drip(kind, inJug) {
      const now = performance.now();
      if (now < nextDrip || Math.random() < 0.45) return;
      nextDrip = now + 450 + Math.random() * 900;
      const rate = (kind === "thin" ? 1.35 : kind === "oily" ? 0.7 : 0.92) * (0.88 + Math.random() * 0.24);
      const gain = (kind === "thin" ? 0.3 : kind === "oily" ? 0.38 : 0.45) * (inJug ? 1 : 0.62) * (0.6 + Math.random() * 0.5);
      if (shot("still_drip", gain, rate)) return;
      const base = kind === "thin" ? 1500 : kind === "oily" ? 520 : 940;
      const f = base * (inJug ? 1 : 0.7) * (0.93 + Math.random() * 0.14);
      tone({ freq: f * 1.6, f1: f, dur: kind === "oily" ? 0.16 : 0.09, gain: kind === "thin" ? 0.03 : 0.045 });
      if (kind === "oily") burst({ dur: 0.06, type: "lowpass", freq: 600, gain: 0.03 });
    },
    /** The spout swings over: a thud of the pipe in its collar and a short ring of copper. */
    clunk() {
      if (shot("still_spout", 0.85)) return;
      burst({ dur: 0.09, type: "lowpass", freq: 380, gain: 0.35, attack: 3e-3 });
      tone({ freq: 160, f1: 90, dur: 0.14, gain: 0.22 });
      tone({ at: 5e-3, freq: 1240, dur: 0.25, gain: 0.05, type: "triangle" });
      tone({ at: 5e-3, freq: 1867, dur: 0.18, gain: 0.03 });
    },
    /** A stoke: a log shifting, a whoosh of air. No recording: this one is made here. */
    stoke() {
      burst({ dur: 0.22, type: "bandpass", freq: 400, f1: 1300, q: 0.8, gain: 0.12, attack: 0.02 });
      burst({ at: 0.02, dur: 0.03, freq: 2800, q: 2, gain: 0.12 });
    },
    /** The moment the pot tips over into scorching: a hiss that rises. The sustained hiss is the
     *  still_scorch loop, held by the fire above. */
    scorch() {
      burst({ dur: 0.7, type: "highpass", freq: 2500, f1: 6e3, q: 0.7, gain: 0.12, attack: 0.08 });
    },
    /** A gust in the firebox. */
    gust() {
      burst({ dur: 0.6, type: "bandpass", freq: 300, f1: 900, q: 0.6, gain: 0.16, attack: 0.15 });
    },
    /** Something set down (an order in, a jug filled). */
    knock() {
      if (shot("still_move", 0.7)) return;
      burst({ dur: 0.07, type: "lowpass", freq: 700, gain: 0.25 });
      tone({ freq: 420, f1: 300, dur: 0.1, gain: 0.08 });
    },
    /** A run finished and stoppered. */
    done() {
      if (shot("still_done", 0.8)) return;
      burst({ dur: 0.05, type: "lowpass", freq: 500, gain: 0.3 });
      tone({ freq: 300, f1: 520, dur: 0.09, gain: 0.12 });
    },
    /** A click on nothing that can be worked. */
    nope() {
      tone({ freq: 220, f1: 180, dur: 0.08, gain: 0.06, type: "triangle" });
    }
  };
  function unlock() {
    if (!unlocked) {
      unlocked = true;
      audio();
    }
  }
  function setSound(v) {
    if (v && typeof v === "object") v = v.Enabled === false || v.enabled === false ? 0 : v.Volume ?? v.volume ?? 0.6;
    volume = (v === true || v == null ? 0.6 : v === false ? 0 : clamp(v)) * SOFT;
    if (master) master.gain.value = volume;
    if (volume <= 0) silence();
  }
  function silence() {
    fireOn = false;
    stopFire();
  }
  const _hoisted_1$4 = { class: "sx-panel cl" };
  const _hoisted_2$4 = {
    class: "sx-h",
    "data-tip": "cellarh|"
  };
  const _hoisted_3$4 = { class: "pg-num" };
  const _hoisted_4$4 = { class: "cl-case" };
  const _hoisted_5$4 = { class: "cl-grid" };
  const _hoisted_6$4 = ["data-item", "data-tip", "onClick"];
  const _hoisted_7$4 = { class: "sl-g" };
  const _hoisted_8$4 = ["src"];
  const _hoisted_9$4 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_10$4 = { class: "sl-n pg-num" };
  const _hoisted_11$4 = {
    key: 0,
    class: "cl-empty"
  };
  const _hoisted_12$4 = { class: "cl-bags" };
  const _hoisted_13$4 = {
    class: "sx-h is-bags",
    "data-tip": "bagsh|"
  };
  const _hoisted_14$3 = { class: "cl-grid is-bags" };
  const _hoisted_15$3 = ["data-item", "data-tip", "onClick"];
  const _hoisted_16$3 = { class: "sl-g" };
  const _hoisted_17$3 = ["src"];
  const _hoisted_18$3 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_19$3 = { class: "sl-n pg-num" };
  const _hoisted_20$3 = {
    key: 0,
    class: "cl-empty"
  };
  const _sfc_main$4 = {
    __name: "Cellar",
    setup(__props) {
      const A = vue.inject("still");
      const { t } = A;
      const byName = (a, b) => String(a.label).localeCompare(String(b.label));
      const cellar = vue.computed(() => (A.view.value && A.view.value.cellar || []).slice().sort((a, b) => (A.recipes.value.some((r) => r.item === b.item) ? 1 : 0) - (A.recipes.value.some((r) => r.item === a.item) ? 1 : 0) || byName(a, b)));
      const bags = vue.computed(() => (A.view.value && A.view.value.bags || []).slice().sort((a, b) => (A.usedBy.value[b.item] ? 1 : 0) - (A.usedBy.value[a.item] ? 1 : 0) || byName(a, b)));
      const canStock = vue.computed(() => bags.value.some((e) => A.usedBy.value[e.item]));
      const slots = vue.computed(() => {
        const s = A.view.value && A.view.value.slots || {};
        return s.max ? t("room_of", s.used || 0, s.max) : "";
      });
      const open = (side, e) => A.ui.slip && A.ui.slip.side === side && A.ui.slip.entry.item === e.item;
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("section", _hoisted_1$4, [
          vue.createElementVNode("div", _hoisted_2$4, [
            vue.createElementVNode(
              "h2",
              null,
              vue.toDisplayString(vue.unref(t)("cellar")),
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "span",
              _hoisted_3$4,
              vue.toDisplayString(slots.value),
              1
              /* TEXT */
            )
          ]),
          vue.createElementVNode("div", _hoisted_4$4, [
            vue.createElementVNode("div", _hoisted_5$4, [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(cellar.value, (e) => {
                  return vue.openBlock(), vue.createElementBlock("button", {
                    key: e.item,
                    class: vue.normalizeClass(["sl", { "is-need": vue.unref(A).needed.value[e.item], "is-in": vue.unref(A).landed[e.item], "is-open": open("cellar", e) }]),
                    "data-side": "cellar",
                    "data-item": e.item,
                    "data-tip": "cellar|" + e.item,
                    onClick: ($event) => vue.unref(A).pick("cellar", e, $event)
                  }, [
                    vue.createElementVNode("span", _hoisted_7$4, [
                      vue.unref(A).ico(e.item) ? (vue.openBlock(), vue.createElementBlock("img", {
                        key: 0,
                        src: vue.unref(A).ico(e.item),
                        alt: ""
                      }, null, 8, _hoisted_8$4)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_9$4))
                    ]),
                    vue.createElementVNode(
                      "b",
                      _hoisted_10$4,
                      vue.toDisplayString(e.qty),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      {
                        class: vue.normalizeClass(["sl-t", { "is-long": /\S{11}/.test(e.label) }])
                      },
                      [
                        vue.createElementVNode(
                          "span",
                          null,
                          vue.toDisplayString(e.label),
                          1
                          /* TEXT */
                        )
                      ],
                      2
                      /* CLASS */
                    )
                  ], 10, _hoisted_6$4);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              !cellar.value.length ? (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_11$4,
                vue.toDisplayString(vue.unref(t)("empty_cellar")),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true)
            ])
          ]),
          vue.createElementVNode("div", _hoisted_12$4, [
            vue.createElementVNode("div", _hoisted_13$4, [
              vue.createElementVNode(
                "h2",
                null,
                vue.toDisplayString(vue.unref(t)("bags")),
                1
                /* TEXT */
              ),
              canStock.value ? (vue.openBlock(), vue.createElementBlock("button", {
                key: 0,
                class: "sx-btn",
                "data-tip": "stock|",
                onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(A).stock())
              }, [
                _cache[1] || (_cache[1] = vue.createElementVNode(
                  "svg",
                  { viewBox: "0 0 20 20" },
                  [
                    vue.createElementVNode("path", { d: "M4 13L10 6L16 13Z" })
                  ],
                  -1
                  /* HOISTED */
                )),
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(t)("stock")),
                  1
                  /* TEXT */
                )
              ])) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createElementVNode("div", _hoisted_14$3, [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(bags.value, (e) => {
                  return vue.openBlock(), vue.createElementBlock("button", {
                    key: e.item,
                    class: vue.normalizeClass(["sl", { "is-need": vue.unref(A).needed.value[e.item], "is-use": vue.unref(A).usedBy.value[e.item], "is-in": vue.unref(A).landed[e.item], "is-open": open("bags", e) }]),
                    "data-side": "bags",
                    "data-item": e.item,
                    "data-tip": "bags|" + e.item,
                    onClick: ($event) => vue.unref(A).pick("bags", e, $event)
                  }, [
                    vue.createElementVNode("span", _hoisted_16$3, [
                      vue.unref(A).ico(e.item) ? (vue.openBlock(), vue.createElementBlock("img", {
                        key: 0,
                        src: vue.unref(A).ico(e.item),
                        alt: ""
                      }, null, 8, _hoisted_17$3)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_18$3))
                    ]),
                    vue.createElementVNode(
                      "b",
                      _hoisted_19$3,
                      vue.toDisplayString(e.qty),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "span",
                      {
                        class: vue.normalizeClass(["sl-t", { "is-long": /\S{11}/.test(e.label) }])
                      },
                      [
                        vue.createElementVNode(
                          "span",
                          null,
                          vue.toDisplayString(e.label),
                          1
                          /* TEXT */
                        )
                      ],
                      2
                      /* CLASS */
                    )
                  ], 10, _hoisted_15$3);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              !bags.value.length ? (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_20$3,
                vue.toDisplayString(vue.unref(t)("empty_bags")),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true)
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$3 = { class: "sx-panel bk" };
  const _hoisted_2$3 = { class: "sx-h" };
  const _hoisted_3$3 = ["data-recipe", "onClick", "onKeydown"];
  const _hoisted_4$3 = ["data-tip"];
  const _hoisted_5$3 = ["src"];
  const _hoisted_6$3 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_7$3 = {
    key: 2,
    class: "pg-num"
  };
  const _hoisted_8$3 = { class: "rc-b" };
  const _hoisted_9$3 = { class: "rc-n" };
  const _hoisted_10$3 = { class: "rc-s pg-num" };
  const _hoisted_11$3 = {
    key: 0,
    class: "rc-lock"
  };
  const _hoisted_12$3 = {
    key: 1,
    class: "rc-str"
  };
  const _hoisted_13$3 = {
    key: 2,
    class: "rc-u"
  };
  const _hoisted_14$2 = {
    key: 3,
    class: "rc-chips"
  };
  const _hoisted_15$2 = ["data-tip"];
  const _hoisted_16$2 = { class: "sx-ico" };
  const _hoisted_17$2 = ["src"];
  const _hoisted_18$2 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_19$2 = { class: "pg-num" };
  const _hoisted_20$2 = {
    key: 0,
    class: "rc-need"
  };
  const _hoisted_21$1 = ["data-tip"];
  const _hoisted_22$1 = { class: "sx-ico" };
  const _hoisted_23$1 = ["src"];
  const _hoisted_24$1 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_25$1 = { class: "rc-in" };
  const _hoisted_26$1 = { key: 0 };
  const _hoisted_27$1 = {
    key: 1,
    class: "is-tool"
  };
  const _hoisted_28$1 = {
    key: 2,
    class: "is-tool"
  };
  const _hoisted_29$1 = { class: "rc-have pg-num" };
  const _hoisted_30 = {
    key: 0,
    class: "bk-none"
  };
  const _hoisted_31 = {
    key: 0,
    class: "bk-pic sx-ico"
  };
  const _hoisted_32 = ["src"];
  const _hoisted_33 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_34 = { class: "bk-b" };
  const _hoisted_35 = { class: "bk-n" };
  const _hoisted_36 = {
    key: 0,
    class: "bk-m pg-num"
  };
  const _hoisted_37 = { class: "bk-foot" };
  const _hoisted_38 = ["aria-label"];
  const _hoisted_39 = ["disabled", "aria-label"];
  const _hoisted_40 = { class: "pg-num" };
  const _hoisted_41 = ["disabled", "aria-label"];
  const _hoisted_42 = ["disabled"];
  const _sfc_main$3 = {
    __name: "Book",
    setup(__props) {
      const A = vue.inject("still");
      const { t, ui: ui2 } = A;
      const can = (r2) => r2.allowed && A.mosts.value[r2.id] > 0;
      const list = vue.computed(() => A.recipes.value.map((r2, i) => ({ r: r2, i })).sort((a, b) => (b.r.allowed ? 1 : 0) - (a.r.allowed ? 1 : 0) || (can(b.r) ? 1 : 0) - (can(a.r) ? 1 : 0) || a.i - b.i).map((x) => x.r));
      const box = vue.ref(null);
      function choose(r2) {
        if (ui2.sel === r2.id) return;
        ui2.sel = r2.id;
        vue.nextTick(() => {
          const el = box.value && box.value.querySelector(".is-sel");
          if (el) el.scrollIntoView({ block: "nearest" });
        });
      }
      function parts(r2) {
        const n = ui2.sel === r2.id ? A.times.value : 1;
        return (r2.ingredients || []).map((i, k) => {
          const need = A.needOf(i, n), have = A.haveOf(i);
          return { ...i, k, need, have, short: have < need };
        });
      }
      const r = A.sel;
      const top = vue.computed(() => r.value ? Math.max(1, A.mosts.value[r.value.id] || 0) : 1);
      const pressed = vue.ref(0);
      function make() {
        if (A.go.value.ok) {
          pressed.value++;
          A.order();
        }
      }
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("section", _hoisted_1$3, [
          vue.createElementVNode("div", _hoisted_2$3, [
            vue.createElementVNode(
              "h2",
              null,
              vue.toDisplayString(vue.unref(t)("recipe_book")),
              1
              /* TEXT */
            )
          ]),
          vue.createElementVNode(
            "div",
            {
              ref_key: "box",
              ref: box,
              class: "bk-list"
            },
            [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(list.value, (x) => {
                  return vue.openBlock(), vue.createElementBlock("div", {
                    key: x.id,
                    class: vue.normalizeClass(["rc", { "is-sel": vue.unref(ui2).sel === x.id, "is-locked": !x.allowed, "is-poor": x.allowed && !can(x) }]),
                    tabindex: "0",
                    "data-recipe": x.id,
                    onClick: ($event) => choose(x),
                    onKeydown: vue.withKeys(($event) => choose(x), ["enter"])
                  }, [
                    vue.createElementVNode("span", {
                      class: "rc-pic sx-ico",
                      "data-tip": "rec|" + x.id
                    }, [
                      vue.unref(A).ico(x.item) ? (vue.openBlock(), vue.createElementBlock("img", {
                        key: 0,
                        src: vue.unref(A).ico(x.item),
                        alt: ""
                      }, null, 8, _hoisted_5$3)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_6$3)),
                      x.qty > 1 ? (vue.openBlock(), vue.createElementBlock(
                        "b",
                        _hoisted_7$3,
                        "×" + vue.toDisplayString(x.qty),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true)
                    ], 8, _hoisted_4$3),
                    vue.createElementVNode("div", _hoisted_8$3, [
                      vue.createElementVNode("div", _hoisted_9$3, [
                        vue.createElementVNode(
                          "h4",
                          null,
                          vue.toDisplayString(x.label),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_10$3,
                          vue.toDisplayString(vue.unref(A).time(x.seconds)),
                          1
                          /* TEXT */
                        )
                      ]),
                      !x.allowed ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_11$3, [
                        _cache[3] || (_cache[3] = vue.createElementVNode(
                          "svg",
                          { viewBox: "0 0 24 24" },
                          [
                            vue.createElementVNode("path", {
                              class: "l-a",
                              d: "M7 11V8A5 5 0 0 1 17 8V11"
                            }),
                            vue.createElementVNode("rect", {
                              class: "l-b",
                              x: "5",
                              y: "11",
                              width: "14",
                              height: "10",
                              rx: "1.500"
                            })
                          ],
                          -1
                          /* HOISTED */
                        )),
                        vue.createTextVNode(
                          vue.toDisplayString(x.why || vue.unref(t)("locked")),
                          1
                          /* TEXT */
                        )
                      ])) : x.stranger ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_12$3, [
                        _cache[4] || (_cache[4] = vue.createElementVNode(
                          "svg",
                          { viewBox: "0 0 24 24" },
                          [
                            vue.createElementVNode("path", { d: "M12 3L22 20H2Z" }),
                            vue.createElementVNode("path", {
                              class: "s-b",
                              d: "M12 9V14M12 16.500V17"
                            })
                          ],
                          -1
                          /* HOISTED */
                        )),
                        vue.createTextVNode(
                          vue.toDisplayString(vue.unref(t)("stranger_note")),
                          1
                          /* TEXT */
                        )
                      ])) : x.desc && vue.unref(ui2).sel === x.id ? (vue.openBlock(), vue.createElementBlock(
                        "p",
                        _hoisted_13$3,
                        vue.toDisplayString(x.desc),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true),
                      vue.unref(ui2).sel !== x.id ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_14$2, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(parts(x), (i) => {
                            return vue.openBlock(), vue.createElementBlock("span", {
                              key: i.k,
                              class: vue.normalizeClass(["rc-chip", { "is-short": i.short }]),
                              "data-tip": "ing|" + x.id + "|" + i.k
                            }, [
                              vue.createElementVNode("span", _hoisted_16$2, [
                                vue.unref(A).ico(i.item) ? (vue.openBlock(), vue.createElementBlock("img", {
                                  key: 0,
                                  src: vue.unref(A).ico(i.item),
                                  alt: ""
                                }, null, 8, _hoisted_17$2)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_18$2))
                              ]),
                              vue.createElementVNode(
                                "b",
                                _hoisted_19$2,
                                vue.toDisplayString(i.need),
                                1
                                /* TEXT */
                              )
                            ], 10, _hoisted_15$2);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        ))
                      ])) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.unref(ui2).sel === x.id ? (vue.openBlock(), vue.createElementBlock("ul", _hoisted_20$2, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(parts(x), (i) => {
                          return vue.openBlock(), vue.createElementBlock("li", {
                            key: i.k,
                            class: vue.normalizeClass({ "is-short": i.short }),
                            "data-tip": "ing|" + x.id + "|" + i.k
                          }, [
                            vue.createElementVNode("span", _hoisted_22$1, [
                              vue.unref(A).ico(i.item) ? (vue.openBlock(), vue.createElementBlock("img", {
                                key: 0,
                                src: vue.unref(A).ico(i.item),
                                alt: ""
                              }, null, 8, _hoisted_23$1)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_24$1))
                            ]),
                            vue.createElementVNode("span", _hoisted_25$1, [
                              vue.createElementVNode(
                                "b",
                                null,
                                vue.toDisplayString(i.label),
                                1
                                /* TEXT */
                              ),
                              i.short ? (vue.openBlock(), vue.createElementBlock(
                                "em",
                                _hoisted_26$1,
                                vue.toDisplayString(vue.unref(t)("short", i.need - i.have)),
                                1
                                /* TEXT */
                              )) : i.tool ? (vue.openBlock(), vue.createElementBlock(
                                "em",
                                _hoisted_27$1,
                                vue.toDisplayString(vue.unref(t)("tip_tool")),
                                1
                                /* TEXT */
                              )) : i.alts && i.alts.length ? (vue.openBlock(), vue.createElementBlock(
                                "em",
                                _hoisted_28$1,
                                vue.toDisplayString(vue.unref(t)("tip_any", [i, ...i.alts].map((a) => a.label).join(", "))),
                                1
                                /* TEXT */
                              )) : vue.createCommentVNode("v-if", true)
                            ]),
                            vue.createElementVNode("span", _hoisted_29$1, [
                              vue.createElementVNode(
                                "b",
                                null,
                                vue.toDisplayString(i.have),
                                1
                                /* TEXT */
                              ),
                              vue.createTextVNode(
                                " / " + vue.toDisplayString(i.need),
                                1
                                /* TEXT */
                              )
                            ])
                          ], 10, _hoisted_21$1);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ])) : vue.createCommentVNode("v-if", true)
                  ], 42, _hoisted_3$3);
                }),
                128
                /* KEYED_FRAGMENT */
              )),
              !list.value.length ? (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_30,
                vue.toDisplayString(vue.unref(t)("no_recipes")),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true)
            ],
            512
            /* NEED_PATCH */
          ),
          vue.createElementVNode(
            "div",
            {
              class: vue.normalizeClass(["bk-go", { "is-off": !vue.unref(A).go.value.ok }])
            },
            [
              vue.unref(r) ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_31, [
                vue.unref(A).ico(vue.unref(r).item) ? (vue.openBlock(), vue.createElementBlock("img", {
                  key: 0,
                  src: vue.unref(A).ico(vue.unref(r).item),
                  alt: ""
                }, null, 8, _hoisted_32)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_33))
              ])) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_34, [
                vue.createElementVNode(
                  "b",
                  _hoisted_35,
                  vue.toDisplayString(vue.unref(r) ? vue.unref(r).label : vue.unref(t)("choose")),
                  1
                  /* TEXT */
                ),
                vue.unref(r) ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_36, [
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("makes")) + " " + vue.toDisplayString(vue.unref(r).qty * vue.unref(A).times.value),
                    1
                    /* TEXT */
                  ),
                  _cache[5] || (_cache[5] = vue.createElementVNode(
                    "i",
                    null,
                    null,
                    -1
                    /* HOISTED */
                  )),
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(t)("run_time", vue.unref(A).time(vue.unref(r).seconds * vue.unref(A).times.value))),
                    1
                    /* TEXT */
                  )
                ])) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode(
                  "span",
                  {
                    class: vue.normalizeClass(["bk-why", { "is-bad": vue.unref(A).go.value.bad, "is-warn": vue.unref(A).go.value.warn }])
                  },
                  vue.toDisplayString(vue.unref(A).go.value.why),
                  3
                  /* TEXT, CLASS */
                )
              ]),
              vue.createElementVNode("div", _hoisted_37, [
                vue.createElementVNode("div", {
                  class: vue.normalizeClass(["sx-step", { "is-off": !vue.unref(r) }]),
                  "aria-label": vue.unref(t)("how_many"),
                  "data-tip": "times|",
                  onWheel: _cache[2] || (_cache[2] = vue.withModifiers(($event) => vue.unref(A).setTimes(vue.unref(A).times.value + ($event.deltaY < 0 ? 1 : -1)), ["prevent"]))
                }, [
                  vue.createElementVNode("button", {
                    disabled: !vue.unref(r) || vue.unref(A).times.value <= 1,
                    "aria-label": vue.unref(t)("how_many"),
                    onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(A).setTimes(vue.unref(A).times.value - ($event.shiftKey ? 5 : 1)))
                  }, _cache[6] || (_cache[6] = [
                    vue.createElementVNode(
                      "svg",
                      { viewBox: "0 0 20 20" },
                      [
                        vue.createElementVNode("path", { d: "M13 4L6 10L13 16Z" })
                      ],
                      -1
                      /* HOISTED */
                    )
                  ]), 8, _hoisted_39),
                  vue.createElementVNode(
                    "span",
                    _hoisted_40,
                    vue.toDisplayString(vue.unref(A).times.value),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("button", {
                    disabled: !vue.unref(r) || vue.unref(A).times.value >= top.value,
                    "aria-label": vue.unref(t)("how_many"),
                    onClick: _cache[1] || (_cache[1] = ($event) => vue.unref(A).setTimes(vue.unref(A).times.value + ($event.shiftKey ? 5 : 1)))
                  }, _cache[7] || (_cache[7] = [
                    vue.createElementVNode(
                      "svg",
                      { viewBox: "0 0 20 20" },
                      [
                        vue.createElementVNode("path", { d: "M7 4L14 10L7 16Z" })
                      ],
                      -1
                      /* HOISTED */
                    )
                  ]), 8, _hoisted_41)
                ], 42, _hoisted_38),
                (vue.openBlock(), vue.createElementBlock("button", {
                  key: pressed.value,
                  class: vue.normalizeClass(["bk-make", { "is-go": pressed.value }]),
                  disabled: !vue.unref(A).go.value.ok,
                  onClick: make
                }, [
                  _cache[8] || (_cache[8] = vue.createElementVNode(
                    "svg",
                    {
                      viewBox: "0 0 40 40",
                      "aria-hidden": "true"
                    },
                    [
                      vue.createElementVNode("path", { d: "M20 5C28 15 32 20 32 27A12 11 0 0 1 8 27C8 20 13 15 20 5Z" })
                    ],
                    -1
                    /* HOISTED */
                  )),
                  vue.createTextVNode(
                    vue.toDisplayString(vue.unref(A).times.value > 1 ? vue.unref(t)("make_x", vue.unref(A).times.value) : vue.unref(t)("make")),
                    1
                    /* TEXT */
                  )
                ], 10, _hoisted_42))
              ])
            ],
            2
            /* CLASS */
          )
        ]);
      };
    }
  };
  const W = 860, H = 660;
  const TAU = Math.PI * 2;
  const rnd = (a, b) => a + Math.random() * (b - a);
  const cl = (v, a = 0, b = 1) => Math.max(a, Math.min(b, v));
  const lerp = (a, b, k) => a + (b - a) * k;
  const mix = (a, b, k) => a.map((v, i) => lerp(v, b[i], k));
  const rgba = (v, a = 1) => `rgba(${v[0] | 0},${v[1] | 0},${v[2] | 0},${cl(a).toFixed(3)})`;
  const POT = { x: 352, base: 402, belly: 322, shoulder: 252, neck: 226, wB: 118, wBelly: 128, wS: 72, wN: 34 };
  const CAP = { x: 352, y: 226, top: 168, w: 56 };
  const BOX = { x: 232, y: 392, w: 240, h: 222, mx: 298, my: 470, mw: 108, mh: 120 };
  const TUB = { x: 518, y: 292, w: 136, h: 236 };
  const SPOUT = { x: 742, y: 446, len: 66 };
  const JUG = { x: 694, y: 548, w: 90, h: 88, mouth: 542 };
  const PAIL = { x: 792, y: 562, w: 96, h: 76 };
  const DIAL = { x: 282, y: 322, r: 27 };
  const FLOOR = 548;
  const aimAt = (x) => Math.asin(cl((SPOUT.x - x) / SPOUT.len, -1, 1));
  const AIM = { jug: aimAt(JUG.x), pail: aimAt(PAIL.x - 4) };
  const tipAt = (a) => ({ x: SPOUT.x - Math.sin(a) * SPOUT.len, y: SPOUT.y + Math.cos(a) * SPOUT.len });
  function readColours() {
    const cs = getComputedStyle(document.documentElement);
    const triple = (s) => String(s).split(",").map((x) => parseFloat(x)).slice(0, 3);
    const tok = (n) => {
      const v = triple(cs.getPropertyValue(n));
      return v.length === 3 && !v.some(isNaN) ? v : [128, 128, 128];
    };
    const mat = (n, fb) => {
      const spec = cs.getPropertyValue(n);
      if (!spec || spec.indexOf("|") < 0) return fb;
      const [a, b, k] = spec.split("|").map((x) => x.trim());
      const A = triple(a), B = triple(b);
      if (A.length < 3 || A.some(isNaN)) return fb;
      return B.length < 3 || B.some(isNaN) ? A : mix(A, B, parseFloat(k) || 0);
    };
    const c = {
      hi: tok("--mt-hi-rgb"),
      sh: tok("--pg-shade-rgb"),
      acc: tok("--pg-accent-rgb"),
      ahi: tok("--pg-accent-hi-rgb"),
      warn: tok("--pg-warning-rgb"),
      bad: tok("--pg-danger-rgb"),
      info: tok("--pg-info-rgb"),
      good: tok("--pg-success-rgb"),
      h2: tok("--heat-2-rgb"),
      h3: tok("--heat-3-rgb"),
      h4: tok("--heat-4-rgb")
    };
    c.copper = mat("--sx-copper", mix(c.acc, c.bad, 0.35));
    c.stone = mat("--sx-stone", mix(c.sh, c.hi, 0.3));
    c.wood = mat("--sx-wood", mix(c.acc, c.sh, 0.55));
    c.wall = mat("--sx-wall", mix(c.acc, c.sh, 0.78));
    c.iron = mat("--sx-iron", mix(c.sh, c.hi, 0.22));
    c.crock = mat("--sx-crock", mix(c.hi, c.acc, 0.3));
    c.water = mat("--sx-water", mix(c.info, c.sh, 0.45));
    c.thin = mat("--sx-thin", mix(c.info, c.hi, 0.35));
    c.clear = mat("--sx-clear", mix(c.hi, c.warn, 0.2));
    c.oily = mat("--sx-oily", mix(c.hi, c.sh, 0.4));
    c.slops = mat("--sx-slops", mix(c.acc, c.sh, 0.5));
    return c;
  }
  function createEngine(canvas, hooks = {}) {
    const g = canvas.getContext("2d");
    let C = null, bg = null, scale = 1, raf = 0, last = 0, t = 0, dead = false, quietAt = 0;
    const s = { running: false, heat: 0, state: "cold", drip: "none", temp: 0, progress: 0, speed: 1, spout: "pail" };
    const c = { heat: 0, over: 0, flame: 0, temp: 0, sw: 1, swV: 0, flare: 0, sway: 0, swayV: 0, glow: 0, pail: 0.1, jug: 0 };
    let hang = null, dripAt = 0, drops = [], rings = [], puffs = [], sparks = [];
    function potPath(x, k = 1) {
      const P = POT;
      x.beginPath();
      x.moveTo(P.x - P.wN * k, P.neck);
      x.bezierCurveTo(P.x - P.wN * k, P.neck + 14, P.x - P.wS * k, P.shoulder - 8, P.x - P.wS * k - 24, P.shoulder + 10);
      x.bezierCurveTo(P.x - P.wBelly * k - 6, P.belly - 40, P.x - P.wBelly * k - 6, P.belly + 30, P.x - P.wB * k, P.base - 22);
      x.quadraticCurveTo(P.x - P.wB * k + 6, P.base, P.x - P.wB * k + 30, P.base + 2);
      x.lineTo(P.x + P.wB * k - 30, P.base + 2);
      x.quadraticCurveTo(P.x + P.wB * k - 6, P.base, P.x + P.wB * k, P.base - 22);
      x.bezierCurveTo(P.x + P.wBelly * k + 6, P.belly + 30, P.x + P.wBelly * k + 6, P.belly - 40, P.x + P.wS * k + 24, P.shoulder + 10);
      x.bezierCurveTo(P.x + P.wS * k, P.shoulder - 8, P.x + P.wN * k, P.neck + 14, P.x + P.wN * k, P.neck);
      x.closePath();
    }
    function metal(x, x0, x1, base, lift = 0.5) {
      const gr = x.createLinearGradient(x0, 0, x1, 0);
      gr.addColorStop(0, rgba(mix(base, C.sh, 0.55)));
      gr.addColorStop(0.22, rgba(mix(base, C.hi, 0.22 * lift)));
      gr.addColorStop(0.32, rgba(mix(base, C.hi, 0.5 * lift)));
      gr.addColorStop(0.46, rgba(base));
      gr.addColorStop(0.85, rgba(mix(base, C.sh, 0.45)));
      gr.addColorStop(1, rgba(mix(base, C.sh, 0.7)));
      return gr;
    }
    function pipe(x, pts, w, base) {
      x.save();
      x.lineCap = "round";
      x.lineJoin = "round";
      const trace = () => {
        x.beginPath();
        x.moveTo(pts[0], pts[1]);
        if (pts.length === 8) x.bezierCurveTo(pts[2], pts[3], pts[4], pts[5], pts[6], pts[7]);
        else x.lineTo(pts[2], pts[3]);
      };
      trace();
      x.strokeStyle = rgba(mix(base, C.sh, 0.6));
      x.lineWidth = w + 3;
      x.stroke();
      trace();
      x.strokeStyle = rgba(base);
      x.lineWidth = w;
      x.stroke();
      x.translate(0, -w * 0.22);
      trace();
      x.strokeStyle = rgba(mix(base, C.hi, 0.45), 0.8);
      x.lineWidth = Math.max(1.5, w * 0.22);
      x.stroke();
      x.restore();
    }
    function stoneBlock(x, bx, by, bw, bh, k) {
      const col = mix(C.stone, k > 0 ? C.hi : C.sh, Math.abs(k));
      x.fillStyle = rgba(col);
      x.beginPath();
      x.roundRect(bx + 1.5, by + 1.5, bw - 3, bh - 3, 5);
      x.fill();
      x.fillStyle = rgba(C.hi, 0.1);
      x.fillRect(bx + 4, by + 3, bw - 8, 3);
      x.fillStyle = rgba(C.sh, 0.25);
      x.fillRect(bx + 4, by + bh - 6, bw - 8, 3);
    }
    function paintStatic() {
      const k = document.createElement("canvas");
      k.width = Math.round(W * scale);
      k.height = Math.round(H * scale);
      const x = k.getContext("2d");
      x.setTransform(scale, 0, 0, scale, 0, 0);
      x.fillStyle = rgba(C.wall);
      x.fillRect(0, 0, W, FLOOR);
      for (let i = 0; i < 16; i++) {
        const bx = i * 56 + i % 3 * 3;
        x.fillStyle = rgba(i % 2 ? C.sh : C.hi, i % 2 ? 0.1 : 0.035);
        x.fillRect(bx, 0, 56, FLOOR);
        x.fillStyle = rgba(C.sh, 0.55);
        x.fillRect(bx, 0, 3, FLOOR);
        x.strokeStyle = rgba(C.sh, 0.16);
        x.lineWidth = 1.2;
        for (let j = 0; j < 3; j++) {
          x.beginPath();
          x.moveTo(bx + 12 + j * 14, 0);
          x.bezierCurveTo(bx + 18 + j * 12, 200, bx + 6 + j * 15, 340, bx + 14 + j * 13, FLOOR);
          x.stroke();
        }
      }
      x.fillStyle = rgba(C.sh, 0.4);
      x.fillRect(0, 140, W, 10);
      x.fillStyle = rgba(C.hi, 0.06);
      x.fillRect(0, 140, W, 2);
      const fl = x.createLinearGradient(0, FLOOR, 0, H);
      fl.addColorStop(0, rgba(mix(C.wood, C.sh, 0.5)));
      fl.addColorStop(1, rgba(mix(C.wood, C.sh, 0.8)));
      x.fillStyle = fl;
      x.fillRect(0, FLOOR, W, H - FLOOR);
      x.fillStyle = rgba(C.sh, 0.5);
      x.fillRect(0, FLOOR, W, 4);
      for (let i = 0; i < 5; i++) {
        x.fillStyle = rgba(C.sh, 0.28);
        x.fillRect(0, FLOOR + 22 + i * 24, W, 2);
      }
      const B = BOX;
      x.fillStyle = rgba(C.sh, 0.45);
      x.beginPath();
      x.ellipse(B.x + B.w / 2, B.y + B.h, B.w * 0.58, 16, 0, 0, TAU);
      x.fill();
      x.fillStyle = rgba(mix(C.stone, C.sh, 0.6));
      x.fillRect(B.x, B.y, B.w, B.h);
      const rows = 6, rh = B.h / rows;
      for (let r = 0; r < rows; r++) {
        let bx = B.x - (r % 2 ? 26 : 0);
        let n = 0;
        while (bx < B.x + B.w) {
          const bw = 52 + (r * 7 + n * 13) % 5 * 6, x0 = Math.max(B.x, bx), x1 = Math.min(B.x + B.w, bx + bw);
          stoneBlock(x, x0, B.y + r * rh, x1 - x0, rh, ((r * 3 + n * 5) % 7 - 3) * 0.05);
          bx += bw;
          n++;
        }
      }
      x.fillStyle = rgba(C.sh, 0.4);
      x.beginPath();
      x.ellipse(B.mx + B.mw / 2, B.my + 6, B.mw * 0.8, 40, 0, 0, TAU);
      x.fill();
      archPath(x, 6);
      x.fillStyle = rgba(mix(C.stone, C.hi, 0.12));
      x.fill();
      archPath(x, 0);
      x.fillStyle = rgba(mix(C.sh, C.stone, 0.12));
      x.fill();
      x.fillStyle = rgba(C.iron);
      x.fillRect(B.x - 10, B.y - 8, B.w + 20, 12);
      x.fillStyle = rgba(C.hi, 0.18);
      x.fillRect(B.x - 10, B.y - 8, B.w + 20, 2);
      potPath(x);
      x.fillStyle = metal(x, POT.x - 136, POT.x + 136, C.copper, 0.9);
      x.fill();
      x.strokeStyle = rgba(mix(C.copper, C.sh, 0.65));
      x.lineWidth = 2;
      x.stroke();
      x.save();
      potPath(x);
      x.clip();
      for (const sy of [POT.shoulder + 14, POT.base - 30]) {
        x.strokeStyle = rgba(mix(C.copper, C.sh, 0.5), 0.8);
        x.lineWidth = 2;
        x.beginPath();
        x.ellipse(POT.x, sy, 140, 12, 0, 0, Math.PI);
        x.stroke();
        for (let a = 0.15; a < Math.PI; a += 0.19) {
          const rx = POT.x + Math.cos(a) * 140, ry = sy + Math.sin(a) * 12;
          x.fillStyle = rgba(mix(C.copper, C.hi, 0.5), 0.8);
          x.beginPath();
          x.arc(rx, ry - 0.5, 2.2, 0, TAU);
          x.fill();
        }
      }
      for (let i = 0; i < 36; i++) {
        const dx = POT.x + rnd(-120, 120), dy = rnd(POT.shoulder, POT.base);
        const gr = x.createRadialGradient(dx - 3, dy - 3, 0, dx, dy, 14);
        gr.addColorStop(0, rgba(C.hi, 0.08));
        gr.addColorStop(1, rgba(C.hi, 0));
        x.fillStyle = gr;
        x.fillRect(dx - 14, dy - 14, 28, 28);
      }
      x.restore();
      x.fillStyle = rgba(C.sh, 0.4);
      x.beginPath();
      x.arc(DIAL.x + 2, DIAL.y + 3, DIAL.r + 5, 0, TAU);
      x.fill();
      x.fillStyle = metal(x, DIAL.x - DIAL.r - 6, DIAL.x + DIAL.r + 6, C.acc, 1);
      x.beginPath();
      x.arc(DIAL.x, DIAL.y, DIAL.r + 5, 0, TAU);
      x.fill();
      x.fillStyle = rgba(mix(C.hi, C.acc, 0.12));
      x.beginPath();
      x.arc(DIAL.x, DIAL.y, DIAL.r, 0, TAU);
      x.fill();
      x.strokeStyle = rgba(C.sh, 0.7);
      for (let i = 0; i <= 10; i++) {
        const a = dialAngle(i / 10), r0 = DIAL.r - (i % 5 ? 6 : 10);
        x.lineWidth = i % 5 ? 1.2 : 2;
        x.beginPath();
        x.moveTo(DIAL.x + Math.sin(a) * r0, DIAL.y - Math.cos(a) * r0);
        x.lineTo(DIAL.x + Math.sin(a) * (DIAL.r - 2), DIAL.y - Math.cos(a) * (DIAL.r - 2));
        x.stroke();
      }
      x.strokeStyle = rgba(C.bad, 0.75);
      x.lineWidth = 4;
      x.beginPath();
      x.arc(DIAL.x, DIAL.y, DIAL.r - 4, dialAngle(0.8) - Math.PI / 2, dialAngle(1) - Math.PI / 2);
      x.stroke();
      x.fillStyle = metal(x, CAP.x - CAP.w - 8, CAP.x + CAP.w + 8, C.copper, 1);
      x.beginPath();
      x.moveTo(CAP.x - CAP.w, CAP.y + 2);
      x.bezierCurveTo(CAP.x - CAP.w, CAP.top - 6, CAP.x + CAP.w, CAP.top - 6, CAP.x + CAP.w, CAP.y + 2);
      x.closePath();
      x.fill();
      x.strokeStyle = rgba(mix(C.copper, C.sh, 0.65));
      x.lineWidth = 2;
      x.stroke();
      x.fillStyle = rgba(mix(C.copper, C.sh, 0.4));
      x.fillRect(CAP.x - CAP.w - 4, CAP.y - 2, CAP.w * 2 + 8, 10);
      x.fillStyle = rgba(C.hi, 0.2);
      x.fillRect(CAP.x - CAP.w - 4, CAP.y - 2, CAP.w * 2 + 8, 2);
      pipe(x, [CAP.x + 26, CAP.top + 12, CAP.x + 120, CAP.top - 6, TUB.x - 30, TUB.y - 46, TUB.x + 30, TUB.y + 6], 15, C.copper);
      const T = TUB;
      x.fillStyle = rgba(C.sh, 0.45);
      x.beginPath();
      x.ellipse(T.x + T.w / 2, T.y + T.h + 18, T.w * 0.62, 12, 0, 0, TAU);
      x.fill();
      x.fillStyle = rgba(mix(C.wood, C.sh, 0.3));
      x.fillRect(T.x + 10, T.y + T.h - 4, 14, 26);
      x.fillRect(T.x + T.w - 24, T.y + T.h - 4, 14, 26);
      const staves = (x0, x1) => {
        const gr = x.createLinearGradient(x0, 0, x1, 0);
        gr.addColorStop(0, rgba(mix(C.wood, C.sh, 0.5)));
        gr.addColorStop(0.35, rgba(mix(C.wood, C.hi, 0.12)));
        gr.addColorStop(1, rgba(mix(C.wood, C.sh, 0.6)));
        return gr;
      };
      x.fillStyle = staves(T.x, T.x + T.w);
      x.beginPath();
      x.moveTo(T.x + 6, T.y);
      x.quadraticCurveTo(T.x - 8, T.y + T.h / 2, T.x + 6, T.y + T.h);
      x.lineTo(T.x + T.w - 6, T.y + T.h);
      x.quadraticCurveTo(T.x + T.w + 8, T.y + T.h / 2, T.x + T.w - 6, T.y);
      x.closePath();
      x.fill();
      x.strokeStyle = rgba(C.sh, 0.4);
      x.lineWidth = 1.5;
      for (let i = 1; i < 7; i++) {
        const sx = T.x + T.w / 7 * i;
        x.beginPath();
        x.moveTo(sx, T.y + 2);
        x.quadraticCurveTo(sx + (sx - T.x - T.w / 2) * 0.08, T.y + T.h / 2, sx, T.y + T.h - 2);
        x.stroke();
      }
      const wx = T.x + 26, ww = T.w - 52, wy = T.y + 52, wh = T.h - 96;
      x.fillStyle = rgba(mix(C.water, C.sh, 0.35));
      x.beginPath();
      x.roundRect(wx, wy, ww, wh, 8);
      x.fill();
      x.save();
      x.beginPath();
      x.roundRect(wx, wy, ww, wh, 8);
      x.clip();
      for (let i = 0; i < 5; i++) {
        const cy = wy + 16 + i * (wh - 30) / 4;
        x.strokeStyle = rgba(mix(C.copper, C.sh, 0.55));
        x.lineWidth = 10;
        x.lineCap = "round";
        x.beginPath();
        x.ellipse(T.x + T.w / 2, cy, ww / 2 - 6, 9, 0, Math.PI, TAU);
        x.stroke();
        x.strokeStyle = rgba(C.copper);
        x.lineWidth = 8;
        x.beginPath();
        x.ellipse(T.x + T.w / 2, cy + 6, ww / 2 - 6, 9, 0, 0, Math.PI);
        x.stroke();
        x.strokeStyle = rgba(mix(C.copper, C.hi, 0.4), 0.7);
        x.lineWidth = 2;
        x.beginPath();
        x.ellipse(T.x + T.w / 2, cy + 4, ww / 2 - 6, 9, 0, 0.3, Math.PI - 0.3);
        x.stroke();
      }
      x.fillStyle = rgba(C.water, 0.35);
      x.fillRect(wx, wy, ww, wh);
      const gl = x.createLinearGradient(wx, 0, wx + ww, 0);
      gl.addColorStop(0, rgba(C.hi, 0.12));
      gl.addColorStop(0.3, rgba(C.hi, 0));
      gl.addColorStop(1, rgba(C.sh, 0.25));
      x.fillStyle = gl;
      x.fillRect(wx, wy, ww, wh);
      x.restore();
      x.strokeStyle = rgba(C.sh, 0.6);
      x.lineWidth = 3;
      x.beginPath();
      x.roundRect(wx, wy, ww, wh, 8);
      x.stroke();
      for (const hy of [T.y + 22, T.y + T.h / 2 - 4, T.y + T.h - 22]) {
        x.fillStyle = rgba(C.iron);
        x.fillRect(T.x - 1, hy, T.w + 2, 9);
        x.fillStyle = rgba(C.hi, 0.18);
        x.fillRect(T.x - 1, hy, T.w + 2, 2);
      }
      x.fillStyle = rgba(mix(C.wood, C.sh, 0.2));
      x.beginPath();
      x.ellipse(T.x + T.w / 2, T.y, T.w / 2 - 4, 13, 0, 0, TAU);
      x.fill();
      x.fillStyle = rgba(C.water);
      x.beginPath();
      x.ellipse(T.x + T.w / 2, T.y + 2, T.w / 2 - 12, 9, 0, 0, TAU);
      x.fill();
      x.fillStyle = rgba(C.hi, 0.14);
      x.beginPath();
      x.ellipse(T.x + T.w / 2 - 20, T.y, 26, 3, 0, 0, TAU);
      x.fill();
      pipe(x, [T.x + T.w - 10, SPOUT.y - 30, T.x + T.w + 30, SPOUT.y - 30, SPOUT.x - 30, SPOUT.y, SPOUT.x, SPOUT.y], 11, C.copper);
      x.fillStyle = rgba(C.iron);
      x.fillRect(T.x + T.w - 4, SPOUT.y - 39, 8, 18);
      x.fillStyle = metal(x, SPOUT.x - 14, SPOUT.x + 14, C.copper, 1);
      x.beginPath();
      x.arc(SPOUT.x, SPOUT.y, 13, 0, TAU);
      x.fill();
      x.strokeStyle = rgba(mix(C.copper, C.sh, 0.6));
      x.lineWidth = 1.5;
      x.stroke();
      const J = JUG;
      x.fillStyle = rgba(C.sh, 0.4);
      x.beginPath();
      x.ellipse(J.x, J.y + J.h, J.w * 0.58, 9, 0, 0, TAU);
      x.fill();
      const jug = () => {
        x.beginPath();
        x.moveTo(J.x - 12, J.mouth);
        x.lineTo(J.x - 14, J.y + 8);
        x.bezierCurveTo(J.x - J.w / 2 - 4, J.y + 14, J.x - J.w / 2, J.y + J.h - 10, J.x - J.w / 2 + 10, J.y + J.h);
        x.lineTo(J.x + J.w / 2 - 10, J.y + J.h);
        x.bezierCurveTo(J.x + J.w / 2, J.y + J.h - 10, J.x + J.w / 2 + 4, J.y + 14, J.x + 14, J.y + 8);
        x.lineTo(J.x + 12, J.mouth);
        x.closePath();
      };
      x.strokeStyle = rgba(mix(C.crock, C.sh, 0.45));
      x.lineWidth = 7;
      x.beginPath();
      x.moveTo(J.x + 13, J.y + 4);
      x.bezierCurveTo(J.x + 44, J.y + 2, J.x + 46, J.y + 30, J.x + J.w / 2 - 4, J.y + 36);
      x.stroke();
      jug();
      x.fillStyle = metal(x, J.x - J.w / 2, J.x + J.w / 2, C.crock, 0.8);
      x.fill();
      x.save();
      jug();
      x.clip();
      x.fillStyle = metal(x, J.x - J.w / 2, J.x + J.w / 2, mix(C.crock, C.acc, 0.6), 0.6);
      x.fillRect(J.x - J.w, J.mouth - 4, J.w * 2, 34);
      x.restore();
      jug();
      x.strokeStyle = rgba(C.sh, 0.5);
      x.lineWidth = 1.5;
      x.stroke();
      x.fillStyle = rgba(mix(C.sh, C.crock, 0.15));
      x.beginPath();
      x.ellipse(J.x, J.mouth, 12, 4, 0, 0, TAU);
      x.fill();
      const P = PAIL;
      x.fillStyle = rgba(C.sh, 0.4);
      x.beginPath();
      x.ellipse(P.x, P.y + P.h, P.w * 0.56, 9, 0, 0, TAU);
      x.fill();
      x.fillStyle = staves(P.x - P.w / 2, P.x + P.w / 2);
      x.beginPath();
      x.moveTo(P.x - P.w / 2, P.y);
      x.lineTo(P.x - P.w / 2 + 10, P.y + P.h);
      x.lineTo(P.x + P.w / 2 - 10, P.y + P.h);
      x.lineTo(P.x + P.w / 2, P.y);
      x.closePath();
      x.fill();
      x.strokeStyle = rgba(C.sh, 0.4);
      x.lineWidth = 1.4;
      for (let i = 1; i < 6; i++) {
        const f = i / 6;
        x.beginPath();
        x.moveTo(lerp(P.x - P.w / 2, P.x + P.w / 2, f), P.y);
        x.lineTo(lerp(P.x - P.w / 2 + 10, P.x + P.w / 2 - 10, f), P.y + P.h);
        x.stroke();
      }
      for (const f of [0.22, 0.8]) {
        const hw = lerp(P.w / 2, P.w / 2 - 10, f);
        x.fillStyle = rgba(C.iron);
        x.fillRect(P.x - hw, P.y + P.h * f - 3, hw * 2, 7);
      }
      x.fillStyle = rgba(mix(C.wood, C.sh, 0.3));
      x.beginPath();
      x.ellipse(P.x, P.y, P.w / 2, 11, 0, 0, TAU);
      x.fill();
      x.fillStyle = rgba(mix(C.wood, C.sh, 0.75));
      x.beginPath();
      x.ellipse(P.x, P.y + 1, P.w / 2 - 5, 8, 0, 0, TAU);
      x.fill();
      bg = k;
    }
    function archPath(x, grow) {
      const B = BOX, l = B.mx - grow, r = B.mx + B.mw + grow, top = B.my - grow, bot = B.my + B.mh;
      x.beginPath();
      x.moveTo(l, bot);
      x.lineTo(l, top + 34);
      x.bezierCurveTo(l, top - 8, r, top - 8, r, top + 34);
      x.lineTo(r, bot);
      x.closePath();
    }
    const dialAngle = (k) => lerp(-2.2, 2.2, cl(k));
    function puff(x, y, o = {}) {
      if (puffs.length > 70) puffs.shift();
      puffs.push({ x, y, vx: o.vx ?? rnd(-6, 6), vy: o.vy ?? rnd(-40, -22), r: o.r ?? rnd(8, 14), gr: o.gr ?? rnd(16, 30), a: o.a ?? 0.3, life: 0, ttl: o.ttl ?? rnd(1.8, 3), k: o.k || "steam", seed: rnd(0, 40) });
    }
    function paintPuffs() {
      for (const p of puffs) {
        const k = p.life / p.ttl, r = p.r + p.gr * k, a = p.a * Math.sin(Math.PI * Math.min(1, k * 1.4 + 0.05)) * (1 - k * 0.4);
        if (a <= 3e-3) continue;
        const col = p.k === "smoke" ? mix(C.sh, C.stone, 0.25) : p.k === "ash" ? C.stone : C.hi;
        const gr = g.createRadialGradient(p.x, p.y, 0, p.x, p.y, r);
        gr.addColorStop(0, rgba(col, a));
        gr.addColorStop(0.55, rgba(col, a * 0.45));
        gr.addColorStop(1, rgba(col, 0));
        g.fillStyle = gr;
        g.fillRect(p.x - r, p.y - r, r * 2, r * 2);
      }
    }
    function fireDraw() {
      const B = BOX, f = c.flame, cx = B.mx + B.mw / 2, by = B.my + B.mh - 12;
      g.save();
      archPath(g, 0);
      g.clip();
      const gl = g.createRadialGradient(cx, by - 10, 4, cx, by - 30, 120);
      gl.addColorStop(0, rgba(C.h3, 0.25 + 0.6 * f));
      gl.addColorStop(0.5, rgba(C.h2, 0.12 + 0.4 * f));
      gl.addColorStop(1, rgba(C.h2, 0));
      g.fillStyle = gl;
      g.fillRect(B.mx, B.my - 10, B.mw, B.mh + 10);
      for (const [lx, ly, lw, a] of [[cx - 24, by + 2, 74, -0.12], [cx + 22, by + 4, 70, 0.14], [cx, by - 6, 66, 0.02]]) {
        g.save();
        g.translate(lx, ly);
        g.rotate(a);
        g.fillStyle = rgba(mix(C.wood, C.sh, 0.55));
        g.beginPath();
        g.roundRect(-lw / 2, -8, lw, 16, 7);
        g.fill();
        g.fillStyle = rgba(C.h2, 0.35 + 0.45 * (0.5 + 0.5 * Math.sin(t * 3 + lx)) * (0.3 + f));
        g.fillRect(-lw / 2 + 6, -2, lw - 12, 3);
        g.restore();
      }
      const sway = c.sway, n = 7;
      g.globalCompositeOperation = "lighter";
      for (let i = 0; i < n; i++) {
        const u = i / (n - 1) - 0.5, ph = t * (7 + i * 1.3) + i * 2.1;
        const hh = (14 + 92 * f * (1 - Math.abs(u) * 0.9)) * (1 + 0.14 * Math.sin(ph) + 0.08 * Math.sin(ph * 2.3)) * (1 + c.flare * 0.6);
        const w = 13 + 10 * f, x0 = cx + u * 82, lean = sway * hh * 0.5 + Math.sin(ph * 0.7) * 4;
        tongue(x0, by, w, hh, lean, [[0, C.info, 0.25 * f], [0.12, C.h2, 0.6], [0.55, C.h3, 0.5], [1, C.h3, 0]]);
        if (f > 0.2) tongue(x0 + lean * 0.1, by, w * 0.5, hh * 0.6, lean * 0.6, [[0, C.h4, 0.4], [0.5, C.h3, 0.5], [1, C.h3, 0]]);
      }
      g.restore();
      if (c.over > 0.02) {
        g.save();
        g.globalCompositeOperation = "lighter";
        for (let i = 0; i < 3; i++) {
          const ph = t * 9 + i * 2;
          tongue(B.mx + 14 + i * 40, B.my + 18, 12, (40 + 26 * Math.sin(ph)) * c.over, Math.sin(ph * 0.5) * 6, [[0, C.h2, 0.5 * c.over], [0.6, C.h3, 0.35 * c.over], [1, C.h3, 0]]);
        }
        g.restore();
      }
    }
    function tongue(x, y, w, h, lean, stops) {
      const gr = g.createLinearGradient(0, y, 0, y - h);
      for (const [p, col, a] of stops) gr.addColorStop(p, rgba(col, a));
      g.fillStyle = gr;
      g.beginPath();
      g.moveTo(x - w, y);
      g.bezierCurveTo(x - w * 1.2, y - h * 0.35, x - w * 0.4 + lean * 0.5, y - h * 0.7, x + lean, y - h);
      g.bezierCurveTo(x + w * 0.4 + lean * 0.5, y - h * 0.7, x + w * 1.2, y - h * 0.35, x + w, y);
      g.closePath();
      g.fill();
    }
    function potHeat() {
      const f = c.flame, o = c.over;
      g.save();
      potPath(g);
      g.clip();
      const gr = g.createLinearGradient(0, POT.base, 0, POT.shoulder);
      gr.addColorStop(0, rgba(o > 0.05 ? mix(C.h2, C.bad, o) : C.h2, 0.18 + 0.35 * f + 0.25 * o));
      gr.addColorStop(0.5, rgba(C.h2, 0.06 * f));
      gr.addColorStop(1, rgba(C.h2, 0));
      g.globalCompositeOperation = "lighter";
      g.fillStyle = gr;
      g.fillRect(POT.x - 150, POT.shoulder, 300, POT.base - POT.shoulder + 4);
      g.restore();
    }
    function needle() {
      const a = dialAngle(c.temp), r = DIAL.r - 5;
      g.strokeStyle = rgba(c.temp > 0.8 ? C.bad : C.sh, 0.9);
      g.lineWidth = 2.4;
      g.lineCap = "round";
      g.beginPath();
      g.moveTo(DIAL.x - Math.sin(a) * 6, DIAL.y + Math.cos(a) * 6);
      g.lineTo(DIAL.x + Math.sin(a) * r, DIAL.y - Math.cos(a) * r);
      g.stroke();
      g.fillStyle = rgba(mix(C.acc, C.sh, 0.3));
      g.beginPath();
      g.arc(DIAL.x, DIAL.y, 4, 0, TAU);
      g.fill();
      g.fillStyle = rgba(C.hi, 0.12);
      g.beginPath();
      g.ellipse(DIAL.x - 8, DIAL.y - 10, 12, 6, -0.5, 0, TAU);
      g.fill();
    }
    const angle = () => lerp(AIM.jug, AIM.pail, c.sw);
    function spoutDraw() {
      const a = angle(), tip = tipAt(a);
      g.save();
      g.lineCap = "round";
      g.strokeStyle = rgba(mix(C.copper, C.sh, 0.6));
      g.lineWidth = 14;
      g.beginPath();
      g.moveTo(SPOUT.x, SPOUT.y);
      g.lineTo(tip.x, tip.y);
      g.stroke();
      g.strokeStyle = rgba(C.copper);
      g.lineWidth = 10;
      g.beginPath();
      g.moveTo(SPOUT.x, SPOUT.y);
      g.lineTo(tip.x, tip.y);
      g.stroke();
      g.strokeStyle = rgba(mix(C.copper, C.hi, 0.5), 0.75);
      g.lineWidth = 2.5;
      g.beginPath();
      g.moveTo(SPOUT.x - Math.cos(a) * 3, SPOUT.y - Math.sin(a) * 3);
      g.lineTo(tip.x - Math.cos(a) * 3, tip.y - Math.sin(a) * 3);
      g.stroke();
      g.fillStyle = metal(g, SPOUT.x - 10, SPOUT.x + 10, C.acc, 1);
      g.beginPath();
      g.arc(SPOUT.x, SPOUT.y, 8, 0, TAU);
      g.fill();
      g.fillStyle = rgba(C.sh, 0.7);
      g.beginPath();
      g.arc(tip.x, tip.y, 4, 0, TAU);
      g.fill();
      g.restore();
      return tip;
    }
    const KIND = {
      thin: { every: 0.2, hang: 0.05, r: 2.1, fall: 900, stretch: 2.6 },
      clear: { every: 0.55, hang: 0.25, r: 3.4, fall: 800, stretch: 1.6 },
      oily: { every: 1.25, hang: 0.85, r: 4.6, fall: 320, stretch: 1.25 }
    };
    const colourOf = (k) => k === "thin" ? C.thin : k === "oily" ? C.oily : C.clear;
    function dripDraw(x, y, r, k, stretch, alpha = 1) {
      const col = colourOf(k);
      g.save();
      g.translate(x, y);
      g.fillStyle = rgba(col, (k === "oily" ? 0.85 : k === "thin" ? 0.8 : 0.7) * alpha);
      g.beginPath();
      g.moveTo(0, -r * stretch * 1.4);
      g.bezierCurveTo(r * 0.6, -r * 0.6, r, 0, r, r * 0.3);
      g.arc(0, r * 0.3, r, 0, Math.PI);
      g.bezierCurveTo(-r, 0, -r * 0.6, -r * 0.6, 0, -r * stretch * 1.4);
      g.fill();
      if (k === "clear") {
        g.globalCompositeOperation = "lighter";
        g.fillStyle = rgba(C.h3, 0.75 * alpha);
        g.beginPath();
        g.arc(-r * 0.3, 0, r * 0.38, 0, TAU);
        g.fill();
      } else if (k === "thin") {
        g.fillStyle = rgba(C.hi, 0.7 * alpha);
        g.beginPath();
        g.arc(-r * 0.25, -r * 0.2, r * 0.3, 0, TAU);
        g.fill();
      } else {
        g.fillStyle = rgba(C.sh, 0.18 * alpha);
        g.beginPath();
        g.arc(r * 0.2, r * 0.4, r * 0.55, 0, TAU);
        g.fill();
      }
      g.restore();
    }
    function landing(x) {
      if (Math.abs(x - JUG.x) < 13) return { y: JUG.mouth, in: "jug" };
      if (Math.abs(x - PAIL.x) < PAIL.w / 2 - 6) return { y: PAIL.y + 2 - c.pail * 0, in: "pail" };
      if (x > JUG.x - 40 && x < JUG.x + JUG.w / 2) return { y: JUG.y + 10, in: "rim" };
      return { y: FLOOR + 40, in: "floor" };
    }
    function stepDrips(dt, tip) {
      const k = KIND[s.drip];
      const pace = !s.running ? 0 : s.state === "cold" ? 0.45 + 0.55 * cl(c.heat / 0.45) : s.state === "over" ? 1.25 : Math.max(1, s.speed);
      if (k && pace > 0) {
        if (!hang) {
          dripAt += dt * pace;
          if (dripAt >= k.every) {
            dripAt = 0;
            hang = { k: s.drip, grow: 0 };
          }
        }
        if (hang) {
          hang.grow += dt * pace / Math.max(0.05, KIND[hang.k].hang);
          if (hang.grow >= 1) {
            const kk = KIND[hang.k];
            drops.push({ x: tip.x, y: tip.y + kk.r, vy: 30, k: hang.k, r: kk.r, fall: kk.fall, life: 0 });
            hang = null;
          }
        }
      } else if (hang && !k) hang = null;
      drops = drops.filter((d) => {
        d.life += dt;
        d.vy = Math.min(d.fall, d.vy + 1100 * dt);
        d.y += d.vy * dt;
        const L = landing(d.x);
        if (d.y < L.y) return true;
        if (L.in === "jug" || L.in === "pail") {
          rings.push({ x: d.x, y: L.y, life: 0, w: L.in === "pail" ? 16 : 9, k: d.k });
          if (L.in === "pail") c.pail = Math.min(1, c.pail + 4e-3);
          else c.jug = Math.min(1, c.jug + 4e-3);
          if (hooks.drip) hooks.drip(d.k, L.in === "jug");
        } else {
          rings.push({ x: d.x, y: L.y, life: 0, w: 10, k: d.k, flat: true });
          for (let i = 0; i < 2; i++) sparks.push({ x: d.x, y: L.y - 2, vx: rnd(-60, 60), vy: rnd(-120, -60), life: 0, ttl: 0.35, k: d.k });
          if (hooks.drip) hooks.drip(d.k, false);
        }
        return false;
      });
      for (const r of rings) r.life += dt;
      rings = rings.filter((r) => r.life < 0.6);
      for (const p of sparks) {
        p.life += dt;
        p.vy += 600 * dt;
        p.x += p.vx * dt;
        p.y += p.vy * dt;
      }
      sparks = sparks.filter((p) => p.life < p.ttl);
    }
    function dripsDraw(tip) {
      if (hang) {
        const kk = KIND[hang.k], r = kk.r * (0.45 + 0.55 * cl(hang.grow));
        dripDraw(tip.x, tip.y + r * 0.6, r, hang.k, 1 + (kk.stretch - 1) * hang.grow * 0.5);
      }
      for (const d of drops) dripDraw(d.x, d.y, d.r, d.k, KIND[d.k].stretch * (d.k === "thin" ? 1.4 : 1));
      for (const r of rings) {
        const k = r.life / 0.6;
        g.strokeStyle = rgba(colourOf(r.k), 0.6 * (1 - k));
        g.lineWidth = 1.6;
        g.beginPath();
        g.ellipse(r.x, r.y, 2 + r.w * k, (2 + r.w * k) * 0.3, 0, 0, TAU);
        g.stroke();
      }
      for (const p of sparks) {
        g.fillStyle = rgba(colourOf(p.k), 0.7 * (1 - p.life / p.ttl));
        g.beginPath();
        g.arc(p.x, p.y, 1.6, 0, TAU);
        g.fill();
      }
    }
    function pailDraw() {
      const P = PAIL, k = 0.25 + 0.75 * c.pail;
      g.fillStyle = rgba(C.slops, 0.35 + 0.5 * k);
      g.beginPath();
      g.ellipse(P.x, P.y + 2, (P.w / 2 - 8) * (0.65 + 0.35 * k), 6 * (0.65 + 0.35 * k), 0, 0, TAU);
      g.fill();
      g.fillStyle = rgba(C.hi, 0.12 * k);
      g.beginPath();
      g.ellipse(P.x - 10, P.y, 14, 1.5, 0, 0, TAU);
      g.fill();
    }
    function step(dt) {
      t += dt;
      const on = s.running, to = (key, v, r) => {
        c[key] += (v - c[key]) * Math.min(1, dt * r);
      };
      to("heat", on ? s.heat : 0, 6);
      to("over", on && s.state === "over" ? 1 : 0, 2.4);
      to("flame", on ? 0.1 + 0.9 * s.heat : 0.04, 5);
      to("temp", on ? s.temp : 0, 1.5);
      c.flare = Math.max(0, c.flare - dt * 2.4);
      const want = s.spout === "jug" ? 0 : 1;
      c.swV += ((want - c.sw) * 170 - c.swV * 15) * dt;
      c.sw += c.swV * dt;
      c.swayV += (-c.sway * 30 - c.swayV * 5) * dt;
      c.sway += c.swayV * dt;
      if (on) {
        if (Math.random() < dt * (0.6 + 3 * c.heat)) puff(CAP.x + rnd(-56, CAP.w), CAP.y + 2, { a: 0.12 + 0.2 * c.heat, vy: rnd(-34, -18) });
        if (Math.random() < dt * (0.3 + 1.2 * c.heat)) puff(TUB.x + TUB.w / 2 + rnd(-40, 40), TUB.y - 2, { a: 0.08 + 0.1 * c.heat, r: 10, gr: 30, vy: rnd(-16, -8), ttl: rnd(2.5, 4) });
        if (c.over > 0.2 && Math.random() < dt * 14 * c.over) puff(POT.x + rnd(-110, 110), POT.base - rnd(0, 30), { k: "smoke", a: 0.4 * c.over, r: rnd(10, 18), gr: rnd(40, 70), vy: rnd(-70, -40), vx: rnd(-14, 14), ttl: rnd(2, 3.4) });
        if (c.over > 0.2 && Math.random() < dt * 5 * c.over) puff(CAP.x + rnd(-20, 20), CAP.top + 6, { k: "smoke", a: 0.3 * c.over, r: 10, gr: 50, vy: rnd(-60, -36), ttl: 2.6 });
      }
      if (on && Math.random() < dt * 1.2 * c.heat) puff(BOX.mx + BOX.mw / 2 + rnd(-30, 30), BOX.my + 6, { k: "smoke", a: 0.12, r: 8, gr: 26, vy: rnd(-44, -28), ttl: 2 });
      for (const p of puffs) {
        p.life += dt;
        p.x += (p.vx + Math.sin(p.y * 0.03 + p.seed + t) * 10) * dt;
        p.y += p.vy * dt;
      }
      puffs = puffs.filter((p) => p.life < p.ttl);
    }
    function paint() {
      g.setTransform(1, 0, 0, 1, 0, 0);
      g.clearRect(0, 0, canvas.width, canvas.height);
      if (bg) g.drawImage(bg, 0, 0);
      g.setTransform(scale, 0, 0, scale, 0, 0);
      fireDraw();
      potHeat();
      needle();
      pailDraw();
      const tip = spoutDraw();
      dripsDraw(tip);
      paintPuffs();
      return tip;
    }
    const quiet = () => !s.running && !drops.length && !puffs.length && !rings.length && !sparks.length && c.flame < 0.05 && Math.abs(c.swV) < 0.01 && Math.abs(c.sw - (s.spout === "jug" ? 0 : 1)) < 4e-3 && c.temp < 4e-3 && c.flare < 0.01;
    function frame(now) {
      raf = 0;
      if (dead) return;
      if (last && now - last < 31) {
        raf = requestAnimationFrame(frame);
        return;
      }
      const dt = last ? Math.min(0.06, (now - last) / 1e3) : 0.033;
      last = now;
      step(dt);
      const tip = paint();
      stepDrips(dt, tip);
      if (!quiet()) quietAt = 0;
      else if (!quietAt) quietAt = now;
      else if (now - quietAt > 600) return;
      raf = requestAnimationFrame(frame);
    }
    function wake() {
      quietAt = 0;
      if (!raf && !dead && C) {
        last = 0;
        raf = requestAnimationFrame(frame);
      }
    }
    return {
      recolour() {
        C = readColours();
        paintStatic();
        wake();
      },
      fit(k) {
        scale = cl(k, 0.5, 2);
        canvas.width = Math.round(W * scale);
        canvas.height = Math.round(H * scale);
        if (C) paintStatic();
        wake();
      },
      set(o) {
        Object.assign(s, o);
        if (!s.running) {
          hang = null;
          dripAt = 0;
        }
        wake();
      },
      /** The spout is swung (shown at once; `set` carries the server's word later). */
      swing(to) {
        s.spout = to === "jug" ? "jug" : "pail";
        c.swV += to === "jug" ? -1.5 : 1.5;
        wake();
      },
      /** A stoke: a log in, sparks up, the flames jump. */
      stoke() {
        c.flare = Math.min(1, c.flare + 0.45);
        c.flame = Math.min(1.2, c.flame + 0.12);
        for (let i = 0; i < 4; i++) puff(BOX.mx + BOX.mw / 2 + rnd(-30, 30), BOX.my + 20, { k: "ash", a: 0.18, r: 4, gr: 14, vy: rnd(-90, -50), ttl: 1.2 });
        wake();
      },
      /** A gust of wind into the firebox (`by` below 0) or a flare-up (above). */
      knock(by = -1) {
        c.swayV += by < 0 ? -9 : 7;
        if (by < 0) c.flame *= 0.45;
        else c.flare = 1;
        for (let i = 0; i < 6; i++) puff(BOX.mx + rnd(0, BOX.mw), BOX.my + rnd(10, 60), { k: "ash", a: 0.25, r: 6, gr: 26, vx: rnd(-60, -20), vy: rnd(-40, -10), ttl: 1.4 });
        wake();
      },
      /** A new order on the still: the slops and the jug start empty. */
      fresh() {
        c.pail = 0.1;
        c.jug = 0;
        drops = [];
        hang = null;
        wake();
      },
      /** Where something dropped in reaches the pot (the cap, for ingredients flying in). */
      mouth: () => ({ x: CAP.x, y: CAP.top + 10 }),
      jugAt: () => ({ x: JUG.x, y: JUG.y + JUG.h / 2 }),
      stop() {
        cancelAnimationFrame(raf);
        raf = 0;
        s.running = false;
        drops = [];
        puffs = [];
        rings = [];
        sparks = [];
        hang = null;
      },
      destroy() {
        dead = true;
        cancelAnimationFrame(raf);
        raf = 0;
      },
      stats: () => ({ looping: !!raf, drops: drops.length, puffs: puffs.length, sw: c.sw })
    };
  }
  const _hoisted_1$2 = { key: 0 };
  const _hoisted_2$2 = { key: 0 };
  const _hoisted_3$2 = ["onPointerdown"];
  const _hoisted_4$2 = { key: 0 };
  const _hoisted_5$2 = { class: "hc-body" };
  const _hoisted_6$2 = { class: "hc-ticks" };
  const _hoisted_7$2 = { class: "hc-words" };
  const _hoisted_8$2 = {
    key: 0,
    class: "z-over"
  };
  const _hoisted_9$2 = { class: "z-good" };
  const _hoisted_10$2 = { class: "z-cold" };
  const _hoisted_11$2 = { class: "dr-l" };
  const _hoisted_12$2 = { class: "dr-run" };
  const _hoisted_13$2 = { class: "dr-rl" };
  const _hoisted_14$1 = { class: "dr-bar" };
  const _hoisted_15$1 = { class: "pu-l" };
  const _hoisted_16$1 = { class: "pg-num" };
  const _hoisted_17$1 = { class: "pu-bar" };
  const _hoisted_18$1 = { class: "pg-num" };
  const _hoisted_19$1 = { class: "ct" };
  const _hoisted_20$1 = { class: "ct-keys" };
  const _hoisted_21 = ["disabled"];
  const _hoisted_22 = { key: 0 };
  const _hoisted_23 = ["disabled"];
  const _hoisted_24 = { viewBox: "0 0 40 40" };
  const _hoisted_25 = ["d"];
  const _hoisted_26 = ["cx"];
  const _hoisted_27 = ["d"];
  const _hoisted_28 = { class: "ct-to" };
  const _hoisted_29 = { key: 0 };
  const _sfc_main$2 = {
    __name: "StillStage",
    setup(__props, { expose: __expose }) {
      const A = vue.inject("still");
      const { t, work } = A;
      const canvas = vue.ref(null);
      const shake = vue.ref(0), pushed = vue.ref(""), hit = vue.ref(""), hits = vue.ref(0);
      let eng = null, shownId = null, knockT = 0;
      const cur = vue.computed(() => A.running.value);
      const live = vue.computed(() => !!(work.on && cur.value));
      const state = vue.computed(() => live.value ? work.state : "cold");
      const spout = vue.computed(() => work.on ? work.spout : "pail");
      const drip = vue.computed(() => live.value ? work.drip : "none");
      const progress = vue.computed(() => {
        if (work.on && cur.value) return Math.max(0, Math.min(1, work.progress));
        const o = cur.value;
        return o ? Math.max(0, Math.min(1, (A.now.value - o.startAt) / Math.max(1, o.readyAt - o.startAt))) : 0;
      });
      function follow() {
        if (!eng) return;
        const o = cur.value;
        if (o && o.id !== shownId) {
          eng.fresh();
          shownId = o.id;
        }
        if (!o) shownId = null;
        eng.set({ running: !!o, heat: live.value ? work.cur : o ? 0.3 : 0, state: state.value, drip: drip.value, temp: live.value ? work.temp : 0, progress: progress.value, speed: work.speed, spout: spout.value });
        fire(!!o, live.value ? work.cur : o ? 0.3 : 0, state.value === "over");
      }
      vue.watch(() => work.state, (s, was) => {
        if (s === "over" && was !== "over" && live.value) sound.scorch();
      });
      const pt = (x, y) => ({ x: 496 + 1 + x, y: 96 + 1 + y });
      function press() {
        if (!eng) return;
        eng.stoke();
        sound.stoke();
        pushed.value = "stoke";
        A.later(140, () => {
          pushed.value = "";
        });
      }
      function swing(to, quiet) {
        if (!eng) return;
        eng.swing(to);
        if (!quiet) {
          sound.clunk();
          pushed.value = "swing";
          A.later(140, () => {
            pushed.value = "";
          });
        }
      }
      function nudge() {
        shake.value++;
        sound.nope();
      }
      function knock(by) {
        if (!eng) return;
        eng.knock(by);
        hits.value++;
        hit.value = "gust";
        sound.gust();
        clearTimeout(knockT);
        knockT = setTimeout(() => {
          hit.value = "";
        }, 1300);
      }
      function halt() {
        fire(false, 0, false);
        if (eng) eng.stop();
      }
      __expose({ follow, press, swing, nudge, knock, halt, mouth: () => {
        const m = eng ? eng.mouth() : { x: 352, y: 180 };
        return pt(m.x, m.y);
      }, jugAt: () => {
        const j = eng ? eng.jugAt() : { x: JUG.x, y: JUG.y };
        return pt(j.x, j.y);
      } });
      const recolour = () => eng && eng.recolour();
      const refit = () => eng && eng.fit(A.SC.value * (window.devicePixelRatio || 1));
      vue.watch(A.SC, refit);
      vue.onMounted(() => {
        eng = createEngine(canvas.value, { drip: (k, inJug) => sound.drip(k, inJug) });
        eng.recolour();
        refit();
        follow();
        window.addEventListener("poggy:theme", recolour);
        window.__stillStats = () => eng.stats();
      });
      vue.onBeforeUnmount(() => {
        clearTimeout(knockT);
        window.removeEventListener("poggy:theme", recolour);
        fire(false, 0, false);
        if (eng) eng.destroy();
        eng = null;
        delete window.__stillStats;
      });
      const bonus = vue.computed(() => {
        const o = cur.value;
        if (!o || o.purity == null || !(o.most > 0)) return null;
        const n = Number(o.extra) || 0;
        const next = o.nextAt == null ? null : Math.min(100, Math.ceil(Number(o.nextAt) * 100));
        return { n, next, h: n > 0 ? t("extra", n) : t("extra_none"), d: next == null || n >= o.most ? t("extra_most", o.most) : t("extra_next", next + "%") };
      });
      const purity = vue.computed(() => {
        const o = cur.value;
        return o && o.purity != null ? Math.round(Number(o.purity) * 100) : null;
      });
      const words = vue.computed(() => {
        const o = cur.value;
        if (!o) return { h: t("t_idle"), d: t("d_idle") };
        if (!live.value) return { h: t("t_alone"), d: t("d_alone") };
        if (hit.value) return { h: t("gust"), d: t("gust_d") };
        if (work.wait) return { h: t("fire_wait"), d: t("wait_d") };
        const k = state.value === "good" ? "good" : state.value === "over" ? "over" : "cold";
        return { h: t(k), d: t(k + "_d", (Math.round(work.speed * 100) / 100).toString()) };
      });
      function keyOf(k) {
        const s = t(k), i = s.indexOf(":");
        if (i < 0) return { k: "", l: s };
        const l = s.slice(i + 1).trim();
        return { k: s.slice(0, i).trim(), l: l.charAt(0).toUpperCase() + l.slice(1) };
      }
      function vessel(k) {
        const s = t(k), m = /^(.*?)\s*\(([^)]*)\)\s*$/.exec(s);
        return m ? { n: m[1], d: m[2] } : { n: s, d: "" };
      }
      function click(e) {
        if (e.button === 0) A.press(1);
      }
      function aim(to, e) {
        if (e.button === 0 && spout.value !== to) A.swing();
      }
      const jugTag = { left: JUG.x - 50 + "px", top: JUG.y + 44 + "px" };
      const pailTag = { left: PAIL.x - 48 + "px", top: PAIL.y + 30 + "px" };
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock(
          "div",
          {
            class: vue.normalizeClass(["st", ["on-" + state.value, "dr-" + drip.value, { "is-live": live.value, "is-hot": !!cur.value }]]),
            style: vue.normalizeStyle({ "--hv": live.value ? vue.unref(work).cur : 0 })
          },
          [
            vue.createElementVNode(
              "div",
              {
                class: "st-scene",
                onPointerdown: click
              },
              [
                vue.createElementVNode(
                  "canvas",
                  {
                    ref_key: "canvas",
                    ref: canvas,
                    class: "st-canvas"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ),
                _cache[5] || (_cache[5] = vue.createElementVNode(
                  "div",
                  {
                    class: "st-fog",
                    "aria-hidden": "true"
                  },
                  [
                    vue.createElementVNode("i"),
                    vue.createElementVNode("i")
                  ],
                  -1
                  /* HOISTED */
                )),
                vue.createElementVNode(
                  "span",
                  {
                    class: vue.normalizeClass(["vs", { "is-pour": live.value && spout.value === "jug" }]),
                    style: jugTag,
                    "data-tip": "spout",
                    onPointerdown: _cache[0] || (_cache[0] = vue.withModifiers(($event) => aim("jug", $event), ["stop"]))
                  },
                  [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(vessel("spout_jug").n),
                      1
                      /* TEXT */
                    ),
                    vessel("spout_jug").d ? (vue.openBlock(), vue.createElementBlock(
                      "em",
                      _hoisted_1$2,
                      vue.toDisplayString(vessel("spout_jug").d),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true)
                  ],
                  34
                  /* CLASS, NEED_HYDRATION */
                ),
                vue.createElementVNode(
                  "span",
                  {
                    class: vue.normalizeClass(["vs is-pail", { "is-pour": live.value && spout.value === "pail" }]),
                    style: pailTag,
                    "data-tip": "spout",
                    onPointerdown: _cache[1] || (_cache[1] = vue.withModifiers(($event) => aim("pail", $event), ["stop"]))
                  },
                  [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(vessel("spout_pail").n),
                      1
                      /* TEXT */
                    ),
                    vessel("spout_pail").d ? (vue.openBlock(), vue.createElementBlock(
                      "em",
                      _hoisted_2$2,
                      vue.toDisplayString(vessel("spout_pail").d),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true)
                  ],
                  34
                  /* CLASS, NEED_HYDRATION */
                ),
                vue.createCommentVNode(" The room (Config.Still.Set) hides the drawing: this card is where the drip falls instead. "),
                vue.createElementVNode(
                  "div",
                  {
                    class: vue.normalizeClass(["po", { "is-off": !live.value }])
                  },
                  [
                    (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(["jug", "pail"], (v) => {
                        return vue.createElementVNode("span", {
                          key: v,
                          class: vue.normalizeClass(["po-v", { "is-pour": live.value && spout.value === v }]),
                          "data-tip": "spout",
                          onPointerdown: vue.withModifiers(($event) => aim(v, $event), ["stop"])
                        }, [
                          _cache[4] || (_cache[4] = vue.createElementVNode(
                            "span",
                            {
                              class: "po-fall",
                              "aria-hidden": "true"
                            },
                            [
                              vue.createElementVNode("i"),
                              vue.createElementVNode("i"),
                              vue.createElementVNode("i")
                            ],
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(vessel("spout_" + v).n),
                            1
                            /* TEXT */
                          ),
                          vessel("spout_" + v).d ? (vue.openBlock(), vue.createElementBlock(
                            "em",
                            _hoisted_4$2,
                            vue.toDisplayString(vessel("spout_" + v).d),
                            1
                            /* TEXT */
                          )) : vue.createCommentVNode("v-if", true)
                        ], 42, _hoisted_3$2);
                      }),
                      64
                      /* STABLE_FRAGMENT */
                    ))
                  ],
                  2
                  /* CLASS */
                )
              ],
              32
              /* NEED_HYDRATION */
            ),
            vue.createElementVNode(
              "div",
              {
                class: vue.normalizeClass(["hc", { "is-off": !live.value, "is-hit": hits.value % 2 === 1, "is-hit2": hits.value && hits.value % 2 === 0 }]),
                "data-tip": "fire",
                style: vue.normalizeStyle({ "--lo": vue.unref(work).lo, "--hi": vue.unref(work).hi })
              },
              [
                vue.createElementVNode("div", _hoisted_5$2, [
                  _cache[6] || (_cache[6] = vue.createStaticVNode('<i class="hc-screw a"></i><i class="hc-screw b"></i><div class="hc-tube"><div class="hc-fill"></div><div class="hc-band"></div><i class="hc-glass"></i></div><i class="hc-needle"></i>', 4)),
                  vue.createElementVNode("div", _hoisted_6$2, [
                    (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(11, (k) => {
                        return vue.createElementVNode(
                          "i",
                          {
                            key: k,
                            style: vue.normalizeStyle({ bottom: (k - 1) * 10 + "%" })
                          },
                          null,
                          4
                          /* STYLE */
                        );
                      }),
                      64
                      /* STABLE_FRAGMENT */
                    ))
                  ])
                ]),
                vue.createElementVNode("div", _hoisted_7$2, [
                  vue.unref(work).hi < 0.985 ? (vue.openBlock(), vue.createElementBlock(
                    "span",
                    _hoisted_8$2,
                    vue.toDisplayString(vue.unref(t)("fire_over")),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true),
                  vue.createElementVNode(
                    "span",
                    _hoisted_9$2,
                    vue.toDisplayString(vue.unref(t)("fire_good")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "span",
                    _hoisted_10$2,
                    vue.toDisplayString(vue.unref(t)("fire_cold")),
                    1
                    /* TEXT */
                  )
                ])
              ],
              6
              /* CLASS, STYLE */
            ),
            vue.createElementVNode(
              "div",
              {
                class: vue.normalizeClass(["dr", { "is-off": !cur.value }]),
                "data-tip": "drip"
              },
              [
                _cache[7] || (_cache[7] = vue.createElementVNode(
                  "i",
                  {
                    class: "dr-drop",
                    "aria-hidden": "true"
                  },
                  [
                    vue.createElementVNode("svg", { viewBox: "0 0 40 52" }, [
                      vue.createElementVNode("path", {
                        class: "dr-a",
                        d: "M20 3C30 19 36 27 36 35A16 15 0 0 1 4 35C4 27 10 19 20 3Z"
                      }),
                      vue.createElementVNode("path", {
                        class: "dr-b",
                        d: "M11 34A9 9 0 0 0 17 43"
                      })
                    ])
                  ],
                  -1
                  /* HOISTED */
                )),
                vue.createElementVNode(
                  "span",
                  _hoisted_11$2,
                  vue.toDisplayString(vue.unref(t)("drip")),
                  1
                  /* TEXT */
                ),
                (vue.openBlock(), vue.createElementBlock(
                  "p",
                  {
                    key: drip.value,
                    class: "dr-t"
                  },
                  vue.toDisplayString(vue.unref(t)("drip_" + drip.value)),
                  1
                  /* TEXT */
                )),
                vue.createElementVNode("span", _hoisted_12$2, [
                  vue.createElementVNode(
                    "span",
                    _hoisted_13$2,
                    vue.toDisplayString(vue.unref(t)("progress")),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("span", _hoisted_14$1, [
                    vue.createElementVNode(
                      "i",
                      {
                        style: vue.normalizeStyle({ transform: `scaleX(${progress.value.toFixed(4)})` })
                      },
                      null,
                      4
                      /* STYLE */
                    )
                  ])
                ])
              ],
              2
              /* CLASS */
            ),
            purity.value != null ? (vue.openBlock(), vue.createElementBlock(
              "div",
              {
                key: 0,
                class: vue.normalizeClass(["pu", [bonus.value && !bonus.value.n ? "is-poor" : "is-fine", { "has-bonus": bonus.value }]]),
                "data-tip": "purity"
              },
              [
                vue.createElementVNode(
                  "span",
                  _hoisted_15$1,
                  vue.toDisplayString(vue.unref(t)("purity")),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode("b", _hoisted_16$1, [
                  vue.createTextVNode(
                    vue.toDisplayString(purity.value),
                    1
                    /* TEXT */
                  ),
                  _cache[8] || (_cache[8] = vue.createElementVNode(
                    "small",
                    null,
                    "%",
                    -1
                    /* HOISTED */
                  ))
                ]),
                bonus.value ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createElementVNode("span", _hoisted_17$1, [
                      vue.createElementVNode(
                        "i",
                        {
                          style: vue.normalizeStyle({ width: purity.value + "%" })
                        },
                        null,
                        4
                        /* STYLE */
                      ),
                      bonus.value.next != null ? (vue.openBlock(), vue.createElementBlock(
                        "u",
                        {
                          key: 0,
                          style: vue.normalizeStyle({ left: bonus.value.next + "%" })
                        },
                        null,
                        4
                        /* STYLE */
                      )) : vue.createCommentVNode("v-if", true)
                    ]),
                    (vue.openBlock(), vue.createElementBlock(
                      "strong",
                      {
                        key: bonus.value.n,
                        class: "pg-num"
                      },
                      vue.toDisplayString(bonus.value.h),
                      1
                      /* TEXT */
                    )),
                    vue.createElementVNode(
                      "em",
                      _hoisted_18$1,
                      vue.toDisplayString(bonus.value.d),
                      1
                      /* TEXT */
                    )
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ],
              2
              /* CLASS */
            )) : vue.createCommentVNode("v-if", true),
            vue.createVNode(vue.Transition, { name: "nt" }, {
              default: vue.withCtx(() => [
                vue.unref(A).note.on ? (vue.openBlock(), vue.createElementBlock(
                  "div",
                  {
                    key: vue.unref(A).note.n,
                    class: vue.normalizeClass(["nt", "is-" + vue.unref(A).note.kind])
                  },
                  [
                    _cache[9] || (_cache[9] = vue.createElementVNode(
                      "i",
                      null,
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createElementVNode(
                      "span",
                      null,
                      vue.toDisplayString(vue.unref(A).note.text),
                      1
                      /* TEXT */
                    )
                  ],
                  2
                  /* CLASS */
                )) : vue.createCommentVNode("v-if", true)
              ]),
              _: 1
              /* STABLE */
            }),
            vue.createElementVNode("div", _hoisted_19$1, [
              vue.createElementVNode(
                "div",
                {
                  class: vue.normalizeClass(["ct-words", { "is-shake": shake.value % 2 === 1, "is-shake2": shake.value && shake.value % 2 === 0 }])
                },
                [
                  vue.createElementVNode(
                    "b",
                    null,
                    vue.toDisplayString(words.value.h),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "p",
                    null,
                    vue.toDisplayString(words.value.d),
                    1
                    /* TEXT */
                  )
                ],
                2
                /* CLASS */
              ),
              vue.createElementVNode("div", _hoisted_20$1, [
                vue.createElementVNode("button", {
                  class: vue.normalizeClass(["ct-key", { "is-press": pushed.value === "stoke" }]),
                  disabled: !live.value,
                  "data-tip": "fire",
                  onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(A).press(1))
                }, [
                  _cache[10] || (_cache[10] = vue.createElementVNode(
                    "svg",
                    { viewBox: "0 0 40 40" },
                    [
                      vue.createElementVNode("path", {
                        class: "k-f",
                        d: "M20 4C28 14 32 19 32 26A12 11 0 0 1 8 26C8 19 14 15 20 4Z"
                      }),
                      vue.createElementVNode("path", {
                        class: "k-g",
                        d: "M20 18C24 23 26 25 26 29A6 5.500 0 0 1 14 29C14 25 17 23 20 18Z"
                      })
                    ],
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode(
                    "span",
                    null,
                    vue.toDisplayString(keyOf("key_stoke").l),
                    1
                    /* TEXT */
                  ),
                  keyOf("key_stoke").k ? (vue.openBlock(), vue.createElementBlock(
                    "kbd",
                    _hoisted_22,
                    vue.toDisplayString(keyOf("key_stoke").k),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true)
                ], 10, _hoisted_21),
                vue.createElementVNode("button", {
                  class: vue.normalizeClass(["ct-key is-swing", { "is-press": pushed.value === "swing" }]),
                  disabled: !live.value,
                  "data-tip": "spout",
                  onClick: _cache[3] || (_cache[3] = ($event) => vue.unref(A).swing())
                }, [
                  (vue.openBlock(), vue.createElementBlock("svg", _hoisted_24, [
                    vue.createElementVNode("path", {
                      class: "k-l",
                      d: spout.value === "jug" ? "M28 8L14 24" : "M12 8L26 24"
                    }, null, 8, _hoisted_25),
                    vue.createElementVNode("circle", {
                      class: "k-c",
                      cx: spout.value === "jug" ? 28 : 12,
                      cy: "8",
                      r: "4"
                    }, null, 8, _hoisted_26),
                    vue.createElementVNode("path", {
                      class: "k-d",
                      d: spout.value === "jug" ? "M13 28C13 31 11 33 11 35" : "M27 28C27 31 29 33 29 35"
                    }, null, 8, _hoisted_27)
                  ])),
                  vue.createElementVNode(
                    "span",
                    null,
                    vue.toDisplayString(keyOf("key_spout").l),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode(
                    "em",
                    _hoisted_28,
                    vue.toDisplayString(live.value ? vessel(spout.value === "jug" ? "spout_jug" : "spout_pail").n : ""),
                    1
                    /* TEXT */
                  ),
                  keyOf("key_spout").k ? (vue.openBlock(), vue.createElementBlock(
                    "kbd",
                    _hoisted_29,
                    vue.toDisplayString(keyOf("key_spout").k),
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true)
                ], 10, _hoisted_23)
              ])
            ])
          ],
          6
          /* CLASS, STYLE */
        );
      };
    }
  };
  const _hoisted_1$1 = { class: "or" };
  const _hoisted_2$1 = { class: "or-h" };
  const _hoisted_3$1 = { class: "pg-num" };
  const _hoisted_4$1 = ["data-order", "data-tip"];
  const _hoisted_5$1 = { class: "sx-ico" };
  const _hoisted_6$1 = ["src"];
  const _hoisted_7$1 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_8$1 = { class: "or-b" };
  const _hoisted_9$1 = { class: "or-m" };
  const _hoisted_10$1 = { class: "pg-num" };
  const _hoisted_11$1 = {
    key: 2,
    class: "or-t pg-num"
  };
  const _hoisted_12$1 = ["aria-label", "onClick"];
  const _hoisted_13$1 = {
    key: 1,
    class: "or-none"
  };
  const _sfc_main$1 = {
    __name: "Orders",
    setup(__props) {
      const A = vue.inject("still");
      const { t } = A;
      const places = vue.computed(() => {
        const list = A.orders.value, out = [], n = A.now.value;
        let waiting = 0;
        for (let i = 0; i < Math.max(A.maxOrders.value, list.length); i++) {
          const o = list[i];
          if (!o) {
            out.push({ key: "e" + i });
            continue;
          }
          const started = o.startAt != null && o.startAt <= n;
          const st = o.full || started && o.readyAt <= n ? "done" : started ? "run" : "wait";
          if (st === "wait") waiting++;
          const p = st === "done" ? 1 : st === "run" ? (n - o.startAt) / Math.max(1, o.readyAt - o.startAt) : 0;
          const pur = o.purity == null ? null : Math.round(Number(o.purity) * 100);
          out.push({
            key: "o" + o.id,
            o,
            st,
            p,
            pur,
            time: st === "done" ? t("done") : st === "run" || o.readyAt != null ? A.time(o.readyAt - n) : "",
            tag: o.full ? t("order_full") : st === "run" ? t("order_running") : st === "done" ? t("done") : waiting === 1 ? t("next") : t("order_queued"),
            extra: o.most > 0 ? { n: Number(o.extra) || 0, most: Number(o.most) } : null
          });
        }
        return out;
      });
      const fast = vue.computed(() => A.work.on && A.work.speed > 1.005);
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$1, [
          vue.createElementVNode("div", _hoisted_2$1, [
            vue.createElementVNode(
              "h3",
              null,
              vue.toDisplayString(vue.unref(t)("orders")),
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "span",
              _hoisted_3$1,
              vue.toDisplayString(vue.unref(t)("count", vue.unref(A).orders.value.length, vue.unref(A).maxOrders.value)),
              1
              /* TEXT */
            )
          ]),
          vue.createElementVNode(
            "div",
            {
              class: vue.normalizeClass(["or-row", { "is-many": places.value.length > 3 }])
            },
            [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(places.value, (x) => {
                  return vue.openBlock(), vue.createElementBlock("div", {
                    key: x.key,
                    class: vue.normalizeClass(["or-c", [x.o ? "is-" + x.st : "is-free", { "is-fast": x.st === "run" && fast.value }]]),
                    "data-order": x.o && x.o.id,
                    "data-tip": x.o && "order|" + x.o.id
                  }, [
                    x.o ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        x.st !== "wait" ? (vue.openBlock(), vue.createElementBlock(
                          "i",
                          {
                            key: 0,
                            class: "or-fill",
                            style: vue.normalizeStyle({ transform: `scaleX(${Math.max(0, Math.min(1, x.p)).toFixed(4)})` })
                          },
                          null,
                          4
                          /* STYLE */
                        )) : vue.createCommentVNode("v-if", true),
                        vue.createElementVNode("span", _hoisted_5$1, [
                          vue.unref(A).ico(x.o.item) ? (vue.openBlock(), vue.createElementBlock("img", {
                            key: 0,
                            src: vue.unref(A).ico(x.o.item),
                            alt: ""
                          }, null, 8, _hoisted_6$1)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_7$1))
                        ]),
                        vue.createElementVNode("span", _hoisted_8$1, [
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(x.o.label),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("span", _hoisted_9$1, [
                            vue.createElementVNode(
                              "em",
                              _hoisted_10$1,
                              "×" + vue.toDisplayString(x.o.qty),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "u",
                              null,
                              vue.toDisplayString(x.tag),
                              1
                              /* TEXT */
                            )
                          ])
                        ]),
                        x.pur != null && x.st !== "wait" ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          {
                            key: 1,
                            class: vue.normalizeClass(["or-p pg-num", { "is-poor": x.extra && !x.extra.n }])
                          },
                          [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(t)("kept", x.pur)),
                              1
                              /* TEXT */
                            ),
                            x.extra ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                vue.createTextVNode(
                                  " · +" + vue.toDisplayString(x.extra.n) + "/" + vue.toDisplayString(x.extra.most),
                                  1
                                  /* TEXT */
                                )
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : vue.createCommentVNode("v-if", true)
                          ],
                          2
                          /* CLASS */
                        )) : vue.createCommentVNode("v-if", true),
                        x.st !== "done" && x.time ? (vue.openBlock(), vue.createElementBlock(
                          "span",
                          _hoisted_11$1,
                          vue.toDisplayString(x.time),
                          1
                          /* TEXT */
                        )) : vue.createCommentVNode("v-if", true),
                        x.st === "wait" ? (vue.openBlock(), vue.createElementBlock("button", {
                          key: 3,
                          class: "or-x",
                          "data-tip": "cancel|",
                          "aria-label": vue.unref(t)("cancel"),
                          onClick: ($event) => vue.unref(A).cancel(x.o)
                        }, _cache[0] || (_cache[0] = [
                          vue.createElementVNode(
                            "svg",
                            { viewBox: "0 0 24 24" },
                            [
                              vue.createElementVNode("path", { d: "M6 6L18 18M18 6L6 18" })
                            ],
                            -1
                            /* HOISTED */
                          )
                        ]), 8, _hoisted_12$1)) : vue.createCommentVNode("v-if", true)
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : (vue.openBlock(), vue.createElementBlock(
                      "span",
                      _hoisted_13$1,
                      vue.toDisplayString(vue.unref(t)("free")),
                      1
                      /* TEXT */
                    ))
                  ], 10, _hoisted_4$1);
                }),
                128
                /* KEYED_FRAGMENT */
              ))
            ],
            2
            /* CLASS */
          )
        ]);
      };
    }
  };
  const _hoisted_1 = { class: "sx-panel sx-head" };
  const _hoisted_2 = { class: "sx-key" };
  const _hoisted_3 = ["aria-label"];
  const _hoisted_4 = { class: "sx-panel sx-centre" };
  const _hoisted_5 = {
    key: 0,
    class: "sx-ico"
  };
  const _hoisted_6 = ["src"];
  const _hoisted_7 = {
    key: 1,
    class: "sx-none"
  };
  const _hoisted_8 = { class: "sx-tip-t" };
  const _hoisted_9 = {
    key: 0,
    class: "sx-tip-l"
  };
  const _hoisted_10 = { key: 1 };
  const _hoisted_11 = {
    key: 2,
    class: "sx-tip-k"
  };
  const _hoisted_12 = {
    key: 1,
    class: "sx-tip-in is-how"
  };
  const _hoisted_13 = { class: "sx-tip-how" };
  const _hoisted_14 = { class: "sx-slip-h" };
  const _hoisted_15 = { class: "pg-num" };
  const _hoisted_16 = { class: "sx-step" };
  const _hoisted_17 = ["disabled"];
  const _hoisted_18 = { class: "pg-num" };
  const _hoisted_19 = ["disabled"];
  const _hoisted_20 = { class: "sx-slip-q" };
  const STEP = 0.05, COOL = 0.04, COOL_END = 0.065, MAXSPEED = 1.75;
  const _sfc_main = {
    __name: "App",
    setup(__props) {
      const open = vue.ref(false);
      const onSet = vue.ref(false);
      const view = vue.ref(null);
      const S = vue.ref({ ...DEFAULTS });
      const now = vue.ref(0);
      let offset = 0;
      const nowS = () => (Date.now() + offset) / 1e3;
      function t(key, ...a) {
        let i = 0;
        const s = S.value["still_" + key];
        return String(s == null ? key : s).replace(/%%|%s/g, (m) => m === "%%" ? "%" : String(a[i++] ?? ""));
      }
      let home2 = "";
      function post(name, data) {
        const res = home2 || ui.resource();
        return fetch(`https://${res}/${name}`, { method: "POST", headers: { "Content-Type": "application/json; charset=UTF-8" }, body: JSON.stringify(data || {}) }).then((r) => r.text()).catch(() => null);
      }
      const root = vue.ref(null), screen = vue.ref(null), flyLayer = vue.ref(null), stage = vue.ref(null);
      const ui$1 = vue.reactive({ sel: null, times: {}, slip: null });
      const note = vue.reactive({ kind: "info", text: "", n: 0, on: false });
      const landed = vue.reactive({});
      const SC = vue.ref(1);
      const at0 = vue.reactive({ left: 0, top: 0 });
      function fit() {
        SC.value = Math.min(window.innerWidth / 1920, window.innerHeight / 1080);
        at0.left = (window.innerWidth - 1920 * SC.value) / 2;
        at0.top = (window.innerHeight - 1080 * SC.value) / 2;
      }
      window.addEventListener("resize", fit);
      function pt(el, fx = 0.5, fy = 0.5) {
        if (!el || !screen.value) return { x: 926, y: 420 };
        const r = el.getBoundingClientRect(), b = screen.value.getBoundingClientRect(), k = b.width / 1920 || 1;
        return { x: (r.left - b.left + r.width * fx) / k, y: (r.top - b.top + r.height * fy) / k };
      }
      const q = (sel2) => root.value && root.value.querySelector(sel2);
      const cssq = (s) => String(s).replace(/["\\]/g, "\\$&");
      function time(sec) {
        const s = Math.max(0, Math.ceil(Number(sec) || 0));
        return s < 60 ? t("time_s", s) : s < 3600 ? t("time_ms", Math.floor(s / 60), s % 60) : t("time_hm", Math.floor(s / 3600), Math.floor(s / 60) % 60);
      }
      const sum = (list, item) => (list || []).reduce((n, e) => e.item === item ? n + (Number(e.qty) || 0) : n, 0);
      const inCellar = (item) => sum(view.value && view.value.cellar, item);
      const inBags = (item) => sum(view.value && view.value.bags, item);
      const recipes = vue.computed(() => view.value && view.value.recipes || []);
      const maxBatches = vue.computed(() => Math.max(1, Number(view.value && view.value.maxBatches) || 50));
      const haveOf = (ing) => ing.have != null ? Number(ing.have) || 0 : [ing, ...ing.alts || []].reduce((n, a) => n + inCellar(a.item), 0);
      const needOf = (ing, times2) => Math.max(1, Number(ing.qty) || 1) * (ing.tool ? 1 : times2);
      function most(r) {
        const ings = r.ingredients || [];
        let m = maxBatches.value;
        for (const i of ings) {
          const have = haveOf(i), per = Math.max(1, Number(i.qty) || 1);
          m = Math.min(m, i.tool ? have >= per ? m : 0 : Math.floor(have / per));
        }
        const fits = (n) => {
          const use = {};
          for (const i of ings) if (!(i.alts && i.alts.length)) use[i.item] = (use[i.item] || 0) + needOf(i, n);
          return Object.keys(use).every((k) => inCellar(k) >= use[k] || ings.some((i) => i.item === k && i.have != null && i.have >= use[k]));
        };
        while (m > 0 && !fits(m)) m--;
        return Math.max(0, m);
      }
      const mosts = vue.computed(() => {
        const o = {};
        for (const r of recipes.value) o[r.id] = most(r);
        return o;
      });
      const labelOf = (item) => {
        const v = view.value || {};
        for (const e of [...v.cellar || [], ...v.bags || []]) if (e.item === item) return e.label;
        for (const r of recipes.value) {
          if (r.item === item) return r.label;
          for (const i of r.ingredients || []) if (i.item === item) return i.label;
        }
        return item;
      };
      const base = vue.ref("");
      const photo = vue.reactive({});
      function ico(item) {
        if (base.value && !photo[item]) {
          photo[item] = "ask";
          const im = new Image();
          im.onload = () => {
            photo[item] = "ok";
          };
          im.onerror = () => {
            photo[item] = "no";
          };
          im.src = base.value + item + ".png";
        }
        return base.value && photo[item] !== "no" ? base.value + item + ".png" : "";
      }
      const sel = vue.computed(() => recipes.value.find((r) => r.id === ui$1.sel) || null);
      const maxOrders = vue.computed(() => Math.max(1, Number(view.value && view.value.maxOrders) || 3));
      const startOf = (o) => o.startAt == null ? Infinity : Number(o.startAt);
      const orders = vue.computed(() => (view.value && view.value.orders || []).slice().sort((a, b) => startOf(a) - startOf(b) || (Number(a.readyAt) || Infinity) - (Number(b.readyAt) || Infinity) || (a.id > b.id ? 1 : -1)));
      const full = vue.computed(() => orders.value.length >= maxOrders.value);
      const times = vue.computed(() => {
        const r = sel.value;
        return r ? Math.max(1, Math.min(Math.max(1, mosts.value[r.id] || 0), ui$1.times[r.id] || 1)) : 1;
      });
      function setTimes(n) {
        const r = sel.value;
        if (r) ui$1.times[r.id] = Math.max(1, Math.min(Math.max(1, mosts.value[r.id] || 0), n));
      }
      const go = vue.computed(() => {
        const r = sel.value;
        if (!r) return { ok: false, why: t("choose") };
        if (!r.allowed) return { ok: false, why: r.why || t("locked"), bad: true };
        if (!mosts.value[r.id]) return { ok: false, why: t("not_enough"), bad: true };
        if (full.value) return { ok: false, why: t("too_many", maxOrders.value), bad: true };
        return { ok: true, why: r.stranger ? t("stranger") : t("make_hint"), warn: !!r.stranger };
      });
      const needed = vue.computed(() => {
        const o = {}, r = sel.value;
        if (r && r.allowed) for (const i of r.ingredients || []) for (const a of [i, ...i.alts || []]) o[a.item] = Math.max(o[a.item] || 0, needOf(i, times.value));
        return o;
      });
      let noteT = 0, plainT = 0;
      const plain = vue.reactive({ kind: "info", text: "", on: false });
      const kindOf = (k) => ["success", "error", "warning", "info"].includes(k) ? k : "info";
      function sayPlain(kind, text) {
        if (!text) return;
        clearTimeout(plainT);
        Object.assign(plain, { kind: kindOf(kind), text: String(text), on: true });
        plainT = setTimeout(() => {
          plain.on = false;
        }, 5500);
      }
      function say(kind, text) {
        if (!text) return;
        clearTimeout(noteT);
        Object.assign(note, { kind: kindOf(kind), text: String(text), n: note.n + 1, on: true });
        noteT = setTimeout(() => {
          note.on = false;
        }, note.kind === "error" || note.kind === "warning" ? 6500 : 4500);
      }
      let timers = [], flights = [];
      const later = (ms, fn) => {
        const id = setTimeout(() => {
          timers = timers.filter((x) => x !== id);
          fn();
        }, ms);
        timers.push(id);
        return id;
      };
      function fly(a, b, item, o = {}) {
        const layer = flyLayer.value, src = ico(item);
        if (!layer || !src) {
          if (o.land) o.land();
          return;
        }
        const size = o.size || 56, lift = o.lift == null ? 140 : o.lift;
        const el = document.createElement("div");
        el.className = "sx-flyer";
        el.style.width = el.style.height = size + "px";
        el.style.margin = `${-size / 2}px 0 0 ${-size / 2}px`;
        const im = document.createElement("img");
        im.src = src;
        im.alt = "";
        el.appendChild(im);
        layer.appendChild(el);
        const c = { x: (a.x + b.x) / 2, y: Math.min(a.y, b.y) - lift }, kf = [];
        for (let n = 0; n <= 18; n++) {
          const e = n / 18, k = e < 0.5 ? 2 * e * e : 1 - Math.pow(-2 * e + 2, 2) / 2;
          const x = (1 - k) * (1 - k) * a.x + 2 * (1 - k) * k * c.x + k * k * b.x, y = (1 - k) * (1 - k) * a.y + 2 * (1 - k) * k * c.y + k * k * b.y;
          kf.push({ transform: `translate(${x.toFixed(1)}px,${y.toFixed(1)}px) rotate(${((o.spin || 0) * k).toFixed(1)}deg) scale(${(1 - k * (o.shrink || 0)).toFixed(3)})`, opacity: n === 18 && o.fade ? 0 : 1 });
        }
        const f = { done: false };
        const end = () => {
          if (f.done) return;
          f.done = true;
          el.remove();
          flights = flights.filter((x) => x !== f);
          if (o.land) o.land();
        };
        f.end = () => {
          f.anim.cancel();
          end();
        };
        f.anim = el.animate(kf, { duration: o.dur || 620, delay: o.delay || 0, fill: "both" });
        f.anim.onfinish = end;
        flights.push(f);
      }
      function skip() {
        flights.slice().forEach((f) => f.end());
      }
      function receive(item) {
        landed[item] = false;
        requestAnimationFrame(() => {
          landed[item] = true;
          later(700, () => {
            delete landed[item];
          });
        });
      }
      const work = vue.reactive({ on: false, wait: false, heat: 0, at: 0, lo: 0.45, hi: 0.78, cool: COOL, step: STEP, max: MAXSPEED, cur: 0, state: "cold", speed: 1, spout: "pail", drip: "none", temp: 0, progress: 0 });
      let holdTo = 0, sent = 0, coming = [], knock = null, knocked = 0, gain = 0;
      let coolSeen = 0, lastSrv = null, spoutWant = null, spoutAt = 0;
      const srvReady = /* @__PURE__ */ new Map();
      const num = (v, d) => {
        const n = Number(v);
        return Number.isFinite(n) ? n : d;
      };
      const c01 = (v) => Math.max(0, Math.min(1, v));
      const heatAt = (ms) => work.on ? c01(work.heat - work.cool * Math.max(0, ms - Math.max(work.at, holdTo)) / 1e3) : 0;
      const stateAt = (h) => h < work.lo - 5e-4 ? "cold" : h > work.hi ? "over" : "good";
      function setWork(w) {
        work.on = !!w;
        if (!w) {
          work.heat = work.cur = 0;
          work.speed = 1;
          work.state = "cold";
          work.drip = "none";
          coming = [];
          knock = null;
          holdTo = 0;
          lastSrv = null;
          spoutWant = null;
          return;
        }
        const ms = Date.now();
        work.lo = num(w.lo, 0.45);
        work.hi = num(w.hi, 0.78);
        work.step = num(w.step, STEP);
        work.progress = c01(num(w.progress, 0));
        work.temp = c01(num(w.temp, 0));
        work.drip = ["thin", "clear", "oily"].includes(w.drip) ? w.drip : "none";
        if (num(w.speed, 1) > 1.001) work.max = num(w.max, num(w.speed, MAXSPEED));
        else if (w.max != null) work.max = Math.max(1, num(w.max, MAXSPEED));
        let heat = num(w.heat, 0);
        const quiet = !coming.length && lastSrv && lastSrv.sent === sent && !lastSrv.knock && !w.knock;
        if (quiet) {
          const dt = (ms - lastSrv.ms) / 1e3, drop = (lastSrv.heat - heat) / Math.max(1e-3, dt);
          if (dt > 0.4 && dt < 3 && drop > 4e-3 && drop < 0.4) coolSeen = coolSeen ? coolSeen * 0.6 + drop * 0.4 : drop;
        }
        work.cool = w.cool != null ? Math.max(0, num(w.cool, COOL)) : coolSeen || COOL + (COOL_END - COOL) * work.progress;
        const held = quiet && Math.abs(lastSrv.heat - heat) < 5e-4 && heat > 0;
        lastSrv = { heat, ms, sent, knock: !!w.knock };
        coming = coming.filter((p) => p.n > num(w.ack, 0) && ms - p.at < 1e3);
        const k = w.knock;
        if (k && k.id === knocked) {
          heat += num(k.by, 0);
          knock = null;
        } else {
          if (k && knock && k.id > knock.id) {
            knocked = knock.id;
            if (stage.value) stage.value.knock(knock.by);
          }
          knock = k ? { id: k.id, at: ms + num(k.ms, 0), by: num(k.by, 0) } : null;
        }
        for (const p of coming) heat = c01(heat + p.dir * work.step);
        work.heat = c01(heat);
        work.at = ms;
        holdTo = coming.length ? 0 : w.hold != null ? ms + num(w.hold, 0) : held ? ms + 1100 : 0;
        const sp = w.spout === "jug" ? "jug" : "pail";
        if (spoutWant && sp !== spoutWant && ms - spoutAt < 900) work.spout = spoutWant;
        else {
          if (spoutWant && sp !== spoutWant && stage.value) stage.value.swing(sp, true);
          spoutWant = null;
          work.spout = sp;
        }
        gauge();
      }
      function gauge() {
        if (!work.on) return;
        const ms = Date.now();
        if (knock && ms >= knock.at) {
          const h = heatAt(knock.at), k = knock;
          knock = null;
          knocked = k.id;
          if (h > 0) {
            work.heat = c01(h + k.by);
            work.at = k.at;
            holdTo = 0;
            if (running.value && stage.value) stage.value.knock(k.by);
          }
        }
        work.cur = heatAt(ms);
        work.state = stateAt(work.cur);
        work.wait = holdTo > ms && !coming.length;
        work.speed = running.value && work.state === "good" ? work.max : 1;
      }
      const running = vue.computed(() => orders.value.find((o) => o.startAt != null && o.startAt <= now.value && now.value < o.readyAt) || null);
      function shift(list, d) {
        if (d) {
          for (const o of list) if (o.startAt != null && o.readyAt > now.value) {
            o.readyAt -= d;
            if (o.startAt > now.value) o.startAt -= d;
          }
        }
      }
      function settle(list) {
        let left = 0;
        if (gain > 0) {
          const o = list.find((x) => x.startAt != null && x.readyAt > now.value && srvReady.has(x.id));
          if (o) left = Math.max(0, Math.min(1.5, gain - (srvReady.get(o.id) - o.readyAt)));
        }
        srvReady.clear();
        for (const o of list) if (o.readyAt != null) srvReady.set(o.id, o.readyAt);
        gain = 0;
        if (left > 0) {
          shift(list, left);
          gain = left;
        }
      }
      function workMsg(d) {
        if (!open.value || !view.value) return;
        const had = work.on;
        stampSoft(d.now != null ? d.now : d.work && d.work.now);
        setWork(d.work);
        if (Array.isArray(d.orders)) {
          const ids = (l) => l.map((o) => o.id).join();
          if (ids(d.orders) !== ids(view.value.orders || [])) {
            update({ ...view.value, orders: d.orders, work: d.work, now: d.now || d.work && d.work.now });
            return;
          }
          settle(d.orders);
          view.value.orders = d.orders;
        } else if (had && work.heat <= 0 && gain > 0) {
          shift(view.value.orders || [], -gain);
          gain = 0;
        }
        if (stage.value) stage.value.follow();
      }
      let lastPress = 0;
      function press(dir = 1) {
        if (!work.on || !running.value) {
          if (stage.value) stage.value.nudge();
          return;
        }
        const ms = Date.now();
        if (ms - lastPress < 35) return;
        lastPress = ms;
        sent++;
        coming.push({ n: sent, dir, at: ms });
        work.heat = c01(heatAt(ms) + dir * work.step);
        work.at = ms;
        holdTo = 0;
        gauge();
        post("stillPress", { dir, n: sent });
        if (stage.value) stage.value.press(dir);
      }
      function swing() {
        if (!work.on || !running.value) {
          if (stage.value) stage.value.nudge();
          return;
        }
        const to = work.spout === "jug" ? "pail" : "jug";
        spoutWant = to;
        spoutAt = Date.now();
        work.spout = to;
        post("stillSpout", { to });
        if (stage.value) stage.value.swing(to);
      }
      let tickT = 0, gaugeT = 0, lastTick = 0;
      function tick() {
        now.value = nowS();
        if (!open.value) return;
        const n = Date.now(), dt = lastTick ? Math.min(1, (n - lastTick) / 1e3) : 0;
        lastTick = n;
        if (work.on) {
          gauge();
          const r = running.value;
          if (r && work.speed > 1 && dt > 0) {
            const d = Math.min((work.speed - 1) * dt, Math.max(0, r.readyAt - now.value));
            shift(view.value.orders || [], d);
            gain += d;
          }
        }
        if (stage.value) stage.value.follow();
      }
      let pending = [];
      const other = (side) => side === "cellar" ? "bags" : "cellar";
      function move(from, e, qty) {
        if (!e || !(qty >= 1)) return;
        const el = q(`[data-side="${from}"][data-item="${cssq(e.item)}"]`);
        pending = [{ from, item: e.item, p: pt(el, 0.5, 0.4), was: from === "cellar" ? inBags(e.item) : inCellar(e.item) }];
        post("stillMove", { from, item: e.item, qty: Math.floor(qty) });
      }
      function landMove() {
        const list = pending;
        pending = [];
        let first = true;
        for (const m of list) {
          const to = other(m.from);
          if ((to === "cellar" ? inCellar(m.item) : inBags(m.item)) <= m.was) continue;
          const el = q(`[data-side="${to}"][data-item="${cssq(m.item)}"]`);
          if (!el) continue;
          if (first && el.scrollIntoView) el.scrollIntoView({ block: "nearest" });
          const loud = first;
          first = false;
          fly(m.p, pt(el, 0.5, 0.4), m.item, { dur: 420, lift: 70, size: 64, land: () => {
            receive(m.item);
            if (loud) sound.knock();
          } });
        }
      }
      const usedBy = vue.computed(() => {
        const o = {};
        for (const r of recipes.value) for (const i of r.ingredients || []) {
          o[i.item] = o[i.item] || [];
          if (!o[i.item].includes(r.label)) o[i.item].push(r.label);
        }
        return o;
      });
      function stock() {
        closeSlip();
        pending = (view.value && view.value.bags || []).filter((e) => usedBy.value[e.item]).map((e) => ({ from: "bags", item: e.item, p: pt(q(`[data-side="bags"][data-item="${cssq(e.item)}"]`), 0.5, 0.4), was: inCellar(e.item) }));
        post("stillStock", {});
      }
      function pick(side, e, ev) {
        const all = Math.max(1, Number(e.qty) || 1);
        if (ev && ev.shiftKey) {
          closeSlip();
          move(side, e, all);
          return;
        }
        if (ui$1.slip && ui$1.slip.side === side && ui$1.slip.entry.item === e.item) {
          closeSlip();
          return;
        }
        const p = pt(ev && ev.currentTarget, 1, 0), want = side === "bags" && needed.value[e.item] ? Math.min(all, Math.max(1, needed.value[e.item] - inCellar(e.item))) : all;
        ui$1.slip = { side, entry: e, all, val: want, x: Math.min(p.x + 10, 560), y: Math.max(100, Math.min(p.y - 10, 1080 - 290)) };
      }
      function closeSlip() {
        ui$1.slip = null;
      }
      function slipSet(n) {
        if (ui$1.slip) ui$1.slip.val = Math.max(1, Math.min(ui$1.slip.all, Math.round(n)));
      }
      function slipGo() {
        const s = ui$1.slip;
        if (!s) return;
        closeSlip();
        move(s.side, s.entry, s.val);
      }
      function order() {
        const r = sel.value;
        if (r && go.value.ok) {
          closeSlip();
          post("stillOrder", { recipe: r.id, times: times.value });
        }
      }
      function cancel(o) {
        closeSlip();
        post("stillCancel", { id: o.id });
      }
      function close() {
        closeSlip();
        post("stillClose", {});
      }
      const tipKey = vue.ref(null);
      function over(e) {
        const el = e.target && e.target.closest ? e.target.closest("[data-tip]") : null, k = el ? el.dataset.tip : null;
        if (k !== tipKey.value) tipKey.value = k;
      }
      const tip = vue.computed(() => {
        const k = tipKey.value;
        if (!k) return null;
        const [kind, a = "", b = ""] = k.split("|");
        if (kind === "cellar" || kind === "bags") {
          const v = view.value || {}, e = (v[kind] || []).find((x) => x.item === a);
          if (!e) return null;
          const n = [t(kind === "cellar" ? "tip_cellar" : "tip_bags", e.qty)], u = usedBy.value[a], o = kind === "cellar" ? inBags(a) : inCellar(a);
          if (o) n.push(t(kind === "cellar" ? "tip_bags" : "tip_cellar", o));
          return { item: a, title: e.label, line: n.join(". "), more: u ? t("tip_used", u.slice(0, 4).join(", ") + (u.length > 4 ? "..." : "")) : "", keys: t(kind === "cellar" ? "tip_take" : "tip_put") };
        }
        if (kind === "ing") {
          const r = recipes.value.find((x) => x.id === a), i = r && (r.ingredients || [])[Number(b)];
          if (!i) return null;
          const need = needOf(i, ui$1.sel === a ? times.value : 1), have = haveOf(i), bag = inBags(i.item);
          const more = [i.alts && i.alts.length ? t("tip_any", [i, ...i.alts].map((x) => x.label).join(", ")) : "", i.tool ? t("tip_tool") : ""].filter(Boolean).join(". ");
          return { item: i.item, title: i.label, line: t("tip_cellar", have) + (have < need ? " (" + t("short", need - have) + ")" : "") + (bag ? ". " + t("tip_bags", bag) : ""), warn: have < need, more };
        }
        if (kind === "rec") {
          const r = recipes.value.find((x) => x.id === a);
          return r && { item: r.item, title: r.label, line: r.allowed ? t("makes") + " " + r.qty + ". " + t("run_time", time(r.seconds)) : r.why || t("locked"), warn: !r.allowed, more: r.stranger ? t("stranger_note") : r.desc || "" };
        }
        if (kind === "order") {
          const o = orders.value.find((x) => String(x.id) === a);
          if (!o) return null;
          const run = o.startAt != null && o.startAt <= now.value;
          return { item: o.item, title: o.label, line: o.full ? t("order_full") : run ? t("ready_in", time(o.readyAt - now.value)) : t("tip_queued"), more: o.purity != null ? t("kept", Math.round(o.purity * 100)) : "" };
        }
        const lines = { fire: ["fire", "fire_help"], spout: ["spout", "parts_help"], purity: ["purity", "tip_purity"], drip: ["drip", "parts_help"], stock: ["stock", "tip_stock"], cancel: ["cancel", "tip_cancel"], cellarh: ["cellar", "cellar_hint"], bagsh: ["bags", "bags_hint"] }[kind];
        return lines ? { title: t(lines[0]), line: "", more: t(lines[1]) } : null;
      });
      function stamp(v) {
        offset = (num(v.now, 0) || Date.now() / 1e3) * 1e3 - Date.now();
        now.value = nowS();
      }
      function stampSoft(n) {
        n = num(n, 0);
        const cur = nowS();
        if (n && (cur < n - 0.25 || cur > n + 1.5)) {
          offset = n * 1e3 - Date.now();
          now.value = nowS();
        }
      }
      function clearAll() {
        timers.forEach(clearTimeout);
        timers = [];
        flights.slice().forEach((f) => {
          f.done = true;
          f.anim.cancel();
        });
        flights = [];
        if (flyLayer.value) flyLayer.value.textContent = "";
        clearTimeout(noteT);
        pending = [];
        note.on = false;
        tipKey.value = null;
        ui$1.slip = null;
      }
      function strings(given) {
        const out = { ...DEFAULTS };
        for (const [k, v] of Object.entries(given || {})) if (typeof v === "string") out[k.startsWith("still_") ? k : "still_" + k] = v;
        return out;
      }
      function show(d) {
        if (!d || !d.view) return;
        clearAll();
        base.value = typeof d.imageBase === "string" ? d.imageBase : "";
        for (const k of Object.keys(photo)) if (photo[k] === "no") delete photo[k];
        home2 = typeof d.resource === "string" ? d.resource : "";
        setHome(home2 || ui.resource());
        setSound(d.sound);
        S.value = strings(d.strings);
        view.value = d.view;
        onSet.value = d.set === "on" ? true : d.set === "wait" ? "wait" : false;
        stamp(d.view);
        gain = 0;
        lastTick = 0;
        srvReady.clear();
        for (const o of d.view.orders || []) if (o.readyAt != null) srvReady.set(o.id, o.readyAt);
        coming = [];
        knock = null;
        knocked = 0;
        coolSeen = 0;
        lastSrv = null;
        spoutWant = null;
        sent = 0;
        setWork(d.view.work);
        if (!recipes.value.some((r) => r.id === ui$1.sel)) {
          const can = (x) => x.allowed && mosts.value[x.id] > 0;
          const r = recipes.value.find(can) || recipes.value.find((x) => x.allowed) || recipes.value[0];
          ui$1.sel = r ? r.id : null;
        }
        fit();
        clearTimeout(plainT);
        plain.on = false;
        open.value = true;
        clearInterval(tickT);
        tickT = setInterval(tick, 100);
        clearInterval(gaugeT);
        gaugeT = setInterval(gauge, 33);
        try {
          window.focus();
        } catch (e) {
        }
        vue.nextTick(() => {
          if (stage.value) stage.value.follow();
        });
      }
      async function update(v) {
        if (!open.value || !v) return;
        const before = view.value && view.value.orders || [], had = new Set(before.map((o) => o.id)), has2 = new Set((v.orders || []).map((o) => o.id));
        const added = (v.orders || []).filter((o) => !had.has(o.id)), gone2 = before.filter((o) => !has2.has(o.id));
        const from = /* @__PURE__ */ new Map();
        for (const o of added) {
          const r = recipes.value.find((x) => x.id === o.recipe) || recipes.value.find((x) => x.item === o.item);
          from.set(o.id, (r && r.ingredients || []).map((i) => {
            const el = q(`[data-side="cellar"][data-item="${cssq(i.item)}"]`), box = q(".cl-grid");
            let p = pt(el || box, 0.5, 0.4);
            if (el && box) {
              const lo = pt(box, 0, 0).y, hi = pt(box, 0, 1).y;
              p = { x: p.x, y: Math.max(lo, Math.min(hi, p.y)) };
            }
            return { item: i.item, p };
          }));
        }
        stampSoft(v.now);
        const was = running.value && running.value.id;
        const orderEls = new Map(gone2.map((o) => [o.id, pt(q(`[data-order="${cssq(o.id)}"]`))]));
        settle(v.orders || []);
        view.value = v;
        setWork(v.work);
        if (ui$1.slip) {
          const e = (v[ui$1.slip.side] || []).find((x) => x.item === ui$1.slip.entry.item);
          if (e) {
            ui$1.slip.entry = e;
            ui$1.slip.all = Number(e.qty) || 1;
            slipSet(ui$1.slip.val);
          } else closeSlip();
        }
        await vue.nextTick();
        landMove();
        for (const o of gone2) finish(o, orderEls.get(o.id), o.id === was);
        for (const o of added) begin(o, from.get(o.id) || []);
        if (stage.value) stage.value.follow();
      }
      function begin(o, from) {
        const st = stage.value, hot = running.value && running.value.id === o.id;
        const to = hot && st ? st.mouth() : pt(q(`[data-order="${cssq(o.id)}"]`));
        from.forEach((f, i) => fly(f.p, to, f.item, { dur: hot ? 620 : 420, delay: i * (hot ? 140 : 60), lift: hot ? 160 : 90, size: hot ? 66 : 58, shrink: 0.45, spin: hot ? 40 : 0, fade: true, land: i ? null : sound.knock }));
      }
      function finish(o, place, wasRunning) {
        if (o.startAt == null || o.startAt > now.value + 1) return;
        const st = stage.value, a = wasRunning && st ? st.jugAt() : place;
        const el = q(`[data-side="cellar"][data-item="${cssq(o.item)}"]`);
        if (el && el.scrollIntoView) el.scrollIntoView({ block: "nearest" });
        fly(a, pt(el || q(".cl-grid"), 0.5, 0.4), o.item, { dur: 760, lift: 140, size: 92, shrink: 0.25, land: () => {
          receive(o.item);
          if (wasRunning) sound.done();
          else sound.knock();
        } });
      }
      function hide() {
        silence();
        clearAll();
        clearInterval(tickT);
        clearInterval(gaugeT);
        if (stage.value) stage.value.halt();
        open.value = false;
        view.value = null;
        setWork(null);
      }
      ui.onMessage({
        stillShow: show,
        stillSet: (d) => {
          onSet.value = !!(d && d.on);
        },
        stillView: (d) => update(d.view),
        stillSay: (d) => {
          (open.value ? say : sayPlain)(d.kind, d.text);
        },
        stillWork: workMsg,
        stillHide: hide
      });
      const typing = () => {
        const a = document.activeElement;
        return !!a && (a.tagName === "INPUT" || a.tagName === "TEXTAREA" || a.isContentEditable);
      };
      function workKey(fn) {
        return (e) => {
          if (!open.value || typing() || e.ctrlKey || e.altKey || e.metaKey) return;
          e.preventDefault();
          if (e.repeat) return;
          unlock();
          const a = document.activeElement;
          if (a && a !== document.body && a.blur) a.blur();
          fn();
        };
      }
      const stoke = workKey(() => press(1)), turn = workKey(swing);
      for (const k of ["e", "E", " "]) ui.onKey(k, stoke);
      for (const k of ["q", "Q", "Tab"]) ui.onKey(k, turn);
      ui.onKey("Enter", () => {
        if (open.value && ui$1.slip) slipGo();
      });
      function escape(e) {
        if (!open.value) return;
        e.preventDefault();
        if (ui$1.slip) closeSlip();
        else close();
      }
      ui.onKey("Escape", escape);
      ui.onKey("Backspace", (e) => {
        if (!typing()) escape(e);
      });
      function down(e) {
        unlock();
        if (flights.length) skip();
        if (ui$1.slip && !e.target.closest(".sx-slip") && !e.target.closest("[data-side]")) closeSlip();
      }
      vue.onBeforeUnmount(() => {
        window.removeEventListener("resize", fit);
        clearInterval(tickT);
        clearInterval(gaugeT);
        clearTimeout(plainT);
        clearAll();
        silence();
      });
      vue.provide("still", {
        S,
        t,
        view,
        now,
        ui: ui$1,
        SC,
        time,
        ico,
        labelOf,
        inCellar,
        inBags,
        haveOf,
        needOf,
        recipes,
        mosts,
        sel,
        times,
        setTimes,
        go,
        needed,
        orders,
        maxOrders,
        full,
        running,
        work,
        press,
        swing,
        note,
        landed,
        stock,
        pick,
        order,
        cancel,
        later,
        usedBy
      });
      return (_ctx, _cache) => {
        const _component_PgHud = vue.resolveComponent("PgHud");
        return vue.openBlock(), vue.createElementBlock(
          vue.Fragment,
          null,
          [
            vue.createVNode(_component_PgHud, {
              place: "top",
              show: plain.on && !open.value
            }, {
              default: vue.withCtx(() => [
                vue.createElementVNode(
                  "p",
                  {
                    class: vue.normalizeClass(["sx-plain", "is-" + plain.kind])
                  },
                  [
                    _cache[7] || (_cache[7] = vue.createElementVNode(
                      "i",
                      null,
                      null,
                      -1
                      /* HOISTED */
                    )),
                    vue.createTextVNode(
                      vue.toDisplayString(plain.text),
                      1
                      /* TEXT */
                    )
                  ],
                  2
                  /* CLASS */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["show"]),
            open.value && view.value ? (vue.openBlock(), vue.createElementBlock(
              "div",
              {
                key: 0,
                ref_key: "root",
                ref: root,
                class: vue.normalizeClass(["sx", { "is-set": onSet.value === true, "is-wait": onSet.value === "wait" }]),
                onPointerdownCapture: down,
                onPointerover: over,
                onPointerleave: _cache[6] || (_cache[6] = ($event) => tipKey.value = null)
              },
              [
                vue.createElementVNode(
                  "div",
                  {
                    ref_key: "screen",
                    ref: screen,
                    class: "sx-screen",
                    style: vue.normalizeStyle({ transform: `scale(${SC.value})`, left: at0.left + "px", top: at0.top + "px" })
                  },
                  [
                    vue.createElementVNode("header", _hoisted_1, [
                      _cache[9] || (_cache[9] = vue.createStaticVNode('<i class="sx-mark" aria-hidden="true"><svg viewBox="0 0 40 40"><path class="m-a" d="M9 33C6 25 7 17 14 13H26C33 17 34 25 31 33Z"></path><path class="m-b" d="M17 13V8H23V13M23 9C30 7 33 10 35 16V24"></path><path class="m-c" d="M14 36C16 33 18 33 20 36C22 33 24 33 26 36"></path></svg></i>', 1)),
                      vue.createElementVNode(
                        "h1",
                        null,
                        vue.toDisplayString(view.value.still && view.value.still.label || t("title")),
                        1
                        /* TEXT */
                      ),
                      _cache[10] || (_cache[10] = vue.createElementVNode(
                        "span",
                        { class: "sx-sp" },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode(
                        "kbd",
                        _hoisted_2,
                        vue.toDisplayString(t("key_close")),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("button", {
                        class: "sx-close",
                        "aria-label": t("close"),
                        onClick: close
                      }, _cache[8] || (_cache[8] = [
                        vue.createElementVNode(
                          "svg",
                          { viewBox: "0 0 40 40" },
                          [
                            vue.createElementVNode("path", { d: "M12 12L28 28M28 12L12 28" })
                          ],
                          -1
                          /* HOISTED */
                        )
                      ]), 8, _hoisted_3)
                    ]),
                    vue.createVNode(_sfc_main$4),
                    vue.createElementVNode("section", _hoisted_4, [
                      vue.createVNode(
                        _sfc_main$2,
                        {
                          ref_key: "stage",
                          ref: stage
                        },
                        null,
                        512
                        /* NEED_PATCH */
                      ),
                      vue.createVNode(_sfc_main$1)
                    ]),
                    vue.createVNode(_sfc_main$3),
                    vue.createElementVNode(
                      "aside",
                      {
                        class: vue.normalizeClass(["sx-panel sx-tip", { "is-warn": tip.value && tip.value.warn }])
                      },
                      [
                        tip.value ? (vue.openBlock(), vue.createElementBlock("div", {
                          key: tipKey.value,
                          class: "sx-tip-in"
                        }, [
                          tip.value.item ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_5, [
                            ico(tip.value.item) ? (vue.openBlock(), vue.createElementBlock("img", {
                              key: 0,
                              src: ico(tip.value.item),
                              alt: ""
                            }, null, 8, _hoisted_6)) : (vue.openBlock(), vue.createElementBlock("i", _hoisted_7))
                          ])) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode("div", null, [
                            vue.createElementVNode(
                              "b",
                              _hoisted_8,
                              vue.toDisplayString(tip.value.title),
                              1
                              /* TEXT */
                            ),
                            tip.value.line ? (vue.openBlock(), vue.createElementBlock(
                              "p",
                              _hoisted_9,
                              vue.toDisplayString(tip.value.line),
                              1
                              /* TEXT */
                            )) : vue.createCommentVNode("v-if", true),
                            tip.value.more ? (vue.openBlock(), vue.createElementBlock(
                              "p",
                              _hoisted_10,
                              vue.toDisplayString(tip.value.more),
                              1
                              /* TEXT */
                            )) : vue.createCommentVNode("v-if", true),
                            tip.value.keys ? (vue.openBlock(), vue.createElementBlock(
                              "p",
                              _hoisted_11,
                              vue.toDisplayString(tip.value.keys),
                              1
                              /* TEXT */
                            )) : vue.createCommentVNode("v-if", true)
                          ])
                        ])) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_12, [
                          _cache[11] || (_cache[11] = vue.createElementVNode(
                            "svg",
                            {
                              class: "sx-drop",
                              viewBox: "0 0 40 52",
                              "aria-hidden": "true"
                            },
                            [
                              vue.createElementVNode("path", {
                                class: "d-a",
                                d: "M20 3C30 19 36 27 36 35A16 15 0 0 1 4 35C4 27 10 19 20 3Z"
                              }),
                              vue.createElementVNode("path", {
                                class: "d-b",
                                d: "M11 34A9 9 0 0 0 17 43"
                              })
                            ],
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode(
                            "p",
                            _hoisted_13,
                            vue.toDisplayString(t("parts_help")),
                            1
                            /* TEXT */
                          )
                        ]))
                      ],
                      2
                      /* CLASS */
                    ),
                    vue.createElementVNode(
                      "div",
                      {
                        ref_key: "flyLayer",
                        ref: flyLayer,
                        class: "sx-fly"
                      },
                      null,
                      512
                      /* NEED_PATCH */
                    ),
                    ui$1.slip ? (vue.openBlock(), vue.createElementBlock(
                      "div",
                      {
                        key: ui$1.slip.side + ui$1.slip.entry.item,
                        class: "sx-slip",
                        style: vue.normalizeStyle({ left: ui$1.slip.x + "px", top: ui$1.slip.y + "px" }),
                        onWheel: _cache[5] || (_cache[5] = vue.withModifiers(($event) => slipSet(ui$1.slip.val + ($event.deltaY < 0 ? 1 : -1)), ["prevent"]))
                      },
                      [
                        vue.createElementVNode("div", _hoisted_14, [
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(ui$1.slip.entry.label),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "span",
                            _hoisted_15,
                            vue.toDisplayString(t("of", ui$1.slip.all)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", _hoisted_16, [
                          vue.createElementVNode("button", {
                            disabled: ui$1.slip.val <= 1,
                            "aria-label": "-",
                            onClick: _cache[0] || (_cache[0] = ($event) => slipSet(ui$1.slip.val - ($event.shiftKey ? 5 : 1)))
                          }, _cache[12] || (_cache[12] = [
                            vue.createElementVNode(
                              "svg",
                              { viewBox: "0 0 20 20" },
                              [
                                vue.createElementVNode("path", { d: "M13 4L6 10L13 16Z" })
                              ],
                              -1
                              /* HOISTED */
                            )
                          ]), 8, _hoisted_17),
                          vue.createElementVNode(
                            "span",
                            _hoisted_18,
                            vue.toDisplayString(ui$1.slip.val),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("button", {
                            disabled: ui$1.slip.val >= ui$1.slip.all,
                            "aria-label": "+",
                            onClick: _cache[1] || (_cache[1] = ($event) => slipSet(ui$1.slip.val + ($event.shiftKey ? 5 : 1)))
                          }, _cache[13] || (_cache[13] = [
                            vue.createElementVNode(
                              "svg",
                              { viewBox: "0 0 20 20" },
                              [
                                vue.createElementVNode("path", { d: "M7 4L14 10L7 16Z" })
                              ],
                              -1
                              /* HOISTED */
                            )
                          ]), 8, _hoisted_19)
                        ]),
                        vue.createElementVNode("div", _hoisted_20, [
                          vue.createElementVNode(
                            "button",
                            {
                              class: vue.normalizeClass({ "is-on": ui$1.slip.val === 1 }),
                              onClick: _cache[2] || (_cache[2] = ($event) => slipSet(1))
                            },
                            vue.toDisplayString(t("one")),
                            3
                            /* TEXT, CLASS */
                          ),
                          ui$1.slip.all > 3 ? (vue.openBlock(), vue.createElementBlock(
                            "button",
                            {
                              key: 0,
                              class: vue.normalizeClass({ "is-on": ui$1.slip.val === Math.ceil(ui$1.slip.all / 2) }),
                              onClick: _cache[3] || (_cache[3] = ($event) => slipSet(Math.ceil(ui$1.slip.all / 2)))
                            },
                            vue.toDisplayString(t("half")),
                            3
                            /* TEXT, CLASS */
                          )) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode(
                            "button",
                            {
                              class: vue.normalizeClass({ "is-on": ui$1.slip.val === ui$1.slip.all }),
                              onClick: _cache[4] || (_cache[4] = ($event) => slipSet(ui$1.slip.all))
                            },
                            vue.toDisplayString(t("all")),
                            3
                            /* TEXT, CLASS */
                          )
                        ]),
                        vue.createElementVNode(
                          "button",
                          {
                            class: "sx-slip-go",
                            onClick: slipGo
                          },
                          vue.toDisplayString(t(ui$1.slip.side === "cellar" ? "take" : "put")) + " " + vue.toDisplayString(ui$1.slip.val),
                          1
                          /* TEXT */
                        )
                      ],
                      36
                      /* STYLE, NEED_HYDRATION */
                    )) : vue.createCommentVNode("v-if", true)
                  ],
                  4
                  /* STYLE */
                )
              ],
              34
              /* CLASS, NEED_HYDRATION */
            )) : vue.createCommentVNode("v-if", true)
          ],
          64
          /* STABLE_FRAGMENT */
        );
      };
    }
  };
  ui.mount(_sfc_main);
})(PoggyUI, Vue);
