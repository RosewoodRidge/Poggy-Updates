fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_scenes_sign_pack'
author 'Poggy'
description 'Poggy Scenes Sign Pack - more sign boards, three letterings and gold leaf for Poggy Scenes 2.0.'
version '1.1.0'

-- A model pack only: no scripts and no poggy_core link.
-- The models are in sub-pack folders under stream/, each with its own list of them (.ytyp).
-- A model counts against the game's limit only when its list is loaded by a data_file line below.
-- Restart the whole server after any change here, not only this resource.
files {
    'stream/**/*.ytyp',
    'docs/icon.png',
}

-- Boards and gold leaf. To leave one out, put -- in front of its line.
data_file 'DLC_ITYP_REQUEST' 'stream/signs_shopfront/*.ytyp'
data_file 'DLC_ITYP_REQUEST' 'stream/signs_street/*.ytyp'
data_file 'DLC_ITYP_REQUEST' 'stream/signs_grand/*.ytyp'
data_file 'DLC_ITYP_REQUEST' 'stream/paint_gilt/*.ytyp'

-- OPTIONAL letterings, off by default: each one adds 1,504 models.
-- To switch one on, remove the -- in front of its line.
-- data_file 'DLC_ITYP_REQUEST' 'stream/font_tuscan/*.ytyp'
-- data_file 'DLC_ITYP_REQUEST' 'stream/font_slab/*.ytyp'
-- data_file 'DLC_ITYP_REQUEST' 'stream/font_roman/*.ytyp'

dependency '/assetpacks'
dependency '/assetpacks-redm'