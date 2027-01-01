/* Built by tools/ui-vue from redm/poggy_banking/ui-src. Edit the source there, not this file. */
(function(ui, vue) {
  "use strict";
  const S = vue.reactive({
    open: false,
    loading: false,
    seq: 0,
    // counts each opening: pages start afresh
    branch: null,
    currency: "$",
    data: null,
    // the "open" message, kept current
    credit: null,
    tab: "counter",
    toast: { text: "", ok: false, on: false },
    canSeize: false,
    // from the Loans Desk: may this banker take collateral
    la: null,
    // the loan application window: { o: options }
    applyNote: ""
  });
  const post = ui.post;
  function money(n) {
    n = Number(n) || 0;
    const neg = n < 0;
    const s = Math.abs(n).toLocaleString("en-US", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    return (neg ? "-" : "") + S.currency + s;
  }
  function when(ts) {
    if (!ts) return "";
    const d = new Date(Number(ts) * 1e3);
    return d.toLocaleDateString("en-US", { month: "short", day: "numeric" }) + " " + d.toLocaleTimeString("en-US", { hour: "numeric", minute: "2-digit" });
  }
  const days = (n) => `${n} day${n === 1 ? "" : "s"}`;
  const plural = (n, word) => `${n} ${word}${n === 1 ? "" : "s"}`;
  function hours(h) {
    h = Number(h) || 0;
    if (h === 0) return "no time at all";
    if (h < 1) return `${Math.round(h * 60)} minutes`;
    return h === 1 ? "an hour" : `${h} hours`;
  }
  const KIND = {
    deposit: "Deposit",
    withdrawal: "Withdrawal",
    transfer_in: "Transfer in",
    transfer_out: "Transfer out",
    wire_in: "Wire in",
    wire_out: "Wire out",
    wire_back: "Wire returned",
    fee: "Fee",
    levy: "Levy",
    interest: "Interest",
    loan_out: "Loan issued",
    loan_payment: "Loan payment",
    commission: "Commission",
    safebox: "Safe box",
    admin: "Adjustment",
    payment: "Payment",
    charge: "Charge",
    framework_adjustment: "Reconciled",
    escrow_hold: "Held as collateral",
    escrow_back: "Collateral returned",
    sales_tax: "Sales tax",
    listing_fee: "Listing fee",
    shop_tax: "Shop tax",
    shipping_fee: "Shipping",
    withdrawal_levy: "Withdrawal levy",
    transfer_fee: "Transfer fee",
    wire_fee: "Wire fee",
    loan_interest: "Loan interest",
    loan_principal: "Loan principal",
    loan_repaid: "Loan repaid",
    fine: "Fine",
    collateral: "Collateral kept",
    expense: "Paid out",
    shop_sale: "Shop sold to the bank",
    shop_bought: "Shop bought back",
    thing_sale: "Sold to the government",
    thing_bought: "Bought from a player",
    treasury_in: "From the treasury",
    treasury_out: "To the treasury",
    job_funding: "Paid to a job account",
    job_return: "Returned by a job account"
  };
  const kindLabel = (k) => KIND[k] || String(k || "").replace(/_/g, " ");
  const STATEMENT_KINDS = [
    "deposit",
    "withdrawal",
    "transfer_in",
    "transfer_out",
    "wire_in",
    "wire_out",
    "payment",
    "charge",
    "loan_out",
    "loan_payment",
    "escrow_hold",
    "escrow_back",
    "shop_sale",
    "thing_sale",
    "fee",
    "levy",
    "admin"
  ];
  const LOAN_STATE = {
    active: "active",
    defaulted: "defaulted",
    paid: "paid",
    cancelled: "cancelled",
    seized: "collateral taken",
    written_off: "written off"
  };
  const live = (l) => l.state === "active" || l.state === "defaulted";
  function nice(model) {
    let m = String(model || "").replace(/^(mp_)?(a_c_|p_|s_)?(horse_?)?/i, "").replace(/_?\d+$/, "");
    if (!m) m = String(model || "");
    return m.split("_").filter(Boolean).map((part) => part.replace(/([a-z])([A-Z])/g, "$1 $2").replace(/^[a-z]/, (c) => c.toUpperCase())).join(", ");
  }
  function cost(amount, rate, n, mode) {
    if (!(amount > 0) || !(n > 0)) return null;
    if (mode === "flat") {
      const total = amount * (1 + rate / 100);
      return { first: total / n, last: total / n, total, even: true };
    }
    const slice = amount / n;
    let left = amount, interest = 0;
    for (let i = 0; i < n; i++) {
      interest += left * rate / 100;
      left -= slice;
    }
    const first = slice + amount * rate / 100, last = slice + slice * rate / 100;
    return { first, last, total: amount + interest, even: Math.abs(first - last) < 5e-3 };
  }
  function costText(c, n, grace) {
    if (!c) return "";
    const each = c.even ? `${n} payments of ${money(c.first)}` : `${n} payments, from ${money(c.first)} down to ${money(c.last)}`;
    return `${each}; ${money(c.total)} in all. Each is taken from your account here by itself. Miss one and you have ${days(grace || 0)} before the loan defaults.`;
  }
  let toastTimer = null;
  function toast(text, ok) {
    S.toast.text = text;
    S.toast.ok = !!ok;
    S.toast.on = true;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => {
      S.toast.on = false;
    }, 4e3);
  }
  let coinEl = null, coinAt = 0, moneyWas = null;
  function sndCoin() {
    const now = Date.now();
    if (now - coinAt < 250) return;
    coinAt = now;
    try {
      coinEl = coinEl || new Audio("coin.ogg");
      coinEl.volume = 0.55;
      coinEl.currentTime = 0;
      const p = coinEl.play();
      if (p && p.catch) p.catch(() => {
      });
    } catch (e) {
    }
  }
  function moneyMoved(fresh) {
    const d = S.data || {};
    const now = [d.cash].concat((d.accounts || []).map((a) => a.balance), (d.jobAccounts || []).map((a) => a.balance)).map((v) => Math.round((Number(v) || 0) * 100)).join("|");
    if (!fresh && moneyWas !== null && now !== moneyWas) sndCoin();
    moneyWas = now;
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
    const t = a.currentTime;
    const o = a.createOscillator(), g = a.createGain();
    o.type = "sine";
    o.frequency.setValueAtTime(150, t);
    o.frequency.exponentialRampToValueAtTime(40, t + 0.18);
    g.gain.setValueAtTime(0.9, t);
    g.gain.exponentialRampToValueAtTime(1e-3, t + 0.32);
    o.connect(g);
    g.connect(a.destination);
    o.start(t);
    o.stop(t + 0.34);
    const n = hiss(a, 0.14), f = a.createBiquadFilter(), ng = a.createGain();
    f.type = "lowpass";
    f.frequency.value = 1100;
    ng.gain.setValueAtTime(0.55, t);
    ng.gain.exponentialRampToValueAtTime(1e-3, t + 0.12);
    n.connect(f);
    f.connect(ng);
    ng.connect(a.destination);
    n.start(t);
  }
  function sndPen() {
    const a = audio();
    if (!a) return;
    const t = a.currentTime;
    const n = hiss(a, 0.9), f = a.createBiquadFilter(), g = a.createGain();
    f.type = "bandpass";
    f.frequency.value = 3200;
    f.Q.value = 0.9;
    g.gain.setValueAtTime(1e-4, t);
    [0, 0.16, 0.3, 0.47, 0.62, 0.74].forEach((at, i) => {
      g.gain.linearRampToValueAtTime(0.1 + i % 2 * 0.05, t + at + 0.05);
      g.gain.linearRampToValueAtTime(0.012, t + at + 0.12);
    });
    g.gain.linearRampToValueAtTime(1e-4, t + 0.9);
    n.connect(f);
    f.connect(g);
    g.connect(a.destination);
    n.start(t);
  }
  function sndPick() {
    const a = audio();
    if (!a) return;
    const t = a.currentTime;
    const n = hiss(a, 0.05), f = a.createBiquadFilter(), g = a.createGain();
    f.type = "highpass";
    f.frequency.value = 1800;
    g.gain.setValueAtTime(0.12, t);
    g.gain.exponentialRampToValueAtTime(1e-3, t + 0.05);
    n.connect(f);
    f.connect(g);
    g.connect(a.destination);
    n.start(t);
  }
  const APPLY_NOTE = "Put up something you own and borrow against it on the spot.";
  const _hoisted_1$j = ["data-lien"];
  const _hoisted_2$i = { class: "pg-num" };
  const _hoisted_3$i = { key: 0 };
  const _hoisted_4$i = { class: "pg-num" };
  const _hoisted_5$i = { key: 1 };
  const _hoisted_6$h = { class: "pg-num" };
  const _hoisted_7$h = { key: 2 };
  const _hoisted_8$g = { class: "pg-num" };
  const _hoisted_9$f = { class: "pg-num" };
  const _sfc_main$k = {
    __name: "Warnings",
    setup(__props) {
      const list = vue.computed(() => (S.data && S.data.loans || []).map((l) => {
        const what = (l.collateral || []).filter((c) => c.state === "pledged").map((c) => c.item_name).join(", ");
        if (l.state === "active" && l.called) {
          const moved = (l.collateral || []).filter((c) => c.state === "pledged" && c.moved).map((c) => `${c.item_name} (${c.gone ? "gone" : "now with " + (c.holderName || "someone else")})`).join(", ");
          return { l, what, moved, kind: "called" };
        }
        if (l.state === "active" && l.grace_days !== void 0) return { l, what, kind: "missed" };
        if (l.state === "defaulted") return { l, what, kind: "defaulted" };
        return null;
      }).filter(Boolean));
      const liens = vue.computed(() => S.data && S.data.liens || []);
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock(
          vue.Fragment,
          null,
          [
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(liens.value, (n) => {
                return vue.openBlock(), vue.createElementBlock("div", {
                  key: "n" + n.id,
                  class: "bk-warn",
                  "data-lien": n.id
                }, [
                  vue.createElementVNode("span", null, [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(n.item) + " has a lien on it.",
                      1
                      /* TEXT */
                    ),
                    vue.createTextVNode(
                      " " + vue.toDisplayString(n.borrower) + " put it up against a loan at " + vue.toDisplayString(n.branchLabel) + " and the bank has called that loan in. ",
                      1
                      /* TEXT */
                    ),
                    n.willTake ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(
                          vue.toDisplayString(n.defaulted ? "The loan has defaulted: the bank may take it from you at any moment." : `If the debt is not settled in ${vue.unref(days)(n.days)}, the bank takes it from you.`),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    n.canPay ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createTextVNode(" Pay the lien off and it is yours, free of the loan.")
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  n.canPay ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 0,
                    variant: "quiet",
                    "data-act": "lien-pay",
                    onClick: ($event) => vue.unref(post)("lienPay", { pledgeId: n.id })
                  }, {
                    default: vue.withCtx(() => [
                      _cache[0] || (_cache[0] = vue.createTextVNode("Pay ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_2$i,
                        vue.toDisplayString(vue.unref(money)(n.amount)),
                        1
                        /* TEXT */
                      ),
                      _cache[1] || (_cache[1] = vue.createTextVNode(" to keep it"))
                    ]),
                    _: 2
                    /* DYNAMIC */
                  }, 1032, ["onClick"])) : vue.createCommentVNode("v-if", true)
                ], 8, _hoisted_1$j);
              }),
              128
              /* KEYED_FRAGMENT */
            )),
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(list.value, (w) => {
                return vue.openBlock(), vue.createElementBlock("div", {
                  key: w.l.id,
                  class: "bk-warn"
                }, [
                  w.kind === "called" ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_3$i, [
                    vue.createElementVNode(
                      "b",
                      null,
                      "Your loan at " + vue.toDisplayString(w.l.branchLabel) + " has been called in.",
                      1
                      /* TEXT */
                    ),
                    _cache[2] || (_cache[2] = vue.createTextVNode(" What you put up is no longer yours: ")),
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(w.moved),
                      1
                      /* TEXT */
                    ),
                    _cache[3] || (_cache[3] = vue.createTextVNode(". You have ")),
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(vue.unref(days)(w.l.called_days)),
                      1
                      /* TEXT */
                    ),
                    _cache[4] || (_cache[4] = vue.createTextVNode(" to pay ")),
                    vue.createElementVNode(
                      "span",
                      _hoisted_4$i,
                      vue.toDisplayString(vue.unref(money)(w.l.payoff)),
                      1
                      /* TEXT */
                    ),
                    _cache[5] || (_cache[5] = vue.createTextVNode(" or get it back. ")),
                    vue.unref(S).data.frozen ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        vue.createTextVNode(" Until then you can pay in, but not take out.")
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true)
                  ])) : w.kind === "missed" ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_5$i, [
                    vue.createElementVNode(
                      "b",
                      null,
                      "Payment missed at " + vue.toDisplayString(w.l.branchLabel) + ".",
                      1
                      /* TEXT */
                    ),
                    _cache[7] || (_cache[7] = vue.createTextVNode()),
                    vue.createElementVNode(
                      "span",
                      _hoisted_6$h,
                      vue.toDisplayString(vue.unref(money)(w.l.due_now)),
                      1
                      /* TEXT */
                    ),
                    _cache[8] || (_cache[8] = vue.createTextVNode(" could not be taken from your account there. You have ")),
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(vue.unref(days)(w.l.grace_days)),
                      1
                      /* TEXT */
                    ),
                    _cache[9] || (_cache[9] = vue.createTextVNode(" to pay")),
                    w.what ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        _cache[6] || (_cache[6] = vue.createTextVNode(" or your valuables will be taken: ")),
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(w.what),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createTextVNode(" or the loan defaults")
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )),
                    _cache[10] || (_cache[10] = vue.createTextVNode(". "))
                  ])) : (vue.openBlock(), vue.createElementBlock("span", _hoisted_7$h, [
                    vue.createElementVNode(
                      "b",
                      null,
                      "Your loan at " + vue.toDisplayString(w.l.branchLabel) + " has defaulted.",
                      1
                      /* TEXT */
                    ),
                    w.what ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        _cache[11] || (_cache[11] = vue.createTextVNode(" The bank may take ")),
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(w.what),
                          1
                          /* TEXT */
                        ),
                        _cache[12] || (_cache[12] = vue.createTextVNode(" at any moment."))
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createElementVNode(
                          "span",
                          _hoisted_8$g,
                          vue.toDisplayString(vue.unref(money)(w.l.remaining)),
                          1
                          /* TEXT */
                        ),
                        _cache[13] || (_cache[13] = vue.createTextVNode(" is still owed."))
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )),
                    _cache[14] || (_cache[14] = vue.createTextVNode(" Paying what is due brings it back. "))
                  ])),
                  w.kind === "called" ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 3,
                    variant: "quiet",
                    "data-act": "warn-payoff",
                    onClick: ($event) => vue.unref(post)("loanRepay", { loanId: w.l.id, amount: w.l.payoff })
                  }, {
                    default: vue.withCtx(() => _cache[15] || (_cache[15] = [
                      vue.createTextVNode("Pay it off")
                    ])),
                    _: 2
                    /* DYNAMIC */
                  }, 1032, ["onClick"])) : (vue.openBlock(), vue.createBlock(_component_PgButton, {
                    key: 4,
                    variant: "quiet",
                    "data-act": "warn-paydue",
                    onClick: ($event) => vue.unref(post)("loanPayDue", { loanId: w.l.id })
                  }, {
                    default: vue.withCtx(() => [
                      _cache[16] || (_cache[16] = vue.createTextVNode("Pay ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_9$f,
                        vue.toDisplayString(vue.unref(money)(w.l.due_now)),
                        1
                        /* TEXT */
                      ),
                      _cache[17] || (_cache[17] = vue.createTextVNode(" now"))
                    ]),
                    _: 2
                    /* DYNAMIC */
                  }, 1032, ["onClick"]))
                ]);
              }),
              128
              /* KEYED_FRAGMENT */
            ))
          ],
          64
          /* STABLE_FRAGMENT */
        );
      };
    }
  };
  const _hoisted_1$i = { class: "bk-page" };
  const _hoisted_2$h = { class: "bk-cols" };
  const _hoisted_3$h = { class: "bk-col" };
  const _hoisted_4$h = { class: "pg-list" };
  const _hoisted_5$h = { class: "pg-row-title" };
  const _hoisted_6$g = { class: "pg-row-sub" };
  const _hoisted_7$g = { class: "bk-held" };
  const _hoisted_8$f = { class: "pg-price bk-big" };
  const _hoisted_9$e = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_10$d = { class: "bk-col" };
  const _hoisted_11$c = { class: "bk-quick" };
  const _hoisted_12$b = { class: "pg-num" };
  const _hoisted_13$a = { class: "pg-line" };
  const _hoisted_14$9 = { class: "pg-line" };
  const _hoisted_15$9 = { class: "pg-text" };
  const _sfc_main$j = {
    __name: "Counter",
    setup(__props) {
      const amount = vue.ref("");
      const to = vue.ref("");
      const transferAmount = vue.ref("");
      const rates = vue.computed(() => S.data && S.data.rates || {});
      const held = (a) => Number((S.data && S.data.held || {})[a.branch]) || 0;
      const sum = (v) => {
        v = Number(v);
        return isFinite(v) && v > 0 ? Math.round(v * 100) / 100 : 0;
      };
      function counter(name) {
        const a = sum(amount.value);
        if (a) post(name, { amount: a });
      }
      function transfer() {
        const a = sum(transferAmount.value);
        if (a) post("transfer", { to: to.value, amount: a });
      }
      return (_ctx, _cache) => {
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$i, [
          vue.createVNode(_sfc_main$k),
          vue.createElementVNode("div", _hoisted_2$h, [
            vue.createElementVNode("div", _hoisted_3$h, [
              _cache[7] || (_cache[7] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Your accounts",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_4$h, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(S).data.accounts || [], (a) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: a.branch,
                      current: a.branch === vue.unref(S).branch,
                      dim: !a.open,
                      "data-account": a.branch
                    }, {
                      actions: vue.withCtx(() => [
                        vue.createElementVNode(
                          "b",
                          _hoisted_8$f,
                          vue.toDisplayString(a.open ? vue.unref(money)(a.balance) : "—"),
                          1
                          /* TEXT */
                        )
                      ]),
                      default: vue.withCtx(() => [
                        vue.createElementVNode(
                          "div",
                          _hoisted_5$h,
                          vue.toDisplayString(a.label),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("div", _hoisted_6$g, [
                          vue.createTextVNode(
                            vue.toDisplayString(a.branch === vue.unref(S).branch ? "This counter" : a.open ? "Account open" : "No account"),
                            1
                            /* TEXT */
                          ),
                          held(a) > 0 ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              _cache[6] || (_cache[6] = vue.createTextVNode(" · ")),
                              vue.createElementVNode(
                                "b",
                                _hoisted_7$g,
                                vue.toDisplayString(vue.unref(money)(held(a))) + " held by the bank against a loan",
                                1
                                /* TEXT */
                              )
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : vue.createCommentVNode("v-if", true)
                        ])
                      ]),
                      _: 2
                      /* DYNAMIC */
                    }, 1032, ["current", "dim", "data-account"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ]),
              rates.value.withdrawalLevy > 0 ? (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_9$e,
                "Withdrawal levy " + vue.toDisplayString(rates.value.withdrawalLevy) + "%.",
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createElementVNode("div", _hoisted_10$d, [
              _cache[12] || (_cache[12] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "At this counter",
                -1
                /* HOISTED */
              )),
              vue.createVNode(_component_PgInput, {
                modelValue: amount.value,
                "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => amount.value = $event),
                label: "Amount",
                type: "number",
                min: "0",
                placeholder: "0.00",
                "data-field": "counter-amount"
              }, null, 8, ["modelValue"]),
              vue.createElementVNode("div", _hoisted_11$c, [
                (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList([10, 50, 100], (q) => {
                    return vue.createVNode(_component_PgButton, {
                      key: q,
                      variant: "quiet",
                      onClick: ($event) => amount.value = q
                    }, {
                      default: vue.withCtx(() => [
                        vue.createElementVNode(
                          "span",
                          _hoisted_12$b,
                          vue.toDisplayString(vue.unref(S).currency) + vue.toDisplayString(q),
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 2
                      /* DYNAMIC */
                    }, 1032, ["onClick"]);
                  }),
                  64
                  /* STABLE_FRAGMENT */
                )),
                vue.createVNode(_component_PgButton, {
                  variant: "quiet",
                  onClick: _cache[1] || (_cache[1] = ($event) => amount.value = vue.unref(S).data.cash || 0)
                }, {
                  default: vue.withCtx(() => _cache[8] || (_cache[8] = [
                    vue.createTextVNode("All cash")
                  ])),
                  _: 1
                  /* STABLE */
                })
              ]),
              vue.createElementVNode("div", _hoisted_13$a, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "deposit",
                  onClick: _cache[2] || (_cache[2] = ($event) => counter("deposit"))
                }, {
                  default: vue.withCtx(() => _cache[9] || (_cache[9] = [
                    vue.createTextVNode("Deposit")
                  ])),
                  _: 1
                  /* STABLE */
                }),
                vue.createVNode(_component_PgButton, {
                  "data-act": "withdraw",
                  onClick: _cache[3] || (_cache[3] = ($event) => counter("withdraw"))
                }, {
                  default: vue.withCtx(() => _cache[10] || (_cache[10] = [
                    vue.createTextVNode("Withdraw")
                  ])),
                  _: 1
                  /* STABLE */
                })
              ]),
              _cache[13] || (_cache[13] = vue.createElementVNode(
                "h2",
                { class: "pg-label bk-gap" },
                [
                  vue.createTextVNode("Transfer to another holder "),
                  vue.createElementVNode("span", { class: "bk-plain" }, "(this branch, immediate)")
                ],
                -1
                /* HOISTED */
              )),
              vue.createVNode(_component_PgInput, {
                modelValue: to.value,
                "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => to.value = $event),
                label: "Account holder",
                placeholder: "First Last",
                "data-field": "transfer-to"
              }, null, 8, ["modelValue"]),
              vue.createVNode(_component_PgInput, {
                modelValue: transferAmount.value,
                "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => transferAmount.value = $event),
                label: "Amount",
                type: "number",
                min: "0",
                placeholder: "0.00",
                "data-field": "transfer-amount"
              }, null, 8, ["modelValue"]),
              vue.createElementVNode("div", _hoisted_14$9, [
                vue.createVNode(_component_PgButton, {
                  "data-act": "transfer",
                  onClick: transfer
                }, {
                  default: vue.withCtx(() => _cache[11] || (_cache[11] = [
                    vue.createTextVNode("Transfer")
                  ])),
                  _: 1
                  /* STABLE */
                }),
                vue.createElementVNode(
                  "span",
                  _hoisted_15$9,
                  "Fee " + vue.toDisplayString(rates.value.transferFeePct || 0) + "% (at least " + vue.toDisplayString(vue.unref(money)(rates.value.transferFeeMin || 0)) + ")",
                  1
                  /* TEXT */
                )
              ])
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$h = { class: "bk-page" };
  const _hoisted_2$g = { class: "bk-cols" };
  const _hoisted_3$g = { class: "bk-col" };
  const _hoisted_4$g = { class: "pg-text" };
  const _hoisted_5$g = { class: "pg-field" };
  const _hoisted_6$f = { class: "pg-field" };
  const _hoisted_7$f = { class: "pg-line" };
  const _hoisted_8$e = { class: "pg-text" };
  const _hoisted_9$d = { class: "bk-col" };
  const _hoisted_10$c = { class: "pg-list" };
  const _hoisted_11$b = { class: "pg-row-title bk-plain-title" };
  const _hoisted_12$a = { class: "pg-row-sub" };
  const _sfc_main$i = {
    __name: "Wires",
    setup(__props) {
      const rates = vue.computed(() => S.data.rates || {});
      const branches = vue.computed(() => (S.data.branches || []).filter((b) => b.id !== S.branch).map((b) => ({ value: b.id, label: b.label })));
      const toBranch = vue.ref(null);
      vue.watch(branches, (l) => {
        if (!l.some((b) => b.value === toBranch.value)) toBranch.value = l.length ? l[0].value : null;
      }, { immediate: true });
      const name = vue.ref("");
      const amount = vue.ref("");
      const fee = vue.computed(() => {
        const a = Number(amount.value) || 0;
        return a > 0 ? `Fee ${money(Math.max(rates.value.wireFeeMin || 0, a * (rates.value.wireFeePct || 0) / 100))}` : "";
      });
      function send() {
        const a = Number(amount.value);
        const amt = isFinite(a) && a > 0 ? Math.round(a * 100) / 100 : 0;
        if (amt && toBranch.value) post("wire", { toBranch: toBranch.value, to: String(name.value).trim() || null, amount: amt });
      }
      const route = (w) => w.outgoing ? `${w.fromLabel} → ${w.toLabel}${w.to_char !== w.charidentifier ? ` (to ${w.toName})` : ""}` : `From ${w.fromName}, ${w.fromLabel} → ${w.toLabel}`;
      return (_ctx, _cache) => {
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$h, [
          vue.createElementVNode("div", _hoisted_2$g, [
            vue.createElementVNode("div", _hoisted_3$g, [
              _cache[6] || (_cache[6] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Send a wire",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode(
                "p",
                _hoisted_4$g,
                "A wire leaves at once and arrives after about " + vue.toDisplayString(vue.unref(hours)(rates.value.wireHours)) + ". Fee " + vue.toDisplayString(rates.value.wireFeePct || 0) + "%, at least " + vue.toDisplayString(vue.unref(money)(rates.value.wireFeeMin || 0)) + ".",
                1
                /* TEXT */
              ),
              vue.createElementVNode("label", _hoisted_5$g, [
                _cache[3] || (_cache[3] = vue.createElementVNode(
                  "span",
                  { class: "pg-label" },
                  "To branch",
                  -1
                  /* HOISTED */
                )),
                vue.createVNode(_component_PgSwitcher, {
                  modelValue: toBranch.value,
                  "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => toBranch.value = $event),
                  options: branches.value,
                  "data-field": "wire-to"
                }, null, 8, ["modelValue", "options"])
              ]),
              vue.createElementVNode("label", _hoisted_6$f, [
                _cache[4] || (_cache[4] = vue.createElementVNode(
                  "span",
                  { class: "pg-label" },
                  [
                    vue.createTextVNode("To holder "),
                    vue.createElementVNode("span", { class: "bk-plain" }, "(blank = your own account)")
                  ],
                  -1
                  /* HOISTED */
                )),
                vue.withDirectives(vue.createElementVNode(
                  "input",
                  {
                    "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => name.value = $event),
                    class: "pg-input",
                    type: "text",
                    placeholder: "First Last",
                    "data-field": "wire-name"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ), [
                  [vue.vModelText, name.value]
                ])
              ]),
              vue.createVNode(_component_PgInput, {
                modelValue: amount.value,
                "onUpdate:modelValue": _cache[2] || (_cache[2] = ($event) => amount.value = $event),
                label: "Amount",
                type: "number",
                min: "0",
                placeholder: "0.00",
                "data-field": "wire-amount"
              }, null, 8, ["modelValue"]),
              vue.createElementVNode("div", _hoisted_7$f, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "wire",
                  onClick: send
                }, {
                  default: vue.withCtx(() => _cache[5] || (_cache[5] = [
                    vue.createTextVNode("Send wire")
                  ])),
                  _: 1
                  /* STABLE */
                }),
                vue.createElementVNode(
                  "span",
                  _hoisted_8$e,
                  vue.toDisplayString(fee.value),
                  1
                  /* TEXT */
                )
              ])
            ]),
            vue.createElementVNode("div", _hoisted_9$d, [
              _cache[8] || (_cache[8] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "In transit",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_10$c, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(vue.unref(S).data.wires || [], (w, i) => {
                    return vue.openBlock(), vue.createBlock(
                      _component_PgRow,
                      { key: i },
                      {
                        actions: vue.withCtx(() => [
                          vue.createElementVNode(
                            "b",
                            {
                              class: vue.normalizeClass(["pg-num", w.outgoing ? "pg-loss" : "pg-gain"])
                            },
                            vue.toDisplayString(w.outgoing ? "-" : "+") + vue.toDisplayString(vue.unref(money)(w.amount)),
                            3
                            /* TEXT, CLASS */
                          )
                        ]),
                        default: vue.withCtx(() => [
                          vue.createElementVNode(
                            "div",
                            _hoisted_11$b,
                            vue.toDisplayString(route(w)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "div",
                            _hoisted_12$a,
                            "Arrives in " + vue.toDisplayString(w.arrivesIn),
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
                )),
                !(vue.unref(S).data.wires || []).length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => _cache[7] || (_cache[7] = [
                    vue.createTextVNode("Nothing in transit.")
                  ])),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$g = { class: "bk-page" };
  const _hoisted_2$f = { class: "pg-line bk-toolbar" };
  const _hoisted_3$f = { class: "pg-muted pg-num" };
  const _hoisted_4$f = { class: "pg-table-wrap pg-grow" };
  const _hoisted_5$f = { class: "pg-table bk-table" };
  const _hoisted_6$e = { class: "pg-num" };
  const _hoisted_7$e = { class: "bk-r pg-num" };
  const _hoisted_8$d = { key: 0 };
  const _sfc_main$h = {
    __name: "Statement",
    setup(__props) {
      const branch = vue.ref("all");
      const kind = vue.ref("all");
      const page = vue.ref(1);
      const rows = vue.ref([]);
      const branches = vue.computed(() => [{ value: "all", label: "All branches" }].concat((S.data.branches || []).map((b) => ({ value: b.id, label: b.label }))));
      const kinds = [{ value: "all", label: "All entries" }].concat(STATEMENT_KINDS.map((k) => ({ value: k, label: kindLabel(k) })));
      function load(p) {
        page.value = Math.max(1, p || 1);
        post("history", { branch: branch.value, kind: kind.value, page: page.value });
      }
      vue.watch([branch, kind], () => load(1));
      vue.watch(() => S.tab, (t) => {
        if (t === "history") load(1);
      });
      ui.onMessage("history", (m) => {
        page.value = m.page || 1;
        rows.value = m.rows || [];
      });
      return (_ctx, _cache) => {
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$g, [
          vue.createElementVNode("div", _hoisted_2$f, [
            vue.createVNode(_component_PgSwitcher, {
              modelValue: branch.value,
              "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => branch.value = $event),
              options: branches.value,
              "data-field": "hist-branch"
            }, null, 8, ["modelValue", "options"]),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: kind.value,
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => kind.value = $event),
              options: vue.unref(kinds),
              "data-field": "hist-kind"
            }, null, 8, ["modelValue", "options"]),
            _cache[6] || (_cache[6] = vue.createElementVNode(
              "span",
              { class: "pg-grow" },
              null,
              -1
              /* HOISTED */
            )),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "hist-prev",
              onClick: _cache[2] || (_cache[2] = ($event) => load(page.value - 1))
            }, {
              default: vue.withCtx(() => _cache[4] || (_cache[4] = [
                vue.createTextVNode("‹ Newer")
              ])),
              _: 1
              /* STABLE */
            }),
            vue.createElementVNode(
              "span",
              _hoisted_3$f,
              "Page " + vue.toDisplayString(page.value),
              1
              /* TEXT */
            ),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "hist-next",
              onClick: _cache[3] || (_cache[3] = ($event) => load(page.value + 1))
            }, {
              default: vue.withCtx(() => _cache[5] || (_cache[5] = [
                vue.createTextVNode("Older ›")
              ])),
              _: 1
              /* STABLE */
            })
          ]),
          vue.createElementVNode("div", _hoisted_4$f, [
            vue.createElementVNode("table", _hoisted_5$f, [
              _cache[8] || (_cache[8] = vue.createElementVNode(
                "thead",
                null,
                [
                  vue.createElementVNode("tr", null, [
                    vue.createElementVNode("th", null, "Date"),
                    vue.createElementVNode("th", null, "Branch"),
                    vue.createElementVNode("th", null, "Entry"),
                    vue.createElementVNode("th", null, "Note"),
                    vue.createElementVNode("th", { class: "bk-r" }, "Amount"),
                    vue.createElementVNode("th", { class: "bk-r" }, "Balance")
                  ])
                ],
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("tbody", null, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(rows.value, (r, i) => {
                    return vue.openBlock(), vue.createElementBlock("tr", { key: i }, [
                      vue.createElementVNode(
                        "td",
                        _hoisted_6$e,
                        vue.toDisplayString(vue.unref(when)(r.at)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(r.branchLabel),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(vue.unref(kindLabel)(r.kind)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        null,
                        vue.toDisplayString(r.note || ""),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "td",
                        {
                          class: vue.normalizeClass(["bk-r pg-num", Number(r.amount) < 0 ? "pg-loss" : "pg-gain"])
                        },
                        vue.toDisplayString(vue.unref(money)(r.amount)),
                        3
                        /* TEXT, CLASS */
                      ),
                      vue.createElementVNode(
                        "td",
                        _hoisted_7$e,
                        vue.toDisplayString(r.balance_after == null ? "" : vue.unref(money)(r.balance_after)),
                        1
                        /* TEXT */
                      )
                    ]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !rows.value.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_8$d, _cache[7] || (_cache[7] = [
                  vue.createElementVNode(
                    "td",
                    {
                      colspan: "6",
                      class: "pg-empty"
                    },
                    "Nothing on this page.",
                    -1
                    /* HOISTED */
                  )
                ]))) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$f = { class: "bk-page" };
  const _hoisted_2$e = { class: "bk-vault" };
  const _hoisted_3$e = { class: "pg-stack" };
  const _hoisted_4$e = { class: "pg-text" };
  const _hoisted_5$e = {
    class: "pg-num",
    "data-sb-slots": ""
  };
  const _hoisted_6$d = { class: "pg-num" };
  const _hoisted_7$d = { class: "pg-line" };
  const _hoisted_8$c = { class: "pg-line" };
  const _hoisted_9$c = { class: "pg-text bk-under" };
  const _sfc_main$g = {
    __name: "SafeBox",
    setup(__props) {
      const sb = vue.computed(() => S.data.safebox || {});
      const count = vue.ref(5);
      const n = vue.computed(() => Math.max(1, parseInt(count.value) || 1));
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgInput = vue.resolveComponent("PgInput");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$f, [
          vue.createElementVNode("div", _hoisted_2$e, [
            _cache[10] || (_cache[10] = vue.createElementVNode(
              "div",
              {
                class: "bk-vault-door",
                "aria-hidden": "true"
              },
              [
                vue.createElementVNode("div", { class: "bk-vault-wheel" })
              ],
              -1
              /* HOISTED */
            )),
            vue.createElementVNode("div", _hoisted_3$e, [
              _cache[8] || (_cache[8] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Safe deposit box",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("p", _hoisted_4$e, [
                _cache[3] || (_cache[3] = vue.createTextVNode("Your box at this branch holds ")),
                vue.createElementVNode(
                  "b",
                  _hoisted_5$e,
                  vue.toDisplayString(sb.value.slots || 0),
                  1
                  /* TEXT */
                ),
                _cache[4] || (_cache[4] = vue.createTextVNode(" items (")),
                vue.createElementVNode(
                  "span",
                  _hoisted_6$d,
                  vue.toDisplayString(sb.value.maxSlots || 0),
                  1
                  /* TEXT */
                ),
                _cache[5] || (_cache[5] = vue.createTextVNode(" at most)."))
              ]),
              vue.createElementVNode("div", _hoisted_7$d, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "safebox-open",
                  onClick: _cache[0] || (_cache[0] = ($event) => vue.unref(post)("safeboxOpen"))
                }, {
                  default: vue.withCtx(() => _cache[6] || (_cache[6] = [
                    vue.createTextVNode("Open the box")
                  ])),
                  _: 1
                  /* STABLE */
                })
              ]),
              _cache[9] || (_cache[9] = vue.createElementVNode(
                "h2",
                { class: "pg-label bk-gap" },
                "Rent more room",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_8$c, [
                vue.createVNode(_component_PgInput, {
                  modelValue: count.value,
                  "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => count.value = $event),
                  label: "Slots",
                  type: "number",
                  min: "1",
                  class: "bk-narrow",
                  "data-field": "sb-count"
                }, null, 8, ["modelValue"]),
                vue.createVNode(_component_PgButton, {
                  class: "bk-under",
                  "data-act": "safebox-buy",
                  onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(post)("safeboxBuy", { count: n.value }))
                }, {
                  default: vue.withCtx(() => _cache[7] || (_cache[7] = [
                    vue.createTextVNode("Buy")
                  ])),
                  _: 1
                  /* STABLE */
                }),
                vue.createElementVNode(
                  "span",
                  _hoisted_9$c,
                  vue.toDisplayString(vue.unref(money)(n.value * (sb.value.slotPrice || 0))) + " for " + vue.toDisplayString(n.value) + " slot" + vue.toDisplayString(n.value > 1 ? "s" : ""),
                  1
                  /* TEXT */
                )
              ])
            ])
          ])
        ]);
      };
    }
  };
  const _sfc_main$f = {
    __name: "ConfirmButton",
    props: { variant: { type: String, default: "danger" } },
    emits: ["confirm"],
    setup(__props, { emit: __emit }) {
      const emit = __emit;
      const armed = vue.ref(false);
      let timer = null;
      function press() {
        if (armed.value) {
          clearTimeout(timer);
          armed.value = false;
          emit("confirm");
          return;
        }
        armed.value = true;
        timer = setTimeout(() => {
          armed.value = false;
        }, 4e3);
      }
      vue.onBeforeUnmount(() => clearTimeout(timer));
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createBlock(_component_PgButton, {
          variant: __props.variant,
          "data-armed": armed.value ? 1 : 0,
          onClick: press
        }, {
          default: vue.withCtx(() => [
            armed.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createTextVNode("Press again to confirm")
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.renderSlot(_ctx.$slots, "default", { key: 1 })
          ]),
          _: 3
          /* FORWARDED */
        }, 8, ["variant", "data-armed"]);
      };
    }
  };
  const _hoisted_1$e = ["data-loan"];
  const _hoisted_2$d = { class: "bk-note-head" };
  const _hoisted_3$d = { class: "pg-num" };
  const _hoisted_4$d = { class: "pg-num" };
  const _hoisted_5$d = { class: "bk-line" };
  const _hoisted_6$c = { class: "pg-num" };
  const _hoisted_7$c = { class: "bk-line" };
  const _hoisted_8$b = { class: "pg-num" };
  const _hoisted_9$b = {
    key: 0,
    class: "bk-line"
  };
  const _hoisted_10$b = {
    key: 1,
    class: "bk-line bk-late"
  };
  const _hoisted_11$a = { class: "pg-num" };
  const _hoisted_12$9 = {
    key: 2,
    class: "bk-line bk-late"
  };
  const _hoisted_13$9 = {
    key: 3,
    class: "bk-note-actions"
  };
  const _hoisted_14$8 = ["placeholder"];
  const _hoisted_15$8 = { class: "pg-num" };
  const _hoisted_16$8 = {
    key: 4,
    class: "bk-note-actions"
  };
  const _sfc_main$e = {
    __name: "LoanNote",
    props: {
      loan: { type: Object, required: true },
      mine: { type: Boolean, default: false }
    },
    setup(__props) {
      const props = __props;
      const l = vue.computed(() => props.loan);
      const st = vue.computed(() => l.value.state || "active");
      const periodic = vue.computed(() => l.value.interest_mode === "periodic");
      const open = vue.computed(() => live(l.value));
      const pill = vue.computed(() => ({ active: "accent", paid: "success", cancelled: "" })[st.value] ?? "danger");
      const put = vue.computed(() => (l.value.collateral || []).filter((c) => c.state === "pledged" || c.state === "seized").map((c) => `${c.item_name}${c.cash ? "" : ` (${c.type_label})`}${c.state === "seized" ? ", taken" : c.gone ? ", no longer exists" : c.moved ? `, now held by ${c.holderName || "someone else"}` : ""}`).join("; "));
      const amount = vue.ref("");
      function repay() {
        const amt = Number(amount.value) || 0;
        if (amt > 0) post("loanRepay", { loanId: l.value.id, amount: amt });
        else toast("Type an amount to pay first.");
      }
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", {
          class: "bk-note pg-box",
          "data-loan": l.value.id
        }, [
          vue.createElementVNode("div", _hoisted_2$d, [
            vue.createElementVNode("b", null, [
              vue.createElementVNode(
                "span",
                _hoisted_3$d,
                vue.toDisplayString(vue.unref(money)(l.value.amount)),
                1
                /* TEXT */
              ),
              _cache[5] || (_cache[5] = vue.createTextVNode(" at ")),
              vue.createElementVNode(
                "span",
                _hoisted_4$d,
                vue.toDisplayString(l.value.rate_pct) + "%",
                1
                /* TEXT */
              ),
              vue.createTextVNode(
                vue.toDisplayString(periodic.value ? " per payment" : ""),
                1
                /* TEXT */
              )
            ]),
            vue.createVNode(_component_PgPill, { variant: pill.value }, {
              default: vue.withCtx(() => [
                vue.createTextVNode(
                  vue.toDisplayString(vue.unref(LOAN_STATE)[st.value] || st.value),
                  1
                  /* TEXT */
                )
              ]),
              _: 1
              /* STABLE */
            }, 8, ["variant"])
          ]),
          vue.createElementVNode("div", _hoisted_5$d, [
            vue.createTextVNode(
              vue.toDisplayString(l.value.branchLabel) + " · ",
              1
              /* TEXT */
            ),
            open.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createTextVNode(
                  vue.toDisplayString(l.value.payments_remaining) + " of " + vue.toDisplayString(l.value.payments_total) + " payments left · next " + vue.toDisplayString(l.value.next_at ? vue.unref(when)(l.value.next_at) : "—") + ": ",
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "b",
                  _hoisted_6$c,
                  vue.toDisplayString(vue.unref(money)(l.value.due_now)),
                  1
                  /* TEXT */
                ),
                periodic.value ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createTextVNode(
                      " (includes " + vue.toDisplayString(l.value.rate_pct) + "% interest on what is owed)",
                      1
                      /* TEXT */
                    )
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
                vue.createTextVNode(
                  vue.toDisplayString(l.value.payments_total) + " payments · closed",
                  1
                  /* TEXT */
                )
              ],
              64
              /* STABLE_FRAGMENT */
            ))
          ]),
          vue.createElementVNode("div", _hoisted_7$c, [
            _cache[6] || (_cache[6] = vue.createTextVNode("Still owed: ")),
            vue.createElementVNode(
              "b",
              _hoisted_8$b,
              vue.toDisplayString(vue.unref(money)(l.value.remaining)),
              1
              /* TEXT */
            ),
            l.value.purpose ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createTextVNode(
                  " · “" + vue.toDisplayString(l.value.purpose) + "”",
                  1
                  /* TEXT */
                )
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true),
            !__props.mine && l.value.borrowerName ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                vue.createTextVNode(
                  " · " + vue.toDisplayString(l.value.borrowerName),
                  1
                  /* TEXT */
                )
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true),
            l.value.lenderName ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 2 },
              [
                vue.createTextVNode(
                  " · issued by " + vue.toDisplayString(l.value.lenderName),
                  1
                  /* TEXT */
                )
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ]),
          put.value ? (vue.openBlock(), vue.createElementBlock(
            "div",
            _hoisted_9$b,
            "Put up: " + vue.toDisplayString(put.value),
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          st.value === "active" && l.value.called ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_10$b, [
            vue.createTextVNode(
              "Called in · " + vue.toDisplayString(vue.unref(days)(l.value.called_days)) + " to pay ",
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "span",
              _hoisted_11$a,
              vue.toDisplayString(vue.unref(money)(l.value.payoff)),
              1
              /* TEXT */
            ),
            _cache[7] || (_cache[7] = vue.createTextVNode(" or get it back"))
          ])) : !__props.mine && st.value === "active" && l.value.grace_days !== void 0 ? (vue.openBlock(), vue.createElementBlock(
            "div",
            _hoisted_12$9,
            "Payment missed · " + vue.toDisplayString(vue.unref(days)(l.value.grace_days)) + " of grace left",
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          __props.mine && open.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_13$9, [
            vue.withDirectives(vue.createElementVNode("input", {
              "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => amount.value = $event),
              class: "pg-input bk-repay",
              type: "number",
              min: "0",
              step: "0.01",
              placeholder: vue.unref(money)(l.value.remaining)
            }, null, 8, _hoisted_14$8), [
              [vue.vModelText, amount.value]
            ]),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "loan-repay",
              onClick: repay
            }, {
              default: vue.withCtx(() => _cache[8] || (_cache[8] = [
                vue.createTextVNode("Pay this amount")
              ])),
              _: 1
              /* STABLE */
            }),
            vue.createVNode(_component_PgButton, {
              variant: "quiet",
              "data-act": "loan-paydue",
              onClick: _cache[1] || (_cache[1] = ($event) => vue.unref(post)("loanPayDue", { loanId: l.value.id }))
            }, {
              default: vue.withCtx(() => [
                _cache[9] || (_cache[9] = vue.createTextVNode("Pay ")),
                vue.createElementVNode(
                  "span",
                  _hoisted_15$8,
                  vue.toDisplayString(vue.unref(money)(l.value.due_now)),
                  1
                  /* TEXT */
                ),
                _cache[10] || (_cache[10] = vue.createTextVNode(" now"))
              ]),
              _: 1
              /* STABLE */
            })
          ])) : !__props.mine ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_16$8, [
            st.value === "active" && l.value.payments_remaining === l.value.payments_total ? (vue.openBlock(), vue.createBlock(_sfc_main$f, {
              key: 0,
              "data-act": "desk-cancel",
              onConfirm: _cache[2] || (_cache[2] = ($event) => vue.unref(post)("deskCancel", { loanId: l.value.id }))
            }, {
              default: vue.withCtx(() => _cache[11] || (_cache[11] = [
                vue.createTextVNode("Cancel")
              ])),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            st.value === "defaulted" && put.value && vue.unref(S).canSeize ? (vue.openBlock(), vue.createBlock(_sfc_main$f, {
              key: 1,
              "data-act": "desk-seize",
              onConfirm: _cache[3] || (_cache[3] = ($event) => vue.unref(post)("deskSeize", { loanId: l.value.id }))
            }, {
              default: vue.withCtx(() => _cache[12] || (_cache[12] = [
                vue.createTextVNode("Seize collateral")
              ])),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            open.value && vue.unref(S).canSeize ? (vue.openBlock(), vue.createBlock(_sfc_main$f, {
              key: 2,
              "data-act": "desk-writeoff",
              onConfirm: _cache[4] || (_cache[4] = ($event) => vue.unref(post)("deskWriteOff", { loanId: l.value.id }))
            }, {
              default: vue.withCtx(() => _cache[13] || (_cache[13] = [
                vue.createTextVNode("Write off")
              ])),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true)
          ])) : vue.createCommentVNode("v-if", true)
        ], 8, _hoisted_1$e);
      };
    }
  };
  const _hoisted_1$d = {
    key: 0,
    class: "bk-credit pg-box"
  };
  const _hoisted_2$c = {
    viewBox: "0 0 200 112",
    "aria-hidden": "true"
  };
  const _hoisted_3$c = ["stroke-dasharray"];
  const _hoisted_4$c = { class: "bk-dial-score" };
  const _hoisted_5$c = { class: "pg-num" };
  const _hoisted_6$b = { class: "pg-label" };
  const _hoisted_7$b = { class: "bk-dial-ends pg-num" };
  const _hoisted_8$a = { class: "bk-credit-facts" };
  const _hoisted_9$a = { class: "pg-num" };
  const _hoisted_10$a = { class: "pg-muted" };
  const _hoisted_11$9 = { class: "bk-small pg-muted" };
  const _hoisted_12$8 = { class: "bk-small pg-muted" };
  const _hoisted_13$8 = {
    key: 1,
    class: "pg-text"
  };
  const _sfc_main$d = {
    __name: "CreditDial",
    props: {
      credit: { type: Object, default: null },
      compact: { type: Boolean, default: false },
      other: { type: Boolean, default: false }
    },
    setup(__props) {
      const props = __props;
      const BAND = { excellent: "Excellent", good: "Good", fair: "Fair", shaky: "Shaky", poor: "Poor" };
      const LEN = Math.PI * 80;
      const c = vue.computed(() => props.credit || {});
      const dash = vue.computed(() => {
        const frac = Math.max(0, Math.min(1, (c.value.score - c.value.min) / Math.max(1, c.value.max - c.value.min)));
        return `${(LEN * frac).toFixed(1)} ${LEN.toFixed(1)}`;
      });
      const rate = vue.computed(() => c.value.ratePct < c.value.baseRatePct ? `better than the usual ${c.value.baseRatePct}%` : c.value.ratePct > c.value.baseRatePct ? `above the usual ${c.value.baseRatePct}%` : "the usual rate");
      const history = vue.computed(() => {
        const x = c.value, n = (v, one, many) => v ? `${v} ${v === 1 ? one : many}` : "";
        return [
          n(x.onTime, "payment on time", "payments on time"),
          n(x.loansPaid, "loan paid off", "loans paid off"),
          n(x.missed, "missed", "missed"),
          n(x.defaults, "defaulted", "defaulted")
        ].filter(Boolean).join(" · ");
      });
      return (_ctx, _cache) => {
        return __props.credit && __props.credit.enabled ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_1$d, [
          vue.createElementVNode(
            "div",
            {
              class: vue.normalizeClass(["bk-dial", "is-" + c.value.band])
            },
            [
              (vue.openBlock(), vue.createElementBlock("svg", _hoisted_2$c, [
                _cache[0] || (_cache[0] = vue.createElementVNode(
                  "path",
                  {
                    class: "bk-dial-track",
                    d: "M20 100 A80 80 0 0 1 180 100"
                  },
                  null,
                  -1
                  /* HOISTED */
                )),
                vue.createElementVNode("path", {
                  class: "bk-dial-fill",
                  d: "M20 100 A80 80 0 0 1 180 100",
                  "stroke-dasharray": dash.value
                }, null, 8, _hoisted_3$c)
              ])),
              vue.createElementVNode("div", _hoisted_4$c, [
                vue.createElementVNode(
                  "b",
                  _hoisted_5$c,
                  vue.toDisplayString(c.value.score),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "span",
                  _hoisted_6$b,
                  vue.toDisplayString(BAND[c.value.band] || c.value.band),
                  1
                  /* TEXT */
                )
              ]),
              vue.createElementVNode("div", _hoisted_7$b, [
                vue.createElementVNode(
                  "span",
                  null,
                  vue.toDisplayString(c.value.min),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "span",
                  null,
                  vue.toDisplayString(c.value.max),
                  1
                  /* TEXT */
                )
              ])
            ],
            2
            /* CLASS */
          ),
          vue.createElementVNode("div", _hoisted_8$a, [
            vue.createElementVNode("div", null, [
              vue.createTextVNode(
                vue.toDisplayString(__props.other ? "Their rate" : "Your rate") + ": ",
                1
                /* TEXT */
              ),
              vue.createElementVNode(
                "b",
                _hoisted_9$a,
                vue.toDisplayString(c.value.ratePct) + "%",
                1
                /* TEXT */
              ),
              _cache[1] || (_cache[1] = vue.createTextVNode()),
              vue.createElementVNode(
                "span",
                _hoisted_10$a,
                vue.toDisplayString(rate.value),
                1
                /* TEXT */
              )
            ]),
            !__props.compact ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createElementVNode(
                  "div",
                  _hoisted_11$9,
                  vue.toDisplayString(history.value || "No history with the bank yet. It rises with each payment taken on its day, and when a loan that has run a while is paid off."),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode(
                  "div",
                  _hoisted_12$8,
                  "A better standing lowers your rate (down to " + vue.toDisplayString(c.value.bestRatePct) + "%) and raises what the bank lends against your property.",
                  1
                  /* TEXT */
                )
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ])
        ])) : !__props.compact ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_13$8, "The bank keeps no score here.")) : vue.createCommentVNode("v-if", true);
      };
    }
  };
  const _hoisted_1$c = { class: "bk-page" };
  const _hoisted_2$b = { class: "bk-cols" };
  const _hoisted_3$b = { class: "bk-col" };
  const _hoisted_4$b = {
    key: 0,
    class: "bk-chips"
  };
  const _hoisted_5$b = { class: "pg-num" };
  const _hoisted_6$a = { class: "pg-num" };
  const _hoisted_7$a = { class: "pg-stack" };
  const _hoisted_8$9 = {
    key: 0,
    class: "bk-col"
  };
  const _hoisted_9$9 = {
    class: "pg-text",
    "data-apply-note": ""
  };
  const _hoisted_10$9 = { class: "pg-line" };
  const _sfc_main$c = {
    __name: "Loans",
    setup(__props) {
      const view = vue.ref("open");
      const all = vue.computed(() => S.data.loans || []);
      const open = vue.computed(() => all.value.filter(live));
      const closed = vue.computed(() => all.value.filter((l) => !live(l)));
      const shown = vue.computed(() => view.value === "closed" && closed.value.length ? closed.value : open.value);
      const showing = vue.computed(() => view.value === "closed" && closed.value.length ? "closed" : "open");
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$c, [
          vue.createVNode(_sfc_main$k),
          vue.createElementVNode("div", _hoisted_2$b, [
            vue.createElementVNode("div", _hoisted_3$b, [
              _cache[5] || (_cache[5] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Your loans",
                -1
                /* HOISTED */
              )),
              closed.value.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_4$b, [
                vue.createElementVNode(
                  "button",
                  {
                    type: "button",
                    class: vue.normalizeClass(["bk-chip", { "is-on": showing.value === "open" }]),
                    "data-loan-view": "open",
                    onClick: _cache[0] || (_cache[0] = ($event) => view.value = "open")
                  },
                  [
                    _cache[3] || (_cache[3] = vue.createTextVNode("Open ")),
                    vue.createElementVNode(
                      "span",
                      _hoisted_5$b,
                      vue.toDisplayString(open.value.length),
                      1
                      /* TEXT */
                    )
                  ],
                  2
                  /* CLASS */
                ),
                vue.createElementVNode(
                  "button",
                  {
                    type: "button",
                    class: vue.normalizeClass(["bk-chip", { "is-on": showing.value === "closed" }]),
                    "data-loan-view": "closed",
                    onClick: _cache[1] || (_cache[1] = ($event) => view.value = "closed")
                  },
                  [
                    _cache[4] || (_cache[4] = vue.createTextVNode("Closed ")),
                    vue.createElementVNode(
                      "span",
                      _hoisted_6$a,
                      vue.toDisplayString(closed.value.length),
                      1
                      /* TEXT */
                    )
                  ],
                  2
                  /* CLASS */
                )
              ])) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_7$a, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(shown.value, (l) => {
                    return vue.openBlock(), vue.createBlock(_sfc_main$e, {
                      key: l.id,
                      loan: l,
                      mine: ""
                    }, null, 8, ["loan"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !shown.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(all.value.length ? "You have no open loans." : "You hold no loans."),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])
            ]),
            (vue.unref(S).data.modules || {}).apply ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_8$9, [
              _cache[7] || (_cache[7] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Your standing with the bank",
                -1
                /* HOISTED */
              )),
              vue.createVNode(_sfc_main$d, {
                credit: vue.unref(S).credit
              }, null, 8, ["credit"]),
              _cache[8] || (_cache[8] = vue.createElementVNode(
                "h2",
                { class: "pg-label bk-gap" },
                "Borrow",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode(
                "p",
                _hoisted_9$9,
                vue.toDisplayString(vue.unref(S).applyNote),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_10$9, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  class: "bk-bigbtn",
                  "data-act": "apply-open",
                  onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(post)("loanOptions"))
                }, {
                  default: vue.withCtx(() => _cache[6] || (_cache[6] = [
                    vue.createTextVNode("Apply for a loan")
                  ])),
                  _: 1
                  /* STABLE */
                })
              ])
            ])) : vue.createCommentVNode("v-if", true)
          ])
        ]);
      };
    }
  };
  const _hoisted_1$b = { class: "bk-la" };
  const _hoisted_2$a = { class: "pg-panel bk-la-panel" };
  const _hoisted_3$a = { class: "bk-la-head" };
  const _hoisted_4$a = { class: "pg-title" };
  const _hoisted_5$a = { class: "bk-steps" };
  const _hoisted_6$9 = { class: "pg-num" };
  const _hoisted_7$9 = { class: "bk-la-body pg-scroll" };
  const _hoisted_8$8 = { "data-la": "1" };
  const _hoisted_9$8 = { class: "bk-bubble-head" };
  const _hoisted_10$8 = {
    class: "bk-ico",
    viewBox: "0 0 32 32",
    "aria-hidden": "true"
  };
  const _hoisted_11$8 = { class: "pg-muted bk-small" };
  const _hoisted_12$7 = { class: "pg-num" };
  const _hoisted_13$7 = { class: "bk-cards" };
  const _hoisted_14$7 = ["data-card", "onClick"];
  const _hoisted_15$7 = { class: "bk-card-name" };
  const _hoisted_16$7 = { class: "bk-card-kind" };
  const _hoisted_17$7 = { class: "bk-card-worth" };
  const _hoisted_18$6 = { class: "pg-num" };
  const _hoisted_19$6 = { class: "bk-card-lend" };
  const _hoisted_20$6 = { class: "pg-num" };
  const _hoisted_21$5 = { class: "pg-num" };
  const _hoisted_22$5 = {
    key: 0,
    class: "bk-bubble"
  };
  const _hoisted_23$5 = { class: "bk-bubble-head" };
  const _hoisted_24$5 = { class: "pg-muted bk-small" };
  const _hoisted_25$5 = { class: "pg-num" };
  const _hoisted_26$5 = { class: "pg-text" };
  const _hoisted_27$5 = { class: "pg-num" };
  const _hoisted_28$5 = { class: "pg-line bk-wrap" };
  const _hoisted_29$5 = { class: "bk-amount is-small" };
  const _hoisted_30$5 = { class: "bk-chips" };
  const _hoisted_31$5 = {
    key: 2,
    class: "pg-text"
  };
  const _hoisted_32$5 = {
    class: "bk-terms",
    "data-la": "2"
  };
  const _hoisted_33$5 = { class: "pg-stack" };
  const _hoisted_34$5 = { class: "bk-amount" };
  const _hoisted_35$4 = ["max", "step", "value"];
  const _hoisted_36$4 = { class: "bk-chips" };
  const _hoisted_37$4 = ["onClick"];
  const _hoisted_38$3 = { class: "pg-text" };
  const _hoisted_39$3 = { class: "pg-num" };
  const _hoisted_40$2 = { class: "pg-field" };
  const _hoisted_41$2 = { class: "pg-field" };
  const _hoisted_42$2 = { class: "pg-field" };
  const _hoisted_43$2 = { class: "pg-stack" };
  const _hoisted_44$2 = {
    class: "pg-box bk-cost",
    "data-cost": ""
  };
  const _hoisted_45$2 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_46$2 = {
    key: 1,
    class: "pg-text pg-loss"
  };
  const _hoisted_47$2 = { class: "bk-costrow" };
  const _hoisted_48$2 = { class: "pg-num" };
  const _hoisted_49$2 = {
    class: "bk-costrow",
    "data-locked": ""
  };
  const _hoisted_50$2 = { class: "pg-num" };
  const _hoisted_51$2 = {
    class: "bk-costrow is-total",
    "data-gain": ""
  };
  const _hoisted_52$2 = { class: "bk-costrow" };
  const _hoisted_53$2 = { class: "pg-muted pg-num" };
  const _hoisted_54$2 = { class: "pg-num" };
  const _hoisted_55$2 = { class: "bk-costrow is-total" };
  const _hoisted_56$2 = { class: "pg-num" };
  const _hoisted_57$2 = { class: "bk-costrow" };
  const _hoisted_58$2 = { class: "pg-num" };
  const _hoisted_59$2 = {
    key: 1,
    class: "bk-costrow"
  };
  const _hoisted_60$2 = { class: "pg-num" };
  const _hoisted_61$2 = {
    key: 0,
    class: "bk-deed-wrap",
    "data-la": "3"
  };
  const _hoisted_62$2 = { class: "bk-deed-top" };
  const _hoisted_63$1 = { class: "bk-deed-title" };
  const _hoisted_64$1 = { class: "bk-deed-name" };
  const _hoisted_65$1 = { class: "bk-fig" };
  const _hoisted_66$1 = { class: "bk-fig" };
  const _hoisted_67$1 = { class: "bk-fig" };
  const _hoisted_68$1 = { class: "bk-fig" };
  const _hoisted_69$1 = { class: "bk-fig" };
  const _hoisted_70$1 = { class: "bk-fig" };
  const _hoisted_71$1 = { class: "bk-deed-list" };
  const _hoisted_72$1 = { class: "bk-deed-small" };
  const _hoisted_73$1 = { class: "bk-fig" };
  const _hoisted_74$1 = {
    key: 0,
    class: "bk-deed-row"
  };
  const _hoisted_75$1 = { class: "bk-fig" };
  const _hoisted_76$1 = {
    key: 0,
    "data-deed-gain": ""
  };
  const _hoisted_77 = { class: "bk-fig" };
  const _hoisted_78 = { class: "bk-fig" };
  const _hoisted_79 = { class: "bk-fig" };
  const _hoisted_80 = { class: "bk-deed-warn" };
  const _hoisted_81 = { class: "bk-deed-bank" };
  const _hoisted_82 = { class: "bk-deed-bottom" };
  const _hoisted_83 = { class: "bk-deed-sig" };
  const _hoisted_84 = { class: "bk-deed-hint" };
  const _hoisted_85 = { class: "bk-seal-hint" };
  const _hoisted_86 = { class: "bk-seal-mark" };
  const _hoisted_87 = { class: "bk-seal-ring" };
  const _hoisted_88 = { class: "bk-la-foot" };
  const _hoisted_89 = {
    class: "bk-tally",
    "data-tally": ""
  };
  const _hoisted_90 = { class: "pg-num" };
  const _hoisted_91 = { class: "pg-num" };
  const _hoisted_92 = { class: "pg-line" };
  const NO_GAIN = "You would gain nothing from this loan.";
  const _sfc_main$b = {
    __name: "LoanApp",
    setup(__props) {
      const o = S.la.o;
      const d = S.data;
      const bank = d.label || "the bank";
      const holder = d.player && d.player.name || "";
      const step = vue.ref(1);
      const picks = vue.reactive({});
      const cash = vue.ref(0);
      const cashText = vue.ref("");
      const amount = vue.ref("");
      const purpose = vue.ref("");
      const schedules = (o.schedules || (d.loanCfg || {}).schedules || []).map((s) => ({ value: s.key, label: s.label }));
      const termOptions = (o.terms || (d.loanCfg || {}).terms || []).map((t) => ({ value: t, label: `${t} payments` }));
      const schedule = vue.ref(schedules.length ? schedules[0].value : null);
      const terms = vue.ref(termOptions.length ? termOptions[0].value : 0);
      const signed = vue.ref(false);
      const pending = vue.ref(false);
      const note = vue.reactive({ text: "", ok: false, on: false });
      let noteTimer = null, doneTimer = null;
      function say(text, ok) {
        note.text = text;
        note.ok = !!ok;
        note.on = true;
        clearTimeout(noteTimer);
        noteTimer = setTimeout(() => {
          note.on = false;
        }, 5e3);
      }
      function close() {
        S.la = null;
      }
      vue.onBeforeUnmount(() => {
        clearTimeout(noteTimer);
        clearTimeout(doneTimer);
      });
      const keyOf = (it) => `${it.typeId}:${it.itemId}`;
      const groups = vue.computed(() => {
        const out = [], by = {};
        for (const it of o.items || []) {
          if (it.pledged || !it.priced) continue;
          if (!by[it.label]) out.push(by[it.label] = { label: it.label, items: [] });
          by[it.label].items.push(it);
        }
        return out;
      });
      const notShown = vue.computed(() => {
        const taken = (o.items || []).filter((it) => it.pledged).length;
        const noPrice = (o.items || []).filter((it) => !it.pledged && !it.priced).length;
        return [taken ? `${taken} already put up against a loan` : "", noPrice ? `${noPrice} the bank has no price for` : ""].filter(Boolean).join(", ");
      });
      const cashOn = !!(o.cash && o.cash.enabled);
      function iconOf(label) {
        const l = String(label || "").toLowerCase();
        return /hous|home|propert|land|ranch|cabin|shop|store/.test(l) ? "house" : /horse|stable|mount|mule|donkey/.test(l) ? "horse" : /wagon|cart|coach|carriage|buggy|boat|canoe/.test(l) ? "wheel" : "deed";
      }
      function pick(it) {
        const k = keyOf(it);
        if (picks[k]) delete picks[k];
        else picks[k] = it;
        sndPick();
      }
      function setCash(v) {
        const max = Number(o.balanceHere) || 0;
        cash.value = Math.max(0, Math.min(max, Math.round((Number(v) || 0) * 100) / 100));
        if (Number(v) > max) cashText.value = max;
      }
      vue.watch(cashText, setCash);
      function cashPart(frac) {
        cash.value = Math.floor((Number(o.balanceHere) || 0) * frac);
        cashText.value = cash.value || "";
      }
      const chosen = vue.computed(() => Object.keys(picks).map((k) => picks[k]));
      const limit = vue.computed(() => {
        const lend = chosen.value.reduce((s, it) => s + (Number(it.loanValue) || 0), 0);
        const cover = Math.round((lend + cash.value * (cashOn ? Number(o.cash.percent) || 0 : 0) / 100) * 100) / 100;
        return Math.max(0, Math.min(o.maxAmount, Math.floor((cover + (o.maxUnsecured || 0)) * 100) / 100));
      });
      const tally = vue.computed(() => {
        const n = chosen.value.length;
        return [n ? `${n} thing${n === 1 ? "" : "s"}` : "", cash.value > 0 ? `${money(cash.value)} in cash` : ""].filter(Boolean).join(" and ");
      });
      const amt = vue.computed(() => Math.round((Number(amount.value) || 0) * 100) / 100);
      const price = vue.computed(() => cost(amt.value, o.ratePct, Number(terms.value) || 0, o.interest));
      const over = vue.computed(() => amt.value > limit.value);
      const gainOf = (a) => Math.max(0, Math.round((a - cash.value) * 100) / 100);
      const gain = vue.computed(() => gainOf(amt.value));
      const sliderStep = vue.computed(() => limit.value > 2e3 ? 50 : limit.value > 200 ? 10 : 1);
      const risk = vue.computed(() => {
        const c = o.credit || {}, pos = c.enabled ? Number(c.pos) || 0 : 0;
        const v = (1 - (pos + 1) / 2) * 0.6 + (limit.value > 0 ? Math.min(1, amt.value / limit.value) : 1) * 0.4;
        return v < 0.4 ? { k: "low", l: "Low" } : v < 0.62 ? { k: "mid", l: "Moderate" } : { k: "high", l: "High" };
      });
      const today = (() => {
        const t = /* @__PURE__ */ new Date(), x = t.getDate();
        const nth = x + (x % 10 === 1 && x !== 11 ? "st" : x % 10 === 2 && x !== 12 ? "nd" : x % 10 === 3 && x !== 13 ? "rd" : "th");
        return `the ${nth} day of ${t.toLocaleString("en-US", { month: "long" })}`;
      })();
      const schedLabel = vue.computed(() => ((schedules.find((s) => s.value === schedule.value) || {}).label || "").toLowerCase());
      const deedCost = vue.computed(() => price.value || { total: amt.value, first: 0, last: 0, even: true });
      const warnKind = vue.computed(() => chosen.value.length && cash.value > 0 ? "both" : chosen.value.length ? "things" : cash.value > 0 ? "cash" : "none");
      function go(n) {
        step.value = n;
        note.on = false;
        note.text = "";
        if (n === 3) {
          signed.value = false;
          pending.value = false;
        }
      }
      function next() {
        if (step.value === 1) {
          if (limit.value <= 0) return say("Put something up first: the bank lends only against what it can hold.");
          if (cash.value > 0 && gainOf(limit.value) <= 0) return say(NO_GAIN);
          if (!(amt.value > 0) || amt.value > limit.value) amount.value = Math.floor(limit.value);
          return go(2);
        }
        if (step.value === 2) {
          if (!(amt.value > 0)) return say("Enter how much you need.");
          if (over.value) return say("That is more than what you have put up covers.");
          if (cash.value > 0 && gain.value <= 0) return say(NO_GAIN);
          return go(3);
        }
      }
      function back() {
        if (pending.value) return;
        if (step.value === 1) close();
        else go(step.value - 1);
      }
      function sign() {
        if (signed.value || pending.value) return;
        signed.value = true;
        sndPen();
      }
      function stamp() {
        if (pending.value) return;
        if (!signed.value) return say("Sign the note first.");
        pending.value = true;
        sndStamp();
        post("loanApply", {
          amount: amt.value,
          schedule: schedule.value,
          payments: Number(terms.value) || 0,
          purpose: purpose.value,
          items: chosen.value.map((it) => ({ typeId: it.typeId, itemId: it.itemId })),
          cash: cash.value
        });
      }
      ui.onMessage({
        loanApplied() {
          say("Granted. The money is in your account.", true);
          sndCoin();
          doneTimer = setTimeout(() => {
            S.applyNote = APPLY_NOTE;
            close();
            toast("The loan is in your account.", true);
          }, 2200);
        },
        error(m) {
          say(m.text);
          pending.value = false;
        }
      });
      ui.onKey("Escape", () => {
        if (!pending.value) close();
      });
      return (_ctx, _cache) => {
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$b, [
          vue.createElementVNode("section", _hoisted_2$a, [
            vue.createElementVNode("header", _hoisted_3$a, [
              vue.createElementVNode("div", null, [
                _cache[10] || (_cache[10] = vue.createElementVNode(
                  "span",
                  { class: "pg-label" },
                  "Loan application",
                  -1
                  /* HOISTED */
                )),
                vue.createElementVNode(
                  "h1",
                  _hoisted_4$a,
                  vue.toDisplayString(vue.unref(bank)),
                  1
                  /* TEXT */
                )
              ]),
              vue.createElementVNode("ol", _hoisted_5$a, [
                (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(["What you put up", "The terms", "The contract"], (name, i) => {
                    return vue.createElementVNode(
                      "li",
                      {
                        key: i,
                        class: vue.normalizeClass({ "is-on": step.value === i + 1, "is-done": step.value > i + 1 })
                      },
                      [
                        vue.createElementVNode(
                          "i",
                          _hoisted_6$9,
                          vue.toDisplayString(i + 1),
                          1
                          /* TEXT */
                        ),
                        vue.createTextVNode(
                          vue.toDisplayString(name),
                          1
                          /* TEXT */
                        )
                      ],
                      2
                      /* CLASS */
                    );
                  }),
                  64
                  /* STABLE_FRAGMENT */
                ))
              ]),
              vue.createElementVNode("button", {
                type: "button",
                class: "pg-close",
                "aria-label": "Put the papers away",
                "data-act": "la-close",
                onClick: close
              }, "×")
            ]),
            vue.createElementVNode("div", _hoisted_7$9, [
              vue.createCommentVNode(" 1 "),
              vue.withDirectives(vue.createElementVNode(
                "div",
                _hoisted_8$8,
                [
                  _cache[33] || (_cache[33] = vue.createElementVNode(
                    "p",
                    { class: "bk-lead" },
                    "Choose what you will put up. It stays in your hands while you pay; the bank only takes it if the loan defaults.",
                    -1
                    /* HOISTED */
                  )),
                  (vue.openBlock(true), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(groups.value, (g) => {
                      return vue.openBlock(), vue.createElementBlock("div", {
                        key: g.label,
                        class: "bk-bubble"
                      }, [
                        vue.createElementVNode("div", _hoisted_9$8, [
                          (vue.openBlock(), vue.createElementBlock("svg", _hoisted_10$8, [
                            iconOf(g.label) === "house" ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                _cache[11] || (_cache[11] = vue.createElementVNode(
                                  "path",
                                  { d: "M4 13 L16 4 L28 13" },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[12] || (_cache[12] = vue.createElementVNode(
                                  "path",
                                  { d: "M7 12 V27 H25 V12" },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[13] || (_cache[13] = vue.createElementVNode(
                                  "path",
                                  { d: "M13 27 V19 H19 V27" },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[14] || (_cache[14] = vue.createElementVNode(
                                  "path",
                                  { d: "M21 7 V4 H24 V9" },
                                  null,
                                  -1
                                  /* HOISTED */
                                ))
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : iconOf(g.label) === "horse" ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 1 },
                              [
                                _cache[15] || (_cache[15] = vue.createElementVNode(
                                  "path",
                                  {
                                    class: "is-thick",
                                    d: "M10 26 C3 19 5 5 16 5 C27 5 29 19 22 26"
                                  },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[16] || (_cache[16] = vue.createElementVNode(
                                  "path",
                                  { d: "M7 27 H12 M20 27 H25" },
                                  null,
                                  -1
                                  /* HOISTED */
                                ))
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : iconOf(g.label) === "wheel" ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 2 },
                              [
                                _cache[17] || (_cache[17] = vue.createElementVNode(
                                  "circle",
                                  {
                                    cx: "16",
                                    cy: "16",
                                    r: "11"
                                  },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[18] || (_cache[18] = vue.createElementVNode(
                                  "circle",
                                  {
                                    cx: "16",
                                    cy: "16",
                                    r: "2.5"
                                  },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[19] || (_cache[19] = vue.createElementVNode(
                                  "path",
                                  { d: "M16 5 V13.5 M16 18.5 V27 M5 16 H13.5 M18.5 16 H27 M8.2 8.2 L14.2 14.2 M17.8 17.8 L23.8 23.8 M23.8 8.2 L17.8 14.2 M14.2 17.8 L8.2 23.8" },
                                  null,
                                  -1
                                  /* HOISTED */
                                ))
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 3 },
                              [
                                _cache[20] || (_cache[20] = vue.createElementVNode(
                                  "path",
                                  { d: "M8 4 H21 L25 8 V28 H8 Z" },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[21] || (_cache[21] = vue.createElementVNode(
                                  "path",
                                  { d: "M21 4 V8 H25" },
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                _cache[22] || (_cache[22] = vue.createElementVNode(
                                  "path",
                                  { d: "M12 13 H21 M12 17 H21 M12 21 H17" },
                                  null,
                                  -1
                                  /* HOISTED */
                                ))
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            ))
                          ])),
                          vue.createElementVNode(
                            "b",
                            null,
                            vue.toDisplayString(g.label),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("span", _hoisted_11$8, [
                            vue.createElementVNode(
                              "span",
                              _hoisted_12$7,
                              vue.toDisplayString(g.items.length),
                              1
                              /* TEXT */
                            ),
                            _cache[23] || (_cache[23] = vue.createTextVNode(" you can put up"))
                          ])
                        ]),
                        vue.createElementVNode("div", _hoisted_13$7, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(g.items, (it) => {
                              return vue.openBlock(), vue.createElementBlock("button", {
                                key: keyOf(it),
                                type: "button",
                                class: vue.normalizeClass(["bk-card", { "is-on": picks[keyOf(it)] }]),
                                "data-card": keyOf(it),
                                onClick: ($event) => pick(it)
                              }, [
                                _cache[26] || (_cache[26] = vue.createElementVNode(
                                  "span",
                                  {
                                    class: "bk-card-seal",
                                    "aria-hidden": "true"
                                  },
                                  "✓",
                                  -1
                                  /* HOISTED */
                                )),
                                vue.createElementVNode(
                                  "b",
                                  _hoisted_15$7,
                                  vue.toDisplayString(it.name),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "span",
                                  _hoisted_16$7,
                                  vue.toDisplayString(it.what && it.what !== it.name ? vue.unref(nice)(it.what) : it.label),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode("span", _hoisted_17$7, [
                                  _cache[24] || (_cache[24] = vue.createTextVNode("worth ")),
                                  vue.createElementVNode(
                                    "span",
                                    _hoisted_18$6,
                                    vue.toDisplayString(vue.unref(money)(it.value)),
                                    1
                                    /* TEXT */
                                  )
                                ]),
                                vue.createElementVNode("span", _hoisted_19$6, [
                                  _cache[25] || (_cache[25] = vue.createTextVNode("the bank lends ")),
                                  vue.createElementVNode(
                                    "b",
                                    _hoisted_20$6,
                                    vue.toDisplayString(vue.unref(money)(it.loanValue)),
                                    1
                                    /* TEXT */
                                  ),
                                  vue.createElementVNode(
                                    "i",
                                    _hoisted_21$5,
                                    vue.toDisplayString(Math.round(it.percent || 0)) + "%",
                                    1
                                    /* TEXT */
                                  )
                                ])
                              ], 10, _hoisted_14$7);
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
                  cashOn ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_22$5, [
                    vue.createElementVNode("div", _hoisted_23$5, [
                      _cache[28] || (_cache[28] = vue.createElementVNode(
                        "svg",
                        {
                          class: "bk-ico",
                          viewBox: "0 0 32 32",
                          "aria-hidden": "true"
                        },
                        [
                          vue.createElementVNode("ellipse", {
                            cx: "16",
                            cy: "9",
                            rx: "9",
                            ry: "3.5"
                          }),
                          vue.createElementVNode("path", { d: "M7 9 V15 C7 17 11 18.5 16 18.5 C21 18.5 25 17 25 15 V9" }),
                          vue.createElementVNode("path", { d: "M7 15 V21 C7 23 11 24.5 16 24.5 C21 24.5 25 23 25 21 V15" })
                        ],
                        -1
                        /* HOISTED */
                      )),
                      _cache[29] || (_cache[29] = vue.createElementVNode(
                        "b",
                        null,
                        "Cash",
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode("span", _hoisted_24$5, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_25$5,
                          vue.toDisplayString(vue.unref(money)(vue.unref(o).balanceHere)),
                          1
                          /* TEXT */
                        ),
                        _cache[27] || (_cache[27] = vue.createTextVNode(" in your account here"))
                      ])
                    ]),
                    vue.createElementVNode("p", _hoisted_26$5, [
                      _cache[30] || (_cache[30] = vue.createTextVNode("Set money aside as your surety. It stays yours, but the bank locks it away until the loan is paid, so it does not add to what you gain. The bank lends ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_27$5,
                        vue.toDisplayString(Math.round(vue.unref(o).cash.percent)) + "%",
                        1
                        /* TEXT */
                      ),
                      _cache[31] || (_cache[31] = vue.createTextVNode(" of it."))
                    ]),
                    vue.createElementVNode("div", _hoisted_28$5, [
                      vue.createElementVNode("div", _hoisted_29$5, [
                        vue.createElementVNode(
                          "span",
                          null,
                          vue.toDisplayString(vue.unref(S).currency),
                          1
                          /* TEXT */
                        ),
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => cashText.value = $event),
                            type: "number",
                            min: "0",
                            step: "1",
                            placeholder: "0",
                            "data-field": "la-cash"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, cashText.value]
                        ])
                      ]),
                      vue.createElementVNode("div", _hoisted_30$5, [
                        vue.createElementVNode("button", {
                          type: "button",
                          class: "bk-chip",
                          onClick: _cache[1] || (_cache[1] = ($event) => cashPart(0.25))
                        }, "A quarter"),
                        vue.createElementVNode("button", {
                          type: "button",
                          class: "bk-chip",
                          onClick: _cache[2] || (_cache[2] = ($event) => cashPart(0.5))
                        }, "Half"),
                        vue.createElementVNode("button", {
                          type: "button",
                          class: "bk-chip",
                          onClick: _cache[3] || (_cache[3] = ($event) => cashPart(1))
                        }, "All of it"),
                        vue.createElementVNode("button", {
                          type: "button",
                          class: "bk-chip",
                          onClick: _cache[4] || (_cache[4] = ($event) => cashPart(0))
                        }, "None")
                      ])
                    ])
                  ])) : vue.createCommentVNode("v-if", true),
                  !groups.value.length && !cashOn ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
                    default: vue.withCtx(() => _cache[32] || (_cache[32] = [
                      vue.createTextVNode("You own nothing the bank lends against.")
                    ])),
                    _: 1
                    /* STABLE */
                  })) : vue.createCommentVNode("v-if", true),
                  notShown.value ? (vue.openBlock(), vue.createElementBlock(
                    "p",
                    _hoisted_31$5,
                    "Not shown: " + vue.toDisplayString(notShown.value) + ".",
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true)
                ],
                512
                /* NEED_PATCH */
              ), [
                [vue.vShow, step.value === 1]
              ]),
              vue.createCommentVNode(" 2 "),
              vue.withDirectives(vue.createElementVNode(
                "div",
                _hoisted_32$5,
                [
                  vue.createElementVNode("div", _hoisted_33$5, [
                    _cache[38] || (_cache[38] = vue.createElementVNode(
                      "span",
                      { class: "pg-label" },
                      "How much do you need?",
                      -1
                      /* HOISTED */
                    )),
                    vue.createElementVNode("div", _hoisted_34$5, [
                      vue.createElementVNode(
                        "span",
                        null,
                        vue.toDisplayString(vue.unref(S).currency),
                        1
                        /* TEXT */
                      ),
                      vue.withDirectives(vue.createElementVNode(
                        "input",
                        {
                          "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => amount.value = $event),
                          type: "number",
                          min: "0",
                          step: "1",
                          placeholder: "0",
                          "data-field": "la-amount"
                        },
                        null,
                        512
                        /* NEED_PATCH */
                      ), [
                        [vue.vModelText, amount.value]
                      ])
                    ]),
                    vue.createElementVNode("input", {
                      class: "bk-slider",
                      type: "range",
                      min: "0",
                      max: Math.floor(limit.value),
                      step: sliderStep.value,
                      value: Math.min(amt.value, limit.value),
                      onInput: _cache[6] || (_cache[6] = ($event) => amount.value = $event.target.value)
                    }, null, 40, _hoisted_35$4),
                    vue.createElementVNode("div", _hoisted_36$4, [
                      (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList([[0.25, "A quarter"], [0.5, "Half"], [0.75, "Three quarters"], [1, "All of it"]], (q) => {
                          return vue.createElementVNode("button", {
                            key: q[0],
                            type: "button",
                            class: "bk-chip",
                            onClick: ($event) => amount.value = Math.floor(limit.value * q[0])
                          }, vue.toDisplayString(q[1]), 9, _hoisted_37$4);
                        }),
                        64
                        /* STABLE_FRAGMENT */
                      ))
                    ]),
                    vue.createElementVNode("p", _hoisted_38$3, [
                      _cache[34] || (_cache[34] = vue.createTextVNode("Up to ")),
                      vue.createElementVNode(
                        "b",
                        _hoisted_39$3,
                        vue.toDisplayString(vue.unref(money)(limit.value)),
                        1
                        /* TEXT */
                      ),
                      vue.createTextVNode(
                        vue.toDisplayString(limit.value >= vue.unref(o).maxAmount ? " (the most the bank lends anyone)" : " against what you put up") + ".",
                        1
                        /* TEXT */
                      )
                    ]),
                    vue.createElementVNode("label", _hoisted_40$2, [
                      _cache[35] || (_cache[35] = vue.createElementVNode(
                        "span",
                        { class: "pg-label" },
                        "You pay",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: schedule.value,
                        "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => schedule.value = $event),
                        options: vue.unref(schedules),
                        "data-field": "la-schedule"
                      }, null, 8, ["modelValue", "options"])
                    ]),
                    vue.createElementVNode("label", _hoisted_41$2, [
                      _cache[36] || (_cache[36] = vue.createElementVNode(
                        "span",
                        { class: "pg-label" },
                        "Over",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: terms.value,
                        "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => terms.value = $event),
                        options: vue.unref(termOptions),
                        "data-field": "la-terms"
                      }, null, 8, ["modelValue", "options"])
                    ]),
                    vue.createElementVNode("label", _hoisted_42$2, [
                      _cache[37] || (_cache[37] = vue.createElementVNode(
                        "span",
                        { class: "pg-label" },
                        [
                          vue.createTextVNode("What it is for "),
                          vue.createElementVNode("span", { class: "bk-plain" }, "(optional)")
                        ],
                        -1
                        /* HOISTED */
                      )),
                      vue.withDirectives(vue.createElementVNode(
                        "input",
                        {
                          "onUpdate:modelValue": _cache[9] || (_cache[9] = ($event) => purpose.value = $event),
                          class: "pg-input",
                          type: "text",
                          maxlength: "120",
                          placeholder: "a homestead",
                          "data-field": "la-purpose"
                        },
                        null,
                        512
                        /* NEED_PATCH */
                      ), [
                        [vue.vModelText, purpose.value]
                      ])
                    ])
                  ]),
                  vue.createElementVNode("div", _hoisted_43$2, [
                    vue.createVNode(_sfc_main$d, {
                      credit: vue.unref(o).credit,
                      compact: ""
                    }, null, 8, ["credit"]),
                    vue.createElementVNode("div", _hoisted_44$2, [
                      !price.value ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_45$2, "Enter an amount to see what it costs.")) : over.value ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_46$2, "That is more than what you have put up covers.")) : (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 2 },
                        [
                          vue.createElementVNode("div", _hoisted_47$2, [
                            _cache[39] || (_cache[39] = vue.createElementVNode(
                              "span",
                              null,
                              "You borrow",
                              -1
                              /* HOISTED */
                            )),
                            vue.createElementVNode(
                              "b",
                              _hoisted_48$2,
                              vue.toDisplayString(vue.unref(money)(amt.value)),
                              1
                              /* TEXT */
                            )
                          ]),
                          cash.value > 0 ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              vue.createElementVNode("div", _hoisted_49$2, [
                                _cache[40] || (_cache[40] = vue.createElementVNode(
                                  "span",
                                  null,
                                  "The bank locks of your own money",
                                  -1
                                  /* HOISTED */
                                )),
                                vue.createElementVNode(
                                  "b",
                                  _hoisted_50$2,
                                  vue.toDisplayString(vue.unref(money)(cash.value)),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              vue.createElementVNode("div", _hoisted_51$2, [
                                _cache[41] || (_cache[41] = vue.createElementVNode(
                                  "span",
                                  null,
                                  "You gain",
                                  -1
                                  /* HOISTED */
                                )),
                                vue.createElementVNode(
                                  "b",
                                  {
                                    class: vue.normalizeClass(["pg-num", { "pg-loss": gain.value <= 0 }])
                                  },
                                  vue.toDisplayString(vue.unref(money)(gain.value)),
                                  3
                                  /* TEXT, CLASS */
                                )
                              ])
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode("div", _hoisted_52$2, [
                            vue.createElementVNode("span", null, [
                              _cache[42] || (_cache[42] = vue.createTextVNode("Interest ")),
                              vue.createElementVNode(
                                "i",
                                _hoisted_53$2,
                                vue.toDisplayString(vue.unref(o).ratePct) + "% " + vue.toDisplayString(vue.unref(o).interest === "flat" ? "once" : "of what is owed, each payment"),
                                1
                                /* TEXT */
                              )
                            ]),
                            vue.createElementVNode(
                              "b",
                              _hoisted_54$2,
                              vue.toDisplayString(vue.unref(money)(price.value.total - amt.value)),
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode("div", _hoisted_55$2, [
                            _cache[43] || (_cache[43] = vue.createElementVNode(
                              "span",
                              null,
                              "You pay back",
                              -1
                              /* HOISTED */
                            )),
                            vue.createElementVNode(
                              "b",
                              _hoisted_56$2,
                              vue.toDisplayString(vue.unref(money)(price.value.total)),
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode("div", _hoisted_57$2, [
                            vue.createElementVNode(
                              "span",
                              null,
                              vue.toDisplayString(price.value.even ? `Each of ${terms.value} payments` : "First payment"),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "b",
                              _hoisted_58$2,
                              vue.toDisplayString(vue.unref(money)(price.value.first)),
                              1
                              /* TEXT */
                            )
                          ]),
                          !price.value.even ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_59$2, [
                            _cache[44] || (_cache[44] = vue.createElementVNode(
                              "span",
                              null,
                              "Last payment",
                              -1
                              /* HOISTED */
                            )),
                            vue.createElementVNode(
                              "b",
                              _hoisted_60$2,
                              vue.toDisplayString(vue.unref(money)(price.value.last)),
                              1
                              /* TEXT */
                            )
                          ])) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode(
                            "div",
                            {
                              class: vue.normalizeClass(["bk-risk", "is-" + risk.value.k])
                            },
                            [
                              _cache[45] || (_cache[45] = vue.createElementVNode(
                                "span",
                                null,
                                "Risk to the bank",
                                -1
                                /* HOISTED */
                              )),
                              _cache[46] || (_cache[46] = vue.createElementVNode(
                                "span",
                                { class: "bk-risk-bar" },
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
                                vue.toDisplayString(risk.value.l),
                                1
                                /* TEXT */
                              )
                            ],
                            2
                            /* CLASS */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      ))
                    ])
                  ])
                ],
                512
                /* NEED_PATCH */
              ), [
                [vue.vShow, step.value === 2]
              ]),
              vue.createCommentVNode(" 3: a printed bank form of the period, on old paper in every theme "),
              step.value === 3 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_61$2, [
                vue.createElementVNode(
                  "div",
                  {
                    class: vue.normalizeClass(["bk-deed", { "is-signed": signed.value, "is-stamped": pending.value }])
                  },
                  [
                    vue.createElementVNode("div", _hoisted_62$2, [
                      _cache[47] || (_cache[47] = vue.createElementVNode(
                        "span",
                        { class: "bk-deed-kicker" },
                        "Promissory Note",
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode(
                        "span",
                        _hoisted_63$1,
                        vue.toDisplayString(vue.unref(bank)),
                        1
                        /* TEXT */
                      ),
                      _cache[48] || (_cache[48] = vue.createElementVNode(
                        "span",
                        { class: "bk-deed-sub" },
                        "Loan Office",
                        -1
                        /* HOISTED */
                      )),
                      _cache[49] || (_cache[49] = vue.createElementVNode(
                        "span",
                        { class: "bk-deed-rule" },
                        null,
                        -1
                        /* HOISTED */
                      ))
                    ]),
                    vue.createElementVNode("p", null, [
                      vue.createTextVNode(
                        "On " + vue.toDisplayString(vue.unref(today)) + ", I, ",
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "b",
                        _hoisted_64$1,
                        vue.toDisplayString(vue.unref(holder) || "the undersigned"),
                        1
                        /* TEXT */
                      ),
                      vue.createTextVNode(
                        ", do acknowledge myself indebted to the " + vue.toDisplayString(vue.unref(bank)) + " in the sum of ",
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "span",
                        _hoisted_65$1,
                        vue.toDisplayString(vue.unref(money)(amt.value)),
                        1
                        /* TEXT */
                      ),
                      purpose.value.trim() ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          vue.createTextVNode(
                            ", borrowed for " + vue.toDisplayString(purpose.value.trim()),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true),
                      _cache[50] || (_cache[50] = vue.createTextVNode("."))
                    ]),
                    vue.createElementVNode("p", null, [
                      vue.createTextVNode(
                        "I promise to repay it in " + vue.toDisplayString(terms.value) + " " + vue.toDisplayString(schedLabel.value) + " ",
                        1
                        /* TEXT */
                      ),
                      deedCost.value.even ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          _cache[51] || (_cache[51] = vue.createTextVNode("payments of ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_66$1,
                            vue.toDisplayString(vue.unref(money)(deedCost.value.first)),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 1 },
                        [
                          _cache[52] || (_cache[52] = vue.createTextVNode("payments, the first of ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_67$1,
                            vue.toDisplayString(vue.unref(money)(deedCost.value.first)),
                            1
                            /* TEXT */
                          ),
                          _cache[53] || (_cache[53] = vue.createTextVNode(" and the last of ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_68$1,
                            vue.toDisplayString(vue.unref(money)(deedCost.value.last)),
                            1
                            /* TEXT */
                          )
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )),
                      _cache[54] || (_cache[54] = vue.createTextVNode(", with interest at ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_69$1,
                        vue.toDisplayString(vue.unref(o).ratePct) + "%",
                        1
                        /* TEXT */
                      ),
                      vue.createTextVNode(
                        " " + vue.toDisplayString(vue.unref(o).interest === "flat" ? "of the sum borrowed" : "of what remains owing at each payment") + ", being ",
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "span",
                        _hoisted_70$1,
                        vue.toDisplayString(vue.unref(money)(deedCost.value.total)),
                        1
                        /* TEXT */
                      ),
                      _cache[55] || (_cache[55] = vue.createTextVNode(" in all. Each payment shall be drawn from my account at this bank on its day."))
                    ]),
                    warnKind.value !== "none" ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        _cache[63] || (_cache[63] = vue.createElementVNode(
                          "p",
                          null,
                          "As surety for this debt I put up the following, at the value the bank sets upon each:",
                          -1
                          /* HOISTED */
                        )),
                        vue.createElementVNode("div", _hoisted_71$1, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(chosen.value, (it) => {
                              return vue.openBlock(), vue.createElementBlock("div", {
                                key: keyOf(it),
                                class: "bk-deed-row"
                              }, [
                                vue.createElementVNode(
                                  "b",
                                  null,
                                  vue.toDisplayString(it.name),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode("span", _hoisted_72$1, [
                                  vue.createTextVNode(
                                    vue.toDisplayString(it.label),
                                    1
                                    /* TEXT */
                                  ),
                                  it.what && it.what !== it.name ? (vue.openBlock(), vue.createElementBlock(
                                    vue.Fragment,
                                    { key: 0 },
                                    [
                                      vue.createTextVNode(
                                        ", " + vue.toDisplayString(vue.unref(nice)(it.what)),
                                        1
                                        /* TEXT */
                                      )
                                    ],
                                    64
                                    /* STABLE_FRAGMENT */
                                  )) : vue.createCommentVNode("v-if", true)
                                ]),
                                vue.createElementVNode(
                                  "span",
                                  _hoisted_73$1,
                                  vue.toDisplayString(vue.unref(money)(it.value)),
                                  1
                                  /* TEXT */
                                )
                              ]);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          )),
                          cash.value > 0 ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_74$1, [
                            _cache[56] || (_cache[56] = vue.createElementVNode(
                              "b",
                              null,
                              "Cash",
                              -1
                              /* HOISTED */
                            )),
                            _cache[57] || (_cache[57] = vue.createElementVNode(
                              "span",
                              { class: "bk-deed-small" },
                              "held by the bank until the debt is cleared",
                              -1
                              /* HOISTED */
                            )),
                            vue.createElementVNode(
                              "span",
                              _hoisted_75$1,
                              vue.toDisplayString(vue.unref(money)(cash.value)),
                              1
                              /* TEXT */
                            )
                          ])) : vue.createCommentVNode("v-if", true)
                        ]),
                        cash.value > 0 ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_76$1, [
                          _cache[59] || (_cache[59] = vue.createTextVNode("The bank locks ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_77,
                            vue.toDisplayString(vue.unref(money)(cash.value)),
                            1
                            /* TEXT */
                          ),
                          _cache[60] || (_cache[60] = vue.createTextVNode(" of my own money until the debt is cleared. I borrow ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_78,
                            vue.toDisplayString(vue.unref(money)(amt.value)),
                            1
                            /* TEXT */
                          ),
                          _cache[61] || (_cache[61] = vue.createTextVNode(", so ")),
                          vue.createElementVNode("b", null, [
                            _cache[58] || (_cache[58] = vue.createTextVNode("I gain ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_79,
                              vue.toDisplayString(vue.unref(money)(gain.value)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _cache[62] || (_cache[62] = vue.createTextVNode(" today."))
                        ])) : vue.createCommentVNode("v-if", true)
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("div", _hoisted_80, [
                      _cache[73] || (_cache[73] = vue.createElementVNode(
                        "span",
                        { class: "bk-deed-warn-head" },
                        "Take notice",
                        -1
                        /* HOISTED */
                      )),
                      vue.createTextVNode(
                        " Should a payment go unpaid, and " + vue.toDisplayString(vue.unref(days)(vue.unref(o).graceDays || 0)) + " of grace pass without it being made good, the ",
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "b",
                        _hoisted_81,
                        vue.toDisplayString(vue.unref(bank)),
                        1
                        /* TEXT */
                      ),
                      _cache[74] || (_cache[74] = vue.createTextVNode(vue.toDisplayString(" ") + " ")),
                      warnKind.value === "both" ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 0 },
                        [
                          _cache[64] || (_cache[64] = vue.createTextVNode("shall ")),
                          _cache[65] || (_cache[65] = vue.createElementVNode(
                            "u",
                            null,
                            "repossess the property named above",
                            -1
                            /* HOISTED */
                          )),
                          _cache[66] || (_cache[66] = vue.createTextVNode(", which shall be mine no longer, and shall keep from the cash it holds whatever then remains owing."))
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : warnKind.value === "things" ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 1 },
                        [
                          _cache[67] || (_cache[67] = vue.createTextVNode("shall ")),
                          _cache[68] || (_cache[68] = vue.createElementVNode(
                            "u",
                            null,
                            "repossess the property named above",
                            -1
                            /* HOISTED */
                          )),
                          _cache[69] || (_cache[69] = vue.createTextVNode(", and it shall be mine no longer."))
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : warnKind.value === "cash" ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 2 },
                        [
                          _cache[70] || (_cache[70] = vue.createTextVNode("shall ")),
                          _cache[71] || (_cache[71] = vue.createElementVNode(
                            "u",
                            null,
                            "keep from the cash it holds",
                            -1
                            /* HOISTED */
                          )),
                          _cache[72] || (_cache[72] = vue.createTextVNode(" whatever then remains owing, and return to me only what is left."))
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 3 },
                        [
                          vue.createTextVNode("shall hold the loan in default and pursue the debt as it sees fit.")
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      ))
                    ]),
                    vue.createElementVNode("div", _hoisted_82, [
                      vue.createElementVNode("button", {
                        type: "button",
                        class: "bk-deed-sign",
                        "data-act": "la-sign",
                        onClick: sign
                      }, [
                        vue.createElementVNode(
                          "span",
                          _hoisted_83,
                          vue.toDisplayString(signed.value ? vue.unref(holder) || "X" : ""),
                          1
                          /* TEXT */
                        ),
                        _cache[75] || (_cache[75] = vue.createElementVNode(
                          "span",
                          { class: "bk-deed-line" },
                          null,
                          -1
                          /* HOISTED */
                        )),
                        vue.createElementVNode(
                          "span",
                          _hoisted_84,
                          vue.toDisplayString(signed.value ? "Signed" : "Sign here"),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode("button", {
                        type: "button",
                        class: "bk-deed-seal",
                        "data-act": "la-stamp",
                        onClick: stamp
                      }, [
                        vue.createElementVNode("span", _hoisted_85, [
                          signed.value ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              _cache[76] || (_cache[76] = vue.createTextVNode("Press the seal")),
                              _cache[77] || (_cache[77] = vue.createElementVNode(
                                "br",
                                null,
                                null,
                                -1
                                /* HOISTED */
                              )),
                              _cache[78] || (_cache[78] = vue.createTextVNode("to take the loan"))
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 1 },
                            [
                              _cache[79] || (_cache[79] = vue.createTextVNode("Sign first,")),
                              _cache[80] || (_cache[80] = vue.createElementVNode(
                                "br",
                                null,
                                null,
                                -1
                                /* HOISTED */
                              )),
                              _cache[81] || (_cache[81] = vue.createTextVNode("then press the seal"))
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          ))
                        ]),
                        vue.createElementVNode("span", _hoisted_86, [
                          vue.createElementVNode(
                            "span",
                            _hoisted_87,
                            vue.toDisplayString(vue.unref(bank)),
                            1
                            /* TEXT */
                          ),
                          _cache[82] || (_cache[82] = vue.createElementVNode(
                            "b",
                            null,
                            "GRANTED",
                            -1
                            /* HOISTED */
                          )),
                          _cache[83] || (_cache[83] = vue.createElementVNode(
                            "span",
                            { class: "bk-seal-ring" },
                            "Loan Office",
                            -1
                            /* HOISTED */
                          ))
                        ])
                      ])
                    ])
                  ],
                  2
                  /* CLASS */
                )
              ])) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createElementVNode("footer", _hoisted_88, [
              vue.createElementVNode("div", _hoisted_89, [
                step.value === 3 ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    _cache[84] || (_cache[84] = vue.createTextVNode("Read the note, then ")),
                    _cache[85] || (_cache[85] = vue.createElementVNode(
                      "b",
                      null,
                      "sign it",
                      -1
                      /* HOISTED */
                    )),
                    _cache[86] || (_cache[86] = vue.createTextVNode(" and ")),
                    _cache[87] || (_cache[87] = vue.createElementVNode(
                      "b",
                      null,
                      "press the seal",
                      -1
                      /* HOISTED */
                    )),
                    _cache[88] || (_cache[88] = vue.createTextVNode(" at the bottom."))
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : tally.value ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 1 },
                  [
                    _cache[90] || (_cache[90] = vue.createTextVNode("Put up: ")),
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(tally.value),
                      1
                      /* TEXT */
                    ),
                    _cache[91] || (_cache[91] = vue.createTextVNode(" · you can borrow up to ")),
                    vue.createElementVNode(
                      "b",
                      _hoisted_90,
                      vue.toDisplayString(vue.unref(money)(limit.value)),
                      1
                      /* TEXT */
                    ),
                    cash.value > 0 ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        _cache[89] || (_cache[89] = vue.createTextVNode(" and gain up to ")),
                        vue.createElementVNode(
                          "b",
                          _hoisted_91,
                          vue.toDisplayString(vue.unref(money)(gainOf(limit.value))),
                          1
                          /* TEXT */
                        )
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
                    vue.createTextVNode("Nothing put up yet.")
                  ],
                  64
                  /* STABLE_FRAGMENT */
                ))
              ]),
              vue.createElementVNode(
                "span",
                {
                  class: vue.normalizeClass(["bk-toast", { "is-on": note.on, "is-ok": note.ok }]),
                  "data-la-toast": ""
                },
                vue.toDisplayString(note.text),
                3
                /* TEXT, CLASS */
              ),
              vue.createElementVNode("div", _hoisted_92, [
                vue.createVNode(_component_PgButton, {
                  "data-act": "la-back",
                  onClick: back
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(step.value === 1 ? "Never mind" : "Back"),
                      1
                      /* TEXT */
                    )
                  ]),
                  _: 1
                  /* STABLE */
                }),
                step.value < 3 ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                  key: 0,
                  variant: "primary",
                  "data-act": "la-next",
                  onClick: next
                }, {
                  default: vue.withCtx(() => [
                    vue.createTextVNode(
                      vue.toDisplayString(step.value === 1 ? "Next: the terms" : "Next: the contract"),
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
        ]);
      };
    }
  };
  const _hoisted_1$a = { class: "bk-page" };
  const _hoisted_2$9 = { class: "bk-cols" };
  const _hoisted_3$9 = { class: "bk-col" };
  const _hoisted_4$9 = { class: "pg-line" };
  const _hoisted_5$9 = {
    key: 0,
    class: "pg-text pg-muted",
    "data-desk-problem": ""
  };
  const _hoisted_6$8 = {
    class: "pg-box",
    "data-desk-borrower": ""
  };
  const _hoisted_7$8 = { class: "bk-line" };
  const _hoisted_8$7 = { class: "pg-num" };
  const _hoisted_9$7 = { class: "pg-num" };
  const _hoisted_10$7 = { class: "pg-num" };
  const _hoisted_11$7 = {
    key: 0,
    class: "pg-stack"
  };
  const _hoisted_12$6 = { class: "bk-two" };
  const _hoisted_13$6 = { class: "pg-field" };
  const _hoisted_14$6 = { class: "pg-field" };
  const _hoisted_15$6 = { class: "pg-field" };
  const _hoisted_16$6 = { class: "pg-list" };
  const _hoisted_17$6 = { class: "pg-row-title bk-plain-title" };
  const _hoisted_18$5 = { class: "pg-row-sub" };
  const _hoisted_19$5 = { class: "bk-worth" };
  const _hoisted_20$5 = { class: "pg-num" };
  const _hoisted_21$4 = { class: "pg-row-sub pg-num" };
  const _hoisted_22$4 = { class: "pg-row-sub" };
  const _hoisted_23$4 = {
    key: 1,
    class: "pg-text"
  };
  const _hoisted_24$4 = {
    class: "pg-text",
    "data-loan-preview": ""
  };
  const _hoisted_25$4 = { class: "pg-line" };
  const _hoisted_26$4 = { class: "bk-col" };
  const _hoisted_27$4 = { class: "pg-text" };
  const _hoisted_28$4 = { class: "pg-stack" };
  const _hoisted_29$4 = { class: "pg-stack" };
  const _hoisted_30$4 = ["data-held"];
  const _hoisted_31$4 = { class: "bk-note-head" };
  const _hoisted_32$4 = { class: "bk-line" };
  const _hoisted_33$4 = { class: "pg-num" };
  const _hoisted_34$4 = {
    key: 0,
    class: "bk-note-actions"
  };
  const _sfc_main$a = {
    __name: "Desk",
    setup(__props) {
      const cfg = vue.computed(() => S.data.loanCfg || {});
      const desk = vue.reactive({ loans: [], held: [], onDefault: "" });
      const name = vue.ref("");
      const borrower = vue.ref(null);
      const problem = vue.ref("");
      const form = vue.reactive({ amount: "", rate: (S.data.rates || {}).loanRate || 0, purpose: "", cash: "" });
      const schedules = vue.computed(() => (cfg.value.schedules || []).map((s) => ({ value: s.key, label: s.label })));
      const termOptions = vue.computed(() => (cfg.value.terms || []).map((t) => ({ value: t, label: `${t} payments` })));
      const schedule = vue.ref(schedules.value.length ? schedules.value[0].value : null);
      const terms = vue.ref(termOptions.value.length ? termOptions.value[0].value : 0);
      const ticked = vue.reactive({});
      ui.onMessage({
        desk(m) {
          S.canSeize = !!m.canSeize;
          desk.loans = m.loans || [];
          desk.held = m.held || [];
          desk.onDefault = m.onDefault;
        },
        borrower(m) {
          for (const k of Object.keys(ticked)) delete ticked[k];
          form.cash = "";
          if (m.cleared) {
            borrower.value = null;
            problem.value = "";
            form.amount = "";
            return;
          }
          if (m.error) {
            borrower.value = null;
            problem.value = m.error + (m.matches > 1 ? ` (${m.matches} matches; use the full name)` : "");
            return;
          }
          problem.value = "";
          borrower.value = m.borrower;
        }
      });
      const keyOf = (it) => `${it.typeId}:${it.itemId}`;
      const offered = vue.computed(() => ((borrower.value || {}).items || []).filter((it) => !it.pledged && it.priced));
      const notShown = vue.computed(() => {
        const items = (borrower.value || {}).items || [];
        const taken = items.filter((it) => it.pledged).length, noPrice = items.filter((it) => !it.pledged && !it.priced).length;
        return [taken ? `${taken} already put up against a loan` : "", noPrice ? `${noPrice} the bank has no price for` : ""].filter(Boolean).join(", ");
      });
      const cashRule = vue.computed(() => (borrower.value || {}).cash);
      const picked = vue.computed(() => {
        const items = offered.value.filter((it) => ticked[keyOf(it)]);
        const cash = cashRule.value && cashRule.value.enabled ? Math.max(0, Math.round((Number(form.cash) || 0) * 100) / 100) : 0;
        const total = items.reduce((s, it) => s + (Number(it.loanValue) || 0), 0) + cash * (Number((cashRule.value || {}).percent) || 0) / 100;
        return { items: items.map((it) => ({ typeId: Number(it.typeId), itemId: it.itemId })), cash, total: Math.round(total * 100) / 100 };
      });
      const preview = vue.computed(() => {
        const a = Number(form.amount) || 0, n = Number(terms.value) || 0;
        if (!(a > 0)) return "";
        return costText(cost(a, Number(form.rate) || 0, n, cfg.value.interest), n, cfg.value.graceDays) + (picked.value.total > 0 ? ` Collateral covers ${money(picked.value.total)}.` : " Nothing put up.") + (picked.value.cash > 0 ? ` ${money(picked.value.cash)} of their own money is locked, so they gain ${money(Math.max(0, a - picked.value.cash))}.` : "");
      });
      function issue() {
        if (!borrower.value) return;
        const a = Number(form.amount);
        post("deskIssue", {
          charId: borrower.value.charId,
          amount: isFinite(a) && a > 0 ? Math.round(a * 100) / 100 : 0,
          ratePct: Number(form.rate),
          schedule: schedule.value,
          payments: Number(terms.value),
          purpose: form.purpose,
          items: picked.value.items,
          cash: picked.value.cash
        });
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$a, [
          vue.createElementVNode("div", _hoisted_2$9, [
            vue.createElementVNode("div", _hoisted_3$9, [
              _cache[21] || (_cache[21] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Borrower",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_4$9, [
                vue.withDirectives(vue.createElementVNode(
                  "input",
                  {
                    "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => name.value = $event),
                    class: "pg-input",
                    type: "text",
                    placeholder: "First Last",
                    "data-field": "desk-name",
                    onKeydown: _cache[1] || (_cache[1] = vue.withKeys(($event) => vue.unref(post)("deskBorrower", { name: name.value }), ["enter"]))
                  },
                  null,
                  544
                  /* NEED_HYDRATION, NEED_PATCH */
                ), [
                  [vue.vModelText, name.value]
                ]),
                vue.createVNode(_component_PgButton, {
                  "data-act": "desk-find",
                  onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(post)("deskBorrower", { name: name.value }))
                }, {
                  default: vue.withCtx(() => _cache[9] || (_cache[9] = [
                    vue.createTextVNode("Look up")
                  ])),
                  _: 1
                  /* STABLE */
                })
              ]),
              problem.value ? (vue.openBlock(), vue.createElementBlock(
                "p",
                _hoisted_5$9,
                vue.toDisplayString(problem.value),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true),
              borrower.value ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 1 },
                [
                  vue.createElementVNode("div", _hoisted_6$8, [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(borrower.value.name),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("div", _hoisted_7$8, [
                      _cache[10] || (_cache[10] = vue.createTextVNode("Balance here ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_8$7,
                        vue.toDisplayString(vue.unref(money)(borrower.value.balanceHere)),
                        1
                        /* TEXT */
                      ),
                      _cache[11] || (_cache[11] = vue.createTextVNode(" · all branches ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_9$7,
                        vue.toDisplayString(vue.unref(money)(borrower.value.total)),
                        1
                        /* TEXT */
                      ),
                      _cache[12] || (_cache[12] = vue.createTextVNode(" · ")),
                      vue.createElementVNode(
                        "span",
                        _hoisted_10$7,
                        vue.toDisplayString(borrower.value.active),
                        1
                        /* TEXT */
                      ),
                      vue.createTextVNode(
                        " open loan" + vue.toDisplayString(borrower.value.active === 1 ? "" : "s"),
                        1
                        /* TEXT */
                      )
                    ])
                  ]),
                  (borrower.value.loans || []).length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_11$7, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(borrower.value.loans, (l) => {
                        return vue.openBlock(), vue.createBlock(_sfc_main$e, {
                          key: l.id,
                          loan: l
                        }, null, 8, ["loan"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    ))
                  ])) : vue.createCommentVNode("v-if", true),
                  _cache[19] || (_cache[19] = vue.createElementVNode(
                    "h2",
                    { class: "pg-label bk-gap" },
                    "Issue a loan",
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode("div", _hoisted_12$6, [
                    vue.createVNode(_component_PgInput, {
                      modelValue: form.amount,
                      "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => form.amount = $event),
                      label: "Principal",
                      type: "number",
                      min: "0",
                      max: cfg.value.maxAmount,
                      "data-field": "loan-amount"
                    }, null, 8, ["modelValue", "max"]),
                    vue.createVNode(_component_PgInput, {
                      modelValue: form.rate,
                      "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => form.rate = $event),
                      label: "Rate %",
                      type: "number",
                      min: cfg.value.minRate,
                      max: cfg.value.maxRate,
                      "data-field": "loan-rate"
                    }, null, 8, ["modelValue", "min", "max"]),
                    vue.createElementVNode("label", _hoisted_13$6, [
                      _cache[13] || (_cache[13] = vue.createElementVNode(
                        "span",
                        { class: "pg-label" },
                        "Payments",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: schedule.value,
                        "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => schedule.value = $event),
                        options: schedules.value
                      }, null, 8, ["modelValue", "options"])
                    ]),
                    vue.createElementVNode("label", _hoisted_14$6, [
                      _cache[14] || (_cache[14] = vue.createElementVNode(
                        "span",
                        { class: "pg-label" },
                        "How many",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: terms.value,
                        "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => terms.value = $event),
                        options: termOptions.value
                      }, null, 8, ["modelValue", "options"])
                    ])
                  ]),
                  vue.createElementVNode("label", _hoisted_15$6, [
                    _cache[15] || (_cache[15] = vue.createElementVNode(
                      "span",
                      { class: "pg-label" },
                      "Purpose",
                      -1
                      /* HOISTED */
                    )),
                    vue.withDirectives(vue.createElementVNode(
                      "input",
                      {
                        "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => form.purpose = $event),
                        class: "pg-input",
                        type: "text",
                        maxlength: "120",
                        placeholder: "a homestead",
                        "data-field": "loan-purpose"
                      },
                      null,
                      512
                      /* NEED_PATCH */
                    ), [
                      [vue.vModelText, form.purpose]
                    ])
                  ]),
                  _cache[20] || (_cache[20] = vue.createElementVNode(
                    "h2",
                    { class: "pg-label bk-gap" },
                    [
                      vue.createTextVNode("Collateral "),
                      vue.createElementVNode("span", { class: "bk-plain" }, "(optional for staff)")
                    ],
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode("div", _hoisted_16$6, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(offered.value, (it) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: keyOf(it),
                          clickable: "",
                          selected: !!ticked[keyOf(it)],
                          "data-pick": keyOf(it),
                          onClick: ($event) => ticked[keyOf(it)] = !ticked[keyOf(it)]
                        }, {
                          actions: vue.withCtx(() => [
                            vue.createElementVNode("span", _hoisted_19$5, [
                              vue.createElementVNode(
                                "span",
                                _hoisted_20$5,
                                "worth " + vue.toDisplayString(vue.unref(money)(it.value)),
                                1
                                /* TEXT */
                              ),
                              vue.createElementVNode(
                                "span",
                                _hoisted_21$4,
                                "bank lends " + vue.toDisplayString(vue.unref(money)(it.loanValue)),
                                1
                                /* TEXT */
                              )
                            ])
                          ]),
                          default: vue.withCtx(() => [
                            vue.createElementVNode("div", _hoisted_17$6, [
                              vue.createElementVNode(
                                "span",
                                {
                                  class: vue.normalizeClass(["bk-box", { "is-on": ticked[keyOf(it)] }])
                                },
                                null,
                                2
                                /* CLASS */
                              ),
                              vue.createTextVNode(
                                vue.toDisplayString(it.name),
                                1
                                /* TEXT */
                              )
                            ]),
                            vue.createElementVNode("div", _hoisted_18$5, [
                              vue.createTextVNode(
                                vue.toDisplayString(it.label),
                                1
                                /* TEXT */
                              ),
                              it.what && it.what !== it.name ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 0 },
                                [
                                  vue.createTextVNode(
                                    " · " + vue.toDisplayString(vue.unref(nice)(it.what)),
                                    1
                                    /* TEXT */
                                  )
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : vue.createCommentVNode("v-if", true)
                            ])
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["selected", "data-pick", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    cashRule.value && cashRule.value.enabled ? (vue.openBlock(), vue.createBlock(_component_PgRow, { key: 0 }, {
                      actions: vue.withCtx(() => [
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => form.cash = $event),
                            class: "pg-input bk-repay",
                            type: "number",
                            min: "0",
                            step: "0.01",
                            placeholder: "0.00",
                            "data-field": "desk-cash"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, form.cash]
                        ])
                      ]),
                      default: vue.withCtx(() => [
                        _cache[16] || (_cache[16] = vue.createElementVNode(
                          "div",
                          { class: "pg-row-title bk-plain-title" },
                          "Cash from their account here",
                          -1
                          /* HOISTED */
                        )),
                        vue.createElementVNode(
                          "div",
                          _hoisted_22$4,
                          "It stays theirs but is held by the bank until the loan is paid · " + vue.toDisplayString(vue.unref(money)(borrower.value.balanceHere)) + " in the account",
                          1
                          /* TEXT */
                        )
                      ]),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true),
                    !offered.value.length && !(cashRule.value && cashRule.value.enabled) ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
                      default: vue.withCtx(() => _cache[17] || (_cache[17] = [
                        vue.createTextVNode("Nothing the bank lends against.")
                      ])),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  notShown.value ? (vue.openBlock(), vue.createElementBlock(
                    "p",
                    _hoisted_23$4,
                    "Not shown: " + vue.toDisplayString(notShown.value) + ".",
                    1
                    /* TEXT */
                  )) : vue.createCommentVNode("v-if", true),
                  vue.createElementVNode(
                    "p",
                    _hoisted_24$4,
                    vue.toDisplayString(preview.value),
                    1
                    /* TEXT */
                  ),
                  vue.createElementVNode("div", _hoisted_25$4, [
                    vue.createVNode(_component_PgButton, {
                      variant: "primary",
                      "data-act": "desk-issue",
                      onClick: issue
                    }, {
                      default: vue.withCtx(() => _cache[18] || (_cache[18] = [
                        vue.createTextVNode("Issue")
                      ])),
                      _: 1
                      /* STABLE */
                    })
                  ])
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createElementVNode("div", _hoisted_26$4, [
              _cache[25] || (_cache[25] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Open loans",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode(
                "p",
                _hoisted_27$4,
                vue.toDisplayString(desk.onDefault === "auto" ? "Collateral is taken by the bank itself when a loan defaults." : "A defaulted loan waits here until its collateral is seized or the borrower pays."),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_28$4, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(desk.loans, (l) => {
                    return vue.openBlock(), vue.createBlock(_sfc_main$e, {
                      key: l.id,
                      loan: l
                    }, null, 8, ["loan"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !desk.loans.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => _cache[22] || (_cache[22] = [
                    vue.createTextVNode("No open loans.")
                  ])),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ]),
              _cache[26] || (_cache[26] = vue.createElementVNode(
                "h2",
                { class: "pg-label bk-gap" },
                "Held by the bank",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_29$4, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(desk.held, (r) => {
                    return vue.openBlock(), vue.createElementBlock("div", {
                      key: r.id,
                      class: "bk-note pg-box",
                      "data-held": r.id
                    }, [
                      vue.createElementVNode("div", _hoisted_31$4, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(r.item_name),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(
                          _component_PgPill,
                          { variant: "danger" },
                          {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(r.type_label),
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
                      vue.createElementVNode("div", _hoisted_32$4, [
                        vue.createTextVNode(
                          "Taken from " + vue.toDisplayString(r.ownerName) + " for loan #" + vue.toDisplayString(r.loan_id) + " on " + vue.toDisplayString(vue.unref(when)(r.taken)) + " · worth ",
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_33$4,
                          vue.toDisplayString(vue.unref(money)(r.value)),
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.unref(S).canSeize ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_34$4, [
                        vue.createVNode(_sfc_main$f, {
                          variant: "",
                          "data-act": "desk-restore",
                          onConfirm: ($event) => vue.unref(post)("deskRestore", { pledgeId: r.id })
                        }, {
                          default: vue.withCtx(() => _cache[23] || (_cache[23] = [
                            vue.createTextVNode("Return to owner")
                          ])),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onConfirm"])
                      ])) : vue.createCommentVNode("v-if", true)
                    ], 8, _hoisted_30$4);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !desk.held.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => _cache[24] || (_cache[24] = [
                    vue.createTextVNode("Nothing held.")
                  ])),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$9 = { class: "bk-page" };
  const _hoisted_2$8 = { class: "pg-line bk-toolbar" };
  const _hoisted_3$8 = { class: "pg-text bk-small" };
  const _hoisted_4$8 = { class: "pg-num" };
  const _hoisted_5$8 = { class: "pg-num" };
  const _hoisted_6$7 = { class: "pg-num" };
  const _hoisted_7$7 = { class: "pg-list pg-grow bk-holders" };
  const _hoisted_8$6 = ["data-holder"];
  const _hoisted_9$6 = { class: "pg-row-title" };
  const _hoisted_10$6 = { class: "pg-row-sub" };
  const _hoisted_11$6 = { class: "pg-num" };
  const _hoisted_12$5 = { class: "pg-num" };
  const _hoisted_13$5 = { class: "pg-price bk-big" };
  const _hoisted_14$5 = { class: "bk-fold-val" };
  const _hoisted_15$5 = {
    key: 0,
    class: "pg-table bk-table bk-holder-accounts"
  };
  const _hoisted_16$5 = ["data-row"];
  const _hoisted_17$5 = { class: "bk-r pg-num" };
  const _hoisted_18$4 = { class: "pg-line" };
  const _hoisted_19$4 = ["onUpdate:modelValue", "onKeydown"];
  const _hoisted_20$4 = ["onUpdate:modelValue", "onKeydown"];
  const _sfc_main$9 = {
    __name: "Accounts",
    setup(__props) {
      const term = vue.ref("");
      const rows = vue.ref([]);
      const sort = vue.ref("recent");
      const openIds = vue.reactive({});
      const adj = vue.reactive({});
      const keyOf = (r) => `${r.charidentifier}|${r.branch}`;
      const of = (r) => adj[keyOf(r)] = adj[keyOf(r)] || { amount: "", reason: "" };
      const sorts = [
        { value: "recent", label: "Last used first" },
        { value: "name", label: "Name, A to Z" },
        { value: "most", label: "Most money first" },
        { value: "least", label: "Least money first" },
        { value: "accounts", label: "Most accounts first" }
      ];
      const order = vue.ref([]);
      function holdersOf(list) {
        const by = /* @__PURE__ */ new Map();
        for (const r of list) {
          const id = String(r.charidentifier);
          let h = by.get(id);
          if (!h) {
            h = { id, name: r.name, accounts: [], total: 0, used: 0 };
            by.set(id, h);
          }
          h.accounts.push(r);
          h.total += Number(r.balance) || 0;
          h.used = Math.max(h.used, Number(r.used) || 0);
        }
        return [...by.values()];
      }
      function reorder() {
        const list = holdersOf(rows.value);
        const cmp = {
          recent: (a, b) => b.used - a.used,
          name: (a, b) => String(a.name).localeCompare(String(b.name)),
          most: (a, b) => b.total - a.total,
          least: (a, b) => a.total - b.total,
          accounts: (a, b) => b.accounts.length - a.accounts.length || String(a.name).localeCompare(String(b.name))
        }[sort.value];
        order.value = list.sort((a, b) => cmp(a, b) || a.id.localeCompare(b.id)).map((h) => h.id);
      }
      const holders = vue.computed(() => {
        const by = new Map(holdersOf(rows.value).map((h) => [h.id, h]));
        return order.value.map((id) => by.get(id)).filter(Boolean);
      });
      const grand = vue.computed(() => rows.value.reduce((n, r) => n + (Number(r.balance) || 0), 0));
      const search = () => post("adminSearch", { term: term.value });
      function clear() {
        term.value = "";
        search();
      }
      vue.watch(() => S.tab, (t) => {
        if (t === "admin") search();
      });
      vue.watch(sort, reorder);
      ui.onMessage({
        admin(m) {
          rows.value = m.rows || [];
          for (const k of Object.keys(adj)) delete adj[k];
          reorder();
          if (order.value.length === 1) openIds[order.value[0]] = true;
        },
        adminRow(m) {
          const r = rows.value.find((x) => String(x.charidentifier) === String(m.charId) && x.branch === m.branch);
          if (r) r.balance = m.balance;
          delete adj[`${m.charId}|${m.branch}`];
        }
      });
      function apply(r) {
        const a = of(r), delta = Number(a.amount) || 0;
        if (delta) post("adminAdjust", { charId: r.charidentifier, branch: r.branch, delta, reason: a.reason });
      }
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$9, [
          vue.createElementVNode("div", _hoisted_2$8, [
            vue.withDirectives(vue.createElementVNode(
              "input",
              {
                "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => term.value = $event),
                class: "pg-input bk-search",
                type: "text",
                placeholder: "Name or character id",
                "data-field": "admin-term",
                onKeydown: vue.withKeys(search, ["enter"])
              },
              null,
              544
              /* NEED_HYDRATION, NEED_PATCH */
            ), [
              [vue.vModelText, term.value]
            ]),
            vue.createVNode(_component_PgButton, {
              "data-act": "admin-search",
              onClick: search
            }, {
              default: vue.withCtx(() => _cache[2] || (_cache[2] = [
                vue.createTextVNode("Search")
              ])),
              _: 1
              /* STABLE */
            }),
            term.value ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
              key: 0,
              variant: "quiet",
              "data-act": "admin-clear",
              onClick: clear
            }, {
              default: vue.withCtx(() => _cache[3] || (_cache[3] = [
                vue.createTextVNode("Show everyone")
              ])),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true),
            _cache[4] || (_cache[4] = vue.createElementVNode(
              "span",
              { class: "pg-grow" },
              null,
              -1
              /* HOISTED */
            )),
            vue.createVNode(_component_PgSwitcher, {
              modelValue: sort.value,
              "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => sort.value = $event),
              options: sorts,
              "data-field": "admin-sort"
            }, null, 8, ["modelValue"])
          ]),
          vue.createElementVNode("p", _hoisted_3$8, [
            vue.createElementVNode(
              "span",
              _hoisted_4$8,
              vue.toDisplayString(holders.value.length),
              1
              /* TEXT */
            ),
            vue.createTextVNode(
              " " + vue.toDisplayString(holders.value.length === 1 ? "holder" : "holders") + ", ",
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "span",
              _hoisted_5$8,
              vue.toDisplayString(rows.value.length),
              1
              /* TEXT */
            ),
            vue.createTextVNode(
              " " + vue.toDisplayString(rows.value.length === 1 ? "account" : "accounts") + ", ",
              1
              /* TEXT */
            ),
            vue.createElementVNode(
              "span",
              _hoisted_6$7,
              vue.toDisplayString(vue.unref(money)(grand.value)),
              1
              /* TEXT */
            ),
            _cache[5] || (_cache[5] = vue.createTextVNode(" in all. ")),
            !term.value ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                vue.createTextVNode(" Showing the holders who used the bank most recently; search for anyone else.")
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true)
          ]),
          vue.createElementVNode("div", _hoisted_7$7, [
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(holders.value, (h) => {
                return vue.openBlock(), vue.createElementBlock("div", {
                  key: h.id,
                  class: vue.normalizeClass(["bk-holder-box", { "is-open": openIds[h.id] }]),
                  "data-holder": h.id
                }, [
                  vue.createVNode(_component_PgRow, {
                    current: !!openIds[h.id],
                    onClick: ($event) => openIds[h.id] = !openIds[h.id]
                  }, {
                    actions: vue.withCtx(() => [
                      vue.createElementVNode(
                        "b",
                        _hoisted_13$5,
                        vue.toDisplayString(vue.unref(money)(h.total)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode(
                        "span",
                        _hoisted_14$5,
                        vue.toDisplayString(openIds[h.id] ? "–" : "+"),
                        1
                        /* TEXT */
                      )
                    ]),
                    default: vue.withCtx(() => [
                      vue.createElementVNode(
                        "div",
                        _hoisted_9$6,
                        vue.toDisplayString(h.name),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_10$6, [
                        _cache[6] || (_cache[6] = vue.createTextVNode("Character ")),
                        vue.createElementVNode(
                          "span",
                          _hoisted_11$6,
                          vue.toDisplayString(h.id),
                          1
                          /* TEXT */
                        ),
                        _cache[7] || (_cache[7] = vue.createTextVNode(" · ")),
                        vue.createElementVNode(
                          "span",
                          _hoisted_12$5,
                          vue.toDisplayString(h.accounts.length),
                          1
                          /* TEXT */
                        ),
                        vue.createTextVNode(
                          " " + vue.toDisplayString(h.accounts.length === 1 ? "account" : "accounts"),
                          1
                          /* TEXT */
                        ),
                        h.used ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · last used " + vue.toDisplayString(vue.unref(when)(h.used)),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ])
                    ]),
                    _: 2
                    /* DYNAMIC */
                  }, 1032, ["current", "onClick"]),
                  openIds[h.id] ? (vue.openBlock(), vue.createElementBlock("table", _hoisted_15$5, [
                    _cache[9] || (_cache[9] = vue.createElementVNode(
                      "thead",
                      null,
                      [
                        vue.createElementVNode("tr", null, [
                          vue.createElementVNode("th", null, "Branch"),
                          vue.createElementVNode("th", { class: "bk-r" }, "Balance"),
                          vue.createElementVNode("th", null, "Add or take away")
                        ])
                      ],
                      -1
                      /* HOISTED */
                    )),
                    vue.createElementVNode("tbody", null, [
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(h.accounts, (r) => {
                          return vue.openBlock(), vue.createElementBlock("tr", {
                            key: keyOf(r),
                            "data-row": keyOf(r)
                          }, [
                            vue.createElementVNode(
                              "td",
                              null,
                              vue.toDisplayString(r.branchLabel),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode(
                              "td",
                              _hoisted_17$5,
                              vue.toDisplayString(vue.unref(money)(r.balance)),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("td", null, [
                              vue.createElementVNode("div", _hoisted_18$4, [
                                vue.withDirectives(vue.createElementVNode("input", {
                                  "onUpdate:modelValue": ($event) => of(r).amount = $event,
                                  class: "pg-input bk-repay",
                                  type: "number",
                                  step: "0.01",
                                  placeholder: "+/-",
                                  onKeydown: vue.withKeys(($event) => apply(r), ["enter"])
                                }, null, 40, _hoisted_19$4), [
                                  [vue.vModelText, of(r).amount]
                                ]),
                                vue.withDirectives(vue.createElementVNode("input", {
                                  "onUpdate:modelValue": ($event) => of(r).reason = $event,
                                  class: "pg-input",
                                  type: "text",
                                  placeholder: "reason",
                                  onKeydown: vue.withKeys(($event) => apply(r), ["enter"])
                                }, null, 40, _hoisted_20$4), [
                                  [vue.vModelText, of(r).reason]
                                ]),
                                vue.createVNode(_component_PgButton, {
                                  "data-act": "admin-adjust",
                                  onClick: ($event) => apply(r)
                                }, {
                                  default: vue.withCtx(() => _cache[8] || (_cache[8] = [
                                    vue.createTextVNode("Apply")
                                  ])),
                                  _: 2
                                  /* DYNAMIC */
                                }, 1032, ["onClick"])
                              ])
                            ])
                          ], 8, _hoisted_16$5);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      ))
                    ])
                  ])) : vue.createCommentVNode("v-if", true)
                ], 10, _hoisted_8$6);
              }),
              128
              /* KEYED_FRAGMENT */
            )),
            !holders.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
              default: vue.withCtx(() => _cache[10] || (_cache[10] = [
                vue.createTextVNode("No accounts found.")
              ])),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true)
          ])
        ]);
      };
    }
  };
  const _hoisted_1$8 = { class: "bk-page" };
  const _hoisted_2$7 = { class: "bk-cols" };
  const _hoisted_3$7 = { class: "bk-col" };
  const _hoisted_4$7 = { class: "pg-list" };
  const _hoisted_5$7 = { class: "pg-row-title" };
  const _hoisted_6$6 = { class: "pg-row-sub" };
  const _hoisted_7$6 = { class: "pg-price bk-big" };
  const _hoisted_8$5 = { class: "pg-label bk-gap" };
  const _hoisted_9$5 = { class: "pg-line" };
  const _hoisted_10$5 = { class: "bk-col" };
  const _hoisted_11$5 = { class: "pg-label" };
  const _hoisted_12$4 = { class: "pg-table-wrap" };
  const _hoisted_13$4 = { class: "pg-table bk-table" };
  const _hoisted_14$4 = { class: "pg-num" };
  const _hoisted_15$4 = { class: "pg-muted" };
  const _hoisted_16$4 = { class: "bk-r pg-num" };
  const _hoisted_17$4 = { key: 0 };
  const _sfc_main$8 = {
    __name: "JobAccounts",
    setup(__props) {
      const picked = vue.ref("");
      const amount = vue.ref("");
      const list = vue.computed(() => S.data && S.data.jobAccounts || []);
      const acc = vue.computed(() => list.value.find((a) => a.job === picked.value) || list.value[0] || null);
      const sum = (v) => {
        v = Number(v);
        return isFinite(v) && v > 0 ? Math.round(v * 100) / 100 : 0;
      };
      function act(name) {
        const a = sum(amount.value);
        if (a && acc.value) post(name, { job: acc.value.job, amount: a });
      }
      return (_ctx, _cache) => {
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$8, [
          vue.createElementVNode("div", _hoisted_2$7, [
            vue.createElementVNode("div", _hoisted_3$7, [
              _cache[6] || (_cache[6] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Your job's accounts",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_4$7, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(list.value, (a) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: a.job,
                      current: acc.value && a.job === acc.value.job,
                      "data-job-account": a.job,
                      onClick: ($event) => picked.value = a.job
                    }, {
                      actions: vue.withCtx(() => [
                        vue.createElementVNode(
                          "b",
                          _hoisted_7$6,
                          vue.toDisplayString(vue.unref(money)(a.balance)),
                          1
                          /* TEXT */
                        )
                      ]),
                      default: vue.withCtx(() => [
                        vue.createElementVNode(
                          "div",
                          _hoisted_5$7,
                          vue.toDisplayString(a.label),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("div", _hoisted_6$6, [
                          !a.withdraw ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              vue.createTextVNode("Deposits only at your rank")
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : a.limit ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 1 },
                            [
                              vue.createTextVNode(
                                "You may take out " + vue.toDisplayString(vue.unref(money)(a.left)) + " more today (limit " + vue.toDisplayString(vue.unref(money)(a.limit)) + " a day)",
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
                              vue.createTextVNode("No daily limit at your rank")
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          ))
                        ])
                      ]),
                      _: 2
                      /* DYNAMIC */
                    }, 1032, ["current", "data-job-account", "onClick"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ]),
              acc.value ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  vue.createElementVNode(
                    "h2",
                    _hoisted_8$5,
                    vue.toDisplayString(acc.value.label),
                    1
                    /* TEXT */
                  ),
                  vue.createVNode(_component_PgInput, {
                    modelValue: amount.value,
                    "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => amount.value = $event),
                    label: "Amount",
                    type: "number",
                    min: "0",
                    placeholder: "0.00",
                    "data-field": "job-amount"
                  }, null, 8, ["modelValue"]),
                  vue.createElementVNode("div", _hoisted_9$5, [
                    vue.createVNode(_component_PgButton, {
                      variant: "primary",
                      "data-act": "job-deposit",
                      onClick: _cache[1] || (_cache[1] = ($event) => act("jobDeposit"))
                    }, {
                      default: vue.withCtx(() => _cache[3] || (_cache[3] = [
                        vue.createTextVNode("Deposit cash")
                      ])),
                      _: 1
                      /* STABLE */
                    }),
                    acc.value.withdraw ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                      key: 0,
                      "data-act": "job-withdraw",
                      onClick: _cache[2] || (_cache[2] = ($event) => act("jobWithdraw"))
                    }, {
                      default: vue.withCtx(() => _cache[4] || (_cache[4] = [
                        vue.createTextVNode("Withdraw cash")
                      ])),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  _cache[5] || (_cache[5] = vue.createElementVNode(
                    "p",
                    { class: "pg-text" },
                    "Deposits come from the cash on your person; withdrawals are paid to you in cash.",
                    -1
                    /* HOISTED */
                  ))
                ],
                64
                /* STABLE_FRAGMENT */
              )) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createElementVNode("div", _hoisted_10$5, [
              vue.createElementVNode("h2", _hoisted_11$5, [
                _cache[7] || (_cache[7] = vue.createTextVNode("Latest entries")),
                acc.value ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createTextVNode(
                      " · " + vue.toDisplayString(acc.value.label),
                      1
                      /* TEXT */
                    )
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : vue.createCommentVNode("v-if", true)
              ]),
              vue.createElementVNode("div", _hoisted_12$4, [
                vue.createElementVNode("table", _hoisted_13$4, [
                  _cache[10] || (_cache[10] = vue.createElementVNode(
                    "thead",
                    null,
                    [
                      vue.createElementVNode("tr", null, [
                        vue.createElementVNode("th", null, "Date"),
                        vue.createElementVNode("th", null, "Entry"),
                        vue.createElementVNode("th", null, "By"),
                        vue.createElementVNode("th", { class: "bk-r" }, "Amount"),
                        vue.createElementVNode("th", { class: "bk-r" }, "Balance")
                      ])
                    ],
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode("tbody", null, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(acc.value ? acc.value.lines : [], (r, i) => {
                        return vue.openBlock(), vue.createElementBlock("tr", { key: i }, [
                          vue.createElementVNode(
                            "td",
                            _hoisted_14$4,
                            vue.toDisplayString(vue.unref(when)(r.at)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode("td", null, [
                            vue.createTextVNode(
                              vue.toDisplayString(vue.unref(kindLabel)(r.kind)),
                              1
                              /* TEXT */
                            ),
                            r.note && r.note !== r.kind ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                _cache[8] || (_cache[8] = vue.createElementVNode(
                                  "br",
                                  null,
                                  null,
                                  -1
                                  /* HOISTED */
                                )),
                                vue.createElementVNode(
                                  "span",
                                  _hoisted_15$4,
                                  vue.toDisplayString(r.note),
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
                            null,
                            vue.toDisplayString(r.who || ""),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            {
                              class: vue.normalizeClass(["bk-r pg-num", Number(r.amount) < 0 ? "pg-loss" : "pg-gain"])
                            },
                            vue.toDisplayString(vue.unref(money)(r.amount)),
                            3
                            /* TEXT, CLASS */
                          ),
                          vue.createElementVNode(
                            "td",
                            _hoisted_16$4,
                            vue.toDisplayString(r.balance_after == null ? "" : vue.unref(money)(r.balance_after)),
                            1
                            /* TEXT */
                          )
                        ]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !acc.value || !acc.value.lines.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_17$4, _cache[9] || (_cache[9] = [
                      vue.createElementVNode(
                        "td",
                        {
                          colspan: "5",
                          class: "pg-empty"
                        },
                        "Nothing yet.",
                        -1
                        /* HOISTED */
                      )
                    ]))) : vue.createCommentVNode("v-if", true)
                  ])
                ])
              ])
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$7 = { class: "bk-page" };
  const _hoisted_2$6 = { class: "bk-figures" };
  const _hoisted_3$6 = {
    key: 0,
    class: "bk-figure"
  };
  const _hoisted_4$6 = { class: "pg-label" };
  const _hoisted_5$6 = {
    class: "pg-price bk-big",
    "data-tr-balance": ""
  };
  const _hoisted_6$5 = { class: "bk-figure" };
  const _hoisted_7$5 = { class: "pg-label" };
  const _hoisted_8$4 = { class: "pg-price bk-big" };
  const _hoisted_9$4 = {
    key: 1,
    class: "bk-figure"
  };
  const _hoisted_10$4 = { class: "pg-price bk-big" };
  const _hoisted_11$4 = { class: "bk-cols" };
  const _hoisted_12$3 = { class: "bk-col" };
  const _hoisted_13$3 = { class: "pg-list" };
  const _hoisted_14$3 = { class: "pg-row-title" };
  const _hoisted_15$3 = { class: "pg-row-sub" };
  const _hoisted_16$3 = { class: "bk-share" };
  const _hoisted_17$3 = { class: "pg-muted pg-num" };
  const _hoisted_18$3 = { class: "pg-price bk-big" };
  const _hoisted_19$3 = { class: "pg-row-title" };
  const _hoisted_20$3 = { class: "pg-row-sub" };
  const _hoisted_21$3 = { class: "pg-num" };
  const _hoisted_22$3 = { class: "bk-share" };
  const _hoisted_23$3 = { class: "pg-muted pg-num" };
  const _hoisted_24$3 = { class: "pg-price bk-big" };
  const _hoisted_25$3 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_26$3 = {
    key: 0,
    class: "bk-col"
  };
  const _hoisted_27$3 = { class: "pg-label" };
  const _hoisted_28$3 = { class: "pg-list" };
  const _hoisted_29$3 = { class: "pg-row-title bk-plain-title" };
  const _hoisted_30$3 = { class: "pg-table-wrap" };
  const _hoisted_31$3 = { class: "pg-table bk-table" };
  const _hoisted_32$3 = { class: "pg-num" };
  const _hoisted_33$3 = { key: 0 };
  const _hoisted_34$3 = { class: "bk-fold-val" };
  const _hoisted_35$3 = {
    key: 0,
    class: "bk-fold-body bk-col"
  };
  const _hoisted_36$3 = { class: "bk-jobform" };
  const _hoisted_37$3 = { class: "pg-line" };
  const _hoisted_38$2 = { class: "bk-col" };
  const _hoisted_39$2 = { class: "pg-label" };
  const _hoisted_40$1 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_41$1 = { class: "bk-jobform" };
  const _hoisted_42$1 = { class: "pg-line" };
  const _hoisted_43$1 = { class: "pg-text" };
  const _hoisted_44$1 = {
    key: 2,
    class: "pg-text"
  };
  const _hoisted_45$1 = {
    key: 1,
    class: "pg-label"
  };
  const _hoisted_46$1 = { class: "bk-fold-val" };
  const _hoisted_47$1 = { class: "bk-jobform" };
  const _hoisted_48$1 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_49$1 = {
    key: 1,
    class: "pg-text"
  };
  const _hoisted_50$1 = { class: "pg-num" };
  const _hoisted_51$1 = { class: "pg-num" };
  const _hoisted_52$1 = { class: "pg-line" };
  const _hoisted_53$1 = {
    key: 3,
    class: "pg-text"
  };
  const _hoisted_54$1 = {
    key: 4,
    class: "pg-text"
  };
  const _hoisted_55$1 = {
    key: 5,
    class: "pg-text"
  };
  const _hoisted_56$1 = { class: "pg-label bk-gap" };
  const _hoisted_57$1 = { class: "pg-table-wrap" };
  const _hoisted_58$1 = { class: "pg-table bk-table" };
  const _hoisted_59$1 = { class: "pg-num" };
  const _hoisted_60$1 = { class: "pg-muted" };
  const _hoisted_61$1 = { class: "bk-r pg-num" };
  const _hoisted_62$1 = { key: 0 };
  const NEW = "+new", TREASURY = "*treasury";
  const _sfc_main$7 = {
    __name: "Treasury",
    setup(__props) {
      const desk = vue.reactive({ on: false, label: "Treasury", balance: 0, lends: false, week: [], rows: [], accounts: [], admin: false });
      const picked = vue.ref(TREASURY);
      let movedTo = "";
      const openRules = vue.ref(false), openFix = vue.ref(false);
      ui.onMessage("treasury", (m) => {
        Object.assign(desk, { on: false, label: "Treasury", balance: 0, lends: false, week: [], rows: [], accounts: [], admin: false }, m.desk || {});
        if (!desk.on && picked.value === TREASURY) picked.value = desk.accounts.length ? desk.accounts[0].job : NEW;
        if (movedTo && desk.accounts.some((a) => a.job === movedTo)) picked.value = movedTo;
        movedTo = "";
        if (picked.value !== TREASURY && picked.value !== NEW && !desk.accounts.some((a) => a.job === picked.value)) {
          picked.value = desk.on ? TREASURY : desk.accounts.length ? desk.accounts[0].job : NEW;
        }
        move.amount = "";
        move.reason = "";
        fix.amount = "";
        fix.reason = "";
        load();
      });
      vue.watch(() => S.tab, (t) => {
        if (t === "treasury") post("treasury");
      });
      const acc = vue.computed(() => desk.accounts.find((a) => a.job === picked.value) || null);
      const inJobs = vue.computed(() => desk.accounts.reduce((n, a) => n + (Number(a.balance) || 0), 0));
      const total = vue.computed(() => (desk.on ? Number(desk.balance) || 0 : 0) + inJobs.value);
      const share = (n) => total.value > 0 ? Math.max(0, Math.min(100, (Number(n) || 0) * 100 / total.value)) : 0;
      const pct = (n) => {
        if (!(total.value > 0)) return "";
        const p = share(n);
        return p > 0 && p < 1 ? "under 1%" : Math.round(p) + "%";
      };
      const sum = (v) => {
        v = Number(v);
        return isFinite(v) && v > 0 ? Math.round(v * 100) / 100 : 0;
      };
      const move = vue.reactive({ dir: "in", amount: "", reason: "" });
      const dirs = vue.computed(() => acc.value ? [
        !acc.value.closed && { value: "in", label: `${desk.label} → ${acc.value.label}` },
        { value: "out", label: `${acc.value.label} → ${desk.label}` }
      ].filter(Boolean) : []);
      vue.watch(acc, (a) => {
        if (a && a.closed) move.dir = "out";
      });
      const after = vue.computed(() => {
        const a = sum(move.amount);
        if (!a || !acc.value) return "";
        const t = desk.balance + (move.dir === "in" ? -a : a), j = acc.value.balance + (move.dir === "in" ? a : -a);
        if (t < 0) return `The ${desk.label.toLowerCase()} only holds ${money(desk.balance)}.`;
        if (move.dir === "in" && desk.moveLimit && a > desk.moveLeft) return `You may move ${money(desk.moveLeft)} more out of the treasury today.`;
        if (j < 0) return `${acc.value.label} only holds ${money(acc.value.balance)}.`;
        return `Afterwards: ${desk.label} ${money(t)}, ${acc.value.label} ${money(j)}.`;
      });
      function doMove() {
        const a = sum(move.amount);
        if (a && acc.value) post("treasuryMove", { job: acc.value.job, dir: move.dir, amount: a, reason: move.reason });
      }
      const form = vue.reactive({ job: "", label: "", view: 0, withdraw: 0, dailyLimit: 0, noLimit: 99, senior: "all" });
      const seniorOptions = [{ value: "all", label: "Everyone has the limit" }, { value: "some", label: "Senior ranks have none" }];
      function load() {
        const a = acc.value;
        Object.assign(form, a ? {
          job: a.job,
          label: a.label,
          view: a.view,
          withdraw: a.withdraw,
          dailyLimit: a.dailyLimit,
          noLimit: a.noLimit >= 99 ? a.withdraw : a.noLimit,
          senior: a.noLimit >= 99 ? "all" : "some"
        } : { job: "", label: "", view: 0, withdraw: 0, dailyLimit: 0, noLimit: 0, senior: "all" });
      }
      vue.watch(picked, () => {
        load();
        openRules.value = false;
      });
      function save() {
        const job = String(form.job).trim();
        if (!job) return;
        post("jobSave", {
          job,
          label: form.label,
          view: Number(form.view) || 0,
          withdraw: Number(form.withdraw) || 0,
          dailyLimit: Number(form.dailyLimit) || 0,
          noLimit: form.senior === "some" ? Number(form.noLimit) || 0 : 99,
          from: acc.value ? acc.value.job : ""
        });
        if (moving.value) movedTo = moving.value;
        else picked.value = job.toLowerCase();
      }
      const moving = vue.computed(() => {
        const j = String(form.job).trim().toLowerCase();
        return acc.value && j && j !== acc.value.job ? j : "";
      });
      const rules = (a) => a.closed ? "Closed · its money is still here" : (a.dailyLimit > 0 ? `Members take out up to ${money(a.dailyLimit)} a day` : "No daily limit") + ` · from rank ${a.withdraw}` + (a.paid30 > 0 ? ` · ${money(a.paid30)} from the treasury in 30 days` : "");
      const fix = vue.reactive({ way: "add", amount: "", reason: "" });
      const ways = [{ value: "add", label: "Add money" }, { value: "take", label: "Take money away" }];
      function doFix() {
        const a = sum(fix.amount);
        if (a) post("ledgerAdjust", { delta: fix.way === "take" ? -a : a, reason: fix.reason });
      }
      return (_ctx, _cache) => {
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgButton = vue.resolveComponent("PgButton");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$7, [
          vue.createCommentVNode(" how much money is where "),
          vue.createElementVNode("div", _hoisted_2$6, [
            desk.on ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_3$6, [
              vue.createElementVNode(
                "span",
                _hoisted_4$6,
                "In the " + vue.toDisplayString(desk.label.toLowerCase()),
                1
                /* TEXT */
              ),
              vue.createElementVNode(
                "b",
                _hoisted_5$6,
                vue.toDisplayString(vue.unref(money)(desk.balance)),
                1
                /* TEXT */
              )
            ])) : vue.createCommentVNode("v-if", true),
            vue.createElementVNode("div", _hoisted_6$5, [
              vue.createElementVNode(
                "span",
                _hoisted_7$5,
                "In job accounts (" + vue.toDisplayString(desk.accounts.length) + ")",
                1
                /* TEXT */
              ),
              vue.createElementVNode(
                "b",
                _hoisted_8$4,
                vue.toDisplayString(vue.unref(money)(inJobs.value)),
                1
                /* TEXT */
              )
            ]),
            desk.on ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_9$4, [
              _cache[18] || (_cache[18] = vue.createElementVNode(
                "span",
                { class: "pg-label" },
                "Together",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode(
                "b",
                _hoisted_10$4,
                vue.toDisplayString(vue.unref(money)(total.value)),
                1
                /* TEXT */
              )
            ])) : vue.createCommentVNode("v-if", true)
          ]),
          vue.createElementVNode("div", _hoisted_11$4, [
            vue.createElementVNode("div", _hoisted_12$3, [
              _cache[21] || (_cache[21] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Where the money is",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_13$3, [
                desk.on ? (vue.openBlock(), vue.createBlock(_component_PgRow, {
                  key: 0,
                  current: picked.value === TREASURY,
                  "data-desk-row": "treasury",
                  onClick: _cache[0] || (_cache[0] = ($event) => picked.value = TREASURY)
                }, {
                  actions: vue.withCtx(() => [
                    vue.createElementVNode(
                      "span",
                      _hoisted_17$3,
                      vue.toDisplayString(pct(desk.balance)),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "b",
                      _hoisted_18$3,
                      vue.toDisplayString(vue.unref(money)(desk.balance)),
                      1
                      /* TEXT */
                    )
                  ]),
                  default: vue.withCtx(() => [
                    vue.createElementVNode(
                      "div",
                      _hoisted_14$3,
                      vue.toDisplayString(desk.label),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode(
                      "div",
                      _hoisted_15$3,
                      vue.toDisplayString(desk.lends ? "Fees, taxes and loan interest arrive here; loans are paid out of it" : "Fees, taxes and loan interest arrive here"),
                      1
                      /* TEXT */
                    ),
                    vue.createElementVNode("div", _hoisted_16$3, [
                      vue.createElementVNode(
                        "i",
                        {
                          style: vue.normalizeStyle({ width: share(desk.balance) + "%" })
                        },
                        null,
                        4
                        /* STYLE */
                      )
                    ])
                  ]),
                  _: 1
                  /* STABLE */
                }, 8, ["current"])) : vue.createCommentVNode("v-if", true),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(desk.accounts, (a) => {
                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                      key: a.job,
                      current: picked.value === a.job,
                      "data-desk-row": a.job,
                      onClick: ($event) => picked.value = a.job
                    }, {
                      actions: vue.withCtx(() => [
                        vue.createElementVNode(
                          "span",
                          _hoisted_23$3,
                          vue.toDisplayString(pct(a.balance)),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "b",
                          _hoisted_24$3,
                          vue.toDisplayString(vue.unref(money)(a.balance)),
                          1
                          /* TEXT */
                        )
                      ]),
                      default: vue.withCtx(() => [
                        vue.createElementVNode(
                          "div",
                          _hoisted_19$3,
                          vue.toDisplayString(a.label),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("div", _hoisted_20$3, [
                          _cache[19] || (_cache[19] = vue.createTextVNode("Job ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_21$3,
                            vue.toDisplayString(a.job),
                            1
                            /* TEXT */
                          ),
                          vue.createTextVNode(
                            " · " + vue.toDisplayString(rules(a)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", _hoisted_22$3, [
                          vue.createElementVNode(
                            "i",
                            {
                              style: vue.normalizeStyle({ width: share(a.balance) + "%" })
                            },
                            null,
                            4
                            /* STYLE */
                          )
                        ])
                      ]),
                      _: 2
                      /* DYNAMIC */
                    }, 1032, ["current", "data-desk-row", "onClick"]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                vue.createVNode(_component_PgRow, {
                  current: picked.value === NEW,
                  "data-desk-row": "new",
                  onClick: _cache[1] || (_cache[1] = ($event) => picked.value = NEW)
                }, {
                  default: vue.withCtx(() => _cache[20] || (_cache[20] = [
                    vue.createElementVNode(
                      "div",
                      { class: "pg-row-title" },
                      "+ Open a new job account",
                      -1
                      /* HOISTED */
                    ),
                    vue.createElementVNode(
                      "div",
                      { class: "pg-row-sub" },
                      "For a newspaper, a saloon, the sheriff's office…",
                      -1
                      /* HOISTED */
                    )
                  ])),
                  _: 1
                  /* STABLE */
                }, 8, ["current"])
              ]),
              !desk.on ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_25$3, "The treasury is switched off on this server, so money cannot be moved into job accounts from here.")) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createCommentVNode(" the treasury "),
            picked.value === TREASURY ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_26$3, [
              vue.createElementVNode(
                "h2",
                _hoisted_27$3,
                vue.toDisplayString(desk.label) + " · last 7 days",
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_28$3, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(desk.week, (w) => {
                    return vue.openBlock(), vue.createBlock(
                      _component_PgRow,
                      {
                        key: w.kind
                      },
                      {
                        actions: vue.withCtx(() => [
                          vue.createElementVNode(
                            "b",
                            {
                              class: vue.normalizeClass(["pg-num", w.total < 0 ? "pg-loss" : "pg-gain"])
                            },
                            vue.toDisplayString(vue.unref(money)(w.total)),
                            3
                            /* TEXT, CLASS */
                          )
                        ]),
                        default: vue.withCtx(() => [
                          vue.createElementVNode(
                            "div",
                            _hoisted_29$3,
                            vue.toDisplayString(vue.unref(kindLabel)(w.kind)),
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
                )),
                !desk.week.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => _cache[22] || (_cache[22] = [
                    vue.createTextVNode("Nothing this week.")
                  ])),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ]),
              _cache[28] || (_cache[28] = vue.createElementVNode(
                "h2",
                { class: "pg-label bk-gap" },
                "Latest entries",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_30$3, [
                vue.createElementVNode("table", _hoisted_31$3, [
                  _cache[24] || (_cache[24] = vue.createElementVNode(
                    "thead",
                    null,
                    [
                      vue.createElementVNode("tr", null, [
                        vue.createElementVNode("th", null, "Date"),
                        vue.createElementVNode("th", null, "Entry"),
                        vue.createElementVNode("th", null, "Note"),
                        vue.createElementVNode("th", { class: "bk-r" }, "Amount")
                      ])
                    ],
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode("tbody", null, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(desk.rows, (r, i) => {
                        return vue.openBlock(), vue.createElementBlock("tr", { key: i }, [
                          vue.createElementVNode(
                            "td",
                            _hoisted_32$3,
                            vue.toDisplayString(vue.unref(when)(r.at)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            null,
                            vue.toDisplayString(vue.unref(kindLabel)(r.kind)),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            null,
                            vue.toDisplayString(r.note || r.source || ""),
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "td",
                            {
                              class: vue.normalizeClass(["bk-r pg-num", r.amount < 0 ? "pg-loss" : "pg-gain"])
                            },
                            vue.toDisplayString(vue.unref(money)(r.amount)),
                            3
                            /* TEXT, CLASS */
                          )
                        ]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !desk.rows.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_33$3, _cache[23] || (_cache[23] = [
                      vue.createElementVNode(
                        "td",
                        {
                          colspan: "4",
                          class: "pg-empty"
                        },
                        "No entries yet.",
                        -1
                        /* HOISTED */
                      )
                    ]))) : vue.createCommentVNode("v-if", true)
                  ])
                ])
              ]),
              desk.admin ? (vue.openBlock(), vue.createElementBlock(
                "div",
                {
                  key: 0,
                  class: vue.normalizeClass(["bk-fold", { "is-open": openFix.value }])
                },
                [
                  vue.createElementVNode("button", {
                    type: "button",
                    class: "bk-fold-head",
                    "data-act": "fix-open",
                    onClick: _cache[2] || (_cache[2] = ($event) => openFix.value = !openFix.value)
                  }, [
                    _cache[25] || (_cache[25] = vue.createElementVNode(
                      "span",
                      null,
                      [
                        vue.createTextVNode("Correct the balance "),
                        vue.createElementVNode("span", { class: "pg-muted bk-small" }, "admins only")
                      ],
                      -1
                      /* HOISTED */
                    )),
                    vue.createElementVNode(
                      "b",
                      _hoisted_34$3,
                      vue.toDisplayString(openFix.value ? "–" : "+"),
                      1
                      /* TEXT */
                    )
                  ]),
                  openFix.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_35$3, [
                    _cache[27] || (_cache[27] = vue.createElementVNode(
                      "p",
                      { class: "pg-text" },
                      "This makes money, or removes it, with no other account involved. To pay a job, pick its account instead.",
                      -1
                      /* HOISTED */
                    )),
                    vue.createVNode(_component_PgSwitcher, {
                      modelValue: fix.way,
                      "onUpdate:modelValue": _cache[3] || (_cache[3] = ($event) => fix.way = $event),
                      options: ways,
                      "data-field": "tr-way"
                    }, null, 8, ["modelValue"]),
                    vue.createElementVNode("div", _hoisted_36$3, [
                      vue.createVNode(_component_PgInput, {
                        modelValue: fix.amount,
                        "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => fix.amount = $event),
                        label: "Amount",
                        type: "number",
                        min: "0",
                        placeholder: "0.00",
                        "data-field": "tr-amount"
                      }, null, 8, ["modelValue"]),
                      vue.createVNode(_component_PgInput, {
                        modelValue: fix.reason,
                        "onUpdate:modelValue": _cache[5] || (_cache[5] = ($event) => fix.reason = $event),
                        label: "Reason",
                        placeholder: "why",
                        "data-field": "tr-reason"
                      }, null, 8, ["modelValue"])
                    ]),
                    vue.createElementVNode("div", _hoisted_37$3, [
                      vue.createVNode(_component_PgButton, {
                        "data-act": "ledger-adjust",
                        onClick: doFix
                      }, {
                        default: vue.withCtx(() => _cache[26] || (_cache[26] = [
                          vue.createTextVNode("Apply")
                        ])),
                        _: 1
                        /* STABLE */
                      })
                    ])
                  ])) : vue.createCommentVNode("v-if", true)
                ],
                2
                /* CLASS */
              )) : vue.createCommentVNode("v-if", true)
            ])) : (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 1 },
              [
                vue.createCommentVNode(" a job account "),
                vue.createElementVNode("div", _hoisted_38$2, [
                  acc.value ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      vue.createElementVNode(
                        "h2",
                        _hoisted_39$2,
                        "Move money · " + vue.toDisplayString(acc.value.label),
                        1
                        /* TEXT */
                      ),
                      acc.value.own ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_40$1, "You hold this job yourself, so an admin has to move its money and set its rules.")) : desk.on ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 1 },
                        [
                          dirs.value.length > 1 ? (vue.openBlock(), vue.createBlock(_component_PgSwitcher, {
                            key: 0,
                            modelValue: move.dir,
                            "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => move.dir = $event),
                            options: dirs.value,
                            "data-field": "move-dir"
                          }, null, 8, ["modelValue", "options"])) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode("div", _hoisted_41$1, [
                            vue.createVNode(_component_PgInput, {
                              modelValue: move.amount,
                              "onUpdate:modelValue": _cache[7] || (_cache[7] = ($event) => move.amount = $event),
                              label: "Amount",
                              type: "number",
                              min: "0",
                              placeholder: "0.00",
                              "data-field": "move-amount"
                            }, null, 8, ["modelValue"]),
                            vue.createVNode(_component_PgInput, {
                              modelValue: move.reason,
                              "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => move.reason = $event),
                              label: "Reason",
                              placeholder: "needed: monthly budget",
                              "data-field": "move-reason"
                            }, null, 8, ["modelValue"])
                          ]),
                          vue.createElementVNode("div", _hoisted_42$1, [
                            vue.createVNode(_component_PgButton, {
                              variant: "primary",
                              "data-act": "treasury-move",
                              onClick: doMove
                            }, {
                              default: vue.withCtx(() => _cache[29] || (_cache[29] = [
                                vue.createTextVNode("Move")
                              ])),
                              _: 1
                              /* STABLE */
                            }),
                            vue.createElementVNode(
                              "span",
                              _hoisted_43$1,
                              vue.toDisplayString(after.value),
                              1
                              /* TEXT */
                            )
                          ])
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : (vue.openBlock(), vue.createElementBlock("p", _hoisted_44$1, "The treasury is switched off, so there is nothing to move money from."))
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : vue.createCommentVNode("v-if", true),
                  !acc.value ? (vue.openBlock(), vue.createElementBlock("h2", _hoisted_45$1, "A new job account")) : vue.createCommentVNode("v-if", true),
                  !acc.value || !acc.value.own ? (vue.openBlock(), vue.createElementBlock(
                    "div",
                    {
                      key: 2,
                      class: vue.normalizeClass(acc.value ? ["bk-fold", { "is-open": openRules.value }] : "bk-col")
                    },
                    [
                      acc.value ? (vue.openBlock(), vue.createElementBlock("button", {
                        key: 0,
                        type: "button",
                        class: "bk-fold-head",
                        "data-act": "rules-open",
                        onClick: _cache[9] || (_cache[9] = ($event) => openRules.value = !openRules.value)
                      }, [
                        vue.createElementVNode("span", null, [
                          vue.createTextVNode(
                            vue.toDisplayString(acc.value.closed ? "Open it again" : "Rules") + " ",
                            1
                            /* TEXT */
                          ),
                          _cache[30] || (_cache[30] = vue.createElementVNode(
                            "span",
                            { class: "pg-muted bk-small" },
                            "its job, name, who may use it, and the daily limit",
                            -1
                            /* HOISTED */
                          ))
                        ]),
                        vue.createElementVNode(
                          "b",
                          _hoisted_46$1,
                          vue.toDisplayString(openRules.value ? "–" : "+"),
                          1
                          /* TEXT */
                        )
                      ])) : vue.createCommentVNode("v-if", true),
                      !acc.value || openRules.value ? (vue.openBlock(), vue.createElementBlock(
                        "div",
                        {
                          key: 1,
                          class: vue.normalizeClass(acc.value ? "bk-fold-body bk-col" : "bk-col")
                        },
                        [
                          vue.createElementVNode("div", _hoisted_47$1, [
                            vue.createVNode(_component_PgInput, {
                              modelValue: form.job,
                              "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => form.job = $event),
                              label: "Job code",
                              placeholder: "newspaper",
                              "data-field": "job-def-job"
                            }, null, 8, ["modelValue"]),
                            vue.createVNode(_component_PgInput, {
                              modelValue: form.label,
                              "onUpdate:modelValue": _cache[11] || (_cache[11] = ($event) => form.label = $event),
                              label: "Account name",
                              placeholder: "The Tribune",
                              "data-field": "job-def-label"
                            }, null, 8, ["modelValue"]),
                            vue.createVNode(_component_PgInput, {
                              modelValue: form.view,
                              "onUpdate:modelValue": _cache[12] || (_cache[12] = ($event) => form.view = $event),
                              label: "Sees it and pays in, from rank",
                              type: "number",
                              min: "0",
                              max: "99",
                              "data-field": "job-def-view"
                            }, null, 8, ["modelValue"]),
                            vue.createVNode(_component_PgInput, {
                              modelValue: form.withdraw,
                              "onUpdate:modelValue": _cache[13] || (_cache[13] = ($event) => form.withdraw = $event),
                              label: "Takes money out, from rank",
                              type: "number",
                              min: "0",
                              max: "99",
                              "data-field": "job-def-withdraw"
                            }, null, 8, ["modelValue"]),
                            vue.createVNode(_component_PgInput, {
                              modelValue: form.dailyLimit,
                              "onUpdate:modelValue": _cache[14] || (_cache[14] = ($event) => form.dailyLimit = $event),
                              label: "Daily limit, each member",
                              type: "number",
                              min: "0",
                              "data-field": "job-def-limit"
                            }, null, 8, ["modelValue"])
                          ]),
                          !acc.value ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_48$1, "The job code is the job's name in your server's files. A daily limit of 0 means no limit.")) : moving.value ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_49$1, [
                            _cache[31] || (_cache[31] = vue.createTextVNode("Saving gives this account to the job ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_50$1,
                              vue.toDisplayString(moving.value),
                              1
                              /* TEXT */
                            ),
                            _cache[32] || (_cache[32] = vue.createTextVNode(": its money and every entry go with it, and members of ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_51$1,
                              vue.toDisplayString(acc.value.job),
                              1
                              /* TEXT */
                            ),
                            _cache[33] || (_cache[33] = vue.createTextVNode(" no longer see it."))
                          ])) : vue.createCommentVNode("v-if", true),
                          Number(form.dailyLimit) > 0 ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 2 },
                            [
                              vue.createVNode(_component_PgSwitcher, {
                                modelValue: form.senior,
                                "onUpdate:modelValue": _cache[15] || (_cache[15] = ($event) => form.senior = $event),
                                options: seniorOptions,
                                "data-field": "job-def-senior"
                              }, null, 8, ["modelValue"]),
                              form.senior === "some" ? (vue.openBlock(), vue.createBlock(_component_PgInput, {
                                key: 0,
                                modelValue: form.noLimit,
                                "onUpdate:modelValue": _cache[16] || (_cache[16] = ($event) => form.noLimit = $event),
                                label: "No limit from rank",
                                type: "number",
                                min: "0",
                                max: "99",
                                "data-field": "job-def-nolimit"
                              }, null, 8, ["modelValue"])) : vue.createCommentVNode("v-if", true)
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode("div", _hoisted_52$1, [
                            vue.createVNode(_component_PgButton, {
                              variant: acc.value ? void 0 : "primary",
                              "data-act": "job-save",
                              onClick: save
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(acc.value && !acc.value.closed ? "Save the rules" : "Open the account"),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 1
                              /* STABLE */
                            }, 8, ["variant"]),
                            acc.value && acc.value.menu ? (vue.openBlock(), vue.createBlock(_component_PgButton, {
                              key: 0,
                              variant: "quiet",
                              "data-act": "job-remove",
                              onClick: _cache[17] || (_cache[17] = ($event) => vue.unref(post)("jobRemove", { job: acc.value.job }))
                            }, {
                              default: vue.withCtx(() => _cache[34] || (_cache[34] = [
                                vue.createTextVNode("Close the account")
                              ])),
                              _: 1
                              /* STABLE */
                            })) : vue.createCommentVNode("v-if", true)
                          ]),
                          acc.value && acc.value.closed ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_53$1, "This account was closed with money still in it. Send the money back to the treasury, or open the account again.")) : acc.value && !acc.value.menu ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_54$1, "This account is set in the settings file. Saving here keeps your changes in the bank instead.")) : acc.value ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_55$1, "Closing an account keeps its money. It stays in this list until the money is sent back to the treasury.")) : vue.createCommentVNode("v-if", true)
                        ],
                        2
                        /* CLASS */
                      )) : vue.createCommentVNode("v-if", true)
                    ],
                    2
                    /* CLASS */
                  )) : vue.createCommentVNode("v-if", true),
                  acc.value ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 3 },
                    [
                      vue.createElementVNode(
                        "h2",
                        _hoisted_56$1,
                        "Latest entries · " + vue.toDisplayString(acc.value.label),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_57$1, [
                        vue.createElementVNode("table", _hoisted_58$1, [
                          _cache[37] || (_cache[37] = vue.createElementVNode(
                            "thead",
                            null,
                            [
                              vue.createElementVNode("tr", null, [
                                vue.createElementVNode("th", null, "Date"),
                                vue.createElementVNode("th", null, "Entry"),
                                vue.createElementVNode("th", null, "By"),
                                vue.createElementVNode("th", { class: "bk-r" }, "Amount"),
                                vue.createElementVNode("th", { class: "bk-r" }, "Balance")
                              ])
                            ],
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode("tbody", null, [
                            (vue.openBlock(true), vue.createElementBlock(
                              vue.Fragment,
                              null,
                              vue.renderList(acc.value.lines, (r, i) => {
                                return vue.openBlock(), vue.createElementBlock("tr", { key: i }, [
                                  vue.createElementVNode(
                                    "td",
                                    _hoisted_59$1,
                                    vue.toDisplayString(vue.unref(when)(r.at)),
                                    1
                                    /* TEXT */
                                  ),
                                  vue.createElementVNode("td", null, [
                                    vue.createTextVNode(
                                      vue.toDisplayString(vue.unref(kindLabel)(r.kind)),
                                      1
                                      /* TEXT */
                                    ),
                                    r.note && r.note !== r.kind ? (vue.openBlock(), vue.createElementBlock(
                                      vue.Fragment,
                                      { key: 0 },
                                      [
                                        _cache[35] || (_cache[35] = vue.createElementVNode(
                                          "br",
                                          null,
                                          null,
                                          -1
                                          /* HOISTED */
                                        )),
                                        vue.createElementVNode(
                                          "span",
                                          _hoisted_60$1,
                                          vue.toDisplayString(r.note),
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
                                    null,
                                    vue.toDisplayString(r.who || ""),
                                    1
                                    /* TEXT */
                                  ),
                                  vue.createElementVNode(
                                    "td",
                                    {
                                      class: vue.normalizeClass(["bk-r pg-num", Number(r.amount) < 0 ? "pg-loss" : "pg-gain"])
                                    },
                                    vue.toDisplayString(vue.unref(money)(r.amount)),
                                    3
                                    /* TEXT, CLASS */
                                  ),
                                  vue.createElementVNode(
                                    "td",
                                    _hoisted_61$1,
                                    vue.toDisplayString(r.balance_after == null ? "" : vue.unref(money)(r.balance_after)),
                                    1
                                    /* TEXT */
                                  )
                                ]);
                              }),
                              128
                              /* KEYED_FRAGMENT */
                            )),
                            !acc.value.lines.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_62$1, _cache[36] || (_cache[36] = [
                              vue.createElementVNode(
                                "td",
                                {
                                  colspan: "5",
                                  class: "pg-empty"
                                },
                                "Nothing yet.",
                                -1
                                /* HOISTED */
                              )
                            ]))) : vue.createCommentVNode("v-if", true)
                          ])
                        ])
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : vue.createCommentVNode("v-if", true)
                ])
              ],
              2112
              /* STABLE_FRAGMENT, DEV_ROOT_FRAGMENT */
            ))
          ])
        ]);
      };
    }
  };
  const _hoisted_1$6 = ["data-fold"];
  const _hoisted_2$5 = {
    key: 0,
    class: "pg-muted bk-small"
  };
  const _hoisted_3$5 = { class: "bk-fold-val" };
  const _hoisted_4$5 = {
    key: 0,
    class: "bk-fold-body"
  };
  const _hoisted_5$5 = { class: "bk-chips" };
  const _hoisted_6$4 = ["data-v", "onClick"];
  const _hoisted_7$4 = {
    key: 0,
    class: "pg-muted bk-small"
  };
  const _sfc_main$6 = {
    __name: "Fold",
    props: {
      modelValue: { type: [String, Number], default: "" },
      title: { type: String, required: true },
      hint: { type: String, default: "" },
      options: { type: Array, default: () => [] },
      // values, or { value, label }
      required: { type: Boolean, default: false },
      open: { type: Boolean, default: false },
      shown: { type: String, default: null },
      // text to show in place of the value
      name: { type: String, default: "" }
    },
    emits: ["update:modelValue", "update:open"],
    setup(__props, { emit: __emit }) {
      const props = __props;
      const emit = __emit;
      const list = vue.computed(() => props.options.map((o) => o !== null && typeof o === "object" ? o : { value: o, label: String(o) }));
      const empty = vue.computed(() => props.modelValue === "" || props.modelValue == null);
      const text = vue.computed(() => props.shown != null ? props.shown : empty.value ? "" : String(props.modelValue));
      function pick(v) {
        const off = !props.required && String(props.modelValue) === String(v) && v !== "";
        emit("update:modelValue", off ? "" : v);
        if (!off) emit("update:open", false);
      }
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("div", {
          class: vue.normalizeClass(["bk-fold", { "is-open": __props.open, "is-need": __props.required && !text.value, "is-unset": !__props.required && !text.value }]),
          "data-fold": __props.name
        }, [
          vue.createElementVNode("button", {
            type: "button",
            class: "bk-fold-head",
            onClick: _cache[0] || (_cache[0] = ($event) => emit("update:open", !__props.open))
          }, [
            vue.createElementVNode("span", null, [
              vue.createTextVNode(
                vue.toDisplayString(__props.title) + " ",
                1
                /* TEXT */
              ),
              __props.hint ? (vue.openBlock(), vue.createElementBlock(
                "span",
                _hoisted_2$5,
                vue.toDisplayString(__props.hint),
                1
                /* TEXT */
              )) : vue.createCommentVNode("v-if", true)
            ]),
            vue.createElementVNode(
              "b",
              _hoisted_3$5,
              vue.toDisplayString(text.value || (__props.required ? "pick one" : "not used")),
              1
              /* TEXT */
            )
          ]),
          __props.open ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_4$5, [
            vue.renderSlot(_ctx.$slots, "default", {}, () => [
              vue.createElementVNode("div", _hoisted_5$5, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(list.value, (o) => {
                    return vue.openBlock(), vue.createElementBlock("button", {
                      key: String(o.value),
                      type: "button",
                      class: vue.normalizeClass(["bk-chip", { "is-on": String(__props.modelValue) === String(o.value) && (!empty.value || o.value === "") }]),
                      "data-v": o.value,
                      onClick: ($event) => pick(o.value)
                    }, vue.toDisplayString(o.label), 11, _hoisted_6$4);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !list.value.length ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_7$4, "nothing to pick")) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ])) : vue.createCommentVNode("v-if", true)
        ], 10, _hoisted_1$6);
      };
    }
  };
  const _hoisted_1$5 = { class: "bk-page" };
  const _hoisted_2$4 = { class: "bk-cols" };
  const _hoisted_3$4 = { class: "bk-col" };
  const _hoisted_4$4 = { class: "pg-text" };
  const _hoisted_5$4 = { class: "pg-stack" };
  const _hoisted_6$3 = {
    key: 0,
    class: "bk-note pg-box"
  };
  const _hoisted_7$3 = { class: "bk-note-head" };
  const _hoisted_8$3 = { class: "bk-line" };
  const _hoisted_9$3 = { class: "pg-num" };
  const _hoisted_10$3 = ["data-type"];
  const _hoisted_11$3 = { class: "bk-note-head" };
  const _hoisted_12$2 = { class: "bk-line" };
  const _hoisted_13$2 = { class: "bk-line" };
  const _hoisted_14$2 = { class: "bk-note-actions" };
  const _hoisted_15$2 = {
    key: 1,
    class: "pg-text"
  };
  const _hoisted_16$2 = { class: "pg-line bk-gap" };
  const _hoisted_17$2 = { class: "bk-col" };
  const _hoisted_18$2 = {
    key: 1,
    class: "pg-stack",
    "data-editor": ""
  };
  const _hoisted_19$2 = { class: "pg-label" };
  const _hoisted_20$2 = { class: "bk-step" };
  const _hoisted_21$2 = { class: "pg-text" };
  const _hoisted_22$2 = { class: "pg-list bk-tall pg-scroll" };
  const _hoisted_23$2 = { class: "pg-row-title bk-plain-title" };
  const _hoisted_24$2 = { class: "pg-row-sub" };
  const _hoisted_25$2 = { class: "pg-num pg-muted" };
  const _hoisted_26$2 = {
    key: 0,
    class: "pg-text"
  };
  const _hoisted_27$2 = {
    key: 1,
    class: "pg-text"
  };
  const _hoisted_28$2 = { class: "pg-line" };
  const _hoisted_29$2 = { class: "bk-step" };
  const _hoisted_30$2 = { class: "pg-stack" };
  const _hoisted_31$2 = {
    class: "bk-chips",
    "data-rules": ""
  };
  const _hoisted_32$2 = ["onClick"];
  const _hoisted_33$2 = {
    key: 0,
    class: "pg-muted bk-small"
  };
  const _hoisted_34$2 = {
    class: "bk-chips",
    "data-rule-columns": ""
  };
  const _hoisted_35$2 = ["onClick"];
  const _hoisted_36$2 = {
    class: "bk-chips",
    "data-rule-ops": ""
  };
  const _hoisted_37$2 = ["onClick"];
  const _hoisted_38$1 = { class: "pg-field" };
  const _hoisted_39$1 = { class: "bk-chips" };
  const _hoisted_40 = ["onClick"];
  const _hoisted_41 = { class: "pg-line" };
  const _hoisted_42 = { class: "bk-step" };
  const _hoisted_43 = { class: "pg-line" };
  const _hoisted_44 = {
    key: 0,
    class: "bk-chips"
  };
  const _hoisted_45 = ["onClick"];
  const _hoisted_46 = {
    key: 0,
    class: "pg-muted bk-small"
  };
  const _hoisted_47 = { class: "pg-field" };
  const _hoisted_48 = { class: "bk-chips" };
  const _hoisted_49 = ["onClick"];
  const _hoisted_50 = { class: "pg-line" };
  const _hoisted_51 = { class: "pg-text" };
  const _hoisted_52 = { class: "bk-chips bk-crumbs" };
  const _hoisted_53 = ["onClick"];
  const _hoisted_54 = {
    class: "pg-list bk-tall pg-scroll",
    "data-entries": ""
  };
  const _hoisted_55 = { class: "pg-row-title bk-plain-title" };
  const _hoisted_56 = { class: "pg-muted bk-small" };
  const _hoisted_57 = { class: "pg-label" };
  const _hoisted_58 = { class: "pg-line" };
  const _hoisted_59 = ["value"];
  const _hoisted_60 = { class: "bk-step" };
  const _hoisted_61 = { class: "pg-field" };
  const _hoisted_62 = { class: "pg-field" };
  const _hoisted_63 = { class: "pg-field" };
  const _hoisted_64 = { class: "bk-step" };
  const _hoisted_65 = { class: "pg-text" };
  const _hoisted_66 = {
    key: 0,
    class: "pg-field"
  };
  const _hoisted_67 = { class: "bk-two" };
  const _hoisted_68 = {
    key: 2,
    class: "pg-text",
    "data-preset-note": ""
  };
  const _hoisted_69 = { class: "bk-two" };
  const _hoisted_70 = {
    key: 0,
    class: "pg-text pg-loss",
    "data-col-error": ""
  };
  const _hoisted_71 = { class: "pg-line" };
  const _hoisted_72 = {
    key: 1,
    class: "pg-table-wrap"
  };
  const _hoisted_73 = {
    class: "pg-table bk-table",
    "data-preview": ""
  };
  const _hoisted_74 = { class: "bk-r pg-num" };
  const _hoisted_75 = { key: 0 };
  const _hoisted_76 = {
    key: 1,
    class: "pg-line"
  };
  const OWN_NAME = "the entry's own name";
  const _sfc_main$5 = {
    __name: "Collateral",
    setup(__props) {
      const VALUE = [
        { value: "fixed", label: "A set amount" },
        { value: "column", label: "A price column in the table" },
        { value: "config", label: "A price list in the script's config" },
        { value: "table", label: "A price in another table" }
      ];
      const SEIZE = [{ value: "owner", label: "Change the owner to the bank" }, { value: "flag", label: "Set a marker column" }, { value: "record", label: "Only record it" }];
      const SEIZE_NOTE = {
        owner: "The owner column is set to the bank. Returning it puts the borrower back. Works with almost every script.",
        flag: 'For a script with its own "repossessed" column: the bank sets it, and the owner never changes.',
        record: "The bank changes nothing in the other script. Staff see it listed as taken and deal with it by hand."
      };
      const RULE_OPS = [
        { v: "eq", l: "is", k: "text" },
        { v: "ne", l: "is not", k: "text" },
        { v: "gte", l: "is at least", k: "number" },
        { v: "gt", l: "is more than", k: "number" },
        { v: "lte", l: "is at most", k: "number" },
        { v: "lt", l: "is less than", k: "number" },
        { v: "empty", l: "is empty", k: "none" },
        { v: "filled", l: "is not empty", k: "none" },
        { v: "past", l: "is a date that has passed", k: "none" },
        { v: "future", l: "is a date still to come", k: "none" }
      ];
      const ruleOp = (v) => RULE_OPS.find((o) => o.v === v) || RULE_OPS[0];
      const ruleText = (r) => {
        const o = ruleOp(r.op);
        return `${r.column} ${o.l}${o.k === "none" ? "" : " " + r.value}`;
      };
      const seizeLabel = (m) => (SEIZE.find((s) => s.value === m) || {}).label || "";
      const blank = () => ({
        id: null,
        label: "",
        table_name: "",
        id_column: "",
        owner_column: "",
        name_column: "",
        type_column: "",
        filter_column: "",
        filter_value: "",
        rules: [],
        price_table: "",
        price_key_column: "",
        price_column: "",
        value_mode: "fixed",
        value_fixed: "",
        value_column: "",
        config_resource: "",
        config_files: "",
        config_path: [],
        config_key_field: "",
        config_price_field: "",
        percent: 60,
        percent_max: "",
        percent_min: "",
        seize_mode: "owner",
        seize_owner_value: "",
        flag_column: "",
        flag_taken: "1",
        flag_restored: "0",
        notify_resource: "",
        notify_export: ""
      });
      const list = vue.reactive({ types: [], cash: null, onDefault: "" });
      function valueText(t) {
        if (t.value_mode === "fixed") return `each worth ${money(t.value_fixed)}`;
        if (t.value_mode === "column") return `worth its ${t.value_column} column`;
        if (t.value_mode === "table") return `priced from the ${t.price_table} table`;
        return `priced from ${t.config_resource} (${(t.config_path || []).map((s) => s.k).join(".")})${t.price_table ? ` and the ${t.price_table} table` : ""}`;
      }
      function typeLine(t) {
        return `Table ${t.table_name}${t.filter_column ? ` where ${t.filter_column} is ${t.filter_value}` : ""}${(t.rules || []).length ? ` · left out when ${t.rules.map(ruleText).join(", or ")}` : ""} · ${valueText(t)} · bank lends ${t.percent}%${t.percent_max || t.percent_min ? ` (${t.percent_min || t.percent}% to ${t.percent_max || t.percent}% by credit score)` : ""}`;
      }
      const col = vue.ref(null);
      const columns = vue.ref([]);
      const tables = vue.ref([]);
      const everything = vue.ref(false);
      let asked = false;
      const search = vue.ref("");
      const folds = vue.reactive({});
      const rule = vue.reactive({ column: "", op: "eq", value: "", values: [] });
      const filterValues = vue.ref([]);
      const cfg = vue.reactive({ near: null, files: [], note: "", entries: null, probe: null });
      const problem = vue.ref("");
      const preview = vue.ref(null);
      const presetNote = vue.ref("");
      const shownTables = vue.computed(() => {
        const q = search.value.trim().toLowerCase();
        return tables.value.filter((t) => !q || t.table.toLowerCase().includes(q));
      });
      const priceColumns = vue.computed(() => {
        const t = col.value && col.value.price_table ? tables.value.find((x) => x.table === col.value.price_table) : null;
        return t ? t.columns || [] : [];
      });
      const priceFields = vue.computed(() => {
        const p = cfg.probe;
        if (!p) return [];
        const pf = (p.priceFields || []).map((f) => ({ value: f.field, label: f.field }));
        return (p.plainNumbers > 0 ? [{ value: "", label: "the value itself" }] : []).concat(pf);
      });
      const keyFields = vue.computed(() => [{ value: "", label: OWN_NAME }].concat(((cfg.probe || {}).keyFields || []).map((f) => ({ value: f.field, label: f.field }))));
      const REQUIRED = ["owner_column", "id_column"];
      function foldsReset() {
        for (const k of Object.keys(folds)) delete folds[k];
        const c = col.value;
        if (!c) return;
        for (const n of REQUIRED) if (!c[n]) folds[n] = true;
        if (c.value_mode === "column" && !c.value_column) folds.value_column = true;
        if (c.seize_mode === "flag" && !c.flag_column) folds.flag_column = true;
      }
      function close() {
        col.value = null;
      }
      function edit(t) {
        const c = Object.assign(blank(), t ? JSON.parse(JSON.stringify(t)) : {});
        c.config_path = (c.config_path || []).slice();
        c.rules = (c.rules || []).map((r) => Object.assign({}, r));
        c.value_fixed = c.value_fixed || "";
        c.percent_max = c.percent_max || "";
        c.percent_min = c.percent_min || "";
        col.value = c;
        columns.value = [];
        tables.value = [];
        everything.value = false;
        asked = false;
        search.value = "";
        rule.column = "";
        rule.op = "eq";
        rule.value = "";
        rule.values = [];
        filterValues.value = [];
        cfg.near = null;
        cfg.files = [];
        cfg.note = "";
        cfg.entries = null;
        cfg.probe = null;
        problem.value = "";
        preview.value = null;
        presetNote.value = "";
        post("colSuggest", { everything: false });
        foldsReset();
      }
      function pickTable(t) {
        const c = col.value, fresh = c.table_name !== t.table;
        c.table_name = t.table;
        columns.value = t.columns || [];
        if (fresh) {
          c.owner_column = t.owner || "";
          c.id_column = t.id || "";
          c.name_column = t.name || "";
          c.type_column = t.type || "";
          c.filter_column = "";
          c.filter_value = "";
          c.flag_column = "";
          c.rules = [];
          rule.column = "";
          rule.value = "";
          rule.values = [];
          filterValues.value = [];
          c.value_column = t.price || "";
          if (t.price && c.value_mode === "fixed" && !c.value_fixed) c.value_mode = "column";
          const was = c.label;
          if (!c.label && t.sure) c.label = t.label;
          presetNote.value = "";
          if (t.preset) {
            const p = Object.assign({}, t.preset);
            presetNote.value = p.note || "";
            delete p.note;
            const label = p.label;
            delete p.label;
            Object.assign(c, p, { rules: (p.rules || []).map((r) => Object.assign({}, r)) });
            if (!was || was === t.label) c.label = label || c.label;
          }
          foldsReset();
        }
      }
      function setFilterColumn(v) {
        const c = col.value;
        c.filter_column = v;
        c.filter_value = "";
        filterValues.value = [];
        if (v) {
          post("colDistinct", { table: c.table_name, column: v });
          folds.filter_value = true;
        }
      }
      function setRuleColumn(v) {
        rule.column = v;
        rule.value = "";
        rule.values = [];
        if (v) post("colDistinct", { table: col.value.table_name, column: v });
      }
      function addRule() {
        const c = col.value, o = ruleOp(rule.op), v = String(rule.value).trim();
        if (!rule.column) return;
        if (o.k === "number" && (v === "" || !isFinite(Number(v)))) return toast("That comparison needs a number.");
        if (o.k === "text" && v === "") return toast("Type the value first.");
        if (c.rules.length >= 8) return toast("Eight rules is the most a type can have.");
        c.rules.push({ column: rule.column, op: o.v, value: o.k === "none" ? "" : v });
        rule.column = "";
        rule.value = "";
        rule.values = [];
      }
      function onSearch() {
        if (search.value.trim() && !everything.value && !asked) {
          asked = true;
          post("colSuggest", { everything: true });
        }
      }
      function findPriceTable() {
        const c = col.value, name = String(c.price_table_typed ?? c.price_table).trim();
        if (name !== c.price_table) {
          c.price_table = name;
          c.price_key_column = "";
          c.price_column = "";
        }
        if (name && !tables.value.find((t) => t.table === name)) {
          if (everything.value) toast("No table has that name.");
          else post("colSuggest", { everything: true });
        }
        if (name) {
          folds.price_key_column = !c.price_key_column;
          folds.price_column = !c.price_column;
        }
      }
      const browse = (path) => post("colBrowse", { resource: col.value.config_resource.trim(), files: col.value.config_files.trim(), path });
      function toggleFile(f) {
        const cur = col.value.config_files.split(",").map((s) => s.trim()).filter(Boolean), i = cur.indexOf(f);
        if (i >= 0) cur.splice(i, 1);
        else cur.push(f);
        col.value.config_files = cur.join(", ");
      }
      const fileOn = (f) => col.value.config_files.split(",").map((s) => s.trim()).includes(f);
      function draft() {
        const d = JSON.parse(JSON.stringify(col.value));
        const typed = d.price_table_typed;
        delete d.price_table_typed;
        d.label = String(d.label).trim();
        d.value_fixed = Number(d.value_fixed) || 0;
        d.percent = Number(d.percent) || 0;
        d.percent_max = Number(d.percent_max) || 0;
        d.percent_min = Number(d.percent_min) || 0;
        d.notify_resource = String(d.notify_resource).trim();
        d.notify_export = String(d.notify_export).trim();
        d.price_table = String(typed ?? d.price_table).trim();
        if (!d.price_table) {
          d.price_key_column = "";
          d.price_column = "";
        }
        d.config_resource = String(d.config_resource).trim();
        d.config_files = String(d.config_files).trim();
        d.seize_owner_value = String(d.seize_owner_value).trim();
        d.flag_taken = String(d.flag_taken).trim();
        d.flag_restored = String(d.flag_restored).trim();
        return d;
      }
      function send(name) {
        problem.value = "";
        post(name, draft());
      }
      ui.onMessage({
        colTypes(m) {
          list.types = m.types || [];
          list.cash = m.cash || null;
          list.onDefault = m.onDefault;
          if (m.note) toast(m.note);
          if (m.saved) {
            close();
            toast("Saved.", true);
          }
        },
        colSuggest(m) {
          const c = col.value;
          if (!c) return;
          everything.value = !!m.everything;
          asked = false;
          const all = m.tables || [];
          tables.value = all.filter((t) => t.sure).concat(all.filter((t) => !t.sure).sort((a, b) => a.table.localeCompare(b.table)));
          const mine = tables.value.find((t) => t.table === c.table_name);
          if (mine) columns.value = mine.columns || [];
          else if (c.table_name && !m.everything) {
            post("colSuggest", { everything: true });
            return;
          }
          if (c.price_table && !m.everything && !tables.value.find((t) => t.table === c.price_table)) {
            post("colSuggest", { everything: true });
            return;
          }
          if (c.filter_column) post("colDistinct", { table: c.table_name, column: c.filter_column });
        },
        colDistinct(m) {
          const c = col.value;
          if (!c) return;
          if (m.column === rule.column) rule.values = m.values || [];
          if (m.column === c.filter_column) filterValues.value = (m.values || []).map((v) => ({ value: v.value, label: `${v.value} (${v.count})` }));
        },
        colFiles(m) {
          if (!col.value) return;
          cfg.near = m.known ? null : m.near || [];
          cfg.files = m.files || [];
          if (m.known && !cfg.files.length) cfg.note = "Its manifest names no single files; type the config file name.";
        },
        colBrowse(m) {
          const c = col.value;
          if (!c) return;
          cfg.note = m.error ? m.error : "";
          if (!m.entries) {
            cfg.entries = null;
            cfg.probe = null;
            return;
          }
          c.config_path = m.path || [];
          cfg.entries = m.entries;
          cfg.probe = m.probe || null;
          const p = m.probe;
          if (p) {
            const pf = (p.priceFields || []).map((f) => f.field), kf = (p.keyFields || []).map((f) => f.field);
            const pv = (p.plainNumbers > 0 ? [""] : []).concat(pf);
            if (!pv.includes(c.config_price_field)) c.config_price_field = pf.find((f) => /price|cost|cash/i.test(f)) ?? pv[0] ?? "";
            if (c.config_key_field && !kf.includes(c.config_key_field)) c.config_key_field = "";
          }
        },
        colPreview(m) {
          if (!col.value) return;
          if (m.error) {
            problem.value = m.error;
            preview.value = null;
            return;
          }
          preview.value = m.rows || [];
          problem.value = preview.value.length && !m.priced ? 'None of these rows got a price. Check "what it is" and the price list.' : "";
        },
        colSaved(m) {
          if (m.error) problem.value = m.error;
        }
      });
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgRow = vue.resolveComponent("PgRow");
        const _component_PgSwitcher = vue.resolveComponent("PgSwitcher");
        const _component_PgInput = vue.resolveComponent("PgInput");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$5, [
          vue.createElementVNode("div", _hoisted_2$4, [
            vue.createElementVNode("div", _hoisted_3$4, [
              _cache[57] || (_cache[57] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "What the bank lends against",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode(
                "p",
                _hoisted_4$4,
                vue.toDisplayString(list.onDefault === "auto" ? "When a loan defaults the bank takes what was put up by itself." : "When a loan defaults, what was put up waits for staff to press Seize at the Loans Desk."),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_5$4, [
                list.cash && list.cash.enabled ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_6$3, [
                  vue.createElementVNode("div", _hoisted_7$3, [
                    _cache[50] || (_cache[50] = vue.createElementVNode(
                      "b",
                      null,
                      "Cash",
                      -1
                      /* HOISTED */
                    )),
                    vue.createVNode(_component_PgPill, { variant: "accent" }, {
                      default: vue.withCtx(() => _cache[49] || (_cache[49] = [
                        vue.createTextVNode("built in")
                      ])),
                      _: 1
                      /* STABLE */
                    })
                  ]),
                  vue.createElementVNode("div", _hoisted_8$3, [
                    _cache[51] || (_cache[51] = vue.createTextVNode("Held from the borrower's account until the loan is paid · bank lends ")),
                    vue.createElementVNode(
                      "span",
                      _hoisted_9$3,
                      vue.toDisplayString(list.cash.percent) + "%",
                      1
                      /* TEXT */
                    ),
                    _cache[52] || (_cache[52] = vue.createTextVNode(" of it"))
                  ]),
                  _cache[53] || (_cache[53] = vue.createElementVNode(
                    "div",
                    { class: "bk-line" },
                    "Changed in the config (Collateral, cash).",
                    -1
                    /* HOISTED */
                  ))
                ])) : vue.createCommentVNode("v-if", true),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(list.types, (t) => {
                    return vue.openBlock(), vue.createElementBlock("div", {
                      key: t.id,
                      class: "bk-note pg-box",
                      "data-type": t.id
                    }, [
                      vue.createElementVNode("div", _hoisted_11$3, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(t.label),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(_component_PgPill, {
                          variant: t.enabled ? "success" : ""
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(t.enabled ? "on" : "off"),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"])
                      ]),
                      vue.createElementVNode(
                        "div",
                        _hoisted_12$2,
                        vue.toDisplayString(typeLine(t)),
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_13$2, [
                        vue.createTextVNode(
                          vue.toDisplayString(seizeLabel(t.seize_mode)),
                          1
                          /* TEXT */
                        ),
                        t.notify_resource ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · tells " + vue.toDisplayString(t.notify_resource),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode("div", _hoisted_14$2, [
                        vue.createVNode(_component_PgButton, {
                          "data-act": "col-edit",
                          onClick: ($event) => edit(t)
                        }, {
                          default: vue.withCtx(() => _cache[54] || (_cache[54] = [
                            vue.createTextVNode("Change")
                          ])),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]),
                        vue.createVNode(_component_PgButton, {
                          "data-act": "col-toggle",
                          onClick: ($event) => vue.unref(post)("colToggle", { id: Number(t.id), on: !t.enabled })
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(t.enabled ? "Turn off" : "Turn on"),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"]),
                        vue.createVNode(_sfc_main$f, {
                          "data-act": "col-delete",
                          onConfirm: ($event) => vue.unref(post)("colDelete", { id: Number(t.id) })
                        }, {
                          default: vue.withCtx(() => _cache[55] || (_cache[55] = [
                            vue.createTextVNode("Remove")
                          ])),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onConfirm"])
                      ])
                    ], 8, _hoisted_10$3);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !list.types.length ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_15$2, "No types yet. Only cash can be put up until you add one.")) : vue.createCommentVNode("v-if", true)
              ]),
              vue.createElementVNode("div", _hoisted_16$2, [
                vue.createVNode(_component_PgButton, {
                  variant: "primary",
                  "data-act": "col-add",
                  onClick: _cache[0] || (_cache[0] = ($event) => edit(null))
                }, {
                  default: vue.withCtx(() => _cache[56] || (_cache[56] = [
                    vue.createTextVNode("Add a type")
                  ])),
                  _: 1
                  /* STABLE */
                })
              ])
            ]),
            vue.createElementVNode("div", _hoisted_17$2, [
              !col.value ? (vue.openBlock(), vue.createElementBlock(
                vue.Fragment,
                { key: 0 },
                [
                  _cache[58] || (_cache[58] = vue.createElementVNode(
                    "h2",
                    { class: "pg-label" },
                    "Setting one up",
                    -1
                    /* HOISTED */
                  )),
                  _cache[59] || (_cache[59] = vue.createElementVNode(
                    "p",
                    { class: "pg-text" },
                    [
                      vue.createTextVNode("A collateral type tells the bank where another script keeps something a character owns (a horse, a wagon, a house), what one is worth, and how to take it if the loan is not paid. Press "),
                      vue.createElementVNode("b", null, "Add a type"),
                      vue.createTextVNode(": the bank looks through your database and offers the tables that look right.")
                    ],
                    -1
                    /* HOISTED */
                  ))
                ],
                64
                /* STABLE_FRAGMENT */
              )) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_18$2, [
                vue.createElementVNode(
                  "h2",
                  _hoisted_19$2,
                  vue.toDisplayString(col.value.id ? `Change: ${col.value.label}` : "New collateral type"),
                  1
                  /* TEXT */
                ),
                vue.createElementVNode("div", _hoisted_20$2, [
                  _cache[63] || (_cache[63] = vue.createElementVNode(
                    "h3",
                    null,
                    "1. Where they are kept",
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode("p", _hoisted_21$2, [
                    col.value.table_name ? (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 0 },
                      [
                        _cache[60] || (_cache[60] = vue.createTextVNode("Table: ")),
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(col.value.table_name),
                          1
                          /* TEXT */
                        )
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    )) : (vue.openBlock(), vue.createElementBlock(
                      vue.Fragment,
                      { key: 1 },
                      [
                        vue.createTextVNode("Pick the table that holds them.")
                      ],
                      64
                      /* STABLE_FRAGMENT */
                    ))
                  ]),
                  vue.withDirectives(vue.createElementVNode(
                    "input",
                    {
                      "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => search.value = $event),
                      class: "pg-input",
                      type: "text",
                      placeholder: "Search every table by name",
                      autocomplete: "off",
                      spellcheck: "false",
                      "data-field": "col-search",
                      onInput: onSearch
                    },
                    null,
                    544
                    /* NEED_HYDRATION, NEED_PATCH */
                  ), [
                    [vue.vModelText, search.value]
                  ]),
                  vue.createElementVNode("div", _hoisted_22$2, [
                    (vue.openBlock(true), vue.createElementBlock(
                      vue.Fragment,
                      null,
                      vue.renderList(shownTables.value, (t) => {
                        return vue.openBlock(), vue.createBlock(_component_PgRow, {
                          key: t.table,
                          clickable: "",
                          selected: t.table === col.value.table_name,
                          "data-table": t.table,
                          onClick: ($event) => pickTable(t)
                        }, {
                          actions: vue.withCtx(() => [
                            vue.createElementVNode(
                              "span",
                              _hoisted_25$2,
                              vue.toDisplayString(t.rows) + " row" + vue.toDisplayString(t.rows === 1 ? "" : "s"),
                              1
                              /* TEXT */
                            )
                          ]),
                          default: vue.withCtx(() => [
                            vue.createElementVNode(
                              "div",
                              _hoisted_23$2,
                              vue.toDisplayString(t.table),
                              1
                              /* TEXT */
                            ),
                            vue.createElementVNode("div", _hoisted_24$2, [
                              t.sure ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 0 },
                                [
                                  vue.createTextVNode(
                                    "Looks like: " + vue.toDisplayString(t.label) + " · ",
                                    1
                                    /* TEXT */
                                  )
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : vue.createCommentVNode("v-if", true),
                              vue.createTextVNode(
                                vue.toDisplayString(t.owner ? `owner column ${t.owner}` : "no owner column found"),
                                1
                                /* TEXT */
                              )
                            ])
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["selected", "data-table", "onClick"]);
                      }),
                      128
                      /* KEYED_FRAGMENT */
                    )),
                    !tables.value.length ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_26$2, "Looking through the database…")) : !shownTables.value.length ? (vue.openBlock(), vue.createElementBlock(
                      "p",
                      _hoisted_27$2,
                      vue.toDisplayString(everything.value ? `No table has "${search.value.trim()}" in its name.` : "Looking through every table…"),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true)
                  ]),
                  vue.createElementVNode("div", _hoisted_28$2, [
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      "data-act": "col-rescan",
                      onClick: _cache[2] || (_cache[2] = ($event) => vue.unref(post)("colSuggest", { everything: false }))
                    }, {
                      default: vue.withCtx(() => _cache[61] || (_cache[61] = [
                        vue.createTextVNode("Look again")
                      ])),
                      _: 1
                      /* STABLE */
                    }),
                    vue.createVNode(_component_PgButton, {
                      variant: "quiet",
                      "data-act": "col-all",
                      onClick: _cache[3] || (_cache[3] = ($event) => vue.unref(post)("colSuggest", { everything: true }))
                    }, {
                      default: vue.withCtx(() => _cache[62] || (_cache[62] = [
                        vue.createTextVNode("Show every table")
                      ])),
                      _: 1
                      /* STABLE */
                    })
                  ])
                ]),
                col.value.table_name ? (vue.openBlock(), vue.createElementBlock(
                  vue.Fragment,
                  { key: 0 },
                  [
                    vue.createElementVNode("div", _hoisted_29$2, [
                      _cache[68] || (_cache[68] = vue.createElementVNode(
                        "h3",
                        null,
                        "2. Which column is which",
                        -1
                        /* HOISTED */
                      )),
                      _cache[69] || (_cache[69] = vue.createElementVNode(
                        "p",
                        { class: "pg-text" },
                        "The bank has filled in its best guess. Click a line to change it.",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_sfc_main$6, {
                        modelValue: col.value.owner_column,
                        "onUpdate:modelValue": _cache[4] || (_cache[4] = ($event) => col.value.owner_column = $event),
                        open: folds.owner_column,
                        "onUpdate:open": _cache[5] || (_cache[5] = ($event) => folds.owner_column = $event),
                        name: "owner_column",
                        title: "The owner",
                        hint: "holds the character's id",
                        options: columns.value,
                        required: ""
                      }, null, 8, ["modelValue", "open", "options"]),
                      vue.createVNode(_sfc_main$6, {
                        modelValue: col.value.id_column,
                        "onUpdate:modelValue": _cache[6] || (_cache[6] = ($event) => col.value.id_column = $event),
                        open: folds.id_column,
                        "onUpdate:open": _cache[7] || (_cache[7] = ($event) => folds.id_column = $event),
                        name: "id_column",
                        title: "Identifies each one",
                        hint: "usually id",
                        options: columns.value,
                        required: ""
                      }, null, 8, ["modelValue", "open", "options"]),
                      vue.createVNode(_sfc_main$6, {
                        modelValue: col.value.name_column,
                        "onUpdate:modelValue": _cache[8] || (_cache[8] = ($event) => col.value.name_column = $event),
                        open: folds.name_column,
                        "onUpdate:open": _cache[9] || (_cache[9] = ($event) => folds.name_column = $event),
                        name: "name_column",
                        title: "Its name",
                        hint: "optional, shown to the player",
                        options: columns.value
                      }, null, 8, ["modelValue", "open", "options"]),
                      vue.createVNode(_sfc_main$6, {
                        modelValue: col.value.type_column,
                        "onUpdate:modelValue": _cache[10] || (_cache[10] = ($event) => col.value.type_column = $event),
                        open: folds.type_column,
                        "onUpdate:open": _cache[11] || (_cache[11] = ($event) => folds.type_column = $event),
                        name: "type_column",
                        title: "What it is",
                        hint: "optional: the model or breed, used to look up a price",
                        options: columns.value
                      }, null, 8, ["modelValue", "open", "options"]),
                      vue.createVNode(_sfc_main$6, {
                        "model-value": col.value.filter_column,
                        open: folds.filter_column,
                        "onUpdate:open": _cache[12] || (_cache[12] = ($event) => folds.filter_column = $event),
                        name: "filter_column",
                        title: "Only rows where",
                        hint: "optional: when one table holds several kinds",
                        options: columns.value,
                        "onUpdate:modelValue": setFilterColumn
                      }, null, 8, ["model-value", "open", "options"]),
                      col.value.filter_column ? (vue.openBlock(), vue.createBlock(_sfc_main$6, {
                        key: 0,
                        modelValue: col.value.filter_value,
                        "onUpdate:modelValue": _cache[13] || (_cache[13] = ($event) => col.value.filter_value = $event),
                        open: folds.filter_value,
                        "onUpdate:open": _cache[14] || (_cache[14] = ($event) => folds.filter_value = $event),
                        name: "filter_value",
                        title: "is",
                        options: filterValues.value,
                        required: ""
                      }, null, 8, ["modelValue", "open", "options"])) : vue.createCommentVNode("v-if", true),
                      vue.createVNode(_sfc_main$6, {
                        "model-value": "",
                        open: folds.rules,
                        "onUpdate:open": _cache[16] || (_cache[16] = ($event) => folds.rules = $event),
                        name: "rules",
                        title: "Leave out when",
                        hint: "optional: rules for what the bank will not lend on, such as a dead horse",
                        shown: col.value.rules.length ? `${col.value.rules.length} rule${col.value.rules.length === 1 ? "" : "s"}` : ""
                      }, {
                        default: vue.withCtx(() => [
                          vue.createElementVNode("div", _hoisted_30$2, [
                            vue.createElementVNode("div", _hoisted_31$2, [
                              (vue.openBlock(true), vue.createElementBlock(
                                vue.Fragment,
                                null,
                                vue.renderList(col.value.rules, (r, i) => {
                                  return vue.openBlock(), vue.createElementBlock("button", {
                                    key: i,
                                    type: "button",
                                    class: "bk-chip is-on",
                                    title: "Remove this rule",
                                    onClick: ($event) => col.value.rules.splice(i, 1)
                                  }, vue.toDisplayString(ruleText(r)) + " ✕", 9, _hoisted_32$2);
                                }),
                                128
                                /* KEYED_FRAGMENT */
                              )),
                              !col.value.rules.length ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_33$2, "No rules: everything they own is offered.")) : vue.createCommentVNode("v-if", true)
                            ]),
                            _cache[67] || (_cache[67] = vue.createElementVNode(
                              "span",
                              { class: "pg-label" },
                              "Add a rule: the column",
                              -1
                              /* HOISTED */
                            )),
                            vue.createElementVNode("div", _hoisted_34$2, [
                              (vue.openBlock(true), vue.createElementBlock(
                                vue.Fragment,
                                null,
                                vue.renderList(columns.value, (c) => {
                                  return vue.openBlock(), vue.createElementBlock("button", {
                                    key: c,
                                    type: "button",
                                    class: vue.normalizeClass(["bk-chip", { "is-on": rule.column === c }]),
                                    onClick: ($event) => setRuleColumn(rule.column === c ? "" : c)
                                  }, vue.toDisplayString(c), 11, _hoisted_35$2);
                                }),
                                128
                                /* KEYED_FRAGMENT */
                              ))
                            ]),
                            rule.column ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                _cache[66] || (_cache[66] = vue.createElementVNode(
                                  "span",
                                  { class: "pg-label" },
                                  "Leave it out when it",
                                  -1
                                  /* HOISTED */
                                )),
                                vue.createElementVNode("div", _hoisted_36$2, [
                                  (vue.openBlock(), vue.createElementBlock(
                                    vue.Fragment,
                                    null,
                                    vue.renderList(RULE_OPS, (o) => {
                                      return vue.createElementVNode("button", {
                                        key: o.v,
                                        type: "button",
                                        class: vue.normalizeClass(["bk-chip", { "is-on": rule.op === o.v }]),
                                        onClick: ($event) => rule.op = o.v
                                      }, vue.toDisplayString(o.l), 11, _hoisted_37$2);
                                    }),
                                    64
                                    /* STABLE_FRAGMENT */
                                  ))
                                ]),
                                ruleOp(rule.op).k !== "none" ? (vue.openBlock(), vue.createElementBlock(
                                  vue.Fragment,
                                  { key: 0 },
                                  [
                                    vue.createElementVNode("label", _hoisted_38$1, [
                                      _cache[64] || (_cache[64] = vue.createElementVNode(
                                        "span",
                                        { class: "pg-label" },
                                        "this",
                                        -1
                                        /* HOISTED */
                                      )),
                                      vue.withDirectives(vue.createElementVNode(
                                        "input",
                                        {
                                          "onUpdate:modelValue": _cache[15] || (_cache[15] = ($event) => rule.value = $event),
                                          class: "pg-input",
                                          type: "text",
                                          maxlength: "120",
                                          placeholder: "5",
                                          "data-field": "col-rule-value"
                                        },
                                        null,
                                        512
                                        /* NEED_PATCH */
                                      ), [
                                        [vue.vModelText, rule.value]
                                      ])
                                    ]),
                                    vue.createElementVNode("div", _hoisted_39$1, [
                                      (vue.openBlock(true), vue.createElementBlock(
                                        vue.Fragment,
                                        null,
                                        vue.renderList(rule.values, (v) => {
                                          return vue.openBlock(), vue.createElementBlock("button", {
                                            key: String(v.value),
                                            type: "button",
                                            class: "bk-chip",
                                            onClick: ($event) => rule.value = v.value
                                          }, vue.toDisplayString(v.value) + " (" + vue.toDisplayString(v.count) + ")", 9, _hoisted_40);
                                        }),
                                        128
                                        /* KEYED_FRAGMENT */
                                      ))
                                    ])
                                  ],
                                  64
                                  /* STABLE_FRAGMENT */
                                )) : vue.createCommentVNode("v-if", true),
                                vue.createElementVNode("div", _hoisted_41, [
                                  vue.createVNode(_component_PgButton, {
                                    variant: "quiet",
                                    "data-act": "col-rule-add",
                                    onClick: addRule
                                  }, {
                                    default: vue.withCtx(() => _cache[65] || (_cache[65] = [
                                      vue.createTextVNode("Add this rule")
                                    ])),
                                    _: 1
                                    /* STABLE */
                                  })
                                ])
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : vue.createCommentVNode("v-if", true)
                          ])
                        ]),
                        _: 1
                        /* STABLE */
                      }, 8, ["open", "shown"])
                    ]),
                    vue.createElementVNode("div", _hoisted_42, [
                      _cache[79] || (_cache[79] = vue.createElementVNode(
                        "h3",
                        null,
                        "3. What one is worth",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: col.value.value_mode,
                        "onUpdate:modelValue": _cache[17] || (_cache[17] = ($event) => col.value.value_mode = $event),
                        options: VALUE,
                        "data-field": "col-value"
                      }, null, 8, ["modelValue"]),
                      col.value.value_mode === "fixed" ? (vue.openBlock(), vue.createBlock(_component_PgInput, {
                        key: 0,
                        modelValue: col.value.value_fixed,
                        "onUpdate:modelValue": _cache[18] || (_cache[18] = ($event) => col.value.value_fixed = $event),
                        label: "Every one is worth",
                        type: "number",
                        min: "0",
                        placeholder: "0.00",
                        "data-field": "col-fixed"
                      }, null, 8, ["modelValue"])) : vue.createCommentVNode("v-if", true),
                      col.value.value_mode === "column" ? (vue.openBlock(), vue.createBlock(_sfc_main$6, {
                        key: 1,
                        modelValue: col.value.value_column,
                        "onUpdate:modelValue": _cache[19] || (_cache[19] = ($event) => col.value.value_column = $event),
                        open: folds.value_column,
                        "onUpdate:open": _cache[20] || (_cache[20] = ($event) => folds.value_column = $event),
                        name: "value_column",
                        title: "The column that holds its price",
                        options: columns.value,
                        required: ""
                      }, null, 8, ["modelValue", "open", "options"])) : vue.createCommentVNode("v-if", true),
                      col.value.value_mode === "config" ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 2 },
                        [
                          _cache[75] || (_cache[75] = vue.createElementVNode(
                            "span",
                            { class: "pg-label" },
                            [
                              vue.createTextVNode("The script that sells them "),
                              vue.createElementVNode("span", { class: "bk-plain" }, "(its folder name)")
                            ],
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode("div", _hoisted_43, [
                            vue.withDirectives(vue.createElementVNode(
                              "input",
                              {
                                "onUpdate:modelValue": _cache[21] || (_cache[21] = ($event) => col.value.config_resource = $event),
                                class: "pg-input",
                                type: "text",
                                placeholder: "resource name",
                                "data-field": "col-resource"
                              },
                              null,
                              512
                              /* NEED_PATCH */
                            ), [
                              [vue.vModelText, col.value.config_resource]
                            ]),
                            vue.createVNode(_component_PgButton, {
                              variant: "quiet",
                              "data-act": "col-files",
                              onClick: _cache[22] || (_cache[22] = ($event) => vue.unref(post)("colFiles", { resource: col.value.config_resource.trim() }))
                            }, {
                              default: vue.withCtx(() => _cache[70] || (_cache[70] = [
                                vue.createTextVNode("Find")
                              ])),
                              _: 1
                              /* STABLE */
                            })
                          ]),
                          cfg.near ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_44, [
                            (vue.openBlock(true), vue.createElementBlock(
                              vue.Fragment,
                              null,
                              vue.renderList(cfg.near, (r) => {
                                return vue.openBlock(), vue.createElementBlock("button", {
                                  key: r,
                                  type: "button",
                                  class: "bk-chip",
                                  onClick: ($event) => {
                                    col.value.config_resource = r;
                                    vue.unref(post)("colFiles", { resource: r });
                                  }
                                }, vue.toDisplayString(r), 9, _hoisted_45);
                              }),
                              128
                              /* KEYED_FRAGMENT */
                            )),
                            !cfg.near.length ? (vue.openBlock(), vue.createElementBlock("span", _hoisted_46, "No script by that name is on the server.")) : vue.createCommentVNode("v-if", true)
                          ])) : vue.createCommentVNode("v-if", true),
                          vue.createElementVNode("label", _hoisted_47, [
                            _cache[71] || (_cache[71] = vue.createElementVNode(
                              "span",
                              { class: "pg-label" },
                              [
                                vue.createTextVNode("Its config file "),
                                vue.createElementVNode("span", { class: "bk-plain" }, "(several: separate with commas)")
                              ],
                              -1
                              /* HOISTED */
                            )),
                            vue.withDirectives(vue.createElementVNode(
                              "input",
                              {
                                "onUpdate:modelValue": _cache[23] || (_cache[23] = ($event) => col.value.config_files = $event),
                                class: "pg-input",
                                type: "text",
                                placeholder: "config.lua",
                                "data-field": "col-files"
                              },
                              null,
                              512
                              /* NEED_PATCH */
                            ), [
                              [vue.vModelText, col.value.config_files]
                            ])
                          ]),
                          vue.createElementVNode("div", _hoisted_48, [
                            (vue.openBlock(true), vue.createElementBlock(
                              vue.Fragment,
                              null,
                              vue.renderList(cfg.files, (f) => {
                                return vue.openBlock(), vue.createElementBlock("button", {
                                  key: f.file,
                                  type: "button",
                                  class: vue.normalizeClass(["bk-chip", { "is-on": fileOn(f.file), "is-likely": f.likely }]),
                                  onClick: ($event) => toggleFile(f.file)
                                }, vue.toDisplayString(f.file), 11, _hoisted_49);
                              }),
                              128
                              /* KEYED_FRAGMENT */
                            ))
                          ]),
                          vue.createElementVNode("div", _hoisted_50, [
                            vue.createVNode(_component_PgButton, {
                              variant: "quiet",
                              "data-act": "col-read",
                              onClick: _cache[24] || (_cache[24] = ($event) => {
                                col.value.config_path = [];
                                browse([]);
                              })
                            }, {
                              default: vue.withCtx(() => _cache[72] || (_cache[72] = [
                                vue.createTextVNode("Read it")
                              ])),
                              _: 1
                              /* STABLE */
                            }),
                            vue.createElementVNode(
                              "span",
                              _hoisted_51,
                              vue.toDisplayString(cfg.note),
                              1
                              /* TEXT */
                            )
                          ]),
                          cfg.entries ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 1 },
                            [
                              _cache[74] || (_cache[74] = vue.createElementVNode(
                                "span",
                                { class: "pg-label" },
                                "Open the list of prices",
                                -1
                                /* HOISTED */
                              )),
                              vue.createElementVNode("div", _hoisted_52, [
                                vue.createElementVNode("button", {
                                  type: "button",
                                  class: "bk-chip",
                                  onClick: _cache[25] || (_cache[25] = ($event) => browse([]))
                                }, "top"),
                                (vue.openBlock(true), vue.createElementBlock(
                                  vue.Fragment,
                                  null,
                                  vue.renderList(col.value.config_path, (s, i) => {
                                    return vue.openBlock(), vue.createElementBlock("button", {
                                      key: i,
                                      type: "button",
                                      class: "bk-chip",
                                      onClick: ($event) => browse(col.value.config_path.slice(0, i + 1))
                                    }, vue.toDisplayString(s.k), 9, _hoisted_53);
                                  }),
                                  128
                                  /* KEYED_FRAGMENT */
                                ))
                              ]),
                              vue.createElementVNode("div", _hoisted_54, [
                                (vue.openBlock(true), vue.createElementBlock(
                                  vue.Fragment,
                                  null,
                                  vue.renderList(cfg.entries, (en) => {
                                    return vue.openBlock(), vue.createBlock(_component_PgRow, {
                                      key: String(en.k),
                                      clickable: en.kind === "table",
                                      dim: en.kind !== "table",
                                      onClick: ($event) => en.kind === "table" && browse(col.value.config_path.concat([{ k: en.k, n: !!en.n }]))
                                    }, {
                                      actions: vue.withCtx(() => [
                                        vue.createElementVNode(
                                          "span",
                                          _hoisted_56,
                                          vue.toDisplayString(en.info),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      default: vue.withCtx(() => [
                                        vue.createElementVNode(
                                          "div",
                                          _hoisted_55,
                                          vue.toDisplayString(en.k),
                                          1
                                          /* TEXT */
                                        )
                                      ]),
                                      _: 2
                                      /* DYNAMIC */
                                    }, 1032, ["clickable", "dim", "onClick"]);
                                  }),
                                  128
                                  /* KEYED_FRAGMENT */
                                )),
                                !cfg.entries.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                                  default: vue.withCtx(() => _cache[73] || (_cache[73] = [
                                    vue.createTextVNode("Empty.")
                                  ])),
                                  _: 1
                                  /* STABLE */
                                })) : vue.createCommentVNode("v-if", true)
                              ]),
                              cfg.probe ? (vue.openBlock(), vue.createElementBlock(
                                vue.Fragment,
                                { key: 0 },
                                [
                                  vue.createVNode(_sfc_main$6, {
                                    modelValue: col.value.config_price_field,
                                    "onUpdate:modelValue": _cache[26] || (_cache[26] = ($event) => col.value.config_price_field = $event),
                                    open: folds.config_price_field,
                                    "onUpdate:open": _cache[27] || (_cache[27] = ($event) => folds.config_price_field = $event),
                                    name: "config_price_field",
                                    title: "The price is in",
                                    options: priceFields.value,
                                    required: "",
                                    shown: col.value.config_price_field === "" ? "the value itself" : col.value.config_price_field
                                  }, null, 8, ["modelValue", "open", "options", "shown"]),
                                  vue.createVNode(_sfc_main$6, {
                                    modelValue: col.value.config_key_field,
                                    "onUpdate:modelValue": _cache[28] || (_cache[28] = ($event) => col.value.config_key_field = $event),
                                    open: folds.config_key_field,
                                    "onUpdate:open": _cache[29] || (_cache[29] = ($event) => folds.config_key_field = $event),
                                    name: "config_key_field",
                                    title: 'It matches "what it is" by',
                                    options: keyFields.value,
                                    required: "",
                                    shown: col.value.config_key_field === "" ? OWN_NAME : col.value.config_key_field
                                  }, null, 8, ["modelValue", "open", "options", "shown"])
                                ],
                                64
                                /* STABLE_FRAGMENT */
                              )) : vue.createCommentVNode("v-if", true)
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : vue.createCommentVNode("v-if", true)
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true),
                      col.value.value_mode === "table" || col.value.value_mode === "config" ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 3 },
                        [
                          vue.createElementVNode("span", _hoisted_57, [
                            col.value.value_mode === "config" ? (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 0 },
                              [
                                _cache[76] || (_cache[76] = vue.createTextVNode("Some priced in the database instead? ")),
                                _cache[77] || (_cache[77] = vue.createElementVNode(
                                  "span",
                                  { class: "bk-plain" },
                                  "optional: a table that prices the ones the config does not",
                                  -1
                                  /* HOISTED */
                                ))
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            )) : (vue.openBlock(), vue.createElementBlock(
                              vue.Fragment,
                              { key: 1 },
                              [
                                vue.createTextVNode("The table that holds the prices")
                              ],
                              64
                              /* STABLE_FRAGMENT */
                            ))
                          ]),
                          vue.createElementVNode("div", _hoisted_58, [
                            vue.createElementVNode("input", {
                              value: col.value.price_table_typed ?? col.value.price_table,
                              class: "pg-input",
                              type: "text",
                              maxlength: "64",
                              placeholder: "table name",
                              "data-field": "col-price-table",
                              onInput: _cache[30] || (_cache[30] = ($event) => col.value.price_table_typed = $event.target.value)
                            }, null, 40, _hoisted_59),
                            vue.createVNode(_component_PgButton, {
                              variant: "quiet",
                              "data-act": "col-ptable",
                              onClick: findPriceTable
                            }, {
                              default: vue.withCtx(() => _cache[78] || (_cache[78] = [
                                vue.createTextVNode("Find its columns")
                              ])),
                              _: 1
                              /* STABLE */
                            })
                          ]),
                          col.value.price_table ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              vue.createVNode(_sfc_main$6, {
                                modelValue: col.value.price_key_column,
                                "onUpdate:modelValue": _cache[31] || (_cache[31] = ($event) => col.value.price_key_column = $event),
                                open: folds.price_key_column,
                                "onUpdate:open": _cache[32] || (_cache[32] = ($event) => folds.price_key_column = $event),
                                name: "price_key_column",
                                title: "Matches each one by",
                                hint: 'the column that holds the same value as "what it is", or its id',
                                options: priceColumns.value,
                                required: ""
                              }, null, 8, ["modelValue", "open", "options"]),
                              vue.createVNode(_sfc_main$6, {
                                modelValue: col.value.price_column,
                                "onUpdate:modelValue": _cache[33] || (_cache[33] = ($event) => col.value.price_column = $event),
                                open: folds.price_column,
                                "onUpdate:open": _cache[34] || (_cache[34] = ($event) => folds.price_column = $event),
                                name: "price_column",
                                title: "The price is in",
                                options: priceColumns.value,
                                required: ""
                              }, null, 8, ["modelValue", "open", "options"])
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : vue.createCommentVNode("v-if", true)
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true)
                    ]),
                    vue.createElementVNode("div", _hoisted_60, [
                      _cache[83] || (_cache[83] = vue.createElementVNode(
                        "h3",
                        null,
                        "4. How much to lend",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgInput, {
                        modelValue: col.value.percent,
                        "onUpdate:modelValue": _cache[35] || (_cache[35] = ($event) => col.value.percent = $event),
                        label: "Percent of its worth",
                        type: "number",
                        min: "1",
                        max: "100",
                        "data-field": "col-percent"
                      }, null, 8, ["modelValue"]),
                      vue.createElementVNode("label", _hoisted_61, [
                        _cache[80] || (_cache[80] = vue.createElementVNode(
                          "span",
                          { class: "pg-label" },
                          [
                            vue.createTextVNode("With the best credit, up to "),
                            vue.createElementVNode("span", { class: "bk-plain" }, "(percent; leave empty to keep it the same)")
                          ],
                          -1
                          /* HOISTED */
                        )),
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[36] || (_cache[36] = ($event) => col.value.percent_max = $event),
                            class: "pg-input",
                            type: "number",
                            min: "1",
                            max: "100",
                            step: "1",
                            placeholder: "same",
                            "data-field": "col-percent-max"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, col.value.percent_max]
                        ])
                      ]),
                      vue.createElementVNode("label", _hoisted_62, [
                        _cache[81] || (_cache[81] = vue.createElementVNode(
                          "span",
                          { class: "pg-label" },
                          [
                            vue.createTextVNode("With poor credit, as little as "),
                            vue.createElementVNode("span", { class: "bk-plain" }, "(percent; leave empty to keep it the same)")
                          ],
                          -1
                          /* HOISTED */
                        )),
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[37] || (_cache[37] = ($event) => col.value.percent_min = $event),
                            class: "pg-input",
                            type: "number",
                            min: "1",
                            max: "100",
                            step: "1",
                            placeholder: "same",
                            "data-field": "col-percent-min"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, col.value.percent_min]
                        ])
                      ]),
                      vue.createElementVNode("label", _hoisted_63, [
                        _cache[82] || (_cache[82] = vue.createElementVNode(
                          "span",
                          { class: "pg-label" },
                          [
                            vue.createTextVNode("Called "),
                            vue.createElementVNode("span", { class: "bk-plain" }, "(what players see)")
                          ],
                          -1
                          /* HOISTED */
                        )),
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[38] || (_cache[38] = ($event) => col.value.label = $event),
                            class: "pg-input",
                            type: "text",
                            maxlength: "60",
                            placeholder: "Horse",
                            "data-field": "col-label"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, col.value.label]
                        ])
                      ])
                    ]),
                    vue.createElementVNode("div", _hoisted_64, [
                      _cache[85] || (_cache[85] = vue.createElementVNode(
                        "h3",
                        null,
                        "5. How the bank takes one",
                        -1
                        /* HOISTED */
                      )),
                      vue.createVNode(_component_PgSwitcher, {
                        modelValue: col.value.seize_mode,
                        "onUpdate:modelValue": _cache[39] || (_cache[39] = ($event) => col.value.seize_mode = $event),
                        options: SEIZE,
                        "data-field": "col-seize"
                      }, null, 8, ["modelValue"]),
                      vue.createElementVNode(
                        "p",
                        _hoisted_65,
                        vue.toDisplayString(SEIZE_NOTE[col.value.seize_mode]),
                        1
                        /* TEXT */
                      ),
                      col.value.seize_mode === "owner" ? (vue.openBlock(), vue.createElementBlock("label", _hoisted_66, [
                        _cache[84] || (_cache[84] = vue.createElementVNode(
                          "span",
                          { class: "pg-label" },
                          [
                            vue.createTextVNode("The bank's own owner value "),
                            vue.createElementVNode("span", { class: "bk-plain" }, '(blank: 0 for a number column, "bank" for text)')
                          ],
                          -1
                          /* HOISTED */
                        )),
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[40] || (_cache[40] = ($event) => col.value.seize_owner_value = $event),
                            class: "pg-input",
                            type: "text",
                            maxlength: "60",
                            "data-field": "col-owner-value"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, col.value.seize_owner_value]
                        ])
                      ])) : vue.createCommentVNode("v-if", true),
                      col.value.seize_mode === "flag" ? (vue.openBlock(), vue.createElementBlock(
                        vue.Fragment,
                        { key: 1 },
                        [
                          vue.createVNode(_sfc_main$6, {
                            modelValue: col.value.flag_column,
                            "onUpdate:modelValue": _cache[41] || (_cache[41] = ($event) => col.value.flag_column = $event),
                            open: folds.flag_column,
                            "onUpdate:open": _cache[42] || (_cache[42] = ($event) => folds.flag_column = $event),
                            name: "flag_column",
                            title: "The marker column",
                            options: columns.value,
                            required: ""
                          }, null, 8, ["modelValue", "open", "options"]),
                          vue.createElementVNode("div", _hoisted_67, [
                            vue.createVNode(_component_PgInput, {
                              modelValue: col.value.flag_taken,
                              "onUpdate:modelValue": _cache[43] || (_cache[43] = ($event) => col.value.flag_taken = $event),
                              label: "Set to this when taken",
                              placeholder: "1",
                              "data-field": "col-flag-taken"
                            }, null, 8, ["modelValue"]),
                            vue.createVNode(_component_PgInput, {
                              modelValue: col.value.flag_restored,
                              "onUpdate:modelValue": _cache[44] || (_cache[44] = ($event) => col.value.flag_restored = $event),
                              label: "And to this when returned",
                              placeholder: "0",
                              "data-field": "col-flag-restored"
                            }, null, 8, ["modelValue"])
                          ])
                        ],
                        64
                        /* STABLE_FRAGMENT */
                      )) : vue.createCommentVNode("v-if", true),
                      presetNote.value ? (vue.openBlock(), vue.createElementBlock(
                        "p",
                        _hoisted_68,
                        vue.toDisplayString(presetNote.value),
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true),
                      _cache[86] || (_cache[86] = vue.createElementVNode(
                        "span",
                        { class: "pg-label" },
                        [
                          vue.createTextVNode("Also tell the script "),
                          vue.createElementVNode("span", { class: "bk-plain" }, "(optional: for a script that keeps its things in memory and has an export for this)")
                        ],
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode("div", _hoisted_69, [
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[45] || (_cache[45] = ($event) => col.value.notify_resource = $event),
                            class: "pg-input",
                            type: "text",
                            maxlength: "80",
                            placeholder: "its folder name",
                            "data-field": "col-notify-resource"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, col.value.notify_resource]
                        ]),
                        vue.withDirectives(vue.createElementVNode(
                          "input",
                          {
                            "onUpdate:modelValue": _cache[46] || (_cache[46] = ($event) => col.value.notify_export = $event),
                            class: "pg-input",
                            type: "text",
                            maxlength: "64",
                            placeholder: "its export",
                            "data-field": "col-notify-export"
                          },
                          null,
                          512
                          /* NEED_PATCH */
                        ), [
                          [vue.vModelText, col.value.notify_export]
                        ])
                      ])
                    ]),
                    problem.value ? (vue.openBlock(), vue.createElementBlock(
                      "p",
                      _hoisted_70,
                      vue.toDisplayString(problem.value),
                      1
                      /* TEXT */
                    )) : vue.createCommentVNode("v-if", true),
                    vue.createElementVNode("div", _hoisted_71, [
                      vue.createVNode(_component_PgButton, {
                        "data-act": "col-test",
                        onClick: _cache[47] || (_cache[47] = ($event) => send("colPreview"))
                      }, {
                        default: vue.withCtx(() => _cache[87] || (_cache[87] = [
                          vue.createTextVNode("Test it")
                        ])),
                        _: 1
                        /* STABLE */
                      }),
                      vue.createVNode(_component_PgButton, {
                        variant: "primary",
                        "data-act": "col-save",
                        onClick: _cache[48] || (_cache[48] = ($event) => send("colSave"))
                      }, {
                        default: vue.withCtx(() => _cache[88] || (_cache[88] = [
                          vue.createTextVNode("Save")
                        ])),
                        _: 1
                        /* STABLE */
                      }),
                      vue.createVNode(_component_PgButton, {
                        "data-act": "col-cancel",
                        onClick: close
                      }, {
                        default: vue.withCtx(() => _cache[89] || (_cache[89] = [
                          vue.createTextVNode("Cancel")
                        ])),
                        _: 1
                        /* STABLE */
                      })
                    ]),
                    preview.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_72, [
                      vue.createElementVNode("table", _hoisted_73, [
                        _cache[91] || (_cache[91] = vue.createElementVNode(
                          "thead",
                          null,
                          [
                            vue.createElementVNode("tr", null, [
                              vue.createElementVNode("th", null, "Owner"),
                              vue.createElementVNode("th", null, "Name"),
                              vue.createElementVNode("th", null, "What it is"),
                              vue.createElementVNode("th", { class: "bk-r" }, "Worth"),
                              vue.createElementVNode("th", { class: "bk-r" }, "Bank lends")
                            ])
                          ],
                          -1
                          /* HOISTED */
                        )),
                        vue.createElementVNode("tbody", null, [
                          (vue.openBlock(true), vue.createElementBlock(
                            vue.Fragment,
                            null,
                            vue.renderList(preview.value, (r, i) => {
                              return vue.openBlock(), vue.createElementBlock("tr", { key: i }, [
                                vue.createElementVNode(
                                  "td",
                                  null,
                                  vue.toDisplayString(r.ownerName || r.owner),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "td",
                                  null,
                                  vue.toDisplayString(r.name),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "td",
                                  null,
                                  vue.toDisplayString(r.what),
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "td",
                                  {
                                    class: vue.normalizeClass(["bk-r pg-num", { "pg-loss": !r.priced }])
                                  },
                                  vue.toDisplayString(r.priced ? vue.unref(money)(r.value) : "no price"),
                                  3
                                  /* TEXT, CLASS */
                                ),
                                vue.createElementVNode(
                                  "td",
                                  _hoisted_74,
                                  vue.toDisplayString(r.priced ? vue.unref(money)(r.loanValue) : ""),
                                  1
                                  /* TEXT */
                                )
                              ]);
                            }),
                            128
                            /* KEYED_FRAGMENT */
                          )),
                          !preview.value.length ? (vue.openBlock(), vue.createElementBlock("tr", _hoisted_75, _cache[90] || (_cache[90] = [
                            vue.createElementVNode(
                              "td",
                              {
                                colspan: "5",
                                class: "pg-empty"
                              },
                              "The table has no rows that match yet. It can still be saved.",
                              -1
                              /* HOISTED */
                            )
                          ]))) : vue.createCommentVNode("v-if", true)
                        ])
                      ])
                    ])) : vue.createCommentVNode("v-if", true)
                  ],
                  64
                  /* STABLE_FRAGMENT */
                )) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_76, [
                  vue.createVNode(_component_PgButton, {
                    "data-act": "col-cancel",
                    onClick: close
                  }, {
                    default: vue.withCtx(() => _cache[92] || (_cache[92] = [
                      vue.createTextVNode("Cancel")
                    ])),
                    _: 1
                    /* STABLE */
                  })
                ]))
              ]))
            ])
          ])
        ]);
      };
    }
  };
  const _hoisted_1$4 = { class: "bk-page" };
  const _hoisted_2$3 = { class: "pg-line bk-toolbar" };
  const _hoisted_3$3 = {
    key: 0,
    class: "pg-text pg-muted",
    "data-rec-problem": ""
  };
  const _hoisted_4$3 = {
    key: 2,
    class: "bk-cols",
    "data-record": ""
  };
  const _hoisted_5$3 = { class: "bk-col" };
  const _hoisted_6$2 = { class: "pg-label" };
  const _hoisted_7$2 = { class: "bk-facts" };
  const _hoisted_8$2 = { class: "pg-box bk-fact" };
  const _hoisted_9$2 = { class: "pg-num" };
  const _hoisted_10$2 = { class: "pg-box bk-fact" };
  const _hoisted_11$2 = { class: "pg-box bk-fact" };
  const _hoisted_12$1 = { class: "pg-stack" };
  const _hoisted_13$1 = { class: "bk-note-head" };
  const _hoisted_14$1 = { class: "bk-line" };
  const _hoisted_15$1 = { class: "pg-num" };
  const _hoisted_16$1 = { class: "bk-col" };
  const _hoisted_17$1 = {
    key: 0,
    class: "pg-line bk-toolbar"
  };
  const _hoisted_18$1 = { class: "bk-chips" };
  const _hoisted_19$1 = ["data-rec-view", "onClick"];
  const _hoisted_20$1 = { class: "pg-num" };
  const _hoisted_21$1 = { class: "pg-stack" };
  const _hoisted_22$1 = ["data-rec-loan"];
  const _hoisted_23$1 = { class: "bk-note-head" };
  const _hoisted_24$1 = { class: "pg-num" };
  const _hoisted_25$1 = { class: "pg-num" };
  const _hoisted_26$1 = { class: "pg-num" };
  const _hoisted_27$1 = { class: "bk-line" };
  const _hoisted_28$1 = { class: "bk-line" };
  const _hoisted_29$1 = { class: "pg-num" };
  const _hoisted_30$1 = { class: "pg-num" };
  const _hoisted_31$1 = { class: "pg-num" };
  const _hoisted_32$1 = {
    key: 0,
    class: "bk-line bk-late"
  };
  const _hoisted_33$1 = { class: "pg-num" };
  const _hoisted_34$1 = {
    key: 1,
    class: "bk-line bk-late"
  };
  const _hoisted_35$1 = { class: "pg-muted" };
  const _hoisted_36$1 = { class: "pg-num" };
  const _hoisted_37$1 = {
    key: 2,
    class: "bk-line"
  };
  const _sfc_main$4 = {
    __name: "Records",
    setup(__props) {
      const name = vue.ref("");
      const rec = vue.ref(null);
      const problem = vue.ref("");
      const find = () => post("records", { name: name.value });
      ui.onMessage("records", (m) => {
        if (m.error) {
          rec.value = null;
          problem.value = m.error + (m.matches > 1 ? ` (${m.matches} matches; use the full name)` : "");
          return;
        }
        problem.value = "";
        rec.value = m.record;
        view.value = "all";
        q.value = "";
      });
      const missed = (l) => l.state === "active" && l.grace_days !== void 0;
      function loanChip(l) {
        if (l.state === "active") {
          if (l.called) return { v: "danger", t: "Called in" };
          if (missed(l)) return { v: "warning", t: "Payment missed" };
          return { v: "", t: "Running · on time" };
        }
        if (l.state === "paid") return { v: "success", t: "Paid off" };
        if (l.state === "cancelled") return { v: "", t: "Cancelled" };
        return { v: "danger", t: LOAN_STATE[l.state] || l.state };
      }
      function standing(c) {
        if (c.state === "pledged") {
          if (c.gone) return { v: "danger", t: "No longer exists" };
          if (c.moved) return { v: "danger", t: `Now held by ${c.holderName || "someone else"}` };
          return { v: "warning", t: c.cash ? "Under lien · bank holds the money" : "Under lien · borrower has it" };
        }
        return {
          released: { v: "success", t: "Lien lifted · free and clear" },
          seized: { v: "danger", t: "Seized by the bank" },
          restored: { v: "success", t: "Seized, then given back" },
          missing: { v: "danger", t: "Bank could not find it to seize" },
          cleared: { v: "success", t: "Lien paid off by its new holder" }
        }[c.state] || { v: "", t: c.state };
      }
      const view = vue.ref("all");
      const q = vue.ref("");
      const isOpen = (l) => l.state === "active" || l.state === "defaulted";
      const isTrouble = (l) => l.called || missed(l) || !["active", "paid", "cancelled"].includes(l.state) || (l.collateral || []).some((c) => standing(c).v === "danger");
      const groups = vue.computed(() => {
        const all = rec.value && rec.value.loans || [];
        return { all, open: all.filter(isOpen), closed: all.filter((l) => !isOpen(l)), trouble: all.filter(isTrouble) };
      });
      const VIEWS = [["all", "All"], ["open", "Open"], ["closed", "Closed"], ["trouble", "Trouble"]];
      const shown = vue.computed(() => {
        const w = q.value.trim().toLowerCase();
        return groups.value[view.value].filter((l) => !w || [l.id, l.branchLabel, l.purpose, l.lenderName, ...(l.collateral || []).flatMap((c) => [c.item_name, c.type_label, c.holderName])].some((x) => String(x ?? "").toLowerCase().includes(w)));
      });
      return (_ctx, _cache) => {
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        const _component_PgPill = vue.resolveComponent("PgPill");
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$4, [
          vue.createElementVNode("div", _hoisted_2$3, [
            vue.withDirectives(vue.createElementVNode(
              "input",
              {
                "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => name.value = $event),
                class: "pg-input bk-search",
                type: "text",
                placeholder: "First Last",
                "data-field": "rec-name",
                onKeydown: vue.withKeys(find, ["enter"])
              },
              null,
              544
              /* NEED_HYDRATION, NEED_PATCH */
            ), [
              [vue.vModelText, name.value]
            ]),
            vue.createVNode(_component_PgButton, {
              "data-act": "rec-find",
              onClick: find
            }, {
              default: vue.withCtx(() => _cache[2] || (_cache[2] = [
                vue.createTextVNode("Look up")
              ])),
              _: 1
              /* STABLE */
            }),
            _cache[3] || (_cache[3] = vue.createElementVNode(
              "span",
              { class: "pg-text" },
              "Read only. Every look-up is written to the bank's log.",
              -1
              /* HOISTED */
            ))
          ]),
          problem.value ? (vue.openBlock(), vue.createElementBlock(
            "p",
            _hoisted_3$3,
            vue.toDisplayString(problem.value),
            1
            /* TEXT */
          )) : vue.createCommentVNode("v-if", true),
          !rec.value && !problem.value ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
            default: vue.withCtx(() => _cache[4] || (_cache[4] = [
              vue.createTextVNode("Look a person up to read their loans, what they put up, and who holds it now.")
            ])),
            _: 1
            /* STABLE */
          })) : vue.createCommentVNode("v-if", true),
          rec.value ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_4$3, [
            vue.createElementVNode("div", _hoisted_5$3, [
              vue.createElementVNode(
                "h2",
                _hoisted_6$2,
                vue.toDisplayString(rec.value.name),
                1
                /* TEXT */
              ),
              vue.createElementVNode("div", _hoisted_7$2, [
                vue.createElementVNode("div", _hoisted_8$2, [
                  _cache[5] || (_cache[5] = vue.createElementVNode(
                    "span",
                    { class: "pg-label" },
                    "Open loans",
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode(
                    "b",
                    _hoisted_9$2,
                    vue.toDisplayString(rec.value.open),
                    1
                    /* TEXT */
                  )
                ]),
                vue.createElementVNode("div", _hoisted_10$2, [
                  _cache[6] || (_cache[6] = vue.createElementVNode(
                    "span",
                    { class: "pg-label" },
                    "Owed",
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode(
                    "b",
                    {
                      class: vue.normalizeClass(["pg-num", rec.value.owed > 0 ? "" : "pg-gain"])
                    },
                    vue.toDisplayString(vue.unref(money)(rec.value.owed)),
                    3
                    /* TEXT, CLASS */
                  )
                ]),
                vue.createElementVNode("div", _hoisted_11$2, [
                  _cache[7] || (_cache[7] = vue.createElementVNode(
                    "span",
                    { class: "pg-label" },
                    "Accounts",
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode(
                    "b",
                    {
                      class: vue.normalizeClass(rec.value.frozen ? "pg-loss" : "pg-gain"),
                      "data-rec-frozen": ""
                    },
                    vue.toDisplayString(rec.value.frozen ? "Frozen" : "Open"),
                    3
                    /* TEXT, CLASS */
                  )
                ])
              ]),
              rec.value.credit && rec.value.credit.enabled ? (vue.openBlock(), vue.createBlock(_sfc_main$d, {
                key: 0,
                credit: rec.value.credit,
                compact: "",
                other: ""
              }, null, 8, ["credit"])) : vue.createCommentVNode("v-if", true),
              _cache[10] || (_cache[10] = vue.createElementVNode(
                "h2",
                { class: "pg-label bk-gap" },
                "Holding someone else's collateral",
                -1
                /* HOISTED */
              )),
              vue.createElementVNode("div", _hoisted_12$1, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(rec.value.holding, (n) => {
                    return vue.openBlock(), vue.createElementBlock("div", {
                      key: n.id,
                      class: "bk-note pg-box is-bad"
                    }, [
                      vue.createElementVNode("div", _hoisted_13$1, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(n.item),
                          1
                          /* TEXT */
                        ),
                        vue.createVNode(
                          _component_PgPill,
                          { variant: "warning" },
                          {
                            default: vue.withCtx(() => [
                              vue.createTextVNode(
                                vue.toDisplayString(n.label),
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
                      vue.createElementVNode("div", _hoisted_14$1, [
                        _cache[8] || (_cache[8] = vue.createTextVNode("Put up by ")),
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(n.borrower),
                          1
                          /* TEXT */
                        ),
                        vue.createTextVNode(
                          " at " + vue.toDisplayString(n.branchLabel) + " · lien ",
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_15$1,
                          vue.toDisplayString(vue.unref(money)(n.amount)),
                          1
                          /* TEXT */
                        ),
                        vue.createTextVNode(
                          " · " + vue.toDisplayString(n.defaulted ? "that loan has defaulted" : `${vue.unref(days)(n.days)} until that loan defaults`),
                          1
                          /* TEXT */
                        )
                      ])
                    ]);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !rec.value.holding.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => _cache[9] || (_cache[9] = [
                    vue.createTextVNode("Nothing.")
                  ])),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])
            ]),
            vue.createElementVNode("div", _hoisted_16$1, [
              _cache[22] || (_cache[22] = vue.createElementVNode(
                "h2",
                { class: "pg-label" },
                "Loans",
                -1
                /* HOISTED */
              )),
              rec.value.loans.length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_17$1, [
                vue.createElementVNode("div", _hoisted_18$1, [
                  (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    null,
                    vue.renderList(VIEWS, ([k, t]) => {
                      return vue.createElementVNode("button", {
                        key: k,
                        type: "button",
                        class: vue.normalizeClass(["bk-chip", { "is-on": view.value === k }]),
                        "data-rec-view": k,
                        onClick: ($event) => view.value = k
                      }, [
                        vue.createTextVNode(
                          vue.toDisplayString(t) + " ",
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_20$1,
                          vue.toDisplayString(groups.value[k].length),
                          1
                          /* TEXT */
                        )
                      ], 10, _hoisted_19$1);
                    }),
                    64
                    /* STABLE_FRAGMENT */
                  ))
                ]),
                vue.withDirectives(vue.createElementVNode(
                  "input",
                  {
                    "onUpdate:modelValue": _cache[1] || (_cache[1] = ($event) => q.value = $event),
                    class: "pg-input bk-search",
                    type: "text",
                    placeholder: "Find an item, bank or loan number",
                    "data-field": "rec-filter"
                  },
                  null,
                  512
                  /* NEED_PATCH */
                ), [
                  [vue.vModelText, q.value]
                ])
              ])) : vue.createCommentVNode("v-if", true),
              vue.createElementVNode("div", _hoisted_21$1, [
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(shown.value, (l) => {
                    return vue.openBlock(), vue.createElementBlock("div", {
                      key: l.id,
                      class: vue.normalizeClass(["bk-note pg-box", { "is-bad": l.called || l.state === "defaulted" || l.state === "seized" }]),
                      "data-rec-loan": l.id
                    }, [
                      vue.createElementVNode("div", _hoisted_23$1, [
                        vue.createElementVNode("b", null, [
                          _cache[11] || (_cache[11] = vue.createTextVNode("#")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_24$1,
                            vue.toDisplayString(l.id),
                            1
                            /* TEXT */
                          ),
                          _cache[12] || (_cache[12] = vue.createTextVNode(" · ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_25$1,
                            vue.toDisplayString(vue.unref(money)(l.amount)),
                            1
                            /* TEXT */
                          ),
                          _cache[13] || (_cache[13] = vue.createTextVNode(" at ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_26$1,
                            vue.toDisplayString(l.rate_pct) + "%",
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createVNode(_component_PgPill, {
                          variant: loanChip(l).v
                        }, {
                          default: vue.withCtx(() => [
                            vue.createTextVNode(
                              vue.toDisplayString(loanChip(l).t),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["variant"])
                      ]),
                      vue.createElementVNode("div", _hoisted_27$1, [
                        vue.createTextVNode(
                          vue.toDisplayString(l.branchLabel) + " · taken " + vue.toDisplayString(vue.unref(when)(l.made_at)),
                          1
                          /* TEXT */
                        ),
                        l.purpose ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · “" + vue.toDisplayString(l.purpose) + "”",
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true),
                        l.lenderName ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 1 },
                          [
                            vue.createTextVNode(
                              " · issued by " + vue.toDisplayString(l.lenderName),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      vue.createElementVNode("div", _hoisted_28$1, [
                        _cache[14] || (_cache[14] = vue.createTextVNode("Still owed ")),
                        vue.createElementVNode(
                          "b",
                          _hoisted_29$1,
                          vue.toDisplayString(vue.unref(money)(l.remaining)),
                          1
                          /* TEXT */
                        ),
                        _cache[15] || (_cache[15] = vue.createTextVNode(" · ")),
                        vue.createElementVNode(
                          "span",
                          _hoisted_30$1,
                          vue.toDisplayString(l.payments_remaining),
                          1
                          /* TEXT */
                        ),
                        _cache[16] || (_cache[16] = vue.createTextVNode(" of ")),
                        vue.createElementVNode(
                          "span",
                          _hoisted_31$1,
                          vue.toDisplayString(l.payments_total),
                          1
                          /* TEXT */
                        ),
                        _cache[17] || (_cache[17] = vue.createTextVNode(" payments left ")),
                        l.next_at && l.state === "active" ? (vue.openBlock(), vue.createElementBlock(
                          vue.Fragment,
                          { key: 0 },
                          [
                            vue.createTextVNode(
                              " · next " + vue.toDisplayString(vue.unref(when)(l.next_at)),
                              1
                              /* TEXT */
                            )
                          ],
                          64
                          /* STABLE_FRAGMENT */
                        )) : vue.createCommentVNode("v-if", true)
                      ]),
                      l.called && l.state === "active" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_32$1, [
                        vue.createTextVNode(
                          "Called in: what was put up left the borrower. " + vue.toDisplayString(vue.unref(days)(l.called_days)) + " to pay ",
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode(
                          "span",
                          _hoisted_33$1,
                          vue.toDisplayString(vue.unref(money)(l.payoff)),
                          1
                          /* TEXT */
                        ),
                        _cache[18] || (_cache[18] = vue.createTextVNode(" or get it back."))
                      ])) : l.state === "active" && l.grace_days !== void 0 ? (vue.openBlock(), vue.createElementBlock(
                        "div",
                        _hoisted_34$1,
                        "Payment missed · " + vue.toDisplayString(vue.unref(days)(l.grace_days)) + " of grace left",
                        1
                        /* TEXT */
                      )) : vue.createCommentVNode("v-if", true),
                      (vue.openBlock(true), vue.createElementBlock(
                        vue.Fragment,
                        null,
                        vue.renderList(l.collateral || [], (c) => {
                          return vue.openBlock(), vue.createElementBlock("div", {
                            key: c.id,
                            class: "bk-pledge"
                          }, [
                            vue.createElementVNode("span", null, [
                              vue.createElementVNode(
                                "b",
                                null,
                                vue.toDisplayString(c.item_name),
                                1
                                /* TEXT */
                              ),
                              _cache[19] || (_cache[19] = vue.createTextVNode()),
                              vue.createElementVNode("span", _hoisted_35$1, [
                                vue.createTextVNode(
                                  vue.toDisplayString(c.cash ? "" : c.type_label) + " · worth ",
                                  1
                                  /* TEXT */
                                ),
                                vue.createElementVNode(
                                  "span",
                                  _hoisted_36$1,
                                  vue.toDisplayString(vue.unref(money)(c.value)),
                                  1
                                  /* TEXT */
                                )
                              ])
                            ]),
                            vue.createVNode(_component_PgPill, {
                              variant: standing(c).v
                            }, {
                              default: vue.withCtx(() => [
                                vue.createTextVNode(
                                  vue.toDisplayString(standing(c).t),
                                  1
                                  /* TEXT */
                                )
                              ]),
                              _: 2
                              /* DYNAMIC */
                            }, 1032, ["variant"])
                          ]);
                        }),
                        128
                        /* KEYED_FRAGMENT */
                      )),
                      !(l.collateral || []).length ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_37$1, "Nothing put up.")) : vue.createCommentVNode("v-if", true)
                    ], 10, _hoisted_22$1);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                )),
                !rec.value.loans.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
                  default: vue.withCtx(() => _cache[20] || (_cache[20] = [
                    vue.createTextVNode("No loans on record.")
                  ])),
                  _: 1
                  /* STABLE */
                })) : !shown.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
                  default: vue.withCtx(() => _cache[21] || (_cache[21] = [
                    vue.createTextVNode("No loans match.")
                  ])),
                  _: 1
                  /* STABLE */
                })) : vue.createCommentVNode("v-if", true)
              ])
            ])
          ])) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$3 = { class: "bk-col" };
  const _hoisted_2$2 = {
    key: 0,
    class: "pg-label"
  };
  const _hoisted_3$2 = {
    key: 1,
    class: "pg-text",
    "data-daily": ""
  };
  const _hoisted_4$2 = { class: "pg-num" };
  const _hoisted_5$2 = { class: "pg-num" };
  const _hoisted_6$1 = { class: "pg-num" };
  const _hoisted_7$1 = {
    key: 2,
    class: "pg-text"
  };
  const _hoisted_8$1 = { class: "pg-stack" };
  const _hoisted_9$1 = ["data-shop"];
  const _hoisted_10$1 = { class: "bk-note-head" };
  const _hoisted_11$1 = { class: "bk-note-actions" };
  const _hoisted_12 = { class: "bk-line" };
  const _hoisted_13 = { class: "pg-num" };
  const _hoisted_14 = { class: "bk-note-actions" };
  const _hoisted_15 = { class: "bk-sum" };
  const _hoisted_16 = { class: "pg-num" };
  const _hoisted_17 = { class: "pg-muted" };
  const _hoisted_18 = { class: "pg-num" };
  const _hoisted_19 = { class: "pg-muted" };
  const _hoisted_20 = { class: "pg-num" };
  const _hoisted_21 = { class: "pg-num" };
  const _hoisted_22 = { class: "is-total" };
  const _hoisted_23 = {
    class: "pg-num pg-gain",
    "data-shop-total": ""
  };
  const _hoisted_24 = { class: "bk-line" };
  const _hoisted_25 = { class: "bk-note-actions" };
  const _hoisted_26 = { class: "pg-num" };
  const _hoisted_27 = { class: "bk-sum" };
  const _hoisted_28 = { class: "pg-muted" };
  const _hoisted_29 = { class: "pg-num" };
  const _hoisted_30 = { class: "pg-muted" };
  const _hoisted_31 = { class: "pg-num" };
  const _hoisted_32 = { class: "pg-num" };
  const _hoisted_33 = { class: "is-total" };
  const _hoisted_34 = {
    class: "pg-num pg-gain",
    "data-shop-total": ""
  };
  const _hoisted_35 = { class: "bk-note-actions" };
  const _hoisted_36 = { class: "pg-num" };
  const _hoisted_37 = {
    key: 4,
    class: "bk-line"
  };
  const _hoisted_38 = {
    key: 5,
    class: "bk-line"
  };
  const _hoisted_39 = {
    key: 6,
    class: "bk-line"
  };
  const _sfc_main$3 = {
    __name: "SellShop",
    props: { heading: Boolean },
    setup(__props) {
      const b = vue.computed(() => S.data.buyback || { shops: [] });
      function salesNote(s) {
        if (s.why === "young") return `Owned ${days(s.ownedDays)}. Sales count once a shop has been owned ${days(b.value.minDays)}.`;
        if (s.why === "quiet") return `Sold on ${plural(s.saleDays, "day")} of the last ${b.value.windowDays}. The bank wants ${b.value.minSaleDays} before sales count.`;
        return `About ${money(s.weekly)} a week, sold on ${plural(s.saleDays, "day")} of the last ${b.value.windowDays}${s.why === "capped" ? "; held to the bank's limit" : ""}.`;
      }
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgButton = vue.resolveComponent("PgButton");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("section", _hoisted_1$3, [
          __props.heading ? (vue.openBlock(), vue.createElementBlock("h2", _hoisted_2$2, "Your shops")) : vue.createCommentVNode("v-if", true),
          b.value.daily ? (vue.openBlock(), vue.createElementBlock("p", _hoisted_3$2, [
            _cache[3] || (_cache[3] = vue.createTextVNode("Today the government pays ")),
            vue.createElementVNode(
              "b",
              _hoisted_4$2,
              vue.toDisplayString(b.value.daily.pct) + "%",
              1
              /* TEXT */
            ),
            _cache[4] || (_cache[4] = vue.createTextVNode(" of what a shop cost. ")),
            b.value.daily.min !== b.value.daily.max ? (vue.openBlock(), vue.createElementBlock(
              vue.Fragment,
              { key: 0 },
              [
                _cache[0] || (_cache[0] = vue.createTextVNode("The rate changes every day, between ")),
                vue.createElementVNode(
                  "span",
                  _hoisted_5$2,
                  vue.toDisplayString(b.value.daily.min) + "%",
                  1
                  /* TEXT */
                ),
                _cache[1] || (_cache[1] = vue.createTextVNode(" and ")),
                vue.createElementVNode(
                  "span",
                  _hoisted_6$1,
                  vue.toDisplayString(b.value.daily.max) + "%",
                  1
                  /* TEXT */
                ),
                _cache[2] || (_cache[2] = vue.createTextVNode("."))
              ],
              64
              /* STABLE_FRAGMENT */
            )) : vue.createCommentVNode("v-if", true),
            _cache[5] || (_cache[5] = vue.createTextVNode(" Everything in the shop goes with it: stock, sold items, staff and the ledger."))
          ])) : (vue.openBlock(), vue.createElementBlock(
            "p",
            _hoisted_7$1,
            "The bank will buy your shop. Ask, and it takes about " + vue.toDisplayString(b.value.waitHours) + " " + vue.toDisplayString(b.value.waitHours === 1 ? "hour" : "hours") + " to look it over. Its offer stays open " + vue.toDisplayString(vue.unref(days)(b.value.offerDays)) + ". Everything in the shop goes with it: stock, sold items, staff and the ledger.",
            1
            /* TEXT */
          )),
          vue.createElementVNode("div", _hoisted_8$1, [
            (vue.openBlock(true), vue.createElementBlock(
              vue.Fragment,
              null,
              vue.renderList(b.value.shops, (s) => {
                return vue.openBlock(), vue.createElementBlock("div", {
                  key: s.id,
                  class: vue.normalizeClass(["bk-note pg-box", { "is-bad": s.state === "repo" || s.state === "pledged" }]),
                  "data-shop": s.id
                }, [
                  vue.createElementVNode("div", _hoisted_10$1, [
                    vue.createElementVNode(
                      "b",
                      null,
                      vue.toDisplayString(s.name),
                      1
                      /* TEXT */
                    ),
                    s.state === "ready" ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                      key: 0,
                      variant: "success"
                    }, {
                      default: vue.withCtx(() => _cache[6] || (_cache[6] = [
                        vue.createTextVNode("Offer ready")
                      ])),
                      _: 1
                      /* STABLE */
                    })) : s.state === "waiting" ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                      key: 1,
                      variant: "warning"
                    }, {
                      default: vue.withCtx(() => _cache[7] || (_cache[7] = [
                        vue.createTextVNode("Being looked over")
                      ])),
                      _: 1
                      /* STABLE */
                    })) : s.state === "pledged" ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                      key: 2,
                      variant: "danger"
                    }, {
                      default: vue.withCtx(() => _cache[8] || (_cache[8] = [
                        vue.createTextVNode("Put up against a loan")
                      ])),
                      _: 1
                      /* STABLE */
                    })) : s.state === "repo" ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                      key: 3,
                      variant: "danger"
                    }, {
                      default: vue.withCtx(() => _cache[9] || (_cache[9] = [
                        vue.createTextVNode("Repossessed")
                      ])),
                      _: 1
                      /* STABLE */
                    })) : vue.createCommentVNode("v-if", true)
                  ]),
                  s.state === "none" ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 0 },
                    [
                      _cache[11] || (_cache[11] = vue.createElementVNode(
                        "div",
                        { class: "bk-line" },
                        "The bank has not looked at this shop.",
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode("div", _hoisted_11$1, [
                        vue.createVNode(_component_PgButton, {
                          "data-act": "shop-ask",
                          onClick: ($event) => vue.unref(post)("shopAsk", { shopId: s.id })
                        }, {
                          default: vue.withCtx(() => _cache[10] || (_cache[10] = [
                            vue.createTextVNode("Ask for an offer")
                          ])),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : s.state === "waiting" ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 1 },
                    [
                      vue.createElementVNode("div", _hoisted_12, [
                        _cache[12] || (_cache[12] = vue.createTextVNode("The bank's offer will be ready in about ")),
                        vue.createElementVNode(
                          "span",
                          _hoisted_13,
                          vue.toDisplayString(s.hours),
                          1
                          /* TEXT */
                        ),
                        vue.createTextVNode(
                          " " + vue.toDisplayString(s.hours === 1 ? "hour" : "hours") + ".",
                          1
                          /* TEXT */
                        )
                      ]),
                      vue.createElementVNode("div", _hoisted_14, [
                        vue.createVNode(_component_PgButton, {
                          "data-act": "shop-cancel",
                          onClick: ($event) => vue.unref(post)("shopDecline", { offerId: s.offerId })
                        }, {
                          default: vue.withCtx(() => _cache[13] || (_cache[13] = [
                            vue.createTextVNode("Never mind")
                          ])),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : s.state === "ready" ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 2 },
                    [
                      vue.createElementVNode("div", _hoisted_15, [
                        vue.createElementVNode("div", null, [
                          vue.createElementVNode(
                            "span",
                            null,
                            "The price paid, less " + vue.toDisplayString(b.value.earlyCut) + "%",
                            1
                            /* TEXT */
                          ),
                          vue.createElementVNode(
                            "b",
                            _hoisted_16,
                            vue.toDisplayString(vue.unref(money)(s.base)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", null, [
                          vue.createElementVNode("span", null, [
                            _cache[14] || (_cache[14] = vue.createTextVNode("Its sales ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_17,
                              vue.toDisplayString(salesNote(s)),
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode(
                            "b",
                            _hoisted_18,
                            vue.toDisplayString(vue.unref(money)(s.sales)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", null, [
                          vue.createElementVNode("span", null, [
                            _cache[15] || (_cache[15] = vue.createTextVNode("Stock left in it ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_19,
                              vue.toDisplayString(b.value.stockPercent) + "% of store prices, as it stands now",
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode(
                            "b",
                            _hoisted_20,
                            vue.toDisplayString(vue.unref(money)(s.stock)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", null, [
                          _cache[16] || (_cache[16] = vue.createElementVNode(
                            "span",
                            null,
                            [
                              vue.createTextVNode("Cash in its ledger "),
                              vue.createElementVNode("span", { class: "pg-muted" }, "as it stands now")
                            ],
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode(
                            "b",
                            _hoisted_21,
                            vue.toDisplayString(vue.unref(money)(s.ledger)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", _hoisted_22, [
                          _cache[17] || (_cache[17] = vue.createElementVNode(
                            "span",
                            null,
                            "The bank pays",
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode(
                            "b",
                            _hoisted_23,
                            vue.toDisplayString(vue.unref(money)(s.total)),
                            1
                            /* TEXT */
                          )
                        ])
                      ]),
                      vue.createElementVNode(
                        "div",
                        _hoisted_24,
                        "Paid into your account at this branch. The offer lapses in " + vue.toDisplayString(vue.unref(days)(s.daysLeft)) + ". This cannot be undone.",
                        1
                        /* TEXT */
                      ),
                      vue.createElementVNode("div", _hoisted_25, [
                        vue.createVNode(_sfc_main$f, {
                          variant: "primary",
                          "data-act": "shop-accept",
                          onConfirm: ($event) => vue.unref(post)("shopAccept", { offerId: s.offerId })
                        }, {
                          default: vue.withCtx(() => [
                            _cache[18] || (_cache[18] = vue.createTextVNode("Sell for ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_26,
                              vue.toDisplayString(vue.unref(money)(s.total)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onConfirm"]),
                        vue.createVNode(_component_PgButton, {
                          "data-act": "shop-decline",
                          onClick: ($event) => vue.unref(post)("shopDecline", { offerId: s.offerId })
                        }, {
                          default: vue.withCtx(() => _cache[19] || (_cache[19] = [
                            vue.createTextVNode("Turn it down")
                          ])),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onClick"])
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : s.state === "today" ? (vue.openBlock(), vue.createElementBlock(
                    vue.Fragment,
                    { key: 3 },
                    [
                      vue.createElementVNode("div", _hoisted_27, [
                        vue.createElementVNode("div", null, [
                          vue.createElementVNode("span", null, [
                            _cache[20] || (_cache[20] = vue.createTextVNode("Today's rate ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_28,
                              vue.toDisplayString(b.value.daily.pct) + "% of the " + vue.toDisplayString(vue.unref(money)(s.cost)) + " it cost",
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode(
                            "b",
                            _hoisted_29,
                            vue.toDisplayString(vue.unref(money)(s.base)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", null, [
                          vue.createElementVNode("span", null, [
                            _cache[21] || (_cache[21] = vue.createTextVNode("Stock left in it ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_30,
                              vue.toDisplayString(b.value.stockPercent) + "% of store prices",
                              1
                              /* TEXT */
                            )
                          ]),
                          vue.createElementVNode(
                            "b",
                            _hoisted_31,
                            vue.toDisplayString(vue.unref(money)(s.stock)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", null, [
                          _cache[22] || (_cache[22] = vue.createElementVNode(
                            "span",
                            null,
                            "Cash in its ledger",
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode(
                            "b",
                            _hoisted_32,
                            vue.toDisplayString(vue.unref(money)(s.ledger)),
                            1
                            /* TEXT */
                          )
                        ]),
                        vue.createElementVNode("div", _hoisted_33, [
                          _cache[23] || (_cache[23] = vue.createElementVNode(
                            "span",
                            null,
                            "The government pays",
                            -1
                            /* HOISTED */
                          )),
                          vue.createElementVNode(
                            "b",
                            _hoisted_34,
                            vue.toDisplayString(vue.unref(money)(s.total)),
                            1
                            /* TEXT */
                          )
                        ])
                      ]),
                      _cache[25] || (_cache[25] = vue.createElementVNode(
                        "div",
                        { class: "bk-line" },
                        "Paid into your account at this branch. This cannot be undone.",
                        -1
                        /* HOISTED */
                      )),
                      vue.createElementVNode("div", _hoisted_35, [
                        vue.createVNode(_sfc_main$f, {
                          variant: "primary",
                          "data-act": "shop-sell",
                          onConfirm: ($event) => vue.unref(post)("shopSell", { shopId: s.id, pct: b.value.daily.pct })
                        }, {
                          default: vue.withCtx(() => [
                            _cache[24] || (_cache[24] = vue.createTextVNode("Sell for ")),
                            vue.createElementVNode(
                              "span",
                              _hoisted_36,
                              vue.toDisplayString(vue.unref(money)(s.total)),
                              1
                              /* TEXT */
                            )
                          ]),
                          _: 2
                          /* DYNAMIC */
                        }, 1032, ["onConfirm"])
                      ])
                    ],
                    64
                    /* STABLE_FRAGMENT */
                  )) : s.state === "noprice" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_37, "The government has no price for this shop.")) : s.state === "pledged" ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_38, "Pay the loan off first, then it can be sold.")) : (vue.openBlock(), vue.createElementBlock("div", _hoisted_39, "The shop has been repossessed. It is not yours to sell just now."))
                ], 10, _hoisted_9$1);
              }),
              128
              /* KEYED_FRAGMENT */
            )),
            !b.value.shops.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 0 }, {
              default: vue.withCtx(() => _cache[26] || (_cache[26] = [
                vue.createTextVNode("You do not own a shop.")
              ])),
              _: 1
              /* STABLE */
            })) : vue.createCommentVNode("v-if", true)
          ])
        ]);
      };
    }
  };
  const _hoisted_1$2 = { class: "bk-col" };
  const _hoisted_2$1 = {
    key: 0,
    class: "pg-label"
  };
  const _hoisted_3$1 = { class: "pg-text" };
  const _hoisted_4$1 = {
    key: 0,
    "data-things-left": ""
  };
  const _hoisted_5$1 = { class: "pg-label bk-sell-kind" };
  const _hoisted_6 = ["data-thing"];
  const _hoisted_7 = { class: "bk-sell-what" };
  const _hoisted_8 = { class: "bk-line" };
  const _hoisted_9 = { class: "pg-num" };
  const _hoisted_10 = {
    key: 2,
    class: "pg-num pg-muted"
  };
  const _hoisted_11 = { class: "pg-num" };
  const _sfc_main$2 = {
    __name: "SellThings",
    props: { heading: Boolean },
    setup(__props) {
      const t = vue.computed(() => S.data.things || null);
      const full = vue.computed(() => t.value && t.value.perDay > 0 && t.value.left < 1);
      const groups = vue.computed(() => {
        const out = [], by = {};
        for (const it of t.value && t.value.items || []) {
          if (!by[it.label]) out.push(by[it.label] = { label: it.label, items: [] });
          by[it.label].items.push(it);
        }
        return out;
      });
      const kind = (it) => it.what && it.what !== it.name && !/^\d+$/.test(it.what) ? nice(it.what) : "";
      const sell = (it) => post("thingSell", { typeId: it.typeId, itemId: it.itemId, price: it.price });
      return (_ctx, _cache) => {
        const _component_PgPill = vue.resolveComponent("PgPill");
        const _component_PgEmpty = vue.resolveComponent("PgEmpty");
        return vue.openBlock(), vue.createElementBlock("section", _hoisted_1$2, [
          __props.heading ? (vue.openBlock(), vue.createElementBlock("h2", _hoisted_2$1, "Your property")) : vue.createCommentVNode("v-if", true),
          vue.createElementVNode("p", _hoisted_3$1, [
            _cache[0] || (_cache[0] = vue.createTextVNode("The government buys what you own outright. No loan, nothing to pay back, and no getting it back. The money goes into your account at this branch. ")),
            t.value && t.value.perDay > 0 ? (vue.openBlock(), vue.createElementBlock(
              "span",
              _hoisted_4$1,
              vue.toDisplayString(full.value ? `You have sold ${vue.unref(plural)(t.value.perDay, "thing")} in the last day. Come back tomorrow.` : `You can sell ${t.value.left} more today.`),
              1
              /* TEXT */
            )) : vue.createCommentVNode("v-if", true)
          ]),
          (vue.openBlock(true), vue.createElementBlock(
            vue.Fragment,
            null,
            vue.renderList(groups.value, (g) => {
              return vue.openBlock(), vue.createElementBlock("div", {
                key: g.label,
                class: "pg-stack"
              }, [
                vue.createElementVNode(
                  "h3",
                  _hoisted_5$1,
                  vue.toDisplayString(g.label),
                  1
                  /* TEXT */
                ),
                (vue.openBlock(true), vue.createElementBlock(
                  vue.Fragment,
                  null,
                  vue.renderList(g.items, (it) => {
                    return vue.openBlock(), vue.createElementBlock("div", {
                      key: it.typeId + ":" + it.itemId,
                      class: "bk-sell pg-box",
                      "data-thing": it.typeId + ":" + it.itemId
                    }, [
                      vue.createElementVNode("div", _hoisted_7, [
                        vue.createElementVNode(
                          "b",
                          null,
                          vue.toDisplayString(it.name === it.what ? vue.unref(nice)(it.name) : it.name),
                          1
                          /* TEXT */
                        ),
                        vue.createElementVNode("span", _hoisted_8, [
                          kind(it) ? (vue.openBlock(), vue.createElementBlock(
                            vue.Fragment,
                            { key: 0 },
                            [
                              vue.createTextVNode(
                                vue.toDisplayString(kind(it)) + ". ",
                                1
                                /* TEXT */
                              )
                            ],
                            64
                            /* STABLE_FRAGMENT */
                          )) : vue.createCommentVNode("v-if", true),
                          _cache[1] || (_cache[1] = vue.createTextVNode("Worth ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_9,
                            vue.toDisplayString(vue.unref(money)(it.value)),
                            1
                            /* TEXT */
                          )
                        ])
                      ]),
                      it.state === "pledged" ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                        key: 0,
                        variant: "danger"
                      }, {
                        default: vue.withCtx(() => _cache[2] || (_cache[2] = [
                          vue.createTextVNode("Put up against a loan")
                        ])),
                        _: 1
                        /* STABLE */
                      })) : it.state === "soon" ? (vue.openBlock(), vue.createBlock(_component_PgPill, {
                        key: 1,
                        variant: "warning"
                      }, {
                        default: vue.withCtx(() => _cache[3] || (_cache[3] = [
                          vue.createTextVNode("Bought from you lately")
                        ])),
                        _: 1
                        /* STABLE */
                      })) : full.value ? (vue.openBlock(), vue.createElementBlock(
                        "span",
                        _hoisted_10,
                        vue.toDisplayString(vue.unref(money)(it.price)),
                        1
                        /* TEXT */
                      )) : (vue.openBlock(), vue.createBlock(_sfc_main$f, {
                        key: 3,
                        variant: "primary",
                        "data-act": "thing-sell",
                        onConfirm: ($event) => sell(it)
                      }, {
                        default: vue.withCtx(() => [
                          _cache[4] || (_cache[4] = vue.createTextVNode("Sell for ")),
                          vue.createElementVNode(
                            "span",
                            _hoisted_11,
                            vue.toDisplayString(vue.unref(money)(it.price)),
                            1
                            /* TEXT */
                          )
                        ]),
                        _: 2
                        /* DYNAMIC */
                      }, 1032, ["onConfirm"]))
                    ], 8, _hoisted_6);
                  }),
                  128
                  /* KEYED_FRAGMENT */
                ))
              ]);
            }),
            128
            /* KEYED_FRAGMENT */
          )),
          t.value && !groups.value.length ? (vue.openBlock(), vue.createBlock(_component_PgEmpty, { key: 1 }, {
            default: vue.withCtx(() => _cache[5] || (_cache[5] = [
              vue.createTextVNode("You own nothing the government buys.")
            ])),
            _: 1
            /* STABLE */
          })) : vue.createCommentVNode("v-if", true)
        ]);
      };
    }
  };
  const _hoisted_1$1 = { class: "bk-page" };
  const _sfc_main$1 = {
    __name: "Sell",
    setup(__props) {
      const shops = vue.computed(() => !!(S.data.buyback && S.data.buyback.shops.length));
      const things = vue.computed(() => !!(S.data.modules || {}).sellThings);
      return (_ctx, _cache) => {
        return vue.openBlock(), vue.createElementBlock("div", _hoisted_1$1, [
          vue.createElementVNode(
            "div",
            {
              class: vue.normalizeClass({ "bk-cols": shops.value && things.value })
            },
            [
              shops.value ? (vue.openBlock(), vue.createBlock(_sfc_main$3, {
                key: 0,
                heading: things.value
              }, null, 8, ["heading"])) : vue.createCommentVNode("v-if", true),
              things.value ? (vue.openBlock(), vue.createBlock(_sfc_main$2, {
                key: 1,
                heading: shops.value
              }, null, 8, ["heading"])) : vue.createCommentVNode("v-if", true)
            ],
            2
            /* CLASS */
          )
        ]);
      };
    }
  };
  const _hoisted_1 = {
    key: 0,
    class: "pg-panel bk-loading"
  };
  const _hoisted_2 = {
    key: 0,
    class: "bk-holder pg-muted"
  };
  const _hoisted_3 = { class: "bk-cash" };
  const _hoisted_4 = {
    class: "pg-price",
    "data-cash": ""
  };
  const _hoisted_5 = { class: "bk-foot" };
  const _sfc_main = {
    __name: "App",
    setup(__props) {
      const tabs = vue.computed(() => {
        const d = S.data || {}, m = d.modules || {}, r = d.roles || {};
        return [
          { value: "counter", label: "Counter" },
          { value: "wires", label: "Wires" },
          { value: "history", label: "Statement" },
          d.jobAccounts && d.jobAccounts.length && { value: "jobs", label: "Job Accounts" },
          m.safebox && { value: "safebox", label: "Safe Box" },
          m.loans && { value: "loans", label: "Loans" },
          (m.sellThings || d.buyback && d.buyback.shops.length) && { value: "sell", label: m.sellThings ? "Sell" : "Sell a Shop" },
          m.staffLoans && r.banker && { value: "desk", label: "Loans Desk" },
          m.loans && r.records && { value: "records", label: "Records" },
          r.manager && { value: "admin", label: "Customer Accounts" },
          r.treasurer && { value: "treasury", label: "Treasury" },
          m.loans && r.admin && { value: "collateral", label: "Collateral" }
        ].filter(Boolean);
      });
      const has = (t) => tabs.value.some((x) => x.value === t);
      vue.watch(() => S.tab, (t) => {
        if (t === "desk") post("desk");
        if (t === "sell" && (S.data.modules || {}).sellThings) post("things");
        if (t === "collateral") post("colTypes");
      });
      function shut() {
        S.open = false;
        S.loading = false;
        S.data = null;
        S.la = null;
      }
      ui.onMessage({
        loading() {
          S.open = true;
          S.loading = true;
          S.data = null;
          S.la = null;
        },
        close: shut,
        open(m) {
          S.data = m;
          S.branch = m.branch;
          S.currency = m.currency || "$";
          S.credit = m.credit || null;
          S.la = null;
          S.applyNote = APPLY_NOTE;
          S.canSeize = false;
          S.tab = "counter";
          S.seq += 1;
          S.loading = false;
          S.open = true;
          moneyMoved(true);
        },
        accounts(m) {
          if (!S.data) return;
          if (m.cash !== void 0) S.data.cash = m.cash;
          if (m.accounts) S.data.accounts = m.accounts;
          if (m.held) S.data.held = m.held;
          if (m.frozen !== void 0) S.data.frozen = m.frozen;
          S.data.wires = m.wires || [];
          moneyMoved(false);
        },
        jobAccounts(m) {
          if (!S.data) return;
          S.data.jobAccounts = m.jobAccounts || [];
          if (S.tab === "jobs" && !S.data.jobAccounts.length) S.tab = "counter";
          moneyMoved(false);
        },
        safebox(m) {
          if (S.data && S.data.safebox) S.data.safebox.slots = m.slots;
        },
        loans(m) {
          if (S.data) S.data.loans = m.loans || [];
          if (S.data && m.liens) S.data.liens = m.liens;
          if (m.credit) S.credit = m.credit;
        },
        buyback(m) {
          if (!S.data) return;
          S.data.buyback = m.buyback;
          if (S.tab === "sell" && !has("sell")) S.tab = "counter";
        },
        things(m) {
          if (S.data) S.data.things = m.things || null;
        },
        loanOptions(m) {
          const o = m.options || {};
          if (o.credit) S.credit = o.credit;
          S.applyNote = APPLY_NOTE;
          if (!o.enabled) return;
          if (o.openLoans >= o.maxLoans) {
            S.applyNote = "You already hold as many loans as the bank allows. Pay one off first.";
            return;
          }
          S.la = { o };
        },
        loanApplied() {
          if (!S.la) toast("The loan is in your account.", true);
        },
        notice(m) {
          toast(m.text, true);
        },
        error(m) {
          if (!S.la) toast(m.text);
        }
        // with the application open, it answers there
      });
      ui.onKey("Escape", () => {
        if (!S.open || S.la) return;
        post("close");
      });
      return (_ctx, _cache) => {
        const _component_PgTabs = vue.resolveComponent("PgTabs");
        const _component_PgWindow = vue.resolveComponent("PgWindow");
        const _component_PgScreen = vue.resolveComponent("PgScreen");
        return vue.openBlock(), vue.createBlock(_component_PgScreen, {
          show: vue.unref(S).open
        }, {
          default: vue.withCtx(() => [
            vue.unref(S).loading || !vue.unref(S).data ? (vue.openBlock(), vue.createElementBlock("div", _hoisted_1, _cache[2] || (_cache[2] = [
              vue.createElementVNode(
                "span",
                { class: "pg-label" },
                "One moment…",
                -1
                /* HOISTED */
              )
            ]))) : (vue.openBlock(), vue.createBlock(_component_PgWindow, {
              key: 1,
              class: "bk-window",
              title: vue.unref(S).data.label,
              width: "76rem",
              height: "48rem",
              onClose: _cache[1] || (_cache[1] = ($event) => vue.unref(post)("close"))
            }, {
              head: vue.withCtx(() => [
                vue.unref(S).data.player && vue.unref(S).data.player.name ? (vue.openBlock(), vue.createElementBlock(
                  "span",
                  _hoisted_2,
                  "Account holder: " + vue.toDisplayString(vue.unref(S).data.player.name),
                  1
                  /* TEXT */
                )) : vue.createCommentVNode("v-if", true),
                vue.createElementVNode("span", _hoisted_3, [
                  _cache[3] || (_cache[3] = vue.createElementVNode(
                    "span",
                    { class: "pg-label" },
                    "On your person",
                    -1
                    /* HOISTED */
                  )),
                  vue.createElementVNode(
                    "b",
                    _hoisted_4,
                    vue.toDisplayString(vue.unref(money)(vue.unref(S).data.cash)),
                    1
                    /* TEXT */
                  )
                ])
              ]),
              default: vue.withCtx(() => [
                vue.createVNode(_component_PgTabs, {
                  modelValue: vue.unref(S).tab,
                  "onUpdate:modelValue": _cache[0] || (_cache[0] = ($event) => vue.unref(S).tab = $event),
                  tabs: tabs.value
                }, null, 8, ["modelValue", "tabs"]),
                (vue.openBlock(), vue.createElementBlock("div", {
                  key: vue.unref(S).seq,
                  class: "bk-pages pg-grow"
                }, [
                  vue.withDirectives(vue.createVNode(
                    _sfc_main$j,
                    null,
                    null,
                    512
                    /* NEED_PATCH */
                  ), [
                    [vue.vShow, vue.unref(S).tab === "counter"]
                  ]),
                  vue.withDirectives(vue.createVNode(
                    _sfc_main$i,
                    null,
                    null,
                    512
                    /* NEED_PATCH */
                  ), [
                    [vue.vShow, vue.unref(S).tab === "wires"]
                  ]),
                  vue.withDirectives(vue.createVNode(
                    _sfc_main$h,
                    null,
                    null,
                    512
                    /* NEED_PATCH */
                  ), [
                    [vue.vShow, vue.unref(S).tab === "history"]
                  ]),
                  has("jobs") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$8,
                    { key: 0 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "jobs"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("safebox") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$g,
                    { key: 1 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "safebox"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("loans") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$c,
                    { key: 2 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "loans"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("sell") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$1,
                    { key: 3 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "sell"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("desk") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$a,
                    { key: 4 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "desk"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("records") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$4,
                    { key: 5 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "records"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("admin") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$9,
                    { key: 6 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "admin"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("treasury") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$7,
                    { key: 7 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "treasury"]
                  ]) : vue.createCommentVNode("v-if", true),
                  has("collateral") ? vue.withDirectives((vue.openBlock(), vue.createBlock(
                    _sfc_main$5,
                    { key: 8 },
                    null,
                    512
                    /* NEED_PATCH */
                  )), [
                    [vue.vShow, vue.unref(S).tab === "collateral"]
                  ]) : vue.createCommentVNode("v-if", true)
                ])),
                vue.createElementVNode("footer", _hoisted_5, [
                  vue.createElementVNode(
                    "span",
                    {
                      class: vue.normalizeClass(["bk-toast", { "is-on": vue.unref(S).toast.on, "is-ok": vue.unref(S).toast.ok }]),
                      "data-toast": ""
                    },
                    vue.toDisplayString(vue.unref(S).toast.text),
                    3
                    /* TEXT, CLASS */
                  ),
                  _cache[4] || (_cache[4] = vue.createElementVNode(
                    "span",
                    { class: "pg-muted bk-small" },
                    "Poggy Banking",
                    -1
                    /* HOISTED */
                  ))
                ])
              ]),
              _: 1
              /* STABLE */
            }, 8, ["title"])),
            vue.unref(S).la && vue.unref(S).data ? (vue.openBlock(), vue.createBlock(_sfc_main$b, {
              key: "la" + vue.unref(S).seq
            })) : vue.createCommentVNode("v-if", true)
          ]),
          _: 1
          /* STABLE */
        }, 8, ["show"]);
      };
    }
  };
  ui.mount(_sfc_main);
})(PoggyUI, Vue);
