# Welcome to Conchy OS 🐚

> **An opinionated, minimal, scrolling-first Linux distribution and Desktop Environment built on Void Linux (`glibc`).**

Conchy OS is designed from the ground up for modern hardware, high-DPI/OLED HDR displays, and keyboard-first workflows. It pairs the simplicity and raw speed of Void Linux with a cohesive Wayland desktop environment written in Rust (without GTK or Qt in first-party components), delivered as a **continuous rolling release with no version numbers**.

---

## ⚡ Core Philosophy

- **Scrolling-First (Horizontal Columns):** An infinite horizontal ribbon of columns via `conchy-wm`. No clunky stacking clutter, just natural keyboard-first navigation.
- **Wayland & Rust Native:** Core desktop components are written in Rust (no GTK or Qt in Conchy OS code) and speak Wayland natively, following a single-purpose UNIX-style architecture with unified KDL configuration (`conchy-config`).
- **Void Linux Foundation & Rolling Delivery:** Systemd-free (`runit`), **`glibc`-only** (for Steam, NVIDIA, and Proton compatibility), lightweight `xbps` package management, and continuous rolling delivery with no version numbers (`YYYYMMDD` package versions and date-stamped live ISOs). Arch Linux compatibility (`PKGBUILD`s) is planned as a secondary target.
- **Modern Hardware & HDR Out-of-the-Box:**
  - True HDR & wide color gamut (`wp_color_management_v1`, `frog_color_management_v1`, BT.2020 / scRGB) tuned for modern OLED panels.
  - Low-latency gaming via `wp_tearing_control_v1` (async page flips) and direct scanout.
  - Stutter-free rendering on Intel Xe, AMD, and Nvidia via `linux-drm-syncobj-v1` (Explicit Sync).

---

## 🗺️ Planned OS & Distribution Features

The following system-level features are **planned** on the [Conchy OS Roadmap](https://github.com/conchy-os/conchy-os/blob/main/docs/roadmap.html) and are not shipped yet:

- **Btrfs + Automated Snapper Snapshots *(Planned)*:** Default Btrfs subvolume layout with automated Snapper pre/post update snapshots and a `;snap` rollback interface in `conchy-shell` (roadmap `4.1.1`–`4.1.4`).
- **Limine Bootloader with Snapshot Boot *(Planned)*:** Fast UEFI booting via Limine with direct boot support from Btrfs snapshots (roadmap `3.5.1`, `4.1.3`).
- **LUKS2 + TPM2 + Secure Boot *(Planned)*:** Optional LUKS2 full-disk encryption in the planned installer (`conchy-install`, roadmap `3.5.1`), with TPM2 automatic unlock and Secure Boot tracked for a later milestone (roadmap `3.5.3`).
- **AI Assistant Skill *(Planned)*:** System knowledge and per-device hardware facts packaged as an open Agent Skill (`conchy-skill`, roadmap `8.1.1`–`8.1.3`) usable from any coding/CLI agent (Claude Code, Codex, Gemini CLI, etc.) rather than a custom AI wrapper.

---

## 📂 Ecosystem Repositories

| Repository | Purpose | Language |
| :--- | :--- | :--- |
| [**`conchy-wm`**](https://github.com/conchy-os/conchy-wm) | Scrolling-tiling Wayland compositor (Niri fork with HDR, tearing, explicit sync, and native minimizing) | Rust |
| [**`smithay`**](https://github.com/conchy-os/smithay) | Upstream engine fork powering Conchy with DRM atomic colorop & connector HDR pipelines | Rust |
| [**`conchy-session`**](https://github.com/conchy-os/conchy-session) | Lightweight session orchestrator & process supervisor replacing `systemd --user` on Void | Rust |
| [**`conchy-shell`**](https://github.com/conchy-os/conchy-shell) | GPUI-accelerated desktop shell, status bar, dock, OSD, launcher, and quick settings | Rust |
| [**`conchy-config`**](https://github.com/conchy-os/conchy-config) | Unified reactive KDL configuration subsystem, D-Bus daemon (`org.conchy.Config`), library, and CLI | Rust |
| [**`conchy-files`**](https://github.com/conchy-os/conchy-files) | Fast GPUI file manager with UDisks2 device management and disk space treemap analysis | Rust |
| [**`conchy-shot`**](https://github.com/conchy-os/conchy-shot) | Wayland screenshot and annotation tool with unified multi-monitor canvas | Rust |
| [**`conchy-portal`**](https://github.com/conchy-os/conchy-portal) | Native `xdg-desktop-portal` backend (`org.freedesktop.impl.portal.desktop.conchy`), no GTK/Qt | Rust |
| [**`conchy-lock`**](https://github.com/conchy-os/conchy-lock) | Lightweight `ext-session-lock-v1` screen locker with PAM authentication (`tiny-skia` + `cosmic-text`) | Rust |
| [**`conchy-vpnx`**](https://github.com/conchy-os/conchy-vpnx) | Mihomo-based VPN/proxy daemon (`org.conchy.Vpnx`) and CLI with D-Bus integration | Rust |
| [**`conchy-packages`**](https://github.com/conchy-os/conchy-packages) | Official Void Linux `xbps-src` templates (primary) and planned Arch `PKGBUILD`s (rolling `YYYYMMDD`) | Shell / Packaging |
| [**`conchy-os`**](https://github.com/conchy-os/conchy-os) | Main distribution repository, roadmap, architecture docs, dev launch scripts, and planned ISO/installer tooling | Shell / Docs |
| [**`.github`**](https://github.com/conchy-os/.github) | Organization profile, shared contributor/agent rules, and community health files | Markdown |

---

*Crafted with passion for pure, distraction-free computing.*
