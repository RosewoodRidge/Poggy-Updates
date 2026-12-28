/* ============================================================================
   poggy_markets — Store Manager NUI Script (Vanilla JS)
   ============================================================================ */

(function () {
    'use strict';

    /* ========================================================================
       WEAPON NICE NAMES
       ======================================================================== */
    var WEAPON_LABELS = {
        'WEAPON_LASSO': 'Lasso', 'WEAPON_LASSO_REINFORCED': 'Reinforced Lasso',
        'WEAPON_MELEE_KNIFE': 'Knife', 'WEAPON_MELEE_KNIFE_RUSTIC': 'Knife Rustic',
        'WEAPON_MELEE_KNIFE_HORROR': 'Knife Horror', 'WEAPON_MELEE_KNIFE_CIVIL_WAR': 'Knife Civil War',
        'WEAPON_MELEE_KNIFE_JAWBONE': 'Knife Jawbone', 'WEAPON_MELEE_KNIFE_MINER': 'Knife Miner',
        'WEAPON_MELEE_KNIFE_VAMPIRE': 'Knife Vampire', 'WEAPON_MELEE_CLEAVER': 'Cleaver',
        'WEAPON_MELEE_HATCHET': 'Hatchet', 'WEAPON_MELEE_HATCHET_DOUBLE_BIT': 'Hatchet Double Bit',
        'WEAPON_MELEE_HATCHET_HEWING': 'Hatchet Hewing', 'WEAPON_MELEE_HATCHET_HUNTER': 'Hatchet Hunter',
        'WEAPON_MELEE_HATCHET_VIKING': 'Hatchet Viking', 'WEAPON_THROWN_TOMAHAWK': 'Tomahawk',
        'WEAPON_THROWN_TOMAHAWK_ANCIENT': 'Tomahawk Ancient', 'WEAPON_THROWN_THROWING_KNIVES': 'Throwing Knives',
        'WEAPON_MELEE_MACHETE': 'Machete', 'WEAPON_BOW': 'Bow',
        'WEAPON_PISTOL_SEMIAUTO': 'Pistol Semi-Auto', 'WEAPON_PISTOL_MAUSER': 'Pistol Mauser',
        'WEAPON_PISTOL_VOLCANIC': 'Pistol Volcanic', 'WEAPON_PISTOL_M1899': 'Pistol M1899',
        'WEAPON_REVOLVER_SCHOFIELD': 'Revolver Schofield', 'WEAPON_REVOLVER_NAVY': 'Revolver Navy',
        'WEAPON_REVOLVER_NAVY_CROSSOVER': 'Revolver Navy Crossover', 'WEAPON_REVOLVER_LEMAT': 'Revolver Lemat',
        'WEAPON_REVOLVER_DOUBLEACTION': 'Revolver Double Action', 'WEAPON_REVOLVER_CATTLEMAN': 'Revolver Cattleman',
        'WEAPON_REVOLVER_CATTLEMAN_MEXICAN': 'Revolver Cattleman Mexican',
        'WEAPON_RIFLE_VARMINT': 'Varmint Rifle', 'WEAPON_REPEATER_WINCHESTER': 'Winchester Repeater',
        'WEAPON_REPEATER_HENRY': 'Henry Repeater', 'WEAPON_REPEATER_EVANS': 'Evans Repeater',
        'WEAPON_REPEATER_CARBINE': 'Carbine Repeater', 'WEAPON_SNIPERRIFLE_ROLLINGBLOCK': 'Rolling Block Rifle',
        'WEAPON_SNIPERRIFLE_CARCANO': 'Carcano Rifle', 'WEAPON_RIFLE_SPRINGFIELD': 'Springfield Rifle',
        'WEAPON_RIFLE_ELEPHANT': 'Elephant Rifle', 'WEAPON_RIFLE_BOLTACTION': 'Bolt Action Rifle',
        'WEAPON_SHOTGUN_SEMIAUTO': 'Semi-Auto Shotgun', 'WEAPON_SHOTGUN_SAWEDOFF': 'Sawed-Off Shotgun',
        'WEAPON_SHOTGUN_REPEATING': 'Repeating Shotgun',
        'WEAPON_SHOTGUN_DOUBLEBARREL_EXOTIC': 'Double Barrel Exotic Shotgun',
        'WEAPON_SHOTGUN_PUMP': 'Pump Shotgun', 'WEAPON_SHOTGUN_DOUBLEBARREL': 'Double Barrel Shotgun',
        'WEAPON_KIT_CAMERA': 'Camera', 'WEAPON_KIT_BINOCULARS_IMPROVED': 'Improved Binoculars',
        'WEAPON_MELEE_KNIFE_TRADER': 'Knife Trader', 'WEAPON_KIT_BINOCULARS': 'Binoculars',
        'WEAPON_KIT_CAMERA_ADVANCED': 'Advanced Camera', 'WEAPON_MELEE_LANTERN': 'Lantern',
        'WEAPON_MELEE_DAVY_LANTERN': 'Davy Lantern', 'WEAPON_MELEE_LANTERN_HALLOWEEN': 'Halloween Lantern',
        'WEAPON_THROWN_POISONBOTTLE': 'Poison Bottle', 'WEAPON_KIT_METAL_DETECTOR': 'Metal Detector',
        'WEAPON_THROWN_DYNAMITE': 'Dynamite', 'WEAPON_THROWN_MOLOTOV': 'Molotov',
        'WEAPON_BOW_IMPROVED': 'Improved Bow', 'WEAPON_MELEE_MACHETE_COLLECTOR': 'Machete Collector',
        'WEAPON_MELEE_LANTERN_ELECTRIC': 'Electric Lantern', 'WEAPON_MELEE_TORCH': 'Torch',
        'WEAPON_MOONSHINEJUG_MP': 'Moonshine Jug', 'WEAPON_THROWN_BOLAS': 'Bolas',
        'WEAPON_THROWN_BOLAS_HAWKMOTH': 'Bolas Hawkmoth', 'WEAPON_THROWN_BOLAS_IRONSPIKED': 'Bolas Ironspiked',
        'WEAPON_THROWN_BOLAS_INTERTWINED': 'Bolas Intertwined', 'WEAPON_FISHINGROD': 'Fishing Rod',
        'WEAPON_MACHETE_HORROR': 'Machete Horror', 'WEAPON_MELEE_HAMMER': 'Hammer',
        'WEAPON_REVOLVER_DOUBLEACTION_GAMBLER': 'High Roller Double-Action Revolver'
    };

    function niceLabel(itemname, itemlabel) {
        if (itemname && WEAPON_LABELS[itemname.toUpperCase()]) return WEAPON_LABELS[itemname.toUpperCase()];
        return itemlabel || itemname || '';
    }

    /* ========================================================================
       STATE
       ======================================================================== */

    var State = {
        visible: false,
        shopId: 0,
        shopName: '',
        ledger: 0,
        slots: 0,
        blip: 1,
        blipSprite: '',
        isSociety: false,
        isAdmin: false,
        role: 'owner',
        isDbOwner: false,
        upgradeCost: 0.75,
        moveCost: 750,
        allowWebhooks: true,

        // Inventory (current stock)
        inventory: [],
        invSearch: '',

        // Personal inventory (player's own items)
        personalItems: [],
        personalInvSearch: '',

        // Buy list
        buyList: [],
        itemList: [],       // every item on the server: { name, label }, by label
        buylistSearch: '',
        buylistSelected: null,

        // Sold items / storage
        soldItems: [],
        storageInvSearch: '',

        // Analytics / transactions
        transactions: [],   // the ledger tab's list, as filtered
        recent: [],         // the newest few, for the dashboard
        topSellers: [],
        topRevenue: [],
        revenueChart: [],
        dashStats: {},

        // Ledger filters
        ledgerFilterType: 'all',
        ledgerFilterRange: 'all',

        // Employee management
        employeeData: {},      // { directEmployees, jobEmployees, onlinePlayers }
        empSearch: '',
        empSelectedPlayer: null,

        // Price help and working the tables (1.19.0)
        priceHelp: null,       // what the NPC stores ask and pay, and what to suggest
        lastPrices: {},        // item (lower case) -> what the shop last sold it for
        soldLately: [],        // { name, label } sold in the last two weeks
        text: {},              // words from translations.lua
        typed: {},             // see typed()
        sent: {},              // see settle()
        tab: 'dashboard',
    };

    /* ========================================================================
       ROLE PERMISSIONS (mirrors server-side Config.ROLE_PERMISSIONS)
       ======================================================================== */
    var ROLE_PERMISSIONS = {
        employee: {
            viewDashboard: true, viewInventory: true, depositItems: true,
            setPrices: false, removeStock: false, manageBuyList: false,
            viewLedger: true, depositLedger: true, withdrawLedger: false,
            viewAnalytics: true, viewTransactions: true, viewSoldItems: true,
            changeSettings: false,
        },
        manager: {
            viewDashboard: true, viewInventory: true, depositItems: true,
            setPrices: true, removeStock: true, manageBuyList: true,
            viewLedger: true, depositLedger: true, withdrawLedger: true,
            viewAnalytics: true, viewTransactions: true, viewSoldItems: true,
            changeSettings: false,
        },
        owner: {
            viewDashboard: true, viewInventory: true, depositItems: true,
            setPrices: true, removeStock: true, manageBuyList: true,
            viewLedger: true, depositLedger: true, withdrawLedger: true,
            viewAnalytics: true, viewTransactions: true, viewSoldItems: true,
            changeSettings: true,
        },
    };

    function hasPermission(perm) {
        // What the server said this role may do, when it said; the table
        // above only covers a message without it.
        var rp = State.permissions || ROLE_PERMISSIONS[State.role];
        return rp ? (rp[perm] === true) : false;
    }

    /* ========================================================================
       HELPERS
       ======================================================================== */

    function sendNUI(event, data) {
        return fetch(`https://${GetParentResourceName()}/${event}`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data || {})
        })
        .then(function (resp) { return resp.json(); })
        .catch(function () { return {}; });
    }

    function fmt(amount) {
        if (amount === null || amount === undefined) return '$0.00';
        return '$' + parseFloat(amount).toFixed(2);
    }

    /* Item icon URL prefix, sent by the client from poggy_core's inv.imageBase
       with open / custOpen.  The default only covers a message without it. */
    var IMG_BASE = 'nui://vorp_inventory/html/img/items/';

    function itemImgTag(itemName) {
        if (!itemName) return '';
        var src = IMG_BASE + encodeURIComponent(itemName) + '.png';
        return '<img class="item-img-sm" src="' + src + '" onerror="this.style.display=\'none\'" alt="">';
    }

    function escapeHtml(str) {
        if (!str) return '';
        var div = document.createElement('div');
        div.textContent = str;
        // Quotes too: this also goes into attributes, and names have them.
        return div.innerHTML.replace(/"/g, '&quot;').replace(/'/g, '&#39;');
    }

    function $(sel) { return document.querySelector(sel); }
    function $$(sel) { return document.querySelectorAll(sel); }

    function parseTimestamp(v) {
        var n = parseFloat(v);
        if (!isNaN(n) && isFinite(n) && n > 1e8) {
            return new Date(n >= 1e12 ? n : n * 1000);
        }
        var s = String(v);
        return new Date(s.replace(' ', 'T') + (s.indexOf('Z') === -1 ? 'Z' : ''));
    }

    function formatDate(dateStr) {
        if (!dateStr) return '—';
        var d = parseTimestamp(dateStr);
        if (isNaN(d.getTime())) return String(dateStr);
        var months = ['January','February','March','April','May','June','July','August','September','October','November','December'];
        var day = d.getDate();
        var suffix = 'th';
        if (day % 10 === 1 && day !== 11) suffix = 'st';
        else if (day % 10 === 2 && day !== 12) suffix = 'nd';
        else if (day % 10 === 3 && day !== 13) suffix = 'rd';
        var rpYear = d.getFullYear() - 125;
        return months[d.getMonth()] + ' ' + day + suffix + ', ' + rpYear;
    }

    function formatDateShort(dateStr) {
        if (!dateStr) return '—';
        var d = parseTimestamp(dateStr);
        if (isNaN(d.getTime())) return String(dateStr);
        var months = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
        var day = d.getDate();
        var suffix = 'th';
        if (day % 10 === 1 && day !== 11) suffix = 'st';
        else if (day % 10 === 2 && day !== 12) suffix = 'nd';
        else if (day % 10 === 3 && day !== 13) suffix = 'rd';
        var rpYear = d.getFullYear() - 125;
        return months[d.getMonth()] + ' ' + day + suffix + ', ' + rpYear;
    }

    /* "2026-12-20" -> "Dec 20", for the foot of a chart. */
    function chartDay(v) {
        var m = /^(\d{4})-(\d\d)-(\d\d)/.exec(String(v || ''));
        return m ? ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'][m[2] - 1] + ' ' + Number(m[3]) : String(v || '');
    }


    function relativeTime(dateStr) {
        if (!dateStr) return '';
        var d = parseTimestamp(dateStr);
        var diff = Math.floor((Date.now() - d.getTime()) / 1000);
        if (diff < 60) return 'just now';
        if (diff < 3600) return Math.floor(diff / 60) + 'm ago';
        if (diff < 86400) return Math.floor(diff / 3600) + 'h ago';
        if (diff < 604800) return Math.floor(diff / 86400) + 'd ago';
        return formatDateShort(dateStr);
    }

    /* ========================================================================
       SMALL PARTS THE TABS SHARE
       ======================================================================== */

    function lower(s) { return String(s || '').toLowerCase(); }

    /* Words from translations.lua (every mgr_ key), with %s filled in. */
    function t(key, fallback) {
        var text = (State.text && State.text[key]) || fallback || '';
        for (var i = 2; i < arguments.length; i++) text = text.replace('%s', arguments[i]);
        return text;
    }

    /* A search box's filter over a list of items. */
    function matches(search) {
        search = lower(search);
        return function (it) {
            return !search || lower(it.itemname).indexOf(search) !== -1 || lower(niceLabel(it.itemname, it.itemlabel)).indexOf(search) !== -1;
        };
    }

    function findItem(list, name) {
        return list.filter(function (it) { return it.itemname === name; })[0] || null;
    }

    /* A price as it stands in a box: 3 -> "3.00". */
    function cents(v) { return v === '' || v === null || v === undefined ? '' : Number(v).toFixed(2); }

    /* The picture-and-name cell every item table starts with. */
    function itemCell(name, label) {
        label = niceLabel(name, label);
        return '<td><div class="item-cell" title="' + escapeHtml(label) + '">' + itemImgTag(name) + '<span>' + escapeHtml(label) + '</span></div></td>';
    }

    /* What somebody has typed, kept until it is used or saved.  The tables are
       drawn again whenever anything in the shop changes (a customer buying is
       enough), and a price half typed must not be lost to that.
       State.typed: "<box>|<item or character>" -> the text. */
    function typed(box, id, fallback) {
        var v = State.typed[box + '|' + id];
        return v === undefined ? fallback : v;
    }

    function forget(id) {
        for (var i = 1; i < arguments.length; i++) delete State.typed[arguments[i] + '|' + id];
    }

    /* Typed, and not the same as what is saved.  Lets go of it once it is. */
    function differs(box, id, saved) {
        var key = box + '|' + id, v = State.typed[key];
        if (v === undefined) return false;
        if (v !== '' && parseFloat(v) === (saved || 0)) { delete State.typed[key]; return false; }
        return true;
    }

    function numberBox(box, id, value, attrs, cls, title) {
        if (/-price$/.test(box)) value = cents(value);
        return '<input type="number" class="input-field num-box' + (cls ? ' ' + cls : '') + '" data-keep="' + box + '" data-id="' + escapeHtml(String(id)) +
            '" value="' + escapeHtml(String(typed(box, id, value))) + '"' + (title ? ' title="' + escapeHtml(title) + '"' : '') + ' ' + (attrs || '') + '>';
    }

    /* Draw a table's rows, leaving the box somebody is typing in alone: the
       very same box goes back into the new rows, cursor and all. */
    function paint(tbody, html) {
        var was = document.activeElement;
        if (!was || !was.getAttribute('data-keep') || !tbody.contains(was)) was = null;
        tbody.innerHTML = html;
        if (!was) return;
        var again = null;
        tbody.querySelectorAll('input[data-keep]').forEach(function (i) {
            if (i.getAttribute('data-keep') === was.getAttribute('data-keep') && i.getAttribute('data-id') === was.getAttribute('data-id')) again = i;
        });
        if (!again) return;
        if (State.typed[was.getAttribute('data-keep') + '|' + was.getAttribute('data-id')] === undefined) { again.focus({ preventScroll: true }); return; }
        was.max = again.max;
        again.parentNode.replaceChild(was, again);
        was.focus({ preventScroll: true });
    }

    /* ── What the NPC stores ask and pay (Config.PriceHelp) ── */

    function storePrice(name) {
        return (State.priceHelp && State.priceHelp.items && State.priceHelp.items[lower(name)]) || null;
    }

    /* Where a price box starts: the price on the shelf, else what the shop last
       sold it for, else the suggestion. */
    function startPrice(name) {
        var on = State.inventory.filter(function (it) { return lower(it.itemname) === lower(name) && it.itemprice > 0; })[0];
        if (on) return { price: on.itemprice, from: 'shelf' };
        var last = State.lastPrices[lower(name)];
        if (last > 0) return { price: last, from: 'last' };
        var help = storePrice(name);
        if (help && help.sell > 0 && State.priceHelp.fill !== false) return { price: help.sell, from: 'stores' };
        return { price: '', from: '' };
    }

    /* The line under a price: what the stores ask or pay, or a warning when the
       price would let somebody make money out of the shop.  Clicking it puts
       the suggested price in the box. */
    function priceHint(name, current, side) {
        var h = storePrice(name);
        if (!h) return '';
        var selling = side === 'sell', use = selling ? h.sell : h.buy, price = parseFloat(current);
        var text = '', warn = false;
        if (selling && h.pay && price > 0 && price < h.pay) {
            text = t('below_pay', 'Stores pay %s: customers could sell it on for more', fmt(h.pay));
            warn = true;
        } else if (!selling && h.ask && price > h.ask) {
            text = t('above_ask', 'Stores only ask %s for it', fmt(h.ask));
            warn = true;
        } else if (h.ask && (selling || !h.pay)) {
            text = h.askHigh > h.ask ? t('ask_range', 'Stores ask %s to %s', fmt(h.ask), fmt(h.askHigh)) : t('ask', 'Stores ask %s', fmt(h.ask));
        } else if (h.pay) {
            text = t('pay', 'Stores pay %s', fmt(h.pay));
        }
        if (!text) return '';
        var why = [];
        if (h.askAt) why.push(t('ask_at', 'Cheapest at %s.', h.askAt));
        if (h.payAt) why.push(t('pay', 'Stores pay %s', fmt(h.pay)) + '. ' + t('pay_at', 'Best paid at %s.', h.payAt));
        var offer = use > 0 && price !== use;
        if (offer) why.push(t('use', 'Click to use %s.', fmt(use)));
        return '<button type="button" class="price-hint' + (warn ? ' is-warn' : '') + '"' + (offer ? ' data-use="' + use + '"' : '') +
            ' title="' + escapeHtml(why.join(' ')) + '">' + escapeHtml(text) + '</button>';
    }

    /* The price cell for goods about to go on the shelf.  ok = they can. */
    function askingCell(box, name) {
        var start = startPrice(name);
        if (!hasPermission('setPrices')) {
            // Staff who may stock but not price: the shop's own price, or nobody's.
            var known = start.from === 'shelf' || start.from === 'last';
            return { ok: known, html: known ? fmt(start.price) : '<span class="price-hint">' + escapeHtml(t('no_price', 'Ask a manager to price it')) + '</span>' };
        }
        var untouched = State.typed[box + '|' + name] === undefined;
        var title = !untouched ? '' : start.from === 'stores' ? t('filled') : start.from === 'last' ? t('last') : '';
        return { ok: true, html: numberBox(box, name, start.price, 'min="0.01" step="0.01" placeholder="0.00"',
                untouched && start.from === 'stores' ? 'is-suggested' : '', title) +
            '<div class="price-note">' + priceHint(name, typed(box, name, start.price), 'sell') + '</div>' };
    }

    /* The price to send: what is in the box, or the shop's own for staff who
       cannot change it.  Says so and answers null when there is none. */
    function askedPrice(box, name) {
        var price = parseFloat(hasPermission('setPrices') ? typed(box, name, startPrice(name).price) : startPrice(name).price);
        if (price > 0) return price;
        say(t('price_needed'), false);
        return null;
    }

    function askedAmount(box, name, all) {
        var n = parseInt(typed(box, name, all), 10);
        if (n > 0) return n;
        say(t('amount_needed'), false);
        return null;
    }

    /* ── One line at the foot of the window: what just happened, or why not ── */
    var sayTimer = null;
    function say(text, good) {
        var el = $('#mgr-says');
        if (!el || !text) return;
        el.textContent = text;
        el.classList.toggle('is-good', good === true);
        el.classList.add('show');
        clearTimeout(sayTimer);
        sayTimer = setTimeout(function () { el.classList.remove('show'); }, Math.max(3500, text.length * 70));
    }

    /* ── A second click before money is spent or somebody is let go ── */
    function unsure(btn) {
        if (!btn || btn._label === undefined) return;
        clearTimeout(btn._timer);
        btn.innerHTML = btn._label;
        btn._label = undefined;
        btn.classList.remove('is-sure');
    }
    function makeSure(btn, act) {
        if (btn._label !== undefined) { unsure(btn); act(); return; }
        btn._label = btn.innerHTML;
        btn.textContent = t('sure', 'Click again to confirm');
        btn.classList.add('is-sure');
        btn._timer = setTimeout(function () { unsure(btn); }, 4000);
    }

    /* ── ◄ value ► instead of a drop-down list: those leave marks on the
       screen in game.  The <select> stays, hidden, and holds the value. ── */
    function dressSelect(select) {
        if (!select._switch) {
            var box = document.createElement('div');
            box.className = 'switcher';
            box.innerHTML = '<button type="button" class="switcher-btn" data-by="-1">&#9668;</button><span class="switcher-text"></span>' +
                '<button type="button" class="switcher-btn" data-by="1">&#9658;</button>';
            box.addEventListener('click', function (e) {
                var by = e.target.closest('.switcher-btn');
                if (!by) return;
                var open = [].filter.call(select.options, function (o) { return !o.disabled; });
                var at = open.indexOf(select.options[select.selectedIndex]);
                select.value = open[(at + Number(by.getAttribute('data-by')) + open.length) % open.length].value;
                select.dispatchEvent(new Event('change', { bubbles: true }));
                dressSelect(select);
            });
            select.classList.add('hidden');
            select.parentNode.insertBefore(box, select.nextSibling);
            select._switch = box;
        }
        var on = select.options[select.selectedIndex];
        select._switch.querySelector('.switcher-text').textContent = on ? on.textContent : '';
    }

    /* ========================================================================
       NUI MESSAGE HANDLER
       ======================================================================== */

    window.addEventListener('message', function (event) {
        var data = event.data;
        switch (data.type) {
            case 'open':
                if (data.imageBase) IMG_BASE = data.imageBase;
                openUI(data);
                break;
            case 'close':
                closeUI();
                break;
            case 'updateLedger':
                var moved = (data.ledger || 0) !== State.ledger;
                State.ledger = data.ledger || 0;
                renderLedgerBalance();
                // Money moved: the list and the day's figures did too.
                if (moved && State.visible) {
                    if (State.tab === 'ledger') askTransactions();
                    else if (State.tab === 'dashboard') sendNUI('getDashboard', { shopId: State.shopId });
                }
                break;
            case 'managerSays':
                say(data.text, data.good === true);
                break;
            case 'refreshShop':
                if (data.shopName) {
                    // The name as it was saved, unless another is being typed.
                    var nameBox = $('#settings-name');
                    if (State.nameSent || nameBox.value === State.shopName) nameBox.value = data.shopName;
                    State.nameSent = false;
                    State.shopName = data.shopName;
                    $('#shop-title').textContent = data.shopName;
                }
                if (typeof data.slots === 'number') State.slots = data.slots;
                $('#settings-slots').textContent = State.slots;
                break;
            case 'refreshPrices':
                State.lastPrices = data.lastPrices || {};
                State.soldLately = Array.isArray(data.soldLately) ? data.soldLately : [];
                break;
            case 'refreshRecent':
                State.recent = data.transactions || [];
                renderDashboard();
                break;
            case 'refreshInventory':
                if (data.inventory) {
                    settle('shelf', State.inventory, data.inventory, ['shelf-take']);
                    State.inventory = data.inventory;
                    renderInventory();
                    renderPersonalInventory();   // its prices start from the shelf's
                }
                break;
            case 'refreshBuyList':
                if (data.buyList) {
                    State.buyList = data.buyList;
                    renderBuyListCurrent();
                }
                break;
            case 'refreshTransactions':
                if (data.transactions) {
                    State.transactions = data.transactions;
                    renderTransactionHistory();
                }
                break;
            case 'refreshDashboard':
                if (data.dashStats) State.dashStats = data.dashStats;
                if (data.topSellers) State.topSellers = data.topSellers;
                if (data.inventory) State.inventory = data.inventory;
                if (data.soldItems) State.soldItems = data.soldItems;
                renderDashboard();
                break;
            case 'refreshAnalytics':
                if (data.topSellers) State.topSellers = data.topSellers;
                if (data.topRevenue) State.topRevenue = data.topRevenue;
                if (data.revenueChart) State.revenueChart = data.revenueChart;
                if (data.chartDays) State.chartDays = data.chartDays;
                State.lastSaleAt = data.lastSaleAt || State.lastSaleAt;
                renderAnalytics();
                break;
            case 'refreshSoldItems':
                if (data.soldItems) {
                    settle('store', State.soldItems, data.soldItems, ['store-qty', 'store-price']);
                    State.soldItems = data.soldItems;
                    renderSoldItems();
                }
                break;
            case 'refreshPersonalInventory':
                if (data.personalItems) {
                    settle('bag', State.personalItems, data.personalItems, ['bag-qty', 'bag-price', 'stash-qty']);
                    State.personalItems = data.personalItems;
                    renderPersonalInventory();
                    renderStoragePersonalInventory();
                }
                break;
            case 'refreshEmployees':
                if (data.employees) {
                    State.employeeData = data.employees;
                    renderEmployees();
                }
                break;
        }
    });

    /* ========================================================================
       OPEN / CLOSE
       ======================================================================== */

    function openUI(data) {
        State.visible      = true;
        State.shopId        = data.shopId || 0;
        State.shopName      = data.shopName || 'Store';
        State.ledger        = data.ledger || 0;
        State.slots         = data.slots || 0;
        State.blip          = data.blip || 0;
        State.blipSprite    = data.blipSprite || '';
        State.isSociety     = data.isSociety || false;
        State.isAdmin       = data.isAdmin || false;
        State.role          = data.role || 'owner';
        State.permissions   = (data.permissions && typeof data.permissions === 'object' && !Array.isArray(data.permissions)) ? data.permissions : null;
        State.inspecting    = data.inspecting === true;
        State.isDbOwner     = data.isDbOwner || false;
        State.upgradeCost   = typeof data.upgradeCost === 'number' ? data.upgradeCost : 0.75;
        State.moveCost      = typeof data.moveCost === 'number' ? data.moveCost : 750;
        State.allowWebhooks = data.allowWebhooks !== false;
        State.inventory     = data.inventory || [];
        State.buyList       = data.buyList || [];
        State.itemList      = Object.keys(data.allItems || {}).map(function (name) {
            return { name: name, label: niceLabel(name, data.allItems[name].label) };
        }).sort(function (a, b) { return a.label.localeCompare(b.label); });
        State.priceHelp     = data.priceHelp || null;
        State.lastPrices    = data.lastPrices || {};
        State.soldLately    = Array.isArray(data.soldLately) ? data.soldLately : [];
        State.text          = data.text || {};
        State.typed         = {};
        State.sent          = {};
        State.personalItems = [];
        State.soldItems     = data.soldItems || [];
        State.transactions  = data.transactions || [];
        State.recent        = State.transactions;
        State.topSellers    = data.topSellers || [];
        State.topRevenue    = data.topRevenue || [];
        State.revenueChart  = data.revenueChart || [];
        State.dashStats     = data.dashStats || {};
        State.chartDays     = data.chartDays || 14;
        State.lastSaleAt    = data.lastSaleAt || null;
        State.employeeData  = {};
        State.empSelectedPlayer = null;

        // Nothing left over from the shop before: searches, filters, messages.
        State.invSearch = State.personalInvSearch = State.storageInvSearch = State.buylistSearch = State.empSearch = '';
        ['#inv-search', '#personal-inv-search', '#storage-inv-search', '#buylist-search', '#emp-search', '#ledger-amount'].forEach(function (sel) { $(sel).value = ''; });
        State.ledgerFilterType = State.ledgerFilterRange = 'all';
        ['#ledger-filter-type', '#ledger-filter-range'].forEach(function (sel) { $(sel).value = 'all'; dressSelect($(sel)); });
        clearBuyPick();
        clearHire();
        $('#mgr-says').classList.remove('show');

        // Set header
        // Capitals come from the stylesheet, so a skin can show the name as typed.
        $('#shop-title').textContent = State.shopName;
        $('#shop-id-badge').textContent = 'ID: ' + State.shopId;

        // Populate settings
        $('#settings-name').value = State.shopName;
        $('#settings-blip').checked = State.blip === 1;
        $('#settings-blip-label').textContent = State.blip === 1 ? 'Visible' : 'Hidden';
        $('#settings-blipsprite').value = State.blipSprite || '';
        $('#settings-slots').textContent = State.slots;
        $('#settings-slot-cost').textContent = fmt(State.upgradeCost);
        updateUpgradeTotal();
        updateStorageUpgradeTotal();

        // Show/hide webhook card
        $('#settings-webhook-card').classList.toggle('hidden', !State.allowWebhooks);
        $('#settings-webhook').value = data.webhook || '';

        // Moving is for shops players founded; a storefront stays where it is.
        unsure($('#btn-move-shop'));
        $('#settings-move-card').classList.toggle('hidden', data.canRelocate !== true);
        $('#settings-move-cost').textContent = State.moveCost > 0 ? fmt(State.moveCost) : 'free';

        // Hide society-only features for non-society shops
        // (currently no society-specific tabs)

        // An inspection (the law looking in): the parts that add or change
        // anything are hidden by the stylesheet under this class.
        var mc = $('#manager-container');
        if (mc) mc.classList.toggle('is-inspecting', State.inspecting);
        var ib = $('#inspect-badge');
        if (ib) {
            ib.classList.toggle('hidden', !State.inspecting);
            ib.textContent = hasPermission('removeStock') ? 'Inspection: look, and take stock away' : 'Inspection: look only';
        }

        // Role-based tab visibility
        $$('.tab-btn').forEach(function (btn) {
            var tab = btn.getAttribute('data-tab');
            if (tab === 'settings') {
                btn.style.display = hasPermission('changeSettings') ? '' : 'none';
            } else if (tab === 'buylist') {
                btn.style.display = hasPermission('manageBuyList') ? '' : 'none';
            } else if (tab === 'employees') {
                btn.style.display = State.isDbOwner ? '' : 'none';
            }
        });

        // Hide withdraw button if no permission
        ['#btn-withdraw', '#btn-ledger-all'].forEach(function (sel) {
            $(sel).style.display = hasPermission('withdrawLedger') ? '' : 'none';
        });

        // Switch to dashboard tab
        switchTab('dashboard');

        // Render all panels
        renderDashboard();
        renderInventory();
        renderBuyListCurrent();
        renderBuyListItems();
        renderLedgerBalance();
        renderTransactionHistory();
        renderAnalytics();
        renderSoldItems();
        renderPersonalInventory();
        renderStoragePersonalInventory();

        $('#manager-container').classList.remove('hidden');
    }

    function closeUI() {
        State.visible = false;
        $('#manager-container').classList.add('hidden');
    }

    /* ========================================================================
       TAB SWITCHING
       ======================================================================== */

    function switchTab(tabName) {
        State.tab = tabName;
        // The manager's own tabs only: the /pmadmin panel reuses .tab-content
        // for its body, and switching tabs here once hid it until a relog.
        $$('#manager-container .tab-btn').forEach(function (btn) {
            btn.classList.toggle('active', btn.getAttribute('data-tab') === tabName);
        });
        $$('#manager-container .tab-content').forEach(function (tc) {
            tc.classList.toggle('active', tc.id === 'tab-' + tabName);
        });

        // Fetch fresh data when switching to certain tabs
        if (tabName === 'analytics') {
            sendNUI('getAnalytics', { shopId: State.shopId });
        } else if (tabName === 'ledger') {
            askTransactions();
        } else if (tabName === 'dashboard') {
            sendNUI('getDashboard', { shopId: State.shopId });
        } else if (tabName === 'inventory') {
            sendNUI('getPersonalInventory', { shopId: State.shopId });
        } else if (tabName === 'storage') {
            sendNUI('getPersonalInventory', { shopId: State.shopId });
            sendNUI('getSoldItems', { shopId: State.shopId });
        } else if (tabName === 'employees') {
            sendNUI('getEmployees', { shopId: State.shopId });
        }
    }

    /* ========================================================================
       DASHBOARD RENDERING
       ======================================================================== */

    function renderDashboard() {
        var stats = State.dashStats;
        $('#dash-ledger').textContent = fmt(State.ledger);
        $('#dash-today-revenue').textContent = fmt(stats.todayRevenue || 0);
        $('#dash-week-revenue').textContent = fmt(stats.weekRevenue || 0);
        $('#dash-today-items').textContent = stats.todayItems || 0;

        // Shelf and storeroom share the same slots.
        $('#dash-stock-count').textContent = countUnits(State.inventory);
        $('#dash-storage-used').textContent = (countUnits(State.inventory) + countUnits(State.soldItems)) + ' / ' + State.slots;

        renderTopList('#dash-top-sellers', State.topSellers, 5, soldText);

        // To restock: what has run out first, then what is nearly gone.
        var lowEl = $('#dash-low-stock');
        var onShelf = {};
        State.inventory.forEach(function (it) { if (it.itemcount > 0) onShelf[lower(it.itemname)] = true; });
        var rows = (State.soldLately || []).filter(function (it) { return !onShelf[lower(it.name)]; })
            .map(function (it) { return { name: it.name, label: it.label, text: t('sold_out', 'Sold out') }; });
        State.inventory.forEach(function (it) {
            if (it.itemcount > 0 && it.itemcount < 5) rows.push({ name: it.itemname, label: it.itemlabel, text: it.itemcount + ' left' });
        });
        lowEl.innerHTML = rows.length === 0 ? '<div class="empty-state">All items well stocked</div>' :
            rows.map(function (r) {
                return '<div class="low-stock-row">' + itemImgTag(r.name) +
                    '<span class="low-stock-name">' + escapeHtml(niceLabel(r.name, r.label)) + '</span>' +
                    '<span class="low-stock-qty">' + escapeHtml(r.text) + '</span></div>';
            }).join('');

        // Recent transactions
        var recent = (State.recent || []).slice(0, 8);
        $('#dash-recent-txns').innerHTML = recent.length === 0 ? '<div class="empty-state">No recent transactions</div>' :
            recent.map(function (txn) {
                var incoming = txnIsIncoming(txn);
                return '<div class="recent-txn-row">' +
                    '<span class="txn-type-badge txn-' + escapeHtml(txn.type || 'sale') + '">' + escapeHtml(txn.type || '?') + '</span>' +
                    '<span class="txn-item-name">' + escapeHtml(txn.itemLabel || '—') + '</span>' +
                    '<span class="txn-amount ' + (incoming ? 'txn-amount-positive' : 'txn-amount-negative') + '">' + (incoming ? '+' : '-') + fmt(txn.total) + '</span>' +
                    '<span class="txn-time">' + relativeTime(txn.date) + '</span>' +
                    '</div>';
            }).join('');
    }

    function countUnits(items) {
        return (items || []).reduce(function (n, it) { return n + (it.itemcount || 0); }, 0);
    }
    function soldText(item) { return '<span class="top-seller-qty">' + (item.qty || 0) + ' sold</span>'; }
    function earnedText(item) { return '<span class="top-seller-rev">' + fmt(item.revenue || 0) + '</span>'; }

    /* A numbered list of items with their pictures: best sellers, best earners. */
    function renderTopList(sel, items, max, figure) {
        items = items || [];
        $(sel).innerHTML = items.length === 0 ? '<div class="empty-state">No sales data yet</div>' :
            items.slice(0, max).map(function (item, idx) {
                return '<div class="top-seller-row"><span class="top-seller-rank">' + (idx + 1) + '</span>' +
                    itemImgTag(item.name || item.label) +
                    '<span class="top-seller-name">' + escapeHtml(niceLabel(item.name, item.label)) + '</span>' + figure(item) + '</div>';
            }).join('');
    }

    /* ========================================================================
       INVENTORY RENDERING
       ======================================================================== */

    function renderInventory() {
        var canPrice = hasPermission('setPrices'), canTake = hasPermission('removeStock');
        var filtered = State.inventory.filter(matches(State.invSearch));

        paint($('#inv-tbody'), filtered.length === 0 ?
            '<tr><td class="empty-cell" colspan="4">No items in stock</td></tr>' :
            filtered.map(function (it) {
                var name = it.itemname, count = it.itemcount || 0, stored = it.itemprice || 0;

                var qtyCell = State.isAdmin ? numberBox('shelf-qty', name, count, 'min="0" step="1"') : '' + count;

                var priceCell = fmt(stored);
                if (canPrice) {
                    var shown = typed('shelf-price', name, stored);
                    priceCell = '<div class="price-edit">' + numberBox('shelf-price', name, stored, 'min="0.01" step="0.01"') +
                        '<button class="btn-inline-save" title="' + escapeHtml(t('unsaved')) + '">Save</button></div>' +
                        '<div class="price-note">' + priceHint(name, shown, 'sell') + '</div>';
                }

                var takeCell = canTake ? '<div class="row-actions">' +
                    numberBox('shelf-take', name, count, 'min="1" step="1" max="' + count + '"') +
                    '<button class="btn-danger inv-remove-btn">' + (State.inspecting ? 'Seize' : 'Take back') + '</button></div>' : '';

                return '<tr data-row="' + escapeHtml(name) + '">' + itemCell(name, it.itemlabel) +
                    '<td class="cell-mid">' + qtyCell + '</td><td>' + priceCell + '</td><td class="cell-mid">' + takeCell + '</td></tr>';
            }).join(''));

        $('#inv-count').textContent = filtered.length + (filtered.length === 1 ? ' item' : ' items') + ' in stock';
        markChanged();
    }

    /* The shelf rows whose price (or, for an admin, amount) is not what is saved. */
    function changedRows() {
        return State.inventory.filter(function (it) {
            return differs('shelf-price', it.itemname, it.itemprice) || (State.isAdmin && differs('shelf-qty', it.itemname, it.itemcount));
        });
    }

    /* Save appears on a row once there is something to save, and one button for
       all of them once there are several. */
    function markChanged() {
        var changed = changedRows(), names = {};
        changed.forEach(function (it) { names[it.itemname] = true; });
        $$('#inv-tbody tr[data-row]').forEach(function (tr) {
            tr.classList.toggle('is-changed', names[tr.getAttribute('data-row')] === true);
        });
        var all = $('#btn-save-all');
        all.classList.toggle('hidden', changed.length < 2);
        all.textContent = t('save_all', 'Save all prices (%s)', changed.length);
    }

    function saveShelfRow(name) {
        var it = findItem(State.inventory, name);
        if (!it) return;
        if (differs('shelf-price', name, it.itemprice)) {
            var price = parseFloat(State.typed['shelf-price|' + name]);
            if (!(price > 0)) return say(t('price_needed'), false);
            sendNUI('updateItemPrice', { shopId: State.shopId, itemName: name, price: price });
        }
        if (State.isAdmin && differs('shelf-qty', name, it.itemcount)) {
            sendNUI('adminSetQuantity', { shopId: State.shopId, itemName: name, quantity: parseInt(State.typed['shelf-qty|' + name], 10) || 0 });
        }
    }

    function saveAllPrices() {
        var rows = [], empty = false;
        changedRows().forEach(function (it) {
            if (State.isAdmin && differs('shelf-qty', it.itemname, it.itemcount)) {
                sendNUI('adminSetQuantity', { shopId: State.shopId, itemName: it.itemname, quantity: parseInt(State.typed['shelf-qty|' + it.itemname], 10) || 0 });
            }
            if (!differs('shelf-price', it.itemname, it.itemprice)) return;
            var price = parseFloat(State.typed['shelf-price|' + it.itemname]);
            if (price > 0) rows.push({ item: it.itemname, price: price }); else empty = true;
        });
        if (empty) return say(t('price_needed'), false);
        if (rows.length) sendNUI('updateItemPrices', { shopId: State.shopId, rows: rows });
    }

    /* ========================================================================
       BUY LIST RENDERING
       ======================================================================== */

    function renderBuyListCurrent() {
        var canEdit = hasPermission('manageBuyList');
        paint($('#buylist-tbody'), State.buyList.length === 0 ?
            '<tr><td class="empty-cell" colspan="4">This shop is not buying anything yet</td></tr>' :
            State.buyList.map(function (bi) {
                var name = bi.name;
                var price = fmt(bi.price || 0), amount = '' + (bi.amount || 0), actions = '';
                if (canEdit) {
                    price = numberBox('buy-price', name, bi.price || 0, 'min="0.01" step="0.01"') +
                        '<div class="price-note">' + priceHint(name, typed('buy-price', name, bi.price), 'buy') + '</div>';
                    amount = numberBox('buy-amount', name, bi.amount || 0, 'min="1" step="1"');
                    actions = '<div class="row-actions"><button class="btn-inline-save bl-save-btn" title="' + escapeHtml(t('unsaved')) + '">Save</button>' +
                        '<button class="btn-danger bl-remove-btn">Remove</button></div>';
                }
                return '<tr data-row="' + escapeHtml(name) + '"' + (buyChanged(bi) ? ' class="is-changed"' : '') + '>' + itemCell(name, bi.label) +
                    '<td>' + price + '</td><td class="cell-mid">' + amount + '</td><td class="cell-mid">' + actions + '</td></tr>';
            }).join(''));
    }

    function buyChanged(bi) { return differs('buy-price', bi.name, bi.price) || differs('buy-amount', bi.name, bi.amount); }

    function saveBuyRow(name) {
        State.buyList.forEach(function (bi) {
            if (bi.name !== name) return;
            var price = parseFloat(typed('buy-price', name, bi.price)), amount = parseInt(typed('buy-amount', name, bi.amount), 10);
            if (!(price > 0)) return say(t('price_needed'), false);
            if (!(amount > 0)) return say(t('amount_needed'), false);
            sendNUI('editBuyItem', { shopId: State.shopId, item: name, label: bi.label, price: price, amount: amount });
        });
    }

    /* Every item of the server, to pick what the shop buys.  Searching shows
       all that match; without a search, items that have no picture are left out
       (leftovers and test items, mostly). */
    function renderBuyListItems() {
        var container = $('#buylist-item-list');
        var search = State.buylistSearch.toLowerCase();
        var found = State.itemList.filter(function (it) {
            return !search || lower(it.name).indexOf(search) !== -1 || lower(it.label).indexOf(search) !== -1;
        }).slice(0, 150);

        container.innerHTML = found.length === 0 ? '<div class="empty-state">No items found</div>' :
            found.map(function (it) {
                var on = State.buylistSelected && State.buylistSelected.name === it.name;
                return '<div class="buylist-item' + (on ? ' selected' : '') + '" data-item="' + escapeHtml(it.name) + '">' +
                    itemImgTag(it.name) + '<span>' + escapeHtml(it.label) + '</span></div>';
            }).join('');
        if (!search) {
            container.querySelectorAll('img').forEach(function (img) {
                img.addEventListener('error', function () { this.parentNode.remove(); });
            });
        }
    }

    function pickBuyItem(name) {
        var it = State.itemList.filter(function (x) { return x.name === name; })[0];
        if (!it) return;
        State.buylistSelected = it;
        $$('.buylist-item').forEach(function (el) { el.classList.toggle('selected', el.getAttribute('data-item') === name); });
        $('#buylist-selected-name').textContent = it.label;
        $('#buylist-add-form').classList.remove('hidden');

        // Already on the list: start from what it says.  Otherwise from the stores.
        var on = State.buyList.filter(function (b) { return lower(b.name) === lower(name); })[0];
        var help = storePrice(name), box = $('#buylist-price');
        var price = on ? on.price : (help && State.priceHelp.fill !== false && help.buy) || '';
        box.value = cents(price);
        box.classList.toggle('is-suggested', !on && price !== '');
        box.title = !on && price !== '' ? t('filled') : '';
        $('#buylist-amount').value = on ? on.amount : 10;
        showBuyHint();
        box.focus();
        box.select();
    }

    function showBuyHint() {
        var sel = State.buylistSelected;
        $('#buylist-hint').innerHTML = sel ? priceHint(sel.name, $('#buylist-price').value, 'buy') : '';
    }

    function clearBuyPick() {
        State.buylistSelected = null;
        $('#buylist-add-form').classList.add('hidden');
        $$('.buylist-item').forEach(function (x) { x.classList.remove('selected'); });
    }

    /* ========================================================================
       LEDGER RENDERING
       ======================================================================== */

    function renderLedgerBalance() {
        $('#ledger-balance').textContent = fmt(State.ledger);
        $('#dash-ledger').textContent = fmt(State.ledger);
    }

    /* Money into the ledger: a sale, a ghost sale or a deposit.  Everything
       else (a purchase from a player, a withdrawal, tax) is money out. */
    var INCOMING_TXN = { sale: true, ghost: true, deposit: true };
    function txnIsIncoming(txn) { return INCOMING_TXN[txn.type || 'sale'] === true; }

    function renderTransactionHistory() {
        var txns = State.transactions || [];
        $('#ledger-tbody').innerHTML = txns.length === 0 ?
            '<tr><td class="empty-cell" colspan="6">No transactions found</td></tr>' :
            txns.map(function (txn) {
                var incoming = txnIsIncoming(txn);
                return '<tr>' +
                    '<td>' + formatDate(txn.date) + '</td>' +
                    '<td><span class="txn-type-badge txn-' + escapeHtml(txn.type || 'sale') + '">' + escapeHtml(txn.type || '?') + '</span></td>' +
                    '<td><div class="item-cell">' + itemImgTag(txn.itemName) + '<span>' + escapeHtml(txn.itemLabel || '—') + '</span></div></td>' +
                    '<td class="cell-mid">' + (txn.quantity || '—') + '</td>' +
                    '<td class="' + (incoming ? 'txn-amount-positive' : 'txn-amount-negative') + '">' + (incoming ? '+' : '-') + fmt(txn.total) + '</td>' +
                    '<td>' + escapeHtml(txn.charName || '—') + '</td>' +
                    '</tr>';
            }).join('') + (txns.length >= TXN_LIMIT ?
                '<tr><td class="empty-cell txn-more" colspan="6">' + escapeHtml(t('newest', 'Only the newest %s are listed.', TXN_LIMIT)) + '</td></tr>' : '');
    }

    /* The ledger tab's list, as filtered. */
    var TXN_LIMIT = 200;
    function askTransactions() {
        sendNUI('getTransactions', { shopId: State.shopId, limit: TXN_LIMIT,
            filterType: State.ledgerFilterType, filterRange: State.ledgerFilterRange });
    }

    /* ========================================================================
       ANALYTICS RENDERING
       ======================================================================== */

    function renderAnalytics() {
        // The heading is built from the same number the query used.
        var titleEl = $('#revenue-chart-title');
        if (titleEl) {
            titleEl.textContent = 'Revenue (Last ' + (State.chartDays || 14) + ' Days)';
        }

        // Revenue chart (CSS bar chart)
        var chartEl = $('#revenue-chart');
        var chartData = State.revenueChart || [];

        if (chartData.length === 0) {
            // Distinguish "this shop has never sold anything" from "it has,
            // just not inside the window" -- the second looked like a bug.
            var msg = 'No sales recorded yet';
            if (State.lastSaleAt) {
                msg = 'No sales in the last ' + (State.chartDays || 14) + ' days'
                    + '<br><span style="opacity:.6;font-size:12px">Last sale: '
                    + escapeHtml(formatDate(State.lastSaleAt)) + '</span>';
            }
            chartEl.innerHTML = '<div class="empty-state" style="width:100%;display:flex;'
                + 'align-items:center;justify-content:center;text-align:center">' + msg + '</div>';
        } else {
            var maxRevenue = 0;
            chartData.forEach(function (d) { if (d.revenue > maxRevenue) maxRevenue = d.revenue; });
            if (maxRevenue === 0) maxRevenue = 1;

            var html = '';
            chartData.forEach(function (d) {
                var pct = Math.max(2, (d.revenue / maxRevenue) * 100);
                html += '<div class="chart-bar-wrapper">' +
                    '<span class="chart-bar-value">' + fmt(d.revenue) + '</span>' +
                    '<div class="chart-bar" style="height:' + pct + '%"></div>' +
                    '<span class="chart-bar-label">' + escapeHtml(chartDay(d.date)) + '</span>' +
                    '</div>';
            });
            chartEl.innerHTML = html;
        }

        renderTopList('#analytics-top-sellers', State.topSellers, 10, soldText);
        renderTopList('#analytics-top-revenue', State.topRevenue, 10, earnedText);
    }

    /* ========================================================================
       SOLD ITEMS / STORAGE RENDERING
       ======================================================================== */

    function renderSoldItems() {
        var canTake = hasPermission('removeStock');
        var canShelve = canTake && !State.inspecting;
        var here = countUnits(State.soldItems), shelf = countUnits(State.inventory);
        $('#storage-capacity-info').textContent = here + ' here + ' + shelf + ' on the shelf = ' + (here + shelf) + ' of ' + State.slots + ' slots';
        updateStorageUpgradeTotal();
        $('#storage-price-th').classList.toggle('hidden', !canShelve);

        paint($('#storage-tbody'), State.soldItems.length === 0 ?
            '<tr><td class="empty-cell" colspan="4">The storeroom is empty. Goods your shop buys from players come in here.</td></tr>' :
            State.soldItems.map(function (it) {
                var name = it.itemname, count = it.itemcount || 0;
                var ask = canShelve ? askingCell('store-price', name) : null;
                var actions = canTake ? '<div class="row-actions">' +
                    numberBox('store-qty', name, count, 'min="1" step="1" max="' + count + '"') +
                    '<button class="btn-max storage-max-btn">Max</button>' +
                    (ask && ask.ok ? '<button class="btn-submit storage-shelve-btn">Shelve</button>' : '') +
                    '<button class="btn-action storage-take-btn">' + (State.inspecting ? 'Seize' : 'Take') + '</button></div>' : '';
                return '<tr data-row="' + escapeHtml(name) + '">' + itemCell(name, it.itemlabel) +
                    '<td class="cell-mid">' + count + '</td>' + (canShelve ? '<td>' + ask.html + '</td>' : '') +
                    '<td class="cell-mid">' + actions + '</td></tr>';
            }).join(''));
        $('#storage-count').textContent = State.soldItems.length + (State.soldItems.length === 1 ? ' item' : ' items') + ' in the storeroom';
    }

    function renderStoragePersonalInventory() {
        var filtered = State.personalItems.filter(matches(State.storageInvSearch));
        paint($('#storage-player-inv-tbody'), filtered.length === 0 ?
            '<tr><td class="empty-cell" colspan="4">' + (State.personalItems.length === 0 ? 'No items in your inventory' : 'No matching items') + '</td></tr>' :
            filtered.map(function (it) {
                var name = it.itemname, count = it.itemcount || 0;
                return '<tr data-row="' + escapeHtml(name) + '">' + itemCell(name, it.itemlabel) +
                    '<td class="cell-mid">' + count + '</td>' +
                    '<td class="cell-mid">' + numberBox('stash-qty', name, count, 'min="1" step="1" max="' + count + '"') + '</td>' +
                    '<td class="cell-mid"><button class="btn-submit storage-add-btn">Add</button></td></tr>';
            }).join(''));
    }

    function updateStorageUpgradeTotal() {
        unsure($('#btn-storage-upgrade'));
        var amount = parseInt($('#storage-upgrade-amount').value, 10) || 0;
        $('#storage-upgrade-total').textContent = '$' + (amount * State.upgradeCost).toFixed(2);
    }

    /* ========================================================================
       PERSONAL INVENTORY RENDERING
       ======================================================================== */

    function renderPersonalInventory() {
        var filtered = State.personalItems.filter(matches(State.personalInvSearch));
        paint($('#personal-inv-tbody'), filtered.length === 0 ?
            '<tr><td class="empty-cell" colspan="5">' + (State.personalItems.length === 0 ? 'No items in your inventory' : 'No matching items') + '</td></tr>' :
            filtered.map(function (it) {
                var name = it.itemname, count = it.itemcount || 0;
                var ask = askingCell('bag-price', name);
                return '<tr data-row="' + escapeHtml(name) + '">' + itemCell(name, it.itemlabel) +
                    '<td class="cell-mid">' + count + '</td><td>' + ask.html + '</td>' +
                    '<td class="cell-mid">' + (ask.ok ? numberBox('bag-qty', name, count, 'min="1" step="1" max="' + count + '"') : '') + '</td>' +
                    '<td class="cell-mid">' + (ask.ok ? '<button class="btn-submit personal-add-btn">Add</button>' : '') + '</td></tr>';
            }).join(''));
    }

    /* ========================================================================
       EVENT BINDINGS
       ======================================================================== */

    document.addEventListener('DOMContentLoaded', function () {
        var root = $('#manager-container');

        // ── Close ──
        function shut() { sendNUI('close', {}); closeUI(); }
        $('#btn-close').addEventListener('click', shut);
        document.addEventListener('keydown', function (e) {
            if (e.key === 'Escape' && State.visible) shut();
        });

        $$('.tab-btn').forEach(function (btn) {
            btn.addEventListener('click', function () { switchTab(this.getAttribute('data-tab')); });
        });
        $$('#manager-container select').forEach(dressSelect);

        // ── The buttons in the item tables: one listener, as the rows are
        //    drawn again on every refresh ──
        root.addEventListener('click', function (e) {
            var btn = e.target.closest('button');
            if (!btn) return;
            var has = function (cls) { return btn.classList.contains(cls); };
            if (has('price-hint')) return useHint(btn);
            var tr = btn.closest('tr[data-row]');
            if (!tr) return;
            var name = tr.getAttribute('data-row');

            if (has('bl-save-btn')) saveBuyRow(name);
            else if (has('bl-remove-btn')) sendNUI('removeBuyItem', { shopId: State.shopId, item: name });
            else if (has('btn-inline-save')) saveShelfRow(name);
            else if (has('inv-remove-btn')) takeBack(name);
            else if (has('personal-add-btn')) addToShelf(name);
            else if (has('storage-add-btn')) addToStoreroom(name);
            else if (has('storage-take-btn')) takeFromStoreroom(name);
            else if (has('storage-shelve-btn')) shelveFromStoreroom(name);
            else if (has('storage-max-btn')) storeroomMax(name);
        });

        // ── What is typed in them is kept through a refresh ──
        root.addEventListener('input', function (e) {
            var box = e.target, keep = box.getAttribute('data-keep');
            if (!keep) return;
            var id = box.getAttribute('data-id');
            State.typed[keep + '|' + id] = box.value;
            box.classList.remove('is-suggested');
            box.title = '';
            var tr = box.closest('tr');
            var note = /-price$/.test(keep) && tr && tr.querySelector('.price-note');
            if (note) note.innerHTML = priceHint(id, box.value, keep === 'buy-price' ? 'buy' : 'sell');
            if (keep.indexOf('shelf-') === 0) markChanged();
            if (keep.indexOf('buy-') === 0) {
                State.buyList.forEach(function (bi) { if (bi.name === id) tr.classList.toggle('is-changed', buyChanged(bi)); });
            }
        });

        // ── Enter does what the row's own button does ──
        root.addEventListener('keydown', function (e) {
            if (e.key !== 'Enter') return;
            var box = e.target, id = box.getAttribute('data-id');
            switch (box.getAttribute('data-keep')) {
                case 'shelf-price': case 'shelf-qty': saveShelfRow(id); break;
                case 'buy-price': case 'buy-amount': saveBuyRow(id); break;
                case 'bag-price': case 'bag-qty': addToShelf(id); break;
                case 'stash-qty': addToStoreroom(id); break;
                case 'store-price': shelveFromStoreroom(id); break;
            }
            if (box.id === 'buylist-price' || box.id === 'buylist-amount') addBuyPick();
            if (box.id === 'settings-name') saveName();
        });

        $('#btn-save-all').addEventListener('click', saveAllPrices);

        // ── Searching ──
        $('#inv-search').addEventListener('input', function () { State.invSearch = this.value; renderInventory(); });
        $('#personal-inv-search').addEventListener('input', function () { State.personalInvSearch = this.value; renderPersonalInventory(); });
        $('#storage-inv-search').addEventListener('input', function () { State.storageInvSearch = this.value; renderStoragePersonalInventory(); });
        $('#buylist-search').addEventListener('input', function () { State.buylistSearch = this.value; renderBuyListItems(); });
        $('#emp-search').addEventListener('input', function () { State.empSearch = this.value; renderEmployees(); });

        ['#btn-refresh-personal-inv', '#btn-refresh-storage-inv'].forEach(function (sel) {
            $(sel).addEventListener('click', function () { sendNUI('getPersonalInventory', { shopId: State.shopId }); });
        });

        // ── Buying: adding something ──
        $('#buylist-item-list').addEventListener('click', function (e) {
            var el = e.target.closest('.buylist-item');
            if (el) pickBuyItem(el.getAttribute('data-item'));
        });
        $('#buylist-price').addEventListener('input', function () {
            this.classList.remove('is-suggested');
            this.title = '';
            showBuyHint();
        });
        $('#buylist-clear-selection').addEventListener('click', clearBuyPick);
        $('#btn-add-buyitem').addEventListener('click', addBuyPick);

        // ── Ledger ──
        function moveMoney(event) {
            var amount = parseFloat($('#ledger-amount').value);
            if (!(amount > 0)) return say(t('amount_needed'), false);
            sendNUI(event, { shopId: State.shopId, amount: amount });
            $('#ledger-amount').value = '';
        }
        $('#btn-withdraw').addEventListener('click', function () { moveMoney('withdraw'); });
        $('#btn-deposit').addEventListener('click', function () { moveMoney('deposit'); });
        $('#btn-ledger-all').addEventListener('click', function () { $('#ledger-amount').value = cents(State.ledger); });
        $('#ledger-filter-type').addEventListener('change', function () { State.ledgerFilterType = this.value; askTransactions(); });
        $('#ledger-filter-range').addEventListener('change', function () { State.ledgerFilterRange = this.value; askTransactions(); });

        // ── Settings ──
        function saveName() {
            var name = $('#settings-name').value.trim();
            if (!name) return;
            State.nameSent = true;
            sendNUI('changeName', { shopId: State.shopId, name: name });
        }
        $('#btn-save-name').addEventListener('click', saveName);

        $('#settings-blip').addEventListener('change', function () {
            State.blip = this.checked ? 1 : 0;
            $('#settings-blip-label').textContent = this.checked ? 'Visible' : 'Hidden';
            sendNUI('setBlip', { shopId: State.shopId, blip: State.blip });
        });
        $('#btn-save-blipsprite').addEventListener('click', function () {
            State.blipSprite = $('#settings-blipsprite').value.trim();
            sendNUI('setBlipSprite', { shopId: State.shopId, spriteName: State.blipSprite });
        });
        $('#btn-save-webhook').addEventListener('click', function () {
            sendNUI('setWebhook', { shopId: State.shopId, url: $('#settings-webhook').value.trim() });
        });

        // More slots: the same on the Settings and the Storeroom tab.
        function buySlots(btn, box) {
            var amount = parseInt(box.value, 10);
            if (!(amount > 0)) return say(t('amount_needed'), false);
            var go = function () { sendNUI('upgradeSlots', { shopId: State.shopId, amount: amount }); };
            if (State.upgradeCost > 0) makeSure(btn, go); else go();
        }
        $('#settings-upgrade-amount').addEventListener('input', updateUpgradeTotal);
        $('#btn-upgrade-slots').addEventListener('click', function () { buySlots(this, $('#settings-upgrade-amount')); });
        $('#storage-upgrade-amount').addEventListener('input', updateStorageUpgradeTotal);
        $('#btn-storage-upgrade').addEventListener('click', function () { buySlots(this, $('#storage-upgrade-amount')); });

        $('#btn-move-shop').addEventListener('click', function () {
            makeSure(this, function () { closeUI(); sendNUI('relocate', { shopId: State.shopId }); });
        });

        // ── Employees ──
        $('#btn-refresh-emp').addEventListener('click', function () { sendNUI('getEmployees', { shopId: State.shopId }); });
        $('#emp-clear-selection').addEventListener('click', clearHire);
        $('#btn-hire-employee').addEventListener('click', function () {
            if (!State.empSelectedPlayer) return;
            sendNUI('addEmployee', {
                shopId: State.shopId,
                charId: State.empSelectedPlayer.charId,
                name:   State.empSelectedPlayer.name,
                role:   $('#emp-role-select').value || 'employee',
            });
            clearHire();
        });
    });

    function clearHire() {
        State.empSelectedPlayer = null;
        $('#emp-add-form').classList.add('hidden');
        $$('.emp-player-row').forEach(function (r) { r.classList.remove('selected'); });
    }

    /* ========================================================================
       WHAT THE BUTTONS DO
       ======================================================================== */

    /* The suggested price, into the box it is written under. */
    function useHint(btn) {
        var use = btn.getAttribute('data-use');
        if (!use) return;
        var cell = btn.closest('td, .form-group');
        var box = cell && cell.querySelector('input[type=number]');
        if (!box) return;
        box.value = cents(use);
        box.dispatchEvent(new Event('input', { bubbles: true }));
        box.focus();
    }

    /* Something was sent for this item: what was typed for it is let go of when
       its count changes, and kept if the server says no. */
    function sent(where, name) { State.sent[where + '|' + name] = true; }
    function settle(where, before, after, boxes) {
        Object.keys(State.sent).forEach(function (key) {
            if (key.indexOf(where + '|') !== 0) return;
            var name = key.slice(where.length + 1), a = findItem(before, name), b = findItem(after, name);
            if ((a ? a.itemcount : 0) === (b ? b.itemcount : 0)) return;
            delete State.sent[key];
            forget.apply(null, [name].concat(boxes));
        });
    }

    function addToShelf(name) {
        var it = findItem(State.personalItems, name);
        if (!it || !askingCell('bag-price', name).ok) return;
        var price = askedPrice('bag-price', name), qty = price && askedAmount('bag-qty', name, it.itemcount);
        if (!qty) return;
        sent('bag', name);
        sendNUI('addItemToShop', { shopId: State.shopId, itemName: name, quantity: qty, price: price });
    }

    function takeBack(name) {
        var it = findItem(State.inventory, name), qty = it && askedAmount('shelf-take', name, it.itemcount);
        if (!qty) return;
        sent('shelf', name);
        sendNUI('removeStockItem', { shopId: State.shopId, itemName: name, quantity: qty });
    }

    function addToStoreroom(name) {
        var it = findItem(State.personalItems, name), qty = it && askedAmount('stash-qty', name, it.itemcount);
        if (!qty) return;
        sent('bag', name);
        sendNUI('addToStorage', { shopId: State.shopId, itemName: name, quantity: qty });
    }

    function takeFromStoreroom(name) {
        var it = findItem(State.soldItems, name), qty = it && askedAmount('store-qty', name, it.itemcount);
        if (!qty) return;
        sent('store', name);
        sendNUI('takeFromStorage', { shopId: State.shopId, itemName: name, quantity: qty });
    }

    function shelveFromStoreroom(name) {
        var it = findItem(State.soldItems, name);
        if (!it) return;
        var price = askedPrice('store-price', name), qty = price && askedAmount('store-qty', name, it.itemcount);
        if (!qty) return;
        sent('store', name);
        sendNUI('shelveFromStorage', { shopId: State.shopId, itemName: name, quantity: qty, price: price });
    }

    /* Max: how many can be taken (what is there, capped by how many more the
       player can carry), which only the server knows.  Without an answer, all. */
    function storeroomMax(name) {
        var it = findItem(State.soldItems, name);
        if (!it) return;
        sendNUI('storageMaxQty', { itemName: name }).then(function (resp) {
            var n = (resp && typeof resp.max === 'number') ? resp.max : it.itemcount;
            State.typed['store-qty|' + name] = String(Math.max(0, Math.floor(n)));
            renderSoldItems();
        });
    }

    function addBuyPick() {
        var pick = State.buylistSelected;
        if (!pick) return;
        var price = parseFloat($('#buylist-price').value), amount = parseInt($('#buylist-amount').value, 10);
        if (!(price > 0)) return say(t('price_needed'), false);
        if (!(amount > 0)) return say(t('amount_needed'), false);
        forget(pick.name, 'buy-price', 'buy-amount');
        sendNUI('addBuyItem', { shopId: State.shopId, item: pick.name, label: pick.label, price: price, amount: amount });
        clearBuyPick();
    }

    /* ========================================================================
       EMPLOYEE MANAGEMENT — RENDER
       ======================================================================== */

    function renderEmployees() {
        var tbody = $('#employees-tbody');
        var data = State.employeeData;
        var directEmployees = (data && data.directEmployees) ? data.directEmployees : [];
        var jobEmployees    = (data && data.jobEmployees)    ? data.jobEmployees    : [];
        var onlinePlayers   = (data && data.onlinePlayers)   ? data.onlinePlayers   : [];

        // Shop wages: the Pay column and the Clerk role exist only when they are on.
        var wages = (data && data.wages && data.wages.enabled) ? data.wages : null;
        var wt    = wages ? (wages.text || {}) : {};
        var payTh = $('#emp-pay-th');
        if (payTh) {
            payTh.textContent = wt.column || '';
            payTh.classList.toggle('hidden', !wages);
        }
        var hireClerk = $('#emp-role-clerk');
        if (hireClerk) {
            hireClerk.textContent = wt.clerk || '';
            hireClerk.hidden = hireClerk.disabled = !wages;
            if (!wages && $('#emp-role-select').value === 'clerk') $('#emp-role-select').value = 'employee';
            dressSelect($('#emp-role-select'));
        }

        // ── Current employees table ──
        var html = '';
        if (directEmployees.length === 0 && jobEmployees.length === 0) {
            html = '<tr><td class="empty-cell" colspan="' + (wages ? 5 : 4) + '">No employees yet.</td></tr>';
        } else {
            // Job-based employees (read-only)
            jobEmployees.forEach(function (emp) {
                html += '<tr>' +
                    '<td>' + escapeHtml(emp.name || ('ID: ' + emp.charidentifier)) + '</td>' +
                    '<td><span class="emp-role-badge role-' + (emp.role || 'employee') + '">' + capitalize(emp.role || 'employee') + '</span></td>' +
                    '<td><span class="emp-source-badge emp-source-job">Via Job</span></td>' +
                    (wages ? '<td></td>' : '') +
                    '<td class="cell-mid"><em style="color:var(--text-secondary);font-size:11px">Managed via job</em></td>' +
                    '</tr>';
            });
            // Direct employees (editable)
            var sj = (data && data.shopJob) ? data.shopJob : null;
            directEmployees.forEach(function (emp) {
                var cid = escapeHtml(String(emp.charidentifier));
                // With a shop job, the job grade this role is given.
                var gradeNote = '';
                if (sj && sj.job && emp.grade !== undefined && emp.grade !== null && sj.text && sj.text.grade) {
                    gradeNote = ' <span style="color:var(--text-secondary);font-size:11px">' +
                        escapeHtml(sj.text.grade.replace('%s', emp.grade)) + '</span>';
                }
                var role = typed('emp-role', cid, emp.role);
                html += '<tr>' +
                    '<td>' + escapeHtml(emp.name || ('ID: ' + cid)) + '</td>' +
                    '<td>' +
                        '<select class="input-field emp-role-change" data-char="' + cid + '">' +
                            '<option value="employee"' + (role === 'employee' ? ' selected' : '') + '>Employee</option>' +
                            '<option value="manager"' + (role === 'manager'  ? ' selected' : '') + '>Manager</option>' +
                            ((wages || role === 'clerk') ? '<option value="clerk"' + (role === 'clerk' ? ' selected' : '') + '>' + escapeHtml(wt.clerk || 'Clerk') + '</option>' : '') +
                        '</select>' + gradeNote +
                    '</td>' +
                    '<td><span class="emp-source-badge emp-source-direct">Direct</span></td>' +
                    (wages ?
                        '<td>' +
                            '<div class="emp-pay">' +
                                '<input type="number" min="0" step="0.01" class="input-field emp-wage" data-char="' + cid + '" data-keep="emp-wage" data-id="' + cid + '"' +
                                    ' value="' + typed('emp-wage', cid, emp.wage > 0 ? emp.wage : '') + '"' +
                                    ' placeholder="' + escapeHtml(wt.wage) + '" title="' + escapeHtml(wt.wageTip) + '">' +
                                '<input type="number" min="0" step="0.01" class="input-field emp-daily" data-char="' + cid + '" data-keep="emp-daily" data-id="' + cid + '"' +
                                    ' value="' + typed('emp-daily', cid, emp.dailyMax > 0 ? emp.dailyMax : '') + '"' +
                                    ' placeholder="' + escapeHtml(wt.daily) + '" title="' + escapeHtml(wt.dailyTip) + '">' +
                            '</div>' +
                            '<div class="emp-pay-note">' + escapeHtml(emp.payNote || '') + '</div>' +
                        '</td>' : '') +
                    '<td><div class="row-actions">' +
                        '<button class="btn-submit emp-save-role-btn" data-char="' + cid + '">Save</button>' +
                        '<button class="btn-danger emp-remove-btn" data-char="' + cid + '">Remove</button>' +
                    '</div></td>' +
                    '</tr>';
            });
        }
        paint(tbody, html);
        $$('.emp-role-change').forEach(function (sel) {
            dressSelect(sel);
            sel.addEventListener('change', function () { State.typed['emp-role|' + this.getAttribute('data-char')] = this.value; });
        });

        // Bind save-role buttons.  The character id stays text: RSG and QBR
        // ids are citizenids such as 'ABC12345', which parseInt turned into NaN.
        $$('.emp-save-role-btn').forEach(function (btn) {
            btn.addEventListener('click', function () {
                var charId = this.getAttribute('data-char');
                var sel   = null;
                $$('.emp-role-change').forEach(function (s) {
                    if (s.getAttribute('data-char') === charId) sel = s;
                });
                var role  = sel ? sel.value : 'employee';
                sendNUI('setEmployeeRole', { shopId: State.shopId, charId: charId, role: role });
                if (wages) {
                    var wageVal = '', dailyVal = '';
                    $$('.emp-wage').forEach(function (i) { if (i.getAttribute('data-char') === charId) wageVal = i.value; });
                    $$('.emp-daily').forEach(function (i) { if (i.getAttribute('data-char') === charId) dailyVal = i.value; });
                    sendNUI('setEmployeePay', { shopId: State.shopId, charId: charId, wage: wageVal, dailyMax: dailyVal });
                }
                forget(charId, 'emp-role', 'emp-wage', 'emp-daily');
            });
        });

        // Bind remove buttons
        $$('.emp-remove-btn').forEach(function (btn) {
            btn.addEventListener('click', function () {
                var charId = this.getAttribute('data-char');
                makeSure(this, function () { sendNUI('removeEmployee', { shopId: State.shopId, charId: charId }); });
            });
        });

        renderShopJob(data && data.shopJob);

        // ── Online player list ──
        var playerList = $('#emp-add-player-list');
        var search = State.empSearch.toLowerCase();
        var filtered = onlinePlayers.filter(function (p) {
            if (!search) return true;
            return (p.name || '').toLowerCase().indexOf(search) !== -1 ||
                   String(p.charId).indexOf(search) !== -1;
        });

        if (filtered.length === 0) {
            playerList.innerHTML = '<p class="emp-hint">' + (onlinePlayers.length === 0 ? 'No online players.' : 'No matching players.') + '</p>';
        } else {
            var phtml = '';
            filtered.forEach(function (p) {
                phtml += '<div class="emp-player-row" data-char="' + escapeHtml(String(p.charId)) + '" data-name="' + escapeHtml(p.name) + '">' +
                    '<span class="emp-player-name">' + escapeHtml(p.name) + '</span>' +
                    '<span class="emp-player-id">#' + escapeHtml(String(p.charId)) + '</span>' +
                    '</div>';
            });
            playerList.innerHTML = phtml;
        }

        // Bind player-row click → select for hiring
        $$('.emp-player-row').forEach(function (row) {
            row.addEventListener('click', function () {
                $$('.emp-player-row').forEach(function (r) { r.classList.remove('selected'); });
                this.classList.add('selected');
                State.empSelectedPlayer = {
                    // Text, not parseInt: RSG/QBR ids are citizenids.
                    charId: this.getAttribute('data-char'),
                    name:   this.getAttribute('data-name'),
                };
                $('#emp-selected-name').textContent = State.empSelectedPlayer.name;
                $('#emp-add-form').classList.remove('hidden');
            });
        });
    }

    /* ========================================================================
       EMPLOYEE MANAGEMENT — SHOP JOB (Config.ShopJobs)
       A locked, read-only title for everyone who sees this tab, admins too.
       Only server staff change a shop's job, with /pmshopjob.
       ======================================================================== */

    function renderShopJob(sj) {
        var box = $('#emp-shopjob');
        if (!box) return;
        if (!sj || !sj.enabled) {
            box.classList.add('hidden');
            return;
        }
        var t = sj.text || {};
        var title = $('#emp-shopjob-title');
        if (sj.job) {
            var name = (sj.label && sj.label !== sj.job) ? (sj.label + ' (' + sj.job + ')') : sj.job;
            title.textContent = (t.locked || 'Shop job: %s').replace('%s', name) + ' \uD83D\uDD12 ' + (t.setBy || '');
        } else {
            title.textContent = t.none || '';
        }
        box.title = t.tooltip || '';
        box.classList.remove('hidden');
    }

    function capitalize(str) {
        return str ? str.charAt(0).toUpperCase() + str.slice(1) : str;
    }

    function updateUpgradeTotal() {
        unsure($('#btn-upgrade-slots'));
        var amount = parseInt($('#settings-upgrade-amount').value, 10) || 0;
        $('#settings-upgrade-total').textContent = '$' + (amount * State.upgradeCost).toFixed(2);
    }

    /* ========================================================================
       CUSTOMER SHOP INTERFACE — STATE
       ======================================================================== */

    var CustState = {
        visible: false,
        shopId: 0,
        shopName: '',
        shopType: 0,       // 1=static, 2=player, 3=society
        buyItems: [],      // items available for purchase  { itemname, itemlabel, itemcount, itemprice, category }
        sellBuyList: [],   // items the shop wants to buy   { name, label, price, amount, category }
        playerItems: [],   // player's inventory            { itemname, itemlabel, itemcount }
        categories: [],    // available category names
        buySearch: '',
        sellSearch: '',
        buyCategory: '',
        sellCategory: '',
        showOwnedOnly: true,
        shopLedger: 0,         // shop funds available (player-owned/society only)
        shopMaxSlots: 0,       // max storage slots
        shopStoredCount: 0,    // current items stored in shop
    };

    // Buy tab layout: 'list' (the table) or 'grid' (tiles plus a detail bar).
    // Remembered per player in the NUI's local storage.  Storage can be
    // unavailable, in which case the default is used and nothing breaks.
    var BUY_VIEW_KEY = 'poggy_markets.buyView';
    CustState.buyView = (function () {
        try { return localStorage.getItem(BUY_VIEW_KEY) === 'grid' ? 'grid' : 'list'; }
        catch (e) { return 'list'; }
    })();
    CustState.gridSelected = null;   // item name chosen in the grid
    CustState.gridQty = 1;           // quantity typed in the detail bar

    /* ========================================================================
       CUSTOMER — NUI MESSAGE HANDLER CASES
       ======================================================================== */

    window.addEventListener('message', function (event) {
        var data = event.data;
        switch (data.type) {
            case 'custOpen':
                if (data.imageBase) IMG_BASE = data.imageBase;
                custOpenUI(data);
                break;
            case 'custClose':
                custCloseUI();
                break;
            case 'custRefreshPlayerItems':
                if (data.playerItems) {
                    CustState.playerItems = data.playerItems;
                    renderCustSellList();
                }
                break;
            case 'custRefreshShopData':
                if (data.buyItems) CustState.buyItems = data.buyItems;
                if (data.sellBuyList) CustState.sellBuyList = data.sellBuyList;
                if (data.playerItems) CustState.playerItems = data.playerItems;
                if (data.categories) {
                    CustState.categories = data.categories;
                    populateCategoryDropdowns();
                }
                if (data.shopLedger !== undefined) CustState.shopLedger = data.shopLedger;
                CustState.sellRoom = data.sellRoom;
                CustState.sellFull = data.sellFull;
                CustState.sellAfter = data.sellAfter;
                if (data.shopMaxSlots !== undefined) CustState.shopMaxSlots = data.shopMaxSlots;
                if (data.shopStoredCount !== undefined) CustState.shopStoredCount = data.shopStoredCount;
                renderCustBuyList();
                renderCustSellList();
                break;
        }
    });

    /* ========================================================================
       CUSTOMER — OPEN / CLOSE
       ======================================================================== */

    function custOpenUI(data) {
        CustState.visible      = true;
        CustState.shopId       = data.shopId || 0;
        CustState.shopName     = data.shopName || 'Shop';
        CustState.shopType     = data.shopType || 1;
        CustState.buyItems     = data.buyItems || [];
        CustState.sellBuyList  = data.sellBuyList || [];
        CustState.sellRoom     = data.sellRoom;
        CustState.sellFull     = data.sellFull;
        CustState.sellAfter    = data.sellAfter;
        CustState.playerItems  = data.playerItems || [];
        CustState.categories   = data.categories || [];
        CustState.buySearch    = '';
        CustState.sellSearch   = '';
        CustState.buyCategory  = '';
        CustState.sellCategory = '';
        CustState.showOwnedOnly = true;
        CustState.gridSelected = null;
        CustState.gridQty = 1;
        CustState.shopLedger     = data.shopLedger || 0;
        CustState.shopMaxSlots   = data.shopMaxSlots || 0;
        CustState.shopStoredCount = data.shopStoredCount || 0;

        // Capitals come from the stylesheet, so a skin can show the name as typed.
        $('#cust-shop-title').textContent = CustState.shopName;
        var inspectBtn = $('#cust-btn-inspect');
        if (inspectBtn) inspectBtn.classList.toggle('hidden', data.canInspect !== true);
        $('#cust-buy-search').value = '';
        $('#cust-sell-search').value = '';
        $('#cust-sell-owned-toggle').checked = true;

        populateCategoryDropdowns();
        custSwitchTab(CustState.buyItems.length > 0 ? 'buy' : 'sell');
        renderCustBuyList();
        renderCustSellList();

        $('#customer-container').classList.remove('hidden');
    }

    function populateCategoryDropdowns() {
        var cats = CustState.categories || [];
        var buySelect = $('#cust-buy-category');
        var sellSelect = $('#cust-sell-category');
        var optionsHtml = '<option value="">All Categories</option>';
        cats.forEach(function (c) {
            optionsHtml += '<option value="' + escapeHtml(c) + '">' + escapeHtml(c.charAt(0).toUpperCase() + c.slice(1)) + '</option>';
        });
        if (buySelect) { buySelect.innerHTML = optionsHtml; buySelect.value = ''; }
        if (sellSelect) { sellSelect.innerHTML = optionsHtml; sellSelect.value = ''; }
    }

    function custCloseUI() {
        CustState.visible = false;
        $('#customer-container').classList.add('hidden');
    }

    /* ========================================================================
       CUSTOMER — TAB SWITCHING
       ======================================================================== */

    function custSwitchTab(tabName) {
        $$('.cust-tab-btn').forEach(function (btn) {
            btn.classList.toggle('active', btn.getAttribute('data-cust-tab') === tabName);
        });
        $$('.cust-tab-content').forEach(function (tc) {
            tc.classList.toggle('active', tc.id === 'cust-tab-' + tabName);
        });
    }

    /* ========================================================================
       CUSTOMER — RENDER BUY LIST
       ======================================================================== */

    /* Unlimited: an NPC store item with no stock set (count -1).  An NPC store
       item with stock set (1.14.0) shows its real count, like a player shop. */
    function custUnlimited(it) {
        return CustState.shopType === 1 && !((it.itemcount || 0) >= 0);
    }

    function renderCustBuyList() {
        var tbody = $('#cust-buy-tbody');
        var filtered = custFilteredBuyItems();

        // The grid is a second layout over the same data, so search, the
        // category filter and post-purchase refreshes all drive it for free.
        applyBuyView();
        if (CustState.buyView === 'grid') {
            renderCustBuyGrid(filtered);
            return;
        }

        if (filtered.length === 0) {
            tbody.innerHTML = '<tr><td class="empty-cell" colspan="6">No items available for purchase</td></tr>';
            return;
        }

        var html = '';
        filtered.forEach(function (it) {
            var stock = custUnlimited(it) ? '∞' : (it.itemcount || 0);
            var stockClass = '';
            if (!custUnlimited(it)) {
                if ((it.itemcount || 0) === 0) stockClass = ' class="cust-stock-out"';
                else if ((it.itemcount || 0) < 5) stockClass = ' class="cust-stock-low"';
            }
            var maxQty = custBuyMaxQty(it);
            var unitPrice = it.itemprice || 0;

            html += '<tr>' +
                '<td><div class="item-cell">' + itemImgTag(it.itemname) + '<span>' + escapeHtml(niceLabel(it.itemname, it.itemlabel)) + '</span></div></td>' +
                '<td style="text-align:center"' + stockClass + '>' + stock + '</td>' +
                '<td style="text-align:right">' + custPriceHtml(it) + '</td>' +
                '<td style="text-align:center">' +
                    '<div class="cust-qty-group">' +
                        '<input type="number" class="input-field cust-buy-qty" data-item="' + escapeHtml(it.itemname) + '" data-price="' + unitPrice + '" value="1" min="1" max="' + maxQty + '">' +
                        '<button class="btn-max cust-buy-max-btn" data-item="' + escapeHtml(it.itemname) + '" data-max="' + maxQty + '">Max</button>' +
                    '</div>' +
                '</td>' +
                '<td style="text-align:right" class="cust-buy-total-cell" data-item="' + escapeHtml(it.itemname) + '">' + fmt(custTotal(it, 1)) + '</td>' +
                '<td style="text-align:center">' +
                    '<button class="cust-btn-buy" data-item="' + escapeHtml(it.itemname) + '" data-label="' + escapeHtml(niceLabel(it.itemname, it.itemlabel)) + '" data-price="' + unitPrice + '">Buy</button>' +
                '</td>' +
                '</tr>';
        });
        tbody.innerHTML = html;

        // Bind qty change → update total cell
        $$('.cust-buy-qty').forEach(function (inp) {
            function updateTotal() {
                var itemName = inp.getAttribute('data-item');
                var qty = parseInt(inp.value) || 1;
                var item = custFindBuyItem(itemName);
                var cell = $('td.cust-buy-total-cell[data-item="' + itemName + '"]');
                if (cell && item) cell.textContent = fmt(custTotal(item, qty));
            }
            inp.addEventListener('input', updateTotal);
            inp.addEventListener('change', updateTotal);
        });

        // Bind Max buttons: the server says how many can actually be bought.
        $$('.cust-buy-max-btn').forEach(function (btn) {
            btn.addEventListener('click', function () {
                var itemName = this.getAttribute('data-item');
                var fallback = parseInt(this.getAttribute('data-max')) || 1;
                custAskMax(itemName, fallback, function (max) {
                    var input = $('input.cust-buy-qty[data-item="' + itemName + '"]');
                    if (!input) return;
                    input.max = Math.max(1, max);
                    input.value = max;
                    input.dispatchEvent(new Event('input'));
                });
            });
        });

        // Bind Buy buttons
        $$('.cust-btn-buy').forEach(function (btn) {
            btn.addEventListener('click', function () {
                var itemName = this.getAttribute('data-item');
                var label = this.getAttribute('data-label');
                var price = parseFloat(this.getAttribute('data-price')) || 0;
                var input = $('input.cust-buy-qty[data-item="' + itemName + '"]');
                var qty = parseInt(input.value) || 1;
                if (qty < 1) return;
                sendNUI('custBuyItem', {
                    shopId: CustState.shopId,
                    shopType: CustState.shopType,
                    itemName: itemName,
                    label: label,
                    qty: qty,
                    price: price,
                });
            });
        });
    }

    /* ========================================================================
       CUSTOMER — BUY GRID
       A second layout for the Buy tab: a 4-wide grid of tiles with the chosen
       item's details and Buy button pinned underneath.  It reads the same
       filtered list and sends the same custBuyItem call as the table.
       ======================================================================== */

    function custFilteredBuyItems() {
        var search = CustState.buySearch.toLowerCase();
        var catFilter = CustState.buyCategory;
        return CustState.buyItems.filter(function (it) {
            if (!custUnlimited(it) && (it.itemcount || 0) <= 0) return false;
            if (catFilter && (it.category || 'default') !== catFilter) return false;
            if (!search) return true;
            return (it.itemname || '').toLowerCase().indexOf(search) !== -1 ||
                   (it.itemlabel || '').toLowerCase().indexOf(search) !== -1;
        });
    }

    /* What Max offers before the server answers, or if it never does: the
       stock, or 999 at a store with unlimited stock.  How many the player can
       carry is only known server-side (poggy_core), so Max asks for it; see
       custAskMax.  Shared by the table and the grid. */
    function custBuyMaxQty(it) {
        return custUnlimited(it) ? 999 : Math.max(1, it.itemcount || 1);
    }

    /* Max: ask the server how many the customer can buy right now (the stock,
       capped by how many more they can carry) and hand that to `apply`.
       Falls back to `fallback` when no answer comes. */
    function custAskMax(itemName, fallback, apply) {
        sendNUI('custMaxQty', { itemName: itemName }).then(function (resp) {
            var n = (resp && typeof resp.max === 'number') ? resp.max : fallback;
            apply(Math.max(0, Math.floor(n)));
        });
    }

    function custFindBuyItem(name) {
        for (var i = 0; i < CustState.buyItems.length; i++) {
            if (CustState.buyItems[i].itemname === name) return CustState.buyItems[i];
        }
        return null;
    }

    /* A discount another script gives this player (1.10.0): percent off the
       first discountUnits units.  The server works the real charge out itself. */
    function custTotal(it, qty) {
        var unit = it.itemprice || 0;
        var pct = Math.min(100, it.discount || 0);
        if (!pct) return unit * qty;
        var n = Math.min(qty, Math.max(1, it.discountUnits || 1));
        return Math.round((unit * (100 - pct) / 100 * n + unit * (qty - n)) * 100) / 100;
    }
    function custPriceHtml(it) {
        var unit = it.itemprice || 0;
        if (!(it.discount > 0)) return fmt(unit);
        var now = custTotal(it, 1);
        return '<s class="cust-price-was">' + fmt(unit) + '</s> <span class="cust-price-now">' +
            (now > 0 ? fmt(now) : 'Free') + '</span>' +
            (it.discountLabel ? '<span class="cust-price-why">' + escapeHtml(it.discountLabel) + '</span>' : '');
    }

    function setBuyView(view) {
        CustState.buyView = (view === 'grid') ? 'grid' : 'list';
        try { localStorage.setItem(BUY_VIEW_KEY, CustState.buyView); } catch (e) { /* not persisted */ }
        renderCustBuyList();
    }

    /* Show whichever layout is chosen and light up its toggle button. */
    function applyBuyView() {
        var grid = CustState.buyView === 'grid';
        $$('.cust-view-btn').forEach(function (btn) {
            btn.classList.toggle('active', btn.getAttribute('data-cust-view') === CustState.buyView);
        });
        var table = $('#cust-buy-table-wrapper');
        var gridWrap = $('#cust-buy-grid-wrapper');
        var selection = $('#cust-grid-selection');
        if (table) table.classList.toggle('hidden', grid);
        if (gridWrap) gridWrap.classList.toggle('hidden', !grid);
        if (selection) selection.classList.toggle('hidden', !grid);
    }

    function renderCustBuyGrid(filtered) {
        var gridEl = $('#cust-buy-grid');
        if (!gridEl) return;
        hideGridTip();   // the tiles are about to be rebuilt

        // Keep the chosen item across refreshes (every purchase re-renders),
        // but let it go once it is sold out or filtered away.
        var stillThere = CustState.gridSelected && filtered.some(function (it) {
            return it.itemname === CustState.gridSelected;
        });
        if (!stillThere) {
            CustState.gridSelected = null;
            CustState.gridQty = 1;
        }

        if (filtered.length === 0) {
            gridEl.innerHTML = '<div class="cust-grid-empty">No items available for purchase</div>';
            renderCustGridSelection();
            return;
        }

        var html = '';
        filtered.forEach(function (it) {
            var unlimited = custUnlimited(it);
            var count = it.itemcount || 0;
            // Stock badge only when there is more than one.  Unlimited NPC
            // stock would put the same badge on every tile, so it is left off;
            // the detail bar still shows it as infinite.
            var badge = (!unlimited && count > 1)
                ? '<span class="cust-grid-qty">' + count + '</span>'
                : '';
            var selected = (it.itemname === CustState.gridSelected) ? ' selected' : '';
            // Image only.  Name, price and stock live in the detail bar below.
            html += '<button type="button" class="cust-grid-tile' + selected + '" data-item="' + escapeHtml(it.itemname) + '">' +
                itemImgTag(it.itemname) + badge +
                '</button>';
        });
        gridEl.innerHTML = html;
        renderCustGridSelection();
    }

    /* The detail bar under the grid: item, stock, price, qty, total and Buy. */
    function renderCustGridSelection() {
        var panel = $('#cust-grid-selection');
        if (!panel) return;

        var it = CustState.gridSelected ? custFindBuyItem(CustState.gridSelected) : null;
        if (!it) {
            panel.innerHTML = '<div class="cust-sel-empty">Select an item to see its details.</div>';
            return;
        }

        var unlimited = custUnlimited(it);
        var count = it.itemcount || 0;
        var stockClass = '';
        if (!unlimited) {
            if (count === 0) stockClass = ' cust-stock-out';
            else if (count < 5) stockClass = ' cust-stock-low';
        }
        var price = it.itemprice || 0;
        var max = custBuyMaxQty(it);
        var qty = Math.min(Math.max(1, CustState.gridQty || 1), max);
        CustState.gridQty = qty;
        var label = niceLabel(it.itemname, it.itemlabel);

        panel.innerHTML =
            '<div class="cust-sel-item">' + itemImgTag(it.itemname) +
                '<span class="cust-sel-name">' + escapeHtml(label) + '</span>' +
            '</div>' +
            '<div class="cust-sel-stat"><span class="cust-sel-key">Stock</span>' +
                '<span class="cust-sel-val' + stockClass + '">' + (unlimited ? '∞' : count) + '</span></div>' +
            '<div class="cust-sel-stat"><span class="cust-sel-key">Price</span>' +
                '<span class="cust-sel-val">' + custPriceHtml(it) + '</span></div>' +
            '<div class="cust-sel-stat"><span class="cust-sel-key">Qty</span>' +
                '<div class="cust-qty-group">' +
                    '<input type="number" class="input-field" id="cust-sel-qty" value="' + qty + '" min="1" max="' + max + '">' +
                    '<button type="button" class="btn-max" id="cust-sel-max">Max</button>' +
                '</div></div>' +
            '<div class="cust-sel-stat"><span class="cust-sel-key">Total</span>' +
                '<span class="cust-sel-val cust-sel-total" id="cust-sel-total">' + fmt(custTotal(it, qty)) + '</span></div>' +
            '<button type="button" class="cust-btn-buy cust-sel-buy" id="cust-sel-buy">Buy</button>';

        var qtyInput = $('#cust-sel-qty');
        var totalEl = $('#cust-sel-total');
        function readQty() {
            var n = parseInt(qtyInput.value, 10);
            return isNaN(n) ? 1 : n;
        }
        function updateTotal() {
            CustState.gridQty = readQty();
            totalEl.textContent = fmt(custTotal(it, Math.max(1, CustState.gridQty)));
        }
        qtyInput.addEventListener('input', updateTotal);
        qtyInput.addEventListener('change', function () {
            // Settle the typed value into range once the player is done typing.
            qtyInput.value = Math.min(Math.max(1, readQty()), max);
            updateTotal();
        });
        $('#cust-sel-max').addEventListener('click', function () {
            custAskMax(it.itemname, max, function (n) {
                max = Math.max(1, n);      // typed amounts are held to this from now on
                qtyInput.max = max;
                qtyInput.value = n;
                updateTotal();
            });
        });
        $('#cust-sel-buy').addEventListener('click', function () {
            var n = readQty();
            if (n < 1) return;
            CustState.gridQty = 1;   // the refresh after buying starts from 1
            sendNUI('custBuyItem', {
                shopId: CustState.shopId,
                shopType: CustState.shopType,
                itemName: it.itemname,
                label: label,
                qty: n,
                price: price,
            });
        });
    }

    /* Hover tooltip for the grid: the tile's name and price, since the tiles
       show only the image.  One shared element sits just above the hovered
       tile.  It lives outside the scrolling grid, so the top row's tooltip is
       never cut off. */
    function showGridTip(tile) {
        var tip = $('#cust-grid-tip');
        var it = custFindBuyItem(tile.getAttribute('data-item'));
        // offsetParent is null while the Buy tab is hidden.
        if (!tip || !tip.offsetParent || !it) { hideGridTip(); return; }

        tip.innerHTML =
            '<span class="cust-grid-tip-name">' + escapeHtml(niceLabel(it.itemname, it.itemlabel)) + '</span>' +
            '<span class="cust-grid-tip-price">' + custPriceHtml(it) + '</span>';

        // Centre it on the tile's top edge; the CSS lifts it clear of the tile.
        // Rects are in screen pixels and left/top in the panel's own pixels,
        // which differ if the panel is ever scaled.
        var host = tip.offsetParent;
        var hostRect = host.getBoundingClientRect();
        var tileRect = tile.getBoundingClientRect();
        var scale = host.offsetWidth ? hostRect.width / host.offsetWidth : 1;
        tip.style.left = ((tileRect.left + tileRect.width / 2 - hostRect.left) / scale - host.clientLeft) + 'px';
        tip.style.top = ((tileRect.top - hostRect.top) / scale - host.clientTop) + 'px';
        tip.classList.add('show');
    }

    function hideGridTip() {
        var tip = $('#cust-grid-tip');
        if (tip) tip.classList.remove('show');
    }

    /* ========================================================================
       CUSTOMER — RENDER SELL LIST
       ======================================================================== */

    /* How many of `name` the player is carrying.
       Keyed lower-case on purpose: catalogs and item tables disagree about
       casing far too often, and a mismatch here silently reads as "you have 0"
       for an item sitting in the player's satchel. */
    function custPlayerHeld(name) {
        var want = String(name || '').toLowerCase();
        var total = 0;
        (CustState.playerItems || []).forEach(function (pi) {
            if (String(pi.itemname || '').toLowerCase() === want) {
                total += (pi.itemcount || 0);
            }
        });
        return total;
    }

    /* What `qty` of something bring at this store (1.15.0).  The stores pay one
       player the full price up to an amount (sellRoom) and a share of it after
       that (sellAfter); the server works it out the same way when they sell.
       Returns { pay, full }: the money, and how many went at the full price. */
    function custSellPay(price, qty, room, fresh) {
        price = Number(price) || 0;
        qty = Math.max(0, qty || 0);
        var after = CustState.sellAfter;
        if (typeof room !== 'number' || !(after > 0) || price <= 0 || CustState.shopType !== 1) {
            return { pay: Math.round(price * qty * 100) / 100, full: qty };
        }
        var n = Math.floor(room / price + 1e-6);
        if (n < 1 && fresh) n = 1;
        n = Math.min(n, qty);
        var pay = Math.round(price * n * 100) / 100;
        if (n < qty) pay = Math.round((pay + Math.max(0.01, price * (qty - n) * after)) * 100) / 100;
        return { pay: pay, full: n };
    }

    function renderCustSellList() {
        var tbody = $('#cust-sell-tbody');
        var totalBar = $('#cust-sell-total-bar');
        var search = CustState.sellSearch.toLowerCase();
        var catFilter = CustState.sellCategory;

        var playerHeld = custPlayerHeld;

        // Filter the buy list
        var filtered = CustState.sellBuyList.filter(function (bi) {
            var playerHas = playerHeld(bi.name);
            // If showOwnedOnly, only show items player has
            if (CustState.showOwnedOnly && playerHas <= 0) return false;
            if (catFilter && (bi.category || 'default') !== catFilter) return false;
            if (!search) return true;
            return (bi.name || '').toLowerCase().indexOf(search) !== -1 ||
                   (bi.label || '').toLowerCase().indexOf(search) !== -1;
        });

        if (filtered.length === 0) {
            tbody.innerHTML = '<tr><td class="empty-cell" colspan="6">' +
                (CustState.sellBuyList.length === 0 ? 'This shop does not buy items' : 'No matching items') +
                '</td></tr>';
            totalBar.innerHTML = '';
            return;
        }

        var html = '';
        var totalPreview = 0;
        var roomLeft = CustState.sellRoom, roomFresh = CustState.sellFull === true, eased = false;
        var isPlayerShop = (CustState.shopType === 2 || CustState.shopType === 3);
        var simLedger = CustState.shopLedger || 0;
        var simStored = CustState.shopStoredCount || 0;
        var simMaxSlots = CustState.shopMaxSlots || 999999;
        var ledgerCapped = false;
        var slotsCapped = false;

        filtered.forEach(function (bi) {
            var playerHas = playerHeld(bi.name);
            // amount < 0 means the shop will take as many as you have; only a
            // positive number is a real cap.
            var wanted = (typeof bi.amount === 'number' && bi.amount >= 0)
                ? bi.amount : Infinity;
            var maxSell = Math.max(0, Math.min(playerHas, wanted));
            var defaultQty = Math.max(1, CustState.showOwnedOnly ? maxSell : 1);

            // Simulate server-side constraints for player-owned/society shops
            var previewQty = (playerHas > 0 ? maxSell : 0);
            if (isPlayerShop && previewQty > 0) {
                var lineCost = (bi.price || 0) * previewQty;
                // Check ledger
                if (lineCost > simLedger) {
                    previewQty = Math.floor(simLedger / (bi.price || 1));
                    if (previewQty < maxSell) ledgerCapped = true;
                }
                // Check slot space
                var slotsLeft = simMaxSlots - simStored;
                if (previewQty > slotsLeft) {
                    previewQty = Math.max(0, slotsLeft);
                    slotsCapped = true;
                }
                var actualCost = Math.round((bi.price || 0) * previewQty * 100) / 100;
                totalPreview += actualCost;
                simLedger -= actualCost;
                simStored += previewQty;
            } else {
                var line = custSellPay(bi.price, previewQty, roomLeft, roomFresh);
                totalPreview += line.pay;
                if (line.full < previewQty) eased = true;
                if (typeof roomLeft === 'number' && line.full > 0) {
                    roomLeft = Math.max(0, roomLeft - (bi.price || 0) * line.full);
                    roomFresh = false;
                }
            }
            // Past their amount the store pays less for the next one: show that price.
            var one = custSellPay(bi.price, 1, CustState.sellRoom, CustState.sellFull === true);
            var paysLess = one.full < 1;

            // A store with a limit on this item says how many more it takes
            // (1.14.0); one that is full says so, and nothing can be sold.
            var wantsNote = '';
            if (wanted === 0) {
                wantsNote = '<span class="cust-sell-wants cust-stock-out">Full for now</span>';
            } else if (wanted !== Infinity && !isPlayerShop) {
                wantsNote = '<span class="cust-sell-wants cust-stock-low">Takes ' + wanted + ' more</span>';
            } else if (paysLess) {
                wantsNote = '<span class="cust-sell-wants cust-stock-low">Pays less for now</span>';
            }

            html += '<tr>' +
                '<td><div class="item-cell">' + itemImgTag(bi.name) + '<span>' + escapeHtml(niceLabel(bi.name, bi.label)) + '</span>' + wantsNote + '</div></td>' +
                '<td style="text-align:center">' + fmt(paysLess ? one.pay : bi.price) + '</td>' +
                '<td style="text-align:center">' + playerHas + '</td>' +
                '<td style="text-align:center">' +
                    '<div class="cust-qty-group">' +
                        '<input type="number" class="input-field cust-sell-qty" data-item="' + escapeHtml(bi.name) + '" data-price="' + (bi.price || 0) + '" value="' + defaultQty + '" min="1" max="' + Math.max(1, maxSell) + '"' + (maxSell <= 0 ? ' disabled' : '') + '>' +
                        '<button class="btn-max cust-sell-max-btn" data-item="' + escapeHtml(bi.name) + '" data-max="' + maxSell + '"' + (maxSell <= 0 ? ' disabled' : '') + '>Max</button>' +
                    '</div>' +
                '</td>' +
                '<td style="text-align:right" class="cust-sell-total-cell" data-item="' + escapeHtml(bi.name) + '">' +
                    fmt(custSellPay(bi.price, maxSell > 0 ? defaultQty : 0, CustState.sellRoom, CustState.sellFull === true).pay) +
                '</td>' +
                '<td style="text-align:center">' +
                    '<button class="cust-btn-sell" data-item="' + escapeHtml(bi.name) + '" data-label="' + escapeHtml(niceLabel(bi.name, bi.label)) + '" data-price="' + (bi.price || 0) + '"' + (maxSell <= 0 ? ' disabled' : '') + '>Sell</button>' +
                    (maxSell > 0 ? ' <button class="cust-btn-sell-all-row" data-item="' + escapeHtml(bi.name) + '" data-label="' + escapeHtml(niceLabel(bi.name, bi.label)) + '" data-price="' + (bi.price || 0) + '" data-max="' + maxSell + '">Sell All</button>' : '') +
                '</td>' +
                '</tr>';
        });
        tbody.innerHTML = html;

        // Total bar
        // The stores may have only so much for one seller (1.15.0): never
        // promise more than they will pay.
        var roomCapped = !isPlayerShop && !(CustState.sellAfter > 0) && typeof CustState.sellRoom === 'number' && totalPreview > CustState.sellRoom;
        if (roomCapped) totalPreview = CustState.sellRoom;
        if (totalPreview > 0) {
            var suffix = '';
            if (roomCapped) suffix = ' (all this store will take for now)';
            if (eased) suffix = ' (they pay less after buying a lot from you; the full price comes back with time)';
            if (ledgerCapped) suffix = ' (limited by shop funds)';
            else if (slotsCapped) suffix = ' (limited by shop storage)';
            totalBar.innerHTML = '<span>Potential total if you sell everything: <strong>' + fmt(totalPreview) + '</strong>' + suffix + '</span>';
        } else {
            totalBar.innerHTML = '';
        }

        // Bind sell max buttons
        // Keep the earnings cell in step with the qty box.
        function updateSellTotal(itemName) {
            var input = $('input.cust-sell-qty[data-item="' + itemName + '"]');
            var cell  = $('td.cust-sell-total-cell[data-item="' + itemName + '"]');
            if (!input || !cell) return;
            var qty   = parseInt(input.value) || 0;
            var price = parseFloat(input.getAttribute('data-price')) || 0;
            cell.textContent = fmt(custSellPay(price, qty, CustState.sellRoom, CustState.sellFull === true).pay);
        }

        $$('.cust-sell-qty').forEach(function (inp) {
            inp.addEventListener('input', function () {
                var max = parseInt(this.getAttribute('max')) || 1;
                var v   = parseInt(this.value) || 0;
                // Clamp here as well as in the markup: typing straight into a
                // number field bypasses min/max entirely.
                if (v > max) { this.value = max; }
                if (v < 1 && this.value !== '') { this.value = 1; }
                updateSellTotal(this.getAttribute('data-item'));
            });
        });

        $$('.cust-sell-max-btn').forEach(function (btn) {
            btn.addEventListener('click', function () {
                var itemName = this.getAttribute('data-item');
                var max = parseInt(this.getAttribute('data-max')) || 1;
                var input = $('input.cust-sell-qty[data-item="' + itemName + '"]');
                if (input) input.value = Math.max(1, max);
                updateSellTotal(itemName);
            });
        });

        // Bind sell buttons (single item)
        $$('.cust-btn-sell').forEach(function (btn) {
            btn.addEventListener('click', function () {
                var itemName = this.getAttribute('data-item');
                var label = this.getAttribute('data-label');
                var price = parseFloat(this.getAttribute('data-price')) || 0;
                var input = $('input.cust-sell-qty[data-item="' + itemName + '"]');
                var qty = parseInt(input.value) || 1;
                if (qty < 1) return;
                sendNUI('custSellItem', {
                    shopId: CustState.shopId,
                    shopType: CustState.shopType,
                    itemName: itemName,
                    label: label,
                    qty: qty,
                    price: price,
                });
            });
        });

        // Bind "Sell All" per-row buttons
        $$('.cust-btn-sell-all-row').forEach(function (btn) {
            btn.addEventListener('click', function () {
                var itemName = this.getAttribute('data-item');
                var label = this.getAttribute('data-label');
                var price = parseFloat(this.getAttribute('data-price')) || 0;
                var max = parseInt(this.getAttribute('data-max')) || 1;
                sendNUI('custSellItem', {
                    shopId: CustState.shopId,
                    shopType: CustState.shopType,
                    itemName: itemName,
                    label: label,
                    qty: max,
                    price: price,
                });
            });
        });
    }

    /* ========================================================================
       CUSTOMER — EVENT BINDINGS (inside DOMContentLoaded)
       ======================================================================== */

    document.addEventListener('DOMContentLoaded', function () {

        // ── Close button ──
        var custInspect = $('#cust-btn-inspect');
        if (custInspect) {
            custInspect.addEventListener('click', function () {
                sendNUI('custInspect', {});
            });
        }
        var custClose = $('#cust-btn-close');
        if (custClose) {
            custClose.addEventListener('click', function () {
                sendNUI('custClose', {});
                custCloseUI();
            });
        }

        // ── ESC key (extend existing handler) ──
        document.addEventListener('keydown', function (e) {
            if (e.key === 'Escape' && CustState.visible) {
                sendNUI('custClose', {});
                custCloseUI();
            }
        });

        // ── Tab switching ──
        $$('.cust-tab-btn').forEach(function (btn) {
            btn.addEventListener('click', function () {
                custSwitchTab(this.getAttribute('data-cust-tab'));
            });
        });

        // ── Buy search ──
        var custBuySearch = $('#cust-buy-search');
        if (custBuySearch) {
            custBuySearch.addEventListener('input', function () {
                CustState.buySearch = this.value;
                renderCustBuyList();
            });
        }

        // ── Buy category filter ──
        var custBuyCat = $('#cust-buy-category');
        if (custBuyCat) {
            custBuyCat.addEventListener('change', function () {
                CustState.buyCategory = this.value;
                renderCustBuyList();
            });
        }

        // ── Buy layout: list or grid ──
        $$('.cust-view-btn').forEach(function (btn) {
            btn.addEventListener('click', function () {
                setBuyView(this.getAttribute('data-cust-view'));
            });
        });

        // ── Grid: choosing a tile ──
        // One delegated listener, because the tiles are rebuilt on every refresh.
        var custBuyGrid = $('#cust-buy-grid');
        if (custBuyGrid) {
            custBuyGrid.addEventListener('click', function (e) {
                var tile = e.target.closest('.cust-grid-tile');
                if (!tile) return;
                var name = tile.getAttribute('data-item');
                if (name !== CustState.gridSelected) CustState.gridQty = 1;
                CustState.gridSelected = name;
                $$('.cust-grid-tile').forEach(function (t) {
                    t.classList.toggle('selected', t === tile);
                });
                renderCustGridSelection();
            });

            // ── Grid: hover tooltip with the name and price ──
            custBuyGrid.addEventListener('mouseover', function (e) {
                var tile = e.target.closest('.cust-grid-tile');
                if (tile) showGridTip(tile);
                else hideGridTip();     // over a gap between tiles
            });
            custBuyGrid.addEventListener('mouseleave', hideGridTip);
        }
        // Scrolling slides the tiles out from under the tooltip.
        var custBuyGridWrap = $('#cust-buy-grid-wrapper');
        if (custBuyGridWrap) custBuyGridWrap.addEventListener('scroll', hideGridTip);

        // ── Sell search ──
        var custSellSearch = $('#cust-sell-search');
        if (custSellSearch) {
            custSellSearch.addEventListener('input', function () {
                CustState.sellSearch = this.value;
                renderCustSellList();
            });
        }

        // ── Sell category filter ──
        var custSellCat = $('#cust-sell-category');
        if (custSellCat) {
            custSellCat.addEventListener('change', function () {
                CustState.sellCategory = this.value;
                renderCustSellList();
            });
        }

        // ── Toggle "Only my items" ──
        var custToggle = $('#cust-sell-owned-toggle');
        if (custToggle) {
            custToggle.addEventListener('change', function () {
                CustState.showOwnedOnly = this.checked;
                renderCustSellList();
            });
        }

        // ── Global "Sell All" button ──
        var custSellAllBtn = $('#cust-sell-all-btn');
        if (custSellAllBtn) {
            custSellAllBtn.addEventListener('click', function () {
                var sellList = [];
                CustState.sellBuyList.forEach(function (bi) {
                    var playerHas = custPlayerHeld(bi.name);
                    if (playerHas <= 0) return;
                    var cap = (typeof bi.amount === 'number' && bi.amount >= 0) ? bi.amount : playerHas;
                    var qty = Math.min(playerHas, cap);
                    if (qty <= 0) return;
                    sellList.push({
                        itemName: bi.name,
                        label: bi.label || bi.name,
                        qty: qty,
                        price: bi.price || 0,
                    });
                });

                if (sellList.length === 0) return;

                sendNUI('custSellAll', {
                    shopId: CustState.shopId,
                    shopType: CustState.shopType,
                    items: sellList,
                });
            });
        }
    });

})();
