# Emberdale: an open-world browser game

A 3D open-world exploration game that runs in the browser with Three.js (r128).

Wander a valley of forests, lakes and snowy peaks. You play as an animated human (Mira or Kai), talk to villagers, find ten star crystals to relight the village beacon, rescue a lost cat, collect coins, and buy boots, a lantern and a glider. It has a full day and night cycle, a minimap and world map, and keyboard, mouse or touch controls.

## Run it

The page loads its model files with `fetch`, so serve the folder over HTTP rather than opening the file directly:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ in a browser.

## Controls

| Input | Action |
| --- | --- |
| WASD / arrows | Move |
| Mouse (click to lock) | Look around |
| Shift | Run |
| Space | Jump; hold in the air to glide (once you own the glider) |
| E | Talk / interact |
| M | World map |
| Mouse wheel | Zoom |
| Esc | Pause |

On touch screens an on-screen joystick and buttons appear.

## Files

- `index.html`: the whole game (world generation, characters, quests, HUD).
- `js/GLTFLoader.js`, `js/SkeletonUtils.js`: Three.js r128 example scripts (MIT licence).
- `models/soldier.json`, `models/michelle.json`: the Soldier and Michelle character models from the Three.js examples, converted from `.glb` to embedded glTF JSON. Both are Mixamo characters.

Three.js itself is loaded from cdnjs.
