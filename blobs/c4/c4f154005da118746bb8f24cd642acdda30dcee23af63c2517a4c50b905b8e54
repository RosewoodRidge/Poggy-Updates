fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_screens_props'
author 'Poggy'
description 'Poggy Screens props - the screens Poggy Screens draws on, with their boards, frames, posts and lamps.'
version '0.8.0'
-- Portrait, square and banner faces show a piece of their render target cut to their own shape,
-- so words keep their shape. Poggy Screens 0.5.0+ draws into that piece when it sees this line.
poggy_screens_windows 'yes'
-- The styles of wood, cloth and paint can take a colour: the same models, with a palette in them.
-- Poggy Screens 0.8.0+ offers the colours when it sees this line.
poggy_screens_colours 'yes'

-- The models are in family folders under stream/, each with its own list of them (.ytyp):
-- faces_<shape>_<size>, style_<name> and lamps. Every list found is loaded, so a family this
-- server does not use can be taken out by deleting its folder (then restart the server, not
-- only this resource). Poggy Screens 0.6.0+ offers only the families that are here.
files {
    'stream/**/*.ytyp',
}

data_file 'DLC_ITYP_REQUEST' 'stream/**/*.ytyp'

dependency '/assetpacks'
dependency '/assetpacks-redm'