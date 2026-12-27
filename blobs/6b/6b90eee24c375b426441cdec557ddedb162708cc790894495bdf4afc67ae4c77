/* ================================================================
   poggy_emotes - the shared emotes window.

   Three things to choose, in this order: the emote, which of its two
   parts is yours, and who with. script.js owns the page and the menu;
   it hands this window what it needs and passes the keys on.
   ================================================================ */

(function () {
  'use strict';

  // The shipped groups in their order; an owner's own come after them.
  var GROUP_ORDER = ['close', 'dance', 'sit', 'photo'];

  function byId(id) { return document.getElementById(id); }

  function make(tag, className, text) {
    var node = document.createElement(tag);
    if (tag === 'button') node.type = 'button';
    if (className) node.className = className;
    if (text !== undefined) node.textContent = text;
    return node;
  }

  /* ctx: state (the page's own), post, back, close, favourite, highlight, distance */
  window.SharedEmotes = function (ctx) {
    var el = {
      panel: byId('shared'), title: byId('sh-title'), back: byId('sh-back'), close: byId('sh-close'),
      search: byId('sh-search'), clear: byId('sh-clear'), chips: byId('sh-chips'),
      pane: byId('sh-list-pane'), list: byId('sh-list'), empty: byId('sh-empty'),
      hint: byId('sh-hint'), detail: byId('sh-detail'), name: byId('sh-name'), cmd: byId('sh-cmd'),
      parts: byId('sh-parts'), you: byId('sh-you'), them: byId('sh-them'), youTag: byId('sh-you-tag'),
      themTag: byId('sh-them-tag'), swap: byId('sh-swap-text'), same: byId('sh-same'), seat: byId('sh-seat'),
      who: byId('sh-who'), people: byId('sh-people'), nobody: byId('sh-nobody'), keys: byId('sh-keys')
    };

    var open = false;
    var fromMenu = false;   // Esc and the back button go back to where the player came from
    var group = 'all';
    var query = '';
    var chosen = null;      // the emote
    var parts = {};         // emote name -> the part the player took, "a" or "b"
    var people = null;      // who is near, or null until the game has answered
    var person = -1;        // the row in `people` under the cursor
    var peopleTimer = null;
    var previewTimer = null;
    var visible = [];

    function text(key, fallback) { return ctx.state.strings[key] || fallback; }
    function emotes() { return ctx.state.emotes.filter(function (e) { return e.shared; }); }
    function partOf(emote) { return parts[emote.name] || emote.part || 'a'; }

    // ── What to list ──────────────────────────────────────────────

    function groups() {
      var seen = {}, list = [];
      emotes().forEach(function (e) {
        if (seen[e.group]) return;
        seen[e.group] = true;
        list.push({ key: e.group, label: e.groupLabel });
      });
      function rank(g) {
        var at = GROUP_ORDER.indexOf(g.key);
        return at !== -1 ? at : (g.key === 'other' ? 99 : 50);
      }
      return list.map(function (g, i) { return { g: g, i: i }; })
        .sort(function (a, b) { return rank(a.g) - rank(b.g) || a.i - b.i; })
        .map(function (x) { return x.g; });
    }

    function compute() {
      var rows = [];
      groups().forEach(function (g) {
        if (!query && group !== 'all' && group !== g.key) return;
        emotes().forEach(function (e) {
          if (e.group !== g.key) return;
          if (query && e.label.toLowerCase().indexOf(query) === -1 && e.name.indexOf(query) === -1) return;
          rows.push(e);
        });
      });
      visible = rows;
    }

    // ── Drawing ───────────────────────────────────────────────────

    function drawChips() {
      el.chips.textContent = '';
      var list = groups();
      el.chips.classList.toggle('hidden', list.length < 2);
      [{ key: 'all', label: text('sharedAll', 'All') }].concat(list).forEach(function (g) {
        var chip = make('button', 'filter chip' + (!query && g.key === group ? ' on' : ''), g.label);
        chip.addEventListener('click', function () {
          group = g.key;
          clearSearch();
          el.pane.scrollTop = 0;
          drawLeft();
        });
        el.chips.appendChild(chip);
      });
    }

    function drawList() {
      el.list.textContent = '';
      var last = null;
      visible.forEach(function (emote) {
        if (!query && group === 'all' && emote.group !== last) {
          last = emote.group;
          var head = make('li', 'group-head');
          head.appendChild(make('span', 'group-name', emote.groupLabel));
          el.list.appendChild(head);
        }
        var row = make('li', 'emote' + (chosen && emote.name === chosen.name ? ' cursor' : ''));
        row.dataset.name = emote.name;
        var label = make('span', 'emote-label');
        label.appendChild(ctx.highlight(emote.label, query));
        row.appendChild(label);
        if (ctx.state.options.favourites) {
          var star = make('button', 'star' + (emote.favourite ? ' on' : ''), emote.favourite ? '★' : '☆');
          star.title = emote.favourite ? text('favouriteDrop', 'Remove from favourites') : text('favouriteAdd', 'Add to favourites');
          star.addEventListener('click', function (event) {
            event.stopPropagation();
            ctx.favourite(emote);
            drawList();
          });
          row.appendChild(star);
        }
        row.addEventListener('click', function () { person = -1; choose(emote); });
        el.list.appendChild(row);
      });
      el.empty.classList.toggle('hidden', visible.length > 0);
      el.empty.textContent = text('noResults', 'No emote matches that.');
    }

    function drawLeft() {
      compute();
      drawChips();
      drawList();
    }

    function drawDetail() {
      el.hint.classList.toggle('hidden', chosen !== null);
      el.detail.classList.toggle('hidden', chosen === null);
      if (!chosen) return;

      el.name.textContent = chosen.label;
      el.cmd.textContent = '/' + (ctx.state.options.sharedCommand || 'e') + ' ' + chosen.name;
      var two = chosen.parts;
      el.parts.classList.toggle('hidden', !two);
      el.same.classList.toggle('hidden', !!two);
      if (two) {
        var mineIsB = partOf(chosen) === 'b';
        el.you.textContent = two[mineIsB ? 1 : 0];
        el.them.textContent = two[mineIsB ? 0 : 1];
      }
      el.seat.classList.toggle('hidden', !chosen.seat);
      drawPeople();
    }

    function drawPeople() {
      el.people.textContent = '';
      (people || []).forEach(function (one, index) {
        var row = make('li', 'emote person' + (index === person ? ' cursor' : ''));
        row.appendChild(make('span', 'emote-label', one.name));
        row.appendChild(make('span', 'group-dist', ctx.distance(one.dist)));
        row.appendChild(make('span', 'ask-tag', text('sharedAsk', 'Ask')));
        row.addEventListener('click', function () { ask(one); });
        row.addEventListener('mouseenter', function () { point(index); });
        el.people.appendChild(row);
      });
      el.nobody.classList.toggle('hidden', people === null || people.length > 0);
    }

    // ── Choosing ──────────────────────────────────────────────────

    function watch(now) {
      if (!chosen || !ctx.state.options.preview) return;
      var what = { name: chosen.name, part: chosen.parts ? partOf(chosen) : null };
      if (previewTimer) clearTimeout(previewTimer);
      previewTimer = setTimeout(function () { ctx.post('preview', what); }, now ? 0 : 120);
    }

    function choose(emote, quietly) {
      chosen = emote;
      var rows = el.list.querySelectorAll('.emote');
      for (var i = 0; i < rows.length; i++) {
        var on = !!emote && rows[i].dataset.name === emote.name;
        rows[i].classList.toggle('cursor', on);
        if (on) rows[i].scrollIntoView({ block: 'nearest' });
      }
      drawDetail();
      if (!quietly) watch();
    }

    function swap() {
      if (!chosen || !chosen.parts) return;
      parts[chosen.name] = partOf(chosen) === 'a' ? 'b' : 'a';
      drawDetail();
      watch(true);
    }

    // The person under the cursor gets a ring at their feet in the game.
    function point(index) {
      person = index;
      var rows = el.people.querySelectorAll('.person');
      for (var i = 0; i < rows.length; i++) rows[i].classList.toggle('cursor', i === index);
      if (rows[index]) rows[index].scrollIntoView({ block: 'nearest' });
      ctx.post('sharedMark', { id: people && people[index] ? people[index].id : null });
    }

    function ask(one) {
      if (!chosen) return;
      ctx.post('sharedAsk', { name: chosen.name, id: one.id, part: partOf(chosen) });
    }

    function clearSearch() {
      query = '';
      el.search.value = '';
      el.clear.classList.add('hidden');
    }

    // ── The keyboard ──────────────────────────────────────────────

    function move(step) {
      if (person >= 0 && people && people.length) {
        point((person + step + people.length) % people.length);
        return;
      }
      if (visible.length === 0) return;
      var at = -1;
      visible.forEach(function (e, i) { if (chosen && e.name === chosen.name) at = i; });
      at = at === -1 ? (step > 0 ? 0 : visible.length - 1) : (at + step + visible.length) % visible.length;
      choose(visible[at]);
    }

    function key(event) {
      switch (event.key) {
        case 'Escape':
          event.preventDefault();
          if (person >= 0) point(-1);
          else if (query) { clearSearch(); drawLeft(); }
          else if (fromMenu) ctx.back();
          else ctx.close();
          return;
        case 'ArrowDown': event.preventDefault(); move(1); return;
        case 'ArrowUp': event.preventDefault(); move(-1); return;
        case 'ArrowLeft':
        case 'ArrowRight':
          if (query) return;   // the arrows move the caret while a word is being typed
          event.preventDefault();
          swap();
          return;
        case 'Enter':
          event.preventDefault();
          if (document.activeElement && document.activeElement.tagName === 'BUTTON') document.activeElement.blur();
          if (person >= 0 && people && people[person]) ask(people[person]);
          else if (!chosen || (query && visible.indexOf(chosen) === -1)) { if (visible[0]) choose(visible[0]); }
          else if (people && people.length) point(0);
          return;
        case 'Backspace':
          if (el.search.value) return;
          event.preventDefault();
          ctx.post('cancel');
          return;
        default:
          if (ctx.state.hover && event.key.length === 1 && document.activeElement !== el.search) el.search.focus();
      }
    }

    // ── Wiring ────────────────────────────────────────────────────

    el.search.addEventListener('input', function () {
      query = el.search.value.trim().toLowerCase();
      el.clear.classList.toggle('hidden', !el.search.value);
      person = -1;
      drawLeft();
    });
    el.clear.addEventListener('click', function () { clearSearch(); drawLeft(); el.search.focus(); });
    el.parts.addEventListener('click', function () { swap(); el.search.focus(); });
    el.back.addEventListener('click', function () { ctx.back(); });
    el.close.addEventListener('click', function () { ctx.close(); });

    function askWhoIsNear() { ctx.post('sharedPeople'); }

    return {
      isOpen: function () { return open; },
      key: key,

      show: function (name, cameFromMenu) {
        open = true;
        fromMenu = cameFromMenu === true;
        group = 'all';
        person = -1;
        people = null;
        parts = {};
        clearSearch();

        el.title.textContent = text('sharedTitle', 'Shared emotes');
        el.back.textContent = '‹ ' + text('sharedBack', 'All emotes');
        el.search.placeholder = text('sharedSearch', 'Search shared emotes');
        el.hint.textContent = text('sharedChoose', 'Choose an emote from the list.');
        el.youTag.textContent = text('sharedYou', 'You');
        el.themTag.textContent = text('sharedThem', 'Them');
        el.swap.textContent = text('sharedSwitch', 'Switch parts');
        el.same.textContent = text('sharedSame', 'You both do the same.');
        el.seat.textContent = text('sharedSeat', '');
        el.who.textContent = text('sharedPick', 'Who with?');
        el.nobody.textContent = text('sharedNobody', 'Nobody is close enough.');
        el.keys.textContent = text('sharedKeys', '');

        chosen = null;
        el.panel.classList.remove('hidden');
        el.pane.scrollTop = 0;
        drawLeft();
        choose(emotes().filter(function (e) { return e.name === name; })[0] || null, true);
        // The stand-in needs a moment to appear when the window opens by itself.
        if (chosen) {
          if (previewTimer) clearTimeout(previewTimer);
          previewTimer = setTimeout(function () { watch(true); }, fromMenu ? 0 : 900);
        }
        el.search.focus();

        // People walk about, so the list keeps up while the window is open.
        askWhoIsNear();
        if (peopleTimer) clearInterval(peopleTimer);
        peopleTimer = setInterval(askWhoIsNear, 1000);
      },

      hide: function () {
        if (!open) return;
        open = false;
        el.panel.classList.add('hidden');
        if (peopleTimer) clearInterval(peopleTimer);
        if (previewTimer) clearTimeout(previewTimer);
        peopleTimer = previewTimer = null;
        ctx.post('sharedMark', {});
      },

      people: function (list) {
        if (!open) return;
        var at = person >= 0 && people && people[person] ? people[person].id : null;
        people = list || [];
        person = -1;
        people.forEach(function (one, i) { if (one.id === at) person = i; });
        if (at !== null && person === -1) ctx.post('sharedMark', {});
        if (chosen) drawPeople();
      },

      // A star changed, or the list was sent again.
      redraw: function () {
        if (!open) return;
        if (chosen) chosen = emotes().filter(function (e) { return e.name === chosen.name; })[0] || null;
        drawLeft();
      },

      focus: function () { el.search.focus(); },
      blur: function () { el.search.blur(); }
    };
  };
})();
