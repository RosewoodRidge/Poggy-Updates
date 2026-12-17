fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_scene_props'
author 'Poggy'
description 'Poggy Scenes 2.0 sign props – sign boards, letters, symbols, mounts and lights '
version '1.2.0'

-- A model pack only: no scripts and no poggy_core link.
-- The models are in folders under stream/, each with its own list of them (.ytyp):
-- board_<shape>, font_<lettering>, symbols, mounts and lights. Every list found is loaded, so a part
-- this server does not use can be taken out by deleting its folder (then restart the server, not only
-- this resource). Poggy Scenes offers only what is here.
-- NEEDS POGGY SCENES 2.7.0 OR NEWER: each model is made once and Poggy Scenes gives it its colour.
-- An older Poggy Scenes looks for one model per colour and shows no letters.
files {
    'stream/**/*.ytyp',
}

data_file 'DLC_ITYP_REQUEST' 'stream/**/*.ytyp'

dependency '/assetpacks'
dependency '/assetpacks-redm'