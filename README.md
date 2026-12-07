# Pake Portable Website App Builder r11 — Optional Tauri API Detection

**Create a portable Windows website app in GitHub Actions without installing Node, Rust or a website builder on your own PC.** The generated **website app itself** launches by double-clicking its `.exe`. This replaces the old r1-r4 behavior of packaging the Pake command-line tool.

Based on the official Pake Actions process: https://github.com/tw93/Pake/blob/main/.github/workflows/pake-cli.yaml

## r11: Adapt to removed or relocated JavaScript dependencies

The December 7, 2026 log for Pake V3.22.0 confirms r10 aligned Rust Tauri
2.12.7, Wry 0.57.3, webview2-com 0.39.1 and windows-core 0.62.2. It failed
because upstream removed its direct @tauri-apps/api declaration; the CLI is
still declared at ^2.12.6. r11 discovers direct CLI/API declarations in
`dependencies` or `devDependencies` at prepare, verify and export stages.
Absent API is not installed or reintroduced; an unexpectedly visible API
is checked for compatibility. Missing CLI, invalid/ambiguous declarations,
unsupported majors and real version mismatches still fail safely. The report
records the API's absence and the actual declaration sections. Existing
portable paths, Rust alignment, WiX, x64 ZIP-only output and publisher pin
remain unchanged. r10 was user-confirmed working before this upstream change;
r11 requires a new Windows acceptance run.

Source: https://github.com/tw93/Pake/blob/V3.22.0/package.json

## r10 foundation: Automatic dependency alignment for changing upstream Pake releases

The r9 builder succeeded on Windows but later failed while updating an app:
upstream Pake changed `@tauri-apps/cli` to `^2.12.4`, and r9's exact
`^2.10.0` comparison rejected it before compilation. **r10 removes those
hardcoded upstream version assumptions.**

The r10 workflow runs the new `scripts/upgrade-tauri.py` before compiling:

1. Read Pake's actual `src-tauri/Cargo.lock` and `Cargo.toml`.
2. Keep the Rust Tauri version that Pake already locked **if it is stable 2.12+
   and still Tauri major 2**. Otherwise, upgrade the temporary checkout to
   the **minimum portable-capable 2.12.0**, not blindly to newest Tauri.
3. Read Cargo's *resolved* Windows target dependency graph. Follow the Tauri
   runtime to **Wry → webview2-com → windows-core**, instead of writing assumed
   version numbers. Align Pake's direct Windows dependencies to that exact
   resolved COM interface family. Verify all edges after Cargo updates its lock.
4. Read the real installed upstream `@tauri-apps/api` (when declared) and required `@tauri-apps/cli`
   versions. Keep any that already match Rust Tauri's **major.minor**. For a
   mismatch, query official npm, select the latest **stable patch only within
   that major.minor** and pin it in the temporary package.json.
5. Regenerate/check `pnpm-lock.yaml` using pnpm and inspect installed files.
   Fail if lockfiles, actual versions, Wry interfaces, or expected Pake source
   layout cannot be reconciled.
6. After compiling, include `Other/Source/RESOLVED-DEPENDENCIES.json` showing
   the exact Rust, Wry, Windows COM, and JavaScript versions used.

This does **not** promise that every future Pake release builds automatically.
Tauri major 3, a removed portable API, an incompatible source patch, changed
CLI switches, unexpected Windows framework changes, and real upstream compiler
bugs still require a manual builder change. Such changes should **fail clearly
rather than publish a nonportable EXE**.

The known-working r9 versions, WiX fix, portable data storage paths, ZIP-only
publisher behavior, and GitHub Free optimizations remain the baseline. The
r10 auto-alignment was user-confirmed on Windows; r11 is **offline fixture-tested only**. See `docs/AUTO-ALIGNMENT.md` for detailed rules and checks.

## What this produces

Example workflow inputs:

| Input | Example |
| --- | --- |
| Website URL | `https://excalidraw.com` |
| App name | `Excalidraw` |
| Icon URL | (empty = Pake fetches site's own icon) |
| Your app version | `1.0.0` |
| Width / Height | `1200` / `780` |
| Open new windows | optional, `false` by default |
| Start fullscreen | optional, `false` by default |
| Hide window decorations | optional, `false` by default |
| Always start at home URL | optional, `false` by default |
| Pake upstream tag | empty = latest stable |
| Publish ZIP | `true` |

Result on your **repository's Releases page**:

```
ExcalidrawPortable_1.0.0_Pake3.18.0_r11_win-x64.zip
SHA256SUMS.txt                       (produced by shared publisher)
```

When extracted:

```
ExcalidrawPortable/
  ExcalidrawPortable.exe           (real compiled website GUI app, NOT a CLI or installer)
  App/
    AppInfo/
      appinfo.ini                  (PortableApps Menu entry)
      appicon.ico                  (extracted from compiled app)
      appicon_16.png
      appicon_32.png
  Data/
    State/                         (Tauri and plugins)
    WebView/                       (isolated WebView2 profile, logins, cookies, cache)
    TraceGuard/                    (reserved for future trace evidence)
  Other/Source/                   (licenses, source patch and provenance)
    RESOLVED-DEPENDENCIES.json    (exact versions selected for this build)
  README-PORTABLE.txt
```

No `.msi`, setup `.exe`, `.paf.exe`, or precompiled Pake CLI is in the published package. **Current upstream Pake still builds a temporary MSI as part of `--keep-binary`**; the workflow does not publish it. The shared `Portable-Package-Builder@v1.0.0` is deliberately not invoked for this **NATIVE ZIP-only** builder. The shared publisher remains pinned to `vhick/portable-release-publisher@v1.1.1`.

## Step-by-step with GitHub Desktop

### Existing Pake r4 builder repository — recommended upgrade

1. In GitHub Desktop, open your existing independent Pake builder repository (not a fork of `tw93/Pake`).
2. Download and extract **Pake-Portable-Website-App-Builder-r11-Optional-Tauri-API-Fix.zip** from this conversation.
3. Copy **all** contents, including `.github`, into that repository folder, allowing overwrites.
4. The ZIP deliberately uses the same filename `.github/workflows/build-native.yml` as r4, so it **replaces** the old CLI workflow. It appears in GitHub Actions as **Build Website as Portable Windows App**.
5. Old unused r4 scripts may remain in the repository. They are not executed by the new workflow. For a clean repository, compare the folders and delete old-only `launcher/` and `scripts/build-cli.ps1`, `scripts/build-launcher.ps1`, `scripts/check-existing.ps1`, and `scripts/validate.ps1` only if the r10 equivalent is already present. (The file `scripts/validate.py` is a different new script.) The existing r4 GitHub Releases are untouched.
6. In GitHub Desktop, enter a commit summary like `Replace Pake CLI builder with portable website app workflow r11`.
7. Select **Commit to main**, then **Push origin**.
8. On GitHub, open the repository → **Actions** → **Build Website as Portable Windows App** → **Run workflow**.
9. Fill in `website_url` and `app_name`; leave the other defaults for a first test. Leave **Publish ZIP** checked.
10. When the run succeeds, go to **Releases**, select the new tag beginning `portable-`, and download the ZIP — **not** `Source code (zip)`.
11. Extract the ZIP into `PortableApps\ExcalidrawPortable` (if using PortableApps Platform) or another writable directory.
12. Double-click `ExcalidrawPortable.exe` to open the website app. Refresh PortableApps Menu to see it listed.
13. After using the app, check that session information appears under `Data\WebView` and window state under `Data\State`.

### New repository (if preferred)

Create a new empty repository in GitHub Desktop named `Pake-Portable-Website-Builder`. Choose public/private visibility intentionally, extract this ZIP inside the local repo folder, commit and **Publish repository**. Private repositories use private GitHub Releases; public repositories use public releases. Enable Actions and run the same workflow as above.

**Warning for public releases:** The website URL, compiled app and build parameters are present in public build/release metadata. Do not put secret access tokens or credentials in website URLs.

## Updating a generated portable app without losing data

Always **close** the program completely before updating. Copy the **entire existing `Data` folder** to a safe backup, then update only the executable and App/Other metadata from the newer ZIP. Do not overwrite, delete, reset or reseed `Data`. The same app name produces the same portable folder name; changing app name creates a separate app. Test upgrades and rollback manually because WebView2 storage may be incompatible between old/new runtime versions.

## Current limitations and truthfulness of tests

- Works only for Windows x64 (MSVC). Microsoft Edge **WebView2 Runtime** must be installed/available on the PC.
- A website may reject sign-in in embedded webviews; Pake cannot override website provider authentication policies.
- Source-specific patches redirect Pake's WebView2 storage and Tauri state. Broad dynamic monitoring of unknown AppData/ProgramData traces and external crash recovery is **not implemented or claimed**. `TraceGuard/` is reserved. **Never indiscriminately delete shared host data.** See `docs/PORTABILITY.md`.
- Website downloads intentionally use the normal Windows Downloads folder. Windows OS telemetry, caches, recent-file records and program integrations may also create traces.
- ZIP contains PortableApps Menu metadata, but is **not** an officially certified PortableApps.com package or `.paf.exe` installer.
- GitHub Actions performs static/package verification; unattended Windows runners do **not** prove that website GUI features, logins, relocation and host trace cleanup work. Follow the manual checks in `docs/TESTING.md`.
- Shared Publisher refuses to replace an existing different managed release. The tag includes URL/config fingerprint, Pake version, app version and builder r11.
- `publish:false` produces no downloadable asset (because this project intentionally avoids intermediate Actions artifact storage). Leave it `true` for normal use.
- Standard Windows hosted runners are free/unlimited for public repositories under GitHub's current standard-runner policy; private repositories consume GitHub Actions minutes/storage and caches. Rust cache may be turned off with workflow input `use_rust_cache:false`.
- Pake is GPL-3.0-or-later. Review both its upstream license, included license exception and website icons/trademarks before distributing resulting binaries. The kit retains the source patch and upstream commit for GPL provenance; distributing compiled GPL code may require more source-availability steps. See `docs/PORTABILITY.md`.


**Tauri version:** Pake V3.18.0 uses Tauri 2.10.2 in Cargo.lock. The
source-level portable profile API requires Tauri **2.12.0** (released
September 2026). This builder updates the temporary clone's Rust Tauri dependency and its matching JavaScript packages, then verifies their resolved versions. A dependency incompatibility
fails the build rather than publishing a profile-writing executable. This
specific Rust dependency upgrade has not yet been verified by a full Windows
build. Reference: https://tauri.app/release/tauri/v2.12.0/

## r6 fix retained: Windows WiX prerequisite (from uploaded r5 logs)

The r5 GitHub Actions run stopped in `scripts/ensure-wix.ps1` before website compilation, reporting `WiX 3.11 light.exe missing after installation`. The earlier helper silently relied on a system-wide installer and a hardcoded `Program Files (x86)` folder.

Since r6, the builder downloads the official WiX 3.11.2 **portable command-line ZIP** from the pinned `wix3112rtm` release, checks its fixed SHA-256 against independently published hashes, extracts into ephemeral `work/tools/wix311`, and exposes `candle.exe` / `light.exe` to the build process. No WiX system installation, elevation, or third-party installer engine is involved. Pake may still create a temporary MSI internally, but only the compiled website EXE is staged into the published portable ZIP. The shared publisher remains at `v1.1.1`.

The r6 GitHub Actions log confirmed that this WiX setup succeeded. r11 preserves it unchanged.

## What changed from r4

r4 packaged the Pake CLI with `PakePortable.exe` as a console launcher. r11 runs the actual **website-to-application** build in GitHub Actions, patches the generated Tauri application to use portable Data directories, keeps the real compiled website GUI EXE, creates a native ZIP and publishes it through the existing shared publisher. This is a new build pipeline, not an upgrade to r4's CLI tool.

## r7 fix: synchronized Tauri JavaScript and Rust packages (r6 logs)

The r6 Windows runner successfully resolved Pake V3.18.0, downloaded WiX, built the
Pake CLI, and patched temporary Rust source. It failed in Tauri's precompile check
because the disposable Cargo.lock had **tauri 2.12.0** while Node had
**@tauri-apps/api 2.10.1**.

r7 updates only the fetched upstream build working copy. It aligns
`@tauri-apps/api` to `2.12.3`, `@tauri-apps/cli` to `2.12.2`,
regenerates the pnpm lockfile with the upstream-selected pnpm, and verifies
actual installed versions before running the Pake CLI. The Rust 2.12.0
portable state and WebView2 patches remain.

Tauri documents that the Rust crate and JavaScript API must share the same
major/minor version. Source: https://v2.tauri.app/develop/updating-dependencies/

Historical note: r9 subsequently achieved a successful GitHub Actions Windows build, as confirmed by the user. r10 was later user-confirmed working; r11 has not been Windows-tested.

## r8 fix: Windows COM and WebView2 version alignment (r7 GitHub Actions log)

The r7 Windows runner progressed beyond WiX and the JavaScript Tauri version
check, but Rust compilation failed (`E0277`, `E0271`, `E0599`) in
`src/app/download.rs` and `src/app/navigation.rs`. Pake V3.18.0 directly
requires `webview2-com = 0.38` and `windows-core = 0.61.2`; after upgrading
Tauri to 2.12.0, its Wry runtime uses `webview2-com = 0.39` and
`windows-core = 0.62`. The different COM interfaces cannot be interchanged.

**r8** updates only the temporary upstream checkout's three Rust dependencies:
Tauri 2.12.0, `webview2-com =0.39.1`, and `windows-core =0.62.2`. It leaves
`windows-sys =0.61.2` alone because it is a separate Win32 bindings crate.
The script validates the resulting Cargo.toml and, before expensive compilation,
uses `cargo metadata --locked` to check Pake's *resolved direct* COM dependencies.
The build fails closed on a changed upstream manifest. The existing JavaScript
version alignment, WiX portability, state-directory patches and pinned publisher
remain unchanged. The release identity is `r8`, so prior releases are preserved.

Tauri 2.12 source: https://tauri.app/release/tauri-runtime-wry/v2.12.0/
Pake V3.18.0 manifest: https://github.com/tw93/Pake/blob/V3.18.0/src-tauri/Cargo.toml

**Validation scope:** Offline builder tests and archive checks can pass in
this kit, but the user must execute the GitHub Actions Windows build. No
successful r8 native compilation or real-world WebView2 data-preservation
result is claimed at packaging time.

## r9 fix: cargo metadata UTF-8 parsing on Windows (r8 GitHub Actions log)

The confirmed r8 run used **17 passing preflight tests**, updated Windows COM
dependencies and JavaScript Tauri packages, then stopped before Rust compilation.
`scripts/upgrade-tauri.py` used `subprocess.run(..., text=True)` to read Cargo
metadata. Windows' cp1252 locale could not decode UTF-8 bytes in the JSON
output, causing `UnicodeDecodeError` and a secondary `TypeError` from `None`
stdout. This is **not** proof of a Rust dependency conflict.

In **r9**, Cargo metadata is captured as binary stdout/stderr, decoded with
UTF-8 (including BOM handling), and validated as JSON. Real Cargo failures
retain their nonzero exit status and a bounded, replacement-decoded error
message for diagnostics. Two offline tests cover non-ASCII JSON and failed
metadata commands. All r8 dependency pins, source-level portability changes,
WiX setup and shared publisher v1.1.1 are preserved. Release identities now
include `r9` to avoid colliding with existing r8 releases.

**Status:** Local tests and kit integrity can be checked here, but Windows
compilation and generated app runtime portability remain unverified until
GitHub Actions runs successfully.
