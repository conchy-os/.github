# AGENTS.md — Conchy OS (`.github`)

Shared instructions and repository-specific guidance for contributors and AI agents working in `conchy-os/.github`.

---

## 1. Shared Conchy OS Rules

These rules apply across all `conchy-os` repositories:

1. **Rolling release, no version numbers:** Conchy OS has no semantic release numbers. Packages use rolling date-based versioning (`YYYYMMDD`, `YYYYMMDD.1` for a second release the same day, `revision` for packaging-only rebuilds), and ISOs are named by date. Do not introduce versioned release numbers or `vX.Y.Z` release claims.
2. **Fresh install equals updated system:** Changes merged to `main` must reach existing systems via normal updates (`conchy-update` / `xbps-install -Su`), relying on layered KDL defaults (`/usr/share/conchy/defaults/*.kdl` + `~/.config/conchy/*.kdl`), declarative system state, and idempotent migrations.
3. **Void Linux first, Arch second (`glibc` only):** The primary target is Void Linux (`runit`, `xbps`, `glibc` only — no `musl` builds because Steam, NVIDIA, and Proton require `glibc`). Arch Linux compatibility is a secondary goal.
4. **First-party code in Rust only:** Write all Conchy OS components in Rust without GTK or Qt. Follow "one utility = one task" (composable UNIX tools). External CLI dependencies are allowed only as deliberate architectural choices.
5. **Single branch `main`:** Only `main` lives on GitHub in every repository. Delete short-lived PR/topic branches immediately after merging into `main`.
6. **Code quality & comment style (Rust repos):**
   - Run `cargo fmt --check`, `cargo clippy --all-targets` (no new warnings), and `cargo test` in Rust repositories.
   - Match the existing comment/docstring language of each repository (for example, English in `conchy-shell`, Russian in `conchy-files`) and preserve unrelated comments.
7. **Roadmap workflow:**
   - Tasks are tracked by ID (for example `0.2.2`, `1.2.1`) in `conchy-os/ROADMAP.md` and `conchy-os/roadmap.json` (and `conchy-os/docs/roadmap.html` `<script id="roadmap-data">` before `0.2.3` completes).
   - Before starting a task, check its `depends` and any referenced `decisions[]` (`affects`). If a dependency is incomplete or a required decision is unresolved, stop and ask the user.
   - Read `AGENTS.md` in every repository touched by the task.
   - Verify every item in `done_when` and report concrete verification results.
   - When finishing a roadmap task, update its `status` in `conchy-os/roadmap.json` in the same PR/change, and follow the developer workflow skill [`../conchy-os/.agents/skills/conchy-dev/SKILL.md`](../conchy-os/.agents/skills/conchy-dev/SKILL.md).

---

## 2. Mandatory Safety Rules

- **Never touch the user's live desktop session:** Do not restart, reload, or kill the running compositor, shell, or portal daemons (no `hyprctl reload`, no `conchy-wm`/`conchy-shell` restarts, no starting daemons on the host user D-Bus session).
- **Never use `pkill -f` with a pattern that matches your own command line.**
- **Sandbox `XDG_*` paths carefully:** Only override `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, or `XDG_STATE_HOME` inside isolated temporary directories (e.g. `mktemp -d`). Remember the `dconf`/`gsettings` trap: `dconf` ignores simple XDG overrides if it talks to the live session D-Bus/dconf daemon.
- **Never load or install untrusted binaries or host artifacts:** Do not load unverified `.so` libraries or install untested files, packages, or hooks onto the host `/`.
- **Stay within scope:** Only modify files in the repository assigned to your task; never alter unrelated sibling repositories or `~/.config` / `~/.local`.

---

## 3. Repository-Specific Info (`.github`)

- **Purpose:** Organization profile and community health repository (`https://github.com/conchy-os/.github`). `profile/README.md` renders on the `https://github.com/conchy-os` GitHub organization landing page.
- **No Rust code:** This repository contains documentation/Markdown (and optionally organization-wide GitHub metadata/workflows). `cargo fmt`, `cargo clippy`, and `cargo test` do not apply here.
- **Symlink convention:** `CLAUDE.md` must remain a relative symlink to `AGENTS.md` (`CLAUDE.md -> AGENTS.md`) so instructions are maintained in a single file.
- **Verification checklist for edits in `.github`:**
  - Verify every repository link in `profile/README.md` points to an active `https://github.com/conchy-os/<repo>` repository (never stale names such as `conchy-wm-session`, `conchy-wm-shell`, `conchy-wm-packages`, or `conchy-wm-os`).
  - Ensure `profile/README.md` lists all active ecosystem repositories (`conchy-wm`, `smithay`, `conchy-session`, `conchy-shell`, `conchy-config`, `conchy-files`, `conchy-shot`, `conchy-portal`, `conchy-lock`, `conchy-vpnx`, `conchy-packages`, `conchy-os`, `.github`).
  - Ensure unshipped distribution features (Snapper snapshots, Limine snapshot boot, LUKS2+TPM2+Secure Boot, AI Agent Skill) are clearly marked as **planned** rather than already shipped, and reflect the **rolling release** model (no version numbers).
  - Verify `git status` and `git diff` cleanly before finishing.
