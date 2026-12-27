-- ============================================================================
--  poggy_trains · database
--  ---------------------------------------------------------------------------
--  poggy_core runs this file every time poggy_trains starts: missing tables,
--  columns and indexes are added and anything already there is left alone.
--  There is nothing to import.
-- ============================================================================

-- One row per conductor: `data` is their record (rounds by route and way, stops,
-- passengers, miles, clean rounds, towers used, achievements) as JSON.
CREATE TABLE IF NOT EXISTS `poggy_trains_conductors` (
    `char_id`     VARCHAR(64)  NOT NULL,
    `name`        VARCHAR(100) NOT NULL DEFAULT '',
    `data`        LONGTEXT     NOT NULL,
    `updated_at`  TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`char_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Money for conductors who left the game in the middle of a trip. A row goes when it is paid.
CREATE TABLE IF NOT EXISTS `poggy_trains_owed` (
    `char_id`     VARCHAR(64)   NOT NULL,
    `name`        VARCHAR(100)  NOT NULL DEFAULT '',
    `amount`      DECIMAL(10,2) NOT NULL DEFAULT 0,
    `route`       VARCHAR(100)  NOT NULL DEFAULT '',
    `updated_at`  TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`char_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
