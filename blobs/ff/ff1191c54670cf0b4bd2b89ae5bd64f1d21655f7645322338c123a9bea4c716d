/* ============================================================================
   Poggy Transform — NUI Script (Categorized)
   ============================================================================ */

const app            = document.getElementById('app');
const grid           = document.getElementById('animalGrid');
const revertSec      = document.getElementById('revertSection');
const revertBtn      = document.getElementById('revertBtn');
const tabsEl         = document.getElementById('categoryTabs');
const searchInput    = document.getElementById('searchInput');
const customPedSec   = document.getElementById('customPedSection');
const customPedInput = document.getElementById('customPedInput');
const customPedBtn   = document.getElementById('customPedBtn');

// Emote menu elements
const emoteMenu          = document.getElementById('emote-menu');
const emoteList          = document.getElementById('emote-list');
const emoteAnimalImg     = document.getElementById('emote-animal-img');
const emoteAnimalFallback = document.getElementById('emote-animal-fallback');
const emoteAnimalName    = document.getElementById('emote-animal-name');
const emoteStopBtn       = document.getElementById('emote-stop-btn');

let isOpen          = false;
let allAnimals      = [];
let allPlayerSkins  = [];   // [{ charidentifier, firstname, lastname }]
let categories      = [];
let activeTab       = 'all';
let activeMode      = 'animals';  // 'animals' | 'players'
let isEmoteMenuOpen = false;

// Looks (1.5.0): an animal's coats, feathers and markings
const containerEl    = document.querySelector('#app .container');
const lookPanel      = document.getElementById('lookPanel');
const lookGrid       = document.getElementById('lookGrid');
const lookName       = document.getElementById('lookName');
const lookModel      = document.getElementById('lookModel');
const lookNote       = document.getElementById('lookNote');
const lookBack       = document.getElementById('lookBack');
const lookAny        = document.getElementById('lookAny');
const lookChangeBtn  = document.getElementById('lookChangeBtn');

// Size (1.6.0, admins): null = whatever size the card or character has of its own
const sizeSection    = document.getElementById('sizeSection');
const sizeSlider     = document.getElementById('sizeSlider');
const sizeValue      = document.getElementById('sizeValue');
const sizeNote       = document.getElementById('sizeNote');
const sizeDown       = document.getElementById('sizeDown');
const sizeUp         = document.getElementById('sizeUp');
const sizeNormal     = document.getElementById('sizeNormal');
let size        = null;
let sizeLimits  = null;      // { max, step } for admins, otherwise null
let sizeLive    = false;     // already transformed: a new size goes on at once
let sizeTimer   = null;

let looks        = { choice: true, pictures: true, ped: '', skin: '' };
let currentForm  = null;     // { id, outfit } when the player is a card whose look may change
let lookAnimal   = null;     // the card whose looks are open
let lookMode     = 'pick';   // 'pick' = choose, then transform | 'change' = re-dress in place
let lookToken    = 0;        // drops an answer that arrives after the panel moved on

// ============================================================================
// Message listener
// ============================================================================
window.addEventListener('message', (event) => {
    const msg = event.data;

    if (msg.type === 'open') {
        looks       = Object.assign({ choice: true, pictures: true, ped: '', skin: '' }, msg.looks || {});
        currentForm = msg.current || null;
        openUI(msg.animals || [], msg.isAdmin || false, msg.transformed || false, msg.playerSkins || []);
        openSize(msg.size, msg.transformed || false);
    } else if (msg.type === 'close') {
        closeUI();
    } else if (msg.type === 'openEmoteMenu') {
        openEmoteMenu(msg.label, msg.image, msg.emotes || []);
    } else if (msg.type === 'closeEmoteMenu') {
        closeEmoteMenuLocal();
    }
});

// ============================================================================
// Open UI
// ============================================================================
function openUI(animals, isAdmin, isTransformed, playerSkins) {
    isOpen         = true;
    allAnimals     = animals;
    allPlayerSkins = playerSkins || [];
    activeMode     = 'animals';

    // Derive categories from the animal data
    categories = buildCategories(animals);
    activeTab  = 'all';

    // Build tabs (includes Players tab if there are player skins)
    buildTabs();

    // Build grid
    buildGrid(animals);

    // Show/hide revert button
    if (isTransformed) {
        revertSec.classList.remove('hidden');
    } else {
        revertSec.classList.add('hidden');
    }
    closeLooks();
    lookChangeBtn.classList.toggle('hidden', !(isTransformed && currentForm && looks.choice !== false));

    // Show custom ped input only for admins
    if (isAdmin) {
        customPedSec.classList.remove('hidden');
        customPedInput.value = '';
    } else {
        customPedSec.classList.add('hidden');
    }

    // Reset search
    searchInput.value = '';

    // Show
    app.classList.remove('hidden');
    app.classList.remove('app-closing');

    // Focus search after a beat
    setTimeout(() => searchInput.focus(), 300);
}

// ============================================================================
// Close UI
// ============================================================================
function closeUI() {
    if (!isOpen) return;
    isOpen = false;

    app.classList.add('app-closing');
    setTimeout(() => {
        app.classList.add('hidden');
        app.classList.remove('app-closing');
        grid.innerHTML  = '';
        tabsEl.innerHTML = '';
        closeLooks();
        allPlayerSkins  = [];
        activeMode      = 'animals';
    }, 250);
}

// ============================================================================
// ESC key handler
// ============================================================================
document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') {
        if (isOpen && lookAnimal) {
            closeLooks();            // back to the cards; a second ESC closes the menu
            return;
        }
        if (isEmoteMenuOpen) {
            // Close emote menu first; Lua will release NUI focus
            closeEmoteMenuLocal();
            fetch(`https://${GetParentResourceName()}/closeEmoteMenu`, {
                method: 'POST',
                body: JSON.stringify({}),
            });
        } else if (isOpen) {
            fetch(`https://${GetParentResourceName()}/close`, {
                method: 'POST',
                body: JSON.stringify({}),
            });
        }
    }
});

// ============================================================================
// Revert button
// ============================================================================
revertBtn.addEventListener('click', () => {
    fetch(`https://${GetParentResourceName()}/revert`, {
        method: 'POST',
        body: JSON.stringify({}),
    });
});

// ============================================================================
// Custom ped: trigger on button click or Enter key
// ============================================================================
function triggerCustomPedTransform() {
    const model = (customPedInput.value || '').trim();
    if (!model) return;

    customPedBtn.disabled = true;
    customPedBtn.textContent = 'Loading...';

    fetch(`https://${GetParentResourceName()}/transformCustomPed`, {
        method: 'POST',
        body: JSON.stringify({ model, size }),
    }).finally(() => {
        customPedBtn.disabled = false;
        customPedBtn.textContent = 'Transform';
    });
}

customPedBtn.addEventListener('click', triggerCustomPedTransform);

customPedInput.addEventListener('keydown', (e) => {
    if (e.key === 'Enter') triggerCustomPedTransform();
});

// ============================================================================
// Search handler
// ============================================================================
searchInput.addEventListener('input', () => {
    applyFilters();
});

// ============================================================================
// Build categories from animal data
// ============================================================================
function buildCategories(animals) {
    // Known category order & meta (matches Config.Categories in Lua)
    const meta = {
        predator:  { label: 'Predators',        icon: '🐺' },
        prey:      { label: 'Prey & Wildlife',  icon: '🦌' },
        bird:      { label: 'Birds',            icon: '🦅' },
        aquatic:   { label: 'Aquatic & Reptile', icon: '🐊' },
        legendary: { label: 'Legendary',        icon: '⭐' },
        people:    { label: 'People',           icon: '🤠' },
    };
    const order = ['predator', 'prey', 'bird', 'aquatic', 'legendary', 'people'];

    // Collect categories that actually have animals
    const found = new Set(animals.map(a => a.category));
    const cats  = [];

    for (const id of order) {
        if (found.has(id)) {
            const count = animals.filter(a => a.category === id).length;
            cats.push({ id, label: meta[id]?.label || id, icon: meta[id]?.icon || '', count });
        }
    }

    // Catch any unknown categories
    for (const id of found) {
        if (!order.includes(id)) {
            const count = animals.filter(a => a.category === id).length;
            cats.push({ id, label: id, icon: '❓', count });
        }
    }

    return cats;
}

// ============================================================================
// Build Tabs
// ============================================================================
function buildTabs() {
    tabsEl.innerHTML = '';

    // "All" tab
    const allTab = createTabEl('all', '🌀', 'All', allAnimals.length);
    allTab.classList.add('active');
    tabsEl.appendChild(allTab);

    // Category tabs
    for (const cat of categories) {
        tabsEl.appendChild(createTabEl(cat.id, cat.icon, cat.label, cat.count));
    }

    // "Players" tab — only shown when there is player skin data
    if (allPlayerSkins.length > 0) {
        const playersTab = createTabEl('__players__', '👤', 'Players', allPlayerSkins.length);
        tabsEl.appendChild(playersTab);
    }
}

function createTabEl(id, icon, label, count) {
    const tab = document.createElement('button');
    tab.className = 'tab';
    tab.dataset.category = id;
    tab.innerHTML = `
        <span class="tab-icon">${icon}</span>
        <span>${label}</span>
        <span class="tab-count">${count}</span>
    `;
    tab.addEventListener('click', () => {
        // Update active class
        tabsEl.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
        tab.classList.add('active');

        if (id === '__players__') {
            activeMode = 'players';
            activeTab  = '__players__';
        } else {
            activeMode = 'animals';
            activeTab  = id;
        }
        applyFilters();
    });
    return tab;
}

// ============================================================================
// Apply tab + search filter
// ============================================================================
function applyFilters() {
    const query = (searchInput.value || '').toLowerCase().trim();

    // --- Player Skins mode ---
    if (activeMode === 'players') {
        let filtered = allPlayerSkins;
        if (query) {
            filtered = filtered.filter(p => {
                const full = (p.firstname + ' ' + p.lastname).toLowerCase();
                return full.includes(query) ||
                    p.firstname.toLowerCase().includes(query) ||
                    p.lastname.toLowerCase().includes(query);
            });
        }
        buildPlayerSkinGrid(filtered);
        return;
    }

    // --- Animals mode ---
    let filtered = allAnimals;

    // Category filter
    if (activeTab !== 'all') {
        filtered = filtered.filter(a => a.category === activeTab);
    }

    // Search filter
    if (query) {
        filtered = filtered.filter(a =>
            a.label.toLowerCase().includes(query) ||
            a.model.toLowerCase().includes(query) ||
            (a.id && a.id.toLowerCase().includes(query))
        );
    }

    buildGrid(filtered);
}

// ============================================================================
// Build Player Skin Grid
// ============================================================================
function buildPlayerSkinGrid(skins) {
    grid.innerHTML = '';

    if (!skins || skins.length === 0) {
        grid.innerHTML = '<div class="no-animals">No characters match your search.</div>';
        return;
    }

    skins.forEach((skin, index) => {
        const initials = (skin.firstname[0] + skin.lastname[0]).toUpperCase();

        const card = document.createElement('div');
        card.className = 'animal-card people-card player-skin-card';

        card.innerHTML = `
            <div class="card-image">
                <span class="badge player-badge">👤 Player</span>
                <div class="player-skin-avatar">${initials}</div>
            </div>
            <div class="card-body">
                <div class="card-name">${skin.firstname} ${skin.lastname}</div>
                <div class="card-model" style="font-size:10px;opacity:0.5">#${skin.charidentifier}</div>
            </div>
        `;

        card.addEventListener('click', () => {
            fetch(`https://${GetParentResourceName()}/transformPlayerSkin`, {
                method : 'POST',
                body   : JSON.stringify({ charidentifier: skin.charidentifier, size }),
            });
        });

        grid.appendChild(card);
    });
}

// ============================================================================
// Build Grid
// ============================================================================
function buildGrid(animals) {
    grid.innerHTML = '';

    if (!animals || animals.length === 0) {
        grid.innerHTML = '<div class="no-animals">No transformations match your filter.</div>';
        return;
    }

    animals.forEach((animal, index) => {
        const isLegendary = animal.category === 'legendary';
        const isPeople    = animal.category === 'people';

        // Card classes
        let cardClasses = 'animal-card';
        if (isLegendary)       cardClasses += ' legendary';
        else if (isPeople)     cardClasses += ' people-card';
        else if (animal.aggressive) cardClasses += ' aggressive';
        else                   cardClasses += ' passive';

        const card = document.createElement('div');
        card.className = cardClasses;

        // Badge
        let badgeHTML = '';
        if (isLegendary) {
            badgeHTML = `<span class="badge legendary-badge"><span class="star">⭐</span> Legendary</span>`;
        } else if (isPeople) {
            badgeHTML = `<span class="badge people-badge">NPC</span>`;
        } else if (animal.aggressive) {
            badgeHTML = `<span class="badge aggressive">Aggressive</span>`;
        } else {
            badgeHTML = `<span class="badge passive">Passive</span>`;
        }

        // Scale badge (for legendaries with scale)
        let scaleHTML = '';
        if (animal.scale && animal.scale > 1.0) {
            scaleHTML = `<span class="badge passive" style="top:auto;bottom:10px;right:10px;font-size:9px;">×${animal.scale}</span>`;
        }

        // Picture: RedLookup's first (the card's own look, then the plain
        // animal, then its first look), then the card's own image, then the
        // icon. Never a broken picture.
        const fallbackIcon = isPeople ? '🤠' : '🐾';
        const pictures = redLookupPictures(animal.model, animal.outfit);
        if (animal.image) pictures.push('images/' + animal.image);
        const imageHTML = pictures.length
            ? `<img alt="" style="display:none;">
               <div class="fallback-icon" style="display:flex;">${fallbackIcon}</div>`
            : `<div class="fallback-icon" style="display:flex;">${fallbackIcon}</div>`;

        card.innerHTML = `
            <div class="card-image">
                ${badgeHTML}
                ${scaleHTML}
                ${imageHTML}
            </div>
            <div class="card-body">
                <div class="card-name">${animal.label}</div>
                <div class="card-model">${animal.model}</div>
            </div>
        `;

        if (pictures.length) {
            showFirstPicture(card.querySelector('.card-image img'), pictures);
        }

        // Click → the animal's looks when it has a choice, else transform straight away
        card.addEventListener('click', () => {
            if (allowsLooks(animal)) {
                openLooks(animal, 'pick');
                return;
            }
            fetch(`https://${GetParentResourceName()}/transform`, {
                method: 'POST',
                body: JSON.stringify({ id: animal.id, size }),
            });
        });

        grid.appendChild(card);
    });
}


// ============================================================================
// Emote Menu — open
// ============================================================================
function openEmoteMenu(label, image, emotes) {
    isEmoteMenuOpen = true;

    // Set animal image / fallback
    if (image) {
        emoteAnimalImg.src = 'images/' + image;
        emoteAnimalImg.style.display = 'block';
        emoteAnimalFallback.style.display = 'none';
    } else {
        emoteAnimalImg.style.display = 'none';
        emoteAnimalFallback.style.display = 'flex';
    }

    emoteAnimalName.textContent = label || 'Animal';

    // Build emote buttons
    emoteList.innerHTML = '';
    emotes.forEach(emote => {
        const btn = document.createElement('button');
        btn.className = 'emote-btn';
        btn.innerHTML = `
            <span>${emote.label}</span>
            ${emote.loop ? '<span class="emote-loop-tag">loop</span>' : ''}
        `;
        btn.addEventListener('click', () => {
            fetch(`https://${GetParentResourceName()}/playEmote`, {
                method: 'POST',
                body: JSON.stringify({ cmd: emote.cmd }),
            });
            closeEmoteMenuLocal();
        });
        emoteList.appendChild(btn);
    });

    emoteMenu.classList.remove('hidden');
    emoteMenu.classList.remove('emote-closing');
}

// ============================================================================
// Emote Menu — close (local DOM only — Lua handles NUI focus separately)
// ============================================================================
function closeEmoteMenuLocal() {
    if (!isEmoteMenuOpen) return;
    isEmoteMenuOpen = false;
    emoteMenu.classList.add('emote-closing');
    setTimeout(() => {
        emoteMenu.classList.add('hidden');
        emoteMenu.classList.remove('emote-closing');
        emoteList.innerHTML = '';
    }, 200);
}

// ============================================================================
// Stop emote button
// ============================================================================
emoteStopBtn.addEventListener('click', () => {
    fetch(`https://${GetParentResourceName()}/stopEmote`, {
        method: 'POST',
        body: JSON.stringify({}),
    });
    closeEmoteMenuLocal();
});


// ============================================================================
// Looks — pictures from RedLookup, and picking an animal's coat / feathers
// ============================================================================
function fillUrl(pattern, model, n) {
    return String(pattern || '')
        .replace(/\{model\}/g, encodeURIComponent(String(model || '').toLowerCase()))
        .replace(/\{n\}/g, String(n));
}

function redLookupPictures(model, outfit) {
    if (looks.pictures === false || !model) return [];
    const out = [];
    const n = Number(outfit);
    if (looks.skin && Number.isInteger(n) && n > 0) out.push(fillUrl(looks.skin, model, n));
    if (looks.ped)  out.push(fillUrl(looks.ped, model, 0));
    if (looks.skin) out.push(fillUrl(looks.skin, model, 0));
    return out;
}

// Try each picture in turn; show the first that loads, otherwise leave the icon.
function showFirstPicture(img, urls) {
    let i = 0;
    const icon = img.nextElementSibling;
    img.addEventListener('load', () => {
        img.classList.toggle('rl-pic', /^https?:/.test(urls[i] || ''));
        img.style.display = '';
        if (icon) icon.style.display = 'none';
    });
    img.addEventListener('error', () => {
        i += 1;
        if (i < urls.length) { img.src = urls[i]; return; }
        img.style.display = 'none';
        if (icon) icon.style.display = 'flex';
    });
    img.src = urls[0];
}

function allowsLooks(animal) {
    if (!animal || looks.choice === false || animal.skins === false) return false;
    if (typeof animal.job === 'string' && animal.job !== '') return false;   // job cards: their own look only
    return animal.category !== 'custom';
}

function post(name, data) {
    return fetch(`https://${GetParentResourceName()}/${name}`, {
        method: 'POST',
        body: JSON.stringify(data || {}),
    });
}

function openLooks(animal, mode) {
    lookAnimal = animal;
    lookMode   = mode;
    const token = ++lookToken;

    lookName.textContent  = animal.label || animal.model || '';
    lookModel.textContent = animal.model || '';
    lookAny.classList.toggle('hidden', mode !== 'pick');
    lookAny.textContent   = (animal.outfit !== undefined && animal.outfit !== null) ? 'Transform' : 'Transform (any look)';
    lookNote.textContent  = 'Finding looks…';
    lookGrid.innerHTML    = '';
    containerEl.classList.add('looking');
    lookPanel.classList.remove('hidden');
    containerEl.scrollTop = 0;

    post('skins', { id: animal.id })
        .then(r => r.json())
        .then(res => {
            if (token !== lookToken) return;
            buildLooks(animal, Number(res && res.count) || 0, res ? res.current : undefined);
        })
        .catch(() => {
            if (token !== lookToken) return;
            lookNote.textContent = 'The looks could not be read.';
        });
}

function closeLooks() {
    lookToken += 1;
    lookAnimal = null;
    lookGrid.innerHTML = '';
    lookPanel.classList.add('hidden');
    if (containerEl) containerEl.classList.remove('looking');
}

function buildLooks(animal, count, current) {
    lookGrid.innerHTML = '';
    if (!count) {
        lookNote.textContent = lookMode === 'pick'
            ? 'This one has no looks to choose from.'
            : 'This one has no other looks.';
        return;
    }
    const pictures = looks.pictures !== false && !!looks.skin;
    lookNote.textContent = lookMode === 'pick' ? 'Pick a look.' : 'Pick a new look.';
    let shown = count;

    for (let n = 0; n < count; n++) {
        const card = document.createElement('div');
        card.className = 'animal-card look-card';
        if (current !== undefined && current !== null && Number(current) === n) card.classList.add('current');
        card.innerHTML = `
            <div class="card-image">
                ${pictures ? '<img class="rl-pic" alt="" style="display:none;">' : ''}
                <div class="fallback-icon" style="display:flex;">🐾</div>
            </div>
            <div class="card-body">
                <div class="card-name">Look ${n + 1}</div>
            </div>
        `;
        if (pictures) {
            const img  = card.querySelector('img');
            const icon = card.querySelector('.fallback-icon');
            card.style.display = 'none';            // shown once its picture is there
            img.addEventListener('load', () => {
                img.style.display = '';
                icon.style.display = 'none';
                card.style.display = '';
            });
            img.addEventListener('error', () => {
                card.remove();                     // no picture: this look is not shown
                shown -= 1;
                if (shown <= 0 && lookAnimal === animal) {
                    lookNote.textContent = 'No pictures of this one\'s looks.';
                }
            });
            img.src = fillUrl(looks.skin, animal.model, n);
        }
        card.addEventListener('click', () => pickLook(animal, n, card));
        lookGrid.appendChild(card);
    }
}

let lastChange = 0;
function pickLook(animal, n, card) {
    if (lookMode === 'change') {
        const now = Date.now();
        if (now - lastChange < 900) return;      // the game needs a moment between looks
        lastChange = now;
        post('changeSkin', { skin: n });
        lookGrid.querySelectorAll('.look-card.current').forEach(c => c.classList.remove('current'));
        card.classList.add('current');
        if (currentForm) currentForm.outfit = n;
        lookNote.textContent = `Now wearing look ${n + 1}.`;
        return;
    }
    post('transform', { id: animal.id, skin: n, size });
}

lookBack.addEventListener('click', closeLooks);

lookAny.addEventListener('click', () => {
    if (lookAnimal) post('transform', { id: lookAnimal.id, size });
});

lookChangeBtn.addEventListener('click', () => {
    if (!currentForm) return;
    const animal = allAnimals.find(a => a.id === currentForm.id);
    if (animal) openLooks(animal, 'change');
});

// ============================================================================
// Size — admins pick how big they are, for the next change and for what they are now
// ============================================================================
function openSize(limits, live) {
    clearTimeout(sizeTimer);
    sizeLimits = limits || null;
    sizeLive   = live;
    size       = limits && typeof limits.current === 'number' ? limits.current : null;
    sizeSection.classList.toggle('hidden', !sizeLimits);
    if (!sizeLimits) return;
    sizeSlider.max = sizeLimits.max;
    sizeNote.textContent = live
        ? 'Changes you now, and stays on for your next pick. Everyone near you sees it.'
        : 'Set it, then pick what to become. Everyone near you sees it.';
    drawSize();
}

function drawSize() {
    sizeSlider.value      = size === null ? 0 : size;
    // The size, and how many times normal that is
    sizeValue.textContent = size === null ? 'Normal' : `${size} (${+(1 + size * sizeLimits.step).toFixed(2)}×)`;
    sizeNormal.disabled   = size === null;
}

function setSize(value) {
    if (!sizeLimits) return;
    size = value === null || value < 1 ? null : Math.min(sizeLimits.max, Math.round(value));
    drawSize();
    if (!sizeLive) return;
    clearTimeout(sizeTimer);           // dragging: only where it comes to rest
    sizeTimer = setTimeout(() => post('setSize', { size }), 120);
}

sizeSlider.addEventListener('input', () => setSize(Number(sizeSlider.value)));
sizeDown.addEventListener('click', () => setSize((size || 0) - 1));
sizeUp.addEventListener('click', () => setSize((size || 0) + 1));
sizeNormal.addEventListener('click', () => setSize(null));
