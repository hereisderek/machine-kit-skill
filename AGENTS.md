# AGENTS.md (machine-kit-skill)

Instructions for AI agents working **in this repository**. What the repo is for and how to install it: [README.md](README.md).

## This repository is public

Everything committed here is visible to the whole internet, forever (history included). Before every commit, read the diff for sensitive information. If anything might be sensitive, stop and ask Derek; do not commit it and do not "fix" it in a later commit (history keeps it).

Never commit: passwords, tokens, API keys, private keys, session cookies, recovery codes; personal email addresses, phone numbers, home address, anything about other people; public IP addresses; screenshots or logs that contain any of those.

Already here on purpose (public or low risk): private LAN addresses (`172.16.x.x`), LXC IDs and hostnames, Derek's public domains (`hereisderek.dpdns.org`, `derek.cloudns.ch`), his GitHub username, and ssh key *file names* (never key contents). If a new addition goes beyond that, ask first. Anything that must stay private belongs in the private `proxmox-services` repo or in a machine's own config, not here.

`.githooks/pre-commit` (enabled by `install.sh`) blocks obvious secrets and warns about emails and public IPs. It is a backstop, not a substitute for reading the diff.

## What each part is for

| Path | Purpose | Applies to |
|------|---------|------------|
| `rules/*.md` | Global rules, loaded into every agent session on every machine. Keep each file to one narrow topic and keep them short: they cost context in every session. | all machines |
| `skills/docker-hosts/` | Skill for the Docker and Podman LXCs (2028 / 2029): how to reach them, ports, data layout, Caddy paths. Machine setup, so it lives here, not in `derek-agent-skills`. | all machines |
| `machines/<profile>.md` | Facts that differ per machine; installed as `rules/99-machine.md`. Anything specific to one machine goes here and nowhere else. | one profile each |
| `snapshots/` | Local fallback snapshots for Home and Oracle Proxmox machine manifests (`SKILLS.md` and machine sheets). | all machines |
| `repos/` | Gitignored symlinks to local clones of the two PVE repos, made by `scripts/link-pve-repos.sh`. Never commit it; never edit the repos through it for kit changes. | this machine |
| `scripts/link-pve-repos.sh` | Finds the local clones and creates the `repos/` symlinks. Symlinks only; never clones or pulls. | all machines |
| `scripts/update-snapshots.sh` | Updates local snapshots from GitHub or local working copies. | all machines |
| `install.sh` | Compiles and links rules into this machine's agents; remembers the profile. Idempotent; never overwrites a real file. | per machine |
| `test.sh` | Sandboxed smoke test of `install.sh` and the hook. Run after changing either. | dev |
| `.githooks/pre-commit` | The public-repo guard above. | dev |

> **Proxmox Infrastructure Tiers:** Agents looking up cluster machines/ports must follow the 3 tiers (A: GitHub live private repo via `gh`/login -> B: Public HTTP endpoint -> C: Local snapshot in `snapshots/`). See `rules/proxmox-infrastructure.md`.

> **Scope split:** this repo holds facts about Derek's machines and servers (machine notes, Proxmox manifests, the `docker-hosts` skill) and the global always-loaded rules. Reusable, machine-independent skills and general agent behaviour (Android/KMP, worktree-workflow, release-cicd, markdown-converter, multi-agent orchestration including idle-agent cleanup, state-droid-remote-device) live in [hereisderek/derek-agent-skills](https://github.com/hereisderek/derek-agent-skills). `agent-kit` is retired; do not recreate it.

## Rules for changing it

- **Machine-specific facts go in `machines/<profile>.md`.** A shared rule must not name one machine's paths, package manager, or install commands; it says "see the machine notes".
- Profiles: `mac` (Derek's main Mac), `agent-lxc` (LXC 2026), `generic` (anything else; discovers its facts at runtime).
- A rule applies everywhere; if it only holds on some machines, it is a machine note instead.
- `rules/approvals.md` and `rules/worktrunk.md` must agree on pushing: a push needs the user's yes, and "commit and push" is that yes for that push.
- After changing `install.sh` or the hook: `./test.sh`. After changing a rule on a machine that uses the `AGENTS.md` blocks (Codex, Gemini, opencode, Pi): re-run `./install.sh`.
- Write plainly (see `rules/no-mannered-prose.md`).

## Committing and pushing

Follow `rules/approvals.md`: a push needs Derek's yes unless he asked you to commit and push. This repo is cloned on other machines (including the agent LXC, which pulls `main` on update): do not push a broken `install.sh`.
