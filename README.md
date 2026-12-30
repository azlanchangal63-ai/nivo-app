# NIVO — iPhone / iPad PWA

NIVO is an offline-first expense tracker. It stores entries in browser local storage on the device. It does not use an account or send data to a server. Optional backups are manual JSON export/import files.

## Publish and install
A PWA must be hosted at an HTTPS address before it can be installed. This ZIP is the app source package; it is not an App Store IPA.

1. Upload the contents of this folder to an HTTPS static host (for example, a static website host you control).
2. Open the hosted URL in Safari on the iPhone/iPad.
3. Tap Share → Add to Home Screen → Add.
4. Launch NIVO from the Home Screen. Open it once while online so its app shell can be cached; then the main app can load offline.

## Data and backups
- Budget, transactions and savings stay in this browser on this device.
- In NIVO, Settings → Export backup creates a JSON file that you choose where to save.
- Settings → Import backup restores a previously exported JSON file and replaces current app data.
- Clearing Safari website data, removing browser data, or losing the device can erase local records. Keep backups somewhere safe.
- This package does not provide automatic cloud backup.

## Notes
- This is a Progressive Web App (PWA), not a native App Store app.
- If you want an App Store listing later, a native iOS wrapper and Apple's review/distribution process would be required.
