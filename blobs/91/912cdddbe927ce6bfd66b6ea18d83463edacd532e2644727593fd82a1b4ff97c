fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_stagecoach'
author 'Poggy'
description 'Poggy Stagecoach - hire a coach and driver to any stagecoach post or to your map marker'
version '2.3.10'
poggy_core_min '0.28.0'

dependencies {
    'poggy_core',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config.lua',
    'translations.lua',
    'shared/roads_data.lua',
    'shared/roads.lua',
    'shared/fares.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/coach.lua',
    'client/journey.lua',
    'client/ride.lua',
    'client/riders.lua',
    'client/posts.lua',
}

server_scripts {
    'server/rides.lua',
}

-- Drawn with poggy_core's Poggy UI kit and shown by poggy_core, only once a
-- player opens it. The source is ui-src/ in poggy-src, built into ui/ by
-- tools/ui-vue.
poggy_ui 'ui/index.html'

files {
    'ui/index.html',
    'ui/app.js',
    'ui/app.css',
    'ui/*.mp3',            -- the music of the travelling map
    'docs/icon.png',
}

escrow_ignore {
    'config.lua',
    'translations.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'