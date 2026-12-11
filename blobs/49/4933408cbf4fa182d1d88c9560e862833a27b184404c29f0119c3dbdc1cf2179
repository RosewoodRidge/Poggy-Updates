-- poggy: only-if-table bank_users
-- ============================================================================
--  poggy_banking 2.0.0 · migration from poggy_banking 1.x (vorp_banking shape)
--  ---------------------------------------------------------------------------
--  Runs once, and only on a database that has the old bank_users table.
--  Balances, safe box sizes and loans are carried across; the old table is
--  renamed, never dropped, so nothing is lost if anything needs checking.
-- ============================================================================

-- 1. Balances: one bank_users row per character per branch becomes one
--    bank_accounts row. Duplicates (the old script could create them) are
--    summed. bank_accounts is empty when this runs (it was created moments
--    ago by install.sql), so nothing is overwritten.
INSERT IGNORE INTO `bank_accounts` (`charidentifier`, `branch`, `balance`)
SELECT `charidentifier`, `name`, SUM(`money`)
FROM `bank_users`
GROUP BY `charidentifier`, `name`;

-- 2. Safe boxes: the old invspace per branch. The container ids stay
--    vorp_banking_<Branch>_<charId>, so the items inside open unchanged.
INSERT IGNORE INTO `bank_safeboxes` (`charidentifier`, `branch`, `slots`)
SELECT `charidentifier`, `name`, GREATEST(`invspace`, 1)
FROM `bank_users`
WHERE `invspace` > 0;

-- 3. Loans: the old rows are already in bank_loans; fill the new columns
--    from the old ones where they are empty.
UPDATE `bank_loans`
SET `branch`             = COALESCE(`bank_city`, ''),
    `total_due`          = CASE WHEN `total_due` = 0 THEN `amount` ELSE `total_due` END,
    `payments_total`     = CASE WHEN `payments_total` = 0 THEN GREATEST(`payments_remaining`, 1) ELSE `payments_total` END,
    `next_payment_at`    = COALESCE(`next_payment_at`, `next_payment_date`),
    `state`              = CASE
                              WHEN `defaulted` = 1 THEN 'defaulted'
                              WHEN `payments_remaining` <= 0 OR `remaining` <= 0 THEN 'paid'
                              ELSE 'active'
                           END
WHERE `state` = 'active' AND `branch` = '';

-- 4. The old table is kept under another name.
RENAME TABLE `bank_users` TO `bank_users_migrated`;
