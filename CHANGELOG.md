# Changelog

All notable changes to Bayan Plot are documented here, newest first.

Versioning: current releases use `1.2.<git commit count>` (natural numbers, no zero-padding).
Earlier releases used `1.02.<zero-padded commit count>`. Every published release gets an immutable git tag.

## Unreleased

- No changes yet.

## 1.2.94 - 2026-12-29

- Export page: option to name the export file as Job name + yyyy-MM-dd_HH-mm.
- Export page: 'Use imported file date instead' option fills the Client Job date from the imported filename date prefix or file modified date and locks manual date input.
- Export prefs remember both options.

- No changes yet.

## 1.2.93 - 2026-12-29

- Select Variables: Active/flat state badge moved beside the variable name so it no longer overlaps the alias input.
- Selecting a variable with Auto (Separate) assigns the next free Yn (Y1, Y2...) once; explicit choices are preserved.
- Fixed Release-only WPF binding issues: Obfuscar SkipType names updated from obsolete OfflineReportApp namespace to BayanPlotApp and all windows covered.
- Version source is committed version.txt; release built via tools/publish-release.ps1.

- No changes yet.

## 1.2.92 - 2026-12-29

- Version is now driven by committed version.txt (one bump per release), avoiding commit-count off-by-one rebuilds.
- CI Number-to-text guard green: internal-only numeric formatting sites documented with audit:ok exemptions.
- Added safe publish-release.ps1 script (build, tag, upload assets, sign and update manifest).
- Update signing key offline encrypted backup created.
- Public README and CHANGELOG published; legacy 1.02.0082 release marked no-updater.
- Real network updater check plus installer download verified against signed manifest SHA-256 and size.
- Added updater signature/SHA mismatch tests.

## 1.2.91 - 2026-12-29

- Natural `1.2.<commit-count>` version numbering.
- About → Updates checks ECDSA-signed `latest.json`, shows release notes, downloads the installer, and verifies SHA-256 before opening it.
- Updater tests for manifest signature, tampered manifest, and SHA-256 mismatch/deletion.
- GitHub Actions CI cache, concurrency cancellation, 45-minute timeout, 7-day artifact retention, and minimal permissions.
- Dependabot config for NuGet and GitHub Actions, changelog, and issue guidance.
- Separate update-signing key with signed public release manifest; public release-only repo `BayanPlot-Releases`.
- `v1.2.91` release assets: setup and portable zip with SHA-256 checksums.

## 1.02.0082 - 2026-12-29

- Signed `.bayanlic` ECDSA licensing, compact 12-char hardware ID, About drag-and-drop licence import.
- Monotonic clock handling and stricter verified licence loading.
- Portable build and packaging with SHA-256; vendor-only encrypted signing key handling.



