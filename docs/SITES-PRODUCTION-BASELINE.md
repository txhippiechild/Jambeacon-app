# JamBeacon Android production baseline

The JamBeacon Avatar App in ChatGPT Sites owns production at https://jambeacon.com. The verified published baseline is Sites version **131**, commit `c92c5d8edb5a85643ae439b2a676a3cc97b85f48`. Recheck the Sites deployment record when preparing a new build. The GitHub Pages copy is outside the Android synchronization path.

## Android packaging

The `android-play-store-prep` branch builds a Capacitor wrapper around its bundled Vite application. That bundle predates the current Sites implementation and carries its own browser-local state. Its test artifacts do not establish production feature or data parity.

Use the production origin for the first Android parity candidate. A Trusted Web Activity is the proposed packaging path because it runs the live PWA in an Android browser and keeps its existing same-origin sign-in, API calls, and media URLs. Preserve the existing candidate package ID `com.jambeacon.app` if it matches Play Console. Confirm the package and SHA-256 app-signing certificate fingerprint before publishing the Digital Asset Links association in the Sites project. Never commit a signing keystore or a runtime secret. The production association endpoint returned HTTP 404 at inspection.

The Sites export is a web deployment and the live site supports browser installation. A signed Android App Bundle and device verification are separate release steps.

## Data and device acceptance

- Keep the production ChatGPT sign-in, Cloudflare Worker, D1 database, and R2 media on the Sites project. Use existing authenticated routes for Android data.
- Use a test account on the website and Android. Generate or reroll an avatar, save five looks, sign out and back in, and equip or remove an owned item without another purchase. Verify updates both ways.
- Record, save, and replay a test track on both surfaces. Check microphone permissions, playback, private access, and whether any draft is stored locally.
- Preserve device-local campaign progress, shop loadouts, and recording drafts. Inventory the legacy app's local data before replacement and verify recovery before migrating devices.
- Verify the Play billing path separately before distributing a candidate with digital goods. Keep existing entitlements and free users' saved work.

No production deployment, data migration, or Android build is part of this baseline commit.
