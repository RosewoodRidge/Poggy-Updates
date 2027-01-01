fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_mining'
author 'Poggy'
description 'Poggy Mining: pickaxe tiers, mines, forges, smelting and repairs'
version '1.8.1'
poggy_core_min '0.29.0'

dependencies {
    'poggy_core',
    'oxmysql',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config/config.lua',
    'config/mines.lua',
    'config/recipes.lua',
    'translations.lua',
    'shared/rules.lua',
    'shared/lessons.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/hud.lua',
    'client/mining.lua',
    'client/places.lua',
    'client/anvil.lua',
    'client/forge.lua',
    'client/journal.lua',
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/tools.lua',
    'server/journal.lua',
    'server/mining.lua',
    'server/forge.lua',
    'server/anvil.lua',
    'server/shop.lua',
    'server/main.lua',
}

-- The pickaxe panel is shown by poggy_core, not as a page of this script's own:
-- it loads the first time a pickaxe is taken out. It is drawn with poggy_core's
-- Poggy UI kit (0.28.0): the source is ui-src/ in poggy-src, built into ui/ by
-- tools/ui-vue.
poggy_ui 'ui/index.html'

files {
    'ui/index.html',
    'ui/app.js',
    'ui/app.css',
    'ui/map.jpg',
    'ui/sounds/*.mp3',
    'ui/sounds/*.ogg',
    'docs/icon.png',
}

escrow_ignore {
    'config/config.lua',
    'config/mines.lua',
    'config/recipes.lua',
    'translations.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'