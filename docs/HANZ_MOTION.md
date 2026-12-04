# HANZ MOTION: what was changed

HANZ MOTION is AbsentMotion 5.4.1 (GPL-3.0) with the changes below. Original copyright notices are kept.

## 1. Background removal with a local AI

AbsentMotion already had an on-device background remover (a small ncnn network, `absent_bg.abg`, about 2.9 MB). It
ran with no cloud service, but the Android build downloaded the model on first use. Now:

- `android/build.gradle.kts`: `absent_bg.abg` is no longer excluded from the APK assets.
- `android/src/foss/.../BackgroundRemoval.kt`: `ensureModel` first installs the bundled model from the APK
  (size and SHA-256 checked, written through a temporary file) and only downloads it if the asset is missing.

Result: Remove Background works offline from the first tap. Where to find it in the editor:

- **Image layer**: select it, open the AI tools, **Remove Background** (choose what to keep, Softness, Grow / Shrink).
- **Video layer**: **Remove Background (video)** (tap the subject first).

The desktop build already shipped the model, so it needed no change.

## 2. Renamed to HANZ MOTION

Changed: launcher label, in-app headings, all 26 UI languages (`shared/res/values*/strings.xml`), the in-app help
(`site/pages`, `site/data/help-translations`, `tools/site_build.py`, regenerated into `shared/assets/help`), `tools/i18n_source.json`,
desktop window titles, tray and notification names, file-type descriptions and macOS permission texts.

Deliberately **not** changed, because changing it would break compatibility or the build:

- `applicationId` / Kotlin package `app.absentmotion`, JNI names, `amengine`
- file formats and signatures (`.absproj`, `"AbsentMotion backup 1"`, the update-signing prefix), the stored theme id
- storage folders (`Documents/AbsentMotion`, `DCIM/AbsentMotion`, ...) and backup file-name prefixes
- desktop package/executable/bundle names (`packageName` in `pc/build.gradle.kts`, `AbsentMotion.app`, installers)
- `shared/assets/licenses.txt`, `CHANGELOG.md`, `THIRD_PARTY_NOTICES.md`, `whats-new`, community texts, `site/` marketing assets, and all URLs

To re-run the rename on new text, use the same rules: replace the name only when it is not next to `/`, `.`, `@`, ASCII letters or digits, or a file-name suffix such as `-backup-`.

## 3. Things to know

- The self-updater and community library still point at the upstream GitHub repository (`HOME_PAGE`). Leave the update check off, or change `HOME_PAGE` to your own repository.
- Because the `applicationId` is unchanged and the signing key is yours, HANZ MOTION cannot be installed over an existing AbsentMotion install. Uninstall that one first (this removes its data), or change `applicationId` in `android/build.gradle.kts` so both can coexist (then check the places that compare the package name).
- Building needs the submodules in `third_party/` (`ncnn`, `whisper.cpp`, `FFamp`), which are empty in the source zip. See `docs/BUILD.md`.

## Checks that were run

`python3 tools/site_build.py --check` (0 problems), `python3 tools/ui_contract_check.py` (39 tests OK), `python3 tools/i18n_extract.py check`
(2902 keys, 26 languages). The Kotlin and Gradle changes were **not compiled** here (no Android SDK or submodules available); run
`tools/check.sh` before releasing.
