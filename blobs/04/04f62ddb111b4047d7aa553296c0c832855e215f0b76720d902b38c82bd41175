// ── Clock & Weather, on the area-of-play plaque ─────────────────────────
// Receives { hour, minute, weather } from the client and renders, on the
// plaque's details line:
//   - a drawn sun or moon, with a 2D spin when day turns to night and back
//   - the time with AM/PM, the sun or moon tinted for the time of day
//   - a drawn weather icon (no label: the line stays short)
// Icons are drawn in currentColor, never emoji, so they look the same on
// every PC and follow the theme.

(function () {
    'use strict';

    // ── Drawn icons (24×24, stroked) ─────────────────────────────────
    function svg(body) {
        return '<svg viewBox="0 0 24 24">' + body + '</svg>';
    }
    var CLOUD_LOW  = '<path d="M7 18h10a4 4 0 0 0 .5-7.97A6 6 0 0 0 6.1 10.5 3.75 3.75 0 0 0 7 18z"/>';
    var CLOUD_HIGH = '<path d="M7 14h10a4 4 0 0 0 .5-7.97A6 6 0 0 0 6.1 6.5 3.75 3.75 0 0 0 7 14z"/>';
    var ICONS = {
        sun:   svg('<circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/>'),
        moon:  svg('<path d="M20 14.5A8 8 0 1 1 9.5 4a6.5 6.5 0 0 0 10.5 10.5z"/>'),
        cloud: svg(CLOUD_LOW),
        fog:   svg('<path d="M4 8h16M3 12h18M5 16h14M8 20h8"/>'),
        rain:  svg(CLOUD_HIGH + '<path d="M8 17l-1 3M12 17l-1 3M16 17l-1 3"/>'),
        storm: svg(CLOUD_HIGH + '<path d="M13 15l-2 3.5h3L12 22"/>'),
        snow:  svg('<path d="M12 3v18M4.2 7.5l15.6 9M4.2 16.5l15.6-9M10 4.5l2 2 2-2M10 19.5l2-2 2 2"/>'),
        wind:  svg('<path d="M3 8h11a3 3 0 1 0-3-3M3 16h14a3 3 0 1 1-3 3M3 12h7"/>'),
    };

    // ── Weather → icon ───────────────────────────────────────────────
    // 'sky' is the sun by day and the moon by night.
    var weatherIcons = {
        sunny: 'sky', highpressure: 'sky', clear: 'sky', extrasunny: 'sky',
        clouds: 'cloud', misty: 'fog', overcast: 'cloud', overcastdark: 'cloud',
        fog: 'fog',
        drizzle: 'rain', shower: 'rain', rain: 'rain',
        thunder: 'storm', thunderstorm: 'storm', hurricane: 'storm',
        hail: 'snow', snow: 'snow', snowlight: 'snow', sleet: 'snow',
        blizzard: 'wind', groundblizzard: 'wind', whiteout: 'wind', sandstorm: 'wind',
    };

    // ── DOM refs ─────────────────────────────────────────────────────
    var widget      = document.getElementById('clock-widget');
    var celestialEl = document.getElementById('clock-celestial');
    var weatherIcon = document.getElementById('clock-weather-icon');
    var timeText    = document.getElementById('clock-time-text');

    if (!widget) return;

    var lastWeather = 'sunny';
    var wasNight    = null;   // null = first update, true/false after
    var spinTimer   = null;
    var shownWeather = null;

    // ── Trigger a 2D spin, swapping the icon at the halfway point ────
    function spinTransition(icon) {
        if (spinTimer) { clearTimeout(spinTimer); spinTimer = null; }

        celestialEl.classList.remove('spinning');
        void celestialEl.offsetWidth;   // restart the animation
        celestialEl.classList.add('spinning');

        spinTimer = setTimeout(function () {
            celestialEl.innerHTML = icon;
        }, 400);

        setTimeout(function () {
            celestialEl.classList.remove('spinning');
            spinTimer = null;
        }, 850);
    }

    function update(hour, minute, weather) {
        var h24 = hour + minute / 60;
        var isNight = (h24 < 5.5 || h24 >= 20);

        // ── Sun or moon: spin when day↔night changes ────────────────
        var target = isNight ? ICONS.moon : ICONS.sun;
        if (wasNight === null) {
            celestialEl.innerHTML = target;
        } else if (isNight !== wasNight) {
            spinTransition(target);
        }
        wasNight = isNight;

        // ── Time-of-day class for the tint ──────────────────────────
        widget.classList.remove('daytime', 'nighttime', 'sunrise', 'sunset');
        if (h24 >= 5.5 && h24 < 7)       widget.classList.add('sunrise');
        else if (h24 >= 7 && h24 < 18)    widget.classList.add('daytime');
        else if (h24 >= 18 && h24 < 20)   widget.classList.add('sunset');
        else                               widget.classList.add('nighttime');

        // ── Time ────────────────────────────────────────────────────
        var h12    = hour % 12 || 12;
        var ampm   = hour < 12 ? 'AM' : 'PM';
        var minStr = minute < 10 ? '0' + minute : '' + minute;
        timeText.textContent = h12 + ':' + minStr + ' ' + ampm;

        // ── Weather icon: clear skies are already the sun or moon ───
        lastWeather = weather || lastWeather;
        var kind = weatherIcons[lastWeather] || 'sky';
        if (kind === 'sky') kind = null;
        if (kind !== shownWeather) {
            weatherIcon.innerHTML = kind ? ICONS[kind] : '';
            weatherIcon.style.display = kind ? '' : 'none';
            shownWeather = kind;
        }

        widget.style.display = 'inline-flex';
    }

    // ── Listen for NUI messages ──────────────────────────────────────
    window.addEventListener('message', function (event) {
        if (event.data.type === 'updateClockWeather') {
            update(
                event.data.hour    || 0,
                event.data.minute  || 0,
                event.data.weather || null
            );
        }
    });
})();
