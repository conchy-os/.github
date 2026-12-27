<h1 align="center">Conchy OS</h1>
<p align="center"><strong>A scrolling Wayland desktop on Void Linux, built in Rust.</strong></p>
<p align="center">
  <a href="#try-conchy-os">Try Conchy OS</a> ·
  <a href="https://github.com/conchy-os/conchy-os">Русский</a> ·
  <a href="https://github.com/conchy-os/conchy-os/blob/main/ROADMAP.md">Roadmap</a> ·
  <a href="https://github.com/conchy-os/conchy-os/issues">Report a bug</a>
</p>

![Conchy Shell’s wallpaper picker over Beacon, a lighthouse above a breaking wave](https://raw.githubusercontent.com/conchy-os/conchy-shell/main/docs/media/wallpapers.jpg)

Open a folder in **Files**, then open a photo in **View**. The photo gets its own column. Scroll sideways to see it at full width, then scroll back to the same folder and selection. Move up or down for another workspace.

![Scrolling from the Files disk map to an illustration of two koi in View and back](https://raw.githubusercontent.com/conchy-os/conchy-wm/main/docs/media/scroll.gif)

### One menu for apps and settings

Type an app name to launch it, or type `;` to browse commands. Choose a background with `;wp`, change a shortcut with `;cfg` or check for updates with `;pkg`. The desktop shares a palette across the shell, native apps and an optional Firefox extension.

| [Sketch in Draw](https://github.com/conchy-os/conchy-draw) | [Annotate with Shot](https://github.com/conchy-os/conchy-shot) |
| --- | --- |
| [![Editing a diagram on the Draw canvas](https://raw.githubusercontent.com/conchy-os/conchy-draw/main/docs/media/draw.jpg)](https://github.com/conchy-os/conchy-draw) | [![Adding numbered steps to the same diagram in Shot](https://raw.githubusercontent.com/conchy-os/conchy-shot/main/docs/media/annotate.jpg)](https://github.com/conchy-os/conchy-shot) |

## Try Conchy OS

Conchy OS is a rolling distribution for **x86_64** based on Void Linux **glibc**, runit and XBPS. Builds are dated. Check [Releases](https://github.com/conchy-os/conchy-os/releases) for an ISO and its matching checksum. If no image is available, use the local build below.

<details>
<summary><strong>Build an image and boot it in QEMU</strong></summary>

On Linux, use a dedicated directory with Git, Docker, loop devices, QEMU, KVM and OVMF available. The [builder](https://github.com/conchy-os/conchy-os/blob/main/scripts/build-iso.sh) runs a privileged Void container with the parent directory mounted.

```sh
mkdir conchy-build && cd conchy-build
git clone --depth 1 https://github.com/conchy-os/conchy-os.git
git clone --depth 1 --filter=blob:none --sparse https://github.com/conchy-os/conchy-packages.git
git -C conchy-packages sparse-checkout set keys
cd conchy-os
./scripts/build-iso.sh --docker --key ../conchy-packages/keys/fa:cb:fa:60:8a:f7:1a:41:91:e1:98:d2:cc:ec:a9:ef.plist
(cd out && sha256sum -c conchy-*.iso.sha256)
./scripts/run-vm.sh --no-disk --gpu soft out/conchy-*.iso
```

Choose **Try Conchy OS Live (Just Try)** in the boot menu. The command above attaches no virtual hard disk. If you already have the ISO, clone the distribution repository and pass its [VM script](https://github.com/conchy-os/conchy-os/blob/main/scripts/run-vm.sh) the path to your image.

</details>

To try just the compositor in a window, follow the [Conchy WM build guide](https://github.com/conchy-os/conchy-wm#build).

## Explore the projects

| Area | Repositories |
| --- | --- |
| Desktop | [WM](https://github.com/conchy-os/conchy-wm) · [Shell](https://github.com/conchy-os/conchy-shell) · [Wallpaper](https://github.com/conchy-os/conchy-wallpaper) · [Smithay fork](https://github.com/conchy-os/smithay) |
| Login and session | [Greet](https://github.com/conchy-os/conchy-greet) · [Session](https://github.com/conchy-os/conchy-session) · [Lock](https://github.com/conchy-os/conchy-lock) · [Idle](https://github.com/conchy-os/conchy-idle) |
| Desktop services | [KDL configuration](https://github.com/conchy-os/conchy-config) · [XDG portal](https://github.com/conchy-os/conchy-portal) · [Battery limits](https://github.com/conchy-os/conchy-battery) |
| Apps and media | [Files](https://github.com/conchy-os/conchy-files) · [View](https://github.com/conchy-os/conchy-view) · [Draw](https://github.com/conchy-os/conchy-draw) · [Play](https://github.com/conchy-os/conchy-play) · [rpv fork](https://github.com/conchy-os/rpv) |
| Capture and presentations | [Shot](https://github.com/conchy-os/conchy-shot) · [Rec](https://github.com/conchy-os/conchy-rec) · [Present](https://github.com/conchy-os/conchy-present) |
| Integrations | [Firefox](https://github.com/conchy-os/conchy-firefox) · [Windows apps](https://github.com/conchy-os/conchy-winrun) · [VPNx](https://github.com/conchy-os/conchy-vpnx) · [Routing rules](https://github.com/conchy-os/conchy-vpnx-rules) |
| Installation | [Distribution](https://github.com/conchy-os/conchy-os) · [Installer](https://github.com/conchy-os/conchy-install) · [System state](https://github.com/conchy-os/conchy-system) · [Snapshot boot](https://github.com/conchy-os/conchy-snap-boot) |
| Updates | [Package recipes](https://github.com/conchy-os/conchy-packages) · [Update manager](https://github.com/conchy-os/conchy-pkg) |
| Development | [Doctor](https://github.com/conchy-os/conchy-doctor) · [Local builds](https://github.com/conchy-os/conchy-dev) · [Agent skill](https://github.com/conchy-os/conchy-skill) · [Organization profile](https://github.com/conchy-os/.github) |

For a useful bug report, include the steps to reproduce it, the build date and whether you used a VM, a live image or an installed system. [Conchy Doctor](https://github.com/conchy-os/conchy-doctor) can collect diagnostics. Review the report before sharing it.
