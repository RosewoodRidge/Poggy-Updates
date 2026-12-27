-- ============================================================================
--  poggy_mining · database
--  ---------------------------------------------------------------------------
--  poggy_core runs this file every time poggy_mining starts: missing tables,
--  columns and indexes are added and anything already there is left alone.
--  There is nothing to import.
--
--  To manage it yourself instead, set PoggyCoreConfig.Sql.AutoInstall = false
--  in poggy_core/config.lua and import this file, or run
--  `poggycore sql install poggy_mining` in the server console.
-- ============================================================================

-- ----------------------------------------------------------------------------
--  poggy_mining_tools: one row per pickaxe in the world.
--  A pickaxe carries only its `uid` in the item's metadata; how worn it is
--  lives here, so it survives being stored, traded or dropped. A row is
--  deleted when its pickaxe breaks.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_mining_tools` (
    `uid`            VARCHAR(24)  NOT NULL,
    `item`           VARCHAR(64)  NOT NULL,
    `durability`     INT          NOT NULL DEFAULT 0,
    `max_durability` INT          NOT NULL DEFAULT 0,
    `description`    VARCHAR(128) NOT NULL DEFAULT '',
    `tempered`       TINYINT      NOT NULL DEFAULT 0,
    `created_at`     TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`uid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Tempered at an anvil (once per pickaxe). Added after the first test builds.
ALTER TABLE `poggy_mining_tools` ADD COLUMN `tempered` TINYINT NOT NULL DEFAULT 0;

-- ----------------------------------------------------------------------------
--  poggy_mining_orders: what is smelting in a forge's fire.
--  `forge` is the forge's storage id, `ready_at` a unix time. When the time
--  comes the items go into that storage and the row is deleted, also after a
--  restart.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_mining_orders` (
    `id`        INT          NOT NULL AUTO_INCREMENT,
    `forge`     VARCHAR(96)  NOT NULL,
    `forge_label` VARCHAR(96) NOT NULL DEFAULT '',
    `char_id`   VARCHAR(64)  NOT NULL,
    `recipe`    VARCHAR(64)  NOT NULL,
    `item`      VARCHAR(64)  NOT NULL,
    `qty`       INT          NOT NULL DEFAULT 1,
    `ready_at`  BIGINT       NOT NULL,
    PRIMARY KEY (`id`),
    INDEX `idx_poggy_mining_orders_ready` (`ready_at`),
    INDEX `idx_poggy_mining_orders_owner` (`forge`, `char_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_mining_journal: what each character has dug, and where. One row per
--  ore per rock. `rock` is where the rock stands, to the metre ("2757:1303").
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_mining_journal` (
    `char_id`  VARCHAR(64) NOT NULL,
    `rock`     VARCHAR(32) NOT NULL,
    `item`     VARCHAR(64) NOT NULL,
    `found_at` TIMESTAMP   NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`char_id`, `rock`, `item`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  Items (VORP's `items` table). Rows a server already has are left alone.
--  On RSG and QBR there is no such table, poggy_core skips this, and the
--  script names the missing items at start: add them to your items file.
--  Icons for the new ones are in docs/item_images.
-- ----------------------------------------------------------------------------
-- poggy: only-if-table items
INSERT IGNORE INTO `items` (`item`, `label`, `limit`, `can_remove`, `type`, `usable`) VALUES
    ('coal',               'Coal',                100, 1, 'item_standard', 0),
    ('ironore',            'Iron Ore',            100, 1, 'item_standard', 0),
    ('zincore',            'Zinc Ore',            100, 1, 'item_standard', 0),
    ('nickelore',          'Nickel Ore',          100, 1, 'item_standard', 0),
    ('copperore',          'Copper Ore',          100, 1, 'item_standard', 0),
    ('silverore',          'Silver Ore',          100, 1, 'item_standard', 0),
    ('golden_nugget',      'Golden Nugget',       100, 1, 'item_standard', 0),
    ('platinumore',        'Platinum Ore',        100, 1, 'item_standard', 0),
    ('ironbar',            'Iron Bar',            50,  1, 'item_standard', 0),
    ('copperbar',          'Copper Bar',          50,  1, 'item_standard', 0),
    ('steelbar',           'Steel Bar',           50,  1, 'item_standard', 0),
    ('blacksteelbar',      'Black Steel Bar',     50,  1, 'item_standard', 0),
    ('wood',               'Wood',                100, 1, 'item_standard', 0),
    ('rock',               'Rock',                100, 1, 'item_standard', 0),
    ('salt',               'Salt',                100, 1, 'item_standard', 0),
    ('sulfur',             'Sulfur',              100, 1, 'item_standard', 0),
    ('leadore',            'Lead Ore',            100, 1, 'item_standard', 0),
    ('nitrite',            'Nitrite',             100, 1, 'item_standard', 0),
    ('ruby_uncut',         'Uncut Ruby',          50,  1, 'item_standard', 0),
    ('sapphire_uncut',     'Uncut Sapphire',      50,  1, 'item_standard', 0),
    ('emerald_uncut',      'Uncut Emerald',       50,  1, 'item_standard', 0),
    ('diamond_uncut',      'Uncut Diamond',       50,  1, 'item_standard', 0),
    ('mining_journal',     'Mining Journal',      1,   1, 'item_standard', 1),
    ('pickaxe',            'Pickaxe',             2,   1, 'item_standard', 1),
    ('pickaxe_iron',       'Iron Pickaxe',        2,   1, 'item_standard', 1),
    ('pickaxe_copper',     'Copper Pickaxe',      2,   1, 'item_standard', 1),
    ('pickaxe_steel',      'Steel Pickaxe',       2,   1, 'item_standard', 1),
    ('pickaxe_blacksteel', 'Black Steel Pickaxe', 2,   1, 'item_standard', 1);
