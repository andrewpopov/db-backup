---
kind: architecture
summary: "The numbered rules an implementer must not break in db-backup: retention, fail-closed replication, restore safety, locking, secrets, each with its guard"
---
# Backup rules

A guard is a test file and the exact title of the test that fails when the rule breaks. Usage, defaults and the per-command delete and overwrite table are in the root `README.md`. Test files are under `src/__tests__/`.

1. **Retention never empties the directory.** The newest backup is never pruned, whatever the policy computed, and a policy that would prune every backup throws.
   Guard: `src/__tests__/retention.test.ts` "NEVER prunes the newest backup, even under a policy whose own selection excludes it"
   Guard: `src/__tests__/retention.test.ts` "a policy that would prune every backup THROWS rather than emptying the directory"

2. **The backup just created is never pruned**, even when the clock jumped backward and the new file looks older than the rest.
   Guard: `src/__tests__/backup-job.test.ts` "never prunes the backup it just created, even when the clock jumped backward (BWK-131)"

3. **Replicate, verify, then prune, then stamp.** Nothing is pruned and no success is stamped until every destination holds a verified copy. A size or checksum mismatch, or a failed secondary destination, leaves the previous backups and stamp in place.
   Guard: `src/__tests__/destinations-replication.test.ts` "a remote size mismatch prunes nothing and stamps nothing (fail-closed)"
   Guard: `src/__tests__/destinations-replication.test.ts` "when a later local destination fails, no retention ran anywhere and the previous stamp is unchanged (PKG-148)"
   Guard: `src/__tests__/backup-job.test.ts` "the .last-success stamp is written only after a fully successful run (BWK-131)"

4. **An unclear remote inventory deletes nothing.** A duplicated name, a file and a directory at one path, an unparseable listing or an invalid `keep` stops the prune; the job still succeeds.
   Guard: `src/__tests__/drime.test.ts` "drime: a duplicated name deletes nothing, keeps both copies, flags ambiguous-inventory, and the job still succeeds"
   Guard: `src/__tests__/destinations-replication.test.ts` "PKG-234: an invalid flat keep reaching the prune functions deletes nothing (rclone and S3)"

5. **No silent same-disk backup.** With no off-host destination and no `skipRemote`, a backup aborts and leaves no file.
   Guard: `src/__tests__/destinations-replication.test.ts` "refuses a silent local-only backup: no --remote and no --skip-remote aborts, and leaves no backup file"

6. **The synchronous job refuses S3; the async one never blocks the event loop.**
   Guard: `src/__tests__/destinations-replication.test.ts` "the SYNC runBackupJob THROWS when an S3 remote is configured, naming runBackupJobAsync and the CLI, and never attempts an upload"
   Guard: `src/__tests__/destinations-replication.test.ts` "no event-loop block: an in-flight S3 upload lets a concurrent timer/microtask run"

7. **A backup that cannot be verified is not kept.** Without `sqlite3` a snapshot is refused unless `allowUnsafeCopy`; a Postgres dump without `pg_restore` is deleted unless `allowUnverifiedPostgresBackup`.
   Guard: `src/__tests__/backup-job.test.ts` "createSqliteSnapshot refuses to copy when sqlite3 is absent (standards 5 + 6)"
   Guard: `src/__tests__/backup-job.test.ts` "refuses to keep a Postgres dump when pg_restore is absent and allowUnverifiedPostgresBackup is not set"

8. **Encryption never degrades to plaintext.** If `gpg` is missing the backup fails; an encrypted backup restores only with its passphrase file.
   Guard: `src/__tests__/encryption.test.ts` "encryption refuses rather than writing an unencrypted backup when gpg is missing"
   Guard: `src/__tests__/encryption.test.ts` "restoring an encrypted backup without a passphrase fails loudly"

9. **A SQLite restore proves no writer is active or refuses, and always keeps a rescue copy.** If the swap fails the live database is put back from the rescue snapshot. Without `sqlite3` it aborts unless `skipVerify`.
   Guard: `src/__tests__/restore.test.ts` "HEADLINE (data loss): restoring while the DB is in use aborts, and the live DB is untouched"
   Guard: `src/__tests__/restore.test.ts` "RESCUE SNAPSHOT: a failure after the unlink restores the live DB from the rescue copy, not left missing"
   Guard: `src/__tests__/restore.test.ts` "sqlite3 absent: restore aborts (fail closed) unless skipVerify is passed"

10. **The backup's checksum is verified before the live database is touched**, including for a `--file` outside the output dir.
    Guard: `src/__tests__/backup-job.test.ts` "restoreBackup throws a checksum-mismatch error when the manifested backup bytes were tampered with"
    Guard: `src/__tests__/backup-job.test.ts` "checks the checksum for an absolute --file path outside outputDir against a manifest colocated with the file"

11. **One run per output directory.** `.db-backup.lock` is taken by backup, prune and restore; a live lock fails the run and stays, a stale or corrupt one is stolen, and the lock is removed even when the job throws.
    Guard: `src/__tests__/backup-job.test.ts` "runBackupJob throws when a fresh (non-stale) lock is already held, and leaves it in place"
    Guard: `src/__tests__/backup-job.test.ts` "restoreBackup throws when a fresh (non-stale) lock is already held, and leaves it in place"
    Guard: `src/__tests__/backup-job.test.ts` "removes the lock file even when the wrapped job throws"

12. **Artifacts are private and never overwritten.** Backups, the manifest and the stamp are mode `0600`; a same-second backup gets the next sequence number; a secondary local destination refuses an existing name; `fetch` never overwrites a file.
    Guard: `src/__tests__/backup-job.test.ts` "writes backups, manifest and stamp with restrictive permissions (BWK-132)"
    Guard: `src/__tests__/backup-job.test.ts` "does not overwrite a same-second SQLite backup"
    Guard: `src/__tests__/destinations-replication.test.ts` "refuses to replicate onto a filename that already exists at a secondary local destination, and never touches its contents (PKG-148)"
    Guard: `src/__tests__/drime.test.ts` "canary: an existing file is never overwritten"

13. **A failed run leaves evidence.** A `.failed` marker records the error; with no completed backup, and for the newest failure, a marker is never pruned as stale.
    Guard: `src/__tests__/backup-job.test.ts` "a failed job leaves a .failed marker with a truncated error, and no .inprogress marker"
    Guard: `src/__tests__/backup-job.test.ts` "with no completed backups, a failed marker is never stale: the first failure survives prune (evidence preservation)"
    Guard: `src/__tests__/backup-job.test.ts` "the newest failed marker is always retained, even when older than every kept backup"

14. **A check that cannot run, or a future-dated stamp, is never "fresh".**
    Guard: `src/__tests__/freshness.test.ts` "a future-dated stamp is a clock problem, not a fresh backup (BWK-135)"
    Guard: `src/__tests__/freshness.test.ts` "throws when the listing itself fails (UNKNOWN is never fresh)"

15. **Alerts never throw and never print a webhook URL or notify-command output.**
    Guard: `src/__tests__/freshness.test.ts` "never throws when curl is missing or the POST fails"
    Guard: `src/__tests__/freshness.test.ts` "notifyAlert never logs the Discord webhook when the POST fails"
    Guard: `src/__tests__/freshness.test.ts` "notifyAlert logs NOTHING derived from a failed notify-command"

16. **`install-schedule` edits only its own marked block and refuses ambiguity.** It will not run as root, will not write if the crontab changed after planning, and a dry run writes nothing.
    Guard: `src/__tests__/install-schedule.test.ts` "refuses to run as root before touching the crontab"
    Guard: `src/__tests__/install-schedule.test.ts` "refuses to write when the crontab changed after it was planned against"
    Guard: `src/__tests__/install-schedule.test.ts` "dry run prints a diff and writes nothing"
    Guard: `src/__tests__/install-schedule.test.ts` "refuses a --replace-line that matches inside another app's marked block"

17. **`prune --dry-run` deletes nothing.**
    Guard: `src/__tests__/destinations-replication.test.ts` "--dry-run (prune) prints the plan with a reason per survivor and deletes NOTHING"

18. **Every runtime export and type is listed in the README `## API` section**, with its deletes and overwrites. The `.d.ts` must match the code's signatures. No guard; currently violated (prune signatures), BRAIN-5110.
    No guard

## How we got here

- 2026-12-20: rules written down from the code and its tests; two `.d.ts` gaps (`pruneRemoteBackups`, `pruneS3Backups` parameters) noted in the README (BRAIN-5105).
