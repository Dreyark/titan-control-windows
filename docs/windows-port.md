# The Windows port: design and status

Titan Control runs on Windows 10/11 (x64) next to the Linux version. This repository ([Dreyark/titan-control-windows](https://github.com/Dreyark/titan-control-windows)) is an
independent version of [mkarenko/titan-control](https://github.com/mkarenko/titan-control) 1.0.1 (MIT): the protocol work, the monitor
documentation and the Linux version are the original author's, the port described here is not meant to be sent back to him.
This page explains how the port is built, what was checked on real hardware and what was not. Build instructions are in [building-windows.md](building-windows.md).

## What changed, in one picture

```
 UI (GTK 4 + libadwaita, same code)      src/main.rs, src/multi.rs, src/ui/
        │  WorkerCmd (to the selected monitor)            ▲ SessionEvent { monitor, UiCmd }
        ▼                                                  │
 Router ── one Session per monitor ────────────────────────┘          src/monitor/session.rs
        │
        ▼
 Worker (queue, scheduled reads, writes + read-back)                   src/monitor/worker.rs
        │
        ▼
 MsiDdc (protocol: pacing, retries, settle, vendor registers, table)   src/monitor/ddc.rs
        │   identity check / dangerous-write guard
        ▼
 VcpTransport (one frame per call)                                     src/monitor/transport.rs
   ├─ LinuxI2c   raw I²C (`/dev/i2c-*`)        src/platform/linux.rs
   └─ WinDxva2   Monitor Configuration API     src/platform/windows.rs
```

The protocol layer is the one of the Linux version (timing constants and sequences are unchanged); only the transport
differs. On Linux a single session is started by the old code path, so its behaviour is the same as before.

## Decisions

- **Transport.** The Windows Monitor Configuration API (`dxva2`) is used for reads and writes. The manufacturer's own
  Windows tool does the same, and a spike (`tools/ddc_probe`) showed that plain reads, `GET 99 → GET code` reads and the
  firmware code (`FE = 0000/5101`) work. Windows validates frames itself, so a lost or invalid reply is one error kind
  and the retry logic of the protocol layer deals with it.
- **Two identical monitors.** The EDID of both has the same name, product code and serial number, so the identity
  (`MonitorId`) is the Windows device path plus the EDID data. The cache is keyed by it; an old cache (keyed by name)
  is migrated only when the name is unambiguous. Every write goes to exactly one session, and before the first write of
  a connection the handle's identity is checked again (a renumbered `\\.\DISPLAYn` blocks the write).
- **One bus lock** serialises single exchanges of different monitors; each monitor keeps its own request pacing.
- **Safety.** Writing is on from the start, as on Linux. Before the first write of a connection the handle's identity
  is checked, every write is read back, and `22 = 0` and `F0` are blocked (the other dangerous settings, e.g. resets, are
  written when the window offers them, as on Linux). The first Windows build had a read-only start with write levels 0-3 (consent per level, a stop
  switch); they were removed in 1.1.0 (`WRITE_LEVELS_ENABLED` in `src/monitor.rs` switches the code back on).
- **Hotplug.** A hidden window receives `WM_DISPLAYCHANGE`, `WM_DEVICECHANGE` and resume messages (plus a periodic
  scan); a monitor that appears or comes back gets a new session, one that disappears leaves the list.
- **A monitor that does not answer.** With another input shown, or in sleep, every request fails (some drivers report a
  "successful" reply of zeros instead; it counts as a missing reply, because no register answers `0000/0000`). After 60
  requests in a row without a reply (at least 6 s, the regular outages last about 1 s) the session reports `Silent`,
  drops writes, and only sends a few plain version reads after 3, 5, 10, 20 and then every 30 s until two replies in a
  row arrive. Then it connects as at the start.
- **No profile table over Dxva2.** Entering the table stream (`GET 99 → GET 22 → GET <profile>`) switches the monitor to
  Standard Default (`22 = 1`), as the original project found and a test on the monitor confirmed. On Windows
  the settings of every profile are therefore read one by one. The User 1-3 RGB gains, which only the table has, are
  shown as last set in the app.
- **System HDR** is switched only for the user's own choice. Windows 11 24H2 has separate calls for HDR and wide color
  (`DISPLAYCONFIG_GET_ADVANCED_COLOR_INFO_2`, `DISPLAYCONFIG_SET_HDR_STATE`); older versions use the old ones.
- **DPI.** GTK 4 on Windows is DPI aware (sharp text) but scales only fonts, not widgets. The window therefore opens
  larger on a scaled screen and the font defaults to 11 pt (*Preferences → Interface size*).
  `TITAN_BITMAP_SCALING=1` lets Windows scale the whole window instead (soft text, exact proportions).
- **Display settings.** Resolution and refresh rate of the selected screen (tested with the driver, tried for 15 s and
  kept only after confirmation), HDR per display; scaling is read-only (Windows has no public call for it).
- **Windows integration.** Tray (`tray-icon`, own thread), autostart (`HKCU\…\Run`, `--minimized`), one instance (named
  mutex and event), system theme from the registry.

## Verified on hardware (two P275MV PLUS Enhanced, DisplayPort, NVIDIA GPU)

Reads, `GET 99` reads, firmware code; switching between the monitors; writes of level 1, 2 and 3 settings (brightness,
contrast, Low Blue Light, gamma, Night Vision, Local Dimming, DyDs, color temperature, saturation, LED brightness, FPS
counter, stopwatch, crosshair, volume) with read-back, and that a write to one monitor never reaches the other; unplug
and replug of a cable; change of the picture mode in the monitor shown in the window. Version 1.1.1: start with both
monitors, all settings, HDR of a screen on and off through the Windows 11 24H2 calls, and a *Custom* profile that stays
selected while the app reads it (read through the table, it did go back to Standard).

## Not verified

- **Linux:** the Linux-only code (`cfg(unix)`: raw I²C, EDID over I²C, DRM scan) was moved and adapted; it compiles
  (`cargo check --target x86_64-unknown-linux-gnu`) but has not been run. Please test it before relying on it.
- **Version 1.1.1 on the monitors:** switching the input to HDMI (the original project did it with `57 = 4`) and a
  monitor that shows another input (tested with the simulated monitor only).
- Changing resolution, refresh rate and HDR from the window; autostart after a reboot; the tray menu; the installer and
  the CI workflow (they could not be run where the port was written).
- **AI Dual Mode** (UHD 160 Hz ⇄ FHD 320 Hz) has no DDC code: scans of every register with the mode off and on found
  only the signal registers. The window shows whether it is active but cannot switch it.

## Tests

`cargo test` needs no hardware: frame encoding and checksums, the table read and error recovery against a simulated
monitor (busy, garbage, lost writes, a second of outage), isolation of two monitors, identity, cache migration, write
levels and the dangerous-write list, hotplug window, autostart, single instance. Debug builds also have
`TITAN_FAKE_MONITORS=2` (two simulated monitors in the real window) with `TITAN_FAKE_SELFTEST=1` (the window checks
itself and quits; add `TITAN_FAKE_SILENT=1` for a start with monitors that do not answer). `tools/ddc_probe` is a stand-alone read-only probe for a new setup.
