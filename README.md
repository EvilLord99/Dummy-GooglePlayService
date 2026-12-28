# Dummy Google Play Services

Minimal Android placeholder package (`com.google.android.gms`) for testing package presence and basic compatibility on de-Googled custom ROMs without GApps.

## What it does
- Registers the `com.google.android.gms` package with configurable `versionCode` (default `250000000`) and `versionName` (default `25.00.00-stub`).
- Sets the `com.google.android.gms.version` application `<meta-data>` to match `versionCode`.
- Targets Android 15 (`targetSdk 35`, `minSdk 23`) with zero external dependencies.
- Stays launcher-less with no exported components and `allowBackup="false"`.

## Limitations
This is a placeholder stub only. It **cannot**:
- Impersonate Google's signing certificate.
- Pass Play Integrity, SafetyNet, or hardware attestation.
- Provide actual Google Play Services APIs (Google Sign-In, Firebase Cloud Messaging, Maps, Location, Cast, Billing, Ads, etc.).
- Install over an existing, differently-signed `com.google.android.gms` package.

For broader open-source compatibility on custom ROMs without GApps, consider **microG GmsCore**.

## Build with GitHub Actions
1. Open the **Actions** tab and select **Build dummy package APK**.
2. Click **Run workflow** (optionally override `version_code`, `version_name`, or enable `publish_release` on `main`).
3. Download the `DummyGooglePlayService-APK` artifact from the finished run (or from **Releases** when published).

### Optional consistent release signing
By default, CI builds a debug-signed APK. To keep the same signing key across builds so updates install cleanly without uninstalling first, add these repository secrets:
- `KEYSTORE_BASE64` — base64-encoded JKS/PKCS12 keystore
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

When all four secrets are present, CI automatically builds a signed release APK.

## Install & verify (on your own device)
```bash
adb install DummyGooglePlayService-debug.apk
# Verify package presence, version, and metadata
adb shell dumpsys package com.google.android.gms | grep -E "versionCode|versionName|enabled"
# Uninstall
adb uninstall com.google.android.gms
```

## License
MIT — see [LICENSE](LICENSE).
