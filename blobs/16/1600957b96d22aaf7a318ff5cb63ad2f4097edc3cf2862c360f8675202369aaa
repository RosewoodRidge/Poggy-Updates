-- ============================================================================
--  poggy_police · database
--  ---------------------------------------------------------------------------
--  poggy_core runs this file every time poggy_police starts: missing tables,
--  columns and indexes are added and anything already there is left alone.
--  There is nothing to import.
--
--  To manage it yourself instead, set PoggyCoreConfig.Sql.AutoInstall = false
--  in poggy_core/config.lua and import this file, or run
--  `poggycore sql install poggy_police` in the server console.
-- ============================================================================

-- ----------------------------------------------------------------------------
--  poggy_police_events: one row per crime event (the designer's data).
--  `definition` is the whole event as JSON. Built-in events are seeded below
--  with INSERT IGNORE, so an owner's edits are never overwritten; a newer
--  `builtin_version` in this file shows in the designer as "a newer default
--  exists" and is only applied when the owner resets the event.
--  `legacy_command` is the Witnesses 1.x alert command the event replaced.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_events` (
  `id`              VARCHAR(64)  NOT NULL,
  `enabled`         TINYINT      NOT NULL DEFAULT 1,
  `definition`      LONGTEXT     NOT NULL,
  `schema_version`  INT          NOT NULL DEFAULT 1,
  `builtin`         TINYINT      NOT NULL DEFAULT 0,
  `builtin_version` INT          NULL,
  `legacy_command`  VARCHAR(64)  NULL,
  `updated_by`      VARCHAR(128) NULL,
  `updated_at`      TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_ppe_enabled` (`enabled`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_incidents: every incident and how it ended (reported,
--  silenced, bribed, no_witness, dropped). `test` = fired from the designer.
--  Times are unix seconds. `description` is what the law was told.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_incidents` (
  `id`            INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `event_id`      VARCHAR(64)  NOT NULL,
  `suspect_char`  VARCHAR(64)  NULL,
  `suspect_name`  VARCHAR(128) NULL,
  `x`             FLOAT        NOT NULL DEFAULT 0,
  `y`             FLOAT        NOT NULL DEFAULT 0,
  `z`             FLOAT        NOT NULL DEFAULT 0,
  `town`          VARCHAR(64)  NULL,
  `source`        VARCHAR(128) NULL,
  `outcome`       VARCHAR(16)  NOT NULL,
  `witnesses`     INT          NOT NULL DEFAULT 0,
  `description`   TEXT         NULL,
  `test`          TINYINT      NOT NULL DEFAULT 0,
  `created_at`    INT UNSIGNED NOT NULL,
  `reported_at`   INT UNSIGNED NULL,
  PRIMARY KEY (`id`),
  KEY `idx_ppi_event` (`event_id`),
  KEY `idx_ppi_suspect` (`suspect_char`),
  KEY `idx_ppi_created` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_jail: the jails, one row per character serving time, in the
--  jail `jail_id` (Config.Police.Jails; empty = the default one). `seconds_left` counts down only while they are online; `release_at`
--  (unix seconds) is used instead when the owner lets time count offline.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_jail` (
  `char_id`       VARCHAR(64)  NOT NULL,
  `seconds_left`  INT          NOT NULL DEFAULT 0,
  `release_at`    INT UNSIGNED NULL,
  `total_minutes` INT          NOT NULL DEFAULT 0,
  `reason`        VARCHAR(255) NULL,
  `jailed_by`     VARCHAR(128) NULL,
  `jail_id`       VARCHAR(32)  NULL,
  `created_at`    INT UNSIGNED NOT NULL,
  PRIMARY KEY (`char_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `poggy_police_jail` ADD COLUMN `jail_id` VARCHAR(32) NULL AFTER `jailed_by`;

-- ----------------------------------------------------------------------------
--  poggy_police_meta: small one-time flags and notes (the Witnesses 1.x
--  import, when it ran and what it found).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_meta` (
  `k`  VARCHAR(64) NOT NULL,
  `v`  LONGTEXT    NULL,
  PRIMARY KEY (`k`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  The built-in events. One row each, never changed by an update once it
--  exists. Reset an event in the designer to get this file's version back.
--  (The JSON holds no apostrophes: the script reads these lines for Reset.)
-- ----------------------------------------------------------------------------
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('shooting', 1, '{"id":"shooting","label":"Shooting","category":"violence","priority":3,"code":"","enabled":true,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"shooting","options":{}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":100,"radius":40.0,"needsSight":true,"hearingRadius":60.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Shots fired","message":"{witness} heard shots {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_eyewitness","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"Your gunfire drew eyes. Someone is running for the law!","npcLaw":{"respond":true,"severity":"HIGH"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-103","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_shooting_alert","schema":1}}', 1, 1, 1, 'witness_shooting_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('threatening', 0, '{"id":"threatening","label":"Threatening with a weapon","category":"violence","priority":2,"code":"","enabled":false,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"threatening","options":{}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":50,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"A gun drawn on a citizen","message":"{witness} says someone pulled a gun on them {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_eyewitness","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"You cannot point a gun at folks. Someone is running for the law!","npcLaw":{"respond":false,"severity":"MEDIUM"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-104","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_threatening_alert","schema":1}}', 1, 1, 1, 'witness_threatening_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('melee', 0, '{"id":"melee","label":"Fighting","category":"violence","priority":1,"code":"","enabled":false,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"melee","options":{}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":30,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"A fight","message":"{witness} saw a brawl {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_eyewitness","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"Your roughhousing raised an alarm. Someone is running for the law!","npcLaw":{"respond":false,"severity":"MEDIUM"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-201","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_melee_alert","schema":1}}', 1, 1, 1, 'witness_melee_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('lasso', 0, '{"id":"lasso","label":"Lassoing someone","category":"violence","priority":2,"code":"","enabled":false,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"lasso","options":{}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":75,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Someone roped","message":"{witness} saw a person lassoed {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_eyewitness","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"Your rope work did not go unnoticed. Someone is running for the law!","npcLaw":{"respond":false,"severity":"LOW"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-206","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_lassoing_alert","schema":1}}', 1, 1, 1, 'witness_lassoing_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('trampling', 0, '{"id":"trampling","label":"Trampling","category":"violence","priority":2,"code":"","enabled":false,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"trampling","options":{"minSpeed":1.0,"victimRadius":3.0}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":100,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Someone trampled","message":"{witness} saw a rider run someone down {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_eyewitness","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"You ran someone down. Someone is running for the law!","npcLaw":{"respond":false,"severity":"MEDIUM"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-403","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_trampling_alert","schema":1}}', 1, 1, 1, 'witness_trampling_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('hijacking', 1, '{"id":"hijacking","label":"Horse or wagon theft","category":"theft","priority":2,"code":"","enabled":true,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"hijacking","options":{}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":80,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Horse or wagon stolen","message":"{witness} saw a rider thrown and their mount taken {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_horse","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"You cannot steal horses and wagons. Someone is running for the law!","npcLaw":{"respond":true,"severity":"MEDIUM"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-303","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_hijacking_alert","schema":1}}', 1, 1, 1, 'witness_hijacking_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('hostage', 1, '{"id":"hostage","label":"Riding with a hostage","category":"violence","priority":3,"code":"","enabled":true,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"hostage","options":{}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":90,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Hostage on horseback","message":"{witness} saw a rider with a bound captive {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_horse","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"Folks saw you riding with a hogtied soul. Someone is running for the law!","npcLaw":{"respond":false,"severity":"MEDIUM"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-206","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_carrying_hostage_alert","schema":1}}', 1, 1, 1, 'witness_carrying_hostage_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('looting', 0, '{"id":"looting","label":"Looting a body","category":"theft","priority":1,"code":"","enabled":false,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"looting","options":{}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":75,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Robbing the dead","message":"{witness} saw someone going through the pockets of the dead {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_eyewitness","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"Folks saw you rob the dead. Someone is running for the law!","npcLaw":{"respond":false,"severity":"MEDIUM"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-309","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_looting_alert","schema":1}}', 1, 1, 1, 'witness_looting_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('poaching', 0, '{"id":"poaching","label":"Poaching","category":"contraband","priority":1,"code":"","enabled":false,"sources":{"export":true,"client":true,"resources":[],"listen":[],"zones":[],"game":[{"detector":"poaching","options":{"animals":["a_c_buffalo_01","a_c_buffalo_tatanka_01","a_c_eagle_01","a_c_moose_01","a_c_panther_01"]}}]},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":["@law"],"minLawOnDuty":0,"cooldown":{"perSuspect":60,"perPlace":30,"global":0}},"witness":{"mode":"npc","chance":75,"radius":40.0,"needsSight":true,"hearingRadius":0.0,"max":3,"modifiers":[{"when":"night","x":0.6},{"when":"masked","x":1.0,"accuracy":-2},{"when":"in_town","x":1.2},{"when":"lantern_held","x":1.3}],"report":"run","reportDelay":[8,20],"silencing":{"kill":true,"intimidate":40,"bribe":{"enabled":true,"price":[5,25],"chance":80}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Poaching","message":"{witness} saw protected game killed {place}.[ The one seen was {a:sex}][ in {a:coat}][ wearing {a:hat}][ masked with {a:mask}][ carrying {a:weapon}].[ Rode off on {a:horse}.][ Went {direction}.]","channel":"instant","delay":"event","area":{"radius":60.0,"tightenPerWitness":0.6,"min":15.0},"blip":{"sprite":"blip_ambient_eyewitness","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"Someone saw you poaching. Someone is running for the law!","npcLaw":{"respond":false,"severity":"MEDIUM"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"statute":"T-401","evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"witness_poaching_alert","schema":1}}', 1, 1, 1, 'witness_poaching_alert', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('call_police', 1, '{"id":"call_police","label":"Call for the law","category":"custom","priority":1,"code":"","enabled":true,"sources":{"export":true,"client":false,"resources":[],"listen":[],"zones":[],"game":[],"command":{"name":"callpolice","tip":true}},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":[],"minLawOnDuty":0,"cooldown":{"perSuspect":120,"perPlace":0,"global":0}},"witness":{"mode":"none","chance":100,"radius":35.0,"needsSight":true,"hearingRadius":0.0,"max":1,"modifiers":[],"report":"run","reportDelay":[0,0],"silencing":{"kill":false,"intimidate":0,"bribe":{"enabled":false,"price":[0,0],"chance":0}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Citizen asks for the law","message":"A citizen is asking for the law {place}.","channel":"instant","delay":"instant","area":{"radius":20.0,"tightenPerWitness":1.0,"min":5.0},"blip":{"sprite":"blip_ambient_sheriff","seconds":120,"flash":false,"waypoint":true},"sound":"alert","notifySuspect":"The locals have sent for the law.","npcLaw":{"respond":false,"severity":"LOW"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"callpolice","schema":1}}', 1, 1, 1, 'callpolice', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('call_doctor', 1, '{"id":"call_doctor","label":"Call for a doctor","category":"custom","priority":1,"code":"","enabled":true,"sources":{"export":true,"client":false,"resources":[],"listen":[],"zones":[],"game":[],"command":{"name":"calldoctor","tip":true}},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":[],"minLawOnDuty":0,"cooldown":{"perSuspect":120,"perPlace":0,"global":0}},"witness":{"mode":"none","chance":100,"radius":35.0,"needsSight":true,"hearingRadius":0.0,"max":1,"modifiers":[],"report":"run","reportDelay":[0,0],"silencing":{"kill":false,"intimidate":0,"bribe":{"enabled":false,"price":[0,0],"chance":0}},"onOwnerLeft":"report"},"alert":{"jobs":["@medical"],"onDutyOnly":true,"title":"Doctor needed","message":"An injured citizen needs a doctor {place}.","channel":"instant","delay":"instant","area":{"radius":20.0,"tightenPerWitness":1.0,"min":5.0},"blip":{"sprite":"blip_mp_travelling_saleswoman","seconds":120,"flash":false,"waypoint":true},"sound":"alert","notifySuspect":"The locals have sent for the doctor.","npcLaw":{"respond":false,"severity":"LOW"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"calldoctor","schema":1}}', 1, 1, 1, 'calldoctor', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('call_undertaker', 1, '{"id":"call_undertaker","label":"Call for the undertaker","category":"custom","priority":1,"code":"","enabled":true,"sources":{"export":true,"client":false,"resources":[],"listen":[],"zones":[],"game":[],"command":{"name":"undertaker","tip":true}},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":[],"minLawOnDuty":0,"cooldown":{"perSuspect":120,"perPlace":0,"global":0}},"witness":{"mode":"none","chance":100,"radius":35.0,"needsSight":true,"hearingRadius":0.0,"max":1,"modifiers":[],"report":"run","reportDelay":[0,0],"silencing":{"kill":false,"intimidate":0,"bribe":{"enabled":false,"price":[0,0],"chance":0}},"onOwnerLeft":"report"},"alert":{"jobs":["undertaker"],"onDutyOnly":true,"title":"Undertaker needed","message":"Some dead locals need picking up {place}.","channel":"instant","delay":"instant","area":{"radius":20.0,"tightenPerWitness":1.0,"min":5.0},"blip":{"sprite":"blip_teamsters","seconds":120,"flash":false,"waypoint":true},"sound":"alert","notifySuspect":"The locals have gone to get the undertaker.","npcLaw":{"respond":false,"severity":"LOW"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"undertaker","schema":1}}', 1, 1, 1, 'undertaker', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('call_train', 1, '{"id":"call_train","label":"Ask for a ride","category":"custom","priority":1,"code":"","enabled":true,"sources":{"export":true,"client":false,"resources":[],"listen":[],"zones":[],"game":[],"command":{"name":"calltrain","tip":true}},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":[],"minLawOnDuty":0,"cooldown":{"perSuspect":120,"perPlace":0,"global":0}},"witness":{"mode":"none","chance":100,"radius":35.0,"needsSight":true,"hearingRadius":0.0,"max":1,"modifiers":[],"report":"run","reportDelay":[0,0],"silencing":{"kill":false,"intimidate":0,"bribe":{"enabled":false,"price":[0,0],"chance":0}},"onOwnerLeft":"report"},"alert":{"jobs":["conductor"],"onDutyOnly":true,"title":"Passenger waiting","message":"Someone is asking for a ride {place}.","channel":"instant","delay":"instant","area":{"radius":20.0,"tightenPerWitness":1.0,"min":5.0},"blip":{"sprite":"blip_ambient_train","seconds":120,"flash":false,"waypoint":true},"sound":"alert","notifySuspect":"The conductor has been told.","npcLaw":{"respond":false,"severity":"LOW"}},"consequences":{"bountySuggest":0,"fineSuggest":0,"evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"legacyCommand":"calltrain","schema":1}}', 1, 1, 1, 'calltrain', 'seed');
INSERT IGNORE INTO `poggy_police_events` (`id`, `enabled`, `definition`, `schema_version`, `builtin`, `builtin_version`, `legacy_command`, `updated_by`) VALUES ('drug_sale', 1, '{"id":"drug_sale","label":"Drug sale reported","category":"custom","priority":2,"code":"","enabled":true,"sources":{"export":true,"client":false,"resources":[],"listen":[],"zones":[],"game":[],"command":{"name":"drugsaleaasuydikhjg","tip":false}},"conditions":{"towns":[],"outsideTownsOnly":false,"suspectJobsExempt":[],"minLawOnDuty":0,"cooldown":{"perSuspect":120,"perPlace":0,"global":0}},"witness":{"mode":"none","chance":100,"radius":35.0,"needsSight":true,"hearingRadius":0.0,"max":1,"modifiers":[],"report":"run","reportDelay":[0,0],"silencing":{"kill":false,"intimidate":0,"bribe":{"enabled":false,"price":[0,0],"chance":0}},"onOwnerLeft":"report"},"alert":{"jobs":["@law"],"onDutyOnly":true,"title":"Drug sale reported","message":"A local reports someone selling drugs {place}.","channel":"instant","delay":"instant","area":{"radius":30.0,"tightenPerWitness":1.0,"min":10.0},"blip":{"sprite":"blip_mg_five_finger_fillet","seconds":120,"flash":true,"waypoint":true},"sound":"alert","notifySuspect":"A local saw your sale and ran for the law.","npcLaw":{"respond":true,"severity":"MEDIUM","chance":50,"officers":3,"noLawOnly":true}},"consequences":{"bountySuggest":0,"fineSuggest":0,"evidence":[]},"meta":{"builtin":true,"builtinVersion":1,"schema":1}}', 1, 1, 1, NULL, 'seed');

-- ==== phase3:C ====
-- ----------------------------------------------------------------------------
--  The MDT on poggy.app (server/sv_web.lua). Both tables stay empty while
--  Config.Web.Enabled is false.
--  poggy_police_web_outbox: records that changed and still have to be sent.
--  One row per record (kind + ref_id); `gen` goes up when it changes again
--  while a send is under way, so that change is not lost.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_web_outbox` (
  `id`         INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `kind`       VARCHAR(24)  NOT NULL,
  `ref_id`     VARCHAR(64)  NOT NULL,
  `gen`        INT UNSIGNED NOT NULL DEFAULT 0,
  `attempts`   INT UNSIGNED NOT NULL DEFAULT 0,
  `next_at`    INT UNSIGNED NOT NULL DEFAULT 0,
  `queued_at`  INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_pp_web_outbox_ref` (`kind`, `ref_id`),
  KEY `idx_pp_web_outbox_next` (`next_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_web_state: small facts about the link (registered, characters
--  linked to a website account by /mdtlink, the website actions already
--  answered for the last 7 days so none runs twice). Never the key: that lives
--  only in server.cfg (set poggy_police_web_key).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_web_state` (
  `k`  VARCHAR(96) NOT NULL,
  `v`  MEDIUMTEXT  NULL,
  PRIMARY KEY (`k`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
ALTER TABLE `poggy_police_web_state` MODIFY COLUMN `v` MEDIUMTEXT NULL;
-- ==== /phase3:C ====

-- ==== phase3:A2 ====
-- ----------------------------------------------------------------------------
--  poggy_police_restraint: who is held right now, by character, so cuffs and
--  holding cells survive a disconnect and come back at login. One row while
--  cuffed, escorted, seated or detained; the row goes when they are freed.
--  `by_char` is whoever cuffed them; `by_law` 0 when that was not a lawman.
--  `cuff_item` 1 when their cuffs item was taken (it goes to whoever uncuffs).
--  `cell` and `release_at` (unix seconds) only while detained in a cell, and
--  `hold_at` ("x;y;z") when they are held where they stood.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_restraint` (
  `char_id`     VARCHAR(64)  NOT NULL,
  `state`       VARCHAR(16)  NOT NULL DEFAULT 'cuffed',
  `by_char`     VARCHAR(64)  NULL,
  `by_name`     VARCHAR(128) NULL,
  `by_law`      TINYINT      NOT NULL DEFAULT 1,
  `ankles`      TINYINT      NOT NULL DEFAULT 0,
  `cuff_item`   TINYINT      NOT NULL DEFAULT 0,
  `cell`        INT          NULL,
  `release_at`  INT UNSIGNED NULL,
  `hold_at`     VARCHAR(64)  NULL,
  `since`       INT UNSIGNED NOT NULL DEFAULT 0,
  `updated_at`  INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`char_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `poggy_police_restraint` ADD COLUMN `hold_at` VARCHAR(64) NULL AFTER `release_at`;

-- ----------------------------------------------------------------------------
--  poggy_police_custody_log: every custody event, for the Ledger: cuffed,
--  uncuffed, escorted, seated, taken out, searched, seized (item, weapon,
--  money; `detail` is JSON with what and how many), returned, lockpicked,
--  detained / undetained, and a disconnect while cuffed or escorted. Times are unix seconds.
--  `returned_at` is set when a seized thing goes back to its owner.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_custody_log` (
  `id`            INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `char_id`       VARCHAR(64)  NOT NULL,
  `char_name`     VARCHAR(128) NULL,
  `officer_char`  VARCHAR(64)  NULL,
  `officer_name`  VARCHAR(128) NULL,
  `action`        VARCHAR(24)  NOT NULL,
  `detail`        TEXT         NULL,
  `x`             FLOAT        NOT NULL DEFAULT 0,
  `y`             FLOAT        NOT NULL DEFAULT 0,
  `z`             FLOAT        NOT NULL DEFAULT 0,
  `created_at`    INT UNSIGNED NOT NULL DEFAULT 0,
  `returned_at`   INT UNSIGNED NULL,
  PRIMARY KEY (`id`),
  KEY `idx_pp_custody_char` (`char_id`),
  KEY `idx_pp_custody_action` (`action`),
  KEY `idx_pp_custody_created` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
-- ==== /phase3:A2 ====

-- ==== phase3:B ====
-- ----------------------------------------------------------------------------
--  The Sheriff's Ledger (phase 3, builder B). Names are copied into records
--  (VORP deletes character rows), so a record reads the same years later.
--  Times are unix seconds. Money is whole dollars. Nothing is deleted by the
--  Ledger itself: `archived` hides a record and can be undone.
-- ----------------------------------------------------------------------------

-- poggy_police_people: the Register of Persons, our own index. search_name is
-- the lower-case full name, search_last the lower-case surname (prefix search).
CREATE TABLE IF NOT EXISTS `poggy_police_people` (
  `char_id`      VARCHAR(64)  NOT NULL,
  `full_name`    VARCHAR(128) NOT NULL,
  `first_name`   VARCHAR(64)  NOT NULL DEFAULT '',
  `last_name`    VARCHAR(64)  NOT NULL DEFAULT '',
  `search_name`  VARCHAR(128) NOT NULL,
  `search_last`  VARCHAR(64)  NOT NULL DEFAULT '',
  `dob`          VARCHAR(32)  NULL,
  `gender`       VARCHAR(16)  NULL,
  `aliases`      TEXT         NULL,
  `flags`        TEXT         NULL,
  `notes`        TEXT         NULL,
  `likeness`     VARCHAR(255) NULL,
  `last_seen`    INT UNSIGNED NOT NULL DEFAULT 0,
  `created_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`char_id`),
  KEY `idx_pppl_search` (`search_name`, `char_id`),
  KEY `idx_pppl_last` (`search_last`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_statutes: the statute book. `code` is the stable id; everything
-- else is the owner's to edit (Ledger, Admin, Statutes). no_bail = 1: no bond.
-- `class` is a category id from poggy_police_statute_classes (its severity,
-- colour and whether it can be charged). decision = 1: the sentence is set by
-- a decision above the officer (a Commissioner's Decision on some servers).
CREATE TABLE IF NOT EXISTS `poggy_police_statutes` (
  `code`         VARCHAR(16)  NOT NULL,
  `title`        VARCHAR(128) NOT NULL,
  `category`     VARCHAR(32)  NOT NULL DEFAULT '',
  `class`        VARCHAR(16)  NOT NULL DEFAULT 'misdemeanour',
  `days_min`     INT          NOT NULL DEFAULT 0,
  `days_max`     INT          NOT NULL DEFAULT 0,
  `fine_min`     INT          NOT NULL DEFAULT 0,
  `fine_max`     INT          NOT NULL DEFAULT 0,
  `bond`         INT          NOT NULL DEFAULT 0,
  `no_bail`      TINYINT      NOT NULL DEFAULT 0,
  `bounty`       INT          NOT NULL DEFAULT 0,
  `decision`     TINYINT      NOT NULL DEFAULT 0,
  `description`  TEXT         NULL,
  `active`       TINYINT      NOT NULL DEFAULT 1,
  `archived`     TINYINT      NOT NULL DEFAULT 0,
  `updated_by`   VARCHAR(128) NULL,
  `updated_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`code`),
  KEY `idx_ppst_archived` (`archived`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
-- Added after the first test servers ran this file.
ALTER TABLE `poggy_police_statutes` ADD COLUMN `decision` TINYINT NOT NULL DEFAULT 0 AFTER `bounty`;

-- poggy_police_statute_classes: the statute book's categories (capital crime,
-- felony, misdemeanour ...). sort: severity order, lowest first (the most
-- severe). colour: one of the theme's colours by name (danger, danger_soft, warning,
-- accent, highlight, info, success, muted, plain), never a colour value.
-- chargeable = 0: a defence or justification, listed but never charged.
CREATE TABLE IF NOT EXISTS `poggy_police_statute_classes` (
  `id`           VARCHAR(16)  NOT NULL,
  `label`        VARCHAR(64)  NOT NULL,
  `colour`       VARCHAR(16)  NOT NULL DEFAULT 'plain',
  `sort`         INT          NOT NULL DEFAULT 50,
  `chargeable`   TINYINT      NOT NULL DEFAULT 1,
  `archived`     TINYINT      NOT NULL DEFAULT 0,
  `updated_by`   VARCHAR(128) NULL,
  `updated_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_statute_modifiers: what an officer may apply to one count
-- (attempt, aiding and abetting ...). kind 'percent': the count's days and
-- fine become this percentage of themselves (80 = 80%); kind 'fixed': these
-- days and dollars are added to the count. Then times the number of counts.
CREATE TABLE IF NOT EXISTS `poggy_police_statute_modifiers` (
  `id`           VARCHAR(24)  NOT NULL,
  `label`        VARCHAR(64)  NOT NULL,
  `kind`         VARCHAR(8)   NOT NULL DEFAULT 'percent',
  `days`         INT          NOT NULL DEFAULT 100,
  `fine`         INT          NOT NULL DEFAULT 100,
  `description`  TEXT         NULL,
  `sort`         INT          NOT NULL DEFAULT 50,
  `archived`     TINYINT      NOT NULL DEFAULT 0,
  `updated_by`   VARCHAR(128) NULL,
  `updated_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_reports: occurrence, arrest, fine/summons and warning reports.
-- status: draft -> filed -> processed (every suspect booked). 0 = no case/incident.
CREATE TABLE IF NOT EXISTS `poggy_police_reports` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`       VARCHAR(32)  NOT NULL,
  `kind`         VARCHAR(16)  NOT NULL DEFAULT 'occurrence',
  `status`       VARCHAR(16)  NOT NULL DEFAULT 'draft',
  `title`        VARCHAR(160) NOT NULL DEFAULT '',
  `location`     VARCHAR(128) NULL,
  `occurred_at`  INT UNSIGNED NOT NULL DEFAULT 0,
  `narrative`    MEDIUMTEXT   NULL,
  `author_char`  VARCHAR(64)  NOT NULL,
  `author_name`  VARCHAR(128) NOT NULL,
  `dept_id`      VARCHAR(64)  NULL,
  `incident_id`  INT UNSIGNED NOT NULL DEFAULT 0,
  `case_id`      INT UNSIGNED NOT NULL DEFAULT 0,
  `archived`     TINYINT      NOT NULL DEFAULT 0,
  `archived_by`  VARCHAR(128) NULL,
  `archived_at`  INT UNSIGNED NULL,
  `created_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  `updated_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_pprp_number` (`number`),
  KEY `idx_pprp_author` (`author_char`),
  KEY `idx_pprp_case` (`case_id`),
  KEY `idx_pprp_status` (`archived`, `status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_report_people: who is on a report and how they were dealt with.
-- char_id '' = not yet known (a description in `name`).
CREATE TABLE IF NOT EXISTS `poggy_police_report_people` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `report_id`    INT UNSIGNED NOT NULL,
  `char_id`      VARCHAR(64)  NOT NULL DEFAULT '',
  `name`         VARCHAR(128) NOT NULL,
  `role`         VARCHAR(16)  NOT NULL DEFAULT 'suspect',
  `plea`         VARCHAR(16)  NOT NULL DEFAULT 'none',
  `reduction`    INT          NOT NULL DEFAULT 0,
  `disposition`  VARCHAR(16)  NOT NULL DEFAULT 'none',
  `processed_at` INT UNSIGNED NULL,
  `processed_by` VARCHAR(128) NULL,
  PRIMARY KEY (`id`),
  KEY `idx_pprpp_report` (`report_id`),
  KEY `idx_pprpp_char` (`char_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_report_counts: one row per charge, with the statute as it stood
-- when charged (title, class, ranges), so editing the book never changes a record.
CREATE TABLE IF NOT EXISTS `poggy_police_report_counts` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `report_id`    INT UNSIGNED NOT NULL,
  `person_id`    INT UNSIGNED NOT NULL,
  `statute_code` VARCHAR(16)  NOT NULL,
  `title`        VARCHAR(128) NOT NULL,
  `class`        VARCHAR(16)  NOT NULL DEFAULT '',
  `counts`       INT          NOT NULL DEFAULT 1,
  `days`         INT          NOT NULL DEFAULT 0,
  `fine`         INT          NOT NULL DEFAULT 0,
  `days_min`     INT          NOT NULL DEFAULT 0,
  `days_max`     INT          NOT NULL DEFAULT 0,
  `fine_min`     INT          NOT NULL DEFAULT 0,
  `fine_max`     INT          NOT NULL DEFAULT 0,
  `bond`         INT          NOT NULL DEFAULT 0,
  `no_bail`      TINYINT      NOT NULL DEFAULT 0,
  `bounty`       INT          NOT NULL DEFAULT 0,
  `decision`     TINYINT      NOT NULL DEFAULT 0,
  `modifier`     VARCHAR(512) NULL,
  PRIMARY KEY (`id`),
  KEY `idx_pprc_report` (`report_id`),
  KEY `idx_pprc_person` (`person_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
-- Added after the first test servers ran this file. modifier: JSON, the
-- modifier as it stood when charged ({ id, label, kind, days, fine }).
ALTER TABLE `poggy_police_report_counts` ADD COLUMN `decision` TINYINT NOT NULL DEFAULT 0 AFTER `bounty`;
ALTER TABLE `poggy_police_report_counts` ADD COLUMN `modifier` VARCHAR(512) NULL AFTER `decision`;

-- poggy_police_sentences: what the server worked out when a person was booked.
-- held_char: booked under a written-in name (char_id is empty): the character
-- who is really serving it. For the server only; no page is ever sent it.
-- release_at is absolute (unix seconds), 0 when no jail time.
CREATE TABLE IF NOT EXISTS `poggy_police_sentences` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `report_id`    INT UNSIGNED NOT NULL DEFAULT 0,
  `person_id`    INT UNSIGNED NOT NULL DEFAULT 0,
  `char_id`      VARCHAR(64)  NOT NULL,
  `held_char`    VARCHAR(64)  NOT NULL DEFAULT '',
  `name`         VARCHAR(128) NOT NULL,
  `days`         INT          NOT NULL DEFAULT 0,
  `minutes`      INT          NOT NULL DEFAULT 0,
  `fine`         INT          NOT NULL DEFAULT 0,
  `plea`         VARCHAR(16)  NOT NULL DEFAULT 'none',
  `reduction`    INT          NOT NULL DEFAULT 0,
  `capped`       TINYINT      NOT NULL DEFAULT 0,
  `release_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  `disposition`  VARCHAR(16)  NOT NULL,
  `bond`         INT          NOT NULL DEFAULT 0,
  `officer_char` VARCHAR(64)  NOT NULL DEFAULT '',
  `officer_name` VARCHAR(128) NOT NULL DEFAULT '',
  `status`       VARCHAR(16)  NOT NULL DEFAULT 'serving',
  `created_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  KEY `idx_ppsn_char` (`char_id`, `created_at`),
  KEY `idx_ppsn_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `poggy_police_sentences` ADD COLUMN `held_char` VARCHAR(64) NOT NULL DEFAULT '' AFTER `char_id`;

-- poggy_police_fines: the ledger of debts. account = the job account in
-- poggy_banking it is paid into; credited = 1 once the bank took it.
-- held_char: as in poggy_police_sentences, who really owes a fine written
-- under another name.
CREATE TABLE IF NOT EXISTS `poggy_police_fines` (
  `id`             INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`         VARCHAR(32)  NOT NULL,
  `char_id`        VARCHAR(64)  NOT NULL,
  `held_char`      VARCHAR(64)  NOT NULL DEFAULT '',
  `name`           VARCHAR(128) NOT NULL,
  `amount`         INT          NOT NULL DEFAULT 0,
  `paid`           INT          NOT NULL DEFAULT 0,
  `status`         VARCHAR(16)  NOT NULL DEFAULT 'owed',
  `report_id`      INT UNSIGNED NOT NULL DEFAULT 0,
  `sentence_id`    INT UNSIGNED NOT NULL DEFAULT 0,
  `account`        VARCHAR(64)  NOT NULL DEFAULT '',
  `credited`       TINYINT      NOT NULL DEFAULT 0,
  `issued_by_char` VARCHAR(64)  NOT NULL DEFAULT '',
  `issued_by_name` VARCHAR(128) NOT NULL DEFAULT '',
  `due_at`         INT UNSIGNED NOT NULL DEFAULT 0,
  `paid_at`        INT UNSIGNED NOT NULL DEFAULT 0,
  `note`           VARCHAR(255) NULL,
  `archived`       TINYINT      NOT NULL DEFAULT 0,
  `archived_by`    VARCHAR(128) NULL,
  `archived_at`    INT UNSIGNED NULL,
  `warrant_id`     INT UNSIGNED NOT NULL DEFAULT 0,
  `created_at`     INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppfn_number` (`number`),
  KEY `idx_ppfn_char` (`char_id`),
  KEY `idx_ppfn_status` (`status`, `due_at`),
  KEY `idx_ppfn_held` (`held_char`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `poggy_police_fines` ADD COLUMN `held_char` VARCHAR(64) NOT NULL DEFAULT '' AFTER `char_id`;
ALTER TABLE `poggy_police_fines` ADD INDEX `idx_ppfn_held` (`held_char`);

-- poggy_police_warrants: requested -> active -> served / expired / recalled
-- (or denied). counts is JSON: statute snapshots. requested_grade: the
-- requester's grade, so a signer must stand above it. More than one person:
-- extra_subjects is JSON [{charId, name}], extra_chars "|id|id|" for lookups.
CREATE TABLE IF NOT EXISTS `poggy_police_warrants` (
  `id`                INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`            VARCHAR(32)  NOT NULL,
  `status`            VARCHAR(16)  NOT NULL DEFAULT 'requested',
  `subject_char`      VARCHAR(64)  NOT NULL DEFAULT '',
  `subject_name`      VARCHAR(128) NOT NULL,
  `extra_subjects`    TEXT         NULL,
  `extra_chars`       VARCHAR(700) NOT NULL DEFAULT '',
  `description`       TEXT         NULL,
  `counts`            TEXT         NULL,
  `dead_or_alive`     TINYINT      NOT NULL DEFAULT 0,
  `bounty`            INT          NOT NULL DEFAULT 0,
  `requested_by_char` VARCHAR(64)  NOT NULL,
  `requested_by_name` VARCHAR(128) NOT NULL,
  `requested_grade`   INT          NOT NULL DEFAULT 0,
  `signed_by_char`    VARCHAR(64)  NOT NULL DEFAULT '',
  `signed_by_name`    VARCHAR(128) NOT NULL DEFAULT '',
  `signed_at`         INT UNSIGNED NOT NULL DEFAULT 0,
  `expires_at`        INT UNSIGNED NOT NULL DEFAULT 0,
  `served_by_name`    VARCHAR(128) NOT NULL DEFAULT '',
  `served_at`         INT UNSIGNED NOT NULL DEFAULT 0,
  `closed_note`       VARCHAR(255) NULL,
  `report_id`         INT UNSIGNED NOT NULL DEFAULT 0,
  `case_id`           INT UNSIGNED NOT NULL DEFAULT 0,
  `archived`          TINYINT      NOT NULL DEFAULT 0,
  `archived_by`       VARCHAR(128) NULL,
  `archived_at`       INT UNSIGNED NULL,
  `created_at`        INT UNSIGNED NOT NULL DEFAULT 0,
  `updated_at`        INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppwr_number` (`number`),
  KEY `idx_ppwr_subject` (`subject_char`, `status`),
  KEY `idx_ppwr_status` (`status`, `expires_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_circulars: notices to every lawman (BOLO): person, horse,
-- wagon, gun, other. expires_at 0 = until cancelled.
CREATE TABLE IF NOT EXISTS `poggy_police_circulars` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`       VARCHAR(32)  NOT NULL,
  `kind`         VARCHAR(16)  NOT NULL DEFAULT 'other',
  `title`        VARCHAR(160) NOT NULL,
  `description`  TEXT         NULL,
  `subject_char` VARCHAR(64)  NOT NULL DEFAULT '',
  `subject_name` VARCHAR(128) NOT NULL DEFAULT '',
  `status`       VARCHAR(16)  NOT NULL DEFAULT 'active',
  `expires_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  `author_char`  VARCHAR(64)  NOT NULL DEFAULT '',
  `author_name`  VARCHAR(128) NOT NULL DEFAULT '',
  `archived`     TINYINT      NOT NULL DEFAULT 0,
  `archived_by`  VARCHAR(128) NULL,
  `archived_at`  INT UNSIGNED NULL,
  `created_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppci_number` (`number`),
  KEY `idx_ppci_status` (`status`, `expires_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_cases: investigations. Their timeline is poggy_police_case_links.
CREATE TABLE IF NOT EXISTS `poggy_police_cases` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`       VARCHAR(32)  NOT NULL,
  `title`        VARCHAR(160) NOT NULL,
  `kind`         VARCHAR(24)  NOT NULL DEFAULT 'other',
  `status`       VARCHAR(16)  NOT NULL DEFAULT 'open',
  `priority`     VARCHAR(16)  NOT NULL DEFAULT 'medium',
  `summary`      TEXT         NULL,
  `lead_char`    VARCHAR(64)  NOT NULL DEFAULT '',
  `lead_name`    VARCHAR(128) NOT NULL DEFAULT '',
  `archived`     TINYINT      NOT NULL DEFAULT 0,
  `archived_by`  VARCHAR(128) NULL,
  `archived_at`  INT UNSIGNED NULL,
  `created_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  `updated_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppcs_number` (`number`),
  KEY `idx_ppcs_status` (`archived`, `status`),
  KEY `idx_ppcs_lead` (`lead_char`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_case_links: a case's timeline. link_type: report, warrant,
-- statement, person, incident, circular (link_id points at it), note, status.
CREATE TABLE IF NOT EXISTS `poggy_police_case_links` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `case_id`      INT UNSIGNED NOT NULL,
  `link_type`    VARCHAR(16)  NOT NULL,
  `link_id`      VARCHAR(64)  NOT NULL DEFAULT '',
  `label`        VARCHAR(160) NOT NULL DEFAULT '',
  `note`         TEXT         NULL,
  `by_char`      VARCHAR(64)  NOT NULL DEFAULT '',
  `by_name`      VARCHAR(128) NOT NULL DEFAULT '',
  `created_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  KEY `idx_ppcl_case` (`case_id`, `created_at`),
  KEY `idx_ppcl_link` (`link_type`, `link_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_statements: what someone said, taken down by an officer.
-- witness_info: how to reach them, who they are; suspect_desc: who they
-- describe. redacted = 1: only those who may change any record read the body.
CREATE TABLE IF NOT EXISTS `poggy_police_statements` (
  `id`            INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`        VARCHAR(32)  NOT NULL,
  `giver_char`    VARCHAR(64)  NOT NULL DEFAULT '',
  `giver_name`    VARCHAR(128) NOT NULL,
  `taken_by_char` VARCHAR(64)  NOT NULL,
  `taken_by_name` VARCHAR(128) NOT NULL,
  `title`         VARCHAR(160) NOT NULL DEFAULT '',
  `location`      VARCHAR(128) NULL,
  `body`          TEXT         NOT NULL,
  `witness_info`  TEXT         NULL,
  `suspect_desc`  TEXT         NULL,
  `redacted`      TINYINT      NOT NULL DEFAULT 0,
  `report_id`     INT UNSIGNED NOT NULL DEFAULT 0,
  `warrant_id`    INT UNSIGNED NOT NULL DEFAULT 0,
  `case_id`       INT UNSIGNED NOT NULL DEFAULT 0,
  `archived`      TINYINT      NOT NULL DEFAULT 0,
  `archived_by`   VARCHAR(128) NULL,
  `archived_at`   INT UNSIGNED NULL,
  `created_at`    INT UNSIGNED NOT NULL DEFAULT 0,
  `updated_at`    INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppsm_number` (`number`),
  KEY `idx_ppsm_giver` (`giver_char`),
  KEY `idx_ppsm_case` (`case_id`),
  KEY `idx_ppsm_report` (`report_id`),
  KEY `idx_ppsm_warrant` (`warrant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_sequences: record numbers. k = office-year-kind, seq = the last
-- number handed out.
CREATE TABLE IF NOT EXISTS `poggy_police_sequences` (
  `k`            VARCHAR(64)  NOT NULL,
  `seq`          INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`k`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  The Medical Register: the same Ledger, for medical departments. Kept apart
--  from police records (its own read and write powers).
-- ----------------------------------------------------------------------------

-- poggy_police_med_records: kind 'report' (a patient seen), 'procedure' or
-- 'death' (a death certificate). title: the chief complaint, the procedure,
-- or the cause of death. outcome: the condition on discharge (stable,
-- critical, deceased, transferred, absconded), the procedure's outcome
-- (successful, complications, unsuccessful) or the manner of death (natural,
-- accident, homicide, suicide, undetermined). extra is JSON: death -> dob,
-- circumstances, lawNotified, lawOfficer. case_id: a medical case; law_case_id:
-- a police case (a death certificate's investigation).
CREATE TABLE IF NOT EXISTS `poggy_police_med_records` (
  `id`              INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`          VARCHAR(32)  NOT NULL,
  `kind`            VARCHAR(16)  NOT NULL DEFAULT 'report',
  `char_id`         VARCHAR(64)  NOT NULL DEFAULT '',
  `name`            VARCHAR(128) NOT NULL,
  `occurred_at`     INT UNSIGNED NOT NULL DEFAULT 0,
  `location`        VARCHAR(128) NULL,
  `title`           VARCHAR(255) NOT NULL DEFAULT '',
  `body`            MEDIUMTEXT   NULL,
  `diagnosis`       TEXT         NULL,
  `outcome`         VARCHAR(16)  NOT NULL DEFAULT '',
  `follow_up`       TINYINT      NOT NULL DEFAULT 0,
  `follow_up_notes` TEXT         NULL,
  `extra`           TEXT         NULL,
  `case_id`         INT UNSIGNED NOT NULL DEFAULT 0,
  `law_case_id`     INT UNSIGNED NOT NULL DEFAULT 0,
  `redacted`        TINYINT      NOT NULL DEFAULT 0,
  `author_char`     VARCHAR(64)  NOT NULL,
  `author_name`     VARCHAR(128) NOT NULL,
  `dept_id`         VARCHAR(64)  NULL,
  `archived`        TINYINT      NOT NULL DEFAULT 0,
  `archived_by`     VARCHAR(128) NULL,
  `archived_at`     INT UNSIGNED NULL,
  `created_at`      INT UNSIGNED NOT NULL DEFAULT 0,
  `updated_at`      INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppmr_number` (`number`),
  KEY `idx_ppmr_char` (`char_id`, `kind`),
  KEY `idx_ppmr_kind` (`archived`, `kind`),
  KEY `idx_ppmr_case` (`case_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- poggy_police_med_cases: a patient followed over time (open, closed,
-- referred). Its notes are poggy_police_med_notes; records point at it by case_id.
CREATE TABLE IF NOT EXISTS `poggy_police_med_cases` (
  `id`            INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `number`        VARCHAR(32)  NOT NULL,
  `subject_char`  VARCHAR(64)  NOT NULL DEFAULT '',
  `subject_name`  VARCHAR(128) NOT NULL,
  `title`         VARCHAR(160) NOT NULL DEFAULT '',
  `summary`       TEXT         NULL,
  `status`        VARCHAR(16)  NOT NULL DEFAULT 'open',
  `lead_char`     VARCHAR(64)  NOT NULL DEFAULT '',
  `lead_name`     VARCHAR(128) NOT NULL DEFAULT '',
  `archived`      TINYINT      NOT NULL DEFAULT 0,
  `archived_by`   VARCHAR(128) NULL,
  `archived_at`   INT UNSIGNED NULL,
  `created_at`    INT UNSIGNED NOT NULL DEFAULT 0,
  `updated_at`    INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppmc_number` (`number`),
  KEY `idx_ppmc_subject` (`subject_char`),
  KEY `idx_ppmc_status` (`archived`, `status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS `poggy_police_med_notes` (
  `id`            INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `case_id`       INT UNSIGNED NOT NULL,
  `body`          TEXT         NOT NULL,
  `by_char`       VARCHAR(64)  NOT NULL DEFAULT '',
  `by_name`       VARCHAR(128) NOT NULL DEFAULT '',
  `created_at`    INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  KEY `idx_ppmn_case` (`case_id`, `created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- The statute book's categories, most severe first. An import adds the ones
-- its file needs (first, second, third degree felony ...).
INSERT IGNORE INTO `poggy_police_statute_classes` (`id`, `label`, `colour`, `sort`, `chargeable`, `archived`, `updated_by`, `updated_at`) VALUES ('capital', 'Capital crime', 'danger', 10, 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statute_classes` (`id`, `label`, `colour`, `sort`, `chargeable`, `archived`, `updated_by`, `updated_at`) VALUES ('felony', 'Felony', 'warning', 50, 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statute_classes` (`id`, `label`, `colour`, `sort`, `chargeable`, `archived`, `updated_by`, `updated_at`) VALUES ('misdemeanour', 'Misdemeanour', 'info', 60, 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statute_classes` (`id`, `label`, `colour`, `sort`, `chargeable`, `archived`, `updated_by`, `updated_at`) VALUES ('infraction', 'Infraction', 'muted', 70, 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statute_classes` (`id`, `label`, `colour`, `sort`, `chargeable`, `archived`, `updated_by`, `updated_at`) VALUES ('defence', 'Defence', 'success', 90, 0, 0, 'seed', 0);

-- The starter statute book: written for this script (no other MDT's text).
-- One row each, never changed by an update once it exists; Reset in the
-- Ledger brings this file's version back. Days are in-game days.
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-101', 'Disturbing the peace', 'public order', 'misdemeanour', 0, 2, 5, 15, 10, 0, 0, 'Shouting, brawling or carrying on so as to trouble the peace of a town.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-102', 'Public drunkenness', 'public order', 'infraction', 0, 1, 2, 10, 0, 0, 0, 'Being drunk and a nuisance in a street or public place.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-103', 'Discharging a firearm in town', 'public order', 'misdemeanour', 1, 5, 10, 30, 25, 0, 0, 'Firing a gun inside town limits without lawful cause.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-104', 'Brandishing a weapon', 'public order', 'misdemeanour', 1, 5, 10, 25, 25, 0, 0, 'Drawing or pointing a weapon at a person to frighten them.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-105', 'Vagrancy or loitering', 'public order', 'infraction', 0, 1, 2, 5, 0, 0, 0, 'Idling about a place with no business there after being told to move on.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-201', 'Assault', 'violence', 'misdemeanour', 2, 10, 15, 50, 50, 0, 25, 'Striking or hurting another person without a weapon.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-202', 'Assault with a deadly weapon', 'violence', 'felony', 10, 30, 50, 150, 150, 0, 75, 'Attacking a person with a gun, knife or other deadly thing.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-203', 'Assaulting a lawman', 'violence', 'felony', 15, 40, 75, 200, 200, 0, 100, 'Attacking a sworn officer in the course of their duty.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-204', 'Manslaughter', 'violence', 'felony', 20, 60, 100, 300, 300, 0, 150, 'Killing a person without intent, through recklessness or a fight.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-205', 'Murder', 'violence', 'felony', 60, 120, 300, 600, 0, 1, 300, 'Killing a person on purpose.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-206', 'Kidnapping or taking a hostage', 'violence', 'felony', 30, 80, 150, 400, 400, 0, 200, 'Seizing, binding or carrying off a person against their will.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-301', 'Petty theft', 'theft', 'misdemeanour', 1, 5, 10, 30, 25, 0, 0, 'Taking goods of small value that belong to another.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-302', 'Grand larceny', 'theft', 'felony', 10, 30, 50, 150, 150, 0, 75, 'Taking goods or money of great value that belong to another.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-303', 'Horse theft', 'theft', 'felony', 15, 40, 75, 200, 200, 0, 100, 'Taking a horse or wagon that belongs to another.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-304', 'Robbery', 'theft', 'felony', 20, 50, 100, 250, 250, 0, 150, 'Taking property off a person by force or the threat of it.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-305', 'Bank robbery', 'theft', 'felony', 40, 100, 200, 500, 0, 1, 250, 'Robbing a bank, its vault or its staff.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-306', 'Train or mail robbery', 'theft', 'felony', 40, 100, 200, 500, 0, 1, 300, 'Robbing a train, a stagecoach or the mail. A federal matter.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-307', 'Burglary or breaking and entering', 'theft', 'felony', 10, 30, 50, 150, 150, 0, 75, 'Entering a building or home unlawfully to steal or do harm.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-308', 'Grave robbing', 'theft', 'misdemeanour', 5, 15, 25, 75, 75, 0, 25, 'Disturbing a grave to take what was buried.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-309', 'Looting a body', 'theft', 'misdemeanour', 2, 8, 15, 40, 40, 0, 0, 'Robbing the dead or the helpless.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-401', 'Poaching', 'land and animals', 'infraction', 0, 3, 10, 40, 0, 0, 0, 'Killing protected game, or hunting where it is forbidden.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-402', 'Cruelty to animals', 'land and animals', 'misdemeanour', 1, 5, 10, 30, 25, 0, 0, 'Beating, starving or needlessly killing an animal.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-403', 'Trampling a pedestrian', 'land and animals', 'misdemeanour', 2, 8, 15, 50, 50, 0, 0, 'Riding or driving down a person on foot.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-501', 'Resisting arrest', 'against the law', 'misdemeanour', 2, 10, 20, 60, 60, 0, 25, 'Fighting off or fleeing a lawful arrest.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-502', 'Escaping custody', 'against the law', 'felony', 10, 30, 50, 150, 0, 1, 100, 'Breaking out of a cell, a wagon or an officer''s hold.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-503', 'Obstructing a lawman', 'against the law', 'misdemeanour', 1, 5, 10, 40, 40, 0, 0, 'Getting in the way of an officer at their work.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-504', 'Impersonating a lawman', 'against the law', 'felony', 10, 25, 50, 150, 150, 0, 50, 'Passing oneself off as a sworn officer.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-505', 'Bribing a witness or officer', 'against the law', 'felony', 5, 20, 50, 200, 200, 0, 50, 'Offering money or favours to sway a witness or an officer.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-506', 'Failure to pay a fine', 'against the law', 'misdemeanour', 1, 5, 0, 0, 50, 0, 0, 'Leaving a fine owed past the day it was due.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-601', 'Selling liquor without a licence', 'trade', 'misdemeanour', 1, 5, 20, 80, 80, 0, 0, 'Making or selling liquor without a county licence.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-602', 'Running an illegal game', 'trade', 'misdemeanour', 1, 5, 20, 80, 80, 0, 0, 'Keeping an unlicensed gambling game or a rigged one.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-603', 'Carrying stolen goods', 'trade', 'misdemeanour', 2, 8, 20, 60, 60, 0, 0, 'Holding or moving goods known to be stolen.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-701', 'Arson', 'property', 'felony', 20, 60, 100, 300, 300, 0, 150, 'Setting fire to a building, crop or property on purpose.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-702', 'Use of explosives', 'property', 'felony', 20, 60, 100, 300, 300, 0, 150, 'Using dynamite or other explosives to do harm or damage.', 1, 0, 'seed', 0);
INSERT IGNORE INTO `poggy_police_statutes` (`code`, `title`, `category`, `class`, `days_min`, `days_max`, `fine_min`, `fine_max`, `bond`, `no_bail`, `bounty`, `description`, `active`, `archived`, `updated_by`, `updated_at`) VALUES ('T-703', 'Destruction of property', 'property', 'misdemeanour', 1, 8, 20, 100, 100, 0, 0, 'Breaking or spoiling property that belongs to another.', 1, 0, 'seed', 0);
-- ==== /phase3:B ====

-- ==== phase3:A1 ====
-- ----------------------------------------------------------------------------
--  poggy_police_departments: one row per department (or office, or bench).
--  `job` is the framework job that makes someone an officer of it; `account`
--  the Poggy Banking job account duty pay may come from (NULL = the job's).
--  Archived, never deleted. Times are unix seconds.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_departments` (
  `id`               VARCHAR(32)  NOT NULL,
  `label`            VARCHAR(64)  NOT NULL,
  `short`            VARCHAR(16)  NOT NULL DEFAULT '',
  `job`              VARCHAR(64)  NOT NULL,
  `kind`             VARCHAR(16)  NOT NULL DEFAULT 'law',
  `jurisdiction`     VARCHAR(16)  NOT NULL DEFAULT 'county',
  `account`          VARCHAR(64)  NULL,
  `callsign_pattern` VARCHAR(32)  NOT NULL,
  `sort`             INT          NOT NULL DEFAULT 0,
  `archived`         TINYINT      NOT NULL DEFAULT 0,
  `seeded`           VARCHAR(16)  NULL,
  `updated_by`       VARCHAR(128) NULL,
  `updated_at`       INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  KEY `idx_ppdept_job` (`job`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_ranks: a department's ranks by framework grade. `powers` is
--  a JSON array of power names; `pay` is paid per duty-pay interval;
--  `hire_max_grade` the highest grade this rank may hire at (NULL = its own).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_ranks` (
  `id`              INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  `dept_id`         VARCHAR(32)   NOT NULL,
  `grade`           INT           NOT NULL DEFAULT 0,
  `label`           VARCHAR(64)   NOT NULL,
  `powers`          TEXT          NOT NULL,
  `pay`             DECIMAL(10,2) NOT NULL DEFAULT 0,
  `max_jail_days`   INT           NOT NULL DEFAULT 0,
  `max_fine`        INT           NOT NULL DEFAULT 0,
  `hire_max_grade`  INT           NULL,
  `aliases`         VARCHAR(255)  NULL,
  `archived`        TINYINT       NOT NULL DEFAULT 0,
  `updated_at`      INT UNSIGNED  NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_pprank_dept_grade` (`dept_id`, `grade`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
-- Added after the first test servers ran this file: other names a rank
-- answers to ("A|B", e.g. vorp_police's rank names, matched to job labels).
ALTER TABLE `poggy_police_ranks` ADD COLUMN `aliases` VARCHAR(255) NULL AFTER `hire_max_grade`;

-- ----------------------------------------------------------------------------
--  poggy_police_grants: one power given (allow 1) or taken away (allow 0)
--  for one character, whatever their rank. Shown by name, kept by id.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_grants` (
  `id`          INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `char_id`     VARCHAR(64)  NOT NULL,
  `char_name`   VARCHAR(128) NULL,
  `power`       VARCHAR(32)  NOT NULL,
  `allow`       TINYINT      NOT NULL DEFAULT 1,
  `granted_by`  VARCHAR(128) NULL,
  `created_at`  INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_ppgrant_char_power` (`char_id`, `power`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_officers: everyone who is or was an officer, with their
--  call-sign and last known department and grade (for offline lookups).
--  The framework's job stays the truth for who is an officer right now.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_officers` (
  `char_id`     VARCHAR(64)  NOT NULL,
  `char_name`   VARCHAR(128) NULL,
  `dept_id`     VARCHAR(32)  NULL,
  `grade`       INT          NOT NULL DEFAULT 0,
  `callsign`    VARCHAR(24)  NULL,
  `badge`       VARCHAR(32)  NULL,
  `hired_at`    INT UNSIGNED NULL,
  `hired_by`    VARCHAR(128) NULL,
  `fired_at`    INT UNSIGNED NULL,
  `last_seen`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`char_id`),
  KEY `idx_ppoff_dept` (`dept_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_duty_log: one row per shift. `last_at` follows the shift
--  while it is open (a restart closes it there); `ended_by` says who or what
--  ended it (self, disconnect, restart, a supervisor's name); `corrected`
--  marks a supervisor's correction (the audit keeps the before and after).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_duty_log` (
  `id`            INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  `char_id`       VARCHAR(64)   NOT NULL,
  `char_name`     VARCHAR(128)  NULL,
  `dept_id`       VARCHAR(32)   NULL,
  `job`           VARCHAR(64)   NULL,
  `grade`         INT           NOT NULL DEFAULT 0,
  `callsign`      VARCHAR(24)   NULL,
  `on_at`         INT UNSIGNED  NOT NULL,
  `off_at`        INT UNSIGNED  NULL,
  `last_at`       INT UNSIGNED  NOT NULL DEFAULT 0,
  `seconds`       INT           NOT NULL DEFAULT 0,
  `idle_seconds`  INT           NOT NULL DEFAULT 0,
  `paid`          DECIMAL(10,2) NOT NULL DEFAULT 0,
  `ended_by`      VARCHAR(128)  NULL,
  `corrected`     TINYINT       NOT NULL DEFAULT 0,
  `note`          VARCHAR(255)  NULL,
  PRIMARY KEY (`id`),
  KEY `idx_ppduty_char_on` (`char_id`, `on_at`),
  KEY `idx_ppduty_dept_on` (`dept_id`, `on_at`),
  KEY `idx_ppduty_off` (`off_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_duty_pay: every duty payment. `source`: server (new money)
--  or account (the department's Poggy Banking account).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_duty_pay` (
  `id`          INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  `shift_id`    INT UNSIGNED  NOT NULL,
  `char_id`     VARCHAR(64)   NOT NULL,
  `dept_id`     VARCHAR(32)   NULL,
  `amount`      DECIMAL(10,2) NOT NULL DEFAULT 0,
  `source`      VARCHAR(16)   NOT NULL DEFAULT 'server',
  `note`        VARCHAR(128)  NULL,
  `created_at`  INT UNSIGNED  NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  KEY `idx_ppdpay_char_at` (`char_id`, `created_at`),
  KEY `idx_ppdpay_shift` (`shift_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_audit: who changed what, with the record before and after
--  (JSON). Written by every admin change, hire, fire, promotion, grant,
--  shift ended or corrected by a supervisor, and every Ledger write.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_audit` (
  `id`           INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `actor_char`   VARCHAR(64)  NOT NULL,
  `actor_name`   VARCHAR(128) NULL,
  `action`       VARCHAR(64)  NOT NULL,
  `entity_type`  VARCHAR(32)  NOT NULL DEFAULT '',
  `entity_id`    VARCHAR(64)  NOT NULL DEFAULT '',
  `before_json`  LONGTEXT     NULL,
  `after_json`   LONGTEXT     NULL,
  `created_at`   INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  KEY `idx_ppaudit_entity` (`entity_type`, `entity_id`),
  KEY `idx_ppaudit_actor` (`actor_char`),
  KEY `idx_ppaudit_created` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  The shipped departments: one Sheriff's Office and the Bench. Seeded once,
--  never changed by an update (edit them in the Ledger).
-- ----------------------------------------------------------------------------
INSERT IGNORE INTO `poggy_police_departments` (`id`, `label`, `short`, `job`, `kind`, `jurisdiction`, `callsign_pattern`, `sort`, `seeded`, `updated_by`) VALUES ('sheriff', 'Sheriff''s Office', 'Sheriff', 'sheriff', 'law', 'county', '{short} {n}', 10, 'seed', 'seed');
INSERT IGNORE INTO `poggy_police_departments` (`id`, `label`, `short`, `job`, `kind`, `jurisdiction`, `callsign_pattern`, `sort`, `seeded`, `updated_by`) VALUES ('judge', 'The Bench', 'Judge', 'judge', 'judge', 'county', '{short} {n}', 90, 'seed', 'seed');
-- The ranks are seeded only while a department has none at all, so an owner
-- who moves a rank to another grade (or archives one) never sees the shipped
-- rank come back on the next start.
INSERT IGNORE INTO `poggy_police_ranks` (`dept_id`, `grade`, `label`, `powers`, `pay`, `max_jail_days`, `max_fine`, `hire_max_grade`) SELECT s.dept_id, s.grade, s.label, s.powers, s.pay, s.max_jail_days, s.max_fine, s.hire_max_grade FROM (SELECT 'sheriff' AS dept_id, 0 AS grade, 'Deputy' AS label, '["cuff","search","jail","fine","warrant_request","records_write","evidence_process","armoury","roster_view"]' AS powers, 2.00 AS pay, 5 AS max_jail_days, 100 AS max_fine, NULL AS hire_max_grade UNION ALL SELECT 'sheriff', 1, 'Undersheriff', '["cuff","search","jail","fine","warrant_request","records_write","records_delete","evidence_process","armoury","roster_view","bounty_post","investigate","deputise","hire","fire","promote","roster_manage"]', 3.00, 15, 300, 0 UNION ALL SELECT 'sheriff', 2, 'Sheriff', '["cuff","search","jail","fine","warrant_request","warrant_sign","records_write","records_delete","evidence_process","armoury","roster_view","roster_view_all","bounty_post","investigate","deputise","hire","fire","promote","roster_manage"]', 4.00, 30, 1000, NULL) AS s WHERE NOT EXISTS (SELECT 1 FROM `poggy_police_ranks` r WHERE r.dept_id = 'sheriff');
INSERT IGNORE INTO `poggy_police_ranks` (`dept_id`, `grade`, `label`, `powers`, `pay`, `max_jail_days`, `max_fine`, `hire_max_grade`) SELECT s.dept_id, s.grade, s.label, s.powers, s.pay, s.max_jail_days, s.max_fine, s.hire_max_grade FROM (SELECT 'judge' AS dept_id, 0 AS grade, 'Judge' AS label, '["warrant_sign","jail","fine","records_write","investigate","roster_view_all"]' AS powers, 4.00 AS pay, 365 AS max_jail_days, 5000 AS max_fine, NULL AS hire_max_grade) AS s WHERE NOT EXISTS (SELECT 1 FROM `poggy_police_ranks` r WHERE r.dept_id = 'judge');
-- ==== /phase3:A1 ====

-- ==== 1.1.0: the SOP, and police jobs that were renamed ====
-- ----------------------------------------------------------------------------
--  poggy_police_sop_fields: the SOP form (server name, years ...), only what
--  an admin typed. poggy_police_sop_sections: only the sections an admin
--  changed, hid, moved or added; an empty title or body means the shipped one,
--  sort -1 the shipped place.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_sop_fields` (
  `k`           VARCHAR(32)  NOT NULL,
  `v`           VARCHAR(255) NOT NULL DEFAULT '',
  `updated_by`  VARCHAR(128) NULL,
  `updated_at`  INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`k`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS `poggy_police_sop_sections` (
  `id`          VARCHAR(64)  NOT NULL,
  `chapter`     VARCHAR(32)  NOT NULL DEFAULT '',
  `title`       VARCHAR(160) NOT NULL DEFAULT '',
  `body`        MEDIUMTEXT   NULL,
  `sort`        INT          NOT NULL DEFAULT -1,
  `hidden`      TINYINT      NOT NULL DEFAULT 0,
  `custom`      TINYINT      NOT NULL DEFAULT 0,
  `updated_by`  VARCHAR(128) NULL,
  `updated_at`  INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_police_job_moves: a job name an office had before (lower case), so
--  people who were away when it was renamed are moved when they log in.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_job_moves` (
  `old_job`     VARCHAR(64)  NOT NULL,
  `dept_id`     VARCHAR(32)  NOT NULL,
  `created_at`  INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`old_job`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
-- ==== /1.1.0 ====

-- ==== 1.2.0: the Records Office ====
-- ----------------------------------------------------------------------------
--  poggy_police_requests: every request filed at a Records Office desk, and
--  every change of name (kind name_change; done at once, or a request when
--  approval is on). details: what was asked, in the asker's words (a change
--  of name keeps the new name as JSON). status: open, approved, denied,
--  withdrawn or done. owed: a fee to give back the next time they are on.
--  applied: a granted change of name is on the character.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_police_requests` (
  `id`                INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `kind`              VARCHAR(32)  NOT NULL,
  `char_id`           VARCHAR(64)  NOT NULL,
  `char_name`         VARCHAR(128) NOT NULL DEFAULT '',
  `details`           TEXT         NULL,
  `fee`               INT UNSIGNED NOT NULL DEFAULT 0,
  `status`            VARCHAR(16)  NOT NULL DEFAULT 'open',
  `answer`            TEXT         NULL,
  `answered_by_char`  VARCHAR(64)  NULL,
  `answered_by_name`  VARCHAR(128) NULL,
  `answered_at`       INT UNSIGNED NOT NULL DEFAULT 0,
  `applied`           TINYINT      NOT NULL DEFAULT 0,
  `owed`              INT UNSIGNED NOT NULL DEFAULT 0,
  `seen`              TINYINT      NOT NULL DEFAULT 0,
  `office`            VARCHAR(64)  NOT NULL DEFAULT '',
  `created_at`        INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  KEY `idx_ppreq_status` (`status`, `created_at`),
  KEY `idx_ppreq_char` (`char_id`, `created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
-- ==== /1.2.0 ====
