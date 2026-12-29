fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_needs'
author 'Poggy'
description 'Hunger, thirst, cleanliness, calm and reputation on one lettered ring round the minimap, 490 things to eat, drink and smoke, each held in the hand, and townsfolk who react to your name.'
version '1.1.3'
poggy_core_min '0.28.0'

dependencies {
    'poggy_core',
    'oxmysql',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config/config.lua',
    'config/goods.lua',
    'translations.lua',
    'shared/sh_needs.lua',
    'shared/sh_rep.lua',
    'shared/sh_props.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/cl_hud.lua',
    'client/cl_state.lua',
    'client/cl_stress.lua',
    'client/cl_horse.lua',
    'client/cl_animals.lua',
    'client/cl_goods.lua',
    'client/cl_rep.lua',
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/sv_needs.lua',
    'server/sv_rep.lua',
    'server/sv_standing.lua',
    'server/sv_goods.lua',
}

ui_page 'ui/index.html'

files {
    'ui/index.html',
    'ui/style.css',
    'ui/app.js',
    'ui/fonts/PoggyRingSlab.woff2',
    'docs/icon.png',
}

escrow_ignore {
    'config/config.lua',
    'config/goods.lua',
    'translations.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'