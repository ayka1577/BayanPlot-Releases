# Changelog

All notable changes are consolidated into the current release. Older per-commit release notes were folded into this summary and their obsolete release entries removed to keep the Releases page clean.

## 1.3.05 - Current release

### Licensing & activation
- ECDSA P-256 signed `.bayanlic` offline licence files; compact 12-character hardware ID.
- About → Change Licence Key file picker and drag-and-drop activation.
- Free activation currently: send Hardware ID privately by WhatsApp/email; receive signed licence file. See [ACTIVATION.md](ACTIVATION.md).
- Private signing key protected with Windows DPAPI; update-signing key is separate.

### Plotting & variables
- Auto Group by Name uses physical-quantity categories: pressure, total, flow, speed, depth, temperature, volume, weight, current, voltage, frequency, humidity, pH, power, torque — with unit fallback.
- Unchecked variables stay Auto (Separate); non-sticky selected variables each get a unique Yn. Sticky grouping (Name/Range) respected.
- Active/Flat state badge moved beside the variable name; alias input no longer overlapped.
- Y-Axis auto scaling while zooming includes boundary-neighbour samples for single and grouped axes.
- Options → **Keep Y-Axis min/max fixed while zooming** toggle.

### Reports & export
- Pressure Test Report and Job Chart Report templates bundled and selected by default.
- Job Chart Report inputs: Job name, Client, Date, Well No., Rig (CustomField_1..5); template chooser in Export Options.
- Export filename option: Job name + date/time; option to use imported file date for Client Job date.
- Default export folder setting + chooser.
- Report chart capture uses a stable 1200×675 layout independent of window size, monitor or Details panel.
- Template graph image fills its graph box exactly; right-side Y-axis title/number overlays reposition after resize.

### Updates & distribution
- About → Updates checks signed `latest.json` from GitHub Releases; verification of manifest signature, size and SHA-256 before install.
- One-click silent update: closes app, installs with `/CURRENTUSER /VERYSILENT`, reopens automatically.
- Options: **Check for app updates on startup** (default on; always asks before installing; failures silent).
- Setup default: per-user install, no separate install-mode popup; notice checkbox removed while third-party notices remain installed.
- Portable and setup packages with SHA-256 and signed update manifest.

### Repository & tooling
- GitHub Actions CI (build, tests, guards); 1,176 tests including export layout regression tests.
- Dependabot config, release cadence policy, public activation guide and promo images.
- Version numbering `x.x.xx`; releases are batched by change scope, not per commit.
