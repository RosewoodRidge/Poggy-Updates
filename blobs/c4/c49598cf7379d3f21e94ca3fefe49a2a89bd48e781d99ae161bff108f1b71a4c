fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_admin_blips'
author 'Poggy'
description 'Admin blips for tracking players on the map.'
version '1.3.1'
poggy_core_min '0.13.0'

dependencies {
    'poggy_core',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config.lua',
}

client_scripts {
    'client/main.lua',
}

server_scripts {
    'server/main.lua',
}

files {
    'docs/icon.png',
}

-- Free and open source (MIT, see LICENSE): nothing is encrypted when this
-- goes through the Cfx portal.
escrow_ignore {
    'config.lua',
    'client/*.lua',
    'server/*.lua',
}
