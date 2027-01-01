# Frostpaw Blaster — Horizon PWA foundation

This is a separate packaging experiment based on the current Frostpaw V13 HTML build.
It does NOT replace the original V12 or the existing V13 files.

## Included
- `index.html`: game build with PWA metadata and service-worker registration.
- `manifest.webmanifest`: installable web-app identity, display settings, and icons.
- `sw.js`: caches the local app shell only.
- `icons/`: 192px and 512px app icons.

## Important limitations
- This is a PWA foundation, not a completed Meta Horizon Store submission.
- Meta's developer documentation describes packaging web apps as PWAs for the Horizon Store. PWA installations run as standalone panels; immersive VR features use WebXR and must be verified on the target Quest/browser/runtime.
- The game still loads Three.js, PeerJS, and Reflector from external CDNs. Those libraries and multiplayer services require network access. The service worker does not claim the whole game works offline.
- The project has not been tested on a Quest headset or through Meta's submission review.
- Host the folder over HTTPS for service workers and PWA behavior. Opening `index.html` directly as a `file://` URL will not activate PWA features.

## Next engineering checks
1. Host this folder on an HTTPS test site.
2. Verify the manifest and service worker in a desktop browser.
3. Test the same hosted build in Quest Browser and confirm WebXR entry, controller input, audio, and multiplayer.
4. Review Meta's current Web/PWA documentation and submission checks with a parent/guardian before any account or publishing steps.
