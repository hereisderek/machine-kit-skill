# 5001 — github-runner

**Role:** Self-hosted GitHub Actions runner host with three runner instances (Android/Gradle/npm/Maven builds, a Homebrew tap repo, and the `awesome-zhuiju-free` fork availability check).

**Verified:** 2026-11-15 config over SSH. Ports not observed (container stopped); taken from the runbook.

| Field | Value |
|---|---|
| OS | Ubuntu 26.04 LTS per README, unprivileged LXC; not observed, container stopped |
| Resources | 4 cores, 6144 MB RAM, 2048 MB swap, rootfs 5 GB on `local-zfs` |
| Boot | onboot=1 (since 2026-11-24) |
| Runbook | [services/5001-github-runner/README.md](../../../services/5001-github-runner/README.md) |

## Network

- `eth0` on `vmbr0`, untagged; IPv6: SLAAC.

- The address is on the `172.16.5.x` range, which is inside the router's `/16` LAN.

## Ports

| Port | Proto | Service | Bound to | Scope | Notes |
|---|---|---|---|---|---|
| none | | | | | The runner polls GitHub outbound only (README) |
| 8787 | TCP | jit-broker webhook (`POST /webhook`, HMAC-checked) | all | LAN + via Caddy | public as `https://hooks.hereisderek.dpdns.org/github`; broker also polls outbound |
| 22 | TCP | sshd | unknown | LAN | not in the README (README says no inbound listening ports); not verified |

## Storage and mounts

| Mount | Backing | Flags | Purpose |
|---|---|---|---|
| `/` | `local-zfs:subvol-5001-disk-0`, 5 GB | | OS |
| `/home/runner` (`mp0`) | `ssd-zfs:subvol-5001-disk-0`, 20 GB | `noatime;lazytime`, `replicate=0` (no `backup` flag) | runner installs, `_work`, Gradle/npm/Maven caches |
| `/home/runner/actions-runner-andorid_app_mod/_diag` (`mp1`) | host `/mnt/cache/lxc-logs/5001-github-runner/andorid_app_mod` | `backup=0` | per-job diagnostic logs |
| `/mnt/sharedCache` (`mp3`) | host bind `/mnt/cache/sharedCache` | `backup=0` | build caches in `ci-runner/` (npm, m2, gradle caches/wrapper), symlinked from `/home/runner` |
| `/home/runner/actions-runner-homebrew-macapps/_diag` (`mp2`) | host `/mnt/cache/lxc-logs/5001-github-runner/homebrew-macapps` | `backup=0` | per-job diagnostic logs |

Default idmap (no `lxc.idmap`). The host log folders are owned by the host uid matching the `runner` user (container uid 1000), rotated by host `logrotate` (README).

## Settings

- Features: `nesting=1`. Tags: blank.
- Units: `github-runner-andorid_app_mod.service` and `github-runner-homebrew-macapps.service` (the `andorid` spelling is the registered repo name).
- Runner version 2.336.0 per README, registered against `hereisderek/andorid_app_mod` and `hereisderek/homebrew-macapps` (broker v2 flow).
- Provisioning: `/home/runner/spawn_runner.sh <NAME> <REPO_URL> <TOKEN>`; needs a fresh GitHub registration token each time. No token values recorded here.
- Runner config: `/home/runner/actions-runner-<NAME>/.runner` and `.credentials*` (secrets, not read).

## Dependencies

- Needs: GitHub (`github.com`, `broker.actions.githubusercontent.com`), package registries for builds.
- Used by: GitHub Actions workflows of the two repos.

## Operations

- Update: `scripts/update.sh` upgrades OS packages only and prints the manual `spawn_runner.sh` commands for re-registering; the runner binary also self-updates.
- Backup: `scripts/backup.sh` saves each instance's `.runner`, `.credentials`, `.credentials_rsaparams` and `spawn_runner.sh`. `/home/runner` has no `backup` flag in the conf.
- Logs: `_diag/*.log` under each runner (on host `/mnt/cache/lxc-logs/5001-github-runner/`); `scripts/clear-logs.sh`.
- See the [runbook](../../../services/5001-github-runner/README.md).

## Change log

| Date | Change |
|---|---|
| 2026-11-30 | Installed `gh` CLI (v2.106.0, to `/usr/local/bin`; apt has a pre-existing unrelated broken dep — `openjdk-21-jre`/`-headless` version mismatch — so used the binary tarball instead and left that apt issue alone) so `check-and-release.sh`-style jobs on `proxmox-jit` can call `gh`. Confirmed `python3-yaml` (module `yaml`) was already present. Used a live `workflow_dispatch` from `hereisderek/reverse-engineering` targeting `proxmox-jit`: webhook pickup was instant (`journalctl -u jit-broker`: `queued`→`start`→`cleaned` within ~20s), confirming the JIT pool runs a private repo's job end-to-end up to its submodule checkout needing a `GH_PAT`-equivalent secret (expected — that repo's `docs/ci-release.md` already called this out). |
| 2026-11-25 | `jit-broker.service` (multi-repo JIT runner pool, GitHub App `hereisderek-jit-runner`); webhook on 8787 behind Caddy `hooks.*/github`. See `services/5001-github-runner/jit-broker/README.md`. |
| 2026-11-24 | Third runner `awesome-zhuiju-free` (label `proxmox-nz`); Node 24 in `/usr/local`; `mp3` shared-cache bind and cache symlinks; onboot=1; `spawn_runner.sh` reworked and added to the repo (see runbook). |
| 2026-11-17 | Added Change log and Update history sections. |

## Update history

One dated line per app or OS update, including ones the host updater did. Log on `pve`: `/var/log/lxc-updater-cron.log`.

- none recorded (no `/opt/updater.sh`, so the host updater skips it).
