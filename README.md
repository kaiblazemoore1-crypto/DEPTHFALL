# DEPTHFALL
**Something is waiting below.**

DEPTHFALL is an original first-person horror-survival prototype set inside an abandoned underground research complex after a containment failure. Its physical movement takes inspiration from arm-driven VR locomotion games, while its setting, creature, map, visuals, and identity are original.

## Play
Open `index.html` from a secure web host (HTTPS is required for WebXR). The project uses Three.js from jsDelivr, so an internet connection is needed.

- **Desktop:** WASD / arrow keys to move, mouse to look, E to interact.
- **Mobile:** drag on the scene to look; use the on-screen directional controls; get close to an object and press E (keyboard not available on most phones yet — interaction prompt is shown).
- **Meta Quest:** open the HTTPS page in the Quest Browser and press **ENTER VR**. WebXR immersive mode requires a compatible browser and headset permission. Move your controllers to pull yourself forward; movement support is an early prototype.

## Current prototype
- 3D underground corridor with side rooms, pipes, warning lights and an elevator.
- A roaming original creature that reacts when you get close.
- Find the access key, avoid the creature, and reach the elevator.
- Desktop, touch and experimental WebXR movement support.

## Honest limitations
This is an early single-player browser prototype, not a finished native Quest APK. Multiplayer, voice chat, persistent saves, native mobile packaging, polished gorilla-style arm locomotion, sound design, full room layouts, and performance tuning are not implemented yet. The current mobile build uses touch movement; the Quest build uses experimental controller-motion movement. Test on the target headset before treating it as release-ready.

## Run locally
Serve this folder from a local HTTP server. For WebXR, deploy it to HTTPS. No build step is required; the browser loads the ES modules directly.
