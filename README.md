# VEO PLAYER updates

Installed VEO PLAYER apps read `update.json` from this repo to find new versions.

To release a new version:
1. Build the signed release APK with a higher `versionCode`.
2. Create a release here (tag `vX.Y.Z`) and attach the APK.
3. Regenerate `update.json` with `scripts/make-update-json.mjs` (it records the APK's SHA-256) and commit it here.

Apps only install an APK whose SHA-256, package name and signing certificate match, so a wrong link fails safely.
