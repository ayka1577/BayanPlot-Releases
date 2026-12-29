# Changelog

All notable changes to Bayan Plot are documented here, newest first.

Versioning: current releases use `1.2.<git commit count>` (natural numbers, no zero-padding).
Earlier releases used `1.02.<zero-padded commit count>`. Every published release gets an immutable git tag.

## Unreleased

- No changes yet. Planned: tag-triggered release automation, CI cleanup, end-to-end updater UI test.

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
