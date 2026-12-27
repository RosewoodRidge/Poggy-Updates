-- ============================================================================
--  poggy_pinboard · database
--  ---------------------------------------------------------------------------
--  poggy_core runs this file every time poggy_pinboard starts: missing tables,
--  columns and indexes are added and anything already there is left alone.
--  There is nothing to import.
--
--  To manage it yourself instead, set PoggyCoreConfig.Sql.AutoInstall = false
--  in poggy_core/config.lua and import this file, or run
--  `poggycore sql install poggy_pinboard` in the server console.
-- ============================================================================

-- ----------------------------------------------------------------------------
--  poggy_pinboard_boards: the boards staff put up in game. The ones in
--  config.lua are not in here. `jobs` is a list of job names with commas.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_pinboard_boards` (
    `id`          INT            NOT NULL AUTO_INCREMENT,
    `name`        VARCHAR(60)    NOT NULL,
    `kind`        VARCHAR(20)    NOT NULL DEFAULT 'standing',
    `x`           DOUBLE         NOT NULL,
    `y`           DOUBLE         NOT NULL,
    `z`           DOUBLE         NOT NULL,
    `h`           DOUBLE         NOT NULL DEFAULT 0,
    `jobs`        VARCHAR(255)   NOT NULL DEFAULT '',
    `blip`        TINYINT        NOT NULL DEFAULT 1,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_pinboard_pins: what hangs on the boards. `x` and `y` are the middle
--  of a pin, `w` and `h` its size, in metres on the planks. `fine` and
--  `coarse` are its rough versions. `expires_at` is in seconds since 1970,
--  0 for a pin that stays.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_pinboard_pins` (
    `id`          INT            NOT NULL AUTO_INCREMENT,
    `board`       VARCHAR(60)    NOT NULL,
    `charid`      VARCHAR(64)    NOT NULL,
    `author`      VARCHAR(120)   NOT NULL DEFAULT '',
    `kind`        VARCHAR(10)    NOT NULL,
    `style`       VARCHAR(20)    NOT NULL DEFAULT '',
    `title`       VARCHAR(255)   NOT NULL DEFAULT '',
    `body`        TEXT           NULL,
    `signed`      VARCHAR(255)   NOT NULL DEFAULT '',
    `url`         VARCHAR(600)   NOT NULL DEFAULT '',
    `x`           DOUBLE         NOT NULL,
    `y`           DOUBLE         NOT NULL,
    `w`           DOUBLE         NOT NULL,
    `h`           DOUBLE         NOT NULL,
    `mould`       VARCHAR(10)    NOT NULL,
    `dict`        VARCHAR(60)    NOT NULL,
    `fine`        TEXT           NOT NULL,
    `coarse`      TEXT           NOT NULL,
    `created_at`  BIGINT         NOT NULL DEFAULT 0,
    `expires_at`  BIGINT         NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    INDEX `idx_board` (`board`),
    INDEX `idx_expires` (`expires_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  poggy_pinboard_files: the pictures themselves, as text. For each pin its
--  texture file (`tex`), the pin as it hangs (`face`) and, for a picture, the
--  whole of it to look at up close (`full`).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `poggy_pinboard_files` (
    `pin`         INT            NOT NULL,
    `what`        VARCHAR(8)     NOT NULL,
    `data`        MEDIUMTEXT     NOT NULL,
    PRIMARY KEY (`pin`, `what`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
