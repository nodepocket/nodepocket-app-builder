# NodePocket App Builder

Automated CI/CD build pipelines for **NodePocket** (Android, iOS, TrollStore, and macOS Safari Web Extension).

## Workflows

| Platform | Workflow | Purpose |
| :--- | :--- | :--- |
| Android | `build-android-dev-client.yml` | Build signed Android Dev Client APK |
| Android | `build-android-apk.yml` | Build signed Android Release APK & publish |
| Android | `build-android-aab.yml` | Build signed Android AAB & upload to Google Play |
| iOS | `build-apple-dev-client.yml` | Build iOS Dev Client IPA via EAS |
| iOS | `build-apple-testflight.yml` | Build & submit iOS Release to TestFlight |
| iOS (TrollStore) | `build-trollstore-dev-client.yml` | Build TrollStore Dev Client IPA |
| iOS (TrollStore) | `build-trollstore-ipa.yml` | Build TrollStore Release IPA |
| macOS Safari | `safari-generate-xcode-project.yml` | Generate Safari Web Extension Xcode project |
| macOS Safari | `safari-build-dmg.yml` | Build & notarize direct `.dmg` release |
| macOS Safari | `safari-build-appstore.yml` | Build & submit `.pkg` to Mac App Store |
| E2E | `run-maestro-e2e.yml` | Run Maestro end-to-end tests |
