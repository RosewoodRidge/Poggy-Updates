fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_trains'
author 'Poggy'
description 'Poggy Trains - a conductor job with ranks, trains players can ride, and the Saint Denis tram'
version '1.31.0'
poggy_core_min '0.28.0'

dependencies {
    'poggy_core',
    'oxmysql',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'translations.lua',
    'config/config.lua',
    'config/config_career.lua',
    'config/config_stations.lua',
    'config/config_junctions.lua',
    'config/config_speedzones.lua',
    'config/config_autotrains.lua',
    'config/config_spooni.lua',
    'shared/sh_spooni.lua',
    'shared/sh_trackpack.lua',
    'shared/sh_stops.lua',
    'shared/sh_autotrack.lua',
    'shared/sh_tramtrack_data.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/cl_ui.lua',
    'client/cl_audio.lua',
    'client/cl_switches.lua',
    'client/cl_route.lua',
    'client/cl_stations.lua',
    'client/cl_conductor.lua',
    'client/cl_crew.lua',
    'client/cl_coal.lua',
    'client/cl_balance.lua',
    'client/cl_cargo.lua',
    'client/cl_robbery.lua',
    'client/cl_spawn.lua',
    'client/cl_cameras.lua',
    'client/cl_tram.lua',
    'client/cl_autotrains.lua',
    'client/cl_autopassengers.lua',
    'client/cl_wyefix.lua',
    'client/cl_spooni.lua',
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/sv_autotrack_data.lua',
    'server/sv_yardtrack_data.lua',
    'server/sv_spooni.lua',
    'server/sv_blocks.lua',
    'server/sv_bends.lua',
    'server/sv_map.lua',
    'server/sv_career.lua',
    'server/sv_coal.lua',
    'server/sv_cargo.lua',
    'server/sv_robbery.lua',
    'server/sv_job.lua',
    'server/sv_crew.lua',
    'server/sv_spawn.lua',
    'server/sv_autotrains.lua',
    'server/sv_hub.lua',
}

ui_page 'ui/index.html'

files {
    'ui/index.html',
    'ui/app.css',
    'ui/app.js',
    'ui/map.js',
    'ui/coal.js',
    'ui/balance.js',
    'ui/img/dash.webp',
    'ui/img/dash_small.webp',
    'ui/img/handle.png',
    'ui/img/firebox.webp',
    'ui/img/coalbed.webp',
    'ui/img/coal.png',
    'ui/img/balance.webp',
    'ui/img/crate.webp',
    'ui/img/banner.jpg',
    'ui/sounds/broken.mp3',
    'ui/sounds/countdown.mp3',
    'ui/sounds/ding.mp3',
    'ui/sounds/dropped.mp3',
    'ui/sounds/excellent.mp3',
    'ui/sounds/ghost_whistle.mp3',
    'ui/sounds/perfect.mp3',
    'ui/sounds/rotation.mp3',
    'ui/sounds/speed.mp3',
    'ui/sounds/speeding_ticket.mp3',
    'ui/sounds/switch.mp3',
    'docs/icon.png',
}

escrow_ignore {
    'config/config.lua',
    'config/config_career.lua',
    'config/config_stations.lua',
    'config/config_junctions.lua',
    'config/config_speedzones.lua',
    'config/config_autotrains.lua',
    'config/config_spooni.lua',
    'translations.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'