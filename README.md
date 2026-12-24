![rainmeter-128.png](https://github.com/glewe/rm-bluehound/blob/main/src/@Resources/Images/rainmeter-128.png)
# Rainmeter Bluehound
[![INI](https://img.shields.io/badge/Language-INI-informational.svg)](https://en.wikipedia.org/wiki/INI_file)
[![Support](https://img.shields.io/badge/Supported-yes-009900.svg)](https://github.com/glewe/rm-grayhound/issues)

## Introduction
**Bluehound** is based on the **TRUE REALITY // Cinematic HUD** suite by **Christian Vichi**. I added three full screen layouts and additional features, and decided to give the suite a shorter name that also correlates to my [Grayhound](https://github.com/glewe/rm-grayhound) skin.

It is a full screen, blueish skin suite for [Rainmeter](https://www.rainmeter.net/), a metering software for Windows, in the style of technical screens in science fiction films: an animated reactor core, live telemetry, diagnostics, media controls, navigation, event log and system identity panels.

![Bluehound desktop screenshot](bluehound.png)

## Screen sizes

| Screen | Skin folder | Layout |
|---|---|---|
| 3840 x 1600 | `src/Bluehound 3840x1600` | `Layouts/Bluehound 3840x1600` |
| 2560 x 1440 | `src/Bluehound 2560x1440` | `Layouts/Bluehound 2560x1440` |
| 1920 x 1080 | `src/Bluehound 1920x1080` | `Layouts/Bluehound 1920x1080` |

## Installation

There are two ways to install Bluehound: with the `.rmskin` package or by copying the folders manually.

### Option 1: `.rmskin` package

1. Get `Bluehound_1.0.0.rmskin` from the `rmskin\` folder.
2. Double-click the file and click **Install** in the Rainmeter Skin Installer. This installs the skins and layouts for all three screen sizes and needs Rainmeter 4.5 or later.
3. Load the **Bluehound** layout for your screen size in Rainmeter under **Manage > Layouts**. No layout is loaded automatically.

If you upgrade an existing installation this way, the installer keeps your settings in `@Resources\Settings.inc`.

### Option 2: Manual installation

1. Copy the folder for your screen size from `src\` into your Rainmeter skins folder, keeping its name, for example `%USERPROFILE%\Documents\Rainmeter\Skins\Bluehound 3840x1600\`.
2. Copy the folder of the same name from `Layouts\` to `%APPDATA%\Rainmeter\Layouts\`.
3. Load that **Bluehound** layout in Rainmeter under **Manage > Layouts**, or activate `Header\Header.ini` and use **Deploy command layout** from its context menu.

## Configuration

All user settings live in `@Resources\Settings.inc` in the skin folder. Open the Settings
panel from the Header settings control (or right-click any module and choose
**Open settings**) to edit the location fields with validation. Changes are
saved to `Settings.inc` and applied immediately. After editing the file by
hand, right-click any module and choose **Refresh all modules**.

- **Location** — `Latitude`, `Longitude`, `LocationName`, `ScreenFacing`
  (degrees clockwise from north, 0–359; default: Mörfelden, DE, 289)
- **Storage** — `Drive1`, `Drive2`
- **Network** — `Interface`, `PingHost`
- **Telemetry** — `GpuTelemetry`, `TelemetryInterval`
- **Fans** — `HWiRegHKey`, `HWiRegKey`, `FANCFan1RPM` … `FANCFan6RPM`,
  `CaptionFan1` … `CaptionFan6`, `MaxFan1` … `MaxFan6`, `MedFan1` … `MedFan6`,
  `HiFan1` … `HiFan6`
- **Display** — `Privacy`, warning thresholds, `Motion`, `CoreUpdate`
- **Trash** — `TrashWarnItems`, `TrashCritItems`, `TrashWarnMB`, `TrashCritMB`,
  `TrashRaiseAlert` (1 = Trash thresholds also raise the Header alert state,
  0 = readout colors only)

The Fan Monitor samples at `TelemetryInterval` and defaults to CPU, Front,
Bottom, Rear, GPU 1 and GPU 2 channels on `ValueRaw3`–`ValueRaw6`,
`ValueRaw10` and `ValueRaw11`. Leave a `FANCFanNRPM` value blank to hide that
channel as `-- RPM`.

## Modules

| Module | Purpose |
| --- | --- |
| Backplane | Full-screen backdrop |
| Header (BH-00) | Command strip, suite identity, alert state, layout deployer, wallpaper and settings controls |
| Axiom / AxiomCore (BH-01) | Animated reactor core frame and rotating rings |
| Diagnostics (BH-02) | CPU core grid, GPU, memory and thermal schematic |
| Energy (BH-03) | Battery charge, power source and energy flow |
| Storage (BH-04) | Two-volume capacity matrix and disk throughput |
| Processes (BH-05) | Top processes with live load bars |
| Telemetry (BH-06) | Six segmented gauges (plus a four-channel load column at 3840 x 1600) |
| Analysis (BH-07) | Seven-minute performance traces and statistics |
| Media (BH-08) | Track information, transport controls and 24-band spectrum |
| Identity (BH-09) | Machine, OS, hardware and loaded-module dossier |
| Chronometry (BH-10) | Clock, calendar, UTC, ISO week and day-cycle track |
| Log (BH-11) | Live event stream for power, thermal, network and media events |
| Network (BH-12) | Link topology, latency probes and throughput trace |
| Navigation (BH-13) | Solar/lunar position plot and celestial data |
| Fans (BH-14) | HWiNFO64 fan speed monitor with animated fans |
| Settings | Centred configuration panel, opened on demand from the Header or any module context menu |

## Requirements

- Rainmeter 4.5 or later on Windows 10/11.
- HWiNFO64 7+ running with **Shared Memory Support** enabled for the Fan
  Monitor. Verify your sensor indices with
  `reg query HKEY_CURRENT_USER\SOFTWARE\HWiNFO64\VSB` and map them in
  `Settings.inc`.
- PowerShell (included with Windows) for the telemetry and media bridges.
- Optional: `nvidia-smi` for GPU telemetry (`GpuTelemetry=1`).

## Links

| Site | Link |
|---|---|
| Bluehound Documentation | https://book.lewe.com/bluehound/ |
| Author's Homepage | https://www.lewe.com/ |
| Support Desk | https://desk.lewe.com/ |

## Credits and kudos

This project exists because of the original **TRUE REALITY // Cinematic HUD
Suite**. Huge thanks and credit go to its author:

- **Christian Vichi (TRUE REALITY)** — creator of the original suite: concept,
  module design, procedural artwork, animation, telemetry logic and skin code.
  All credit for the foundation of this derivation belongs to him.
- **spiraloso (DigitalSpiral)** — published the suite on DeviantArt as
  [True Reality - FREE Rainmeter Cinematic Sci-Fi Hud Suite (updated)](https://www.deviantart.com/spiraloso/art/True-Reality---FREE-Rainmeter-Cinematic-Sci-Fi-Hud-Suite-%28updated%29-1422409498),
  where the original author is credited as *Christian Vichi | TRUE REALITY*.
- **George Lewe (glewe)** — widescreen, 2560 x 1440 and 1920 x 1080 adaptations, panel and layout
  rebuild, the Fan Monitor and Settings additions, under the suite name "Bluehound".
- **Font licences** — Michroma and Saira SemiCondensed are bundled under the
  SIL Open Font License; see `src\<skin folder>\@Resources\Licences`.

- [Rainmeter Team](https://www.rainmeter.net/)
- [PNGBarn](https://www.pngbarn.com/png-image-phdsw) for the Rainmeter icon

## License
My own contributions to Bluehound are licensed under [CC BY-NC-SA 3.0](LICENSE). This does not cover material from the **TRUE REALITY // Cinematic HUD** suite, which remains the property of Christian Vichi and is not relicensed here. The bundled fonts are under the SIL Open Font License.

##
Enjoy,
George Lewe
