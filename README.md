# Bayan Plot

**Professional data visualization & reporting workspace for engineers and analysts.**

![Bayan Plot overview](media/bayan-overview.png)

## Download — current release 1.3.20

| Setup (recommended) | Portable |
|---|---|
| [Bayan-Setup-v1.3.20.exe](https://github.com/ayka1577/BayanPlot-Releases/releases/download/v1.3.20/Bayan-Setup-v1.3.20.exe) | [Bayan-Portable-v1.3.20.zip](https://github.com/ayka1577/BayanPlot-Releases/releases/download/v1.3.20/Bayan-Portable-v1.3.20.zip) |

- Windows 10 build 14393+ · x64 · setup is a clean per-user install (no admin, no install-mode popup)
- [Release notes & previous versions](https://github.com/ayka1577/BayanPlot-Releases/releases) · [Changelog](CHANGELOG.md)
- Binaries are not Windows code-signed yet; SmartScreen may ask for confirmation.

## What's in 1.3.20

**Plotting**
- Multi-axis plots, live monitoring + CSV/MDB import, cursor readout, smoothing, gap handling.
- Auto Group by Name uses physical categories: pressure, total, flow, speed, depth, temperature and more.
- Zoom-aware auto Y-range; optional lock Y-Axis during zoom; selected rows show their own Yn.

**Reports & export**
- Bundled **Pressure Test Report** and **Job Chart Report** templates.
- Job Chart fields: Job name, Client, Date, Well No., Rig. Choose or reset templates directly in Options.
- Word/PDF/PNG export; Job-name filename option; imported-file date option; default export folder.
- Stable 16:9 chart capture independent of app window/Details panel; template graph box filled exactly.

**App & updates**
- Settings dropdown: theme, UI scale, language, updates, licence & activation.
- One-click update: signed manifest → SHA-256 verified installer → silent install → automatic reopen.
- Optional startup update check (asks first).
- Click the header logo to choose your own image (auto width, fixed height); no default logo.

## Free activation — current method

Activation is currently **free**. Licence is an offline signed `.bayanlic` file bound to your 12-character Hardware ID.

![Activation steps](media/activation-steps.png)

1. **Bayan → About** (the **i** button).
2. Copy your **Hardware ID**.
3. Send it privately:
   - **WhatsApp:** [0500612415](https://wa.me/213500612415) — international +213 500 612 415
   - **Email:** [abderrahmane.khez@gmail.com](mailto:abderrahmane.khez@gmail.com)
4. Receive your `.bayanlic` file.
5. **About → Change Licence Key** → choose the file, or drag-drop it onto About while the panel is open.

[Full activation guide](ACTIVATION.md) · Never post your Hardware ID or `.bayanlic` publicly.

## Reports

![Bayan reports](media/bayan-reports.png)

## Requirements & notes
- Windows 10 (14393+) or newer, 64-bit.
- Settings/licence are stored per Windows user (`%APPDATA%\Bayan`, `%LOCALAPPDATA%\Bayan`).
- If you replace the system disk or reinstall Windows, Hardware ID may change — request a new `.bayanlic` with the new ID.
- This repository contains release downloads and guides only. Source code is private.

## Support
- **WhatsApp:** 0500612415 · **Email:** abderrahmane.khez@gmail.com
- Use [Issues](https://github.com/ayka1577/BayanPlot-Releases/issues) for bugs — never include licence files, Hardware IDs or customer data.




