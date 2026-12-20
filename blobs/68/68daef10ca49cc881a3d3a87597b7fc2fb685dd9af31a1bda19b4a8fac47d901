/* ==========================================================================
   poggy_crafting — the still's place on this page.

   The still is its own page (still.html, built from ui-src/ by tools/ui-vue).
   This file shows it in a frame over the game the first time a still message
   arrives (never at join), passes it every message whose type starts "still",
   and hides it again on "stillHide". The still page's own calls reach this
   script's NUI callbacks straight from the frame (RedM routes them by address).

   The crafting browser on this page is not touched: it ignores every "still*"
   type, and this file ignores everything else.
   ========================================================================== */
(function () {
    'use strict';

    var frame = null, ready = false, queue = [];

    function make() {
        if (frame) return frame;
        frame = document.createElement('iframe');
        frame.id = 'view-still';
        frame.className = 'pc-still-frame';
        frame.setAttribute('title', 'Still');
        frame.setAttribute('allowtransparency', 'true');
        var s = frame.style;
        s.position = 'fixed'; s.left = '0'; s.top = '0'; s.width = '100%'; s.height = '100%';
        s.border = '0'; s.margin = '0'; s.padding = '0'; s.zIndex = '9000'; s.display = 'none';
        s.background = 'transparent';
        frame.addEventListener('load', function () {
            ready = true;
            var q = queue; queue = [];
            q.forEach(send);
            if (frame.style.display === 'block') focusFrame();
        });
        frame.src = 'still.html';
        document.body.appendChild(frame);
        return frame;
    }

    function send(m) {
        if (!frame) return;
        if (!ready) { queue.push(m); return; }
        try { frame.contentWindow.postMessage(m, '*'); } catch (e) { /* the frame is gone: nothing to tell */ }
    }

    function focusFrame() {
        setTimeout(function () {
            try { frame.focus(); frame.contentWindow.focus(); } catch (err) { /* no focus: the mouse still works */ }
        }, 50);
    }

    window.addEventListener('message', function (e) {
        if (e.source && frame && e.source === frame.contentWindow) return;   // its own posts are not ours to pass on
        // Only the game (no source, or this page itself) and poggy_core's host
        // page above us may open, close or push to the still: never another frame.
        if (e.source && e.source !== window && e.source !== window.parent) return;
        var m = e.data || {};
        var type = typeof m.type === 'string' ? m.type : '';
        if (type.indexOf('still') !== 0) return;

        if (type === 'stillShow') {
            make();
            frame.style.display = 'block';
            focusFrame();
        }
        // Nothing to pass on before the still has ever been shown: the frame is
        // only made for a player who actually walks up to one.
        if (!frame) return;
        send(m);
        if (type === 'stillHide') {
            frame.style.display = 'none';
            try { frame.blur(); } catch (err) { /* nothing focused */ }
        }
    });
})();
