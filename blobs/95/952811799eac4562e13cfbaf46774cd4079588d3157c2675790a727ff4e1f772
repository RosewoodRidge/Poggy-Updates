fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'
this_is_a_map 'yes'

poggy_id 'poggy_railroad'
author 'Poggy'
description 'Poggy Railroad – new railroad lines, bridges and junctions, Tumbleweed Station and the Colter platform'
version '1.1.0'

-- Every place has a folder of its own under stream/: delete the folder and restart the server, and the place is gone.
-- stream/shared is needed by all of them. README.md says what is in each.
-- Never restart this with players in: restart the server instead. It starts before poggy_trains.
-- With Spooni's Railroad on the server, poggy_railroad_spooni must start after this one (README.md).

shared_script 'config.lua'
client_script 'client/cl_railroad.lua'
server_script 'server/sv_places.lua'

files {
    'stream/**/*.ytyp',
    'docs/icon.png',
    'data/railroad.json',
    'data/ground.json',
    'data/traintracks.xml',
    'data/*.dat',
}

-- The game reads one list of tracks, the one started last, when a player joins: the game's own tracks and ours
replace_traintrack_file 'data/traintracks.xml'

data_file 'DLC_ITYP_REQUEST' 'stream/**/*.ytyp'

escrow_ignore {
    'config.lua',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'