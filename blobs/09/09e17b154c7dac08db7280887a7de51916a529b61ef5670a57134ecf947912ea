-- ============================================================================
--  poggy_banking · database
--  ---------------------------------------------------------------------------
--  poggy_core runs this file every time poggy_banking starts: missing tables,
--  columns and indexes are added and everything already there is left alone.
--  There is nothing to import. To manage it yourself instead, set
--  PoggyCoreConfig.Sql.AutoInstall = false in poggy_core/config.lua and import
--  this file.
--
--  Coming from poggy_banking 1.x (bank_users / bank_loans / bank_transactions):
--  sql/migrations/001.sql moves your balances, safe boxes and loans across
--  the first time this version starts. Nothing is dropped.
-- ============================================================================

-- ----------------------------------------------------------------------------
--  1. Accounts: one row per character per branch. Money is DECIMAL; the
--     script only ever writes `balance = balance +/- ?` with a guard.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_accounts` (
    `id`             INT UNSIGNED  NOT NULL AUTO_INCREMENT,
    `charidentifier` VARCHAR(64)   NOT NULL,
    `branch`         VARCHAR(40)   NOT NULL,
    `balance`        DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `opened_at`      TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `last_used_at`   TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_char_branch` (`charidentifier`, `branch`),
    KEY `idx_char` (`charidentifier`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  2. Transactions: every movement, with a kind (shared/sh_kinds.lua).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_transactions` (
    `id`             BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    `charidentifier` VARCHAR(64)   NOT NULL,
    `branch`         VARCHAR(40)   NOT NULL DEFAULT '',
    `kind`           VARCHAR(32)   NOT NULL,
    `amount`         DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `balance_after`  DECIMAL(14,2) NULL DEFAULT NULL,
    `counterparty`   VARCHAR(64)   NULL DEFAULT NULL,
    `reference`      VARCHAR(64)   NULL DEFAULT NULL,
    `note`           VARCHAR(190)  NOT NULL DEFAULT '',
    `created_at`     TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    KEY `idx_char_time` (`charidentifier`, `created_at`),
    KEY `idx_kind_time` (`kind`, `created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- The 1.x table had these columns under other names; add ours if missing.
ALTER TABLE `bank_transactions` ADD COLUMN `branch`        VARCHAR(40)   NOT NULL DEFAULT '';
ALTER TABLE `bank_transactions` ADD COLUMN `kind`          VARCHAR(32)   NOT NULL DEFAULT '';
ALTER TABLE `bank_transactions` ADD COLUMN `balance_after` DECIMAL(14,2) NULL DEFAULT NULL;
ALTER TABLE `bank_transactions` ADD COLUMN `counterparty`  VARCHAR(64)   NULL DEFAULT NULL;
ALTER TABLE `bank_transactions` ADD COLUMN `reference`     VARCHAR(64)   NULL DEFAULT NULL;
ALTER TABLE `bank_transactions` ADD COLUMN `note`          VARCHAR(190)  NOT NULL DEFAULT '';
ALTER TABLE `bank_transactions` ADD INDEX `idx_char_time` (`charidentifier`, `created_at`);
ALTER TABLE `bank_transactions` ADD INDEX `idx_kind_time` (`kind`, `created_at`);

-- ----------------------------------------------------------------------------
--  3. Wires: money in transit between branches. Debited at send, credited at
--     arrival, so it is in exactly one place at every moment.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_wires` (
    `id`             BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    `charidentifier` VARCHAR(64)   NOT NULL,
    `to_char`        VARCHAR(64)   NOT NULL,
    `from_branch`    VARCHAR(40)   NOT NULL,
    `to_branch`      VARCHAR(40)   NOT NULL,
    `amount`         DECIMAL(14,2) NOT NULL,
    `fee`            DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `state`          VARCHAR(12)   NOT NULL DEFAULT 'pending',
    `sent_at`        TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `arrives_at`     TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `landed_at`      TIMESTAMP     NULL DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_state_arrives` (`state`, `arrives_at`),
    KEY `idx_char` (`charidentifier`),
    KEY `idx_to_char` (`to_char`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  4. Safe deposit boxes: slots bought per character per branch. The items
--     live in the framework's inventory as a stash.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_safeboxes` (
    `charidentifier` VARCHAR(64) NOT NULL,
    `branch`         VARCHAR(40) NOT NULL,
    `slots`          INT         NOT NULL DEFAULT 10,
    PRIMARY KEY (`charidentifier`, `branch`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  5. Loans. The 1.x table is kept and extended; old columns stay.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_loans` (
    `id`                       INT UNSIGNED  NOT NULL AUTO_INCREMENT,
    `recipient_charidentifier` VARCHAR(64)   NOT NULL,
    `lender_charidentifier`    VARCHAR(64)   NOT NULL DEFAULT '',
    `branch`                   VARCHAR(40)   NOT NULL DEFAULT '',
    `amount`                   DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `rate_pct`                 DECIMAL(6,2)  NOT NULL DEFAULT 0.00,
    `total_due`                DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `remaining`                DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `payment_amount`           DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `payment_schedule`         VARCHAR(20)   NOT NULL DEFAULT 'monthly',
    `payments_total`           INT           NOT NULL DEFAULT 0,
    `payments_remaining`       INT           NOT NULL DEFAULT 0,
    `next_payment_at`          TIMESTAMP     NULL DEFAULT NULL,
    `missed_since`             TIMESTAMP     NULL DEFAULT NULL,
    `state`                    VARCHAR(12)   NOT NULL DEFAULT 'active',
    `purpose`                  VARCHAR(190)  NOT NULL DEFAULT '',
    `created_at`               TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `closed_at`                TIMESTAMP     NULL DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_recipient` (`recipient_charidentifier`),
    KEY `idx_state_next` (`state`, `next_payment_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

ALTER TABLE `bank_loans` ADD COLUMN `branch`             VARCHAR(40)   NOT NULL DEFAULT '';
ALTER TABLE `bank_loans` ADD COLUMN `rate_pct`           DECIMAL(6,2)  NOT NULL DEFAULT 0.00;
ALTER TABLE `bank_loans` ADD COLUMN `total_due`          DECIMAL(14,2) NOT NULL DEFAULT 0.00;
ALTER TABLE `bank_loans` ADD COLUMN `payments_total`     INT           NOT NULL DEFAULT 0;
ALTER TABLE `bank_loans` ADD COLUMN `next_payment_at`    TIMESTAMP     NULL DEFAULT NULL;
ALTER TABLE `bank_loans` ADD COLUMN `missed_since`       TIMESTAMP     NULL DEFAULT NULL;
ALTER TABLE `bank_loans` ADD COLUMN `state`              VARCHAR(12)   NOT NULL DEFAULT 'active';
ALTER TABLE `bank_loans` ADD COLUMN `purpose`            VARCHAR(190)  NOT NULL DEFAULT '';
ALTER TABLE `bank_loans` ADD COLUMN `closed_at`          TIMESTAMP     NULL DEFAULT NULL;
ALTER TABLE `bank_loans` ADD COLUMN `lender_charidentifier` VARCHAR(64) NOT NULL DEFAULT '';
ALTER TABLE `bank_loans` ADD INDEX `idx_state_next` (`state`, `next_payment_at`);

-- Columns the 1.x script wrote at runtime and migration 001 reads. A table
-- that never had them gets them empty, so the migration cannot fail on a
-- missing column; a fresh install carries three unused legacy columns.
ALTER TABLE `bank_loans` ADD COLUMN `bank_city`         VARCHAR(50) NULL DEFAULT NULL;
ALTER TABLE `bank_loans` ADD COLUMN `defaulted`         TINYINT(1)  NOT NULL DEFAULT 0;
ALTER TABLE `bank_loans` ADD COLUMN `next_payment_date` TIMESTAMP   NULL DEFAULT NULL;

-- How interest is charged on this loan ('flat' for loans made before 3.0),
-- who made it ('self' = the borrower at the counter, 'staff'), and the
-- interest taken so far.
ALTER TABLE `bank_loans` ADD COLUMN `interest_mode` VARCHAR(10)   NOT NULL DEFAULT 'flat';
ALTER TABLE `bank_loans` ADD COLUMN `source`        VARCHAR(10)   NOT NULL DEFAULT 'staff';
ALTER TABLE `bank_loans` ADD COLUMN `interest_paid` DECIMAL(14,2) NOT NULL DEFAULT 0.00;

-- ----------------------------------------------------------------------------
--  6. Collateral types: what the bank lends against, set up by an admin in
--     the bank menu. Each names a table of another script, the column that
--     holds the owner, how one is valued and how one is taken.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_collateral_types` (
    `id`                 INT UNSIGNED  NOT NULL AUTO_INCREMENT,
    `label`              VARCHAR(60)   NOT NULL,
    `enabled`            TINYINT(1)    NOT NULL DEFAULT 1,
    `table_name`         VARCHAR(64)   NOT NULL,
    `id_column`          VARCHAR(64)   NOT NULL,
    `owner_column`       VARCHAR(64)   NOT NULL,
    `name_column`        VARCHAR(64)   NOT NULL DEFAULT '',
    `type_column`        VARCHAR(64)   NOT NULL DEFAULT '',
    `filter_column`      VARCHAR(64)   NOT NULL DEFAULT '',
    `filter_value`       VARCHAR(120)  NOT NULL DEFAULT '',
    `value_mode`         VARCHAR(10)   NOT NULL DEFAULT 'fixed',
    `value_fixed`        DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `value_column`       VARCHAR(64)   NOT NULL DEFAULT '',
    `config_resource`    VARCHAR(80)   NOT NULL DEFAULT '',
    `config_files`       VARCHAR(250)  NOT NULL DEFAULT '',
    `config_path`        TEXT          NULL,
    `config_key_field`   VARCHAR(64)   NOT NULL DEFAULT '',
    `config_price_field` VARCHAR(64)   NOT NULL DEFAULT '',
    `percent`            DECIMAL(5,2)  NOT NULL DEFAULT 60.00,
    `seize_mode`         VARCHAR(10)   NOT NULL DEFAULT 'owner',
    `seize_owner_value`  VARCHAR(64)   NOT NULL DEFAULT '',
    `flag_column`        VARCHAR(64)   NOT NULL DEFAULT '',
    `flag_taken`         VARCHAR(64)   NOT NULL DEFAULT '1',
    `flag_restored`      VARCHAR(64)   NOT NULL DEFAULT '0',
    `created_at`         TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Leave-out rules, as JSON: [{ column, op, value }].
ALTER TABLE `bank_collateral_types` ADD COLUMN `rules` TEXT NULL;
-- The range a credit score moves `percent` through (0 = it does not move).
ALTER TABLE `bank_collateral_types` ADD COLUMN `percent_min` DECIMAL(5,2) NOT NULL DEFAULT 0.00;
ALTER TABLE `bank_collateral_types` ADD COLUMN `percent_max` DECIMAL(5,2) NOT NULL DEFAULT 0.00;
-- A script to tell when one is taken or returned: exports[resource][export](id, taken).
ALTER TABLE `bank_collateral_types` ADD COLUMN `notify_resource` VARCHAR(80) NOT NULL DEFAULT '';
ALTER TABLE `bank_collateral_types` ADD COLUMN `notify_export`   VARCHAR(64) NOT NULL DEFAULT '';
-- Prices kept in another table: alone, or beside a config price list.
ALTER TABLE `bank_collateral_types` ADD COLUMN `price_table`      VARCHAR(64) NOT NULL DEFAULT '';
ALTER TABLE `bank_collateral_types` ADD COLUMN `price_key_column` VARCHAR(64) NOT NULL DEFAULT '';
ALTER TABLE `bank_collateral_types` ADD COLUMN `price_column`     VARCHAR(64) NOT NULL DEFAULT '';

-- ----------------------------------------------------------------------------
--  7. What is put up against each loan. type_id 0 is cash held from the
--     borrower's account (item_id is then the branch). state: pledged,
--     released (loan ended, given back), seized, restored (seized, then
--     returned by staff), missing (no longer the borrower's when taken).
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_loan_collateral` (
    `id`          INT UNSIGNED  NOT NULL AUTO_INCREMENT,
    `loan_id`     INT UNSIGNED  NOT NULL,
    `type_id`     INT UNSIGNED  NOT NULL DEFAULT 0,
    `type_label`  VARCHAR(60)   NOT NULL DEFAULT '',
    `item_id`     VARCHAR(64)   NOT NULL,
    `item_name`   VARCHAR(190)  NOT NULL DEFAULT '',
    `owner`       VARCHAR(64)   NOT NULL,
    `value`       DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `loan_value`  DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `state`       VARCHAR(10)   NOT NULL DEFAULT 'pledged',
    `pledged_at`  TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `taken_at`    TIMESTAMP     NULL DEFAULT NULL,
    `taken_by`    VARCHAR(64)   NOT NULL DEFAULT '',
    `restored_at` TIMESTAMP     NULL DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_loan` (`loan_id`),
    KEY `idx_owner_state` (`owner`, `state`),
    KEY `idx_item` (`type_id`, `item_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Liens (3.0.0): a pledged thing that has left the borrower. `holder` is who
-- has it now ('' when it no longer exists), NULL while the borrower has it.
-- A pledge the new holder paid off is 'cleared'. A loan the bank has called
-- in because of it carries `called_at`.
ALTER TABLE `bank_loan_collateral` ADD COLUMN `holder`   VARCHAR(64) NULL DEFAULT NULL;
ALTER TABLE `bank_loan_collateral` ADD COLUMN `moved_at` TIMESTAMP   NULL DEFAULT NULL;
ALTER TABLE `bank_loan_collateral` ADD INDEX `idx_holder` (`holder`, `state`);
ALTER TABLE `bank_loans` ADD COLUMN `called_at` TIMESTAMP NULL DEFAULT NULL;

-- ----------------------------------------------------------------------------
--  8. The ledger (Config.Modules.treasury). Created regardless; empty when
--     off. One account, key 'treasury'. Lines are append-only: a correction
--     is another line, never an edit.
--
--     Versions before 3.0 also made bank_repossessions, treasury_officers,
--     treasury_activity, treasury_snapshots, treasury_state,
--     treasury_sittings and treasury_gazette. Nothing reads them any more
--     and nothing removes them: drop them yourself if you want them gone.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `treasury_accounts` (
    `key`        VARCHAR(40)   NOT NULL,
    `balance`    DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `updated_at` TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS `treasury_ledger` (
    `id`             BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    `at`             TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `kind`           VARCHAR(32)   NOT NULL,
    `account`        VARCHAR(40)   NOT NULL,
    `amount`         DECIMAL(14,2) NOT NULL,
    `source`         VARCHAR(64)   NOT NULL DEFAULT '',
    `charidentifier` VARCHAR(64)   NULL DEFAULT NULL,
    `note`           VARCHAR(190)  NOT NULL DEFAULT '',
    `meta`           TEXT          NULL,
    PRIMARY KEY (`id`),
    KEY `idx_at` (`at`),
    KEY `idx_kind_at` (`kind`, `at`),
    KEY `idx_account_at` (`account`, `at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  Standing with the bank: one credit score per character, and what it is
--  made of.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_credit` (
    `charidentifier` VARCHAR(64) NOT NULL,
    `score`          INT         NOT NULL DEFAULT 500,
    `on_time`        INT         NOT NULL DEFAULT 0,
    `missed`         INT         NOT NULL DEFAULT 0,
    `loans_paid`     INT         NOT NULL DEFAULT 0,
    `defaults`       INT         NOT NULL DEFAULT 0,
    `updated_at`     TIMESTAMP   NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`charidentifier`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  11. Job accounts (Config.JobAccounts): one balance per job. Their lines are
--      in bank_transactions under the holder 'job:<name>'.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_job_accounts` (
    `job`       VARCHAR(64)   NOT NULL,
    `balance`   DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `opened_at` TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `managed`       TINYINT(1)    NOT NULL DEFAULT 0,
    `label`         VARCHAR(80)   NOT NULL DEFAULT '',
    `view_rank`     INT           NOT NULL DEFAULT 0,
    `withdraw_rank` INT           NOT NULL DEFAULT 0,
    `daily_limit`   DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `no_limit_rank` INT           NOT NULL DEFAULT 99,
    PRIMARY KEY (`job`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- An account set up in the bank menu (managed = 1) keeps its name, ranks and limit here.
ALTER TABLE `bank_job_accounts` ADD COLUMN `managed` TINYINT(1) NOT NULL DEFAULT 0;
ALTER TABLE `bank_job_accounts` ADD COLUMN `label` VARCHAR(80) NOT NULL DEFAULT '';
ALTER TABLE `bank_job_accounts` ADD COLUMN `view_rank` INT NOT NULL DEFAULT 0;
ALTER TABLE `bank_job_accounts` ADD COLUMN `withdraw_rank` INT NOT NULL DEFAULT 0;
ALTER TABLE `bank_job_accounts` ADD COLUMN `daily_limit` DECIMAL(14,2) NOT NULL DEFAULT 0.00;
ALTER TABLE `bank_job_accounts` ADD COLUMN `no_limit_rank` INT NOT NULL DEFAULT 99;

-- ----------------------------------------------------------------------------
--  10. Shops the bank is asked to buy back (Config.ShopBuyback). One row per
--      request: waiting -> ready -> paid, or declined / lapsed / void. Times
--      are unix seconds.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_shop_offers` (
    `id`             INT           NOT NULL AUTO_INCREMENT,
    `charidentifier` VARCHAR(64)   NOT NULL,
    `shop_id`        INT           NOT NULL,
    `shop_name`      VARCHAR(100)  NOT NULL DEFAULT '',
    `branch`         VARCHAR(64)   NOT NULL DEFAULT '',
    `state`          VARCHAR(16)   NOT NULL DEFAULT 'waiting',
    `amount`         DOUBLE        NOT NULL DEFAULT 0,
    `paid`           DOUBLE        NOT NULL DEFAULT 0,
    `detail`         TEXT          NULL,
    `requested_at`   INT           NOT NULL DEFAULT 0,
    `ready_at`       INT           NOT NULL DEFAULT 0,
    `expires_at`     INT           NOT NULL DEFAULT 0,
    `closed_at`      INT           NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    KEY `idx_shop_state` (`shop_id`, `state`),
    KEY `idx_state_ready` (`state`, `ready_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  12. The government's daily rate for shops (Config.ShopBuyback.dailyRate).
--      One row a day: where that day fell between the lowest and the highest
--      rate, 0 to 1. Kept, so a restart does not draw again.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_daily_rates` (
    `day`  VARCHAR(10) NOT NULL,
    `draw` DOUBLE      NOT NULL DEFAULT 0,
    PRIMARY KEY (`day`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ----------------------------------------------------------------------------
--  13. Things sold outright (Config.CollateralSale). One row per sale:
--      paying -> paid, or void when it could not be finished. sold_at is unix
--      seconds. The table and the id say what was sold, for setting a mistake
--      right by hand.
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS `bank_thing_sales` (
    `id`             INT           NOT NULL AUTO_INCREMENT,
    `charidentifier` VARCHAR(64)   NOT NULL,
    `type_id`        INT           NOT NULL DEFAULT 0,
    `type_label`     VARCHAR(60)   NOT NULL DEFAULT '',
    `table_name`     VARCHAR(64)   NOT NULL DEFAULT '',
    `item_id`        VARCHAR(100)  NOT NULL DEFAULT '',
    `item_name`      VARCHAR(100)  NOT NULL DEFAULT '',
    `value`          DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `paid`           DECIMAL(14,2) NOT NULL DEFAULT 0.00,
    `branch`         VARCHAR(64)   NOT NULL DEFAULT '',
    `state`          VARCHAR(16)   NOT NULL DEFAULT 'paying',
    `sold_at`        INT           NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    KEY `idx_char_sold` (`charidentifier`, `sold_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
