/* Built by tools/ui-vue from redm/poggy_pinboard/ui-src. Edit the source there, not this file. */
(function(ui, vue) {
  "use strict";
  const _hoisted_1$1 = { class: "pg-stack pg-grow pg-scroll" };
  const _hoisted_2$1 = { class: "pg-actions" };
  const _hoisted_3$1 = { class: "pg-stack pg-grow" };
  const _hoisted_4$1 = { class: "pg-field" };
  const _hoisted_5$1 = { class: "pg-label" };
  const _hoisted_6$1 = { class: "pg-field" };
  const _hoisted_7$1 = { class: "pg-label" };
  const _hoisted_8$1 = { class: "pg-text" };
  const _hoisted_9$1 = { class: "pg-actions" };
  const _sfc_main$1 = {
    __name: "Staff",
    props: { show: Boolean, w: { type: Function, required: true }, say: { type: Function, required: true } },
    emits: ["close"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const boards = vue.ref(null);
      const busy = vue.ref(false);
      const away = vue.ref(false);
      const sure = vue.ref(null);
      const form = vue.ref(null);
      const at = vue.ref(null);
      function take(res) {
        if (!res) {
          props.say(props.w("try_again"), "error");
          return false;
        }
        if (res.words) props.say(res.words, res.ok ? "success" : "error");
        if (Array.isArray(res.boards)) boards.value = res.boards;
        return !!res.ok;
      }
      vue.watch(() => props.show, (on) => {
        if (on) {
          boards.value = null;
          form.value = null;
          away.value = false;
          sure.value = null;
          at.value = null;
        }
      });
      ui.onMessage({
        boards(m) {
          take(m.res);
        },
        placed(m) {
          away.value = false;
          if (m.at) at.value = m.at;
        }
      });
      const kinds = vue.computed(() => ["standing", "wall", "none"].map((k) => ({ value: k, label: props.w("kind_" + k) })));
      const yesno = vue.computed(() => [{ value: 1, label: props.w("yes") }, { value: 0, label: props.w("no") }]);
      function edit(b) {
        form.value = vue.reactive(b ? { id: b.id, name: b.name, kind: b.kind, jobs: b.jobs, blip: b.blip ? 1 : 0 } : { name: "", kind: "standing", jobs: "", blip: 1 });
        at.value = null;
      }
      function put() {
        away.value = true;
        ui.post("place", { kind: form.value.kind });
      }
      async function save() {
        busy.value = true;
        try {
          const f = form.value, spot = at.value ? { x: at.value.x, y: at.value.y, z: at.value.z, h: at.value.h } : {};
          if (take(await ui.post("boardSave", { id: f.id, name: f.name, kind: f.kind, jobs: f.jobs, blip: f.blip === 1, ...spot }))) form.value = null;
        } finally {
          busy.value = false;
        }
      }
      async function remove(b) {
        if (sure.value !== b.id) {
          sure.value = b.id;
          return;
        }
        sure.value = null;
        busy.value = true;
        try {
          take(await ui.post("boardRemove", { id: b.id }));
        } finally {
          busy.value = false;
        }
      }
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        const _component_PgScreen = vue.resolveComponent("PgScreen");
        return vue.openBlock(), vue.createBlock(_component_PgScreen, {
          show: __props.show && !away.value
        }, {
          default: vue.withCtx(() => [
            vue.createVNode(_component_PgWindow, {
              title: __props.w("staff_title"),
              width: "720px",
              height: "640px",
              onClose: _cache[6] || (_cache[6] = ($event) => emit("close"))
            }, {
              default: vue.withCtx(() => [
                !form.value ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createElementVNode("div", _hoisted_1$1, [
                      boards.value && !boards.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(__props.w("no_boards")),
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
                        vue.renderList(boards.value || [], (b) => {
                          return vue.openBlock(), vue.createBlock(_component_PgRow, {
                            key: b.id,
                            title: b.name,
                            sub: __props.w("kind_" + b.kind) + " · " + __props.w("n_pins", { n: b.pins }) + (b.jobs ? " · " + b.jobs : "")
                          }, {
                            actions: vue.withCtx(() => [
                              b.own ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 0 },
                                [
                                  vue.createVNode(_component_PgButton, {
                                    disabled: busy.value,
                                    onClick: ($event) => edit(b)
                                  }, {
                                    default: vue.withCtx(() => [
                                      vue.createTextVNode(
                                        vue.toDisplayString(__props.w("edit")),
                                        1
                                        /* TEXT */
                                      )
                                    ]),
                                    _: 2
                                    /* DYNAMIC */
                                  }, 1032, ["disabled", "onClick"]),
                                  vue.createVNode(_component_PgButton, {
                                    variant: sure.value === b.id ? "danger-fill" : "danger",
                                    disabled: busy.value,
                                    onClick: ($event) => remove(b)
                                  }, {
                                    default: vue.withCtx(() => [
                                      vue.createTextVNode(
                                        vue.toDisplayString(sure.value === b.id ? __props.w("sure_board") : __props.w("take_board")),
                                        1
                                        /* TEXT */
                                      )
                                    ]),
                                    _: 2
                                    /* DYNAMIC */
                                  }, 1032, ["variant", "disabled", "onClick"])
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : (vue.openBlock(), vue.createBlock(_component_PgPill, { key: 1 }, {
                                default: vue.withCtx(() => [
                                  vue.createTextVNode(
                                    vue.toDisplayString(__props.w("in_settings")),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                _: 1
                                /* STABLE */
                              }))
                            ]),
                            _: 2
                            /* DYNAMIC */
                          }, 1032, ["title", "sub"]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ]),
                    vue.createElementVNode("div", _hoisted_2$1, [
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        onClick: _cache[0] || (_cache[0] = ($event) => edit(null))
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(__props.w("new_board")),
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
                )) : (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 1 },
                  [
                    vue.createElementVNode("div", _hoisted_3$1, [
                      vue.createVNode(_component_PgInput, {
                        modelValue: form.value.name,
                        "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => form.value.name = $event),
                        label: __props.w("name"),
                        maxlength: "40"
                      }, null, 8, ["modelValue", "label"]),
                      vue.createElementVNode("div", _hoisted_4$1, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_5$1,
                          vue.toDisplayString(__props.w("kind")),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgSwitcher, {
                          modelValue: form.value.kind,
                          "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => form.value.kind = $event),
                          options: kinds.value
                        }, null, 8, ["modelValue", "options"])
                      ]),
                      vue.createVNode(_component_PgInput, {
                        modelValue: form.value.jobs,
                        "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => form.value.jobs = $event),
                        label: __props.w("jobs"),
                        placeholder: __props.w("jobs_hint"),
                        maxlength: "250"
                      }, null, 8, ["modelValue", "label", "placeholder"]),
                      vue.createElementVNode("div", _hoisted_6$1, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_7$1,
                          vue.toDisplayString(__props.w("on_map")),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgSwitcher, {
                          modelValue: form.value.blip,
                          "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => form.value.blip = $event),
                          options: yesno.value
                        }, null, 8, ["modelValue", "options"])
                      ]),
                      vue.createVNode(_component_PgButton, {
                        variant: at.value || form.value.id ? "" : "primary",
                        onClick: put
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(at.value || form.value.id ? __props.w("put_again") : __props.w("put")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["variant"]),
                      vue.createElementVNode(
                        "p",
                        _hoisted_8$1,
                        vue.toDisplayString(at.value ? __props.w("has_place") : __props.w("put_hint")),
                        1
                        /* TEXT */
                      )
                    ]),
                    vue.createElementVNode("div", _hoisted_9$1, [
                      vue.createVNode(_component_PgButton, {
                        onClick: _cache[5] || (_cache[5] = ($event) => form.value = null)
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(__props.w("back")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }),
                      vue.createVNode(_component_PgButton, {
                        variant: "success-fill",
                        busy: busy.value,
                        disabled: !form.value.name.trim() || !form.value.id && !at.value,
                        onClick: save
                      }, {
                        default: vue.withCtx(() => [
                          vue.createTextVNode(
                            vue.toDisplayString(__props.w("save")),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["busy", "disabled"])
                    ])
                  ],
                  64
                  /* STABLE_FRAGMENT */
                ))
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
  function encodeBC3(rgba, width, height) {
    const colour = encodeBC1(rgba, width, height);
    const bw = width >> 2, bh = height >> 2;
    const out = new Uint8Array(bw * bh * 16);
    for (let by = 0, o = 0, c = 0; by < bh; by++) {
      for (let bx = 0; bx < bw; bx++, o += 16, c += 8) {
        let lo = 255, hi = 0;
        const a = [];
        for (let y = 0; y < 4; y++) {
          for (let x = 0; x < 4; x++) {
            const v = rgba[((by * 4 + y) * width + bx * 4 + x) * 4 + 3];
            a.push(v);
            if (v < lo) lo = v;
            if (v > hi) hi = v;
          }
        }
        out[o] = hi;
        out[o + 1] = lo;
        if (hi > lo) {
          let bits = 0, have = 0, at = o + 2;
          for (let i = 0; i < 16; i++) {
            const t = Math.round((hi - a[i]) / (hi - lo) * 7);
            const k = t === 0 ? 0 : t === 7 ? 1 : t + 1;
            bits |= k << have;
            have += 3;
            while (have >= 8) {
              out[at++] = bits & 255;
              bits >>>= 8;
              have -= 8;
            }
          }
        }
        out.set(colour.subarray(c, c + 8), o + 8);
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
    pin256: "AAAAAAAAAADwAABQAAAAAAAAAAAAAAAAAQAAAAAAAAAwAQBQAAAAAAEAAQAAAAAAIAEAUAAAAAABAAEAAAAAALAAkUABAAAAABAAABAAAAACgAAYAAAAAAABAAEBAAFODQABAAAAAQBAAQBQAAAAAKgAAFAAAAAAAAAAYAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgACRQAEAAAAAAAAAAAAAAAEEAAAAAAAABQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAUAAAAAAAAAAAAAAAAPmAjAAAAAAAAAAAAAAAAABwAAAAAAAAAAAAAAAAAAAA",
    pin512: "AAAAAAAAAADwAABQAAAAAAAAAAAAAAAAAQAAAAAAAAAwAQBQAAAAAAEAAQAAAAAAIAEAUAAAAAABAAEAAAAAALAAkUABAAAAAEAAABAAAAACgAAYAAAAAAACAAIBAAFODQABAAAAAQBAAQBQAAAAAKgAAFAAAAAAAAAAYAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgACRQAEAAAAAAAAAAAAAAAEEAAAAAAAABQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAUAAAAAAAAAAAAAAAAPmAjAAAAAAAAAAAAAAAAABwAAAAAAAAAAAAAAAAAAAA"
  };
  const MOULDS = {
    "pin256": {
      "name": "pin256",
      "header": "52534338020000005001000002000100",
      "raw_size": 65872,
      "format": "BC3_SRGB",
      "mips": 1,
      "textures": [
        {
          "name": "p",
          "w": 256,
          "h": 256,
          "offset": 336,
          "size": 65536
        }
      ]
    },
    "pin512": {
      "name": "pin512",
      "header": "52534338020000005001000002000400",
      "raw_size": 262480,
      "format": "BC3_SRGB",
      "mips": 1,
      "textures": [
        {
          "name": "p",
          "w": 512,
          "h": 512,
          "offset": 336,
          "size": 262144
        }
      ]
    }
  };
  function mouldBin(name) {
    const out = new Uint8Array(MOULDS[name].raw_size);
    const head = atob(HEADS[name]);
    for (let i = 0; i < head.length; i++) out[i] = head.charCodeAt(i);
    return out;
  }
  const W = 1460, H = 1e3;
  const FINE = 120, COARSE = 36;
  const MARGIN = 13;
  let loaded = null;
  function fonts() {
    loaded = loaded || Promise.all([["Pin Fell", "fell.ttf"], ["Pin Rye", "rye.ttf"]].map(([name, file]) => new FontFace(name, `url(${file})`).load().then((f) => document.fonts.add(f)).catch(() => {
    })));
    return loaded;
  }
  function random(seed) {
    let a = seed >>> 0 || 1;
    return () => {
      a = a + 1831565813 >>> 0;
      let t = Math.imul(a ^ a >>> 15, 1 | a);
      t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
      return ((t ^ t >>> 14) >>> 0) / 4294967296;
    };
  }
  const ruler = () => document.createElement("canvas").getContext("2d");
  function wrap(ctx, text, width) {
    const out = [];
    for (const para of String(text).split("\n")) {
      let line = "";
      for (let word of para.split(/ +/)) {
        while (ctx.measureText(word).width > width && word.length > 1) {
          let n = word.length - 1;
          while (n > 1 && ctx.measureText((line ? line + " " : "") + word.slice(0, n)).width > width) n--;
          out.push((line ? line + " " : "") + word.slice(0, n));
          line = "";
          word = word.slice(n);
        }
        const next = line ? line + " " + word : word;
        if (line && ctx.measureText(next).width > width) {
          out.push(line);
          line = word;
        } else line = next;
      }
      out.push(line);
    }
    return out;
  }
  const NOTE_WIDTH = { 1: 235, 2: 315, 3: 410, 4: 540 };
  function layNote(p) {
    const c = ruler();
    const notice = p.style === "notice";
    const pw = NOTE_WIDTH[p.size] || 315;
    const pad = pw * (notice ? 0.115 : 0.095), inner = pw - pad * 2;
    let out;
    for (let f = 1; f > 0.3; f *= 0.94) {
      const big = pw * (notice ? 0.115 : 0.098) * f, small = pw * 0.066 * f;
      const lines = [];
      let y = pad + (notice ? 0 : pw * 0.03);
      c.font = `${big}px "${notice ? "Pin Rye" : "Pin Fell"}", Georgia, serif`;
      if (p.title) for (const t of wrap(c, notice ? p.title.toUpperCase() : p.title, inner)) {
        y += big * 1.12;
        lines.push({ t, y, font: c.font, big: true });
      }
      const rule = p.title && notice ? y += pw * 0.045 : 0;
      c.font = `${small}px "Pin Fell", Georgia, serif`;
      if (p.title && p.body) y += small * 0.45;
      if (p.body) for (const t of wrap(c, p.body, inner)) {
        y += small * 1.26;
        lines.push({ t, y, font: c.font });
      }
      if (p.signed) {
        y += small * 1.75;
        lines.push({ t: "— " + p.signed, y, font: `italic ${small}px "Pin Fell", Georgia, serif`, right: true });
      }
      y += pad + small * 0.35;
      out = { pw, ph: Math.max(y, pw * (notice ? 0.95 : 0.72)), pad, lines, rule, slack: Math.max(0, pw * (notice ? 0.95 : 0.72) - y) };
      if (y <= Math.min(pw * 1.62, 860)) break;
    }
    return out;
  }
  const PIC_SIDE = { 1: 215, 2: 310, 3: 430, 4: 600 };
  function layPicture(p) {
    const iw = p.img.width || p.img.naturalWidth, ih = p.img.height || p.img.naturalHeight;
    const ar = Math.max(1 / 14, Math.min(14, iw / ih));
    const side = PIC_SIDE[p.size] || 310;
    let w = side * Math.sqrt(ar), h = side / Math.sqrt(ar);
    const edge = Math.max(7, side * 0.032);
    const words = p.title ? side * 0.075 : 0;
    const k = Math.min(1, (W - 100) / (w + edge * 2), (H - 90) / (h + edge * 2 + words * 1.7));
    w *= k;
    h *= k;
    const c = ruler();
    let lines = [], f = words;
    if (words) {
      f = Math.min(words, w * 0.13);
      c.font = `${f}px "Pin Fell", Georgia, serif`;
      lines = wrap(c, p.title, w).slice(0, 3);
    }
    return { pw: w + edge * 2, ph: h + edge * 2 + (lines.length ? lines.length * f * 1.2 + f * 0.25 : 0), edge, w, h, iw, ih, words: f, lines };
  }
  function makePin(p, flat) {
    const rnd = random(p.seed || 7);
    const lay = p.kind === "picture" ? layPicture(p) : layNote(p);
    const { pw, ph } = lay;
    const turn = flat ? 0 : (rnd() * 2 - 1) * (Math.max(pw, ph) > 800 ? 0.9 : 3.2) * Math.PI / 180;
    const cos = Math.abs(Math.cos(turn)), sin = Math.abs(Math.sin(turn));
    let w = pw * cos + ph * sin + MARGIN * 2, h = pw * sin + ph * cos + MARGIN * 2;
    const fit = Math.min(1, (W - 6) / w, (H - 6) / h);
    w *= fit;
    h *= fit;
    function edge(ctx) {
      const wob = p.kind === "picture" ? 0 : 0.9, step = 24;
      const r = random((p.seed || 7) + 99);
      ctx.beginPath();
      ctx.moveTo(0, 0);
      for (let x = step; x < pw; x += step) ctx.lineTo(x, r() * wob);
      ctx.lineTo(pw, 0);
      for (let y = step; y < ph; y += step) ctx.lineTo(pw - r() * wob, y);
      ctx.lineTo(pw, ph);
      for (let x = pw - step; x > 0; x -= step) ctx.lineTo(x, ph - r() * wob * 1.6);
      ctx.lineTo(0, ph);
      for (let y = ph - step; y > 0; y -= step) ctx.lineTo(r() * wob, y);
      ctx.closePath();
    }
    function paper(ctx, tone) {
      ctx.fillStyle = tone;
      edge(ctx);
      ctx.fill();
      ctx.save();
      edge(ctx);
      ctx.clip();
      for (let i = 0; i < 9; i++) {
        const x = rnd() * pw, y = rnd() * ph, r = pw * (0.08 + rnd() * 0.3);
        const g = ctx.createRadialGradient(x, y, 0, x, y, r);
        g.addColorStop(0, `rgba(122, 84, 38, ${0.03 + rnd() * 0.06})`);
        g.addColorStop(1, "rgba(122, 84, 38, 0)");
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, pw, ph);
      }
      for (const [x0, y0, x1, y1] of [[0, 0, pw * 0.13, 0], [pw, 0, pw * 0.87, 0], [0, 0, 0, pw * 0.13], [0, ph, 0, ph - pw * 0.13]]) {
        const g = ctx.createLinearGradient(x0, y0, x1, y1);
        g.addColorStop(0, "rgba(104, 68, 28, 0.20)");
        g.addColorStop(1, "rgba(104, 68, 28, 0)");
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, pw, ph);
      }
      ctx.restore();
    }
    function note(ctx) {
      const notice = p.style === "notice";
      paper(ctx, notice ? "#dcc697" : "#eadfc4");
      const fold = ctx.createLinearGradient(0, ph / 2 - 5, 0, ph / 2 + 5);
      fold.addColorStop(0, "rgba(90, 60, 25, 0)");
      fold.addColorStop(0.5, "rgba(90, 60, 25, 0.13)");
      fold.addColorStop(0.52, "rgba(255, 250, 235, 0.25)");
      fold.addColorStop(1, "rgba(255, 250, 235, 0)");
      ctx.fillStyle = fold;
      ctx.fillRect(1, ph / 2 - 5, pw - 2, 10);
      ctx.fillStyle = "#2c2015";
      ctx.strokeStyle = "rgba(44, 32, 21, 0.85)";
      if (notice) {
        const b = lay.pad * 0.42;
        ctx.lineWidth = pw * 9e-3;
        ctx.strokeRect(b, b, pw - b * 2, ph - b * 2);
        ctx.lineWidth = pw * 3e-3;
        ctx.strokeRect(b * 1.42, b * 1.42, pw - b * 2.84, ph - b * 2.84);
        if (lay.rule) {
          ctx.lineWidth = pw * 6e-3;
          ctx.beginPath();
          ctx.moveTo(pw * 0.26, lay.rule + lay.slack * 0.4);
          ctx.lineTo(pw * 0.74, lay.rule + lay.slack * 0.4);
          ctx.stroke();
        }
      }
      for (const l of lay.lines) {
        ctx.font = l.font;
        ctx.textAlign = l.right ? "right" : notice ? "center" : "left";
        ctx.fillText(l.t, l.right ? pw - lay.pad : notice ? pw / 2 : lay.pad, l.y + (notice ? lay.slack * 0.4 : 0));
      }
    }
    function picture(ctx, px2) {
      const old = p.style === "old", { edge: b, w: iw, h: ih } = lay;
      paper(ctx, old ? "#e6d8b8" : "#f1eadb");
      ctx.fillStyle = old ? "#d8c69c" : "#e4dac6";
      ctx.fillRect(b, b, iw, ih);
      const k = Math.min(iw / lay.iw, ih / lay.ih), dw = lay.iw * k, dh = lay.ih * k;
      const dx = b + (iw - dw) / 2, dy = b + (ih - dh) / 2;
      ctx.save();
      if (old && "filter" in ctx) ctx.filter = "sepia(0.85) contrast(0.92) brightness(1.04)";
      ctx.imageSmoothingEnabled = true;
      ctx.imageSmoothingQuality = "high";
      ctx.drawImage(smaller(p.img, lay.iw, lay.ih, dw * px2, dh * px2), dx, dy, dw, dh);
      ctx.restore();
      if (old) {
        const g = ctx.createRadialGradient(b + iw / 2, b + ih / 2, Math.min(iw, ih) * 0.35, b + iw / 2, b + ih / 2, Math.hypot(iw, ih) * 0.56);
        g.addColorStop(0, "rgba(70, 40, 10, 0)");
        g.addColorStop(1, "rgba(70, 40, 10, 0.42)");
        ctx.fillStyle = g;
        ctx.fillRect(dx, dy, dw, dh);
      }
      ctx.lineWidth = 0.8;
      ctx.strokeStyle = "rgba(40, 28, 16, 0.35)";
      ctx.strokeRect(b, b, iw, ih);
      ctx.fillStyle = "#33261a";
      ctx.textAlign = "center";
      ctx.font = `${lay.words}px "Pin Fell", Georgia, serif`;
      lay.lines.forEach((t, i) => ctx.fillText(t, pw / 2, b + ih + lay.words * (1.12 + i * 1.2)));
    }
    function tack(ctx, x, y) {
      ctx.fillStyle = "rgba(0, 0, 0, 0.35)";
      ctx.beginPath();
      ctx.arc(x + 2, y + 3.5, 6.6, 0, 7);
      ctx.fill();
      const g = ctx.createRadialGradient(x - 2, y - 2.4, 0.5, x, y, 6.6);
      g.addColorStop(0, "#fff0bd");
      g.addColorStop(0.35, "#c9983f");
      g.addColorStop(1, "#5e3f14");
      ctx.fillStyle = g;
      ctx.beginPath();
      ctx.arc(x, y, 6.2, 0, 7);
      ctx.fill();
    }
    function draw(ctx, sx, sy) {
      const px2 = Math.sqrt(sx * sy);
      ctx.setTransform(sx, 0, 0, sy, 0, 0);
      ctx.translate(w / 2, h / 2);
      ctx.scale(fit, fit);
      ctx.rotate(turn);
      ctx.translate(-pw / 2, -ph / 2);
      ctx.textBaseline = "alphabetic";
      if (!flat) {
        ctx.save();
        ctx.shadowColor = "rgba(0, 0, 0, 0.55)";
        ctx.shadowBlur = 8 * px2;
        ctx.shadowOffsetX = 1.5 * sx;
        ctx.shadowOffsetY = 4 * sy;
        ctx.fillStyle = "#d9cbab";
        edge(ctx);
        ctx.fill();
        ctx.restore();
      }
      if (p.kind === "picture") picture(ctx, px2);
      else note(ctx);
      if (flat) return;
      if (pw > ph * 1.9 && pw > 260) {
        tack(ctx, 15, 13);
        tack(ctx, pw - 15, 13);
      } else tack(ctx, pw / 2, 10);
    }
    return { w, h, draw };
  }
  function smaller(img, iw, ih, dw, dh) {
    let src = img, w = iw, h = ih;
    while (w > dw * 2 && h > dh * 2 && w > 8 && h > 8) {
      const c = document.createElement("canvas");
      c.width = Math.max(1, Math.round(w / 2));
      c.height = Math.max(1, Math.round(h / 2));
      const x = c.getContext("2d");
      x.imageSmoothingQuality = "high";
      x.drawImage(src, 0, 0, c.width, c.height);
      src = c;
      w = c.width;
      h = c.height;
    }
    return src;
  }
  const PIECE = 11250;
  function toPieces(bytes) {
    const out = [];
    for (let at = 0; at < bytes.length; at += PIECE) out.push(btoa(String.fromCharCode.apply(null, bytes.subarray(at, at + PIECE))));
    return out;
  }
  function fromText(text) {
    const bin = atob(text), out = new Uint8Array(bin.length);
    for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
    return out;
  }
  let table = null;
  function crc32(bytes) {
    table = table || Uint32Array.from({ length: 256 }, (_, i) => {
      let c = i;
      for (let k = 0; k < 8; k++) c = c & 1 ? 3988292384 ^ c >>> 1 : c >>> 1;
      return c;
    });
    let crc = 4294967295;
    for (let i = 0; i < bytes.length; i++) crc = table[(crc ^ bytes[i]) & 255] ^ crc >>> 8;
    return (crc ^ 4294967295) >>> 0;
  }
  async function openPicture(bytes, mime) {
    const blob = new Blob([bytes], { type: mime || "image/png" });
    try {
      return await createImageBitmap(blob);
    } catch (e) {
    }
    const img = new Image();
    img.src = URL.createObjectURL(blob);
    await img.decode();
    return img;
  }
  const LETTERS = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_";
  function rough(canvas, most) {
    const N = 63, c = document.createElement("canvas");
    c.width = N;
    c.height = N;
    const x = c.getContext("2d");
    x.imageSmoothingQuality = "high";
    x.drawImage(smaller(canvas, canvas.width, canvas.height, N, N), 0, 0, N, N);
    const d = x.getImageData(0, 0, N, N).data;
    const look = (x0, y0, x1, y1) => {
      let a = 0, r = 0, g = 0, b = 0, q = 0, aa = 0;
      const n = (x1 - x0) * (y1 - y0);
      for (let y = y0; y < y1; y++) for (let i = (y * N + x0) * 4, e = i + (x1 - x0) * 4; i < e; i += 4) {
        const w = d[i + 3] / 255;
        a += w;
        aa += w * w;
        r += d[i] * w;
        g += d[i + 1] * w;
        b += d[i + 2] * w;
        q += (d[i] * d[i] + d[i + 1] * d[i + 1] + d[i + 2] * d[i + 2]) * w;
      }
      const k = a || 1;
      return { x0, y0, x1, y1, a: a / n, r: r / k, g: g / k, b: b / k, err: q - (r * r + g * g + b * b) / k + (aa - a * a / n) * 6e4 };
    };
    const boxes = [look(0, 0, N, N)];
    while (boxes.length < most) {
      let at = -1;
      for (let i = 0; i < boxes.length; i++) if ((boxes[i].x1 - boxes[i].x0) * (boxes[i].y1 - boxes[i].y0) > 1 && (at < 0 || boxes[i].err > boxes[at].err)) at = i;
      if (at < 0 || boxes[at].err < 1) break;
      const o = boxes[at];
      let best = null;
      for (const f of [0.25, 0.5, 0.75]) {
        const mx = Math.round(o.x0 + (o.x1 - o.x0) * f), my = Math.round(o.y0 + (o.y1 - o.y0) * f);
        if (mx > o.x0 && mx < o.x1) {
          const p = [look(o.x0, o.y0, mx, o.y1), look(mx, o.y0, o.x1, o.y1)];
          const e = p[0].err + p[1].err;
          if (!best || e < best.e) best = { e, p };
        }
        if (my > o.y0 && my < o.y1) {
          const p = [look(o.x0, o.y0, o.x1, my), look(o.x0, my, o.x1, o.y1)];
          const e = p[0].err + p[1].err;
          if (!best || e < best.e) best = { e, p };
        }
      }
      boxes.splice(at, 1, ...best.p);
    }
    const col = (v) => LETTERS[Math.max(0, Math.min(63, Math.round(v / 255 * 63)))];
    const seen = boxes.filter((b) => b.a > 0.55);
    return (seen.length ? seen : boxes.slice(0, 1)).map((b) => LETTERS[b.x0] + LETTERS[b.y0] + LETTERS[b.x1] + LETTERS[b.y1] + col(b.r) + col(b.g) + col(b.b)).join("");
  }
  async function squeeze(canvas, most) {
    for (let q = 0.88; ; q -= 0.12) {
      const blob = await new Promise((done) => canvas.toBlob(done, "image/webp", q));
      if (blob && (blob.size <= most || q < 0.3)) return new Uint8Array(await blob.arrayBuffer());
      if (!blob) throw new Error("blob");
    }
  }
  function paint(pin, perMm, longest) {
    const k = Math.min(perMm, (longest || 4e3) / Math.max(pin.w, pin.h));
    const c = document.createElement("canvas");
    c.width = Math.max(1, Math.round(pin.w * k));
    c.height = Math.max(1, Math.round(pin.h * k));
    pin.draw(c.getContext("2d"), c.width / pin.w, c.height / pin.h);
    return c;
  }
  async function finishPin(p, pin) {
    await fonts();
    const mould = Math.max(pin.w / W, pin.h / H) * 1024 > 290 ? "pin512" : "pin256";
    const size = MOULDS[mould].textures[0].w;
    const c = document.createElement("canvas");
    c.width = size;
    c.height = size;
    const ctx = c.getContext("2d");
    pin.draw(ctx, size / pin.w, size / pin.h);
    const dots = ctx.getImageData(0, 0, size, size).data;
    fill(dots);
    const tex = await buildDictionary(MOULDS[mould], mouldBin(mould), [encodeBC3(dots, size, size)]);
    const files = { tex, face: await squeeze(paint(pin, 0.85, 1e3), 28e4) };
    if (p.kind === "picture") {
      const iw = p.img.width || p.img.naturalWidth, ih = p.img.height || p.img.naturalHeight, k = Math.min(1, 1600 / Math.max(iw, ih));
      const f = document.createElement("canvas");
      f.width = Math.max(1, Math.round(iw * k));
      f.height = Math.max(1, Math.round(ih * k));
      const x = f.getContext("2d");
      x.imageSmoothingQuality = "high";
      x.drawImage(smaller(p.img, iw, ih, f.width, f.height), 0, 0, f.width, f.height);
      files.full = await squeeze(f, 65e4);
    }
    return { mould, fine: rough(c, FINE), coarse: rough(c, COARSE), files };
  }
  function fill(d) {
    for (let i = 0; i < d.length; i += 4) if (d[i + 3] === 0) {
      d[i] = 12;
      d[i + 1] = 8;
      d[i + 2] = 5;
    }
  }
  function covered(p, over) {
    const n = 12;
    let hidden = 0;
    for (let i = 0; i < n; i++) for (let j = 0; j < n; j++) {
      const x = p.x + p.w * ((i + 0.5) / n - 0.5), y = p.y + p.h * ((j + 0.5) / n - 0.5);
      if (over.some((o) => Math.abs(x - o.x) < o.w / 2 && Math.abs(y - o.y) < o.h / 2)) hidden++;
    }
    return hidden / (n * n);
  }
  function fits(one, pins, most) {
    return pins.every((p, i) => {
      const later = pins.slice(i + 1), now = covered(p, [one, ...later]);
      return now <= most / 100 + 1e-3 || now <= covered(p, later) + 1e-3;
    });
  }
  function place(w, h, pins, most) {
    let best = { x: 0.73, y: 0.5, cost: 1e9 };
    const free = [W / 1e3 - w, H / 1e3 - h];
    for (let i = 0; i <= 14; i++) for (let j = 0; j <= 10; j++) {
      const at = { x: w / 2 + Math.max(0, free[0]) * i / 14, y: h / 2 + Math.max(0, free[1]) * j / 10, w, h };
      const cost = pins.reduce((s, p) => s + covered(p, [at]) + covered(at, [p]), 0) + (fits(at, pins, most) ? 0 : 50) + Math.hypot(at.x - 0.73, at.y - 0.45) * 0.02;
      if (cost < best.cost) best = { ...at, cost };
    }
    return { x: best.x, y: best.y };
  }
  const _hoisted_1 = { class: "pb" };
  const _hoisted_2 = { class: "pb-planks" };
  const _hoisted_3 = ["title", "onClick"];
  const _hoisted_4 = ["src"];
  const _hoisted_5 = {
    key: 1,
    class: "pb-wait"
  };
  const _hoisted_6 = ["src"];
  const _hoisted_7 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_8 = {
    key: 1,
    class: "pg-stack pb-fill"
  };
  const _hoisted_9 = { class: "pg-line" };
  const _hoisted_10 = { class: "pg-text" };
  const _hoisted_11 = {
    key: 0,
    class: "pg-text pb-soft"
  };
  const _hoisted_12 = {
    key: 1,
    class: "pg-text pb-soft"
  };
  const _hoisted_13 = {
    key: 1,
    class: "pg-text pb-soft"
  };
  const _hoisted_14 = {
    key: 2,
    class: "pg-text pb-soft"
  };
  const _hoisted_15 = { class: "pb-foot" };
  const _hoisted_16 = { class: "pg-text pb-soft" };
  const _hoisted_17 = {
    key: 2,
    class: "pg-stack pb-fill pg-scroll"
  };
  const _hoisted_18 = {
    key: 0,
    class: "pg-text pb-soft"
  };
  const _hoisted_19 = {
    key: 0,
    class: "pg-field"
  };
  const _hoisted_20 = { class: "pg-label" };
  const _hoisted_21 = { class: "pg-field" };
  const _hoisted_22 = { class: "pg-label" };
  const _hoisted_23 = ["maxlength"];
  const _hoisted_24 = { class: "pg-text pb-soft pb-count" };
  const _hoisted_25 = {
    key: 2,
    class: "pg-field"
  };
  const _hoisted_26 = { class: "pg-label" };
  const _hoisted_27 = { class: "pg-field" };
  const _hoisted_28 = { class: "pg-label" };
  const _hoisted_29 = { class: "pg-field" };
  const _hoisted_30 = { class: "pg-label" };
  const _hoisted_31 = { class: "pg-actions" };
  const _hoisted_32 = ["src"];
  const _hoisted_33 = { class: "pg-panel pb-about" };
  const _hoisted_34 = { class: "pg-grow" };
  const _hoisted_35 = {
    key: 0,
    class: "pg-title pb-caption"
  };
  const _hoisted_36 = { class: "pg-text pb-soft" };
  const _hoisted_37 = {
    key: 0,
    class: "pb-notes"
  };
  const _sfc_main = {
    __name: "App",
    setup(__props) {
      const show = vue.ref(false);
      const staff = vue.ref(false);
      const words = vue.ref({});
      const name = vue.ref("");
      const data = vue.ref(null);
      const notes = vue.ref([]);
      const busy = vue.ref("");
      const roughOnly = vue.ref(false);
      let noteId = 0;
      const w = (k, fill2) => Object.entries(fill2 || {}).reduce((s, [a, b]) => s.split(`{${a}}`).join(b), String(words.value[k] || k));
      const list = (v) => Array.isArray(v) ? v : [];
      function say(text, kind) {
        if (!text) return;
        const id = ++noteId;
        notes.value = notes.value.concat({ id, text, kind: kind || "info" }).slice(-3);
        setTimeout(() => {
          notes.value = notes.value.filter((n) => n.id !== id);
        }, 7e3);
      }
      const files = vue.reactive({});
      const coming = /* @__PURE__ */ new Map();
      function want(id, what2) {
        const key = `${id}:${what2}`;
        if (files[key] || coming.has(key)) return;
        coming.set(key, { parts: [], n: 0 });
        ui.post("want", { id, what: what2 });
        setTimeout(() => {
          if (!files[key] && coming.get(key) && !coming.get(key).n) coming.delete(key);
        }, 15e3);
      }
      function arrived(m) {
        const f = coming.get(m.id) || { parts: [], n: 0 };
        coming.set(m.id, f);
        if (f.parts[m.i - 1] === void 0) f.n++;
        f.parts[m.i - 1] = m.data;
        if (f.n < m.total) return;
        coming.delete(m.id);
        let bytes;
        try {
          bytes = fromText(f.parts.join(""));
        } catch (e) {
          return;
        }
        if (String(m.id).startsWith("new:")) {
          fetched(m.id.slice(4), bytes, m.mime);
          return;
        }
        files[m.id] = URL.createObjectURL(new Blob([bytes], { type: "image/webp" }));
      }
      const pins = vue.computed(() => list(data.value && data.value.pins));
      vue.watch(pins, (now) => {
        for (const p of now) want(p.id, "face");
        if (data.value) {
          for (const key of Object.keys(files)) if (!now.some((p) => p.id === Number(key.split(":")[0]))) {
            URL.revokeObjectURL(files[key]);
            delete files[key];
          }
        }
      });
      const box = (p) => ({ left: (p.x - p.w / 2) * 1e5 / W + "%", top: (p.y - p.h / 2) * 1e5 / H + "%", width: p.w * 1e5 / W + "%", height: p.h * 1e5 / H + "%" });
      function take(res) {
        if (!res) {
          say(w("try_again"), "error");
          return;
        }
        if (res.words) say(res.words, res.ok ? "success" : "error");
        if (res.data) data.value = res.data;
      }
      ui.onMessage({
        show(m) {
          words.value = m.words || {};
          name.value = m.board || "";
          roughOnly.value = !!m.rough;
          data.value = null;
          notes.value = [];
          seen.value = null;
          sure.value = false;
          busy.value = "";
          leave();
          staff.value = false;
          show.value = true;
          fonts();
        },
        data(m) {
          take(m.res);
        },
        file: arrived,
        fetched(m) {
          if (m.res) failed(m.res);
        },
        async posted(m) {
          busy.value = "";
          if (m.res && m.res.ok) leave();
          say(m.res && m.res.words, m.res && m.res.ok ? "success" : "error");
          const res = await ui.post("open");
          if (res && res.data) data.value = res.data;
        },
        staff(m) {
          words.value = m.words || {};
          notes.value = [];
          staff.value = true;
          show.value = false;
        },
        hide() {
          show.value = false;
          staff.value = false;
          leave();
        }
      });
      const close = () => {
        show.value = false;
        staff.value = false;
        ui.post("close");
      };
      ui.onKey("Escape", () => {
        if (staff.value) return close();
        if (!show.value) return;
        if (seen.value) seen.value = null;
        else if (making.value && busy.value !== "pin") leave();
        else close();
      });
      const seen = vue.ref(null);
      const sure = vue.ref(false);
      const close_up = vue.ref("");
      function look(p) {
        seen.value = p;
        sure.value = false;
        close_up.value = "";
        if (p.kind === "picture") want(p.id, "full");
        else fonts().then(() => {
          if (seen.value === p) close_up.value = paint(makePin({ ...p, size: 4, seed: p.id }, true), 2.4, 1500).toDataURL("image/webp", 0.9);
        });
      }
      const large = vue.computed(() => seen.value ? (seen.value.kind === "picture" ? files[seen.value.id + ":full"] : close_up.value) || files[seen.value.id + ":face"] : "");
      function left(p) {
        if (!p.expires) return w("stays");
        const s = p.expires - data.value.now;
        if (s >= 2 * 86400) return w("left_days", { n: Math.floor(s / 86400) });
        if (s >= 86400) return w("left_day");
        return s >= 7200 ? w("left_hours", { n: Math.floor(s / 3600) }) : w("left_soon");
      }
      async function takeDown() {
        if (!sure.value) {
          sure.value = true;
          return;
        }
        busy.value = "remove";
        try {
          const res = await ui.post("remove", { id: seen.value.id });
          take(res);
          if (res && res.ok) seen.value = null;
        } finally {
          busy.value = "";
          sure.value = false;
        }
      }
      const making = vue.ref("");
      const form = vue.reactive({ url: "", title: "", body: "", signed: "", style: "letter", size: 2, days: 1 });
      const spot = vue.reactive({ x: 0.73, y: 0.5, w: 0.3, h: 0.3 });
      const img = vue.ref(null);
      const ghost = vue.ref("");
      let pin = null, seed = 1, job = null, moved = false, timer = 0;
      function start(kind) {
        Object.assign(form, { url: "", title: "", body: "", signed: "", style: kind === "note" ? "letter" : "plain", size: 2, days: list(data.value.days)[0] || 1 });
        img.value = null;
        ghost.value = "";
        pin = null;
        job = null;
        moved = false;
        seed = 1 + Math.floor(Math.random() * 1e6);
        making.value = kind;
        seen.value = null;
        if (kind === "note") draw();
      }
      function leave() {
        making.value = "";
        img.value = null;
        ghost.value = "";
        pin = null;
        job = null;
      }
      let early = null;
      function failed(res) {
        if (waiting) {
          early = () => failed(res);
          return;
        }
        if (String(res.job) === String(job)) {
          busy.value = "";
          job = null;
          say(res.words, "error");
        }
      }
      let waiting = false;
      async function get() {
        if (busy.value || !form.url.trim()) return;
        busy.value = "get";
        job = null;
        early = null;
        waiting = true;
        img.value = null;
        ghost.value = "";
        pin = null;
        const res = await ui.post("fetch", { url: form.url.trim() });
        waiting = false;
        if (!res || !res.ok) {
          busy.value = "";
          job = null;
          take(res);
          return;
        }
        job = res.job;
        if (early) early();
      }
      async function fetched(id, bytes, mime) {
        if (waiting) {
          early = () => fetched(id, bytes, mime);
          return;
        }
        if (String(id) !== String(job) || making.value !== "picture") return;
        try {
          const one = await openPicture(bytes, mime);
          if (!(one.width || one.naturalWidth)) throw new Error("empty");
          img.value = one;
          moved = false;
          seed = 1 + Math.floor(Math.random() * 1e6);
          await draw();
        } catch (e) {
          say(w("bad_picture"), "error");
          img.value = null;
        }
        busy.value = "";
      }
      const ready = vue.computed(() => making.value === "picture" ? !!img.value : !!(form.title.trim() || form.body.trim()));
      const what = () => ({ kind: making.value, style: form.style, size: form.size, title: form.title.trim(), body: form.body.trim(), signed: form.signed.trim(), img: img.value, seed });
      async function draw() {
        await fonts();
        if (!making.value || making.value === "picture" && !img.value) return;
        pin = makePin(what());
        spot.w = pin.w / 1e3;
        spot.h = pin.h / 1e3;
        if (!moved) Object.assign(spot, place(spot.w, spot.h, pins.value, data.value.maxCover));
        inside();
        ghost.value = paint(pin, 0.85, 1e3).toDataURL("image/webp", 0.9);
      }
      vue.watch(() => [form.title, form.body, form.signed, form.style, form.size], () => {
        clearTimeout(timer);
        timer = setTimeout(draw, 120);
      });
      function inside() {
        spot.x = Math.max(spot.w / 2, Math.min(W / 1e3 - spot.w / 2, spot.x));
        spot.y = Math.max(spot.h / 2, Math.min(H / 1e3 - spot.h / 2, spot.y));
      }
      const good = vue.computed(() => !data.value || fits(spot, pins.value, data.value.maxCover));
      let grab = null;
      const at = (e) => ({ x: e.offsetX / e.currentTarget.offsetWidth * W / 1e3, y: e.offsetY / e.currentTarget.offsetHeight * H / 1e3 });
      function down(e) {
        if (!ghost.value || busy.value === "pin") return;
        e.currentTarget.setPointerCapture(e.pointerId);
        const p = at(e);
        const on = Math.abs(p.x - spot.x) < spot.w / 2 && Math.abs(p.y - spot.y) < spot.h / 2;
        grab = on ? { x: spot.x - p.x, y: spot.y - p.y } : { x: 0, y: 0 };
        drag(e);
      }
      function drag(e) {
        if (!grab) return;
        const p = at(e);
        spot.x = p.x + grab.x;
        spot.y = p.y + grab.y;
        moved = true;
        inside();
      }
      function up() {
        grab = null;
      }
      async function put() {
        if (busy.value || !ready.value || !good.value) return;
        busy.value = "pin";
        try {
          clearTimeout(timer);
          await draw();
          const p = what(), made = await finishPin(p, pin);
          const about = {};
          for (const [k, bytes] of Object.entries(made.files)) about[k] = { size: bytes.length, crc: crc32(bytes) };
          const res = await ui.post("begin", {
            kind: p.kind,
            style: p.style,
            title: p.title,
            body: p.body,
            signed: p.signed,
            days: form.days,
            job: job || 0,
            x: spot.x,
            y: spot.y,
            w: spot.w,
            h: spot.h,
            mould: made.mould,
            fine: made.fine,
            coarse: made.coarse,
            files: about
          });
          if (!res || !res.ok) {
            busy.value = "";
            take(res);
            return;
          }
          for (const [k, bytes] of Object.entries(made.files)) {
            const pieces = toPieces(bytes);
            for (let i = 0; i < pieces.length; i++) await ui.post("piece", { upload: res.upload, what: k, i: i + 1, data: pieces[i] });
          }
          const mine = res.upload;
          setTimeout(() => {
            if (busy.value === "pin" && lastUpload === mine) {
              busy.value = "";
              say(w("try_again"), "error");
            }
          }, 45e3);
          lastUpload = mine;
        } catch (e) {
          busy.value = "";
          say(w("try_again"), "error");
        }
      }
      let lastUpload = null;
      const sizes = vue.computed(() => [1, 2, 3, 4].map((n) => ({ value: n, label: w("size_" + n) })));
      const styles = vue.computed(() => making.value === "picture" ? ["plain", "old"].map((k) => ({ value: k, label: w("look_" + k) })) : ["letter", "notice"].map((k) => ({ value: k, label: w("paper_" + k) })));
      const days = vue.computed(() => list(data.value && data.value.days).map((n) => ({ value: n, label: n === 1 ? w("day") : w("n_days", { n }) })).concat(data.value && data.value.forever ? { value: 0, label: w("forever") } : []));
      const full = vue.computed(() => data.value && pins.value.length >= data.value.maxPins);
      const mineFull = vue.computed(() => data.value && data.value.mostMine > 0 && data.value.mine >= data.value.mostMine);
      const price = vue.computed(() => data.value && data.value.price > 0 ? Number(data.value.price).toFixed(2) : "");
      async function rough2() {
        const r = await ui.post("rough", { on: !roughOnly.value });
        if (r) roughOnly.value = !!r.rough;
      }
      vue.onBeforeUnmount(() => clearTimeout(timer));
      vue.onMounted(() => vue.nextTick(fonts));
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        const _component_PgScreen = vue.resolveComponent("PgScreen");
        return vue.openBlock(), vue.createElementBlock(
          vue.Fragment,
          null,
          [
            vue.createVNode(_component_PgScreen, {
              show: show.value,
              veiled: ""
            }, {
              default: vue.withCtx(() => [
                vue.createElementVNode("div", _hoisted_1, [
                  vue.createElementVNode(
                    "div",
                    {
                      class: vue.normalizeClass(["pb-board", { making: !!making.value }])
                    },
                    [
                      _cache[13] || (_cache[13] = vue.createElementVNode(
                        "img",
                        {
                          class: "pb-wood",
                          src: "board.webp",
                          alt: "",
                          draggable: "false"
                        },
                        null,
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode("div", _hoisted_2, [
                        (vue.openBlock(true), vue.createElementBlock(
                          vue.Fragment,
                          null,
                          vue.renderList(pins.value, (p) => {
                            return vue.openBlock(), vue.createElementBlock("button", {
                              key: p.id,
                              type: "button",
                              class: "pb-pin",
                              style: vue.normalizeStyle(box(p)),
                              title: p.title,
                              onClick: ($event) => look(p)
                            }, [
                              files[p.id + ":face"] ? (vue.openBlock(), vue.createElementBlock("img", {
                                key: 0,
                                src: files[p.id + ":face"],
                                alt: "",
                                draggable: "false"
                              }, null, 8, _hoisted_4)) : (vue.openBlock(), vue.createElementBlock("span", _hoisted_5))
                            ], 12, _hoisted_3);
                          }),
                          128
                          /* KEYED_FRAGMENT */
                        )),
                        making.value ? (vue.openBlock(), vue.createElementBlock(
                          "div",
                          {
                            key: 0,
                            class: "pb-layer",
                            onPointerdown: down,
                            onPointermove: drag,
                            onPointerup: up,
                            onPointercancel: up
                          },
                          [
                            ghost.value ? (vue.openBlock(), vue.createElementBlock("img", {
                              key: 0,
                              class: vue.normalizeClass(["pb-ghost", { bad: !good.value, held: busy.value === "pin" }]),
                              style: vue.normalizeStyle(box(spot)),
                              src: ghost.value,
                              alt: "",
                              draggable: "false"
                            }, null, 14, _hoisted_6)) : vue.createCommentVNode("v-if", true)
                          ],
                          32
                          /* NEED_HYDRATION */
                        )) : vue.createCommentVNode("v-if", true)
                      ])
                    ],
                    2
                    /* CLASS */
                  ),
                  vue.createVNode(_component_PgWindow, {
                    class: "pb-side",
                    title: name.value,
                    onClose: close
                  }, {
                    default: vue.withCtx(() => [
                      !data.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_7, "...")) : !making.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_8, [
                        vue.createElementVNode("div", _hoisted_9, [
                          vue.createVNode(_component_PgPill, null, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(w("pins", { n: pins.value.length, most: data.value.maxPins })),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          })
                        ]),
                        vue.createElementVNode(
                          "p",
                          _hoisted_10,
                          vue.toDisplayString(pins.value.length ? w("hint") : w("empty")),
                          1
                          /* TEXT */
                        ),
                        !data.value.may ? (vue.openBlock(), vue.createElementBlock(
                          "p",
                          _hoisted_11,
                          vue.toDisplayString(w("not_allowed")),
                          1
                          /* TEXT */
                        )) : full.value ? (vue.openBlock(), vue.createElementBlock(
                          "p",
                          _hoisted_12,
                          vue.toDisplayString(w("full")),
                          1
                          /* TEXT */
                        )) : (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 2 },
                          [
                            vue.createVNode(_component_PgButton, {
                              variant: "primary",
                              disabled: mineFull.value,
                              onClick: _cache[0] || (_cache[0] = ($event) => start("note"))
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(w("write")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 1
                              /* STABLE */
                            }, 8, ["disabled"]),
                            data.value.pictures ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 0,
                              variant: "primary",
                              disabled: mineFull.value,
                              onClick: _cache[1] || (_cache[1] = ($event) => start("picture"))
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(w("picture")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 1
                              /* STABLE */
                            }, 8, ["disabled"])) : vue.createCommentVNode("v-if", true),
                            data.value.mostMine > 0 ? (vue.openBlock(), vue.createElementBlock(
                              "p",
                              _hoisted_13,
                              vue.toDisplayString(w("most_mine", { n: data.value.mine, most: data.value.mostMine })),
                              1
                              /* TEXT */
                            )) : vue.createCommentVNode("v-if", true),
                            price.value ? (vue.openBlock(), vue.createElementBlock(
                              "p",
                              _hoisted_14,
                              vue.toDisplayString(w("costs", { price: price.value })),
                              1
                              /* TEXT */
                            )) : vue.createCommentVNode("v-if", true)
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )),
                        vue.createElementVNode("div", _hoisted_15, [
                          vue.createElementVNode(
                            "p",
                            _hoisted_16,
                            vue.toDisplayString(w("rough")),
                            1
                            /* TEXT */
                          ),
                          vue.createVNode(_component_PgButton, {
                            variant: "quiet",
                            onClick: rough2
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(roughOnly.value ? w("rough_off") : w("rough_on")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          })
                        ])
                      ])) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_17, [
                        making.value === "picture" ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createVNode(_component_PgInput, {
                              modelValue: form.url,
                              "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => form.url = $event),
                              label: w("link"),
                              placeholder: "https://",
                              disabled: !!busy.value,
                              onKeydown: vue.withKeys(get, ["enter"])
                            }, null, 8, ["modelValue", "label", "disabled"]),
                            vue.createVNode(_component_PgButton, {
                              variant: img.value ? "" : "primary",
                              busy: busy.value === "get",
                              "busy-text": w("getting"),
                              disabled: !form.url.trim() || busy.value === "pin",
                              onClick: get
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(img.value ? w("again") : w("get")),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 1
                              /* STABLE */
                            }, 8, ["variant", "busy", "busy-text", "disabled"]),
                            !img.value ? (vue.openBlock(), vue.createElementBlock(
                              "p",
                              _hoisted_18,
                              vue.toDisplayString(w("link_hint")),
                              1
                              /* TEXT */
                            )) : vue.createCommentVNode("v-if", true)
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true),
                        making.value === "note" || img.value ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 1 },
                          [
                            making.value === "note" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_19, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_20,
                                vue.toDisplayString(w("paper")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                modelValue: form.style,
                                "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => form.style = $event),
                                options: styles.value
                              }, null, 8, ["modelValue", "options"])
                            ])) : vue.createCommentVNode("v-if", true),
                            vue.createVNode(_component_PgInput, {
                              modelValue: form.title,
                              "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => form.title = $event),
                              label: making.value === "note" ? w("title") : w("caption"),
                              maxlength: "60"
                            }, null, 8, ["modelValue", "label"]),
                            making.value === "note" ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 1 },
                              [
                                vue.createElementVNode("label", _hoisted_21, [
                                  vue.createElementVNode(
                                    "span",
                                    _hoisted_22,
                                    vue.toDisplayString(w("body")),
                                    1
                                    /* TEXT */
                                  ),
                                  vue.withDirectives(vue.createElementVNode("textarea", {
                                    "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => form.body = $event),
                                    class: "pg-input pb-text",
                                    maxlength: data.value.maxLetters,
                                    spellcheck: "false"
                                  }, null, 8, _hoisted_23), [
                                    [vue.vModelText, form.body]
                                  ]),
                                  vue.createElementVNode(
                                    "span",
                                    _hoisted_24,
                                    vue.toDisplayString(w("letters", { n: form.body.length, most: data.value.maxLetters })),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                vue.createVNode(_component_PgInput, {
                                  modelValue: form.signed,
                                  "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => form.signed = $event),
                                  label: w("signed"),
                                  maxlength: "40"
                                }, null, 8, ["modelValue", "label"])
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_25, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_26,
                                vue.toDisplayString(w("look")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                modelValue: form.style,
                                "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => form.style = $event),
                                options: styles.value
                              }, null, 8, ["modelValue", "options"])
                            ])),
                            vue.createElementVNode("div", _hoisted_27, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_28,
                                vue.toDisplayString(w("size")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                modelValue: form.size,
                                "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => form.size = $event),
                                options: sizes.value
                              }, null, 8, ["modelValue", "options"])
                            ]),
                            vue.createElementVNode("div", _hoisted_29, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_30,
                                vue.toDisplayString(w("days")),
                                1
                                /* TEXT */
                              ),
                              vue.createVNode(_component_PgSwitcher, {
                                modelValue: form.days,
                                "onUpdate:modelValue": _cache[9] || (_cache[9] = ($event) => form.days = $event),
                                options: days.value
                              }, null, 8, ["modelValue", "options"])
                            ]),
                            vue.createElementVNode(
                              "p",
                              {
                                class: vue.normalizeClass(["pg-text", good.value ? "pb-soft" : "pb-bad"])
                              },
                              vue.toDisplayString(good.value ? w("place") : w("covers")),
                              3
                              /* TEXT, CLASS */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true),
                        vue.createElementVNode("div", _hoisted_31, [
                          vue.createVNode(_component_PgButton, {
                            disabled: busy.value === "pin",
                            onClick: _cache[10] || (_cache[10] = ($event) => {
                              leave();
                              busy.value = "";
                            })
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(w("back")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          }, 8, ["disabled"]),
                          vue.createVNode(_component_PgButton, {
                            variant: "success-fill",
                            busy: busy.value === "pin",
                            "busy-text": w("pinning"),
                            disabled: !ready.value || !good.value || !!busy.value,
                            onClick: put
                          }, {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(price.value ? w("pin_for", { price: price.value }) : w("pin")),
                                1
                                /* TEXT */
                              )
                            ]),
                            _: 1
                            /* STABLE */
                          }, 8, ["busy", "busy-text", "disabled"])
                        ])
                      ]))
                    ]),
                    _: 1
                    /* STABLE */
                  }, 8, ["title"])
                ]),
                seen.value ? (vue.openBlock(), vue.createElementBlock("div", {
                  key: 0,
                  class: "pb-close",
                  onClick: _cache[12] || (_cache[12] = vue.withModifiers(($event) => seen.value = null, ["self"]))
                }, [
                  vue.createElementVNode("img", {
                    src: large.value,
                    alt: "",
                    class: "pb-large",
                    draggable: "false"
                  }, null, 8, _hoisted_32),
                  vue.createElementVNode("div", _hoisted_33, [
                    vue.createElementVNode("div", _hoisted_34, [
                      seen.value.kind === "picture" && seen.value.title ? (vue.openBlock(), vue.createElementBlock(
                        "div",
                        _hoisted_35,
                        vue.toDisplayString(seen.value.title),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true),
                      vue.createElementVNode("div", _hoisted_36, [
                        vue.createTextVNode(
                          vue.toDisplayString(left(seen.value)),
                          1
                          /* TEXT */
                        ),
                        seen.value.author ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · " + vue.toDisplayString(w("by", { name: seen.value.author })),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ])
                    ]),
                    seen.value.mine || data.value.staff ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 0,
                      variant: sure.value ? "danger-fill" : "danger",
                      busy: busy.value === "remove",
                      onClick: takeDown
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(sure.value ? w("sure") : w("remove")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    }, 8, ["variant", "busy"])) : vue.createCommentVNode("v-if", true),
                    vue.createVNode(_component_PgButton, {
                      onClick: _cache[11] || (_cache[11] = ($event) => seen.value = null)
                    }, {
                      default: vue.withCtx(() => [
                        vue.createTextVNode(
                          vue.toDisplayString(w("back")),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })
                  ])
                ])) : vue.createCommentVNode("v-if", true)
              ]),
              _: 1
              /* STABLE */
            }, 8, ["show"]),
            vue.createVNode(_sfc_main$1, {
              show: staff.value,
              w,
              say,
              onClose: close
            }, null, 8, ["show"]),
            show.value || staff.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_37, [
              (vue.openBlock(true), vue.createElementBlock(
                vue.Fragment,
                null,
                vue.renderList(notes.value, (n) => {
                  return vue.openBlock(), vue.createElementBlock(
                    "div",
                    {
                      key: n.id,
                      class: vue.normalizeClass(["pg-panel pb-note", "is-" + n.kind])
                    },
                    vue.toDisplayString(n.text),
                    3
                    /* TEXT, CLASS */
                  );
                }),
                128
                /* KEYED_FRAGMENT */
              ))
            ])) : vue.createCommentVNode("v-if", true)
          ],
          64
          /* STABLE_FRAGMENT */
        );
      };
    }
  };
  ui.mount(_sfc_main);
})(PoggyUI, Vue);
