-- ============================================================================
--  poggy_pawnshop · database
--  ---------------------------------------------------------------------------
--  poggy_core runs this file every time poggy_pawnshop starts: missing tables,
--  columns and indexes are added and anything already there is left alone.
--  There is nothing to import.
--
--  To manage it yourself instead, set PoggyCoreConfig.Sql.AutoInstall = false
--  in poggy_core/config.lua and import this file, or run
--  `poggycore sql install poggy_pawnshop` in the server console.
-- ============================================================================

-- ----------------------------------------------------------------------------
--  poggy_pawnshop_tickets: goods a character pawned and may still buy back.
--  `stack` says which goods are interchangeable, `meta` is what makes them
--  special (a weapon's serial number and customization, an item's metadata).
--  `paid` and `back` are for one piece. `due_at` is in seconds since 1970.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_pawnshop_tickets` (
    `id`          INT            NOT NULL AUTO_INCREMENT,
    `shop`        VARCHAR(50)    NOT NULL,
    `charid`      VARCHAR(64)    NOT NULL,
    `stack`       VARCHAR(190)   NOT NULL,
    `item`        VARCHAR(100)   NOT NULL,
    `label`       VARCHAR(150)   NOT NULL,
    `weapon`      TINYINT        NOT NULL DEFAULT 0,
    `qty`         INT            NOT NULL DEFAULT 1,
    `meta`        LONGTEXT       NULL,
    `paid`        DOUBLE         NOT NULL DEFAULT 0,
    `back`        DOUBLE         NOT NULL DEFAULT 0,
    `created_at`  BIGINT         NOT NULL DEFAULT 0,
    `due_at`      BIGINT         NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    INDEX `idx_owner` (`charid`, `shop`),
    INDEX `idx_due` (`due_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_pawnshop_shelf: goods nobody bought back in time, for sale to anybody.
--  `paid` is what the shop paid for one piece, `since` when it was put out.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_pawnshop_shelf` (
    `id`          INT            NOT NULL AUTO_INCREMENT,
    `stack`       VARCHAR(190)   NOT NULL,
    `shop`        VARCHAR(50)    NOT NULL,
    `item`        VARCHAR(100)   NOT NULL,
    `label`       VARCHAR(150)   NOT NULL,
    `weapon`      TINYINT        NOT NULL DEFAULT 0,
    `qty`         INT            NOT NULL DEFAULT 1,
    `meta`        LONGTEXT       NULL,
    `paid`        DOUBLE         NOT NULL DEFAULT 0,
    `since`       BIGINT         NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    UNIQUE KEY `idx_stack` (`stack`),
    INDEX `idx_shop` (`shop`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_pawnshop_collectors: what each collector's piece is worth now.
--  `updated_at` is when it last went up, `sold` how many the shop has taken.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_pawnshop_collectors` (
    `item`        VARCHAR(100)   NOT NULL,
    `value`       DOUBLE         NOT NULL DEFAULT 0,
    `updated_at`  BIGINT         NOT NULL DEFAULT 0,
    `sold`        INT            NOT NULL DEFAULT 0,
    PRIMARY KEY (`item`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
