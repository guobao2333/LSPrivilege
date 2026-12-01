# Android 7 compatibility plan

- Status: implementation committed; build and device verification pending
- Implementation commit: `fea3fcc3052b732e1910d0181c655210fac2cb07`
- Date: 2026-12-02
- Base branch: `main`
- Base commit: `99514018f125fed15fa3c1c6b88d1900a32940b8`
- Work branch: `compat/android7`

## 1. Goal

Lower the application's minimum supported Android version from API 31 to API 24 (Android 7.0) while preserving the existing Android 11+ behavior. This batch is application/platform compatibility work only. It does not expand or validate kernel exploit support.

The initial target remains arm64-v8a. Android 5/API 21 and 32-bit ARM are explicitly out of scope.

## 2. Current constraints

- `app/build.gradle.kts` currently declares `minSdk = 31`.
- The adaptive launcher icon was previously placed in unqualified `mipmap-anydpi/`, although this resource type requires API 26.
- The app directly references `WindowInsetsController` (API 30).
- The app directly references `MediaStore.Downloads` and `MediaStore.MediaColumns.RELATIVE_PATH` (API 29).
- SoC identification currently reads only the API-31 `ro.soc.manufacturer` / `ro.soc.model` properties and has no fallback for legacy MediaTek properties.
- The C++ native executable is built with Android API 35 by `src/Makefile`.
- The Rust Android extractor is linked through `aarch64-linux-android34-clang` in the root Gradle build.
- The app currently packages only `arm64-v8a`.
- Miuix 0.9.4's Android floor is API 24; Shizuku's supported floor is below API 24. These do not prevent the Android 7 target.

## 3. Proposed changes

### 3.1 Build/runtime floor

- Change app `minSdk` from 31 to 24.
- Keep `compileSdk` and `targetSdk` unchanged.
- Set the C++ NDK target API to 24 in `src/Makefile`.
- Include `compat/android7` in the Build workflow's push trigger so the dedicated compatibility branch can be verified directly; the pre-release job remains restricted to `main`.
- Set the Rust extractor's NDK clang wrapper to API 24 in both the root `build.gradle.kts` and `.github/workflows/build.yml`.
- Keep the shipped ABI as arm64-v8a. Do not imply support for 32-bit-only devices.

### 3.2 System bars

- Replace direct `WindowInsetsController` usage in `MainActivity.kt` with AndroidX `WindowCompat` / `WindowInsetsControllerCompat`.
- Move the adaptive icon to `mipmap-anydpi-v26/` and provide a legacy icon fallback in `mipmap-anydpi/`, composed from the existing vector foreground and background color.
- Remove the API-26-only `android:windowLightNavigationBar` item from the unqualified base theme; the compatibility controller will apply it on supported OS versions.
- Preserve the existing light-status/navigation appearance on newer Android versions.

### 3.3 Storage compatibility

- Isolate API-29 `MediaStore.Downloads` calls in `MediaStoreCompat` and call them only when `SDK_INT >= 29`.
- Keep the current MediaStore implementation unchanged on API 29+.
- For API 24–28, store debug logs and sidecars in the app-specific external files directory. This avoids introducing a broad legacy storage permission just for optional diagnostics and gives the native process a real filesystem path.
- For API 24–28, export profile documents into app-specific external files (or internal files when external storage is unavailable) and expose them through AndroidX `FileProvider`. Keep the current MediaStore URI path on API 29+.
- Declare a non-exported FileProvider with explicit read grants and narrowly scoped paths.

### 3.4 SoC identification

- Keep the API-31 standard `ro.soc.manufacturer` / `ro.soc.model` properties as the preferred source.
- When those properties are absent, fall back to `ro.hardware.chipname`, `ro.chipname`, `ro.vendor.mediatek.platform`, `ro.mediatek.platform`, `ro.board.platform`, and `ro.product.board`. Format only recognized MediaTek platform identifiers as `MediaTek MTxxxx`; do not treat arbitrary board/hardware codenames as SoC models.

### 3.5 Tests

- Add plain unit tests for standard-property precedence, legacy MediaTek properties, vendor property namespaces, and unknown values.
- Add Robolectric coverage for the API 24 debug-log fallback and FileProvider export path.
- Add/retain an API 29+ test for the MediaStore branch where the available Robolectric environment permits it.
- Do not modify the native exploit implementation or kernel profiles.

## 4. Affected files

Expected implementation scope:

1. `app/build.gradle.kts`
2. `src/Makefile`
3. `build.gradle.kts`
4. `.github/workflows/build.yml`
5. `app/src/main/kotlin/org/lsposed/lsprivilege/ui/MainActivity.kt`
6. `app/src/main/res/mipmap-anydpi/ic_launcher.xml`
7. New `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`
8. `app/src/main/res/values/themes.xml`
7. `app/src/main/kotlin/org/lsposed/lsprivilege/data/DebugAttackLog.kt`
8. `app/src/main/kotlin/org/lsposed/lsprivilege/data/AndroidLSPrivilegeRepository.kt`
9. New `app/src/main/kotlin/org/lsposed/lsprivilege/data/MediaStoreCompat.kt`
10. `app/src/main/AndroidManifest.xml`
11. New `app/src/main/res/xml/file_paths.xml`
12. New `app/src/main/kotlin/org/lsposed/lsprivilege/data/SocNameResolver.kt`
13. New API-compatibility unit tests under `app/src/test/kotlin/org/lsposed/lsprivilege/data/`, including `SocNameResolverTest.kt`

This batch may add a narrowly scoped README requirement note after verification, but it will not update the supported-kernel/device list.

## 5. Data-flow differences

### API 29 and newer

- Debug log and sidecar creation continues through MediaStore Downloads.
- Profile export continues to return a MediaStore content URI.
- Existing shared-storage locations and behavior are preserved.

### API 24–28

- Debug logs and sidecars are written below the app-specific external files directory. The resulting absolute path is passed to the native dump path exactly as the current code passes its Downloads path.
- Profile export writes a file in app-specific storage and returns a FileProvider content URI with temporary read permission to the receiving app.
- The attack execution process, profile bytes, Shizuku contract, and native stdin/stdout protocol remain unchanged.

## 6. Compatibility, risks, and rollback

- Miuix's API 24 floor matches the target. Any transitive dependency that raises the merged manifest floor must be identified and either downgraded or replaced before claiming API 24 compatibility.
- The API-24 C++ and Rust binaries must be inspected for imports unavailable on Android 7; a successful link alone is insufficient.
- Shell/UserService access to the API-24 app-specific external directory must be verified on an Android 7 emulator/device. If it cannot access that path, the fallback design must be revisited before claiming Shizuku debug-dump support.
- FileProvider paths must remain restricted to the export directories; no broad filesystem root is exposed.
- Rollback is a revert of the compatibility commit on `compat/android7`; `main` remains untouched.

## 7. Verification matrix

| Check | Required result |
|---|---|
| `./gradlew :app:assembleDebug` | Pass |
| `./gradlew :app:assembleRelease` | Pass |
| `./gradlew :app:testDebugUnitTest` | Pass, including API 24 fallback tests |
| `./gradlew exportKernelProfiles` | Pass; generated profile output unchanged |
| GitHub Actions Android extractor linker | Uses API 24 wrapper |
| `make -C src native-host-tests` | Pass |
| `make -C src lsprivilege` with API 24 | Pass, zero new warnings |
| `make -C src lint-tidy` with API 24 | Zero findings |
| Merged manifest/APK inspection | `minSdkVersion=24`, arm64-v8a only |
| Android 11 device smoke test | Install, launch, direct run, Shizuku run, profile export, and logs |
| Android 7/API 24 emulator/device | Install, launch, profile import/export, debug log fallback, direct execution and Shizuku availability/limitations |

The Android 7 device gate is required before stating that Android 7 is fully supported. If no API 24 device/emulator is available, report the result as build-level compatibility only.

## 9. Build and device findings

- First GitHub Actions run: `Build`, run `46715103285`.
- `Test extractor` and `Build LSPrivilege binary` passed; APK resource processing failed at `:app:processReleaseResources`.
- Cause: `mipmap-anydpi/ic_launcher.xml` declared `<adaptive-icon>` without an API-26 resource qualifier while the minimum SDK is API 24.
- Correction: constrain the adaptive icon to `mipmap-anydpi-v26/` and add a legacy icon fallback for API 24–25. This is a resource-qualifier issue, not a Kotlin, NDK, or native-code failure.
- Device feedback: the Android 7 device launched, but the SoC field displayed `unknown`. Inspection showed that the implementation queried only API-31 standard properties; legacy MediaTek property fallbacks and unit coverage have been added.

## 8. Explicit preservation (out of scope)

- All files under `src/core/`, especially waiter/race/payload/route/exec code.
- All built-in kernel profiles, profile schema, and the PRIV1 wire contract.
- Existing Shizuku AIDL/UserService protocol and exploit handoff behavior.
- Existing Android 11+ MediaStore storage behavior.
- Existing `targetSdk`, `compileSdk`, package identity, versioning, signing, and arm64-only ABI policy.
- Kernel/device support claims and CVE backend behavior.
