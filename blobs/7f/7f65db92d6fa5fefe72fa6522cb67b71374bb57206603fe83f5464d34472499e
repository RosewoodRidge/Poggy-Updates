fx_version 'cerulean'
game 'rdr3'
rdr3_warning 'I acknowledge that this is a prerelease build of RedM, and I am aware my resources *will* become incompatible once RedM ships.'
lua54 'yes'

poggy_id 'poggy_banking'
author 'Poggy'
description 'Banks with accounts at every branch, wires, safe deposit boxes, and loans against collateral with automatic payments, for RedM.'
version '3.3.1'
poggy_core_min '0.28.0'

dependencies {
    'poggy_core',
    'oxmysql',
}

shared_scripts {
    '@poggy_core/template/poggy.lua',
    'config/config.lua',
    'config/loans.lua',
    'config/treasury.lua',
    'translations.lua',
    'shared/sh_kinds.lua',
}

client_scripts {
    '@poggy_core/client/lib/prompts.lua',
    'client/cl_branches.lua',
    'client/cl_bank.lua',
}

server_scripts {
    '@oxmysql/lib/MySQL.lua',
    'server/sv_core.lua',
    'server/sv_accounts.lua',
    'server/sv_wires.lua',
    'server/sv_safebox.lua',
    'server/sv_treasury.lua',
    'server/sv_jobaccounts.lua',
    'server/sv_collateral.lua',
    'server/sv_loans.lua',
    'server/sv_buyback.lua',
    'server/sv_sales.lua',
    'server/sv_admin.lua',
    'server/sv_provider.lua',
    'server/sv_bank.lua',
    'server/sv_hubpanels.lua',
}

-- The bank's screen is shown by poggy_core, not as a page of this script's
-- own: it is loaded when a counter is first opened, and unloaded again after
-- five minutes closed. It is drawn with poggy_core's Poggy UI kit (0.28.0):
-- the source is ui-src/ in poggy-src, built into ui/ by tools/ui-vue.
poggy_ui 'ui/index.html'
poggy_ui_idle '300'

files {
    'ui/index.html',
    'ui/app.js',
    'ui/app.css',
    'ui/coin.ogg',
    'docs/icon.png',
}

escrow_ignore {
    'config/*.lua',
    'translations.lua',
    'sql/*.sql',
    'sql/migrations/*.sql',
    'ui/**',
}

dependency '/assetpacks'
dependency '/assetpacks-redm'