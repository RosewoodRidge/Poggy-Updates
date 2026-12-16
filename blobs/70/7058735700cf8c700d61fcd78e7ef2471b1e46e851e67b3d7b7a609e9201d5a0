-- poggy: only-if-table police_duty_logs
-- ============================================================================
--  poggy_police · migration 002
--  ---------------------------------------------------------------------------
--  Runs once, tracked in poggy_migrations, and only on a server that ran
--  vorp_police (its police_duty_logs table exists; elsewhere it counts as done
--  without running). Copies vorp_police's shift history into our duty book so
--  timesheets and /dutytime keep the hours officers already served. The old
--  table is only read, never changed. Each copied shift carries the note
--  "vorp_police #<id>", so a second run copies nothing twice. A shift that
--  vorp_police never closed comes over with no time on it.
-- ============================================================================
INSERT INTO `poggy_police_duty_log` (`char_id`, `char_name`, `dept_id`, `job`, `grade`, `callsign`, `on_at`, `off_at`, `last_at`, `seconds`, `idle_seconds`, `paid`, `ended_by`, `corrected`, `note`)
SELECT CAST(l.character_id AS CHAR), l.officer_name,
       (SELECT d.id FROM `poggy_police_departments` d WHERE LOWER(d.job) = LOWER(l.department) ORDER BY d.archived ASC LIMIT 1),
       l.department, 0, '',
       UNIX_TIMESTAMP(l.start_time),
       COALESCE(UNIX_TIMESTAMP(l.end_time), UNIX_TIMESTAMP(l.start_time)),
       COALESCE(UNIX_TIMESTAMP(l.end_time), UNIX_TIMESTAMP(l.start_time)),
       CASE WHEN l.end_time IS NULL THEN 0 ELSE GREATEST(0, COALESCE(l.duration_seconds, 0)) END,
       0, 0, 'vorp_police', 0, CONCAT('vorp_police #', l.id)
FROM `police_duty_logs` l
WHERE l.start_time IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM `poggy_police_duty_log` x WHERE x.note = CONCAT('vorp_police #', l.id));
