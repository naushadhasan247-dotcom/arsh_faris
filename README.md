# NativeForge Studio v9 – Local Engineering Upgrade

This archive is an upgrade of the supplied NativeForge v8.1 project. Existing Android WebView host, GitHub API integration, JSZip ZIP handling, AI provider settings, preview, and existing screens are retained.

## Implemented local tools

- Line-numbered static source findings for Java, Kotlin, XML, Gradle and Kotlin Gradle files (credential patterns, debug logging, deprecated Activity Result API candidates, null-safety review candidates, XML accessibility/text and RTL candidates).
- Safe RTL XML attribute conversion (`Left`/`Right` margin and padding attributes to `Start`/`End`) with a review report.
- Gradle dependency inventory and `libs.versions.toml` catalog extraction; CycloneDX-style JSON export.
- ProGuard rules generation and release-block minification wiring when a recognizable release block exists. Review generated keep rules before release.
- Asset/workspace size inspection.
- IndexedDB timestamped workspace snapshots with restore.
- Drag/drop Android component canvas that generates `activity_main.xml` and refreshes the preview.
- Visual screen-flow links that generate an Intent helper template.
- Android document picker forwards WebView accepted MIME types while retaining the existing ZIP upload bridge.

## GitHub Push & ZIP Sync (existing repositories)

The GitHub tab now provides two explicit modes:

- **Smart Update (default):** resolves the selected branch to its current commit/tree, fetches the recursive Git tree, calculates Git-compatible SHA-1 blob IDs for local files, and commits only added or changed non-workflow files. Existing workflow YAML files are protected from overwrite; unchanged files are not uploaded; no remote files are deleted. A pre-commit confirmation and a final updated/added/unchanged/protected summary are shown.
- **Full Refresh:** creates a replacement root tree from the current workspace/ZIP. A single outer wrapper directory is stripped during ZIP import. Existing `.github/workflows/` files and any `google-services.json` path are carried forward when that exact path is absent from the new workspace. Other remote files omitted from the upload are removed; the UI displays the deletion count and requires confirmation before committing.

The new-repository creation flow remains separate and continues to create its initial repository commit. GitHub Actions workflow dispatch and existing Secrets handling remain connected to the existing push flow. Smart Update requires browser/WebView WebCrypto for SHA-1 comparison and stops safely if that API is unavailable. GitHub API permissions, branch protection, repository size/rate limits, and Actions availability can still prevent a remote push/build; no live GitHub push was performed as part of this ZIP edit.

## Important boundaries

The browser/WebView workspace can execute local file analysis and editing. It cannot, by itself, provide a multi-user backend, cloud device farm, crash collection from deployed users, subscription billing, secure shared keystore custody, cloud artifact storage, team collaboration, or a remotely hosted feature-flag service. Those require separately deployed services, credentials, authorization, and persistent infrastructure. Such cards remain explicitly marked as requiring a backend/provider; they are not represented as completed services.

Static source scans are heuristic, not a full Kotlin/Java compiler or security certification. Generated XML and Intent templates may require AndroidX dependencies, package-specific Activity classes, imports, and manual review. Run a real Gradle build and device tests before release.

## Build

Open the project in Android Studio or push it to a repository with a configured Android Gradle CI workflow. This archive does not include a Gradle wrapper or a locally verified APK. Configure the CI workflow and Android SDK/Gradle versions for your environment before expecting an APK artifact.


## Universal Master build_apk.yml & Conditional Secret Sync

- Added an optional App Secrets & SDK IDs panel in API Keys. It uploads only non-empty values to GitHub Actions repository secrets using GitHub's repository public key and sealed-box encryption. Empty values are skipped and do not delete/overwrite existing secrets. Values are not persisted in localStorage.
- The generated `.github/workflows/build_apk.yml` maps the optional secret names into Actions environment variables, uses JDK 17 and Gradle caching, runs `assembleDebug`, uploads `app-debug.apk` as an Actions artifact, and optionally uploads to Appetize and writes `appetize_key.txt`.
- If `GOOGLE_SERVICES_JSON` is supplied, CI validates the JSON and writes `app/google-services.json`. If it is blank, an existing repository file is retained.
- Only public client identifiers/ad IDs are embedded as BuildConfig fields, string resources and manifest placeholders. Private credentials (Gemini API key, Agora certificate, Cloudinary API key, Meta client token, Truecaller partner key, Appetize token) are intentionally not compiled into the APK: APK contents are extractable. Use a trusted backend for calls that require those private credentials.
- Existing custom workflow files are preserved by default. The GitHub panel includes an explicit option to replace only `build_apk.yml` with the NativeForge master template.
- GitHub API secret upload and Actions build were not tested against a live repository; token permissions, branch protections, Gradle compatibility and project-specific plugin setup still apply.


## Automatic APK Version Incrementing & Auto-Updater Metadata

- The Universal Master `build_apk.yml` increments Android `versionCode` and `versionName` before `assembleDebug`, supporting both Groovy `app/build.gradle` and Kotlin DSL `app/build.gradle.kts` numeric declarations inside `defaultConfig`.
- The version is based on the workflow's `github.run_number` and `github.run_attempt`: `versionCode = run_number * 1000 + run_attempt`, `versionName = 1.0.<run_number>.<run_attempt>`. Including the attempt ensures a manual re-run also gets a strictly newer version rather than reusing the previous APK's version.
- After a successful build, the APK is uploaded as an Actions artifact and attached to a versioned GitHub Release. The workflow then writes root `version.json` with `versionCode`, `versionName`, and the direct release APK URL. The generated `version.json` push is excluded from the build trigger to avoid a recursive build.
- NativeForge's APK Build status panel shows an estimated upcoming version before the push/build and replaces it with the confirmed version from the GitHub Actions run when the run starts. Custom workflows are not assumed to follow this versioning scheme.
- Full Refresh preserves a remote root `version.json` when it is missing from the uploaded workspace, just as it preserves missing workflow files and `google-services.json`.
- A live GitHub Actions run, Release creation, and an installed app's updater check were not executed in this environment. The updater must read the repository's `version.json` and compare `versionCode` to the installed app's version code for automatic update detection.


## v10 – Unlimited Custom Secrets & Dynamic `build_apk.yml`

**Settings → API Keys → App Secrets & SDK IDs → "+ Add Custom Secret"**

- Add as many rows as you like. Each row has a key name (auto-formatted to valid `UPPER_SNAKE_CASE`, e.g. `my zego id` → `MY_ZEGO_ID`; a leading digit gets a `KEY_` prefix), a type and a value, plus a **Remove** button.
  - **Public SDK ID**: injected at build time as `BuildConfig.<NAME>`, `@string/<name_lowercase>` and a manifest placeholder `${NAME}`. If the project already defines a string with that name, CI uses `@string/nf_<name>` instead so the build never fails with a duplicate resource.
  - **Private Secret**: exists only in the GitHub Actions `env:` of the inject and build steps. It is never written to Gradle files or the APK.
- Validation: names must match `[A-Z_][A-Z0-9_]*`, cannot start with `GITHUB_`/`RUNNER_`, cannot duplicate a preset field or another row, and cannot use reserved names (`DEBUG`, `VERSION_CODE`, `PATH`, …).
- Only key names and types are remembered on the device (so the workflow keeps them on later pushes). Values are never stored. On a new device, the names recorded in the repository's NativeForge workflow are adopted automatically.

**🔄 Sync Secrets to GitHub** encrypts every non-empty preset *and* custom value with GitHub's repository public key (libsodium sealed box) and uploads it with the Actions Secrets API, then refreshes `.github/workflows/build_apk.yml` with the Contents API (`[skip ci]` commit). A hand-written workflow is never touched: you get a note instead.

**Dynamic workflow.** `build_apk.yml` is now generated from the custom-secret list on Smart Update, Full Refresh, new-repository push and Sync:

```yaml
# nativeforge:custom-secrets {"public":["ZEGO_APP_ID"],"private":["PAYMENT_KEY"]}
...
        env:
          ZEGO_APP_ID: ${{ secrets.ZEGO_APP_ID }}
          PAYMENT_KEY: ${{ secrets.PAYMENT_KEY }}
          PUBLIC_CUSTOM_KEYS: 'ZEGO_APP_ID'
          PRIVATE_CUSTOM_KEYS: 'PAYMENT_KEY'
```

A NativeForge-generated `build_apk.yml` (v9 or v10, recognised by its template signature/marker) is regenerated automatically even when "Keep existing custom workflow" is checked. Any other workflow stays protected unless you uncheck that box. Auto-version (`versionCode = run_number*1000 + run_attempt`, `versionName = 1.0.<run>.<attempt>`), the GitHub Release and `version.json` steps are unchanged. A ready-to-use workflow (no custom secrets yet) is included at `.github/workflows/build_apk.yml`.

### Fixes to v9 found while upgrading

- Public values containing `$`, quotes or backslashes are now written with single-quoted Groovy literals, so they cannot be interpolated or break `nativeforge-secrets.gradle`. `resValue` values are escaped per aapt rules (`'`, `"`, `\`, leading `@`/`?`).
- Version step: a trailing `// comment` after `versionCode`/`versionName` no longer leaves the old value in force, and the closing brace of `defaultConfig` stays on its own line.
- A committed `apply from: nativeforge-secrets.gradle` line no longer fails the build when no public IDs are supplied (an empty stub file is written).

### Not verified here

The workflow scripts, the sealed-box/BLAKE2b code and the Settings UI were tested locally (including against a mocked GitHub API), but a live GitHub push, Secrets API call, Actions build and Gradle compile were not run in this environment. The token needs `repo` and `workflow` permissions.
