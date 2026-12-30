# Bayan Plot — Releases, Activation & Updates

Bayan Plot is a professional Windows data visualization and reporting workspace for engineers and analysts.

![Bayan Plot overview](media/bayan-overview.png)

## Download

> Previous per-fix releases were consolidated into the current release to keep the Releases page clean.

| Version | Setup (recommended) | Portable |
|---|---|---|
| 1.4.01 | [Bayan-Setup-v1.4.01.exe](https://github.com/ayka1577/BayanPlot-Releases/releases/download/v1.4.01/Bayan-Setup-v1.4.01.exe) | [Bayan-Portable-v1.4.01.zip](https://github.com/ayka1577/BayanPlot-Releases/releases/download/v1.4.01/Bayan-Portable-v1.4.01.zip) |

- Windows 10 build 14393 or newer, x64.
- Portable: run `Bayan.exe`; no installer needed.
- Release notes and all versions: [Releases](https://github.com/ayka1577/BayanPlot-Releases/releases) • [Changelog](CHANGELOG.md)
- The binaries are not Windows code-signed yet; SmartScreen may ask for confirmation.

## Free activation — current method

Activation is currently **free**. The licence is an offline `.bayanlic` file generated for your computer's Hardware ID.

![How to activate Bayan](media/activation-steps.png)

1. Open **Bayan → About** (the **i** button at the top-right).
2. Copy the **12-character Hardware ID** shown there.
3. Send the Hardware ID to us:
   - **WhatsApp:** [0500612415](https://wa.me/966500612415) (international: +966 500 612 415)
   - **Email:** [abderrahmane.khez@gmail.com](mailto:abderrahmane.khez@gmail.com)
4. We generate a signed `.bayanlic` file for that Hardware ID and send it back to you.
5. In Bayan: **About → Change Licence Key** → choose the `.bayanlic` file.
   You can also drag and drop the `.bayanlic` file onto the About window while the Change Licence Key panel is open.
6. Bayan activates. No internet connection is needed for use or activation.

Full step-by-step guide: [ACTIVATION.md](ACTIVATION.md)

**Please do not post your Hardware ID or `.bayanlic` file publicly. Send them privately by WhatsApp or email.**

## Updates

Open **About → Updates**. If a newer release exists, Bayan downloads the installer, verifies its SHA-256 against the signed release manifest, closes, installs silently and reopens automatically.

## Reports

![Bayan reports](media/bayan-reports.png)

- Pressure Test Report and Job Chart Report templates are included and selected by default.
- Word and PDF export with fixed 16:9 chart capture and template graph boxes filled.
- Export options: job-name + date/time filename, imported-file date, default export folder, template chooser.

## Requirements & notes

- Windows 10 (14393+) or newer, 64-bit.
- Settings/licence are stored per Windows user under `%APPDATA%\Bayan` and `%LOCALAPPDATA%\Bayan`.
- Never post `.bayanlic` files, Hardware IDs or customer/plant data in Issues or Discussions. Use WhatsApp/email for activation.
- This repository contains release downloads and guides only; source code is not published here.







