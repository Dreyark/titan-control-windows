# Titan Control

A **Windows and Linux** app for the **Titan Army P275MV PLUS** monitor. It changes the monitor's own settings over
DDC/CI, the same settings as the on-screen menu (OSD): picture modes, local dimming, HDR, game overlays, PIP, LED
lighting and more. Nothing is emulated in software.

Built with Rust, GTK 4 and libadwaita. It is not affiliated with Titan Army.

> ## About this version
>
> This is an independent version, maintained separately by [Dreyark](https://github.com/Dreyark), of [mkarenko/titan-control](https://github.com/mkarenko/titan-control),
> the original Linux app by **mkarenko** (MIT license; the original copyright notice is kept in [LICENSE](LICENSE)).
> It adds **Windows 10/11 support** (DDC/CI through the Windows Monitor Configuration API), two monitors in one window,
> a tray and a Windows installer; see [docs/windows-port.md](docs/windows-port.md) and the
> [CHANGELOG](CHANGELOG.md). It is a separate project: changes here are not sent to the original repository, and
> the original author is not responsible for them. The protocol work, the monitor documentation and the Linux
> version are his.
>
> **Linux:** the Linux code was moved and adapted for the shared core but could not be compiled while the port was
> written. If you use Linux, the [original](https://github.com/mkarenko/titan-control) is the tested reference.

> ## ⚠️ Use at your own risk
>
> This software writes settings to your monitor over DDC/CI. A wrong write can change or lock features or, in the
> worst case, leave the monitor in a state that needs a factory reset or service. **The authors give no warranty
> (see the [MIT license](LICENSE)) and are not responsible for any damage.**

> ## 🤖 Developed with an LLM
>
> This repository was developed with the help of a large language model (LLM, Claude). The code, documentation and
> the protocol notes in `docs/` were written and revised with LLM assistance and checked against a real monitor by
> the authors (the original author on Linux, the Windows port on two P275MV PLUS monitors), but **they may still
> contain mistakes. Review the code before you trust it with your hardware.**

<p align="center"><img src="assets/p275mv_plus.png" width="320" alt="Titan Army P275MV PLUS"></p>

## Features

- **Overview:** the monitor with your wallpaper on its screen, resolution, refresh rate and scaling of the output,
  aspect ratio.
- **Picture mode:** all 15 modes (Standard, RTS, FPS, MOBA, Movie, Reading, Night, Eye Care, MacView, E-book, sRGB,
  AdobeRGB, DCI-P3, DyDs/ULL FPS, DyDs/LD) in their Default or Custom variant, and everything saved in a profile, in
  the order of the OSD:
  - _Basic:_ brightness, contrast, DCR, Low Blue Light, sharpness, gamma.
  - _Effects:_ HDR, Color Enhance, CR Enhance, Shadow Balance, Super Resolution, Night Vision, Dynamic OD.
  - _Backlight:_ local dimming, Halo Control, DyDs.
  - _Color:_ color temperature with User RGB gains, hue and saturation per color axis.
  - The Custom settings are read from the monitor's profile table, the same way the manufacturer's tool reads them.
- **Gaming:** Adaptive-Sync, Full Game (Wide / 25"), and the overlays: refresh rate counter, crosshair, stopwatch,
  game timer, magnifier, HawkEye Vision, break reminder.
- **Inputs and audio:**
  - input source, RGB output range, USB hub upstream port, volume and mute;
  - PIP/PBP with source, audio source, position, size, swap and reset.
- **Lighting:** rear LED on/off, mode, color, strength, front/rear colors, power LED brightness.
- **Monitor:**
  - OSD language, timeout, position and transparency;
  - OSD lock, button lock, break reminder;
  - power saving, USB power in sleep, Quick Boot, power off;
  - resets, model and usage time.
- **Desktop integration:**
  - The resolution, refresh rate and scaling of the monitor's output can be changed (KDE Plasma and COSMIC on
    Wayland).
  - Turning HDR on or off in the app does the same in the system (Windows, KDE Plasma). HDR that the monitor reports by
    itself, for example at the start, never changes the system.
  - The overview shows the monitor with your wallpaper (KDE Plasma).
- **Tray menu:** up to 5 favorite picture modes (star next to the mode) and 5 favorite settings. Hold Ctrl (or the
  key chosen in Preferences) to show the stars next to the settings.
- **Stays in sync with the OSD:** changes made with the monitor's buttons appear in the app within a few seconds.
- English and Polish, light and dark theme, autostart (optionally minimized to the tray), narrow-window layout.

The protocol, every VCP code and the tools used to find them are documented in
[docs/p275mv_plus.md](docs/p275mv_plus.md).

## Requirements

- **Windows 10 or 11 (x64):** nothing to install besides the app itself, see [Windows](#windows-10-and-11-x64).
- **Linux:** access to the monitor's I2C bus (`i2c-dev`).
- To build: GTK ≥ 4.14, libadwaita ≥ 1.7, `blueprint-compiler` (on Windows the committed `src/ui/window.ui` is
  used when it cannot be started), Rust ≥ 1.88.
- Optional:
  - `kscreen-doctor` (KDE Plasma) or `cosmic-randr` (COSMIC) for the display mode, HDR and wallpaper features;
  - a tray that supports StatusNotifierItem (on GNOME: the AppIndicator extension).

Tested with a P275MV PLUS (Enhanced) connected over DisplayPort to an AMD GPU, on KDE Plasma 6 (Wayland).

## Installation

### Pre-built files

The Windows installer and ZIP are built by the [Windows workflow](https://github.com/Dreyark/titan-control-windows/actions/workflows/windows.yml) and attached to the
[Releases](https://github.com/Dreyark/titan-control-windows/releases) page. The Linux files below are built by the original workflow (`release.yml`) when a version tag
is pushed to this repository; they are **not verified** (see the note at the top), so for Linux the
[original releases](https://github.com/mkarenko/titan-control/releases) are the safe choice. Files of this repository:

| File | For |
| --- | --- |
| `titan-control_<version>_amd64.deb` | Debian 13+, Ubuntu 25.04+: `sudo apt install ./titan-control_*.deb` |
| `titan-control-<version>.x86_64.rpm` | Fedora 42+: `sudo dnf install ./titan-control-*.rpm` |
| `Titan_Control-<version>-x86_64.AppImage` | recent distributions (glibc 2.41+), GTK is bundled: `chmod +x`, then run |
| `titan-control-<version>-x86_64-linux.tar.gz` | any distribution, see below |

The deb and rpm install the I2C rules (`uaccess` udev rule and the `i2c-dev` module), so no group changes are needed.
The AppImage and the archive installed as a user need [I2C access](#2-i2c-access) set up by hand. Everything except
the AppImage needs GTK ≥ 4.14 and libadwaita ≥ 1.7 on your system (see [Requirements](#requirements)).

#### Release archive

```bash
tar -xzf titan-control-*-x86_64-linux.tar.gz
cd titan-control-*-x86_64-linux
./install.sh                     # to ~/.local (as root: /usr/local, with the I2C rules); --prefix DIR for another
```

Then set up [I2C access](#2-i2c-access) unless you ran the script as root, and start *Titan Control* from the menu.
`./uninstall.sh` removes it again (your settings stay in `~/.config/titan_control`). To build the archive yourself:
`./scripts/make_tarball.sh` (it ends up in `dist/`).

### Windows (10 and 11, x64)

Get the installer (`TitanControl-<version>-setup.exe`) or the portable ZIP from the release files or from the artifacts
of the [Windows workflow](.github/workflows/windows.yml). The ZIP needs no installation: unpack it and run
`bin\titan_control.exe`. The program talks to the monitor through the Windows Monitor Configuration API (DDC/CI), so
no driver, no administrator rights and no extra software are needed.

- **Writing works from the first start**, as in the Linux version. Every write goes to the selected monitor only, is
  read back and corrected, and checks that the handle still belongs to the same monitor. `22 = 0` and `F0` (which can
  switch the monitor off) are never written; the rest behaves as on Linux, so use the reset buttons with care.
- **Two identical monitors** are told apart by their Windows device path; give them aliases (*Information*) and use
  *Identify monitors* to see which is which. Every write goes to the one monitor that is selected.
- **Tray, autostart, one instance.** Closing the window hides it to the tray; *Auto start* adds a logon entry that
  starts the app in the tray. A second start only shows the window of the first.
- **Display settings.** Resolution and refresh rate of the selected screen can be changed (the new mode has to be
  confirmed, or it goes back after 15 seconds); HDR of the screen in Windows can be switched. Scaling and the screen
  layout are changed in the Windows settings (the app has a button for that).
- Close other DDC programs (the manufacturer's *VIEW MORE WIDGET*, Twinkle Tray, Dell Display Manager) while you use
  Titan Control: two programs on the bus disturb each other. See the [FAQ](FAQ.md#windows-questions).

To build it yourself, see [docs/building-windows.md](docs/building-windows.md).

### Building from source

#### 1. Dependencies

```bash
# Arch Linux
sudo pacman -S gtk4 libadwaita blueprint-compiler rust

# Fedora
sudo dnf install gtk4-devel libadwaita-devel blueprint-compiler cargo

# Debian / Ubuntu (libadwaita 1.7: Debian 13, Ubuntu 25.04 or newer)
sudo apt install libgtk-4-dev libadwaita-1-dev blueprint-compiler cargo
```

#### 2. I2C access

```bash
sudo modprobe i2c-dev
echo i2c-dev | sudo tee /etc/modules-load.d/i2c-dev.conf   # load it on every boot
sudo groupadd -f i2c
sudo usermod -aG i2c "$USER"
```

Log out and back in. If `/dev/i2c-*` is not owned by the `i2c` group on your distribution, add a udev rule:

```bash
echo 'KERNEL=="i2c-[0-9]*", GROUP="i2c", MODE="0660"' | sudo tee /etc/udev/rules.d/45-i2c.rules
sudo udevadm control --reload && sudo udevadm trigger
```

#### 3. Build and install

```bash
git clone https://github.com/Dreyark/titan-control-windows.git
cd titan-control-windows
./scripts/install_local.sh
```

The script builds a release binary, installs it to `~/.local/bin/titan_control`, copies the assets to
`~/.local/share/titan_control/`, and adds the icon and a menu entry. To only build it: `cargo build --release`.

## Usage

Start **Titan Control** from the application menu (or run `titan_control`).

- The app finds the monitor, reads its settings and opens the window. Closing the window keeps it in the tray.
- The refresh button in the header reads everything from the monitor again: info, display mode, wallpaper and all
  settings.
- Settings that the monitor does not allow at the moment (see the [FAQ](FAQ.md)) are greyed out.
- While the monitor shows another input it does not answer: a banner says so and the app connects again by itself.
- _Monitor → Information → Installed firmware package_: choose the package your monitor runs; it changes what the
  app allows.
- Preferences (menu ⋮): language, theme, tray icon style, autostart, start minimized, favorites key.

## Reporting a problem

The app keeps a log of what it does, so a problem can be debugged. Open it with *menu ⋮ → Show the log file* or find it
at `~/.local/state/titan_control/titan_control.log` (`$XDG_STATE_HOME` is respected). The log holds the app, system,
GTK and libadwaita versions, the monitor connection, every setting the app writes with the result of its read-back,
and errors. It is cut at 1 MiB (the older part is kept as `titan_control.log.1`).

When you [open an issue](https://github.com/Dreyark/titan-control-windows/issues/new), please attach the log, say which
monitor and firmware package you have, and what you did before the problem. The log contains the monitor name, but no
serial number or personal data; read it before you share it. For a problem seen while the app is running, starting it
from a terminal (`titan_control`) prints the same lines.

## More

- [FAQ](FAQ.md): supported monitors, missing features, greyed-out settings, firmware and update.
- [docs/p275mv_plus.md](docs/p275mv_plus.md): DDC/CI protocol and every VCP code.
- [firmware/](firmware/README.md): official firmware packages and the update procedure.

## Development

```bash
cargo run                        # the app (a running instance is activated instead of starting a second one)
cargo test                       # unit tests
TITAN_I2C=/dev/i2c-14 cargo test profile_table -- --ignored --nocapture   # hardware test: profile table reads
cargo clippy --all-targets
```

`TITAN_FAKE_MONITORS=2 cargo run` (debug builds) shows two simulated monitors; with `TITAN_FAKE_SILENT=1` they do not
answer for the first seconds.

UI check without a monitor (does not touch the bus or a running instance):

```bash
TITAN_CHECK_UI=1 cargo run                                    # builds the window and exits
TITAN_CHECK_UI=1 TITAN_CHECK_UI_SHOTS=/tmp/shots cargo run    # saves a PNG of every page and of Preferences
TITAN_CHECK_UI_WIDTH=600 TITAN_CHECK_UI_HEIGHT=2000 …         # window size (narrow layout, tall pages)
TITAN_CHECK_LANG=en …                                         # language of the check (en or pl)
TITAN_CHECK_STARS=1 …                                         # show the favorite stars
```

## Support

Titan Control is free (MIT). The original app and the protocol work are by [mkarenko](https://github.com/mkarenko); if it is useful to you, you can [buy him a coffee ☕](https://buymeacoffee.com/mkarenko). Bugs of this version go to [the issues of this repository](/issues).

## Releasing

Set the new `version` in `Cargo.toml`, commit, then push a tag with the same number:

```bash
git tag v1.2.3 && git push origin v1.2.3
```

The [Windows workflow](.github/workflows/windows.yml) tests and builds the installer and the portable ZIP and publishes
them as a GitHub release, with the section of that version from the changelog as its description. The Linux packages
(tar.gz, deb, rpm and AppImage) are built by the [Release workflow](.github/workflows/release.yml), which is started by
hand from the *Actions* tab and keeps the files as downloadable artifacts.

## License

[MIT](LICENSE).
