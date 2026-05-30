# 🌆 NEON PURGE

A stylish single-file 3D first-person shooter built with [three.js](https://threejs.org/) — synthwave aesthetic, bloom-soaked neon, waves of glowing mushroom enemies, and a pile of power-ups. No build step, no dependencies to install: it's one `.html` file.

![three.js](https://img.shields.io/badge/three.js-r160-000000?logo=three.js)
![single file](https://img.shields.io/badge/build-none%20required-5ffbf1)
![license](https://img.shields.io/badge/license-MIT-ff3df0)

## ▶ Play

**[Play it live](https://USERNAME.github.io/neon-purge/)** *(replace `USERNAME` once GitHub Pages is enabled)*

Or run locally — just open `index.html` in any modern browser. three.js loads from a CDN, so you need an internet connection on first launch.

## 🎮 Controls

| Action | Key |
| --- | --- |
| Move | `W` `A` `S` `D` |
| Aim | Mouse |
| Fire | Left click (hold for auto weapons) |
| Sprint | `Shift` |
| Jump | `Space` |
| Reload | `R` |
| Swap weapon | `1` `2` `3` |
| Pause / release cursor | `Esc` (click overlay to resume) |

## ✨ Features

- **Synthwave world** — gradient sky, striped retro sun, glowing grid floor, neon pillars, and a full UnrealBloom post-processing pass.
- **3 weapons** — Pulse Rifle (auto), Scatter Cannon (shotgun spread), Needler SMG (high rate of fire).
- **4 enemy types** — adorable but deadly neon **mushrooms**: chasing drones, fast wisps, distance-keeping shooters that lob homing orbs, and chunky bullet-sponge tanks.
- **Power-ups** — +Health, Rapid Fire, Double Damage, Overdrive (speed), Shield, and full Ammo, each with an on-screen pickup callout.
- **Juice** — muzzle flashes, tracers, floating damage numbers, explosion shockwaves, screen shake/flash, combo multiplier, and a live **radar minimap**.
- **Endless escalating waves** with between-wave heals.
- **Procedural WebAudio SFX** — every sound is synthesized in-browser; no audio files.

## 🛠 Tech

Pure HTML + JavaScript (ES modules) + three.js r160 via CDN import map. Everything — rendering, physics, AI, audio, UI — lives in a single self-contained file.

## License

MIT — see [LICENSE](LICENSE).
