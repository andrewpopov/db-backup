# @andrewpopov/db-backup

Backs up SQLite and PostgreSQL databases from a CLI or a Node API: timestamped
compressed dumps, retention policies, optional GPG encryption at rest, verified
off-host replication via rclone **or native S3/R2** (no rclone binary
required), and a freshness check that catches a cron job which has silently
stopped producing backups. Built for self-hosted apps where the backup job has
to be trustworthy without a human watching it.

## Install

```bash
npm install github:andrewpopov/db-backup#v0.21.0
```

## Retention

Four retention strategies. **Age-tier** is the default; **keep-last** and
**keep-days** are flat alternatives; **GFS** (grandfather-father-son) is a
fully configurable declarative policy applied identically to every
destination. The modes are mutually exclusive — pick one; combining flags
from two modes is an error, not a silent pick.

### GFS (grandfather-father-son) — the recommended way to configure retention

```bash
db-backup backup --retain-daily 7 --retain-weekly 4 --retain-monthly 12 --retain-yearly 2
```

means: keep the **7 most-recent** backups as daily slots, then **one backup
per week** for 4 weeks, **one backup per month** for 12 months, and **one
backup per year** for 2 years. A backup is kept if it is the newest backup in
*any* bucket it qualifies for; everything else is pruned. A backup that is
simultaneously the newest of its week *and* its month is kept once, not
double-counted.

Programmatically, the same policy object works everywhere `policy` is
accepted:

```js
const policy = { mode: 'gfs', daily: 7, weekly: 4, monthly: 12, yearly: 2 };
await runBackupJobAsync({ destinations: [...], policy });
```

**Worked example.** Given nightly backups going back 14 months, this policy
keeps: the 7 most-recent nights; the single newest backup from each of the 4
weeks before that; the single newest backup from each of the 12 (30-day)
months before that; nothing yet from the yearly tier (the oldest backup is
younger than a year). Total kept count is bounded by
`daily + weekly + monthly + yearly` (23 here) but is usually lower, since a
backup already kept by a narrower tier (daily) also satisfies any broader
tier (weekly/monthly/yearly) whose window it falls in — it is never kept
twice.

**Not a parallel retention system.** GFS reuses the exact same "slots +
anchors" engine the age-tier default already used: `daily` is mechanically
identical to `dailySlots` (the N most-recent backups, no age math), and
`weekly`/`monthly`/`yearly` are generated as `RetentionAnchor`s — one per
bucket, each targeting the newest backup within it. For anything the
generated buckets can't express, supply your own `anchors` — either
programmatically or via a JSON file:

```bash
db-backup backup --retention-policy ./retention.json
```

```json
{
  "mode": "gfs",
  "daily": 7,
  "anchors": [
    { "key": "black_friday", "label": "Black Friday snapshot", "minAgeDays": 300, "maxAgeDays": 400, "targetAgeDays": 330 }
  ]
}
```

`--retention-policy` accepts ANY policy shape (GFS, age-tier, or a flat
mode) — it is the full escape hatch, and cannot be combined with any other
retention flag.

**Sanity-check a policy before trusting it** with `--dry-run`:

```bash
db-backup prune --retain-daily 7 --retain-weekly 4 --dry-run
# [db-backup] DRY RUN — nothing will be deleted.
#   KEEP   | sqlite-backup-20260713-030000Z.db.gz | Daily slot 1 | 2.1 MB
#   KEEP   | sqlite-backup-20260706-030000Z.db.gz | Weekly slot 2 | 2.0 MB
#   DELETE | sqlite-backup-20260705-030000Z.db.gz | Rotate out | 2.0 MB
# [db-backup] Would keep 2 backup(s), would remove 1 backup(s).
```

Nothing is deleted in `--dry-run` mode, and every survivor's line names the
exact reason it was kept.

### Age-tier (legacy default)

Tunable via `--max-backups` / `--daily-slots` or the `DB_BACKUP_MAX_BACKUPS` /
`DB_BACKUP_DAILY_SLOTS` env vars:

- Keep up to **6** backups total (`--max-backups`)
- Keep **3 recent daily** backups (`--daily-slots`)
- Always keep **1 backup from last week**
- Always keep **1 backup from last month**
- Always keep **1 backup from two months ago**

The age-tier anchors (week/month/two-months) are policy-owned; only the total
cap and daily-slot count are exposed on the CLI. **Unchanged** — this remains
the default when no other retention flag is given, exactly as before GFS
existed.

### Flat retention

| Mode | Flag | Env var | Behavior |
|---|---|---|---|
| keep-last | `--keep-last <n>` | `DB_BACKUP_KEEP_LAST` | Keep the **N most-recent** backups; rotate out the rest. `n >= 1`. |
| keep-days | `--keep-days <n>` | `DB_BACKUP_KEEP_DAYS` | Keep every backup **strictly younger than N days**. `n >= 1`. |

```bash
db-backup backup --prod --keep-last 8      # e.g. 8 weekly backups
db-backup prune  --keep-days 30            # e.g. a 30-day window
```

Notes (apply to every mode, including GFS):

- **`keep-days` always retains the single most-recent backup**, even when it is
  older than the window. A long gap between runs can never delete every backup.
- `keep-last` requires `n >= 1`, so a flat count can never mean "delete
  everything".
- A backup dated in the future (clock skew) is clamped to *now* for both
  ordering and age, so it is treated as brand new rather than as negative-age.
- **Precedence:** an explicit CLI argument always beats an env var. Combining
  options from two different retention modes (e.g. `--retain-daily` with
  `--keep-last`, or `--max-backups` with `--keep-days`) is an error, not a
  silent pick. An env var selects a flat mode only when no retention option
  was passed explicitly, so a stale `DB_BACKUP_KEEP_LAST` cannot silently
  override an explicit `--max-backups`.
- **The newest backup is NEVER pruned**, whatever the policy computes — a
  hard safety guard inside `planRetention` itself, so it applies to every
  caller (backup, prune, list) and every destination (local, rclone, S3)
  uniformly. A policy whose own selection would keep *nothing* (while
  backups exist) THROWS rather than silently emptying the backup directory.

## Destinations: WHERE backups go

`destinations` (and its CLI form, repeatable `--dest`) is an explicit list of
where a backup is replicated to — orthogonal to `policy` (**which**/how many
survive). This is the new, recommended way to configure location; the legacy
`--output-dir`/`--remote`/`--s3-bucket`/`--skip-remote` flags keep working
exactly as before (see below) and cannot be mixed with `--dest`.

```bash
db-backup backup \
  --dest local:/srv/app/backups \
  --dest s3:andrewpopov-db-backups/daily/app \
  --retain-daily 7 --retain-weekly 4 --retain-monthly 12 --retain-yearly 2
```

```js
await runBackupJobAsync({
  destinations: [
    { type: 'local', path: '/srv/app/backups' },
    { type: 's3', bucket: 'andrewpopov-db-backups', prefix: 'daily/app' },
    // { type: 'rclone', target: 'r2:backups/app' },
  ],
  policy: { mode: 'gfs', daily: 7, weekly: 4, monthly: 12, yearly: 2 },
});
```

- **`local` is not a privileged default.** A caller may configure `s3`-only
  (or `rclone`-only) — the backup is staged on disk, uploaded, verified, and
  then the local staging copy is removed, exactly like today's `skipRemote`
  never leaving a phantom local file, but without requiring a local
  destination to exist at all.
- **Every `local` destination is a real replication target, not just the
  first.** The first `local` destination is where the artifact is created
  (staging). Any `local` destination configured after that is copied to and
  verified by sha256 before anything is pruned or stamped — a copy that
  can't be written, or that doesn't checksum-match, fails the whole run
  exactly like a failed remote upload does. Retention and the manifest are
  then applied independently at every local destination, so two configured
  local paths really do both end up with the backup, not just the first one.
- **Zero destinations aborts** — "you must choose where backups go" — the
  same fail-closed spirit as the local-only guard below, generalized to any
  number of destinations.
- **One retention plan drives every destination.** Once a GFS policy
  (`--retain-*`/`--retention-policy`/a `policy` with `mode: 'gfs'`) is
  configured, `planRetention` runs against each destination's own listing and
  produces the exact same keep/remove decision everywhere — local and S3 (or
  rclone) can no longer drift apart. Without a GFS policy, each remote
  destination keeps its own flat count (`--remote-keep`, default 30).
  A remote destination with an explicit `keep` (`destinations[].keep` or
  `--remote-keep`) overrides the shared plan: it retains exactly `keep` objects
  in total, counting the one just uploaded, while local keeps the full GFS
  history.

  ```json
  {
    "retention": { "daily": 7, "weekly": 4, "monthly": 6 },
    "destinations": [
      { "type": "local", "path": "/var/backups/app" },
      { "type": "s3", "bucket": "my-bucket", "prefix": "app", "keep": 1 }
    ]
  }
  ```

  On a versioned bucket, a deleted or replaced object stays as a noncurrent
  version; add a lifecycle `NoncurrentVersionExpiration` rule to remove them.
- **Legacy flags map onto the same `destinations` shape internally** — there
  is one retention/distribution engine underneath both models, not two.
  `--remote <target>` and `--s3-bucket <name>` continue to work exactly as
  documented in [Off-host replication](#off-host-replication) below; mixing
  them with `--dest` is an error.

## `db-backup.config.json`

An app with a fixed backup setup can declare it once instead of re-typing the
same ~10 flags in a deploy script:

```json
{
  "databaseUrl": "file:/srv/cairn/packages/api/prisma/cairn.db",
  "destinations": [
    { "type": "local", "path": "/srv/cairn-backups" },
    { "type": "s3", "bucket": "andrewpopov-db-backups", "prefix": "daily/cairn" }
  ],
  "retention": { "daily": 7, "weekly": 4, "monthly": 12, "yearly": 2 },
  "encryptPassphraseFile": "/var/lib/cairn/secrets/backup.pass",
  "minBytes": 1048576,
  "commandTimeoutSeconds": 900,
  "stampFile": "/srv/cairn-backups/.last-success",
  "stopWritersCmd": "pm2 stop cairn-app",
  "startWritersCmd": "pm2 start cairn-app"
}
```

```bash
db-backup backup --config db-backup.config.json
# or, with a file named exactly db-backup.config.json in the cwd:
db-backup backup
```

Resolution order: explicit `--config <path>` > `db-backup.config.json` in the
current directory > none. **CLI flags always override a config value; a
config value always overrides the built-in default.**

- **Never put credentials in this file.** A config that sets
  `accessKeyId`/`secretAccessKey`/`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`
  (at the top level or on a destination) is REJECTED outright — S3
  credentials remain environment-only.
- **An unreadable `encryptPassphraseFile` aborts before any backup work**,
  whether it came from the config or `--encrypt-passphrase-file` — this used
  to only surface after a wasted snapshot, at gpg-invocation time.
- **Zero destinations aborts**, same as the `destinations` option above.
- Mixing a config's `destinations`/`retention` with the legacy location/
  retention flags is an error, same rule as mixing `--dest`/`--retain-*` with
  the legacy flags.

## Encryption at rest

```bash
db-backup backup --prod --encrypt-passphrase-file /var/lib/app/secrets/backup.pass
```

Runs `gpg --symmetric --cipher-algo AES256` and writes `<name>.db.gz.gpg`, removing
the plaintext. The passphrase is read from a **file**, never passed as an argument
(arguments are visible in the process table). If `gpg` is unavailable the backup
**fails** rather than silently writing plaintext. `restore` decrypts transparently
and refuses without the passphrase.

## Filename prefix

```bash
db-backup backup --prod --name-prefix myapp     # myapp-<ts>.db.gz.gpg
```

Defaults to `sqlite-backup` / `postgres-backup`. Set it to adopt an existing
backup history written under another name. The engine is read from the extension
(`.db` / `.dump`), not the prefix.

`list`, `prune` and `restore` are **scoped to the prefix**, so one app's job can
never prune another app's backups in a shared directory or remote bucket. With no
prefix set, only the canonical names are recognised — the default is not widened.

## Off-host replication

A backup on the same disk as the database is not a backup — one disk failure
loses both. **`backup` refuses to run unless this is a deliberate choice:** it
aborts if none of `--remote` (rclone), `--s3-bucket` (native S3/R2, see
below), or `--skip-remote` (an explicit opt-out) is given. There is no silent
local-only default.

```bash
db-backup backup --prod \
  --encrypt-passphrase-file /var/lib/app/secrets/backup.pass \
  --remote offsite:backups/app --remote-keep 30 \
  --stamp-file /var/lib/app/backups/.last-success
```

Uploads with `rclone copyto`, then **re-reads the object** and compares its byte
count to the local artifact. **Nothing is pruned and no success is stamped until
that verification passes** — a failed or unverified upload leaves the previous
backups and the previous stamp untouched. An unparseable `rclone` response is a
failure, not a pass. If `rclone` is missing, the run refuses rather than silently
skipping the off-site copy.

Remote retention never deletes the object it just uploaded (a host whose clock
rolled backward would otherwise delete the only verified copy). `--remote-keep n`
leaves exactly `n` objects, that one included, and overrides any GFS plan for
this remote.

If you genuinely want a local-only run — a pre-migration deploy hook, local
dev, a first bootstrap run before offsite is wired up — pass `--skip-remote`
(`skipRemote: true`) to say so explicitly:

```bash
db-backup backup --skip-remote   # local-only, on purpose
```

`BackupJobResult.localOnly` is `true` for such a run, and both the CLI and a
`console.warn` surface a visible warning so it's never mistaken for a
replicated backup. Omitting **both** `--remote` and `--skip-remote` is the one
thing that's no longer allowed — that combination now throws:

```
Refusing to create a local-only backup: no --remote/--s3-bucket is configured
and --skip-remote was not passed. A backup on the same disk as the database
is not a backup — a single disk failure destroys both. Configure --remote
<dest> (offsite replication via rclone) or --s3-bucket <bucket> (native AWS
S3 / Cloudflare R2), or pass --skip-remote (skipRemote: true) to explicitly
accept the same-disk risk.
```

### Cloudflare R2 (and other S3-compatible targets)

The `--remote` target is just an [rclone](https://rclone.org) remote, so any
backend rclone supports works — Cloudflare R2, AWS S3, Backblaze B2, or a second
local disk. To replicate to R2, define an rclone remote once:

```bash
rclone config create r2 s3 \
  provider=Cloudflare \
  access_key_id=<R2_ACCESS_KEY_ID> \
  secret_access_key=<R2_SECRET_ACCESS_KEY> \
  endpoint=https://<ACCOUNT_ID>.r2.cloudflarestorage.com \
  region=auto acl=private no_check_bucket=true
```

The access key ID and secret come from the R2 dashboard (**Manage R2 API Tokens**
→ an *S3 credential* pair — not a general Cloudflare API token, which cannot sign
S3 requests). Then point `--remote` at a bucket and prefix:

```bash
db-backup backup --prod \
  --remote r2:my-bucket/my-app --remote-keep 30 \
  --rclone-config ~/.config/rclone/rclone.conf
```

The upload, byte-verification, and remote retention described above apply
unchanged — the remote is opaque to `db-backup`.

### Drime (encrypted primary offsite)

```bash
db-backup backup --prod --dest drime:app-name --stamp-file /var/lib/app/backups/.last-success
```

A `drime` destination (`{ type: 'drime', path: 'app-name' }`) stores every
backup encrypted with rclone crypt (standard file names, encrypted directory
names, encrypted data). db-backup builds the whole rclone context itself, so
nothing comes from ambient rclone config:

- Credentials come only from `envFile` (default `/etc/db-backup/drime.env`,
  override with `envFile` or `--drime-env-file`), read as plain `KEY=VALUE`
  lines with no shell. It must hold the base remote (`RCLONE_CONFIG_DRIME_TYPE=drime`
  and `RCLONE_CONFIG_DRIME_ACCESS_TOKEN`, nothing else) and the crypt remote
  (`RCLONE_CONFIG_DRIMECRYPT_REMOTE=drime:<root>`, `_PASSWORD`, `_PASSWORD2`,
  optionally `_TYPE=crypt`, `_FILENAME_ENCRYPTION=standard`,
  `_DIRECTORY_NAME_ENCRYPTION=true`, `_NO_DATA_ENCRYPTION=false`). `<root>` is
  one non-empty path component. Any other option in either section (for example
  `root_folder_id`) is refused, as is an unreadable env file, before any backup
  work. `baseRemote` and `cryptRemote` rename the two remotes (`drime`, `drimecrypt`).
- Each rclone child runs with an allowlisted environment (`PATH`, `HOME`,
  `TMPDIR`, `LANG`, `LC_*`); every inherited `RCLONE_*` variable is dropped and
  `RCLONE_CONFIG` points at an empty private file. The encryption settings are
  code constants, so a human running plain rclone with the same env file reads
  and writes the identical layout.
- A failed rclone call surfaces as `rclone <op> failed (exit N)` only. Child
  output is never attached to an error, because it can echo credentials.
- **Upload retry.** A failed `copyto` is retried up to 3 attempts, waiting 30 s
  then 2 min, and only while the time already spent plus the next wait stays
  within half of `commandTimeoutSeconds`. An upload that succeeds on a retry is
  verified, pruned and stamped exactly like a first-try success. After the last
  attempt the log says `upload to drime:<set> failed after 3 attempts (<class>)`
  and the error reads `rclone copyto failed (exit N) after 3 attempt(s) (<class>)`.
  The class is chosen inside db-backup from the exit status and stderr, which
  are never printed:

  | Class | Matched | Retried |
  |---|---|---|
  | `crypt` | crypt init or name decryption error | no |
  | `auth` | `didn't find section`, 401, 403, unauthorized, forbidden, access token | no |
  | `quota` | quota, storage limit, 507, 413, no space | no |
  | `timeout` | the child hit `commandTimeoutSeconds` | yes, if budget remains |
  | `network` | rclone exit 5, connection reset or refused, DNS, TLS, EOF, 429, 500 to 504 | yes |
  | `unknown` | anything else | yes |

  A missing path (exit 3 or 4), an over-limit buffer and rclone exits 2, 7 and 8
  are never retried, whatever their class. A backup over `maxBytes` is refused
  before any upload.
- **Size cap.** `maxBytes` (default 5000000000, decimal bytes, positive safe
  integer) applies to the final local artifact, after optional gpg. Crypt adds
  `32 + 16 * ceil(bytes / 65536)` bytes, about 0.0244%, so a 5,000,000,000 byte
  backup is stored as 5,001,220,736 bytes. An over-cap backup is not uploaded to
  Drime, the other destinations still run, and then the run **fails**: nothing
  is pruned, no success is stamped, the staged artifact stays, and the error
  names the set and size. The result carries `{ status: 'skipped-over-cap', size, maxBytes }`.
- **Retention.** `keep` defaults to 10 and wins over a GFS plan, so exactly 10
  objects remain, the new one included. A prune failure logs a distinct
  `ALERT drime prune failed` line and sets `pruneFailed: { overKeep, reason }`
  on the destination result, but does not fail the run (the backup itself is
  verified in place). With `--notify-*` it also raises the retention-failed
  alert (see "Backup alerts").
- **Duplicate names.** Drime allows two objects with one name, and a delete by
  name removes whichever copy rclone resolves first, which may be the one meant
  to survive. Before any delete, the `lsjson` listing (exact paths, files and
  directories alike; only `IsDir: false` entries count as backups) is checked: the same path twice,
  or a file and a directory at one path, refuses the whole prune
  (`reason: 'ambiguous-inventory'`), keeps all history and raises the alert.
  Generic `rclone` destinations apply the same refusal. Resolve it by hand
  (`db-backup drime-audit` names the paths), then the next run prunes again.
- **Every destination is attempted.** An outage at one destination (say S3) no
  longer blocks the others: each upload is tried, then the job fails if any
  failed. Retention, finalization and the success stamp are skipped, and the
  thrown error carries every `destinationResults` entry (a failed upload has
  `uploaded: null, uploadFailed: true`).

A generic `rclone` destination refuses to write to Drime: its remote type is
resolved with `rclone listremotes --long --json` using the same config and
environment as the upload, and type `drime`, any wrapper type (alias, union,
combine, chunker, hasher, compress, crypt, cache), an inline connection-string
target, or an unresolvable remote is refused. Use a `drime` destination.

```bash
db-backup drime-audit [--env-file <path>] [--base-remote drime] [--crypt-remote drimecrypt] \
  [--concurrency 8] [--max-changed 50] [--path <set> ...]
```

`drime-audit` checks that the raw top level holds only the crypt root, that
every raw file and directory name decrypts through the crypt remote (strict
names), and that every raw file starts with the rclone crypt header
(`RCLONE\0\0`). It proves rclone-crypt format, not that a backup restores.
Drime allows duplicate names, so a duplicated path (or crypt root) is a finding:
an ambiguous inventory is never reported clean. Exit 0 clean, 1 a demonstrated
violation (each finding names the raw path), 2 the audit could not complete
(transport, timeout, malformed output, or a listing larger than 256 MiB, which
is refused rather than parsed truncated). `--json` prints the report.

- **Header reads run in a pool.** rclone's `cat --count` limits the bytes of the
  whole call, not of each object, so one object per call is the only way to read
  exact heads. `--concurrency <n>` (default 8, 1 to 64) runs that many `rclone cat`
  children at once, all through the same hermetic context. Every listed object is
  checked exactly once or the audit fails closed (exit 2); a read failure names
  the raw path (an encrypted name, safe to print) and nothing else from the child.
- **Transient failures are retried.** Every rclone read the audit runs (header
  reads, the top-level, raw and crypt listings, the re-list stat and the name
  decode) that fails is retried up to 3 attempts in total, after 1 s then 3 s; a
  read that returns bytes is never retried, so a wrong header is a finding at
  once. Not retried: not-found (exit 3 or 4, which keeps its re-stat meaning), a
  listing over the size limit, a name that does not decrypt and a malformed
  credential. Only the last failure exits 2, and it says how many attempts ran.
- **`--path <set>` scopes the audit.** Repeat it to audit only those decrypted
  top-level sets inside the crypt root (for example `--path cairn --path
  savoro`), so a small, quiet set gets a verdict that does not depend on a busy
  subtree another tool is uploading into. Each set is mapped to its encrypted
  directory through the crypt remote's top-level listing; the raw listing, the
  crypt listing, the header reads and the closing passes read only those
  directories. The raw top-level namespace check still runs in full. A set that
  does not exist exits 2 naming it, and a set name must be one path component
  (no `/`, `..`, `:` or empty), refused before rclone runs. The summary line
  reads `drime-audit: clean (scope: cairn), N object(s) checked, ...` and
  `--json` carries `scope` (`null` without `--path`). Without `--path` the whole
  crypt root is audited, as before.
- **A store that changes under the audit.** If a header read finds the object
  gone (rclone exit 3 or 4), that path is re-listed. Still gone: it is recorded
  as `changedDuringAudit` (printed as `changed-during-audit: <path>`, counted in
  the summary line, not a finding, and not counted as checked). Replaced: the new
  object is read once. More than `--max-changed <n>` (default 50) such objects
  exits 2 with `store changed too much during audit`.
- **Closing consistency pass.** After the header reads, the raw store is listed
  again and compared with the first listing by path, size, modification time and
  ID. New or changed objects (a plaintext file written at a new path, or one
  replaced after its header was read) get the name decode and the header read;
  objects removed since the first listing count in `changedDuringAudit`. The
  listing is repeated until a pass finds nothing new, at most 3 times, and the
  changes count against `--max-changed`; a store still changing after that exits 2.
  Each pass also re-lists the raw top level and repeats the namespace check, so a
  plaintext file dropped beside the crypt root mid-audit is a finding. Only a
  stable final listing whose every object was checked reports clean, so a clean
  run takes exactly one extra raw and one extra top-level listing. The summary line reads
  `drime-audit: clean, N object(s) checked, M changed during audit`.

#### Restore drills

Drime is the primary store, so a restore drill restores the Drime copy. Only
db-backup holds the crypt context, so it provides the download:

```bash
FILE=$(db-backup fetch --from drime:app-name --latest --output "$(mktemp -d)")
db-backup restore --file "$FILE" ...   # or open it with sqlite3 / pg_restore
```

- `fetch --from drime:<set> (--latest | --file <name>) --output <dir>` is
  read-only against Drime (`--drime-env-file`, `--base-remote`,
  `--crypt-remote` as for `drime-audit`). It prints the absolute path of the
  downloaded file alone on stdout, so a script can capture it; `--json` prints
  `{"file", "size", "set"}` instead. Errors go to stderr and the exit code is
  non-zero.
- `--latest` picks the newest object by the timestamp in its file name (the
  parser retention uses, then the `-N` sequence), never the listing order;
  `--name-prefix <name>` selects a custom prefix. Two files sharing the newest
  timestamp refuse the pick.
- The set listing must be unambiguous: a name listed twice, or as both a file and
  a directory, refuses the fetch (Drime allows duplicate names, so a download by
  name could return the wrong copy).
- The downloaded size must equal the size in the listing; otherwise the partial
  file is deleted and the fetch fails.
- It never writes outside `--output` (created `0700`, the file lands directly in
  it) and refuses to overwrite an existing file or symlink there, so use a fresh
  directory per drill. `set` is validated like a destination path and the file
  name must be plain (no `/`, `:` or `..`), both before any rclone call.
- Listing and download retry transient failures like the audit reads (3
  attempts, 1 s then 3 s; not-found is not retried). Errors are fixed strings and
  never carry rclone's output.
- In code: `fetchFromDrime({ set, latest | file, outputDir, envFile })` resolves
  `{ file, size, set, path }`.

### Native S3 remote (no rclone) — AWS S3 or Cloudflare R2

If you'd rather not install and configure `rclone` at all, `--s3-bucket`
uploads directly to S3 or R2 using AWS Signature V4, implemented with
`node:crypto` and the global `fetch` — **zero new runtime dependencies**, and
this is a **second, independent remote type**: `--remote` (rclone) and
`--s3-bucket` are mutually exclusive (configuring both is an error), but
`--remote` continues to work exactly as before if you're already using it.

**Credentials are read from the environment only — never a CLI flag**, which
would leak into `ps` output and shell history:

```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
# or, if you prefer S3_*-named vars: S3_ACCESS_KEY_ID / S3_SECRET_ACCESS_KEY
```

**AWS S3** (no `--s3-endpoint`; region defaults to `us-east-1`):

```bash
db-backup backup --prod \
  --s3-bucket my-bucket --s3-prefix my-app --s3-region us-east-1 \
  --remote-keep 30 \
  --stamp-file /var/lib/app/backups/.last-success
```

**Cloudflare R2** (set `--s3-endpoint` to your account's R2 endpoint; region
defaults to `auto`, R2's own convention, when an endpoint is set). Credentials
here are R2's S3 API token pair (**Manage R2 API Tokens** → an *S3
credential*, not a general Cloudflare API token):

```bash
db-backup backup --prod \
  --s3-bucket my-bucket --s3-prefix my-app \
  --s3-endpoint https://<ACCOUNT_ID>.r2.cloudflarestorage.com \
  --remote-keep 30 \
  --stamp-file /var/lib/app/backups/.last-success
```

Same fail-closed contract as the rclone remote: the backup is `PUT`, then
**re-read with a `HEAD`** and its size (and, for the single-part upload this
package always does, its ETag against the file's MD5) compared to the local
artifact. **Nothing is pruned and no success is stamped until that
verification passes.** Missing credentials, a non-2xx response, or a
verification mismatch all throw — the error never contains the access key or
secret key.

**Design notes:**
- **Signing:** the payload hash is a real SHA-256 of the file body (not
  `UNSIGNED-PAYLOAD`) — the file is already being read into memory for the
  upload, so a real hash costs nothing extra and lets S3 itself catch
  transport corruption.
- **Upload is a buffered single-part PUT** — the whole file is read into
  memory and sent in one request. Fine for SQLite/`pg_dump`-sized backups;
  **S3 caps a single-part PUT at 5 GiB**, and a backup above that size fails
  with a clear error *before* any upload is attempted, rather than being
  silently truncated. Multipart upload is not implemented.
- **Transport:** the S3 remote uses the real, `await`ed `fetch` — no worker
  thread, no event-loop block. That is why S3 has its own async job function,
  `runBackupJobAsync` (see [Programmatic API](#programmatic-api) below);
  `runBackupJob` (the synchronous API) throws if `s3` is configured rather
  than either blocking the caller's event loop or silently doing nothing.
  Every request is bounded by `--s3-timeout <seconds>` (env
  `DB_BACKUP_S3_TIMEOUT_MS`, default 300s).
- **Remote retention:** `--remote-keep <n>` (default 30) keeps exactly `n`
  objects in the bucket/prefix, counting the object just uploaded and verified
  (which is never deleted); of the others, the newest by filename timestamp
  stay and the rest are removed. It is honored alongside GFS: when set, it overrides the shared plan
  for this remote; without it, S3 follows that plan, see
  [Destinations: WHERE backups go](#destinations-where-backups-go).
- **Pruning needs delete permission on the prefix.** The credential must allow
  `s3:DeleteObject` on `<bucket>/<prefix>/*`, not just `PutObject`/`GetObject`.
  Without it, backups still upload, and each rotated-out object logs
  `Failed to prune remote backup <file> (leaving it in place): DELETE returned 403`.
  The backup itself still succeeds, so the only symptom is the bucket growing
  past your retention. Grant delete per prefix rather than bucket-wide, and
  never grant `s3:DeleteObjectVersion` to a backup writer.
- **On a versioned bucket, a prune only hides the object.** `DeleteObject`
  adds a delete marker, and the data stays as a noncurrent version. That's a
  useful recovery window, but nothing reclaims the space unless the bucket has
  a lifecycle rule with `NoncurrentVersionExpiration` (plus
  `ExpiredObjectDeleteMarker`) on the prefix. Without that rule, retention
  controls what you can *see*, not what you *pay for*.

## Backup liveness

A cron backup that silently stops producing files is invisible. `--stamp-file` is
written **only** after a fully successful run:

```bash
db-backup backup --prod --stamp-file /var/lib/app/backups/.last-success
db-backup freshness --stamp-file /var/lib/app/backups/.last-success --max-age-hours 36
```

`freshness` exits non-zero when the last success is too old **or when no backup was
ever recorded**. Pair it with `--min-bytes` so a truncated database — which passes
`PRAGMA integrity_check` — fails loudly instead of rotating out a good backup.

### Backup lifecycle states and markers

Every `BackupEntry` (from `listBackupsWithPlan` and `listBackupMarkers`) carries a `state`:

| state | meaning |
|---|---|
| `completed` | Backed by a real, verified artifact on disk — every entry that existed before this field was added. |
| `running` | A job started and is not known to have finished — it may be in flight, or the process may have died without ever reaching its failure handler. Represented by a `<prefix>-<startedAt>-<jobId>.inprogress` marker written the instant the job starts and removed the instant it finishes successfully. |
| `failed` | A backup job threw. Represented by a `.failed` marker (the `.inprogress` marker renamed in place), holding a small JSON body `{ startedAt, failedAt, error }` (the error message truncated so a huge stack trace can't bloat the backup directory). `failedAt` — not `startedAt` — is what freshness logic compares against: a run can fail long after it started. |

Markers are named by **job identity** (`<prefix>-<startedAt timestamp>-<jobId>`, e.g.
`sqlite-backup-20260705-150000Z-a1b2c3.inprogress`), never by the artifact the job might
have produced — the eventual artifact filename is unknowable up front (a lock wait can
cross the timestamp second, encryption appends `.gpg`, the collision allocator bumps
the sequence).

Markers are not backups: they carry no size requirement and are always excluded from
retention **selection** — `planRetention` never sees them, so a stuck or failed run
can never occupy a keep slot or influence which real backups rotate out. A `.failed`
marker is swept for cleanup once it's older than the oldest backup the policy is still
keeping (`listBackupsWithPlan`/`pruneBackupsJob` fold it into the removal plan with
`retentionReason: 'stale_marker'`) — with two evidence-preservation exemptions:

- **When the plan keeps no backups at all** (nothing has ever succeeded), no failed
  marker is ever stale — it may be the only evidence the system has ever attempted a
  backup.
- **The newest failed marker is always retained**, regardless of age — evidence of the
  most recent failure survives until a newer outcome supersedes it.

A `.inprogress` marker is never swept: it means a run started and is not known to have
finished — an operational fact worth keeping visible, not tidying away.

```js
const { listBackupsWithPlan } = require('@andrewpopov/db-backup');

const { backups } = listBackupsWithPlan({ outputDir: '/var/lib/app/backups' });
backups.forEach((b) => console.log(b.fileName, b.state, b.error || ''));
```

### Operational status (admin surfaces)

`getOperationalStatus` combines `checkBackupFreshness` with the lifecycle markers in
`outputDir` into a single `{ tone, detail, stampedAt? }` — the natural feed for an
admin dashboard's status widget (e.g. admin-kit's `AdminOperationalStatus`):

```js
const { getOperationalStatus } = require('@andrewpopov/db-backup');

const status = getOperationalStatus({
  stampFile: '/var/lib/app/backups/.last-success',
  outputDir: '/var/lib/app/backups',
  maxAgeHours: 36,
});
// { tone: 'healthy' | 'warning' | 'critical', detail: '...', stampedAt?: '...' }
```

Tone precedence, most to least urgent (documented here because it is the one place the
ordering is decided):

1. **Any failed marker whose `failedAt` is newer than the newest completed backup's
   `createdAt` (or any failed marker at all when no completed backup exists) →
   `critical`.** A failed run beats a fresh stamp: the stamp only proves a *past*
   success, and an operator needs to know the *most recent* attempt didn't work even
   while an older backup is still inside the freshness window. The comparison is
   failedAt-vs-artifact, not "is the newest row a failure" — a run that fails *after*
   creating its artifact (during replication or finalization) must not be masked by
   that artifact's newer-looking `createdAt`.
2. **The stamp is dated in the future (clock skew) → `warning`.** The data may well be
   fine; the clock is not, and that's a different problem than a stale backup.
3. **The stamp is stale (not fresh, no clock skew) → `critical`.**
4. **Otherwise → `healthy`.**

### Off-host dead-man's switch (remote freshness + alerts)

A local `--stamp-file` check runs *on the backup host* — so it dies with the host, and
it only exits non-zero; someone still has to watch it. To actually get told when the
backup silently stops, run `freshness --remote` **from a different host** and give it a
notification channel:

```bash
# On a persistent host that is NOT the backup host (a timer, every few hours):
db-backup freshness --remote r2:backups/app --max-age-hours 30 \
  --rclone-config /path/to/rclone.conf \
  --notify-discord https://discord.com/api/webhooks/…
```

`--remote` checks the newest object's age under the rclone remote instead of a local
stamp — verifying the *off-site copy* independently, which catches host death, a broken
timer, a failed upload, and a deleted script alike. On staleness, a missing backup, a
future timestamp (clock skew), or a check that can't run (rclone missing), it alerts:

| flag | delivery |
|---|---|
| `--notify-discord <url>` | POST `{"content": message}` to a Discord webhook |
| `--notify-webhook <url>` | POST `{"text": message}` to any webhook (Slack-style) |
| `--notify-discord-env <VAR>` | same as `--notify-discord`, reading the URL from `$VAR` |
| `--notify-webhook-env <VAR>` | same as `--notify-webhook`, reading the URL from `$VAR` |
| `--notify-command <cmd>` | run `cmd` with the message in `$DB_BACKUP_ALERT` (generic escape hatch) |

A URL on argv shows in `ps` and in crontabs. Keep it in an env file and pass the
variable's name instead, for example `--notify-discord-env DISCORD_ALERT_WEBHOOK`. The
name must match `^[A-Z_][A-Z0-9_]*$`, the variable is read when an alert is sent, and
giving a URL flag and its `-env` twin together is a usage error. If the variable is
unset or empty at that moment, db-backup logs
`[db-backup] notification skipped: <VAR> is not set` and the verdict and exit code do
not change. The URL never appears in logs, errors or output.

Notifications are **best-effort and synchronous** (POST via `curl`, or run the command) —
a failing webhook never masks or manufactures a verdict, and `freshness` still exits
non-zero on staleness. No `fetch`, so `runCli` stays synchronous and consumers'
`try/catch` is unaffected.

#### Backup alerts: `backup --notify-*`

`backup` accepts the same `--notify-discord`, `--notify-webhook`, their `-env`
twins and `--notify-command` flags (there are no config-file keys for them). Two distinct,
secret-free messages, built from fixed strings and destination labels only
(never error text, which can carry a command line or a provider response):

- `🔴 db-backup FAILED: <destination> (upload failed | over its size cap)...`:
  the job failed (any destination, over-cap included, or an unreadable config
  or invalid retention policy, which have no destination to name). Exit non-zero as before.
- `🟠 db-backup: the backup succeeded but retention failed on <destination>
  (<reason>)`: a remote prune failed (`delete-failed`, `list-failed`,
  `planning-failed`) or was refused (`ambiguous-inventory`). The job still exits 0
  and stamps, because the backup itself is verified; the alert is how you learn
  old backups are piling up. Covers rclone and Drime destinations (native S3
  prune misses are not reported this way).

A `--allow-missing` skip sends nothing. Unlike `freshness`, there is no
suppression: each failing run sends one alert.

#### Suppression: one alert per incident, not one per run

A 6-hourly timer against a genuinely stale backup used to post an identical message
every run — on pitelite that was ~25 notifications a week for one unchanged problem,
which is how a real alert becomes background noise. `freshness` now runs the
suppression state machine from
[`@andrewpopov/alert-kit`](https://github.com/andrewpopov/alert-kit) and notifies only
on a transition:

| flag | default | meaning |
|---|---|---|
| `--state-file <path>` | `<stamp-file>.alerts.json` | where the per-check state is persisted |
| `--fail-after-runs <n>` | `1` | consecutive bad runs before the FIRST alert |
| `--recover-after-runs <n>` | `1` | consecutive good runs before the recovery notice |
| `--realert-after-hours <n>` | `24` | remind about an unchanged problem this often (`0` = never remind) |

So a backup that stays stale for a week produces one alert plus one reminder a day —
not 28 — and one `✅ … backup is fresh again` when it recovers.

Two things suppression deliberately does **not** do:

- **It never touches the exit code.** A stale backup exits `1` on every run, alert or
  no alert. A quiet run is still a failing run, so a cron wrapper or monitor watching
  the exit status sees no change.
- **It never holds on a check that could not run.** A missing `rclone` or an
  unparseable listing is treated as `crit`, not `unknown` — an indeterminate result
  would suppress forever, and a checker that cannot check is exactly the failure this
  dead-man's switch exists to catch.

In `--remote` mode there is no stamp file to derive a state path from, so pass
`--state-file` explicitly. Without one, `freshness` prints a warning and falls back to
notifying on every run rather than silently disabling suppression.

## Supported databases

- SQLite (`DATABASE_URL=file:...`)
- PostgreSQL (`DATABASE_URL=postgres://...` or `postgresql://...`)

## Usage

```bash
# Create backup + apply retention policy
db-backup backup --prod --output-dir /var/backups/myapp

# List backups and retention decisions (dry run — no DB needed)
db-backup list --output-dir /var/backups/myapp

# Apply retention now without taking a new backup (no DB needed)
db-backup prune --output-dir /var/backups/myapp --max-backups 6

# Sanity-check a GFS policy before trusting it — prints the plan, deletes nothing
db-backup prune --output-dir /var/backups/myapp \
  --retain-daily 7 --retain-weekly 4 --retain-monthly 12 --retain-yearly 2 --dry-run

# Declarative: destinations + a GFS policy applied identically everywhere
db-backup backup \
  --dest local:/var/backups/myapp --dest s3:my-bucket/myapp \
  --retain-daily 7 --retain-weekly 4 --retain-monthly 12 --retain-yearly 2

# Or collapse the above into a config file (see `db-backup.config.json` above)
db-backup backup --config db-backup.config.json

# Install the app's backup schedule into the invoking user's crontab
db-backup install-schedule --dry-run

# Restore from a specific backup file
db-backup restore --prod --output-dir /var/backups/myapp --file sqlite-backup-20260219-030000Z.db.gz

# Restore from the latest backup in output-dir
db-backup restore --prod --output-dir /var/backups/myapp --latest

# Restore against a LIVE database: quiesce the app around the swap
db-backup restore --prod --output-dir /var/backups/myapp --latest \
  --stop-writers-cmd "pm2 stop myapp" --start-writers-cmd "pm2 start myapp"
```

## Machine-readable output

`db-backup backup --json` (and the programmatic `runBackupJob`/`runBackupJobAsync`
result) always includes a top-level `backupId` field once a backup is created:

```bash
db-backup backup --prod --output-dir /var/backups/myapp --json
```

```json
{
  "created": { "fileName": "sqlite-backup-20260716-030000Z.db.gz", "..." : "..." },
  "backupId": "sqlite-backup-20260716-030000Z.db.gz",
  "...": "..."
}
```

`backupId` is the stable identifier that `restoreBackup`/`db-backup restore --file`
accepts (it is exactly `created.fileName`). Downstream tooling — e.g. a deploy
pipeline correlating a backup hook's output with the artifact it produced — should
read this top-level key rather than reaching into `created.fileName` or
`created.fullPath`, both of which stay in place for back-compat but are not the
contract: a rename of the `created` shape would not be considered a breaking
change to `backupId`.

`backupId` is only present once a backup has actually been created. The CLI's
`--allow-missing` skip path (used when the source database file does not exist
yet, e.g. a fresh install) prints a distinct shape with no `backupId`:

```json
{ "skipped": true, "reason": "SQLite database file not found: ...", "mode": "prod" }
```

## Adoption recipes

### SQLite app

Set `DATABASE_URL` to a Prisma-style SQLite URL and choose a directory that is
outside your source checkout when possible:

```bash
DATABASE_URL=file:./data/app.db
db-backup backup --prod --output-dir /var/backups/myapp
```

When `sqlite3` is available, backups are created with SQLite's online `.backup`
command. If `sqlite3` is not installed, the package falls back to copying the DB
file. SQLite backups are compressed with `gzip` when it is available.

Backup filenames are UTC-timestamped to the second. If another backup already
exists for the same second, the package appends a numeric suffix, such as
`sqlite-backup-20260705-150000Z-2.db.gz`, rather than overwriting the existing
file.

### PostgreSQL app

Set `DATABASE_URL` to a Postgres connection string:

```bash
DATABASE_URL=postgresql://user:password@db.example.com:5432/myapp
db-backup backup --prod --output-dir /var/backups/myapp
```

PostgreSQL backups require `pg_dump` to create the dump, **and `pg_restore`
to validate it** before it is kept — `pg_restore --list` reads the archive's
table of contents without touching any database, mirroring the SQLite
`PRAGMA integrity_check`. If `pg_restore` is unavailable, the backup is
refused (the dump is deleted and the run fails) rather than silently kept
unverified. Pass `allowUnverifiedPostgresBackup` (CLI:
`--allow-unverified-postgres-backup`) to accept an unverified dump anyway —
this marks the returned `BackupEntry` with `verified: false`, so the opt-out
is visible in the result, not only in config. Restores require `pg_restore`
as well. Same-second PostgreSQL backups use the same numeric suffix pattern,
such as `postgres-backup-20260705-150000Z-2.dump`.

### Scheduling

See [Scheduling: `install-schedule`](#scheduling-install-schedule).

## Scheduling: `install-schedule`

`db-backup install-schedule` writes an app's backup schedule, kept in the app repo, into the
invoking user's crontab as one marked block. It is idempotent, so a deploy can run it every time.

The schedule lives in `db-backup.schedule.json` in the repo root (`--config <path>` overrides the
location). It is separate from `db-backup.config.json`, which `backup` auto-loads and some apps do not have.

```json
{
  "name": "myapp",
  "cwd": "/srv/myapp",
  "jobs": [
    { "id": "backup", "cron": "58 0 * * 0", "command": "set -a && . /etc/db-backup/s3.env && set +a && npm run backup", "log": "/srv/myapp-backups/backup.log" },
    { "id": "drill", "cron": "30 4 * * 0", "command": "npm run ops:restore-drill -- --latest", "log": "/srv/myapp-backups/drill.log", "after": "backup" }
  ]
}
```

The block it writes:

```
# db-backup:myapp
58 0 * * 0 cd '/srv/myapp' && ( set -a && . /etc/db-backup/s3.env && set +a && npm run backup ) >> '/srv/myapp-backups/backup.log' 2>&1
30 4 * * 0 cd '/srv/myapp' && ( npm run ops:restore-drill -- --latest ) >> '/srv/myapp-backups/drill.log' 2>&1
# /db-backup:myapp
```

`cwd` and `log` are shell-quoted. `command` is free-form shell, run in a subshell so `a || b` and `a; b`
keep the `cd` guard and the log redirect. Job `id`s are the stable identity; extra jobs (a freshness check, a status line) are just more jobs.

```bash
db-backup install-schedule [--config <path>] [--dry-run] [--json] [--strict] \
  [--replace-line <substring>]... [--replace-block <start-marker>=<end-marker>]...
```

Validation fails with a message naming the field:

- `name` matches `[a-z0-9-]+`; `cwd` and each `log` are absolute and contain no `%` or backslash.
- Each job has a unique `id`, a 5-field cron (digits, `*`, `,`, `-`, `/`; no `@` shortcuts or names), a non-empty `command` and an absolute `log`.
- An unescaped `%` in `command` is refused (cron turns it into a newline); write `\%`. A `%` counts as escaped only after an odd number of backslashes. A `#` that starts a word in `command` is refused (cron would drop the rest of the line).
- `after: <id>` requires the job to run strictly later than that job on every day both run. This is proven for a fixed minute and hour with day-of-week sets compared; a range or step in the minute or hour is refused rather than guessed. Both jobs must also use a literal `*` for day-of-month and month, because cron ORs day-of-month with day-of-week unless the field is a literal `*`.
- Unknown keys are refused, so a typo like `afer` cannot silently drop a guard.

Guards:

- Refuses to run as root. Run it as the app's service user: the crontab it edits is the invoking user's.
- A real install refuses when `cwd` is not a directory or a job's log directory does not exist; `--dry-run` only warns.
- Refuses to read a crontab where a line ends in a literal `\r` or contains a literal `\b` (Debian `crontab -l` prints control characters that way): `crontab contains escaped control characters; fix by hand`.
- Refuses to write if the crontab changed between planning and writing.
- Exactly one `# db-backup:<name>` / `# /db-backup:<name>` pair is replaced in place. A duplicate, unpaired, nested or overlapping marker fails with nothing written.
- `--replace-line <substring>` removes the old unmarked host line. Comment lines and environment lines (`PATH=...`) never match. A match inside any marked block (`# db-backup:<id>` pairs and any other `# X` ... `# /X` pair) fails, so use a distinctive tag. Two or more matches always fail. Zero matches fails until the schedule's own block is installed, which catches a typo on the first migration; after that it is a no-op recorded in `warnings`, so the flag can stay in the deploy hook.
- `--replace-block <start>=<end>` removes an old marked block. It must match exactly one well-formed pair; zero matches follows the same rule as `--replace-line`.
- The new block takes the position of the FIRST removed item (a legacy line or block, or the existing block), so it does not inherit a `SHELL=` or `PATH=` set further down. With nothing removed it is appended.
- A `TZ=` or `CRON_TZ=` line in the crontab produces a warning, because Debian cron ignores both on this fleet and the schedule runs in host local time. `--strict` makes it a failure.
- `--dry-run` prints a unified-style diff and writes nothing. A real run writes with `crontab -`, re-reads the crontab and verifies it. A rerun with no change prints `unchanged` and does not write.

`--json` prints `{ command, name, dryRun, changed, written, diff, warnings }`.

To install on every deploy with `@andrewpopov/deploy-kit`, add a post-deploy check (pnpm repos use `pnpm exec`):

```json
{ "command": "npx db-backup install-schedule", "onFailure": "remain-active" }
```

A host that already has the old line or blocks passes `--replace-line` or `--replace-block` in that same
command and keeps it there: once migrated, the flag is a no-op. Pick a distinctive tag from the old line
(preview with `--dry-run` first), for example
`npx db-backup install-schedule --replace-line '# db-backup-nightly'`.

The `cron` command and `buildDailyCronEntry` are **deprecated**: they print a daily entry for you to
paste by hand and nothing keeps it in sync with the repo. They keep working; use `install-schedule`.

## Environment resolution

The package can read `DATABASE_URL` directly from the process environment, or it
can load env files relative to `cwd`.

- Base file: `.env`
- Dev file: `.env.local`
- Prod file: `.env.production`

Base env is loaded first; mode-specific env is loaded second and overrides base
values. In production mode, `DATABASE_URL` must either be exported in the shell
before the process starts or be present in `.env.production`, unless
`strictProductionEnv: false` is passed programmatically.

## Command timeouts

Every external command (`sqlite3`, `gzip`, `pg_dump`, `pg_restore`) runs with a
process timeout, so a hung binary cannot block a cron run indefinitely. The
default is 10 minutes.

```bash
db-backup backup --prod --command-timeout 120     # seconds
DB_BACKUP_COMMAND_TIMEOUT_MS=120000 db-backup backup --prod
```

Programmatically, pass `runtime: { commandTimeoutMs }`.

## SQLite engine primitives

`runBackupJob` / `restoreBackup` are the opinionated job API: they resolve env,
choose filenames, write the manifest, and apply retention. When you need your own
destination filename or manifest — an admin "back up now" route, a pre-deploy
hook — use the engine directly instead of shelling out to `sqlite3` yourself:

```js
const {
  createSqliteSnapshot,
  verifySqliteBackupIntegrity,
  restoreSqliteBackup,
  removeSqliteSidecars,
  normalizeRuntime,
} = require('@andrewpopov/db-backup');

const runtime = normalizeRuntime({ commandTimeoutMs: 30_000 });

// WAL-safe, self-contained snapshot at a path you choose. Retries on
// "database is locked", escapes the path, and integrity-checks the result.
createSqliteSnapshot({ sourcePath: '/srv/app/data/app.db', destPath, runtime });

// Atomic restore: temp -> verify -> discard destination sidecars -> rename.
restoreSqliteBackup({ databaseUrl, backupEntry: { fullPath: destPath, compressed: false }, runtime });
```

`verifySqliteBackupIntegrity` is **non-destructive**: it throws on a corrupt file
but never deletes it. Pass `{ deleteOnFailure: true }` only for a file you own —
`createSqliteSnapshot` does this to discard a snapshot it just wrote.

`createSqliteSnapshot` **throws** when `sqlite3` is unavailable, rather than fall
back to a plain byte copy. A copy of a live SQLite database is never guaranteed
consistent: in WAL mode it omits committed transactions still held in the `-wal`,
and in any mode it can tear under a concurrent writer. Checking for a `-wal`
first would not help — a writer can create one between the check and the copy.

Install `sqlite3`, or pass `allowUnsafeCopy` (CLI: `--allow-unsafe-copy`) to
accept an explicitly-inconsistent copy.

## Programmatic API

This package has **two backup-job entry points**, and which one you use
depends on whether you might configure an S3 remote:

- **`runBackupJobAsync(options)`** — the entry point for any in-process/library
  caller: an app server, a Next.js/Express API route, a background worker
  running inside your app. `await` it. It supports `remote` (rclone),
  `s3` (native AWS S3/R2, uploaded over the real async `fetch`), and
  local-only (`skipRemote`) backups.
- **`runBackupJob(options)`** — synchronous, for scripts and tooling that
  genuinely need a synchronous call and never configure an S3 remote. It
  supports `remote` (rclone) and local-only (`skipRemote`) backups exactly as
  before. **It throws if `s3` is configured** — see below.

**Why two.** `fetch` is inherently asynchronous, and Node ships no synchronous
HTTP client. An S3 upload that *looks* synchronous (return a value, no
`await`) can only be built by blocking the underlying thread until the
network call finishes. Blocking the CLI's thread is harmless — it's a
one-shot batch process. Blocking the thread of a library caller **freezes
whatever else that process is doing** for the duration of the upload — for a
Node app server, that means every other request, including health checks,
stalls until the backup finishes uploading. So there is exactly one S3 code
path, it is fully async, and the synchronous API refuses to reach it:

```js
const { runBackupJob } = require('@andrewpopov/db-backup');

runBackupJob({ mode: 'prod', outputDir: '/var/backups/myapp', s3: { bucket: 'my-bucket' } });
// Throws: "runBackupJob (the synchronous API) cannot use an S3 remote: ...
// Use runBackupJobAsync(options) ... or the `db-backup` CLI ..."
```

The CLI already does the right thing for you — every `db-backup backup`
invocation awaits `runBackupJobAsync` internally, whether or not `--s3-bucket`
is set, so `--s3-bucket` at the CLI just works.

```js
const {
  runBackupJobAsync,
  runBackupJob,
  listBackupsWithPlan,
  restoreBackup,
  DEFAULT_RETENTION_POLICY,
} = require('@andrewpopov/db-backup');

// In-process caller (e.g. an admin API route) — always use the async API,
// whether or not S3 is configured this run, so a later switch to --s3-bucket
// never turns into a silent event-loop freeze.
const result = await runBackupJobAsync({
  mode: 'prod',
  outputDir: '/var/backups/myapp',
  s3: { bucket: 'my-bucket', prefix: 'myapp' }, // omit for rclone/local-only, same as runBackupJob
});

console.log(result.created.fileName);

// A script/tool with no S3 remote can still use the synchronous API.
const localResult = runBackupJob({
  mode: 'prod',
  outputDir: '/var/backups/myapp',
  remote: { target: 'offsite:myapp' }, // rclone, or omit + skipRemote for local-only
});

const restored = restoreBackup({
  mode: 'prod',
  outputDir: '/var/backups/myapp',
  backupFile: 'sqlite-backup-20260219-030000Z.db.gz',
});

console.log(restored.target);
```

### Runtime injection for tests and hosted environments

Most apps should not pass `runtime`. It exists for deterministic tests and for
hosts that need to wrap command execution:

```js
runBackupJob({
  databaseUrl: 'postgresql://user:password@db.example.com/myapp',
  outputDir: '/var/backups/myapp',
  runtime: {
    now: () => new Date('2026-07-05T03:00:00.000Z'),
    commandExists: (command) => command === 'pg_dump',
    execFileSync: (command, args, options) => {
      // Run, log, sandbox, or fake command execution here.
    },
  },
});
```

The default runtime uses Node's `child_process.execFileSync`, checks commands via
`command -v`, sleeps between locked-SQLite retries, and reads the current time
from `new Date()`. For the native S3 remote specifically, `runtime.env`
(default `process.env`) is where credentials and `DB_BACKUP_S3_TIMEOUT_MS` are
read from, and `runtime.fetchImpl` is the injectable HTTP layer — tests pass a
mock here so nothing ever touches the network; production leaves it unset and
gets the real, async global `fetch`.

## API

One entry point: `require('@andrewpopov/db-backup')` (`main` = `src/index.js`, types = `src/index.d.ts`, CommonJS, no `exports` map, so deep imports of `src/*.js` are not API). The `db-backup` bin (`src/cli.js`) only calls `runCli`. Signatures below are copied from `src/index.js` and `src/index.d.ts`; every function is synchronous unless it says `Promise`. What each one deletes or overwrites on disk is stated per entry; the per-command view is in "What each command deletes or overwrites".

Where `src/index.d.ts` and the code disagree, the code is described and the gap is named: `pruneRemoteBackups` takes six parameters (`remote, protectFileName, runtime, namePrefix = null, policy = null, now = new Date()`) and `pruneS3Backups` eight (`s3, protectFileName, runtime, namePrefix = null, parseBackupFileNameFn, planRetentionFn = null, policy = null, now = new Date()`); the `.d.ts` declares three and five.

### Types

Exported from `src/index.d.ts` (no runtime value): `RetentionAnchor`, `AgeTierRetentionPolicy`, `KeepLastRetentionPolicy`, `KeepDaysRetentionPolicy`, `GfsRetentionPolicy`, `RetentionPolicy`, `LocalDestination`, `RcloneDestination`, `S3Destination`, `DrimeDestination`, `BackupDestination`, `DrimeOutcome`, `BackupEncryption`, `BackupRemote`, `BackupS3Remote`, `BackupUploadResult`, `BackupFreshness`, `BackupEntryState`, `BackupEntry`, `BackupOptions`, `S3FetchResponse`, `S3FetchImpl`, `BackupRuntime`, `ResolvedBackupRuntime`, `BackupPlan`, `PruneFailureReason`, `BackupDestinationResult`, `BackupJobResult`, `BackupListResult`, `PruneJobResult`, `WriterHook`, `RestoreOptions`, `RestoreResult`, `ScheduleJob`, `BackupSchedule`, `CrontabBlock`, `CrontabReplacements`, `InstallScheduleOptions`, `InstallScheduleDeps`, `InstallScheduleResult`, `FetchFromDrimeOptions`, `FetchFromDrimeResult`, `OperationalStatus`, `DbBackupAlertState`, `BackupManifestEntry`, `BackupManifest`.

### Backup, prune, list, restore, CLI

- **`runBackupJobAsync(options?: BackupOptions): Promise<BackupJobResult>`**. The in-process entry point; supports local, rclone, S3 and Drime destinations. Needs an off-host destination or `skipRemote: true` (throws the `Refusing to create a local-only backup: ...` text otherwise). Order: preflight Drime, create the output dir, write an `.inprogress` marker, take `.db-backup.lock`, create the backup (verify, size floor, encrypt), upload to every non-primary destination, prune remotes only after every copy verified, prune each local destination, append the manifest, write the success stamp, clear the marker. On any throw it replaces the marker with a `.failed` marker, sets `error.markerPath`, and rethrows. Deletes and overwrites: see the command table.
- **`runBackupJob(options?: BackupOptions): BackupJobResult`**. Synchronous twin for rclone and local-only. Throws the `runBackupJob (the synchronous API) cannot use an S3 destination: ...` message if any destination is `s3`.
- **`listBackupsWithPlan(options?: BackupOptions): BackupListResult`**. Read-only. Lists backups with `keep`, `retentionReason`, `retentionLabel`, plus markers; a `.failed` marker older than the oldest kept backup is folded into `plan.remove` as `stale_marker` (never the newest failed marker, and none when no backup is kept). Does not require a database URL.
- **`pruneBackupsJob(options?: BackupOptions): PruneJobResult`**. Under the lock, plans retention for the local output dir and `unlink`s every backup in `plan.remove` plus stale `.failed` markers. Output dir missing: returns `removed: []` and touches nothing. Local only; it never touches remotes.
- **`restoreBackup(options?: RestoreOptions): RestoreResult`**. Resolves the backup (`backupFile` or `useLatest`), checks the engine matches `DATABASE_URL`, verifies the manifest `sha256` if recorded (`Backup checksum mismatch for <file>`), creates a pre-restore backup unless `createPreRestoreBackup === false`, then restores (SQLite: `restoreSqliteBackup`; Postgres: `pg_restore`). Takes `.db-backup.lock` when the output dir exists. Throws `Unsupported DATABASE_URL for restore. Expected file:, postgres://, or postgresql://` and `Backup engine mismatch. Selected backup is "<a>" but DATABASE_URL uses "<b>".`
- **`runCli(argv?: string[]): Promise<void>`**. The CLI body; commands and exit behavior are in the command table. `--help` prints usage.
- **`fetchFromDrime(options: FetchFromDrimeOptions): Promise<FetchFromDrimeResult>`**. Downloads one backup from a Drime set into `outputDir` (created with mode `0o700`). Throws `Refusing to overwrite an existing file in --output` if the file exists, and removes a partial download on any failure. `FetchFromDrimeOptions`: `set`, `latest?`, `file?`, `outputDir`, `envFile?`, `baseRemote?`, `cryptRemote?`, `namePrefix?`, `runtime?`. Result `{ file, size, set, path }`.
- **`DEFAULT_RETENTION_POLICY`**: `{ maxBackups: 6, dailySlots: 3, anchors: [...] }` (age-tier; anchors `last_week`, `last_month`, ...).
- **`DEFAULT_COMMAND_TIMEOUT_MS`**: `10 * 60 * 1000`.

### Retention and destinations

- **`planRetention(backups: BackupEntry[], policy = DEFAULT_RETENTION_POLICY, now = new Date()): BackupPlan`**. Pure; returns `{ keep, remove }`. Modes `keep-last`, `keep-days`, `gfs`, else age-tier. Never removes the newest backup. Throws `Retention policy (mode "<mode>") would prune every one of <n> backup(s); refusing. Adjust the policy so at least one backup survives.`
- **`resolveRetentionPolicy(options?)`**. Turns `maxBackups`/`dailySlots`, `keepLast`, `keepDays`, `retainDaily`/`retainWeekly`/`retainMonthly`/`retainYearly` or `retentionPolicyFile` into one `RetentionPolicy`; `env` defaults to `process.env`. Mixing models throws.
- **`buildGfsAnchors(policy: { weekly?, monthly?, yearly? }): RetentionAnchor[]`**. Builds the anchor list for a GFS policy.
- **`resolveDestinations({ cwd, outputDir?, destinations?, remote?, s3?, skipRemote?, requireOffsite = false }): { destinations, localOnly }`**. Either `destinations` (new model) or the legacy `remote`/`s3`/`skipRemote`. Throws `destinations cannot be combined with the legacy remote/s3/skipRemote options; configure only one model.`, `Refusing to run with zero destinations: ...`, `remote (rclone) and s3 are mutually exclusive; ...`, and the off-site-required message when `requireOffsite` and nothing off-host is set.
- **`normalizeDestination(destination: unknown, cwd: string): BackupDestination`**. Validates one entry. Throws `A "local" destination requires "path"`, `A "rclone" destination requires "target" (or "remote")`, `An "s3" destination requires "bucket"`, or an unknown-type error.
- **`parseBackupFileName(fileName, namePrefix = null)`**: `{ prefix, engine, timestampKey, sequence, compressed, encrypted } | null`. Pure.

### Scheduling

- **`buildDailyCronEntry({ hour = 3, minute = 0, command = "cd /path/to/app && npm run db:backup:prod", logPath = "/var/log/db-backup.log" } = {}): string`**. Pure; returns `<minute> <hour> * * * /usr/bin/env bash -lc '<command> >> "<logPath>" 2>&1'`.
- **`validateSchedule(raw: unknown): BackupSchedule`**. Throws on a non-object, an empty `jobs`, or a bad field.
- **`renderScheduleBlock(schedule: BackupSchedule): CrontabBlock`**. Pure.
- **`replaceCrontabBlock(currentText, block: CrontabBlock, replacements?: CrontabReplacements): string`**. Pure; returns the new crontab text. Throws `... refusing to alter crontab` on duplicate, unpaired, nested or overlapping markers, and on a `--replace-line` that matches 0 lines (block not yet installed) or more than 1.
- **`installSchedule(options?: InstallScheduleOptions, deps?: InstallScheduleDeps): InstallScheduleResult`**. Reads `db-backup.schedule.json` (or `configPath`), reads the current user crontab (`crontab -l`), and writes the new one with `crontab -` unless `dryRun` or nothing changed. Throws if run as root, if `cwd`/log directories do not exist (unless `dryRun`), if the crontab changed during planning (`nothing written`), or if the re-read does not match. With `strict`, a `TZ=`/`CRON_TZ=` line throws.

### SQLite engine

- **`createSqliteSnapshot({ sourcePath, destPath, runtime?, allowUnsafeCopy = false }): string`**. `sqlite3 .backup` to `destPath` (retries a locked database up to 5 attempts, sleeping `attempt * 1000` ms), then integrity-checks it and deletes `destPath` if that fails. Without `sqlite3` it throws `Refusing to back up <path>: the 'sqlite3' binary is unavailable, ...` unless `allowUnsafeCopy`, which byte-copies. Throws `SQLite database file not found: <path>`. Overwrites `destPath`.
- **`verifySqliteBackupIntegrity(backupPath, runtime?, { deleteOnFailure = false } = {}): void`**. Runs `PRAGMA integrity_check;`; throws `SQLite backup integrity check failed: <first line>`. With `deleteOnFailure` it first `rm`s `backupPath`.
- **`restoreSqliteBackup(options): { target, rescuePath }`**. See "SQLite restore" below.
- **`removeSqliteSidecars(databasePath: string): void`**. Removes `<db>-wal`, `<db>-shm`, `<db>-journal` if present.
- **`detectSqliteQuiescence(destinationPath, runtime?): { quiescent, reason }`**. Runs `sqlite3 -cmd ".timeout 3000" <db> "BEGIN EXCLUSIVE; COMMIT;"`. Read-only in effect.
- **`normalizeRuntime(runtime?: BackupRuntime): ResolvedBackupRuntime`**. Fills `execFileSync`, `execFile`, `commandExists`, `sleep`, `now`, `randomId`, `commandTimeoutMs` (default `DEFAULT_COMMAND_TIMEOUT_MS`), `env` (default `process.env`), `fetchImpl` (default `null`, so global `fetch`) and `s3TimeoutMs` (default `null`). Each command gets the timeout and `SIGKILL`.

### Encryption, stamps, freshness, alerts

- **`encryptBackupEntry(entry, encryption: BackupEncryption, runtime): BackupEntry`**. `gpg --symmetric` to `<fullPath>.gpg`, then **deletes the plaintext** `entry.fullPath`. Throws `encryption.passphraseFile is required to encrypt a backup`, `Encryption passphrase file not found: <path>`, and `Refusing to write an unencrypted backup: ...` if `gpg` is missing.
- **`decryptBackupToPath(sourcePath, destPath, encryption, runtime): void`**. `gpg --decrypt` to `destPath` (overwrites it). Throws `Backup <name> is encrypted; encryption.passphraseFile is required to restore it` or `... the 'gpg' binary is unavailable`.
- **`DEFAULT_CIPHER_ALGO`**: `'AES256'`.
- **`writeSuccessStamp(stampFile, now = new Date()): string`**. Creates parent dirs, writes `.last-success.tmp-<pid>` beside it, renames over `stampFile` (overwrite).
- **`readSuccessStamp(stampFile): Date | null`**. `null` if missing or unparseable.
- **`checkBackupFreshness({ stampFile, maxAgeHours = 36, now = new Date() }): BackupFreshness`**. Throws `stampFile is required to check backup freshness`. A missing stamp or a stamp in the future is not fresh (`clockSkew: true`).
- **`checkRemoteFreshness({ remote, runtime?, maxAgeHours = 36, now = new Date(), namePrefix = null }): BackupFreshness`**. Throws `remote.target is required to check remote backup freshness`.
- **`getOperationalStatus({ stampFile, outputDir?, maxAgeHours = 36, now = new Date(), namePrefix = null }): OperationalStatus`**. `tone` is `critical` (a failed marker newer than the newest backup, or a stale/missing stamp), `warning` (future stamp) or `healthy`.
- **`listBackupMarkers(outputDir, now = new Date(), namePrefix = null): BackupEntry[]`**. Reads `.inprogress` (`state: 'running'`) and `.failed` markers, newest first. Read-only.
- **`notifyAlert(message, { notifyDiscord?, notifyWebhook?, notifyDiscordEnv?, notifyWebhookEnv?, notifyCommand?, runtime? }): { attempted, delivered }`**. Never throws. POSTs with `curl` using a `0600` temp config file in `os.tmpdir()` (removed afterwards), or runs `/bin/sh -c <notifyCommand>` with `DB_BACKUP_ALERT` set.
- **`redactWebhookUrl(text: unknown, url?: string | null): string`**. Strips the URL from error text.
- **`readAlertState(stateFile, { warn = console.warn } = {}): DbBackupAlertState | undefined`**. `undefined` for no file, unreadable, or invalid JSON.
- **`writeAlertState(stateFile, state, { warn } = {}): boolean`**. Writes `<stateFile>.tmp` (`0600`) and renames over `stateFile`; returns `false` on failure and removes the temp file.

### Remote upload and prune

- **`uploadBackupToRemote(entry, remote: BackupRemote, runtime): BackupUploadResult`**. `rclone copyto` then a size check (unless `remote.verify === false`). Throws `remote.target is required to upload a backup`, `Refusing to report success: remote upload was requested but the 'rclone' binary is unavailable`, `Could not determine remote object size for <target>; refusing to prune or stamp`, `Remote size mismatch for <target>: local=<n> remote=<n>; refusing to prune or stamp`.
- **`pruneRemoteBackups(remote, protectFileName, runtime, namePrefix = null, policy = null, now = new Date()): string[]`**. Deletes remote objects (`rclone deletefile`) by the policy, or keeps `remote.keep` (default 30) newest when `policy` is null; never `protectFileName`. Refuses (deletes nothing, warns) when the listing fails, has duplicate or file/directory-ambiguous names, or planning fails. Returns the deleted names.
- **`DEFAULT_S3_KEEP`**: `30`. **`DEFAULT_S3_TIMEOUT_MS`**: `5 * 60 * 1000`. **`S3_SINGLE_PART_LIMIT_BYTES`**: `5 * 1024 * 1024 * 1024` (no multipart upload; larger backups throw).
- **`resolveS3Credentials(env = process.env): { accessKeyId, secretAccessKey }`**. Reads `AWS_ACCESS_KEY_ID`/`S3_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`/`S3_SECRET_ACCESS_KEY`; throws `S3 remote requires credentials in the environment: ...` if either is missing.
- **`signS3Request({ method, host, canonicalPath, query?, payloadHash, region, service = 's3', accessKeyId, secretAccessKey, date? })`**: `{ amzDate, authorization, signedHeaders, canonicalRequest, stringToSign }`. Pure SigV4.
- **`uploadBackupToS3(entry, s3: BackupS3Remote, runtime): Promise<BackupUploadResult>`**. Single `PUT` of the file (overwrites an object with the same key), then `verifyS3Object`. Throws `s3.bucket is required to upload a backup`, the 5 GiB limit error, `S3 upload failed for <file>: PUT returned <status>: ...`.
- **`verifyS3Object(entry, s3, runtime, expectedMd5Hex?): Promise<BackupUploadResult>`**. `HEAD` the object and compare size (and MD5 when given); throws on a non-2xx status or a mismatch.
- **`pruneS3Backups(s3, protectFileName, runtime, namePrefix = null, parseBackupFileNameFn, planRetentionFn = null, policy = null, now = new Date()): Promise<string[]>`**. `DELETE`s S3 objects by the policy, or the newest `s3.keep` (default 30); never `protectFileName`. A listing failure warns and returns `[]`; a failed `DELETE` is warned and skipped. Returns the deleted names.

### Local storage helpers

- **`MANIFEST_FILENAME`**: `'backup-manifest.json'`.
- **`readBackupManifest(directory): BackupManifest`**. Missing or invalid file gives `{ version: 1, entries: [] }`.
- **`appendBackupManifestEntry(directory, entry: BackupManifestEntry): BackupManifest`**. Read, push, then **rewrites the whole manifest file** and `chmod 0600`. No dedupe.
- **`expandHome(dir, home = process.env.HOME): string`**. `~/` is expanded, otherwise `path.resolve`. Throws `TypeError('expandHome expects a string path')`.
- **`isContainedWithin(parent, candidate): boolean`**. Pure path check.
- **`resolveBackupDirectories({ env = process.env, envVar = 'BACKUP_DIRS', candidates = [], home } = {}): string[]`**. CSV env var first, then candidates, de-duplicated.
- **`getBackupFallbackDirectory({ cwd = process.cwd() } = {}): string`**. `<cwd>/backups`.
- **`resolveContainedBackupPath(candidate, { directories = [], home } = {}): string | null`**. The resolved path if inside an allowed directory, else `null`. Gate on this before passing a user-supplied path to `restoreBackup`, because a restore overwrites the live database.

### SQLite restore

`restoreSqliteBackup({ databaseUrl, backupEntry, cwd?, runtime?, encryption?, outputDir?, stopWriters?, startWriters?, allowOnlineRestore?, skipVerify? })` returns `{ target, rescuePath }`. In order, from `src/index.js`:

1. Creates the destination's parent dir; decrypts/decompresses the backup into `.restore-<id>.db` beside the live DB (a temp file, removed on error).
2. Runs `PRAGMA integrity_check` on that temp file. Without `sqlite3` it throws `Refusing to restore: the 'sqlite3' binary is unavailable ...` unless `skipVerify`.
3. If a live DB exists: runs `stopWriters` (a function, or `sh -lc <cmd>`); proves quiescence with `BEGIN EXCLUSIVE; COMMIT;`; if it cannot, throws `Refusing to restore over <path>: could not prove no writer is active (...)` unless `allowOnlineRestore`.
4. Copies the live DB and any `-wal`/`-shm`/`-journal` to `<outputDir or the DB dir>/.rescue/<dbname>-<ISO time, ":" and "." replaced by "-">.db` (`0600`). Always taken; never deleted by this package.
5. **Deletes** the live DB file and its `-wal`/`-shm`/`-journal`, then renames the temp file onto the destination path. If the swap fails the rescue copy is put back.
6. `finally`: runs `startWriters` if writers were stopped (a failure there is logged, not thrown).

## Restore behavior

- `restore` requires `--file <name|path>` or `--latest`.
- By default, a safety backup is created before restore. Disable with
  `--no-pre-backup`.
- SQLite restore replaces the configured DB file.
- PostgreSQL restore uses `pg_restore --clean --if-exists --single-transaction`.
- PostgreSQL restore targets are redacted in return values so passwords are not
  echoed in logs.
- `restore` takes the same advisory lock (`.db-backup.lock` in `outputDir`) as
  `backup` and `prune`, so a scheduled backup can never run while a restore is
  replacing the database, and vice versa. Skipped when `outputDir` doesn't
  exist — a `--file` outside `outputDir` needs no local lock.

After restore, restart the application before serving traffic.

### SQLite restore is safe by default: it refuses rather than destroys

Since 0.14.0, restoring over a **live** SQLite database — one still open in a
running app — no longer silently eats writes made after the restore. This is
exactly the failure mode that used to hit an app like cairn, whose
`db-backup restore --prod --latest` ran against the live `cairn.db` while the
API was up: the API held an open fd, restore unlinked it out from under the
process, and every write the app made between the restore and its next
restart vanished with no error at all.

Restore now does three things, in order, whenever a live database exists at
the destination:

1. **Verifies integrity first.** The restored backup is checked with
   `PRAGMA integrity_check` on a temp path before it ever touches the live
   file. If `sqlite3` isn't installed, restore now **aborts** instead of
   silently skipping this check — pass `skipVerify` (`--skip-verify`) to
   proceed unverified anyway (unsafe).
2. **Proves writers are quiesced, or refuses.** Pass `stopWriters` /
   `startWriters` (a synchronous function, or a shell-command string — CLI:
   `--stop-writers-cmd <cmd>` / `--start-writers-cmd <cmd>`) so this package
   can quiesce your app itself. Either way, restore attempts to prove
   quiescence with a bounded `BEGIN EXCLUSIVE; COMMIT;` against the live
   database. If that can't be proven, restore **refuses** with a clear error
   — pass `allowOnlineRestore` (`--force-online`) to override at your own
   risk. `startWriters` always runs afterward (even if the restore itself
   fails), so a stopped app is never left down.
3. **Takes a rescue snapshot before touching anything.** A byte-for-byte copy
   of the live database (plus its `-wal`/`-shm`/`-journal` sidecars, if any)
   is written to `<outputDir>/.rescue/<dbname>-<ISO>.db` — always, not just
   when the pre-restore safety backup is enabled. If any later step fails,
   the live database is automatically restored from this copy instead of
   being left missing or half-swapped. `RestoreResult.rescuePath` reports
   where it landed.

```js
const { restoreBackup } = require('@andrewpopov/db-backup');

const result = restoreBackup({
  databaseUrl: 'file:./data/app.db',
  outputDir: './backups/database',
  useLatest: true,
  stopWriters: 'pm2 stop my-app',
  startWriters: 'pm2 start my-app',
});

console.log(result.rescuePath); // e.g. ./backups/database/.rescue/app-2026-07-12T...db
```

`allowOnlineRestore` and `skipVerify` are documented escape hatches, not
defaults — using either means restore can no longer prove it won't destroy
data. `backup` is unaffected by any of this; only `restore` changed.

## What each command deletes or overwrites

Read from `src/index.js` (`runParsedCli`, `runBackupJobAsync`, `finalizeBackupResult`, `restoreBackup`, `restoreSqliteBackup`, `pruneBackupsJob`), `src/schedule.js`, `src/crontab.js`, `src/drime.js` and `src/storage.js`. "Output dir" is the primary local destination. Nothing here is a guarantee beyond the code: re-read the function before relying on an edge.

| Command | Deletes | Overwrites / writes | Never touches |
|---|---|---|---|
| `backup` (default) | Local: every backup in the retention plan's `remove` list at each local destination, except the file just created. Remote (rclone, Drime, S3): objects outside the policy, only after every destination holds a verified copy; never the new object; skipped when `prune: false` or `verify: false`. The plaintext file after `gpg` encryption. A backup under `minBytes` (discarded) or one that fails its integrity check. The staged file when no local destination is configured. The `.inprogress` marker on success (replaced by `.failed` on error). With `--allow-missing` and a missing SQLite file, the `.failed` marker. | New timestamped backup file (an existing name gets the next `-N` sequence, so no backup is overwritten). `.db-backup.lock` (created, then removed; a stale or unreadable lock is stolen). `backup-manifest.json` (rewritten with one more entry, `0600`). The success stamp (temp file, then rename over the old stamp). Same-named upload at a remote or S3 key. | The live database (read through `sqlite3 .backup` / `pg_dump`). Backups from other name prefixes. |
| `list` | Nothing. | Nothing. | Everything. |
| `prune` | Local only, under the lock: backups in the plan's `remove` list plus stale `.failed` markers (older than the oldest kept backup; never the newest failed marker; none when no backup is kept). Output dir missing: no-op. | `.db-backup.lock` (created and removed). | Remotes and S3. `--dry-run` runs `listBackupsWithPlan` and deletes nothing, writes nothing. |
| `restore` (SQLite) | The live database file and its `-wal`, `-shm`, `-journal` sidecars, after the rescue snapshot is written. The `.restore-<id>.db` temp file on failure. The decrypted scratch dir. | The live database path (the verified temp file is renamed onto it). A pre-restore backup in the output dir (default on, `--no-pre-backup` skips it). A rescue snapshot at `<outputDir>/.rescue/<dbname>-<ISO>.db` (the DB's own dir when the output dir is missing), always, with the sidecars. `.db-backup.lock` when the output dir exists. | The backup file being restored. The rescue snapshot and the pre-restore backup are never pruned by `restore`. Refuses before any delete when the checksum, integrity check or quiescence proof fails; `--force-online` and `--skip-verify` turn off the quiescence and integrity refusals. When the database file is missing, no rescue snapshot is taken and leftover `-wal`/`-shm`/`-journal` files are deleted with no rescue copy. |
| `restore` (Postgres) | The decrypted scratch dir (next to the backup file). Inside the target database, `pg_restore --clean --if-exists --no-owner --no-privileges --single-transaction` drops and recreates the objects in the dump; one transaction, so a failure rolls back. | A pre-restore `pg_dump` in the output dir (default on). The target database's objects. | No rescue snapshot is taken for Postgres; the pre-restore dump is the only safety copy. It is an ordinary backup (same name prefix, no manifest entry), so a later `backup` or `prune` can delete it under retention. |
| `fetch --from drime:<set>` | A partially downloaded file, on failure. | Creates the `--output` dir (`0700`) and one file in it. | An existing file there: it refuses with `Refusing to overwrite an existing file in --output`. |
| `drime-audit` | A private temp rclone config dir. | Nothing local or remote. | Remote objects (it lists and reads headers). Exit 0 clean, 1 findings, 2 cannot audit. |
| `freshness` | Nothing. | The alert state file (`--state-file`, or `<stamp-file>.alerts.json`), via `<file>.tmp` and rename, `0600`. A temp curl config dir (removed) when it notifies. | The stamp file and the backups. |
| `install-schedule` | Lines inside the replaced block, and the lines or blocks named by `--replace-line` / `--replace-block`, in the invoking user's crontab. | The user crontab (`crontab -`), only when the result differs and not `--dry-run`. It re-reads and fails if the result does not match. | Other crontab lines (kept byte-exact). Runs as root: refused. |
| `cron` | Nothing. | Nothing; prints one crontab line. | The crontab. |
| `--help` | Nothing. | Nothing. | Everything. |

Failure alerts: when `backup` throws, `runCli` sends the failure alert best-effort (never changes the exit code) and rethrows; a prune that could not delete (remote listing failed, ambiguous names, delete failed) leaves the objects in place and records `pruneFailed` on the destination result.

Library calls map onto the same rows: `runBackupJobAsync` / `runBackupJob` = `backup`; `pruneBackupsJob` = `prune`; `restoreBackup` = `restore`; `installSchedule` = `install-schedule`; `fetchFromDrime` = `fetch`.

## Verify locally

```bash
npm ci
npm run verify
```

The local release gate runs type checks, the backup behavior suite, packed
artifact smoke checks, and the runtime dependency audit. It does not replace
the real-service restore drills required for a production deployment.

## What stays app-specific

The package does not decide where backups should live, who can trigger them, or
how a web UI should present them. Those concerns belong in the host application —
an admin controller, a settings layer — as a thin adapter over the programmatic
API, not inside the package.

## Project policies

See [Contributing](./CONTRIBUTING.md), [Support](./SUPPORT.md), and the
[Security Policy](./SECURITY.md). This package is licensed under [MIT](./LICENSE).
