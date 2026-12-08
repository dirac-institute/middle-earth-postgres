# Deploying Middle-earth PostgreSQL to a DiRAC VM

Target: stock Rocky 10 VM on UW DiRAC infrastructure, with a `/data`
partition, the service's `/service/shire` NFS share mounted, and IT's
`/root/VM.set` naming the service account.

**New VM?** It needs `postgres/hosts/<hostname>.conf` (the short hostname, e.g.
`mpg`) in the repo first; `init.sh` stops if it's missing. See
[Per-host configuration](#per-host-configuration).

```bash
git clone <this repo> /root/middle-earth-postgres
cd /root/middle-earth-postgres
sudo ./init.sh
podman compose up -d --build
```

Restoring onto a new VM after losing the old one? Run `./restore.sh` between
`init.sh` and `podman compose up` -- see `BACKUP.md`.

Then verify:

```bash
podman ps                       # pg-db (healthy), pg-backup, pg-monitor and pg-service-vm, all Up
podman logs pg-db | grep sync-roles
#   sync-roles: roles postgres, owner, readwrite, readonly, replication are in sync ...
podman logs pg-backup | grep scheduler
#   scheduler: ... full backup complete / next backup in ...
```

and from another machine:

```bash
psql "host=$(hostname -f) user=readonly dbname=postgres" -c 'select 1'
curl -s http://$(hostname -f):9187/metrics | grep -E '^pg_up|probe_success'
#   pg_up 1 / pgmon_backup_probe_success 1
curl -s http://$(hostname -f):9110/metrics | grep -E 'load1 |filesystem_size'
```

**New VM?** The gadget monitor only polls VMs listed in its own repo: open a
pull request there to add this one (see `MONITORING.md`, "Registering a VM
with the gadget monitor").

## Updating

After pulling changes to the repo (or editing `postgresql.conf`, this host's
`postgres/hosts/<hostname>.conf`, `pg_hba.conf`, `pgbackrest.conf`, or the
scripts, which are all baked into the image):

```bash
podman compose up -d --build --force-recreate
```

`--force-recreate` matters: podman-compose rebuilds the image on `--build`
but keeps running the old containers unless told to recreate them.

### Minor-version updates

PostgreSQL ships a minor release (18.6 -> 18.7) roughly quarterly, and out
of band for serious security fixes; they are listed at
<https://www.postgresql.org/support/security/>. The `FROM` tag in
`Dockerfile` pins the exact minor version, so an update is a one-line change
to that tag, merged like any other change, then on each VM:

```bash
git pull
podman compose up -d --build --force-recreate
podman exec pg-db psql -U postgres -tAc 'SHOW server_version'
```

A minor update needs no `pg_upgrade` or dump/restore: the data directory and
the pgBackRest repository carry over unchanged, and old backups remain
restorable with the new image. The restart is a few seconds of downtime.

Before merging, read the "Migration to Version 18.x" section of the release
notes (<https://www.postgresql.org/docs/release/>). It sometimes asks for
follow-up work after the restart -- typically `REINDEX` of indexes hit by a
fixed bug, or rebuilding C-language extensions -- which only the person who
knows the databases on that VM can judge. (Its advice about "incremental
backups" refers to PostgreSQL's own `pg_basebackup --incremental`, not
pgBackRest's incrementals, which are unaffected.)

## What each piece does

| File | Role |
|---|---|
| `/root/VM.set` (not in the repo) | Written by IT when the VM is provisioned. The source of truth for the service account name, uid, and gid. |
| `init.sh` | Host-level only: checks the service account against `VM.set`, finds this host's PostgreSQL config, sizes `/dev/shm` from RAM, installs podman + podman-compose and the PostgreSQL 18 client (`postgresql18`: psql, pg_dump, ...), enables `podman-restart.service` and makes it wait for NFS mounts at boot, opens 5432 and 9187 in firewalld, creates `/data/postgres` and the `/service/shire` directories, generates missing password files, writes `.env`, reserves huge pages for PostgreSQL's shared memory. Idempotent; never deletes or overwrites anything. |
| `Dockerfile` | `postgres:18.x` (exact minor version pinned) + pgBackRest, the service user, and the config/scripts below. One image for both containers. |
| `compose.yaml` | Four services: `db` (PostgreSQL), `backup` (pgBackRest scheduler), `monitor` (PostgreSQL metrics endpoint) and `monitoring` (the VM's CPU, memory and disks). |
| `postgres/postgresql.conf` | Server configuration shared by every host: defaults, then the host file, then the settings the framework depends on (listen on 5432, WAL archiving to pgBackRest, `pg_stat_statements`). |
| `postgres/hosts/<hostname>.conf` | Per-host settings (memory sizing), one file per VM, named by short hostname. |
| `postgres/pg_hba.conf` | Client authentication: SCRAM passwords for all network logins; replication only for the `replication` role. |
| `postgres/start.sh` | db entrypoint: checks the password files, starts the role sync, hands off to the stock postgres entrypoint. |
| `postgres/sync-roles.sh` | Creates the five roles if missing and sets their passwords from the secrets files. Never drops anything. |
| `backup/pgbackrest.conf` | Backup repository location, retention, compression, async archiving. |
| `backup/scheduler.sh` | backup entrypoint: nightly backups, weekly verify, monthly restore test. |
| `backup/restore-test.sh` | Restores the latest backup to scratch space, replays WAL, checks every database, cleans up. |
| `systemd/podman-restart.service.d/` | systemd drop-in that `init.sh` copies to `/etc/systemd/system/`, so the containers start only after the NFS mounts (see [Boot order](#boot-order)). |
| `restore.sh` | Disaster recovery: rebuilds `/data/postgres` from the backup repository. |
| `monitor/exporter.py`, `monitor/metrics.sql` | Metrics endpoint on port 9187 for the gadget monitor; see `MONITORING.md`. |
| `monitor/custom/` | Deployment-specific metric queries (empty in the template). |
| `monitoring/` | The gadget monitor's service VM monitor, copied unchanged from its repo: the VM's CPU, memory, disks and load on port 9110. See `MONITORING.md`. |

## Architecture

```
            network :5432 (firewalld: service "postgresql")
                         │
   ┌─────────────────────▼──────────────┐      ┌──────────────────────────────┐
   │ pg-db   (host network)             │      │ pg-backup   (no network)     │
   │   postgres 18                      │      │   scheduler.sh → pgbackrest  │
   │   archive_command → pgbackrest ────┼──┐   │     backup / verify /        │
   │                                    │  │   │     restore-test             │
   │   unix socket ◄────────────────────┼──┼───┤   (via shared socket volume) │
   └──────┬─────────────────────────────┘  │   └──────┬──────────────┬────────┘
          │ rw                             │          │ ro           │
   /data/postgres  ◄───────────────────────┼──────────┘              │
          (VM disk)                        ▼                         ▼
                              /service/shire/backups   /service/shire/restore-scratch
                                    (NFS, off-VM)
```

Not drawn: `pg-monitor` (host network, port 9187) reads PostgreSQL over the
same shared socket and the backup repository read-only, and serves metrics
for the gadget monitor; `pg-service-vm` (published port 9110) reads the VM's
`/proc` and its local filesystems read-only, for the same (see
`MONITORING.md`).

## Design choices

**Stock image, minimal additions.** The image is the official `postgres:18.x`
plus the pgBackRest package. The stock entrypoint handles first-time
`initdb`; it only does so when the data directory has no `PG_VERSION`, so an
existing cluster is never re-initialized.

**Host networking.** PostgreSQL listens directly on the VM's port 5432 and
firewalld decides who can reach it. With a published port instead, podman's
netavark DNATs the traffic and firewalld accepts DNAT'd connections
regardless of zone rules -- the firewall would not actually apply.

**An init process as PID 1** (`init: true`). pgBackRest's async archiver
detaches background processes. Without an init they are reparented to
PostgreSQL, which treats an unknown child exiting non-zero as a crashed
backend and restarts the whole server.

**No databases in the repo.** The framework is agnostic to which databases
exist. Roles are cluster-wide and use PostgreSQL's predefined
`pg_read_all_data` / `pg_write_all_data` roles, so new databases are covered
automatically with no grants to maintain.

**Passwords are files, files are authoritative.** See `SECRETS.md`.

**Backups off the VM, verified by restoring.** See `BACKUP.md`.

**Guards against data loss.** The `/data/postgres` bind source is created by
`init.sh` only after checking `/data` is a mount point; if the partition is
ever missing, the container fails to start instead of initializing an empty
cluster on the root disk. `init.sh` never deletes, overwrites, or recursively
chowns. `restore.sh` refuses to run with the db up or the data directory
non-empty, and pgBackRest itself refuses to restore over files (no `delta`)
or to archive into a repository that belongs to a different cluster.

## Service identity and `.env`

IT leaves `/root/VM.set` on every VM, in tcsh syntax:

```
set VM=mpg
set VMUSER=astro-mpg
set VMUID=1734831
set VMGID=2121734831
```

`init.sh` reads `VMUSER`, `VMUID` and `VMGID` (it parses the file and never
runs it), checks the account exists on the VM with exactly those ids, and
writes them to `.env` as `SVC_USER`, `SVC_UID`, `SVC_GID`. The image is built
with a matching user and every container runs as that uid.

`.env` is gitignored and derived: `init.sh` rewrites it on every run, from
`VM.set`, the short hostname (`PG_HOSTNAME`) and the VM's RAM
(`PG_SHM_SIZE`). Re-run `init.sh` rather than editing it.

## Per-host configuration

PostgreSQL settings come from two files, both baked into the image:

- `postgres/postgresql.conf`, shared by every host.
- `postgres/hosts/<hostname>.conf`, for this VM only. `<hostname>` is
  `hostname -s`, lowercased: `mpg`, not `mpg.astro.washington.edu`.
  `init.sh` puts it in `.env` and the build copies that file to
  `/etc/postgresql/host.conf`.

`postgresql.conf` includes the host file partway through. When a setting
appears twice the later one wins, so:

1. **Defaults** come first; the host file can override any of them.
2. **The host file** (memory sizing today).
3. **Framework settings** come after the include, so a host file can't change
   them by accident: listening and `pg_hba.conf`, WAL archiving to pgBackRest,
   `shared_preload_libraries` (for monitoring), and `allow_alter_system = off`.

`ALTER SYSTEM` is turned off because it writes `postgresql.auto.conf`, which
PostgreSQL reads after both files and which would silently override the repo.
Change the files and redeploy instead.

To check where a running setting came from:

```bash
podman exec pg-db psql -U postgres -c \
  "select name, setting, sourcefile from pg_settings where name = 'work_mem'"
```

**Adding a host:** copy an existing file to `postgres/hosts/<hostname>.conf`,
size the memory settings for that VM, and commit it. Without it, `init.sh`
stops with an error, and so would the image build and PostgreSQL itself.

## VM infrastructure context

- **podman-compose** (from EPEL, installed by `init.sh`) is the compose
  frontend behind `podman compose`.
- **postgresql18** (from AppStream, installed by `init.sh`) puts the
  PostgreSQL 18 client tools (`psql`, `pg_dump`, `pg_isready`, ...) on the
  host, so you can connect without `podman exec`. It conflicts with other
  PostgreSQL client packages; if one is already installed, `init.sh` warns
  and leaves it alone.
- **podman-restart.service** must be enabled for `restart: unless-stopped`
  to survive a reboot. `init.sh` enables it, and makes it wait for the VM's
  NFS mounts (see [Boot order](#boot-order)).
- **firewalld**: `init.sh` adds the `postgresql` service (5432/tcp) and the
  metrics endpoint (9187/tcp) to the default zone. To restrict which networks can connect, replace that with a
  rich rule or a zone with `--add-source` ranges. The service VM monitor's
  port 9110 is published by podman rather than opened in firewalld, so these
  rules don't apply to it (see `MONITORING.md`).
- **`/service/shire`** is NFS exported with `root_squash`: root on the VM is
  `nobody` there. Anything that touches it runs as the service account.
- **SELinux** is configured by IT. If it is enforcing, the bind mounts may
  need relabeling (`:Z`) and NFS access may need the `virt_use_nfs` boolean.

## Boot order

At boot, `podman-restart.service` starts the containers. By default it waits
only for the network, not for NFS. All three of `pg-db`, `pg-backup` and
`pg-monitor` bind-mount paths on `/service/shire`; if a container starts
before the share is mounted it fails, which fails the whole unit, and nothing
retries it. This has happened on middle-earth-gpu and middle-earth-lsdb.

So `init.sh` copies the drop-in
`systemd/podman-restart.service.d/10-wait-for-network-mounts.conf` from this
repo to `/etc/systemd/system/podman-restart.service.d/`, and stops if
`systemctl show -p After podman-restart.service` doesn't then list
`remote-fs.target`. That target is reached once every network mount in
`/etc/fstab` is mounted, so it covers `/service/shire` and any other share
without listing them. It is `Wants=`, not `Requires=`: if a mount fails,
podman still tries to start the containers, as it would without the drop-in.
To change it, edit the file in the repo and re-run `init.sh`.

systemd leaves `nofail` and `noauto` fstab entries out of `remote-fs.target`,
and doesn't know about shares mounted by autofs or by hand, so boot won't wait
for those.

After a reboot, check that the containers are back (`podman ps`) and that the
journal has the mounts before podman:

```bash
journalctl -b -u service-shire.mount -u remote-fs.target -u podman-restart.service
#   Mounted service-shire.mount ...
#   Reached target remote-fs.target ...
#   Starting podman-restart.service ...      <- must come after both lines above
```

If containers are missing after a boot, `systemctl status podman-restart.service`
and `journalctl -b -u podman-restart` show what failed.

## Sizing

Memory is sized per VM in `postgres/hosts/<hostname>.conf` (for mpg, 8 cores
and ~48 GB RAM: `shared_buffers = 12GB`, `effective_cache_size = 36GB`). The db
container's `/dev/shm`, which parallel queries use, is allowed all of the
VM's RAM (`init.sh` sets `PG_SHM_SIZE` from `/proc/meminfo`): it uses memory
only while in use, and PostgreSQL's own settings are what limit memory.

**Huge pages.** `init.sh` builds the image, asks a throwaway server for
`shared_memory_size_in_huge_pages` under the real config, and reserves that
many in `/etc/sysctl.d/90-postgres-hugepages.conf` (6314 x 2 MB on mpg).
PostgreSQL uses them with the default `huge_pages = try`, so it still starts
without them, just with normal pages. Reserved pages are RAM nothing else can
use, so **re-run `init.sh` after changing memory settings** in the host file
(or `max_connections`), then recreate the db container. To check:

```bash
podman exec pg-db psql -U postgres -Atc "show huge_pages_status"   # on
grep HugePages_ /proc/meminfo
```
`/data` needs room for the database plus WAL that piles up if
`/service/shire` is unreachable (WAL is kept until it has been archived).
