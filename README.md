# Solvent updates

Public update channel for the Solvent Android app (source code lives in a private repository).

- Latest signed manifest: `latest-android.json` (signature: `latest-android.json.sig`)
- Latest APKs: `solvent-1.3.0-arm64-v8a.apk` (primary) and `solvent-1.3.0-universal.apk`
- Archive: `releases/v1.3.0/`

The Android app verifies the ECDSA P-256 manifest signature against its pinned public key, the SHA-256 digest and the APK signer before asking Android to install. Current version: **1.3.0**.
