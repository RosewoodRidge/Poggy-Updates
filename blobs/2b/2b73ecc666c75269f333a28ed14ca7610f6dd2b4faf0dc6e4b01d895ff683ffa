-- ============================================================================
--  poggy_screens · database
--  ---------------------------------------------------------------------------
--  poggy_core runs this file every time poggy_screens starts: missing tables,
--  columns and indexes are added and everything already there is left alone.
--  There is nothing to import. To manage it yourself instead, set
--  PoggyCoreConfig.Sql.AutoInstall = false in poggy_core/config.lua and import
--  this file, or run `poggycore sql install poggy_screens` in the server console.
-- ============================================================================

-- Every screen placed in the world. Loaded into memory when the script starts.
--   owner       the character who placed it
--   size        s, m or l            kind   g (glows) or l (lit by the sun and lamps)
--   shape       '' landscape, p portrait, q square, b banner
--   style       what stands round the picture: plain, or a frame, billboard, easel ...
--   fit         the lamp fitting on it ('' = none)
--   tint        the colour of what stands round it (0 = the style's own look; the rest: shared/tints.lua)
--   view_range  how near (metres) a player must be to see and hear it
--   slides      the playlist, as JSON (on a space nobody rents: its own sign)
--   vacant_slides  a space's own sign, kept here while a player rents it; it comes back when the space is empty
--   anchor      when the playlist began (milliseconds), so every player sees the same slide
--   space       1 = a space staff put up for players to rent (owner is its renter, '' = nobody)
--   price       a space's own price a day (0 = the price of its size)
--   paid_until  when the rent runs out (milliseconds; 0 = no rent on this screen)
--   closes_at   the last moment a space's rent may be paid up to (milliseconds; 0 = open, no end)
--   job         the job a space belongs to: it runs the space and its rent is the job's takings ('' = none)
CREATE TABLE IF NOT EXISTS `poggy_screens` (
    `id`         INT(11)      NOT NULL AUTO_INCREMENT,
    `owner`      VARCHAR(64)  NOT NULL DEFAULT '',
    `owner_name` VARCHAR(128) NOT NULL DEFAULT '',
    `x`          DOUBLE       NOT NULL DEFAULT 0,
    `y`          DOUBLE       NOT NULL DEFAULT 0,
    `z`          DOUBLE       NOT NULL DEFAULT 0,
    `heading`    FLOAT        NOT NULL DEFAULT 0,
    `tilt`       FLOAT        NOT NULL DEFAULT 0,
    `size`       VARCHAR(1)   NOT NULL DEFAULT 'm',
    `kind`       VARCHAR(1)   NOT NULL DEFAULT 'l',
    `lamp`       TINYINT(1)   NOT NULL DEFAULT 0,
    `shape`      VARCHAR(2)   NOT NULL DEFAULT '',
    `style`      VARCHAR(16)  NOT NULL DEFAULT 'plain',
    `fit`        VARCHAR(16)  NOT NULL DEFAULT '',
    `tint`       SMALLINT     NOT NULL DEFAULT 0,
    `view_range` FLOAT        NOT NULL DEFAULT 25,
    `slides`     LONGTEXT     NULL DEFAULT NULL,
    `vacant_slides` LONGTEXT  NULL DEFAULT NULL,
    `anchor`     BIGINT       NOT NULL DEFAULT 0,
    `space`      TINYINT(1)   NOT NULL DEFAULT 0,
    `price`      INT(11)      NOT NULL DEFAULT 0,
    `paid_until` BIGINT       NOT NULL DEFAULT 0,
    `job`        VARCHAR(64)  NOT NULL DEFAULT '',
    `closes_at`  BIGINT       NOT NULL DEFAULT 0,
    `created_at` TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    KEY `idx_poggy_screens_owner` (`owner`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
-- Added in 0.4.0 (a screen placed before then is a plain landscape one).
ALTER TABLE `poggy_screens` ADD COLUMN `shape` VARCHAR(2) NOT NULL DEFAULT '';
ALTER TABLE `poggy_screens` ADD COLUMN `style` VARCHAR(16) NOT NULL DEFAULT 'plain';
ALTER TABLE `poggy_screens` ADD COLUMN `fit` VARCHAR(16) NOT NULL DEFAULT '';
-- Added in 0.7.0 (rent: a screen placed before then has no rent on it).
ALTER TABLE `poggy_screens` ADD COLUMN `space` TINYINT(1) NOT NULL DEFAULT 0;
ALTER TABLE `poggy_screens` ADD COLUMN `price` INT(11) NOT NULL DEFAULT 0;
ALTER TABLE `poggy_screens` ADD COLUMN `paid_until` BIGINT NOT NULL DEFAULT 0;
ALTER TABLE `poggy_screens` ADD COLUMN `job` VARCHAR(64) NOT NULL DEFAULT '';
ALTER TABLE `poggy_screens` ADD COLUMN `tilt` FLOAT NOT NULL DEFAULT 0;
-- Added in 0.7.1 (a space's own sign).
ALTER TABLE `poggy_screens` ADD COLUMN `vacant_slides` LONGTEXT NULL DEFAULT NULL;
-- Added in 0.8.0 (a screen placed before then keeps its style's own look).
ALTER TABLE `poggy_screens` ADD COLUMN `tint` SMALLINT NOT NULL DEFAULT 0;
-- Added in 0.9.0 (a space placed before then is open to renters).
ALTER TABLE `poggy_screens` ADD COLUMN `closes_at` BIGINT NOT NULL DEFAULT 0;

-- Rent paid for a job's spaces, waiting to be collected by the job.
--   amount     what is waiting now        collected  everything collected so far
CREATE TABLE IF NOT EXISTS `poggy_screen_takings` (
    `job`        VARCHAR(64) NOT NULL,
    `amount`     BIGINT      NOT NULL DEFAULT 0,
    `collected`  BIGINT      NOT NULL DEFAULT 0,
    `updated_at` TIMESTAMP   NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`job`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- Shows: something that starts on a screen at set times of the real day.
--   mode           daily (at the listed times) or every (every so many minutes)
--   times          the times of day for "daily", as JSON: ["18:00", "21:30"]
--   every_minutes  the gap for "every"
--   slides         what the show plays, as JSON
CREATE TABLE IF NOT EXISTS `poggy_screen_shows` (
    `id`               INT(11)      NOT NULL AUTO_INCREMENT,
    `screen_id`        INT(11)      NOT NULL DEFAULT 0,
    `title`            VARCHAR(128) NOT NULL DEFAULT '',
    `mode`             VARCHAR(8)   NOT NULL DEFAULT 'daily',
    `times`            LONGTEXT     NULL DEFAULT NULL,
    `every_minutes`    INT(11)      NOT NULL DEFAULT 0,
    `announce_minutes` INT(11)      NOT NULL DEFAULT 0,
    `slides`           LONGTEXT     NULL DEFAULT NULL,
    `enabled`          TINYINT(1)   NOT NULL DEFAULT 1,
    `created_by`       VARCHAR(64)  NOT NULL DEFAULT '',
    `created_at`       TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    KEY `idx_poggy_screen_shows_screen` (`screen_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
