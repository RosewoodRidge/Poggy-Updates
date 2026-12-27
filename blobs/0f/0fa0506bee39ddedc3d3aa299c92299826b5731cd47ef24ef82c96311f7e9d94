fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_pinboard'
author 'Poggy'
description 'Poggy Pinboard - town boards where players pin notes and pictures of any shape, seen on the board itself without opening it'
version '1.0.0'
poggy_core_min '0.28.0'

dependencies {
    'poggy_core',
    'oxmysql',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config.lua',
    'translations.lua',
    'shared/rules.lua',
    'shared/files.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/boards.lua',
    'client/screen.lua',
    'client/placing.lua',
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/live.lua',
    'server/fetch.lua',
    'server/boards.lua',
    'server/pins.lua',
}

-- Drawn with poggy_core's Poggy UI kit and shown by poggy_core, only once a
-- player opens it. The source is ui-src/ in poggy-src, built into ui/ by
-- tools/ui-vue.
poggy_ui 'ui/index.html'

files {
    'ui/index.html',
    'ui/app.js',
    'ui/app.css',
    'ui/board.webp',
    'ui/fell.ttf',
    'ui/rye.ttf',
    'docs/icon.png',
}

escrow_ignore {
    'config.lua',
    'translations.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'