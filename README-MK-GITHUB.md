# MK UI Module (GitHub Actions APK builder)

This repository is configured to build the LibXposed example as an APK using GitHub Actions.

## Build
1. Upload/push this repository to your GitHub account.
2. Open **Actions**.
3. Select **Build MK UI Module APK**.
4. Tap **Run workflow** (or push to `main` / `master`).
5. Open the completed workflow run and download **MK-UI-Module-APK** from Artifacts.

## Important
- This is a LibXposed API 102 sample module project, not a ready-made LSPatch-compatible module.
- The sample scope is set to `com.axamod.kingkey`.
- Building the APK does not by itself implement the requested UI/name changes. Hook code for the target app must be developed and tested separately.
- The project requires a framework that supports the LibXposed API version used by this sample. Do not assume compatibility with LSPatch Loader 492.
- The unused older Java `ModuleMain.java` sample was removed; `java_init.list` selects `ModuleMainKt`.
