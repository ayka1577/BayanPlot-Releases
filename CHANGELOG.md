## Unreleased

- No changes yet.

## 1.3.27 - 2026-12-31

- About shows rejected activation status/reason; licence period explicit in generator; licence list/revoke/extend and client edit/deactivate; offline .bayanreq import; generator request auto-refresh.

- No changes yet.

## 1.3.26 - 2026-12-31

- Fixed online activation pending code/token being overwritten by config load; end-to-end v8 request → generator approval → fetch → local save → validation verified.
- v7 removed from active unlock path; only signed v8 with Machine Identity v2 unlocks.

- No changes yet.

## 1.3.25 - 2026-12-31

- Licensing: About activation UI for v8 online request, request file export and refresh; v8 licence import; Machine Identity v2 display; v8 active check with v7 fallback during cutover.
- Generator: Server window lists activation requests/clients and can approve + sign v8.

- No changes yet.

## 1.3.24 - 2026-12-31

- Remote unit view now has a glowing cyan border to remind the user they are watching another unit.
- About shows the watched unit name and streaming/paused state while a remote tab is open.

- No changes yet.

## 1.3.23 - 2026-12-31

- Remote stream target now renews every 20 seconds while Start is active, preventing the 90-second expiry from stopping telemetry.

- No changes yet.

## 1.3.21 - 2026-12-30

- Supabase BayanLive backend connected: anonymous install identity, heartbeat connected units, target polling, 1-second telemetry publisher.
- Developer-only Connected units window (local developer marker only) with live values readout and target selection.
- Developer RPC migration for private secret access; no service credentials in public build.
- Backend schema + RPC migration committed under docs/supabase.

- No changes yet.

## 1.3.20 - 2026-12-30

- Options UX pass: dirty indicator/Save gating, Restore this tab, Units checkbox in Units tab, card styling, dark-theme sidebar resources.
- Units groups include Total and Volume with category-specific unit lists (BPM in Flow/Rate); zero-count/unrecognized groups hidden.
- Y-axis common unit displayed at top for live and imported series; mixed/blank units hide it.
- Connection retry interval/backoff/max retries/timeout/auto-reconnect wired into live polling; Ctrl+S saves Options.
- 1.3.19 pending Units/Options changes included and consolidated into this release.
- Earlier pending 1.3.13–1.3.18 changes included.

- Options: removed the big Options header (tabs start directly); removed ellipses from buttons; removed the Device Configuration button; reset to defaults now asks for confirmation.
- Added Units tab: per-variable unit dropdowns, Apply Metric to All, Apply Imperial to All, Clear units, Apply units now; imperial units added to the unit list.
- Units tab labels translated for Arabic/Urdu.

- No changes yet.

## 1.3.10 - 2026-12-30

- Header: Options button moved immediately before Settings; standalone About i button removed; Settings now has About & Licence….

## 1.3.11 - 2026-12-30

- Options window typography upgraded: larger title (26), body/control text 15, captions 13, larger vertical tabs and roomier left navigation.
- Options window localized in Arabic and Urdu (labels, tab headers, buttons, connection settings), RTL layout for Arabic/Urdu.

## 1.3.09 - 2026-12-30

- Options: actually vertical left tabs - added a dedicated TabControl template placing the tab strip in a left column and content on the right.

- No changes yet.

## 1.3.08 - 2026-12-30

- Options window redesigned into 3 vertical tabs: Chart | Recording & Reports | Devices & Connection.
- Chart tab merges plot behaviour + labels/text with existing controls.
- Recording & Reports tab merges session record and report templates (Change / Open / Reset default, missing status).
- Recording: Open job folder; confirm-before-retention-delete setting (stored).
- Devices & Connection tab: Open Variable Table button, record import/export, Auto-reconnect, Retry interval, Retry strategy, Max retries, Connect timeout, Mark link lost after missed polls, Show link-lost popup, Log connection events.
- Link-lost popup setting and missed-poll threshold are wired into live polling; remaining connection defaults stored for polling layer.
- Footer Restore defaults resets all tabs before Save.
- Removed leftover startup update checkbox from Options (it is only in Settings dropdown).

- Options: added Open job folder, template Change/Open/Reset default buttons, missing-template status, and Restore defaults (loaded into form until Save).
- Options template buttons renamed Change/Open/Reset default; path status shows '(missing)' if needed.

- No changes yet.

## 1.3.07 - 2026-12-30

- Header logo: built-in SPRINT/default logo removed; logo area directly clickable to pick any image (auto width, fixed 38px height), shows '＋ Add logo' when empty.
- Removed Settings → Confirm mode switch option and all Live/Import confirmation prompts; switching is immediate.
- Live and Import remain separate modes: switching Live → Import disconnects devices/stops polling; Import → Live requires Connect as before.

- Header logo: removed built-in SPRINT/default logo and Change logo / Use default logo menu items; the logo area is now directly clickable to choose any image, auto-width with fixed 38px height. Shows '＋ Add logo' when empty.

- No changes yet.

## 1.3.06 - 2026-12-30

- Settings dropdown reorganized as app-level settings: Check for updates on startup (moved out of Options), Check for updates now, Release notes / GitHub releases, Licence & Activation shortcut.
- Options window remains operational: chart, recording, templates and devices.
- CI fixes: check-test-names runs after tests; clone-guard path fix; diagnostics output; export layout regression tests; resumable publish script.

- CI fix: check-test-names.ps1 now runs after the test run that creates the TRX (fresh clones previously failed).
- Added export layout regression tests for Job Chart Report and Pressure Test Report: chart drawing extent must equal the template graph box.
- publish-release.ps1 is resumable with -Resume, skips no-op commits and clobbers partial release assets safely.

- No changes yet.

## 1.3.05 - 2026-12-29

- Added Options setting 'Check for app updates on startup' (default on; silent check, always asks before installing). Startup checks never nag on network failure.

- No changes yet.

## 1.3.04 - 2026-12-29

- Setup no longer shows the separate 'Select install mode' popup; default is automatic per-user install. Command-line privilege overrides remain supported.

- No changes yet.

## 1.3.03 - 2026-12-29

- Installer: removed the post-install 'View THIRD-PARTY-NOTICES.md' checkbox (isreadme flag removed; notice file is still installed).
- Updater: prefers GitHub Releases latest/download/latest.json with raw/ GitHub API fallbacks and clearer network errors. Publish script now attaches signed latest.json to each release asset.

- No changes yet.

## 1.3.02 - 2026-12-29

- Fixed right-side Y-axis title/number overlays after the forced export resize by re-rendering group headers at the new 1200x675 layout.
- Public release repo: professional README, free activation guide, contact details and promo images added.

- No changes yet.

## 1.3.01 - 2026-12-29

- Report export layout fixed: capture forces real 1200x675 layout even when the window/Details column is narrower (no stale narrow chart + blank right padding).
- Template graph image now fills the template box exactly (no white bands at right or bottom) for Job Chart Report and Pressure Test Report.

- No changes yet.

## 1.3.00 - 2026-12-29

- Report export image sizing fixed for both Job Chart Report and Pressure Test Report.
- Chart capture now uses a fixed 16:9 1200x675 DIP canvas independent of app window, monitor size or Details panel state.
- Template image is allowed to scale up to fill the template graph box (removed the small-image cap).

## 1.2.99 - 2026-12-29

- Y-Axis zoom fix: auto range includes nearest boundary samples for single and grouped axes, preventing tiny Y ranges when zoomed between samples.
- Options: 'Keep Y-Axis min/max fixed while zooming' toggle; Off = auto Y adapts to the visible X window.

- Y-Axis zoom fix: auto range now includes nearest boundary samples for single and grouped axes, preventing tiny 0..0.05 Y ranges when zoomed between samples.
- Options: 'Keep Y-Axis min/max fixed while zooming' toggle added; Off = auto Y adapts to visible X window.

- No changes yet.

## 1.2.98 - 2026-12-29

- One-click update: after confirmation About -> Updates downloads and verifies the installer, waits for app exit through a hidden helper, installs silently with /CURRENTUSER, and reopens Bayan automatically.
- Removed the second 'Run installer now?' prompt.

- No changes yet.

## 1.2.97 - 2026-12-29

- Export options: default export folder chooser + persisted setting; Save dialog starts there.
- Pressure Test Report template can now be changed directly inside Export Options and is persisted.
- Export panel headings/design refreshed (Pressure Test Report Details / Job Chart Report Details / Output Options).

- No changes yet.

## 1.2.96 - 2026-12-29

- Setup now bundles both report templates and selects them automatically: 	emplates/Job Chart Report.docx and 	emplates/Pressure Test Report.docx. Old saved default template paths migrate to the bundled files.
- Auto Group by Name now uses physical-quantity categories (pressure, total, flow, speed, depth, temperature, etc.) with unit fallback instead of arbitrary channel prefixes.

- Auto Group by Name now classifies selected variables by physical quantity keywords/unit (pressure, total, flow, speed, depth, temperature, volume, etc.) instead of arbitrary first-token prefixes; falls back to first token only when no category matches.

- No changes yet.

## 1.2.95 - 2026-12-29

- Y-Axis cleanup: unchecked rows always show Auto (Separate); in non-sticky mode every selected row gets its own unique Yn (no shared Y1 leftovers).
- Unchecking a row resets its Y-Axis to Auto; checking assigns the next free Yn. Sticky Auto Group (Name/Range) still controls grouping.
- Export job types renamed to Pressure Test Report and Job Chart Report.
- Job Chart Report uses supplied `Job_Chart_Report.docx` template and new inputs: Job name, Client, Date, Well No., Rig mapped to CustomField_1..5.
- Export section/settings labels updated; old saved client template paths migrate to the new Job Chart Report template.
- Added docs/RELEASE-CADENCE.md and documented batched release practice.

## 1.2.94 - 2026-12-29

- Export page: option to name the export file as Job name + yyyy-MM-dd_HH-mm.
- Export page: 'Use imported file date instead' fills Client Job date from imported filename date prefix or file modified date and locks manual date input.
- Export prefs remember both options.

## 1.2.93 - 2026-12-29

- Select Variables: Active/flat state badge moved beside the variable name so it no longer overlaps the alias input.
- Selecting a variable with Auto (Separate) assigns the next free Yn (Y1, Y2...) once; explicit choices are preserved.
- Fixed Release-only WPF binding issues: Obfuscar SkipType names updated from obsolete OfflineReportApp namespace to BayanPlotApp and all windows covered.
- Version source is committed version.txt; release built via tools/publish-release.ps1.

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
































