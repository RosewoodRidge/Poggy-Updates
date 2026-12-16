/* ==========================================================================
   poggy_police — the Ledger's place on this page.

   The Sheriff's Ledger is its own page (ledger.html, built from ui-src/ by
   tools/ui-vue). This file shows it in a frame over the game the first time a
   lawman opens it (never at join), passes it every "ledger:*" message the
   client sends, and hides it again. The page's own calls reach the script's
   NUI callbacks straight from the frame (RedM routes them by address).

   Nothing else on this page (alert cards, designer, duty card) is touched.
   ========================================================================== */
(function () {
    'use strict';

    var frame = null, ready = false, queue = [];

    function make() {
        if (frame) return frame;
        frame = document.createElement('iframe');
        frame.id = 'view-ledger';
        frame.className = 'pp-ledger-frame';
        frame.setAttribute('title', 'Ledger');
        frame.setAttribute('allowtransparency', 'true');
        var s = frame.style;
        s.position = 'fixed'; s.left = '0'; s.top = '0'; s.width = '100%'; s.height = '100%';
        s.border = '0'; s.margin = '0'; s.padding = '0'; s.zIndex = '50'; s.display = 'none';
        s.background = 'transparent';
        frame.addEventListener('load', function () {
            ready = true;
            var q = queue; queue = [];
            q.forEach(send);
        });
        frame.src = 'ledger.html';
        document.body.appendChild(frame);
        return frame;
    }

    function send(m) {
        if (!frame) return;
        if (!ready) { queue.push(m); return; }
        try { frame.contentWindow.postMessage(m, '*'); } catch (e) { /* the frame is gone: nothing to tell */ }
    }

    window.addEventListener('message', function (e) {
        if (e.source && frame && e.source === frame.contentWindow) return;   // its own posts are not ours to pass on
        // Only the game (no source, or this page itself) and our own parent may
        // open, close or push to the Ledger: never another frame on the page.
        if (e.source && e.source !== window && e.source !== window.parent) return;
        var m = e.data || {};
        var type = typeof m.type === 'string' ? m.type : '';
        if (type.indexOf('ledger:') !== 0) return;
        if (type === 'ledger:open') {
            make();
            frame.style.display = 'block';
            setTimeout(function () { try { frame.focus(); } catch (err) { /* no focus: the mouse still works */ } }, 50);
        }
        if (!frame) return;
        send(m);
        if (type === 'ledger:close') frame.style.display = 'none';
    });
})();
