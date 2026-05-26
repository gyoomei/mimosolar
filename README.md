# 🪐 MiMoSolar

### Interactive Solar System Explorer — Powered by Xiaomi MiMo V2.5

Explore our solar system with real-time orbital simulation. Watch planets orbit the Sun with accurate relative periods, click any planet for detailed stats (mass, diameter, temperature, moons), and zoom in or out to explore. Two view modes — 3D-like perspective and top-down — with adjustable speed. Zero dependencies, single HTML file.

[![Live Demo](https://img.shields.io/badge/Live-Demo-000?style=for-the-badge&logo=github)](https://gyoomei.github.io/mimosolar/)
[![Try Now](https://img.shields.io/badge/Try-Now-fbbf24?style=for-the-badge&logo=googlechrome)](https://gyoomei.github.io/mimosolar/)
[![AI](https://img.shields.io/badge/AI-Xiaomi%20MiMo%20V2.5-f97316?style=for-the-badge)](https://mimo.xiaomi.com/)
[![Zero API](https://img.shields.io/badge/Zero-API-22c55e?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 📖 The Problem

Solar system simulators are either too complex (Space Engine, Universe Sandbox) or too simple (static images). There's no instant browser-based explorer that shows real-time orbital motion with clickable planet details — no installs, no accounts, no waiting.

## ✨ How it works

```
You watch:    Planets orbit the Sun in real-time
You click:    Any planet → stats panel (mass, diameter, moons, fun facts)
You control:  Speed slider, zoom slider, orbit/top view toggle
You explore:  Zoom in to see details, zoom out for full system
```

**That's the entire UX** — watch, click, explore. No accounts, no downloads, no loading screens.

## 🎯 Core Features

| Capability | Detail |
|---|---|
| Planets | All 8 planets + Sun with accurate relative orbital periods |
| Views | 3D-like orbit perspective + top-down view |
| Planet Info | Click for: mass, diameter, temperature, moons, day/year length, fun fact |
| Sun | Central star with radial glow effect |
| Rings | Saturn and Uranus ring visualization |
| Stars | 300 twinkling background stars |
| Speed | 0–2× simulation speed |
| Zoom | Mouse wheel + slider zoom |
| Dark/Light | Toggle with persistence |
| Pause | Freeze simulation to study positions |

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│  Canvas 2D ── Orbital Simulation        │
│       │                                  │
│  9 Bodies ── Sun + 8 planets            │
│  Each: name, dist, radius, period,      │
│        color, mass, temp, moons, fact   │
│       │                                  │
│  Orbit: angle = (day/period) × 2π       │
│  Orbit view: ellipse (ry = rx × 0.35)   │
│  Top view: circle                        │
│       │                                  │
│  Sun glow: radial gradient               │
│  Planet: radial gradient (3D shading)    │
│  Rings: ellipse stroke                   │
│  Stars: twinkling points                 │
└─────────────────────────────────────────┘
```

## 💡 Architecture Decisions

**Why relative orbital periods?** Mercury orbits 4.35× faster than Earth, Neptune takes 165× longer. Using actual ratios means the simulation naturally shows Mercury whipping around while Neptune barely moves — educationally accurate without needing numbers.

**Why perspective orbit (3D-like)?** A top-down circle looks flat. Tilting the Y-axis to 35% creates a convincing 3D perspective that makes the solar system feel spatial. The toggle lets users compare both views.

**Why radial gradients for planets?** Real planets have limb darkening — edges appear darker than centers. A radial gradient offset by 30% toward the light source creates convincing 3D shading on a 2D canvas.

## 🧪 Try these examples

| Action | Result |
|---|---|
| Watch Mercury orbit | 88-day period means it circles fast |
| Click Saturn | See ring planet stats: 146 moons, 29.5-year orbit |
| Zoom out fully | See all 8 planets at once |
| Switch to Top View | See circular orbits from above |
| Pause + study | Freeze to compare planet positions |

## 🛠️ Stack

- **Frontend:** Vanilla JavaScript, single HTML file (~20KB)
- **Canvas:** HTML5 Canvas 2D with radial gradients and ellipses
- **Fonts:** [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) + [Outfit](https://fonts.google.com/specimen/Outfit) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)
- **Hosting:** GitHub Pages (zero infra cost)

## 🚀 Quick Start

```bash
git clone https://github.com/gyoomei/mimosolar.git
open mimosolar/index.html
# or
python3 -m http.server 8080 -d mimosolar
```

## 📄 License

MIT — free for personal and commercial use.

**Built with 🧠 [Xiaomi MiMo V2.5](https://mimo.xiaomi.com/) · Submitted to [MiMo 100T program](https://mimo.xiaomi.com/)**
