[![CI Status](https://img.shields.io/github/actions/workflow/status/otakup0pe/ansible-dupwrap/ci.yml)](https://github.com/otakup0pe/ansible-dupwrap/actions/workflows/ci.yml)
[![Maintenance](https://img.shields.io/maintenance/yes/2026.svg)](https://github.com/otakup0pe/ansible-dupwrap)
[![License](https://img.shields.io/github/license/otakup0pe/ansible-dupwrap)](https://github.com/otakup0pe/ansible-dupwrap/blob/master/LICENSE)

`dup`licity `wrap`per
--------------------

This Ansible role installs a simple wrapper around the
[duplicity](http://duplicity.nongnu.org/) backup tool. It supports
backing up to Amazon S3, local filesystem paths, or FTP servers. The
`dupwrap` tool supports multiple backup profiles on a single host,
backup and restore operations, and may be run as either the `root`
user to backup servers, or as another user to backup workstations.

## Requirements

[uv](https://docs.astral.sh/uv/) must be installed on the target
host. This role uses `uv run` to manage duplicity and its Python
dependencies via `pyproject.toml`, eliminating the need for
system-level pip or virtualenv management. The author recommends the
[ANXS.python](https://github.com/anxs/python) role, but you may use
whatever your heart desires to ensure python and uv are available.

## S3 Mode

This will upload the GPG encrypted backup to a specified S3
bucket. The IAM user associated with the provided API keys requires
both read/write permissions.

## Local Filesystem Mode

Backs up to a local filesystem path (e.g. USB drive, NFS mount,
secondary disk). Uses duplicity's `file://` backend. No credentials
required, making it suitable for CI testing and offline/DR scenarios.

## Variables

These are variables which have defaults. These values are selected to
make it easy to backup an entire server, just add source and
destination.

* `dupwrap_user` defaults to `root`
* `dupwrap_group` defaults to `root`
* `dupwrap_config_prefix` defaults to `/etc`
* `dupwrap_bin_prefix` defaults to `/usr/local/bin` which is
  sufficient for
* `dupwrap_cron` defaults to `false` - enable to setup a cronjob
* `dupwrap_cron_verbose` defaults to `false` but you can make this
  thing way more chatty than you could ever possibly really want
* `dupwrap_verify_cron` defaults to `false` and enables scheduled
  archive verification
* `dupwrap_verify_after_backup` defaults to `false` and runs
  verification immediately after each successful scheduled backup
* `dupwrap_verify_day` defaults to `1`, `dupwrap_verify_hour` to `4`,
  and `dupwrap_verify_weekday` / `dupwrap_verify_month` to `*`
* `dupwrap_verify_include` defaults to `[]`, meaning verification covers
  the whole source tree. See "Scoped verification" below
* `dupwrap_prune_minute` defaults to `0`, `dupwrap_prune_hour` to `2`,
  `dupwrap_prune_weekday` to `0`, and `dupwrap_prune_day` /
  `dupwrap_prune_month` to `*` -- weekly prune at 02:00 Sunday
* `dupwrap_backup_jitter_minutes` and `dupwrap_prune_jitter_minutes`
  both default to `0` (off). See "Jitter" below
* `dupwrap_n_full` defaults to `3` and controls how many full backups
  to keep
* `dupwrap_remove_older` defaults to `12` will remove backups older
  than the specified number of months
* `dupwrap_full_older` defaults to `30D` and determines how frequently
  to force full backups
* `dupwrap_metrics_state_path` defaults to `/var/lib/dupwrap/metrics`
  and holds configuration-derived metrics across reboots

Multiple backup profiles may be defined. They are all stored in a a
directory named `dupwrap` relative to the config prefix. The
`dupwrap_backups` variable is used to define backup profiles. This
variable contains a list of yaml objects, which may default to global
settings.

* `passphrase` (defaulting to `dupwrap_passphrase`) specifies the
  password use for encryption routines
* `aws_access_key` (defaulting to `dupwrap_aws_access_key`) is the AWS
  Access Key ID, needed for S3 backups
* `aws_secret_key` (`dupwrap_aws_secret_key`) is the AWS Secret Access
  Key, needed for S3 backups
* `bucket` (`dupwrap_bucket`) is the S3 URI to use, needed for S3 backups

For local filesystem backups, set destination to `local` and provide:

* `local_path` is the filesystem path to store backups in

### Scheduled prune

Prune runs weekly at 02:00 Sunday by default. Profiles may override
the schedule with `prune_minute`, `prune_hour`, `prune_day`,
`prune_month`, and `prune_weekday`. Leave enough time after backup;
duplicity will reject an overlapping prune with rc=23.

### Jitter

`backup_jitter_minutes` and `prune_jitter_minutes` spread profiles
across a deterministic window. Their global equivalents both default
to `0` (off). Jitter reduces simultaneous host load; use the prune
schedule to prevent a profile's prune from overlapping its own backup.

### Scheduled verification

Archive verification is opt-in per profile. Set `verify_cron: true` on
a profile, or set `dupwrap_verify_cron: true` globally. A profile may
override the global cadence with `verify_day`, `verify_weekday`,
`verify_month`, and `verify_hour`. Cron treats day-of-month and
weekday as an OR when both are restricted.

When metrics are enabled, successful verification updates
`dupwrap_status{task="verify"}` and `dupwrap_time{task="verify"}`.
Failures use the distinct `task="verify_error"` series. Verification-policy
metrics are stored under `dupwrap_metrics_state_path` and linked into the
node_exporter textfile directory. A tmpfiles rule recreates that link when the
runtime collector directory is rebuilt at boot.

### Scoped verification

`verify_include` limits verification to relative paths inside the
backup:

```yaml
dupwrap_backups:
  - name: documents
    directories:
      - /srv/documents
    verify_cron: true
    verify_include:
      - srv/documents/canary.txt
      - srv/documents/manifest.json
```

Each path is verified separately, so keep the sample small. Paths must
exist on the host; spaces and unicode are supported. An empty list
verifies the whole source tree.

Scoped verification proves that the selected files decrypt and match,
not that the whole archive is readable. It also applies to the verify
phase of `backup_verify`, but never narrows the backup itself.
Missing paths, empty comparisons, and unreadable verification summaries
fail the run.

`dupwrap_verify_scope_paths` reports the configured sample size.
`dupwrap_files_compared` and `dupwrap_files_differing` report the
results.

## `dupwrap` script

This script is the interface around `duplicity`. It is also what gets
called by `cron`, if using that.

### Options

These options change the default behaviour. Note that some actions
will require a profile specified.

* `-v` spits out a bunch of debugging information
* `-f` skips confirmation when removing things for ever
* `-c` specifies the directory where configuration files are
  stored. This defaults to whatever `dupwrap_config_prefix` is set to
* `-p` specifies a backup profile.
* `-t` specifies the time to restore from (duplicity time format)
* `-i` may be repeated to restrict `verify` or `list` to relative
  archive paths. It never narrows a backup

### Actions

* `backup` will kick off a backup. If no profile specified then every
  found backup will be run.
* `backup_verify` runs a backup and then verifies it against the live
  source; verification is skipped if backup fails
* `list` lists everything in the most recent backup. Each line is the
  entry's modification time followed by its path relative to the backup
  root, so anchor a `grep` on the path, not the line start. `-i path`
  (repeatable) prints only entries at or below that path, matching whole
  path components, reports a count per path on stderr, and exits 3 when
  any path has no entries:
  `dupwrap list -p general -i mnt/recipes -i mnt/cortex > /dev/null`
* `restore_file` will restore a specific file to the given location
  * `restore_file <file> <dest>` to restore most recent
* `restore` will restore an entire backup set to a destination
* `status` basic information on the backup set
* `verify` downloads, decrypts, and verifies a backup against the live
  source. `-i path` (repeatable) samples only those paths instead
* `prune` will remove old backups. If no profile is specified then
  every found backup will be purged.
* `clean` will clean up failed backup sets

### Ansible Restore Tasks

The role includes `tasks/restore.yml` for ansible-driven restores:

```yaml
- include_role:
    name: otakup0pe.dupwrap
    tasks_from: restore
  vars:
    dupwrap_restore: true
    dupwrap_restore_profile: "general"
    # dupwrap_restore_time: "2026-04-20"  # optional point-in-time
    # dupwrap_restore_directories:        # optional subset of profile dirs
    #   - /mnt/things
```

Restore may be human-initiated (gated behind `dupwrap_restore: false`)
or semi-automatic in a passive mode. This allows for humans to
manually restore things, and for backups to be restored on first-boot
when they are missing.

### Passive Auto-Restore Mode

Enable by setting in host or group vars:

```yaml
dupwrap_restore_if_missing: true
dupwrap_restore_profile: "general"
```

When `dupwrap_restore_if_missing` is `true`, the role's normal
converge (`tasks/main.yml`) includes `tasks/restore.yml` at the
end. For each directory in the profile:

- **Missing directory**: restored from backup.
- **Empty directory** (mount point exists but contains no files,
  including hidden files): restored from backup. This is the key case
  for post-mount storage hosts.
- **Directory with content**: skipped. Re-converge after a successful
  restore is a no-op, and populated directories are never clobbered.
- **Directory not found in archive**: warned, not failed.

Empty-directory detection uses `ansible.builtin.find` with `file_type:
any` and `hidden: true`, so dot-files are counted as content.

This mode is distinct from operator-initiated `dupwrap_restore`, which
remains explicit (`include_role` with `tasks_from: restore`). Both
variables gate the same restore tasks -- the assert requires at least
one of them to be true.

## Credential Script

The `cred_script` job variable specifies a script that is **sourced**
(not executed) before the backup runs. It is intended for dynamic
credential injection — the script should export `AWS_ACCESS_KEY_ID`
and `AWS_SECRET_ACCESS_KEY` for S3 destinations. Because the script is
sourced, exports propagate into the dupwrap process. The script must
use `return 1` (not `exit 1`) on failure to avoid killing the parent
process.

## Pre- and Post-Scripts

`pre_script` runs before `backup`, `backup_verify`, and `verify`.
A non-zero result blocks duplicity, exits with status 75, and publishes
an action-specific `task="<action>_blocked"` metric when metrics are
enabled. This keeps an unavailable source distinct from a backup or
archive-verification failure.

The swap helper (`dupwrap-swap-helper`) can be configured as
`dupwrap-swap-helper pre` and `dupwrap-swap-helper post` through the
`pre_script` and `post_script` variables.

## Testing

This role uses [Molecule](https://molecule.readthedocs.io/) with
Docker for integration testing across multiple distributions.

```bash
# Install dependencies
make .venv

# Run linters (yamllint, ansible-lint)
make lint

# Run full test suite (all distros)
make test

# Test a specific distro
make test-ubuntu2204
make test-ubuntu2404
make test-debian12
make test-debian13
```

CI runs automatically on push and pull requests via GitHub Actions.

## Note on AI Usage

This project has been developed with AI assistance. Contributions
making use of AI generated content are welcome, however they _must_ be
human reviewed prior to submission as pull requests, or issues. All
contributors must be able to fully explain and defend any AI generated
code, documentation, issues, or tests they submit. Contributions
making use of AI must have this explicitly declared in the pull
request or issue. This also applies to utilization of AI for reviewing
of pull requests.


# License

[MIT](https://github.com/otakup0pe/ansible-dupwrap/blob/master/LICENSE)

# Author

This Ansible role was created by [Jonathan Freedman](http://jonathanfreedman.bio/)
because he was tired of losing things to the inexorable decay of data.
