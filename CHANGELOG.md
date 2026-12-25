# Changelog

This repository ([Dreyark/titan-control-windows](https://github.com/Dreyark/titan-control-windows)) continues [mkarenko/titan-control](https://github.com/mkarenko/titan-control)
from its version 1.0.1 (MIT license, original copyright kept). Earlier history is the original project's.

## 1.1.1 (2026-12-25)

- **Input source:** HDMI 1 and HDMI 2 send the right values (4 and 5; before, *HDMI 1* sent the value of HDMI 2, and
  *HDMI 2* one that the monitor does not have). The input is no longer read back after a switch: the monitor may stop
  answering at that moment.
- **Crash fixed:** switching Color Enhance off could end the app.
- **System HDR changes only when you switch HDR in the app.** Before, it was turned on whenever the monitor reported an
  HDR mode, for example at the start. On Windows 11 24H2 the new HDR call of Windows is used.
- **A monitor that shows another input (console, second computer) no longer ends the app.** A banner says that the
  monitor does not answer, the pages are greyed out, the app checks again every few seconds (up to 30) and connects by
  itself. Settings changed meanwhile (from the tray) are dropped, not sent later.
- **Windows: a *Custom* picture mode is no longer switched to Standard (Default) while its settings are read.** The
  profile table is not read on Windows any more, so changes of the User 1-3 RGB gains made in the OSD do not appear in
  the app there.
- **Picture mode read reliably:** the monitor sometimes answers with another register, which looked like Standard
  (Default); such a reply is now recognised and read again.
- **Development:** `TITAN_FAKE_SILENT=1` (simulated monitors that do not answer at first); tests no longer write the
  settings cache of the installed app. The Linux code was checked with `cargo check`; it has not been run.

The HDMI values, the profile reset and the behaviour with another input come from the original project
([mkarenko/titan-control](https://github.com/mkarenko/titan-control)), which found them on its hardware.

## 1.1.0 (2026-11-12)

- **Writing is enabled from the first start**, as in the Linux version. The read-only start, the consent dialog, the
  write levels and the "stop writing" switch (window and tray) of the first Windows build were removed. Kept: one
  monitor per write (identity check before the first write of a connection), read-back and correction, and the
  blocked `22 = 0` and `F0`.
- Windows installer (`TitanControl-1.1.0-setup.exe`) and portable ZIP are attached to the GitHub release.

### Windows port (first build, before 1.1.0)

- **Windows 10/11 (x64)** build: DDC/CI through the Monitor Configuration API, portable ZIP and installer (see
  `docs/building-windows.md`). Linux behaviour is unchanged.
- **Two monitors in one window:** a session per monitor, a monitor switch, aliases, *Identify monitors*; every write goes
  to the selected monitor only. Monitors that are plugged or unplugged are noticed at once.
- **Safety:** every write checks that the handle still belongs to the same monitor; the dangerous writes (resets,
  button lock, power modes, `22 = 0`, `F0`) were blocked. (The read-only start and write levels of this build were removed in 1.1.0.)
- **Windows integration:** tray icon with monitor menu, autostart (`--minimized`), one instance, system theme,
  resolution and refresh rate (with confirmation and automatic undo), HDR per display, scaling shown.
- **Development:** `tools/ddc_probe`, a simulated monitor for tests, `TITAN_FAKE_MONITORS` (debug builds),
  `--no-ddc` / `TITAN_NO_DDC=1`, `BLUEPRINT_COMPILER` and the committed `src/ui/window.ui`.
