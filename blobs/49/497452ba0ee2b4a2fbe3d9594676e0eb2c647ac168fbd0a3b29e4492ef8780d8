fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_railroad_spooni'
author 'Poggy'
description 'Poggy Railroad with Spooni\'s Railroad – joins both maps in one list of tracks'
version '1.1.0'

-- Only for a server that has Spooni's Railroad too. Without it, delete this folder.
-- The game reads one list of tracks, the one started last. This one holds the game's tracks, Spooni's and ours,
-- so it always starts after both. Never restart it with players in: restart the server instead.
dependencies {
    'spooni_railroad',
    'poggy_railroad',
}

files {
    'data/traintracks.xml',
    'data/*.dat',
}

replace_traintrack_file 'data/traintracks.xml'

dependency '/assetpacks'
dependency '/assetpacks-redm'