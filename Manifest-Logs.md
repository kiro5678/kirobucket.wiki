# Manifest investigation logs

This single page contains all Markdown reports migrated from [kirobucket](https://github.com/kiro5678/kirobucket).

## Contents

- [2026-11-01-game-overlay.md](#2026-11-01-game-overlay)
- [2026-11-01-k-toolz.md](#2026-11-01-k-toolz)
- [2026-11-01-layer-orfeo-pulse-monitor.md](#2026-11-01-layer-orfeo-pulse-monitor)
- [2026-11-01-notch-additions.md](#2026-11-01-notch-additions)
- [2026-11-02-excavator-repairs.md](#2026-11-02-excavator-repairs)
- [2026-11-02-prism-download-manager-astraeus.md](#2026-11-02-prism-download-manager-astraeus)
- [2026-11-02-winlestia-downloadorganizer.md](#2026-11-02-winlestia-downloadorganizer)
- [2026-11-07-autorun-organizer.md](#2026-11-07-autorun-organizer)
- [2026-11-10-purge-foxdesktop-whispra.md](#2026-11-10-purge-foxdesktop-whispra)
- [2026-11-16-oo-msi-package-verification.md](#2026-11-16-oo-msi-package-verification)
- [2026-11-16-oo-package-layout-inspection.md](#2026-11-16-oo-package-layout-inspection)
- [2026-11-16-oo-products-static-inspection.md](#2026-11-16-oo-products-static-inspection)
- [2026-11-18-orfeo-portable-temp-test.md](#2026-11-18-orfeo-portable-temp-test)
- [2026-11-19-orfeo-scoop-extraction.md](#2026-11-19-orfeo-scoop-extraction)
- [couch-launcher-1.0.0-installer-probe.md](#couch-launcher-1.0.0-installer-probe)
- [orbit-0.0.18-installer-probe.md](#orbit-0.0.18-installer-probe)

---

## 2026-11-01-game-overlay

# GameOverlay manifest — 2026-11-01

## Added

- `bucket/game-overlay.json` — GameOverlay v1.0.20, official 64-bit `GameOverlay-folder.zip` onedir asset.
- Uses the GitHub Releases API for `checkver` and a version-tagged release URL for `autoupdate`.
- Declares `GameOverlay.exe` as the command shim and Start Menu shortcut target. The upstream build script creates the ZIP from the contents of `dist/onedir/GameOverlay`; the repository archive-validation workflow will verify the current release asset's extracted launch path.
- Pins the SHA-256 digest published in the official GitHub Release asset metadata: `9492eeea400f448f25e60c68b343245e7ddd1ab40dea88e5d5a7177f0d8ab6ef`. Asset size: 14,232,242 bytes (about 13.6 MiB).

## Portability classification

- Classified **Portable**. Scoop extracts the official ZIP and does not execute a vendor setup program or create Windows installation registrations.
- The application asks for administrator access at runtime for FPS capture, ping detection, and CPU sensor access. This UAC behavior is application runtime behavior, not an installation step performed by Scoop.
- Settings are stored outside Scoop at `%APPDATA%\\GameOverlay\\config.json`; uninstalling the Scoop app does not remove that file.
- If CPU temperature is unavailable because Windows blocks the bundled sensor driver's access, the upstream release recommends using Core Temp as a fallback. The manifest does not disable or modify the Windows vulnerable-driver blocklist.
- The overlay cannot render over exclusive-fullscreen games; Borderless / Windowed Fullscreen is required for the overlay.

## Validation

- Release tag `v1.0.20` and asset metadata were read from the official GitHub Releases API. The ZIP asset digest is published by GitHub as `sha256:9492eeea400f448f25e60c68b343245e7ddd1ab40dea88e5d5a7177f0d8ab6ef`.
- The manifest pins the corresponding SHA-256 and declares the executable path based on the upstream build script. CI archive validation and checkver/autoupdate validation remain to be reported after the commit-triggered manifest pipeline runs.
- No interactive application launch, UAC, or uninstall smoke test was performed on a Windows PC in this task.

---

## 2026-11-01-k-toolz

# K-Toolz manifest — 2026-11-01

## Added

- `bucket/k-toolz.json` — K-Toolz 4.0.2, official 64-bit NSIS setup asset. Pins the GitHub Release SHA-256 digest and uses `#/dl.7z` to extract the payload without running the NSIS installer.
- Uses the official GitHub Releases API for `checkver` and a versioned release-asset template for `autoupdate`.
- Declares `k-toolz.exe` as the shim and Start Menu shortcut target. The Windows archive validator confirmed that this executable exists at the archive root.

## Portability classification

- Classified **Nonportable**, not Portable or Review. The app's normal startup code unconditionally registers `ktoolz://` and legacy `lumora://` protocol handlers under HKCU. This is persistent Windows integration, matching the existing bucket rule used for applications such as Nook.
- Scoop does not execute the NSIS installer. Optional WebView2 and Visual C++ prerequisites are not installed by this manifest.
- PawnIO and ViGEmBus are optional drivers installed only after in-app user actions; Scoop does not install or remove them.
- PlainOSD, network statistics, and StutterHunter can create elevated Task Scheduler tasks after an explicit UAC confirmation. Those tasks are not created by Scoop and may remain after uninstall; remove them from Task Scheduler if no longer needed.
- Application settings and game-library data remain under `%APPDATA%\\K-Toolz`; the WebView2 profile remains under `%LOCALAPPDATA%\\K-Toolz\\WebView2`.
- The guarded `pre_uninstall` hook removes URL protocol and autostart registrations only when they still point inside this Scoop app root. Scoop also invokes `pre_uninstall` during upgrades, so launch K-Toolz once after updating to restore those app-managed entries and the saved autostart preference.

## Inventory caveat

- The source tree contains 873 root-level bucket JSON manifests, while the explicit Portable/Nonportable/Review totals account for 853. The portability summary now records the remaining 20 as **Not reconciled** instead of claiming 853 is the total or assigning unsupported portability classes.

## Validation

- The v4.0.2 asset URL, 10,391,672-byte size, and SHA-256 digest were read from the official GitHub Release metadata (published 2026-10-31).
- `Manual Scoop Checkver Validation` passed in Windows PowerShell and PowerShell 7 (run 41320614899).
- `Validate manifest archives` passed: SHA-256 matched and 7-Zip confirmed the declared `k-toolz.exe` path (run 41320669107).
- `Scoop Autoupdate Validation` passed with the forced update-template test (run 41320708672).
- Both CI PowerShell jobs passed (run 41320761102).
- `Manifest Pipeline` and `Update Manifest Documentation` completed successfully (runs 41320549297 and 41320880389).
- `docs/categories.md` includes K-Toolz 4.0.2, 64-bit, 9.9 MiB, and the 2026-10-31 update date.
- No interactive installation, application-launch, or uninstall smoke test was performed on the user's Windows PC. Those runtime tests remain unverified.

---

## 2026-11-01-layer-orfeo-pulse-monitor

# Layer, Orfeo, and Pulse Monitor manifests — 2026-11-01

## Added

- `bucket/orfeo.json` — Orfeo 1.6.0. Uses the official Electron Builder portable target, pins the release SHA-256, renames the versioned asset to `Orfeo.exe`, and persists the verified `Orfeo-Data` directory used by the portable build.
- `bucket/pulse-monitor.json` — Pulse Monitor 1.3.4. Uses Inno Setup payload extraction with `innounp`; the main executable path is confirmed by upstream `setup.iss`. The optional PawnIO driver setup is not executed by Scoop. The app itself requests Administrator privileges.
- `bucket/layer.json` — Layer 1.11.2, recorded as **Review**. Both x64 and ARM64 official setup assets and their GitHub SHA-256 digests are pinned. The manifest stages the installer only and does not claim to install the app.

## Review rationale

- Layer's `tauri.conf.json` declares NSIS packaging and `installMode: both`. Tauri's current issue #16006 reports that the silent `/D=` install-directory argument can be ignored with this mode. No portable asset or verified extracted payload was established, so the manifest does not run the setup or point a shortcut at an unverified path.
- Layer's source repository declares MIT, but the distributed bundle includes `src-tauri/eula.txt` with separate redistribution restrictions. The manifest uses `license: Unknown` pending clarification of the binary's applicable terms.

## Validation and limitations

- Parsed all three manifest JSON documents before writing.
- Release versions, asset URLs, and SHA-256 digests were taken from the upstream GitHub Releases metadata.
- Verified Orfeo's portable target and `Orfeo-Data` path from its `package.json` and `electron/main.ts`.
- Verified Pulse's Inno Setup type, `Pulse.exe` file placement, optional driver task, and elevation manifest from upstream `setup.iss`, `Pulse.csproj`, and `app.manifest`.
- Verified Layer's Tauri NSIS target, `installMode: both`, and bundled EULA from its upstream configuration and release workflow.
- Windows Scoop install/run/uninstall tests and the archive-extraction workflows have not been run in this session. No claim is made that those runtime tests passed.
- Updated the portability inventory and category map. Verified that `docs/categories.md` now contains all 873 bucket manifests exactly once and that `docs/manifests.md` includes all three new entries. The generated views were refreshed; the Actions run state itself could not be retrieved through the available GitHub connection.

---

## 2026-11-01-notch-additions

# Notch manifest additions — 2026-11-01

## Added

- `bucket/windows-notch-overlay.json` — Windows Notch Overlay 0.4.0, official Electron Builder portable EXE and upstream SHA-256.
- `bucket/lumen.json` — Lumen 0.2.1, Inno Setup payload extraction; executable and payload path confirmed from upstream `setup.iss`.
- `bucket/myisland.json` — MyIsland 1.0.0, official standalone EXE and upstream SHA-256.
- `bucket/nook-agent.json` — Nook 0.2.2 from `zubairbinshaukat/nook`; the two official binaries and their SHA-256 digests are included. The manifest is named `nook-agent` to avoid colliding with the existing `bucket/nook.json` for `Geguchh024/nook`.

## Already present; not duplicated

Bloom, Dlives, Halo, Nectar, PILLAR, QNotch, Quick Pill, V-Notch, WNotch, Windows Dynamic Island (nazimferragh), WinDynamicIsland (uponatime2019), WinIsland (zHeuzy2), WinIslands, WinNotch (N3uralCreativity), and Nook (Geguchh024) already have manifests in `bucket/`.

## Deferred

Smart Notch and WinIslandProject/WinIsland currently return HTTP 404 at the supplied repository URLs. Advanced Dynamic Island, Jaswanth1902/Notch, and vyshnav-suresh/windows-notch have no verified Windows release assets in the checked source snapshot. The Prasun Debnath WinNotch ZIP digest is published, but its archive paths were not inspected. eIsland publishes a large Setup EXE whose payload has not been inspected. The two Windhawk projects are mods, not independent desktop applications. Reasons and source URLs are tracked in `docs/manifest-portability.md#review-before-classifying`.

## Validation results

- New manifest JSON syntax was parsed before writing.
- Package URLs and SHA-256 digests were taken from upstream GitHub Release metadata; Lumen's Inno Setup type and executable path were checked against its upstream installer script.
- `Notch Package Extraction Test` completed successfully: all four release downloads passed SHA-256 verification and the expected executable paths were found after extraction/placement.
- `Validate GitHub Actions Workflows` completed successfully.
- `Validate manifest archives` completed successfully.
- `Manual Scoop Checkver Validation` completed successfully.
- `Scoop Autoupdate Validation` completed successfully.
- `Update Manifest Documentation` completed successfully and regenerated the category/manifest indexes; all four new manifests appear in the Notch category and manifest index.
- The broader `Manifest Pipeline` was still running when this log was updated. No claim is made that Scoop install/run/uninstall smoke tests have passed; those still require a separate runtime test.

---

## 2026-11-02-excavator-repairs

# Excavator manifest repairs — 2026-11-02

## Repairs

- `bucket/bloatynosy.json`: updated to release **1.02.142**; corrected the release asset filename to `Bloatynosy-1.02.142.zip`, pinned the SHA-256 published by GitHub, and corrected the executable shim to `Bloatynosy.exe`.
- `bucket/haruna.json`: updated to **1.9.0**; corrected the Windows archive suffix from `gcc` to `mingw` in both the current and autoupdate URLs, and pinned the matching 7z archive checksum. The checksum was cross-checked against two Scoop manifests carrying the exact same asset URL.
- `bucket/mucommander.json`: removed a regex that expected a browser URL fragment (`tag/...`) while checkver reads GitHub release metadata; the GitHub check now uses the tag field.
- `bucket/sukut.json`: updated to **0.4.2** and replaced the obsolete Inno Setup EXE reference with the current portable Windows x64 ZIP. Removed the incorrect `innosetup` declaration and updated the release URL and SHA-256.
- `bucket/thisismyfile.json`: changed checkver to the SoftwareOK version-history page and its `New in version ...` heading; the current version and download hash remain unchanged.
- `bucket/voicestudio.json`: updated to **0.5.7**, corrected the Windows installer filename to `VoiceStudio-0.5.7-win-x64.exe`, pinned the release asset SHA-256, and aligned autoupdate naming/checksum parsing with the published `SHA256SUMS.txt`.

## Excavator verification behavior

- `.github/workflows/excavator.yml`: DNS resolution failures such as `No such host is known` are now reported as transient network warnings, not manifest failures. HTTP 403/404/408/429/5xx, checkver mismatches, invalid URLs, and explicit update failures remain fatal.
- This keeps a temporary DNS failure for `registry-finder.com` visible in the report without treating it as a broken manifest or failing the entire verification job.

## Source checks

- Bloatynosy release **1.02.142** and its ZIP asset digest: [GitHub Releases API](https://api.github.com/repos/builtbybel/Bloatynosy/releases/latest).
- Haruna 1.9 Windows archive naming: [KDE Haruna 1.9 announcement](https://planet.kde.org/haruna-media-player-blog-2026-10-30-haruna-1-9/).
- muCommander release tag and portable ZIP asset: [GitHub Releases API](https://api.github.com/repos/mucommander/mucommander/releases/latest).
- Sukut 0.4.2 Windows ZIP and digest: [GitHub Releases API](https://api.github.com/repos/altarafiya/Sukut/releases/latest) and [upstream README](https://github.com/altarafiya/Sukut#download).
- ThisIsMyFile version history: [SoftwareOK history page](https://www.softwareok.com/?seite=Freeware/thisismyfile/History).
- VoiceStudio 0.5.7 Windows installer and digest: [GitHub Releases API](https://api.github.com/repos/debpalash/VoiceStudio/releases/latest) and [Windows installation guide](https://github.com/debpalash/VoiceStudio/blob/main/docs/install/windows.md).

## Validation status

- Release metadata and published asset digests were checked against upstream GitHub release metadata where available.
- The Haruna download filename and SoftwareOK version-history source were checked separately.
- The original failed run is historical; its verification job reads the completed Excavator job log from that run, so rerunning only that verification step would replay the same old failures. The repaired manifests and updated verifier require a fresh Excavator run for end-to-end CI confirmation.
- No local Windows installation, extraction, or launch smoke test was performed.

---

## 2026-11-02-prism-download-manager-astraeus

# Prism Download Manager rename and Astraeus manifest — 2026-11-02

## Changes

- Renamed `bucket/prism.json` to `bucket/prism-download-manager.json` and changed its Start Menu shortcut label to **Prism Download Manager**. The existing Prism release URL, version, hash, persistence, and browser-host cleanup logic were retained.
- Added `bucket/astraeus.json` for Astraeus 2.2.3 using the official standalone Windows executable, published SHA-256 digest, GitHub release checkver, and versioned autoupdate URL.
- Added `astraeus.ini` to Scoop persistence and documented Astraeus's first-run startup-copy behavior, registry/AppData storage, and built-in updater.
- Updated the portability inventory and category mapping: `prism-download-manager` → Download Managers; `astraeus` → Notch.

## Source verification

- Astraeus latest stable release checked: `v2.2.3`, published 2026-10-29.
- Official asset: `Astraeus.exe` (2,598,912 bytes). GitHub release metadata publishes SHA-256 `0b3846263040daf49c73f38f03eb1dcd33a77d4bf11746106e82e1522b2ca24c`.
- Upstream README describes a single native executable with no installer or separate runtime. It also documents the optional first-run startup flow, which copies the executable to `%LOCALAPPDATA%\\Programs\\Astraeus` when accepted.
- Upstream README documents settings under `HKCU\\Software\\Astraeus`, user data under `%LOCALAPPDATA%\\Astraeus`, and the built-in updater that replaces the executable after validating its hash.

## Validation and limitations

- Parsed the new Astraeus manifest as JSON and retained the existing Prism manifest data while changing its shortcut label.
- The SHA-256 is taken from GitHub's published release digest; the binary was not independently downloaded and re-hashed in this session.
- Windows Scoop install, update, launch, and uninstall tests were not run in this session.
- Updating `.github/workflows/manifest-table.yml` is intended to trigger the existing documentation-generation workflow after these manifest and inventory changes. Its generated outputs and Actions result must be checked separately.

## Documentation and CI follow-up

- Updated `docs/categories.md`: renamed the Prism entry, added Astraeus, and restored the existing Download Organizer, Game Overlay, and Winlestia entries that were missing from the functional category tables. Rebuilt the Category Index labels and counts from the table rows; the previous `NaN` labels are removed.
- Added explicit category-map entries for Download Organizer (`File Management`) and Winlestia (`Windows Customization`) so generated manifest documentation does not fall back to the default category.
- GitHub Actions completed successfully for Update Manifest Documentation, Validate archive paths, Manual Scoop Checkver Validation, Scoop Autoupdate Validation, and Validate GitHub Actions Workflows.
- Windows Scoop install, launch, upgrade, and uninstall tests were not run.

---

## 2026-11-02-winlestia-downloadorganizer

# Winlestia and Download Organizer manifests — 2026-11-02

## Added

- `bucket/winlestia.json` — Winlestia 0.9.0, official x64 Inno Setup release asset. The manifest extracts the Inno payload and exposes the GUI shortcut plus the `winlestia` CLI.
- `bucket/downloadorganizer.json` — Download Organizer 0.1.0, official x64 Tauri/NSIS setup. The manifest runs the setup silently inside the Scoop version directory and declares the matching silent uninstaller.
- Both manifests use the official GitHub Releases API for `checkver` and version-tagged URLs with Release asset digest lookup for `autoupdate`.

## Portability classification

- **Winlestia — Portable.** The upstream `installer/Winlestia.iss` identifies Inno Setup 6, the GUI executable at `Glass-v5\\Panneaux.Glass.exe`, and the CLI at `Glass-v5\\winlestia.exe`. Scoop uses `innosetup: true`, so the vendor setup routine is not executed. The app itself replaces the taskbar while running; optional autostart and terminal integrations can still write current-user settings when enabled. Profile/settings remain in `%LOCALAPPDATA%\\Panneaux`.
- **Download Organizer — Nonportable.** The upstream Tauri configuration declares the NSIS bundle target. Scoop executes the official setup with `/S /D=$dir`; the files remain under Scoop, but the normal setup/uninstall registration is still being used. The application's signed updater is separate from Scoop and can be disabled in Settings. Settings/history remain in `%APPDATA%\\com.thonyy.download-organizer`.

## Source and validation

- Winlestia release `v0.9.0`: official asset `Winlestia-Setup-0.9.0.exe`, 192,973,298 bytes; GitHub SHA-256 `c9c406669bd9e7205aba2c3458fb23b727cd53b74b1991bc0456d06152442834`.
- Download Organizer release `v0.1.0`: official asset `Download.Organizer_0.1.0_x64-setup.exe`, 2,857,995 bytes; GitHub SHA-256 `1bfa7be1429ae20a8f120918e1b029e32e5773ede33b6aaa61a7069ce5295119`. The source branch already reports package version 0.1.1, but no 0.1.1 release asset was published at the time of this update, so the manifest tracks the latest published release (0.1.0).
- Both manifest files passed JSON parsing before commit. Installer technologies, release asset names, hashes, application paths, Tauri package target and uninstaller hook were checked against the official project repositories.
- A Windows Scoop install/upgrade/uninstall smoke test, Inno payload extraction test, and live `checkver.ps1` / archive / autoupdate CI validation were not run in this environment. Do not treat those tests as passed until the repository workflows or a Windows test confirm them.

---

## 2026-11-07-autorun-organizer

# Autorun Organizer 7.02 — system-scope Inno Setup inside Scoop

## Verified design

The official ChemTable page identifies version 7.02 and lists Administrator rights in the system requirements. The previous manifest used `innosetup: true`, which extracted the payload and did not run the publisher's normal setup routine. That was insufficient for the requested system installation.

Inno Setup's documented default for `PrivilegesRequired` is `admin`; this runs Setup in administrative install mode and requests elevation when needed. Its `/DIR` switch overrides the application destination directory. Scoop officially substitutes `$dir` in `installer.args` and provides `uninstaller` handling for both uninstall and update operations.

## Manifest change

- Runs the official Inno Setup file with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /DIR="$dir"`.
- Requires an elevated Scoop session before installation and uninstallation.
- Exposes the verified application executable `AutorunOrganizer.exe` through `bin` and the Start Menu shortcut. The former `AutorunOrganizer,1.exe` target was incorrect and caused Scoop's post-install shim failure.
- Adds a `post_install` guard that checks `AutorunOrganizer.exe` under `$dir` and lists any discovered EXE files if the target is absent.
- Uses the Inno uninstaller under `$dir\unins000.exe`; safely skips it only for an older extraction-only installation that has no registered Inno uninstaller.
- Does not add `/ALLUSERS`: Inno documents that it only has an effect when the installer script enables `PrivilegesRequiredOverridesAllowed=commandline`. The default `admin` mode already selects administrative installation.
- Adds the Scoop-supported `##` comment marker `Installer Type: Inno Setup` so the generated inventory records the verified engine without setting `innosetup: true` (which would select extraction rather than normal setup execution).
- Keeps the manifest classified as **Nonportable**. The quoted `/DIR="$dir"` keeps the installed application files under the Scoop version directory, including when the Scoop root contains spaces, but normal setup registration is still performed in Windows.

## Documentation and references

- Official ChemTable product page (7.02; Administrator rights): https://www.chemtable.com/autorun-organizer.htm
- Inno Setup `/DIR`, `/VERYSILENT`, `/SUPPRESSMSGBOXES`, `/NORESTART`, and `/SP-`: https://jrsoftware.org/ishelp/topic_setupcmdline.htm
- Inno Setup default `PrivilegesRequired=admin`: https://jrsoftware.org/ishelp/topic_setup_privilegesrequired.htm
- Scoop installer/uninstaller args and `$dir`: https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests
- Scoop script path variables and `$dir` version-path behavior: https://github.com/ScoopInstaller/Scoop/wiki/Pre-Post-%28un%29install-scripts

The installer was not executed in a Windows test environment during this documentation and manifest edit. The hash was retained from the previous manifest. CI and a Windows install/update/uninstall test are still required to confirm the actual output paths and registry behavior.

## Follow-up fix — incorrect shim target

The first live Scoop installation reached shim creation but failed because the manifest declared `AutorunOrganizer,1.exe`, which is not the application's executable name. Changed the shim and shortcut target to `AutorunOrganizer.exe` and added a post-install file check under `$dir`. The exact file name is supported by independent installed-file inventory; the user's local directory has not yet been inspected, so the next Windows installation is still the decisive runtime check.

---

## 2026-11-10-purge-foxdesktop-whispra

# Purge, FoxDesktop and Whispra package review — 2026-11-10

## Scope

Reviewed the upstream projects and Windows release assets for Purge, FoxDesktop and Whispra. Used the repository's Windows GitHub Actions workflows to download, hash, list and extract the actual packages. This record distinguishes archive validation from a full Scoop install/update/uninstall or GUI launch test.

## Confirmed package findings

### Purge 1.0.11

- Upstream: https://github.com/stvekoulo/purge
- Official release ZIPs and SHA-256:
  - x64: `Purge-1.0.11-win-x64.zip` — `0cb987c885b1b7ead9eaf55056584bd4deb7fc4073b37824c48ee65d2757bc94`
  - ARM64: `Purge-1.0.11-win-arm64.zip` — `1c868f95ef1e1d23698d3d7657e02a506edab45484730bcd96a7a295f1e5dc4c`
  - x86: `Purge-1.0.11-win-x86.zip` — `d81023d4fb91fbaec3c42d01a4d63db961dafd9efed026a8422d92d08a22db9e`
- Source inspection confirms a self-contained WinUI 3/.NET 10 app, MIT license, and `Purge.exe` at the root of all architecture payloads. The upstream installer uses Inno Setup and creates a Start Menu shortcut. Optional app settings can create a per-user startup registry value and a scheduled cleanup task.
- User settings, history, crash logs and update downloads live under `%LOCALAPPDATA%\\Purge`, outside Scoop's version directory.
- The manifest at `bucket/purge.json` is an active PR candidate only. Its uninstall hook calls `Purge.exe --uninstall-cleanup` only when `$cmd -eq 'uninstall'`, which removes the app's startup/task integration while preserving local data. The hook intentionally skips cleanup during Scoop upgrades.
- The app's own update installer launches the vendor Inno Setup package and targets the current install directory. The manifest notes that Scoop should be used for updates; the app's update check itself was not disabled.

### FoxDesktop 2.0.1

- User-supplied direct URL: https://foxdesktop-app.com/download
- Downloaded package SHA-256: `70cdad4a678d453364ab8cdfd3514708a5c1e79952781052106b47de27c796aa`
- File metadata reported ProductName `FoxDesktop`, FileDescription `FoxDesktop Setup`, version `2.0.1`. Authenticode status was `NotSigned`.
- Detect-It-Easy identified an Inno Setup module. The 32-bit installer stub does not establish the architecture of the installed application.
- Using the pinned `innounp` helper, the workflow extracted 491 files from the Inno `{app}` payload and found `DesktopApp.exe` plus `createdump.exe`.
- No verified public source repository or complete install/uninstall behavior has been established. Keep this as a review-only candidate at `under review scoop bucket/foxdesktop.json`; do not publish an active manifest or label it portable yet.

### Whispra 2.5.0

- Upstream distribution repository: https://github.com/Sxriptor/Whispra-Download
- Official installer URL: https://github.com/Sxriptor/Whispra-Download/releases/download/2.5.0/whispra-setup.exe
- SHA-256: `3510c4a19c557b98f8b20b22a882cb68de4db2b7852477d5de01fcd0a8cc030f`
- The upstream repository distributes the app but does not provide its source code. README describes a proprietary Windows 10/11 64-bit app requiring sign-in.
- The workflow extracted the outer installer and then the nested `$PLUGINSDIR\\app-64.7z` payload. The primary executable `Whispra.exe` was found at the root of that nested payload; a helper executable `Uninstall Whispra.exe` was also found in the outer installer extraction.
- The Scoop install/uninstall switches, user-data locations and update behavior remain unverified. Keep `under review scoop bucket/whispra.json` as a temporary candidate only.

## Workflow defects found and fixed

1. The review inspector originally selected the Inno Setup extraction path only when the download URL ended in `.exe`. FoxDesktop's direct endpoint is `/download`, so the workflow tried 7-Zip instead. The confirmed Inno type is now selected from the explicit `innosetup: true` manifest metadata, independently of the URL suffix.
2. A PowerShell line used `"$appName: ..."`. PowerShell parsed the colon as part of variable/scope syntax and failed before package inspection. Changed it to `"${appName}: ..."`.
3. Added `bucket/purge.json` to both push and pull-request path filters of `.github/workflows/validate-manifest-archives.yml`, so the archive path validator actually tests the new manifest.

## Verification evidence

- Review Manifest Installer and Archive Inspector run #41: https://github.com/kiro5678/kirobucket/actions/runs/42860925207 — succeeded; verified downloads and hashes, FoxDesktop Inno payload, Whispra nested application payload, and Purge packages. Blocking errors: 0.
- Validate manifest archives run #670: https://github.com/kiro5678/kirobucket/actions/runs/42862206849 — succeeded; validated 17 manifests including Purge. Purge x64, ARM64 and x86 SHA-256 values matched; declared `Purge.exe` shortcut path was found in each archive. Failures: 0. The existing Pake MSI regression set also passed.
- Validate GitHub Actions Workflows run #329: https://github.com/kiro5678/kirobucket/actions/runs/42862206907 — succeeded; workflow files passed the repository's actionlint check.
- Review Manifest Installer and Archive Inspector run #43: https://github.com/kiro5678/kirobucket/actions/runs/42862206608 — succeeded; repeated extraction after the inspector fixes. FoxDesktop: Inno extraction passed (491 files; `DesktopApp.exe`). Whispra: outer and nested archive extraction passed (`Whispra.exe`). Purge and the temporary x86 probe also passed in this run.

## Verification limits and next gate

- These are download, digest, archive extraction and manifest archive-path checks. They are not a live Scoop install, GUI launch, upgrade or uninstall cycle.
- The branch's archive validator and workflow lint are verified. Checkver/autoupdate and the broader Manifest Pipeline run on pushes to `master`; they have not been evidenced for this PR branch.
- Purge is the only program promoted to an actual `bucket/` manifest candidate. FoxDesktop and Whispra remain in `under review scoop bucket/` pending installation behavior and uninstaller/update investigation.
- PR #106 remains open and unmerged at the time this record was written.

---

## 2026-11-16-oo-msi-package-verification

# O&O official MSI package verification

All packages were downloaded without running msiexec or installing software.

## O&O DiskRecovery (x64)
- URL: https://package.oo-software.com/winget/diskrecovery/14.0.17/oodiskrecovery_14.0.17_eng_x64.msi
- SHA-256 verified: a9bd2dfd64129b695aa62985b24d404043e9731a77869982c20df9134b5e9348
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- ProductName: O&O DiskRecovery
- ProductVersion: 14.0.17
- Manufacturer: O&O Software GmbH
- ProductCode: {B5BDE2B4-EB65-4964-8D37-7AE7C26AC3C2}
- UpgradeCode: {53480121-304F-489D-9223-27362161B510}
- ServiceInstall entries: (table unavailable or no ServiceInstall table)
- Shortcut entries: 9bxqgrxv|O&O DiskRecovery

## O&O DiskImage Premium (x64)
- URL: https://package.oo-software.com/winget/diskimage/23.2.26060/oodiskimage_23.2.26060_premium_eng_x64.msi
- SHA-256 verified: a137231f9dbc5f86b0936d3f34bc7815b5795d2029ebe39c61ff85752dda0672
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- ProductName: O&O DiskImage Premium
- ProductVersion: 23.2.26060
- Manufacturer: O&O Software GmbH
- ProductCode: {8E21DB8B-6FED-40C8-A785-C9E9D5841EE0}
- UpgradeCode: {6010BCF4-8C9C-46DB-AA4A-BB0BF2D54F30}
- ServiceInstall entries: OODiskImagePremiumService
- Shortcut entries: yd-oduft|O&O DiskImage Premium, hktiprxs|O&O DiskImage Premium

## O&O DiskCommander Premium (x64)
- URL: https://package.oo-software.com/winget/diskcommander/5.1.1020/oodiskcommander_5.1.1020_premium_eng_x64.msi
- SHA-256 verified: f87ad3816874e80498a1aad811aafdf533484080da64563976711791031ad41f
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- ProductName: O&O DiskCommander Premium
- ProductVersion: 5.1.1020
- Manufacturer: O&O Software GmbH
- ProductCode: {F860E37B-B95E-40A7-82BF-D72E1C5568F3}
- UpgradeCode: {8324669E-C966-47F1-B946-D5E280E305E9}
- ServiceInstall entries: (table unavailable or no ServiceInstall table)
- Shortcut entries: cf6gmugf|O&O DiskCommander, 0ji1wqyq|O&O DiskCommander, 0ji1wqyq|O&O DiskCommander

## O&O Defrag Professional (x64)
- URL: https://package.oo-software.com/winget/defrag/32.1.26138/oodefrag_32.1.26138_pro_eng_x64.msi
- SHA-256 verified: 567ff36c6dc10462acf5a29cb48397ef913f6c4fb54d13bd7027b7d73cb20f2e
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- ProductName: O&O Defrag Professional
- ProductVersion: 32.1.26138
- Manufacturer: O&O Software GmbH
- ProductCode: {4D5FE9E3-FBDC-441A-98CE-01C40973D808}
- UpgradeCode: {5DECBA45-26FE-4118-9816-032E474C3E56}
- ServiceInstall entries: OODefragAgent
- Shortcut entries: taqy1z8f|O&O Defrag (Modern), ksrhpyht|O&O Defrag, xwdi8khv|O&O Defrag, mytvea3p|O&O Defrag (Classic)

## O&O Defrag Professional (arm64)
- URL: https://package.oo-software.com/winget/defrag/32.1.26138/oodefrag_32.1.26138_pro_eng_arm64.msi
- SHA-256 verified: c79871736ad40ebfa9c965f98582f47b034a47a651f4f4e31c40a1ba7c95ec3a
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- ProductName: O&O Defrag Professional
- ProductVersion: 32.1.26138
- Manufacturer: O&O Software GmbH
- ProductCode: {AC687987-BBFD-41A2-B37F-CB14B8AEC930}
- UpgradeCode: {5DECBA45-26FE-4118-9816-032E474C3E56}
- ServiceInstall entries: OODefragAgent
- Shortcut entries: taqy1z8f|O&O Defrag (Modern), ksrhpyht|O&O Defrag, xwdi8khv|O&O Defrag, mytvea3p|O&O Defrag (Classic)

## O&O SafeErase Professional (x64)
- URL: https://package.oo-software.com/winget/safeerase/22.0.26169/oosafeerase_22.0.26169_pro_eng_x64.msi
- SHA-256 verified: 04c9294b2f691989bf04118910a9fa10e4d03833cefc717bb39df7a111ccd8ec
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- ProductName: O&O SafeErase Professional
- ProductVersion: 22.0.26169
- Manufacturer: O&O Software GmbH
- ProductCode: {A9AD78AB-7B9B-4921-8B05-A5E10368D684}
- UpgradeCode: {53480B31-E6C0-40E9-A18A-07B506BC30AF}
- ServiceInstall entries: OOSafeEraseAgent
- Shortcut entries: vin3rsmi.shr|Shredder, g5twfqtb|O&O SafeErase, o_zdi5lm|O&O SafeErase, o_zdi5lm|O&O SafeErase

---

## 2026-11-16-oo-package-layout-inspection

# O&O packages — static archive and installer marker inspection

No executable was run. Extraction, when possible, was performed only for file listing and path inspection.

## O&O DiskRecovery — OODiskRecovery1464Enu.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0
  Path = !ControlEvent
  Size = 1536
  Packed Size = 1536
  Created =
  Modified =

  Path = !MsiFileHash
  Size = 20
  Packed Size = 64
  Created =
  Modified =

  Path = !CustomAction
  Size = 36
  Packed Size = 64
  Created =
  Modified =

  Path = !EventMapping
  Size = 40
  Packed Size = 64
  Created =
  Modified =

  Path = Icon.HelpIcon.exe
  Size = 4846
  Packed Size = 8192
  Created =
  Modified =

  Path = Binary.WixUIWixca
  Size = 107008
  Packed Size = 110592
  Created =
  Modified =

  Path = !LaunchCondition
  Size = 8
  Packed Size = 64
  Created =
  Modified =

  Path = !AdminUISequence
  Size = 42
  Packed Size = 64
  Created =
  Modified =

  Path = !ControlCondition
  Size = 504
  Packed Size = 512
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_New
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Up
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = !FeatureComponents
  Size = 8
  Packed Size = 64
  Created =
  Modified =

  Path = !InstallUISequence
  Size = 102
  Packed Size = 128
  Created =
  Modified =

  Path = Icon.StartMenuIcon.exe
  Size = 287934
  Packed Size = 290816
  Created =
  Modified =

  Path = Binary.INSTSERVICE.DLL
  Size = 2240000
  Packed Size = 2240512
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Info
  Size = 1078
  Packed Size = 1088
  Created =
  Modified =

  Path = !AdminExecuteSequence
  Size = 48
  Packed Size = 64
  Created =
  Modified =

  Path = !AdvtExecuteSequence
  Size = 48
  Packed Size = 64
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Banner
  Size = 28384
  Packed Size = 28672
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Dialog
  Size = 442916
  Packed Size = 446464
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Exclam
  Size = 766
  Packed Size = 768
  Created =
  Modified =

  Path = !InstallExecuteSequence
  Size = 144
  Packed Size = 192
  Created =
  Modified =

  Path = [5]DigitalSignature
  Size = 6045
  Packed Size = 8192
  Created =
  Modified =

  Path = [5]SummaryInformation
  Size = 472
  Packed Size = 512
  Created =
  Modified =

  Path = [5]MsiDigitalSignatureEx
  Size = 20
  Packed Size = 64
  Created =
  Modified =

- Static extraction exit code: 0
- Extracted file count: 49
  - !_Columns (1352 bytes)
  - !_StringData (66256 bytes)
  - !_StringPool (3180 bytes)
  - !_Tables (64 bytes)
  - !_Validation (4104 bytes)
  - !AdminExecuteSequence (48 bytes)
  - !AdminUISequence (42 bytes)
  - !AdvtExecuteSequence (48 bytes)
  - !Binary (32 bytes)
  - !CheckBox (8 bytes)
  - !Component (48 bytes)
  - !Control (5590 bytes)
  - !ControlCondition (504 bytes)
  - !ControlEvent (1536 bytes)
  - !CustomAction (36 bytes)
  - !Dialog (484 bytes)
  - !Directory (60 bytes)
  - !EventMapping (40 bytes)
  - !Feature (16 bytes)
  - !FeatureComponents (8 bytes)
  - !File (180 bytes)
  - !Icon (8 bytes)
  - !InstallExecuteSequence (144 bytes)
  - !InstallUISequence (102 bytes)
  - !LaunchCondition (8 bytes)
  - !Media (14 bytes)
  - !MsiFileHash (20 bytes)
  - !Property (60 bytes)
  - !RadioButton (36 bytes)
  - !Registry (12 bytes)
  - !RemoveFile (20 bytes)
  - !Shortcut (32 bytes)
  - !TextStyle (36 bytes)
  - !UIText (204 bytes)
  - !Upgrade (64 bytes)
  - [5]DigitalSignature (6045 bytes)
  - [5]MsiDigitalSignatureEx (20 bytes)
  - [5]SummaryInformation (472 bytes)
  - Binary.INSTSERVICE.DLL (2240000 bytes)
  - Binary.WixUI_Bmp_Banner (28384 bytes)
  - Binary.WixUI_Bmp_Dialog (442916 bytes)
  - Binary.WixUI_Bmp_New (318 bytes)
  - Binary.WixUI_Bmp_Up (318 bytes)
  - Binary.WixUI_Ico_Exclam (766 bytes)
  - Binary.WixUI_Ico_Info (1078 bytes)
  - Binary.WixUIWixca (107008 bytes)
  - Data.cab (9728930 bytes)
  - Icon.HelpIcon.exe (4846 bytes)
  - Icon.StartMenuIcon.exe (287934 bytes)
- Installer marker candidates: NullsoftInst|Nullsoft Install System|NSIS; O&O Setup|OOSetup|O&O Software Setup; msiexec.exe|Windows Installer

## O&O AutoBackup — OOAutoBackup8.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0
  Packed Size = 1627648
  Virtual Size = 1627448
  Characteristics = InitializedData Read
  Offset = 6714368
  Virtual Address = 0x669000

  Path = .data
  Size = 20992
  Packed Size = 20992
  Virtual Size = 102328
  Characteristics = InitializedData Read Write
  Offset = 8342016
  Virtual Address = 0x7F7000

  Path = .pdata
  Size = 234192
  Packed Size = 234496
  Virtual Size = 234192
  Characteristics = InitializedData Read
  Offset = 8363008
  Virtual Address = 0x810000

  Path = .didat
  Size = 56
  Packed Size = 512
  Virtual Size = 56
  Characteristics = InitializedData Read Write
  Offset = 8597504
  Virtual Address = 0x84A000

  Path = Section
  Size = 8
  Packed Size = 512
  Virtual Size = 8
  Characteristics = InitializedData Read Write
  Offset = 8598016
  Virtual Address = 0x84B000

  Path = .rsrc\version.txt
  Size = 1830
  Packed Size = 1830
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\1.ico
  Size = 1150
  Packed Size = 1128
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\2.ico
  Size = 4286
  Packed Size = 4264
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\3.ico
  Size = 9662
  Packed Size = 9640
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\4.ico
  Size = 270398
  Packed Size = 270376
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\RCDATA\CLRDEBUGINFO
  Size = 36
  Packed Size = 36
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\RCDATA\CLRDEBUGINFOWINDOWSAMD64
  Size = 36
  Packed Size = 36
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\RCDATA\MINIDUMP_EMBEDDED_AUXILIARY_PROVIDER
  Size = 1356632
  Packed Size = 1356632
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\GROUP_ICON\32512
  Size = 62
  Packed Size = 62
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\MANIFEST\1
  Size = 4435
  Packed Size = 4435
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .reloc
  Size = 30960
  Packed Size = 31232
  Virtual Size = 30960
  Characteristics = InitializedData Discardable Read
  Offset = 10247168
  Virtual Address = 0x9DF000

  Path = CERTIFICATE
  Size = 13416
  Packed Size = 13416
  Virtual Size = 13416
  Characteristics =
  Offset = 91842248
  Virtual Address =

  Path = [0]
  Size = 81563848
  Packed Size = 81563848
  Virtual Size = 81563848
  Characteristics =
  Offset = 10278400
  Virtual Address =

  Path = .rsrc_1
  Size = 421
  Packed Size = 421
  Virtual Size = 421
  Characteristics =
  Offset = 10246747
  Virtual Address =

- Static extraction exit code: 0
- Extracted file count: 21
  - .CLR_UEF (215 bytes)
  - .data (20992 bytes)
  - .didat (56 bytes)
  - .pdata (234192 bytes)
  - .rdata (1627448 bytes)
  - .reloc (30960 bytes)
  - .rsrc_1 (421 bytes)
  - .text (6712364 bytes)
  - [0] (81563848 bytes)
  - CERTIFICATE (13416 bytes)
  - Section (8 bytes)
  - .rsrc\version.txt (1830 bytes)
  - .rsrc\GROUP_ICON\32512 (62 bytes)
  - .rsrc\ICON\1.ico (1150 bytes)
  - .rsrc\ICON\2.ico (4286 bytes)
  - .rsrc\ICON\3.ico (9662 bytes)
  - .rsrc\ICON\4.ico (270398 bytes)
  - .rsrc\MANIFEST\1 (4435 bytes)
  - .rsrc\RCDATA\CLRDEBUGINFO (36 bytes)
  - .rsrc\RCDATA\CLRDEBUGINFOWINDOWSAMD64 (36 bytes)
  - .rsrc\RCDATA\MINIDUMP_EMBEDDED_AUXILIARY_PROVIDER (1356632 bytes)
- Installer marker candidates: NullsoftInst|Nullsoft Install System|NSIS

## O&O DiskImage — OODiskImage23PremiumEnu.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0
  Path = Binary.OOINS.DLL
  Size = 2626664
  Packed Size = 2629632
  Created =
  Modified =

  Path = !RemoveRegistry
  Size = 20
  Packed Size = 64
  Created =
  Modified =

  Path = !ServiceConfig
  Size = 24
  Packed Size = 64
  Created =
  Modified =

  Path = !ServiceControl
  Size = 12
  Packed Size = 64
  Created =
  Modified =

  Path = !ServiceInstall
  Size = 32
  Packed Size = 64
  Created =
  Modified =

  Path = Binary.WixUIWixca
  Size = 135440
  Packed Size = 139264
  Created =
  Modified =

  Path = !LaunchCondition
  Size = 12
  Packed Size = 64
  Created =
  Modified =

  Path = !AdminUISequence
  Size = 42
  Packed Size = 64
  Created =
  Modified =

  Path = !ControlCondition
  Size = 424
  Packed Size = 448
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_New
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Up
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = !FeatureComponents
  Size = 96
  Packed Size = 128
  Created =
  Modified =

  Path = !InstallUISequence
  Size = 108
  Packed Size = 128
  Created =
  Modified =

  Path = Icon.DiskImageIcon.exe
  Size = 285478
  Packed Size = 286720
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Info
  Size = 1078
  Packed Size = 1088
  Created =
  Modified =

  Path = !AdminExecuteSequence
  Size = 48
  Packed Size = 64
  Created =
  Modified =

  Path = !AdvtExecuteSequence
  Size = 48
  Packed Size = 64
  Created =
  Modified =

  Path = !WixCloseApplication
  Size = 104
  Packed Size = 128
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Banner
  Size = 85896
  Packed Size = 86016
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Dialog
  Size = 615320
  Packed Size = 618496
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Exclam
  Size = 766
  Packed Size = 768
  Created =
  Modified =

  Path = !InstallExecuteSequence
  Size = 240
  Packed Size = 256
  Created =
  Modified =

  Path = [5]DigitalSignature
  Size = 13431
  Packed Size = 16384
  Created =
  Modified =

  Path = [5]SummaryInformation
  Size = 500
  Packed Size = 512
  Created =
  Modified =

  Path = [5]MsiDigitalSignatureEx
  Size = 32
  Packed Size = 64
  Created =
  Modified =

- Static extraction exit code: 0
- Extracted file count: 58
  - !_Columns (1864 bytes)
  - !_StringData (134859 bytes)
  - !_StringPool (11660 bytes)
  - !_Tables (84 bytes)
  - !_Validation (5640 bytes)
  - !ActionText (420 bytes)
  - !AdminExecuteSequence (48 bytes)
  - !AdminUISequence (42 bytes)
  - !AdvtExecuteSequence (48 bytes)
  - !AppSearch (4 bytes)
  - !Binary (36 bytes)
  - !CheckBox (8 bytes)
  - !Component (288 bytes)
  - !Control (5486 bytes)
  - !ControlCondition (424 bytes)
  - !ControlEvent (1308 bytes)
  - !CustomAction (252 bytes)
  - !Dialog (484 bytes)
  - !Directory (168 bytes)
  - !Error (652 bytes)
  - !EventMapping (40 bytes)
  - !Feature (16 bytes)
  - !FeatureComponents (96 bytes)
  - !File (15920 bytes)
  - !Icon (4 bytes)
  - !InstallExecuteSequence (240 bytes)
  - !InstallUISequence (108 bytes)
  - !LaunchCondition (12 bytes)
  - !Media (14 bytes)
  - !MsiFileHash (480 bytes)
  - !Property (84 bytes)
  - !RadioButton (36 bytes)
  - !Registry (48 bytes)
  - !RegLocator (10 bytes)
  - !RemoveFile (50 bytes)
  - !RemoveRegistry (20 bytes)
  - !ServiceConfig (24 bytes)
  - !ServiceControl (12 bytes)
  - !ServiceInstall (32 bytes)
  - !Shortcut (64 bytes)
  - !TextStyle (60 bytes)
  - !UIText (204 bytes)
  - !Upgrade (48 bytes)
  - !WixCloseApplication (104 bytes)
  - [5]DigitalSignature (13431 bytes)
  - [5]MsiDigitalSignatureEx (32 bytes)
  - [5]SummaryInformation (500 bytes)
  - Binary.OOINS.DLL (2626664 bytes)
  - Binary.WixCA (240408 bytes)
  - Binary.WixUI_Bmp_Banner (85896 bytes)
  - Binary.WixUI_Bmp_Dialog (615320 bytes)
  - Binary.WixUI_Bmp_New (318 bytes)
  - Binary.WixUI_Bmp_Up (318 bytes)
  - Binary.WixUI_Ico_Exclam (766 bytes)
  - Binary.WixUI_Ico_Info (1078 bytes)
  - Binary.WixUIWixca (135440 bytes)
  - Data.cab (98851753 bytes)
  - Icon.DiskImageIcon.exe (285478 bytes)
- Installer marker candidates: NullsoftInst|Nullsoft Install System|NSIS; O&O Setup|OOSetup|O&O Software Setup; msiexec.exe|Windows Installer

## O&O DiskCommander — OODiskCommander5PremiumEnu.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0
  Path = !EventMapping
  Size = 104
  Packed Size = 128
  Created =
  Modified =

  Path = Icon.OODCIcon.exe
  Size = 285478
  Packed Size = 286720
  Created =
  Modified =

  Path = Binary.WixUIWixca
  Size = 135440
  Packed Size = 139264
  Created =
  Modified =

  Path = !LaunchCondition
  Size = 12
  Packed Size = 64
  Created =
  Modified =

  Path = !AdminUISequence
  Size = 60
  Packed Size = 64
  Created =
  Modified =

  Path = !ControlCondition
  Size = 456
  Packed Size = 512
  Created =
  Modified =

  Path = !ModuleSignature
  Size = 6
  Packed Size = 64
  Created =
  Modified =

  Path = !ModuleComponents
  Size = 48
  Packed Size = 64
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_New
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Up
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = !FeatureComponents
  Size = 40
  Packed Size = 64
  Created =
  Modified =

  Path = !InstallUISequence
  Size = 120
  Packed Size = 128
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Info
  Size = 1078
  Packed Size = 1088
  Created =
  Modified =

  Path = !AdminExecuteSequence
  Size = 66
  Packed Size = 128
  Created =
  Modified =

  Path = !AdvtExecuteSequence
  Size = 66
  Packed Size = 128
  Created =
  Modified =

  Path = !WixCloseApplication
  Size = 52
  Packed Size = 64
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Banner
  Size = 85896
  Packed Size = 86016
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Dialog
  Size = 615320
  Packed Size = 618496
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Exclam
  Size = 766
  Packed Size = 768
  Created =
  Modified =

  Path = !InstallExecuteSequence
  Size = 186
  Packed Size = 192
  Created =
  Modified =

  Path = [5]DigitalSignature
  Size = 11585
  Packed Size = 12288
  Created =
  Modified =

  Path = [5]SummaryInformation
  Size = 520
  Packed Size = 576
  Created =
  Modified =

  Path = [5]MsiDigitalSignatureEx
  Size = 32
  Packed Size = 64
  Created =
  Modified =

  Path = Binary.WixCA.6FE72086_B0AF_4220_9E46_5B6FC038D74E
  Size = 240408
  Packed Size = 241664
  Created =
  Modified =

  Path = Icon.OODCIcon.6FE72086_B0AF_4220_9E46_5B6FC038D74E.exe
  Size = 285478
  Packed Size = 286720
  Created =
  Modified =

- Static extraction exit code: 0
- Extracted file count: 57
  - !_Columns (1640 bytes)
  - !_StringData (108200 bytes)
  - !_StringPool (8136 bytes)
  - !_Tables (80 bytes)
  - !_Validation (5208 bytes)
  - !ActionText (420 bytes)
  - !AdminExecuteSequence (66 bytes)
  - !AdminUISequence (60 bytes)
  - !AdvtExecuteSequence (66 bytes)
  - !AppSearch (16 bytes)
  - !Binary (36 bytes)
  - !CheckBox (8 bytes)
  - !Component (120 bytes)
  - !Control (5902 bytes)
  - !ControlCondition (456 bytes)
  - !ControlEvent (1380 bytes)
  - !CustomAction (132 bytes)
  - !Dialog (484 bytes)
  - !Directory (126 bytes)
  - !Error (652 bytes)
  - !EventMapping (104 bytes)
  - !Feature (16 bytes)
  - !FeatureComponents (40 bytes)
  - !File (7320 bytes)
  - !Icon (8 bytes)
  - !InstallExecuteSequence (186 bytes)
  - !InstallUISequence (120 bytes)
  - !LaunchCondition (12 bytes)
  - !Media (14 bytes)
  - !ModuleComponents (48 bytes)
  - !ModuleSignature (6 bytes)
  - !MsiFileHash (200 bytes)
  - !Property (132 bytes)
  - !RadioButton (36 bytes)
  - !Registry (24 bytes)
  - !RegLocator (40 bytes)
  - !RemoveFile (20 bytes)
  - !Shortcut (96 bytes)
  - !TextStyle (36 bytes)
  - !UIText (204 bytes)
  - !Upgrade (48 bytes)
  - !WixCloseApplication (52 bytes)
  - [5]DigitalSignature (11585 bytes)
  - [5]MsiDigitalSignatureEx (32 bytes)
  - [5]SummaryInformation (520 bytes)
  - Binary.WixCA (240408 bytes)
  - Binary.WixCA.6FE72086_B0AF_4220_9E46_5B6FC038D74E (240408 bytes)
  - Binary.WixUI_Bmp_Banner (85896 bytes)
  - Binary.WixUI_Bmp_Dialog (615320 bytes)
  - Binary.WixUI_Bmp_New (318 bytes)
  - Binary.WixUI_Bmp_Up (318 bytes)
  - Binary.WixUI_Ico_Exclam (766 bytes)
  - Binary.WixUI_Ico_Info (1078 bytes)
  - Binary.WixUIWixca (135440 bytes)
  - Data.cab (65388060 bytes)
  - Icon.OODCIcon.6FE72086_B0AF_4220_9E46_5B6FC038D74E.exe (285478 bytes)
  - Icon.OODCIcon.exe (285478 bytes)
- Installer marker candidates: NullsoftInst|Nullsoft Install System|NSIS; O&O Setup|OOSetup|O&O Software Setup; msiexec.exe|Windows Installer

## O&O Defrag — OOD32Professional64Enu.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0

  7-Zip 26.05 (x64) : Copyright (c) 1999-2026 Igor Pavlov : 2026-10-21

  Scanning the drive for archives:
  1 file, 26193016 bytes (25 MiB)

  Listing archive: D:\a\_temp\oo-package-layout\OOD32Professional64Enu.exe

  --
  Path = D:\a\_temp\oo-package-layout\OOD32Professional64Enu.exe
  Type = PE
  Physical Size = 26193016
  CPU = x86
  Characteristics = Executable 32-bit
  Created = 2024-09-09 09:46:43
  Headers Size = 1024
  Checksum = 26220500
  Name = Stub.exe
  Image Size = 778240
  Section Alignment = 4096
  File Alignment = 512
  Code Size = 305664
  Initialized Data Size = 457216
  Uninitialized Data Size = 0
  Linker Version = 14.38
  OS Version = 6.0
  Image Version = 0.0
  Subsystem Version = 6.0
  Subsystem = Windows GUI
  DLL Characteristics = Relocated NX-Compatible TerminalServerAware
  Stack Reserve = 1048576
  Stack Commit = 4096
  Heap Reserve = 1048576
  Heap Commit = 4096
  Virtual Address = 0x400000
  Comment =
  {
  FileVersion: 32.1.26138.0
  FileVersion: 32.1.26138
  FileVersion: 1.0.0.66
  FileVersion: 6.0.242
  FileVersion: 1.0.0.1
  ProductVersion: 32.1.26138.0
  ProductVersion: 32.1.26138
  ProductVersion: 1.0.1065.0
  ProductVersion: 6.0.242
  ProductVersion: 1.0.0.1
  CompanyName: O&O Software GmbH
  CompanyName: TODO: <Company name>
  Comments: A:1000$L:1033$P:60
  Comments: A:1000$L:1031$O:MultiArch$P:60
  Comments: A:1000$L:1031$P:500$O:MultiArch
  FileDescription: O&O Defrag Setup
  FileDescription:
  FileDescription: TODO: <File description>
  InternalName: Stub.exe
  InternalName: stub.exe
  LegalCopyright: O&O Software GmbH
  LegalCopyright: Copyright (C) 2012
  LegalCopyright: Copyright (C) 2013
  OriginalFilename: Stub.exe
  OriginalFilename: stub.exe
  ProductName: O&O Defrag Professional
  ProductName: O&O SafeErase Professional
  ProductName: TODO: <Product name>
  Data Directories: 16
  {
  index=1 name=IMPORT VA=0x5B44C Size=260
  index=2 name=RESOURCE VA=0x5F000 Size=373252
  index=4 name=SECURITY VA=0x18F7810 Size=13416
  index=5 name=BASERELOC VA=0xBB000 Size=11892
  index=6 name=DEBUG VA=0x58240 Size=84
  index=10 name=LOAD_CONFIG VA=0x58180 Size=64
  index=12 name=IAT VA=0x4C000 Size=740
  }
  }
  ----
  Path = [0]
  Size = 25415696
  Packed Size = 25415696
  Virtual Size = 25415696
  Offset = 763904
  --
  Path = [0]
  Type = Cab
  Physical Size = 25415696
  Method = MSZip
  Blocks = 1
  Volumes = 1
  Volume Index = 0
  ID = 0

  ----------
  Path = setup.msi
  Size = 15622144
  Modified = 2026-10-01 17:56:08
  Attributes = AT
  Method = MSZip
  Block = 0

  Path = setup_arm64.msi
  Size = 16044032
  Modified = 2026-10-01 17:56:56
  Attributes = AT
  Method = MSZip
  Block = 0

- Static extraction exit code: 0
- Extracted file count: 2
  - setup_arm64.msi (16044032 bytes)
  - setup.msi (15622144 bytes)
- Installer marker candidates: O&O Setup|OOSetup|O&O Software Setup; msiexec.exe|Windows Installer

## O&O SafeErase — OOSafeErase22Professional64Enu.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0
  Path = !LaunchCondition
  Size = 16
  Packed Size = 64
  Created =
  Modified =

  Path = !AdminUISequence
  Size = 66
  Packed Size = 128
  Created =
  Modified =

  Path = !ControlCondition
  Size = 552
  Packed Size = 576
  Created =
  Modified =

  Path = !ModuleSignature
  Size = 60
  Packed Size = 64
  Created =
  Modified =

  Path = !ModuleComponents
  Size = 168
  Packed Size = 192
  Created =
  Modified =

  Path = !MsiServiceConfig
  Size = 14
  Packed Size = 64
  Created =
  Modified =

  Path = Binary.SetupActions
  Size = 117864
  Packed Size = 118784
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_New
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Up
  Size = 318
  Packed Size = 320
  Created =
  Modified =

  Path = !FeatureComponents
  Size = 120
  Packed Size = 128
  Created =
  Modified =

  Path = !InstallUISequence
  Size = 144
  Packed Size = 192
  Created =
  Modified =

  Path = Icon.SafeEraseIcon.exe
  Size = 285478
  Packed Size = 286720
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Info
  Size = 1078
  Packed Size = 1088
  Created =
  Modified =

  Path = !AdminExecuteSequence
  Size = 72
  Packed Size = 128
  Created =
  Modified =

  Path = !AdvtExecuteSequence
  Size = 72
  Packed Size = 128
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Banner
  Size = 85896
  Packed Size = 86016
  Created =
  Modified =

  Path = Binary.WixUI_Bmp_Dialog
  Size = 615320
  Packed Size = 618496
  Created =
  Modified =

  Path = Binary.WixUI_Ico_Exclam
  Size = 766
  Packed Size = 768
  Created =
  Modified =

  Path = !InstallExecuteSequence
  Size = 288
  Packed Size = 320
  Created =
  Modified =

  Path = [5]DigitalSignature
  Size = 13431
  Packed Size = 16384
  Created =
  Modified =

  Path = [5]SummaryInformation
  Size = 520
  Packed Size = 576
  Created =
  Modified =

  Path = [5]MsiDigitalSignatureEx
  Size = 32
  Packed Size = 64
  Created =
  Modified =

  Path = Binary.WixCA.46D57611_57FC_48D0_817D_74CB335699A8
  Size = 240408
  Packed Size = 241664
  Created =
  Modified =

  Path = Icon.SafeEraseIcon.7A5DA94B_6F1D_4767_BB64_4AE745F78CB0.exe
  Size = 285478
  Packed Size = 286720
  Created =
  Modified =

  Path = Icon.FileShredderIcon.54F04CAE_68A2_4198_B1F4_CDFD267A763B.exe
  Size = 285478
  Packed Size = 286720
  Created =
  Modified =

- Static extraction exit code: 0
- Extracted file count: 63
  - !_Columns (1872 bytes)
  - !_StringData (143998 bytes)
  - !_StringPool (10432 bytes)
  - !_Tables (88 bytes)
  - !_Validation (6024 bytes)
  - !ActionText (420 bytes)
  - !AdminExecuteSequence (72 bytes)
  - !AdminUISequence (66 bytes)
  - !AdvtExecuteSequence (72 bytes)
  - !AppSearch (28 bytes)
  - !Binary (40 bytes)
  - !CheckBox (12 bytes)
  - !CompLocator (6 bytes)
  - !Component (360 bytes)
  - !Control (6110 bytes)
  - !ControlCondition (552 bytes)
  - !ControlEvent (1692 bytes)
  - !CustomAction (336 bytes)
  - !Dialog (484 bytes)
  - !Directory (228 bytes)
  - !Error (652 bytes)
  - !EventMapping (104 bytes)
  - !Feature (64 bytes)
  - !FeatureComponents (120 bytes)
  - !File (10940 bytes)
  - !Icon (12 bytes)
  - !InstallExecuteSequence (288 bytes)
  - !InstallUISequence (144 bytes)
  - !LaunchCondition (16 bytes)
  - !Media (14 bytes)
  - !ModuleComponents (168 bytes)
  - !ModuleSignature (60 bytes)
  - !MsiFileHash (440 bytes)
  - !MsiServiceConfig (14 bytes)
  - !Property (104 bytes)
  - !RadioButton (36 bytes)
  - !Registry (120 bytes)
  - !RegLocator (60 bytes)
  - !RemoveFile (20 bytes)
  - !ServiceConfig (24 bytes)
  - !ServiceControl (12 bytes)
  - !ServiceInstall (32 bytes)
  - !Shortcut (128 bytes)
  - !TextStyle (36 bytes)
  - !UIText (204 bytes)
  - !Upgrade (64 bytes)
  - [5]DigitalSignature (13431 bytes)
  - [5]MsiDigitalSignatureEx (32 bytes)
  - [5]SummaryInformation (520 bytes)
  - Binary.SetupActions (117864 bytes)
  - Binary.WixCA (240408 bytes)
  - Binary.WixCA.46D57611_57FC_48D0_817D_74CB335699A8 (240408 bytes)
  - Binary.WixUI_Bmp_Banner (85896 bytes)
  - Binary.WixUI_Bmp_Dialog (615320 bytes)
  - Binary.WixUI_Bmp_New (318 bytes)
  - Binary.WixUI_Bmp_Up (318 bytes)
  - Binary.WixUI_Ico_Exclam (766 bytes)
  - Binary.WixUI_Ico_Info (1078 bytes)
  - Binary.WixUIWixca (135440 bytes)
  - Data.cab (74019225 bytes)
  - Icon.FileShredderIcon.54F04CAE_68A2_4198_B1F4_CDFD267A763B.exe (285478 bytes)
  - Icon.SafeEraseIcon.7A5DA94B_6F1D_4767_BB64_4AE745F78CB0.exe (285478 bytes)
  - Icon.SafeEraseIcon.exe (285478 bytes)
- Installer marker candidates: NullsoftInst|Nullsoft Install System|NSIS; O&O Setup|OOSetup|O&O Software Setup; msiexec.exe|Windows Installer

## O&O RegEditor — OORegEditor.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\30999
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31000
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31001
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31002
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31003
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31004
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31005
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31006
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31007
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31008
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31009
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31010
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\GROUP_CURSOR\31011
  Size = 20
  Packed Size = 20
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1031\GROUP_ICON\128
  Size = 104
  Packed Size = 104
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1031\GROUP_ICON\129
  Size = 118
  Packed Size = 118
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\1033\MANIFEST\1
  Size = 805
  Packed Size = 805
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .reloc
  Size = 72104
  Packed Size = 72192
  Virtual Size = 72104
  Characteristics = InitializedData Discardable Read
  Offset = 8178688
  Virtual Address = 0x7D8000

  Path = CERTIFICATE
  Size = 13416
  Packed Size = 13416
  Virtual Size = 13416
  Characteristics =
  Offset = 8250880
  Virtual Address =

- Static extraction exit code: 0
- Extracted file count: 82
  - .data (38400 bytes)
  - .fptable (256 bytes)
  - .pdata (113976 bytes)
  - .rdata (754476 bytes)
  - .reloc (72104 bytes)
  - .text (2453028 bytes)
  - CERTIFICATE (13416 bytes)
  - .rsrc\1031\DLL\171 (2367080 bytes)
  - .rsrc\1031\DLL\172 (2359912 bytes)
  - .rsrc\1031\GROUP_ICON\128 (104 bytes)
  - .rsrc\1031\GROUP_ICON\129 (118 bytes)
  - .rsrc\1031\ICON\1.ico (3774 bytes)
  - .rsrc\1031\ICON\10.ico (2238 bytes)
  - .rsrc\1031\ICON\11.ico (1406 bytes)
  - .rsrc\1031\ICON\12 (6244 bytes)
  - .rsrc\1031\ICON\13.ico (9662 bytes)
  - .rsrc\1031\ICON\14.ico (4286 bytes)
  - .rsrc\1031\ICON\15.ico (1150 bytes)
  - .rsrc\1031\ICON\2.ico (2238 bytes)
  - .rsrc\1031\ICON\3.ico (1406 bytes)
  - .rsrc\1031\ICON\4 (9457 bytes)
  - .rsrc\1031\ICON\5.ico (9662 bytes)
  - .rsrc\1031\ICON\6.ico (4286 bytes)
  - .rsrc\1031\ICON\7.ico (1150 bytes)
  - .rsrc\1031\ICON\8 (5541 bytes)
  - .rsrc\1031\ICON\9.ico (3774 bytes)
  - .rsrc\1033\string.txt (8252 bytes)
  - .rsrc\1033\version.txt (1790 bytes)
  - .rsrc\1033\ACCELERATOR\30997 (24 bytes)
  - .rsrc\1033\BITMAP\30994.bmp (198 bytes)
  - .rsrc\1033\BITMAP\30996.bmp (338 bytes)
  - .rsrc\1033\CURSOR\16 (308 bytes)
  - .rsrc\1033\CURSOR\17 (180 bytes)
  - .rsrc\1033\CURSOR\18 (308 bytes)
  - .rsrc\1033\CURSOR\19 (180 bytes)
  - .rsrc\1033\CURSOR\20 (308 bytes)
  - .rsrc\1033\CURSOR\21 (180 bytes)
  - .rsrc\1033\CURSOR\22 (308 bytes)
  - .rsrc\1033\CURSOR\23 (180 bytes)
  - .rsrc\1033\CURSOR\24 (308 bytes)
  - .rsrc\1033\CURSOR\25 (180 bytes)
  - .rsrc\1033\CURSOR\26 (308 bytes)
  - .rsrc\1033\CURSOR\27 (308 bytes)
  - .rsrc\1033\CURSOR\28 (308 bytes)
  - .rsrc\1033\CURSOR\29 (308 bytes)
  - .rsrc\1033\CURSOR\30 (308 bytes)
  - .rsrc\1033\CURSOR\31 (308 bytes)
  - .rsrc\1033\CURSOR\32 (308 bytes)
  - .rsrc\1033\CURSOR\33 (308 bytes)
  - .rsrc\1033\CURSOR\34 (308 bytes)
  - .rsrc\1033\CURSOR\35 (308 bytes)
  - .rsrc\1033\CURSOR\36 (308 bytes)
  - .rsrc\1033\CURSOR\37 (308 bytes)
  - .rsrc\1033\CURSOR\38 (308 bytes)
  - .rsrc\1033\CURSOR\39 (308 bytes)
  - .rsrc\1033\CURSOR\40 (308 bytes)
  - .rsrc\1033\CURSOR\41 (180 bytes)
  - .rsrc\1033\DIALOG\30721 (232 bytes)
  - .rsrc\1033\DIALOG\30722 (418 bytes)
  - .rsrc\1033\DIALOG\30723 (346 bytes)
  - .rsrc\1033\DIALOG\30734 (52 bytes)
  - .rsrc\1033\GROUP_CURSOR\30977 (34 bytes)
  - .rsrc\1033\GROUP_CURSOR\30978 (34 bytes)
  - .rsrc\1033\GROUP_CURSOR\30979 (34 bytes)
  - .rsrc\1033\GROUP_CURSOR\30980 (34 bytes)
  - .rsrc\1033\GROUP_CURSOR\30981 (34 bytes)
  - .rsrc\1033\GROUP_CURSOR\30982 (34 bytes)
  - .rsrc\1033\GROUP_CURSOR\30998 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\30999 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31000 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31001 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31002 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31003 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31004 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31005 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31006 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31007 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31008 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31009 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31010 (20 bytes)
  - .rsrc\1033\GROUP_CURSOR\31011 (20 bytes)
  - .rsrc\1033\MANIFEST\1 (805 bytes)
- Installer marker candidates: (none found)

## O&O DeskInfo — OODeskInfo2.exe
- 7-Zip test exit code: 0
- 7-Zip list exit code: 0
  Packed Size = 38912
  Virtual Size = 130900
  Characteristics = InitializedData Read Write
  Offset = 7915008
  Virtual Address = 0x78F000

  Path = .pdata
  Size = 221376
  Packed Size = 221696
  Virtual Size = 221376
  Characteristics = InitializedData Read
  Offset = 7953920
  Virtual Address = 0x7AF000

  Path = .didat
  Size = 56
  Packed Size = 512
  Virtual Size = 56
  Characteristics = InitializedData Read Write
  Offset = 8175616
  Virtual Address = 0x7E6000

  Path = Section
  Size = 8
  Packed Size = 512
  Virtual Size = 8
  Characteristics = InitializedData Read Write
  Offset = 8176128
  Virtual Address = 0x7E7000

  Path = _RDATA
  Size = 78344
  Packed Size = 78848
  Virtual Size = 78344
  Characteristics = InitializedData Read
  Offset = 8176640
  Virtual Address = 0x7E8000

  Path = .rsrc\version.txt
  Size = 1858
  Packed Size = 1858
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\1.ico
  Size = 1150
  Packed Size = 1128
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\2.ico
  Size = 4286
  Packed Size = 4264
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\3.ico
  Size = 9662
  Packed Size = 9640
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\ICON\4.ico
  Size = 270398
  Packed Size = 270376
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\RCDATA\CLRDEBUGINFO
  Size = 36
  Packed Size = 36
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\RCDATA\CLRDEBUGINFOWINDOWSAMD64
  Size = 36
  Packed Size = 36
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\RCDATA\MINIDUMP_EMBEDDED_AUXILIARY_PROVIDER
  Size = 1346912
  Packed Size = 1346912
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\GROUP_ICON\32512
  Size = 62
  Packed Size = 62
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .rsrc\MANIFEST\1
  Size = 4066
  Packed Size = 4066
  Virtual Size =
  Characteristics =
  Offset =
  Virtual Address =

  Path = .reloc
  Size = 32316
  Packed Size = 32768
  Virtual Size = 32316
  Characteristics = InitializedData Discardable Read
  Offset = 9893888
  Virtual Address = 0x98C000

  Path = CERTIFICATE
  Size = 11568
  Packed Size = 11568
  Virtual Size = 11568
  Characteristics =
  Offset = 79977048
  Virtual Address =

  Path = [0]
  Size = 70050392
  Packed Size = 70050392
  Virtual Size = 70050392
  Characteristics =
  Offset = 9926656
  Virtual Address =

  Path = .rsrc_1
  Size = 246
  Packed Size = 246
  Virtual Size = 246
  Characteristics =
  Offset = 9893642
  Virtual Address =

- Static extraction exit code: 0
- Extracted file count: 22
  - _RDATA (78344 bytes)
  - .CLR_UEF (221 bytes)
  - .data (38912 bytes)
  - .didat (56 bytes)
  - .pdata (221376 bytes)
  - .rdata (1567332 bytes)
  - .reloc (32316 bytes)
  - .rsrc_1 (246 bytes)
  - .text (6345436 bytes)
  - [0] (70050392 bytes)
  - CERTIFICATE (11568 bytes)
  - Section (8 bytes)
  - .rsrc\version.txt (1858 bytes)
  - .rsrc\GROUP_ICON\32512 (62 bytes)
  - .rsrc\ICON\1.ico (1150 bytes)
  - .rsrc\ICON\2.ico (4286 bytes)
  - .rsrc\ICON\3.ico (9662 bytes)
  - .rsrc\ICON\4.ico (270398 bytes)
  - .rsrc\MANIFEST\1 (4066 bytes)
  - .rsrc\RCDATA\CLRDEBUGINFO (36 bytes)
  - .rsrc\RCDATA\CLRDEBUGINFOWINDOWSAMD64 (36 bytes)
  - .rsrc\RCDATA\MINIDUMP_EMBEDDED_AUXILIARY_PROVIDER (1346912 bytes)
- Installer marker candidates: NullsoftInst|Nullsoft Install System|NSIS

---

## 2026-11-16-oo-products-static-inspection

# O&O products — official download static inspection

Date: 2026-11-16

Files were downloaded from O&O official download hosts. No product executable or installer was executed.

Detect It Easy release: 4.0.0

## O&O DiskRecovery
- Product page version: 14.0.17
- Direct URL: https://dl5.oo-software.com/files/oodiskrecovery14/140/OODiskRecovery1464Enu.exe
- Filename: OODiskRecovery1464Enu.exe
- Size: 13792632 bytes
- SHA-256: 3f14c40d8ad7e88f1042411e15cf5499a88e03245ab2f54afdbda3b8c85bd1e0
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 14.0.17
- Product name: O&O DiskRecovery
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE32
      Operation system: Windows (Vista) [I386, 32-bit]
      Linker: Microsoft Linker (14.27.29110)
      Compiler: Microsoft Visual C/C++ (2017, 15.5-6, by EP)
      Language: C++
      Tool: Microsoft Visual Studio (2019, 16.7-16.8)
      Sign tool: Windows Authenticode (2.0) [PKCS #7, after overlay]
      (Heur) Malware: Anomalous build info [May be infected, be careful!]
      (Heur) Packer: Generic [Overlay high entropy]
      Debug data: Records [CodeView, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]


## O&O AutoBackup
- Product page version: 8.2.1014
- Direct URL: https://dl5.oo-software.com/files/ooautobackup8/82/OOAutoBackup8.exe
- Filename: OOAutoBackup8.exe
- Size: 91855664 bytes
- SHA-256: ef6f39e4503f60561cadd87af5ff033de7cad3d22a70fc220e6ea9f8402ac201
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 8.2.1014.0
- Product name: O&O AutoBackup
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE64
      Operation system: Windows (Vista) [AMD64, 64-bit]
      Linker: Microsoft Linker (14.50.35228)
      Compiler: Microsoft Visual C/C++ (19.50.35228) [LTCG/C++]
      Language: C++
      Library: Brotli [static]
      Tool: Microsoft Visual Studio (2026, 18.0-18.3)
      Sign tool: Windows Authenticode (2.0) [PKCS #7, after overlay]
      Packer: .NET single-file bundle [Manifest 6.0]
      (Heur) Packer: Generic [Sections like a protector + Embedded PE in resources + Overlay high entropy]
      Debug data: Records [CodeView, Ext-DLL Characteristics, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]


## O&O DiskImage
- Product page version: 23.2.26060
- Direct URL: https://dl5.oo-software.com/files/oodiskimage23/232/OODiskImage23PremiumEnu.exe
- Filename: OODiskImage23PremiumEnu.exe
- Size: 103958632 bytes
- SHA-256: 6052faaa5a80e094d7b71b4eea52fc594e6bb9d5d15c1bb99e412253b407a164
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 6.0.242
- Product name: O&O DiskImage
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE32
      Operation system: Windows (Vista) [I386, 32-bit]
      Linker: Microsoft Linker (14.38.33141)
      Compiler: Microsoft Visual C/C++ (2017, 15.5-6, by EP)
      Language: C++
      Tool: Microsoft Visual Studio (2022, 17.8)
      Sign tool: Windows Authenticode (2.0) [PKCS #7, after overlay]
      (Heur) Malware: Anomalous build info [May be infected, be careful!]
      (Heur) Packer: Generic [Overlay high entropy]
      Debug data: Records [CodeView, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]


## O&O DiskCommander
- Product page version: 5.1.1020
- Direct URL: https://dl5.oo-software.com/files/oodiskcommander5/510/OODiskCommander5PremiumEnu.exe
- Filename: OODiskCommander5PremiumEnu.exe
- Size: 68291376 bytes
- SHA-256: 43b69df5f57a8e828d5deff1e7cde935aa7c3e86003ea19fcff76b6d9283a700
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 5.1.1020
- Product name: O&O DiskCommander
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE32
      Operation system: Windows (Vista) [I386, 32-bit]
      Linker: Microsoft Linker (14.26.28806)
      Compiler: Microsoft Visual C/C++ (2017, 15.5-6, by EP)
      Language: C++
      Tool: Microsoft Visual Studio (2019, 16.6)
      Sign tool: Windows Authenticode (2.0) [PKCS #7, after overlay]
      (Heur) Malware: Anomalous build info [May be infected, be careful!]
      (Heur) Packer: Generic [Overlay high entropy]
      Debug data: Records [CodeView, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]


## O&O Defrag
- Product page version: 32.1.26138
- Direct URL: https://dl5.oo-software.com/files/oodefrag32/321/OOD32Professional64Enu.exe
- Filename: OOD32Professional64Enu.exe
- Size: 26193016 bytes
- SHA-256: 5bee1c7375d44fe0959aeeadbd9322de8f32d41698da8e06cd0480dfe44a4680
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 32.1.26138
- Product name: O&O Defrag Professional
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE32
      Operation system: Windows (Vista) [I386, 32-bit]
      Linker: Microsoft Linker (14.38.33140)
      Compiler: Microsoft Visual C/C++ (2017, 15.5-6, by EP)
      Language: C++
      Tool: Microsoft Visual Studio (2022, 17.8)
      Sign tool: Windows Authenticode (2.0) [PKCS #7, after overlay]
      (Heur) Malware: Anomalous build info [May be infected, be careful!]
      (Heur) Packer: Generic [Overlay high entropy]
      Debug data: Records [CodeView, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]
      Archive: Microsoft Cabinet File (1.03) [MSZip, 80.3%, 2 files]


## O&O SafeErase
- Product page version: 22.0.26169
- Direct URL: https://dl5.oo-software.com/files/oosafeerase22/220/OOSafeErase22Professional64Enu.exe
- Filename: OOSafeErase22Professional64Enu.exe
- Size: 77432424 bytes
- SHA-256: c821f7c383fbc07309a91a1c4dc0fd991b2a784ffdb38f3a0542567944286012
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 22.0.26169
- Product name: O&O SafeErase Professional
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE32
      Operation system: Windows (Vista) [I386, 32-bit]
      Linker: Microsoft Linker (14.44.35222)
      Compiler: Microsoft Visual C/C++ (2017, 15.5-6, by EP)
      Language: C++
      Tool: Microsoft Visual Studio (2022, 17.14)
      Sign tool: Windows Authenticode (2.0) [PKCS #7, after overlay]
      (Heur) Malware: Anomalous build info [May be infected, be careful!]
      (Heur) Packer: Generic [Overlay high entropy]
      Debug data: Records [CodeView, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]


## O&O RegEditor
- Product page version: 16.1.6660
- Direct URL: https://dl5.oo-software.com/files/ooregeditor16/161/OORegEditor.exe
- Filename: OORegEditor.exe
- Size: 15806568 bytes
- SHA-256: b30c6596438fdc845333ff55db92107b64dae5c546b45d2a31cbb53ab5ab3b29
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 16.1.6660.0
- Product name: O&O RegEditor
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE32
      Operation system: Windows (Vista) [I386, 32-bit]
      Linker: Microsoft Linker (14.44.35217)
      Compiler: Microsoft Visual C/C++ (2017, 15.5-6, by EP)
      Language: C++
      Library: Microsoft Desktop Window Manager API
      Tool: Microsoft Visual Studio (2022, 17.14)
      Sign tool: Windows Authenticode (2.0) [PKCS #7]
      (Heur) Packer: Generic [Embedded PE in resources]
      Debug data: Records [CodeView, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]
      (Heur) Licensing: Contains [Strings]


## O&O DeskInfo
- Product page version: 2.0.1033
- Direct URL: https://dl5.oo-software.com/files/oodeskinfo2/OODeskInfo2.exe
- Filename: OODeskInfo2.exe
- Size: 79988616 bytes
- SHA-256: 17d9fb578808517d0c0473522cf3c6e856637ecd424d5f1e4c0f0c4ec0d3df22
- Authenticode: Valid
- Signer: CN=O&O Software GmbH, O=O&O Software GmbH, L=Berlin, S=Berlin, C=DE
- File version: 2.0.1033.1
- Product name: O&O DeskInfo
- Static Detect It Easy output:
  MSDOS
      Operation system: MS-DOS [8086, 16-bit]
  PE64
      Operation system: Windows (Vista) [AMD64, 64-bit]
      Linker: Microsoft Linker (14.44.35209)
      Compiler: Microsoft Visual C/C++ (19.44.35209) [LTCG/C++]
      Language: C++
      Tool: Microsoft Visual Studio (2022, 17.14)
      Sign tool: Windows Authenticode (2.0) [PKCS #7, after overlay]
      Packer: .NET single-file bundle [Manifest 6.0]
      (Heur) Packer: Generic [Sections like a protector + Embedded PE in resources + Overlay high entropy]
      Debug data: Records [CodeView, VC Feature, POGO]
      (Heur) Debug data: Contains [Absolute PDB path]

---

## 2026-11-18-orfeo-portable-temp-test

# Orfeo Portable TEMP runtime test — 2026-11-18

## Result

**Passed.** GitHub Actions run [44318206990](https://github.com/kiro5678/kirobucket/actions/runs/44318206990) launched the official Windows Portable asset from the existing Scoop manifest on a Windows Server 2025 runner.

## Asset verification

- Manifest: `bucket/orfeo.json`
- Version: `1.7.3`
- Official asset: `Orfeo-1.7.3-portable.exe`
- Downloaded size: `143,806,967` bytes
- Manifest SHA-256: `39b7a44b730cab44033defe82d63a05b0b3b087543f5e05e5e448d1313a7125f`
- Downloaded SHA-256: `39b7a44b730cab44033defe82d63a05b0b3b087543f5e05e5e448d1313a7125f`
- Hash result: exact match

## Runtime observation

The workflow redirected the launched process's `TEMP` and `TMP` environment variables to an isolated directory and monitored it while Orfeo was running.

Observed evidence:

- 2 temporary directories were created under the isolated TEMP.
- 6 executable files appeared under those directories, including the extracted `Orfeo.exe`, `resources\\elevate.exe`, and `resources\\native\\orfeo-review.exe`.
- 4 `Orfeo.exe` processes were observed with executable paths inside the isolated TEMP directory.
- 197 files were present under isolated TEMP at the end of the observation window.
- The launcher remained running during the 40-second observation window.

The output included paths of the form:

```text
...\\isolated-temp\\3LzsMVJaiAJKj6ozAN180yZ2atH\\Orfeo.exe
...\\isolated-temp\\nsaB9FB.tmp\\7z-out\\Orfeo.exe
```

## Conclusion and scope

Orfeo's single-file Portable launcher **extracts its application payload to TEMP at runtime** and runs the app from the extracted path.

This does not mean Scoop unpacks the downloaded file during `scoop install`. Scoop's manifest still downloads one EXE directly into its managed app directory. The `Orfeo-Data` persistence entry concerns the separate user-data folder beside the portable launcher.

The workflow forcibly stopped the app processes and removed its isolated test directory in its cleanup block. Therefore, this run does **not** establish whether Orfeo automatically removes its temporary extraction after a normal user exit.

## Reproducibility

Workflow: [orfeo-portable-temp-test.yml](../../.github/workflows/orfeo-portable-temp-test.yml)

The workflow runs on changes to itself or `bucket/orfeo.json`, and it can also be started manually with `workflow_dispatch`.

---

## 2026-11-19-orfeo-scoop-extraction

# Orfeo Scoop payload extraction — 2026-11-19

## Decision

Use the official Windows Setup NSIS asset, not the Portable self-extracting EXE, for the Scoop manifest. The Setup package contains a nested archive with the complete app payload. Scoop can extract that payload into its version directory without running the vendor installer.

## Upstream files and hashes

| Asset | Size | SHA-256 | Result |
| --- | ---: | --- | --- |
| Orfeo-1.7.3-portable.exe | 143,806,967 bytes | 39b7a44b730cab44033defe82d63a05b0b3b087543f5e05e5e448d1313a7125f | Outer SFX extracts only four bootstrap files; app itself extracts under TEMP when launched |
| Orfeo-Setup-1.7.3.exe | 155,969,595 bytes | 4219b3e689ac5bb29949c1f378f665082f7379ab0ebe56a24bed94c506848728 | Outer NSIS plus nested app-64.7z extraction succeeds |

## Confirmed package layout

The official Setup NSIS container exposes $PLUGINSDIR/app-64.7z. Extracting that archive produces 96 application files, including:

- Orfeo.exe
- resources/app.asar
- resources/elevate.exe
- resources/native/orfeo-review.exe
- resources/native/orfeo_audio.node

## Manifest implementation

bucket/orfeo.json now:

1. Downloads Orfeo-Setup-1.7.3.exe#/dl.7z with its verified GitHub SHA-256.
2. Lets Scoop's normal extraction stage extract the outer NSIS container into the version directory.
3. Uses pre_install to run Expand-7zipArchive on $PLUGINSDIR/app-64.7z into the same version directory.
4. Checks for the app executable, Electron archive, and required native payload files before continuing.
5. Generates Orfeo.cmd, which sets PORTABLE_EXECUTABLE_DIR=%~dp0 and launches Orfeo.exe from the version directory.
6. Removes the temporary NSIS plugin directory and uninstaller remnants.
7. Persists Orfeo-Data, which is where Orfeo stores settings, demo data, and downloaded soundfonts in portable mode.
8. Exposes Orfeo.cmd through both Scoop's bin and Start Menu shortcut.

The wrapper is necessary because the application detects PORTABLE_EXECUTABLE_DIR to choose the location of Orfeo-Data. Running the extracted Orfeo.exe without that environment variable would use its normal installed-build user-data location.

## Workflow evidence

- Portable vs Setup extraction experiment: [run 44441542007](https://github.com/kiro5678/kirobucket/actions/runs/44441542007). Portable SFX extraction does not produce the full app tree; Setup outer NSIS extraction and nested app-64.7z extraction succeed; the extracted Orfeo application launches from the test app directory.
- Final manifest extraction / launcher / persistence test: [run 44442604728](https://github.com/kiro5678/kirobucket/actions/runs/44442604728). Verifies the exact Setup hash, executes the actual pre_install strings from bucket/orfeo.json, confirms all required application paths, confirms Orfeo runs from the Scoop app version directory rather than TEMP, and confirms data is written beneath the simulated Scoop persist location.
- Checkver: [run 44442734824](https://github.com/kiro5678/kirobucket/actions/runs/44442734824), passed in PowerShell 5.1 and PowerShell 7.
- Archive validation: [run 44442846830](https://github.com/kiro5678/kirobucket/actions/runs/44442846830), passed.
- Autoupdate validation: [run 44442938157](https://github.com/kiro5678/kirobucket/actions/runs/44442938157), passed.
- Manifest Pipeline: [run 44442604699](https://github.com/kiro5678/kirobucket/actions/runs/44442604699), passed.
- Separate Portable TEMP diagnostic: [run 44443082506](https://github.com/kiro5678/kirobucket/actions/runs/44443082506), passed after the diagnostic was decoupled from the Scoop manifest.

## Full Scoop lifecycle verification

The real Scoop CLI lifecycle workflow [run 44448560834](https://github.com/kiro5678/kirobucket/actions/runs/44448560834) passed on a Windows GitHub Actions runner using PowerShell 7. It installed the exact manifest from a local copy of the repository bucket, verified the actual extracted app files, generated `orfeo.cmd` shim, Start Menu shortcut, and Scoop-created `Orfeo-Data` Junction, then launched the app through that generated CMD shim.

On the first launch, four `Orfeo.exe` processes ran from `apps\\orfeo\\current` rather than the isolated TEMP directory, and 56 files appeared under `persist\\orfeo\\Orfeo-Data`. The workflow then ran a real `scoop uninstall orfeo`, confirmed the version directory, shim, and shortcut were removed while a persistence marker survived, and ran a second `scoop install orfeo`. The marker was visible through the newly created Junction. The second launch again ran four `Orfeo.exe` processes from the Scoop version directory and produced 58 persisted files. A final `scoop uninstall orfeo` removed the app again while preserving the marker.

The lifecycle workflow currently runs with PowerShell 7. Earlier experimental matrix attempts with Windows PowerShell 5.1 hit PowerShell parser issues in the test script before lifecycle execution; the final workflow intentionally uses PowerShell 7 only. This is a Windows Actions runner test, not a test on the user's personal computer. It does not exhaustively verify normal GUI interactions or all Orfeo features.

## Scope and limitations

The extraction workflow separately validates the Setup download hash, Scoop's outer NSIS extraction order, the actual manifest `pre_install` script, and required files. The full lifecycle workflow verifies real Scoop install, launch, uninstall, reinstallation, and persist retention. Neither workflow is an exhaustive functional test of Orfeo's piano, MIDI, audio, or other GUI features.

## Files

- Manifest: [bucket/orfeo.json](../../bucket/orfeo.json)
- Extraction workflow: [orfeo-scoop-extraction-experiments.yml](../../.github/workflows/orfeo-scoop-extraction-experiments.yml)
- Full Scoop lifecycle workflow: [orfeo-scoop-lifecycle-test.yml](../../.github/workflows/orfeo-scoop-lifecycle-test.yml)
- Portable TEMP diagnostic: [orfeo-portable-temp-test.yml](../../.github/workflows/orfeo-portable-temp-test.yml)
- Inventory: [docs/manifest-portability.md](../../docs/manifest-portability.md)

---

## couch-launcher-1.0.0-installer-probe

# Couch Launcher 1.0.0 — Windows installer inspection

- **Official product page:** https://cloudgamingcouch.com/couch-launcher/
- **Direct Windows installer supplied by the user:** https://downloads.couchlauncher.com/CouchLauncherSetup-1.0.0.exe
- **Reported release:** 1.0.0 (derived from the official download filename; installer metadata must confirm the internal product/file version).
- **Windows-runner inspection:** downloaded successfully (62,240,788 bytes); SHA-256 `557398a7bc84b33533291cc1f6f20368b64c491758a7906803258ffbeb0690c1`. Authenticode status: `NotSigned`; PE metadata reports Product Name `Couch Launcher` and File Description `Couch Launcher Setup`. Detect It Easy 4.0.0 identifies a PE32 Delphi 12.0 installer using an Inno Setup Module. The installer was not executed.
- **Safety:** the inspection workflow downloads and analyzes the installer without executing it. No Scoop manifest is created until the package type, extraction/install behavior, actual executable path, and uninstall behavior are established.


- **Final manifest lifecycle test:** CI now installs the published `bucket/couch-launcher.json` through Scoop, verifies its executable and Start Menu shortcut target, then uninstalls it. The setup and application remain unexecuted.

---

## orbit-0.0.18-installer-probe

# Orbit 0.0.18 Windows installer inspection

- Official source: https://github.com/Yasine8710/orbit-releases
- Official release: https://github.com/Yasine8710/orbit-releases/releases/tag/v0.0.18
- Windows asset: https://github.com/Yasine8710/orbit-releases/releases/download/v0.0.18/Orbit-Setup-0.0.18.exe
- Published SHA-256: `54d1ae416eba398f6fea3e273a9fe8d7d33ec5524c5e1deff523331ebd075d2a`
- Installer family: NSIS 3 Unicode.
- Extraction: the NSIS setup contains `$PLUGINSDIR/app-64.7z`; both the outer setup and nested 7-Zip payload passed integrity tests and extracted without running the installer.
- Application: `Orbit.exe`, version `0.0.18.0`; nested payload contains 74 files and two executables. Scoop extraction places the application files at the app root.
- Electron metadata: package name `orbit`, main entry `dist/main.js`; application code reads Electron `userData` and no custom `setPath('userData', ...)` override was found.
- User data: Electron's default Windows userData path is `%APPDATA%\orbit`; settings remain outside the Scoop app directory.
- Scoop packaging: use the official Scoop `Expand-7zipArchive` helper to extract the nested payload. The Start Menu shortcut targets the root-level `Orbit.exe`.

The resulting manifest is portable at the application-file level. User settings remain in the normal Windows profile location.

---
