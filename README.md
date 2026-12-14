# Independent AI — Android Updates

This public repository is used only to distribute signed Android application updates.

- The application source code remains in the private `InterestedParty01/independent-ai` repository.
- Training datasets, model checkpoints, and development artifacts do not belong here.
- APK releases must be signed with the same permanent Android signing key used for the installed application.
- The app reads `update.json` from this repository to check whether a newer version is available.

## Release process

A release consists of a versioned APK attached to a GitHub Release and an updated `update.json` manifest on the default branch. The manifest must include the monotonically increasing Android `versionCode`, user-facing `versionName`, APK download URL, and SHA-256 checksum.

Do not publish an APK until its signing certificate has been verified against the app's established release key.

## Security

Never commit keystores, signing passwords, access tokens, or private credentials. Store signing material only in protected GitHub Actions secrets or secure local storage.
