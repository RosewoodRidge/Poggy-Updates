fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_screens'
author 'Poggy'
description 'Poggy Screens - screens players place in the world that show words, pictures and video with sound to everyone nearby.'
version '0.8.0'
poggy_core_min '0.28.0'

dependencies {
    'poggy_core',
    'oxmysql',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config.lua',
    'translations.lua',
    'shared/props.lua',          -- the faces, surrounds and lamps there are (written by the prop tools)
    'shared/tints.lua',          -- the colours a surround can take (written by the prop tools)
    'shared/logic.lua',          -- the rules: both sides decide with the same functions
    'shared/packlogic.lua',      -- the pack maker's checks (/screen pack)
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/draw.lua',
    'client/sound.lua',
    'client/packmaker.lua',
    'client/main.lua',
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/main.lua',
    'server/packs.lua',
    'server/shows.lua',
    'server/packmaker.lua',
}

-- The page is shown by poggy_core, not as a page of this script's own: it loads the first
-- time the editor opens or a video with sound plays nearby, not on every player's game at
-- join. It stays loaded after that (no poggy_ui_idle): it is what plays the sound.
-- It is Vue on the Poggy UI kit (poggy_core 0.28.0): ui/app.js and ui/app.css are built from ui-src/.
poggy_ui 'ui/index.html'

files {
    'ui/index.html',
    'ui/app.js',
    'ui/app.css',
    'ui/*.png',
}

escrow_ignore {
    'config.lua',
    'translations.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'