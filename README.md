# OurAfrica Android — Releases

Public distribution channel for the OurAfrica Android app.

## What's here

Each `vX.Y.Z` GitHub Release attaches:

- `ourafrica-android-X.Y.Z.apk` — signed universal APK for sideload installs
- `update.json` — manifest consumed by the in-app updater
- `update.json.sig` — Ed25519 detached signature over `update.json`

## Always-latest URLs

```
https://github.com/kudzaiprichard/ourafrica-android-releases/releases/latest/download/ourafrica-android-<version>.apk
https://github.com/kudzaiprichard/ourafrica-android-releases/releases/latest/download/update.json
```

## Source

Private source repository: <https://github.com/kudzaiprichard/ourafrica-android>.

Releases are produced by `.github/workflows/release.yml` in the source repo and pushed here via the `publish-direct` job.
