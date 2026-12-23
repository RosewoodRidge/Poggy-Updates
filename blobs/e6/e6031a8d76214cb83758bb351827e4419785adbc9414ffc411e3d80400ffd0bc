const DEBUG = false;

if (!DEBUG) {
    console.log = function() {};
    console.warn = function() {};
}

// Music zones: one YouTube player per zone, so a track out of range keeps looping
// in silence and is mid-song when the player comes back.
const tracks = {};        // zone index -> see playTrack
let musicClock = null;    // server's music clock minus performance.now(), in ms
let youtubeReady = false;
let preferredQuality = 'small'; // Default to small (240p)

// ============================================
// Weapon Jam Sound System (Web Audio API)
// ============================================
let audioContext = null;
const jamSoundBuffers = {}; // Cache for decoded audio buffers

// Initialize Web Audio API context
function initAudioContext() {
    if (!audioContext) {
        audioContext = new (window.AudioContext || window.webkitAudioContext)();
        console.log("[Poggy WeaponJam] AudioContext initialized, state: " + audioContext.state);
    }
    // Resume if suspended (browser autoplay policy)
    if (audioContext.state === 'suspended') {
        audioContext.resume().then(() => {
            console.log("[Poggy WeaponJam] AudioContext resumed");
        }).catch(e => console.error("[Poggy WeaponJam] Error resuming AudioContext:", e));
    }
    return audioContext;
}

// Preload a jam sound file using Web Audio API
function preloadJamSound(soundFile) {
    if (jamSoundBuffers[soundFile]) return; // Already loaded
    
    const ctx = initAudioContext();
    const url = 'sfx/weaponjam/' + soundFile;
    
    fetch(url)
        .then(response => {
            if (!response.ok) {
                throw new Error(`HTTP error! status: ${response.status}`);
            }
            return response.arrayBuffer();
        })
        .then(arrayBuffer => ctx.decodeAudioData(arrayBuffer))
        .then(audioBuffer => {
            jamSoundBuffers[soundFile] = audioBuffer;
            console.log("[Poggy WeaponJam] Preloaded sound: " + soundFile);
        })
        .catch(err => {
            console.error("[Poggy WeaponJam] Error preloading sound " + soundFile + ":", err);
        });
}

// Play a weapon jam sound with volume based on distance
function playJamSound(soundFile, volume) {
    console.log("[Poggy WeaponJam] Playing sound: " + soundFile + " at volume: " + volume);
    
    const ctx = initAudioContext();
    
    // Check if we have the buffer cached
    if (jamSoundBuffers[soundFile]) {
        playBufferedSound(jamSoundBuffers[soundFile], volume);
    } else {
        const url = 'sfx/weaponjam/' + soundFile;
        // Load and play on the fly if not preloaded
        fetch(url)
            .then(response => {
                if (!response.ok) {
                    throw new Error(`HTTP error! status: ${response.status} (Check file path or restart server)`);
                }
                return response.arrayBuffer();
            })
            .then(arrayBuffer => ctx.decodeAudioData(arrayBuffer))
            .then(audioBuffer => {
                jamSoundBuffers[soundFile] = audioBuffer; // Cache it
                playBufferedSound(audioBuffer, volume);
            })
            .catch(err => {
                console.error("[Poggy WeaponJam] Error loading sound " + soundFile + ":", err);
            });
    }
}

// Play a decoded audio buffer with specified volume
function playBufferedSound(audioBuffer, volume) {
    const ctx = initAudioContext();
    
    // Create buffer source
    const source = ctx.createBufferSource();
    source.buffer = audioBuffer;
    
    // Create gain node for volume control
    const gainNode = ctx.createGain();
    gainNode.gain.value = Math.max(0, Math.min(1, volume));
    
    // Connect: source -> gain -> destination
    source.connect(gainNode);
    gainNode.connect(ctx.destination);
    
    // Play the sound
    source.start(0);
    console.log("[Poggy WeaponJam] Sound playing successfully");
}

// YouTube IFrame API ready callback
function onYouTubeIframeAPIReady() {
    youtubeReady = true;
    Object.keys(tracks).forEach(function(zone) { createTrackPlayer(tracks[zone]); });
}

function createTrackPlayer(track) {
    if (track.player) return;

    // YouTube replaces the inner element with its frame; the holder is ours to remove.
    track.holder = document.createElement('div');
    const slot = document.createElement('div');
    track.holder.appendChild(slot);
    document.getElementById('youtube-container').appendChild(track.holder);

    track.player = new YT.Player(slot, {
        height: '360',
        width: '640',
        playerVars: {
            'autoplay': 1,
            'controls': 0,
            'disablekb': 1,
            'fs': 0,
            'modestbranding': 1,
            'playsinline': 1,
            'rel': 0,
            'showinfo': 0,
            'origin': window.location.origin
        },
        events: {
            'onReady': function() {
                if (track.stopped) return;
                track.ready = true;
                applyVolume(track); // before the track loads: a silent one must never blip
                track.player.loadVideoById({
                    videoId: track.youtubeId,
                    startSeconds: track.length && musicClock !== null
                        ? clockPosition(track.length) : track.startSeconds,
                    suggestedQuality: preferredQuality
                });
            },
            'onStateChange': function(event) { onTrackStateChange(track, event.data); },
            'onError': function(event) {
                // 2: Invalid param, 5: HTML5 error, 100: Not found, 101/150: Embedded disallowed
                console.error("[Poggy Music] YouTube player error code:", event.data);
                if (event.data === 150 || event.data === 101) {
                    console.error("[Poggy Music] This video does not allow playback in embedded players.");
                }
            }
        }
    });
}

function onTrackStateChange(track, state) {
    if (track.stopped) return;

    if (state === YT.PlayerState.PLAYING) {
        track.player.setPlaybackQuality(preferredQuality);
        if (!track.playingSince) track.playingSince = performance.now();
        applyVolume(track);
    } else if (state === YT.PlayerState.ENDED) {
        // Loop from the top of the video.
        track.lastSeek = performance.now();
        track.player.seekTo(0, true);
        track.player.playVideo();
    } else if (state === YT.PlayerState.PAUSED) {
        // Nothing here pauses a track, so whatever did is undone.
        setTimeout(function() {
            if (!track.stopped && track.player.getPlayerState() === YT.PlayerState.PAUSED) {
                track.player.playVideo();
            }
        }, 1000);
    }
}

function applyVolume(track) {
    // A synced track is silent until it is at the right moment.
    if (track.ready) track.player.setVolume(track.placed ? Math.round(track.volume * 100) : 0);
}

// Where a video of this length is now, for every player on the server (seconds).
function clockPosition(length) {
    return ((performance.now() + musicClock) / 1000) % length;
}

function setMusicClock(clock) {
    if (typeof clock === 'number') musicClock = clock - performance.now();
}

// Keeps a synced track at the server's moment: placed exactly before it is heard,
// then moved only if it has slipped (a stalled connection).
function keepInStep(track) {
    if (!track.sync || track.stopped || !track.ready || !track.playingSince) return;
    if (track.player.getPlayerState() !== YT.PlayerState.PLAYING) return;

    const place = function() {
        if (track.placed) return;
        track.placed = true;
        applyVolume(track);
    };
    const now = performance.now();
    const info = track.player.getVideoData ? track.player.getVideoData() : null;
    const own = track.player.getDuration();
    if (info && info.isLive) return place(); // a live stream is already the same for all
    if (!own) return;

    if (!track.length && !track.reported) {
        track.reported = true;
        fetch(`https://${GetParentResourceName()}/musicLength`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ youtubeId: track.youtubeId, length: own })
        }).catch(function() {});
    }
    if (musicClock === null || !track.length) {
        // No answer from the server: play anyway rather than stay silent.
        if (now - track.playingSince > 5000) place();
        return;
    }

    // A seek needs a moment to settle; one that is being heard is not moved often.
    if (track.lastSeek && now - track.lastSeek < (track.placed ? 15000 : 1500)) return;

    // The agreed length, unless it is plainly not this video's.
    const length = Math.abs(track.length - own) <= 2 ? track.length : own;
    let behind = clockPosition(length) - track.player.getCurrentTime();
    if (behind > length / 2) behind -= length;
    if (behind < -length / 2) behind += length;

    const limit = track.placed && track.volume > 0 ? 1.5 : 0.4;
    if (Math.abs(behind) <= limit || (!track.placed && track.seeks >= 4)) return place();

    // Loading after a seek costs time; aim ahead by what the last one cost.
    if (track.seeks > 0 && !track.placed) track.lead = Math.max(0, Math.min(5, track.lead + behind));
    track.seeks++;
    track.lastSeek = now;
    track.player.seekTo((clockPosition(length) + track.lead) % length, true);
}

setInterval(function() {
    Object.keys(tracks).forEach(function(zone) { keepInStep(tracks[zone]); });
}, 500);

function playTrack(data) {
    if (tracks[data.zone]) stopTrack(data.zone);
    setMusicClock(data.clock);
    const track = {
        player: null,
        holder: null,
        ready: false,
        stopped: false,
        youtubeId: data.youtubeId,
        startSeconds: data.startSeconds || 0,
        volume: data.volume || 0,
        sync: data.sync === true,       // runs on the server's clock
        length: data.length || null,    // seconds, as agreed by the server
        placed: data.sync !== true,     // at the right moment, so it may be heard
        playingSince: 0,
        reported: false,
        lastSeek: 0,
        seeks: 0,
        lead: 0
    };
    tracks[data.zone] = track;
    if (youtubeReady) createTrackPlayer(track); // otherwise made when YouTube's script is ready
}

function stopTrack(zone) {
    const track = tracks[zone];
    if (!track) return;
    delete tracks[zone];
    track.stopped = true;
    if (track.player && track.player.destroy) {
        try { track.player.destroy(); } catch (e) { /* still loading: removing the holder ends it */ }
    }
    if (track.holder) track.holder.remove();
}

// Handle messages from client
window.addEventListener('message', function(event) {
    const data = event.data;
    console.log("[Poggy Music] NUI Message received type: " + data.type);
    
    switch(data.type) {
        case 'init':
            console.log("[Poggy Music] System initialized via NUI");
            if (data.quality) {
                preferredQuality = data.quality;
                console.log("[Poggy Music] Preferred quality set to: " + preferredQuality);
            }
            break;
            
        case 'play':
            playTrack(data);
            break;

        case 'stop':
            // One zone, or every zone when none is named.
            if (data.zone !== undefined) stopTrack(data.zone);
            else Object.keys(tracks).forEach(stopTrack);
            break;

        case 'musicClock':
            setMusicClock(data.clock);
            // A length told before the server was listening is told again.
            Object.keys(tracks).forEach(function(zone) { tracks[zone].reported = false; });
            break;

        case 'musicLength':
            Object.keys(tracks).forEach(function(zone) {
                if (tracks[zone].youtubeId === data.youtubeId) tracks[zone].length = data.length;
            });
            break;

        case 'updateVolume':
            if (tracks[data.zone]) {
                tracks[data.zone].volume = data.volume || 0;
                applyVolume(tracks[data.zone]);
            }
            break;

        case 'playJamSound':
            // Play weapon jam sound with specified volume
            if (data.sound && data.volume !== undefined) {
                playJamSound(data.sound, data.volume);
            }
            break;
        
        case 'preloadJamSounds':
            // Preload jam sounds on init for faster playback
            if (data.sounds && Array.isArray(data.sounds)) {
                data.sounds.forEach(function(soundFile) {
                    preloadJamSound(soundFile);
                });
            }
            break;
            
        case 'updateAOP':
            const aopDisplay = document.getElementById('aop-display');
            const aopText = document.getElementById('aop-text');
            const aopPlayers = document.getElementById('aop-players-count');
            
            if (data.away !== undefined) aopDisplay.classList.toggle('aop-away', data.away === true);
            if (data.visible && data.zoneName) {
                // The caption already says "Area of play": "Blackwater Zone" reads as "Blackwater".
                aopText.textContent = String(data.zoneName).replace(/\s+zone$/i, '') || data.zoneName;
                
                // Update player count if provided
                if (data.playerCount !== undefined) {
                    aopPlayers.textContent = data.playerCount;
                }
                
                aopDisplay.classList.add('visible');
                // "/aop hides this" shows for the first 20 seconds the box is up, then goes.
                if (!aopHelpTimer) {
                    aopHelpTimer = setTimeout(function () {
                        var help = document.getElementById('aop-help');
                        if (help) help.classList.add('done');
                    }, 20000);
                }
                console.log("[Poggy AOP] Displaying zone: " + data.zoneName);
            } else {
                aopDisplay.classList.remove('visible');
                console.log("[Poggy AOP] Hiding AOP display");
            }
            break;

        case 'aopRestart': {
            // Seconds to the next server restart; counted down here, put right on every refresh.
            aopRestartWarn = data.warnAfter || 300;
            aopRestartAt = (typeof data.seconds === 'number' && data.seconds > 0)
                ? Date.now() + data.seconds * 1000
                : null;
            drawAopRestart();
            if (aopRestartAt && !aopRestartTimer) aopRestartTimer = setInterval(drawAopRestart, 1000);
            break;
        }

        case 'aopAway': {
            // The map, the pause menu or a black screen is up: step aside.
            var awayEl = document.getElementById('aop-display');
            if (awayEl) awayEl.classList.toggle('aop-away', data.away === true);
            break;
        }

        case 'aopSetSide': {
            // /aop l|r — flip the wrapper to the left or right edge.
            var aopEl = document.getElementById('aop-display');
            if (!aopEl) break;
            if (data.side === 'r') {
                aopEl.classList.add('aop-right');
            } else {
                aopEl.classList.remove('aop-right');
            }
            console.log('[Poggy AOP] Side set to: ' + data.side);
            break;
        }

        case 'updateDutyCount': {
            // The band along the bottom of the plaque: both always shown once a
            // count arrives, dimmed when nobody of that kind is on duty.
            var law = data.lawCount || 0;
            var doc = data.docCount || 0;
            var lawEl = document.getElementById('duty-law');
            var docEl = document.getElementById('duty-doc');
            var box   = document.getElementById('aop-display');

            if (lawEl) {
                document.getElementById('duty-law-text').textContent = law > 0 ? law + ' law' : 'no law';
                lawEl.classList.toggle('none', law === 0);
            }
            if (docEl) {
                document.getElementById('duty-doc-text').textContent =
                    doc > 0 ? doc + (doc === 1 ? ' doctor' : ' doctors') : 'no doctor';
                docEl.classList.toggle('none', doc === 0);
            }
            if (box) box.classList.add('has-duty');
            console.log('[Poggy DutyCount] Law: ' + data.lawCount + ', Doc: ' + data.docCount);
            break;
        }
    }
});

// ── Next restart, inside the area-of-play box ───────────────────────────────
var aopRestartAt = null;     // Date.now() at the restart, or null when none is known
var aopRestartWarn = 300;    // seconds left at which the line turns to the warning look
var aopRestartTimer = null;
var aopHelpTimer = null;     // hides "/aop hides this" once it has been read

function pad2(n) { return (n < 10 ? '0' : '') + n; }

function drawAopRestart() {
    var line = document.getElementById('aop-restart');
    var time = document.getElementById('aop-restart-time');
    if (!line || !time) return;
    var left = aopRestartAt ? Math.round((aopRestartAt - Date.now()) / 1000) : -1;
    if (left < 0) {
        line.classList.remove('visible', 'soon');
        if (aopRestartTimer) { clearInterval(aopRestartTimer); aopRestartTimer = null; }
        return;
    }
    var h = Math.floor(left / 3600), m = Math.floor((left % 3600) / 60), s = left % 60;
    time.textContent = left === 0 ? 'now'
        : h > 0 ? h + 'h ' + pad2(m) + 'm'
        : m + 'm ' + pad2(s) + 's';
    line.classList.add('visible');
    line.classList.toggle('soon', left <= aopRestartWarn);
}
