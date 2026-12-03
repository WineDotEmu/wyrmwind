# Wyrmwind: Skyriders of the Shattered Realm

A tiny high-fantasy 3D flight game that runs in the browser and installs as a PWA. Choose a **Wyvern**, **Griffon**, **Pegasus** or **Phoenix**, then fly a loop of 12 golden rings across a low-poly archipelago of mountains, castles and floating islands.

**Play:** https://winedotemu.github.io/wyrmwind/

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Dive / climb | W S or ↑ ↓ | drag left side up/down |
| Bank | A D or ← → | drag left side left/right |
| Rudder | Q E | none |
| Flap (boost, uses stamina) | Shift or Space | hold FLAP |
| Pause / choose mount | Esc or P | II button |

Diving builds speed and climbing bleeds it off. If you fly too slow, you stall. Your best time is saved for each mount.

## Tech
- Four files: `index.html` (all game code and CSS), `manifest.json`, `sw.js` and `icon.png`. There is no build step.
- Uses [Three.js](https://threejs.org) r160 from the jsDelivr CDN. The service worker caches it, so the game works offline after your first visit.
- Built for weak hardware. Every kind of prop is drawn as one instanced draw call, there are no shadows or post-processing, and the render resolution adapts to keep the frame rate up.

## Hosting
Any static host works. For GitHub Pages, go to **Settings → Pages → Deploy from branch → `main` / root**.
To run it locally: `python3 -m http.server`. The service worker needs http(s), so opening the file directly won't work.
