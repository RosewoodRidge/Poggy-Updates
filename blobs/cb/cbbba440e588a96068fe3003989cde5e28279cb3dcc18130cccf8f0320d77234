fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_pawnshop'
author 'Poggy'
description 'Poggy Pawn Shop - pawn goods for quick money, buy them back in time, and a store front for what nobody came back for'
version '1.0.0'
poggy_core_min '0.34.0'

dependencies {
    'poggy_core',
    'oxmysql',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config.lua',
    'translations.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/shop.lua',
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/prices.lua',
    'server/collectors.lua',
    'server/goods.lua',
    'server/shop.lua',
}

-- Drawn with poggy_core's Poggy UI kit and shown by poggy_core, only once a
-- player opens it. The source is ui-src/ in poggy-src, built into ui/ by
-- tools/ui-vue.
poggy_ui 'ui/index.html'

files {
    'ui/index.html',
    'ui/app.js',
    'ui/app.css',
    'docs/icon.png',
}

escrow_ignore {
    'config.lua',
    'translations.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'