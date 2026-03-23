# 🛰️ Orbital Command
### Space Debris & Solar System Tracker

> A high-performance, real-time 3D visualization platform for tracking man-made satellites, space debris, and celestial phenomena.

**Live Demo:** [space-debris-tracker.vercel.app](https://space-debris-tracker.vercel.app/)

---

## ✨ Features

### 📡 Real-Time Satellite Tracking
- **15,000+ Objects:** Fetches live Two-Line Element (TLE) data from **Celestrak** for active satellites and debris fields.
- **SGP4 Propagation:** High-precision orbital mechanics via `satellite.js` to compute exact positions at any point in time.
- **Smart Categorization:** Color-coded markers distinguish payloads, debris fields (Iridium 33, Cosmos 2251), and rocket bodies.

### 🌌 Heliocentric Solar System
- **Accurate Orbital Model:** Sun-centered solar system with planets orbiting at scientifically relative distances and speeds.
- **8K Textures:** High-resolution surface maps for Earth, Moon, Sun, and all major planets.
- **Smooth Navigation:** Fly between planets and focus on any celestial body with fluid camera transitions.

### 🌍 Earth & Environmental Monitoring
- **NASA EPIC Integration:** Real-time daily Earth imagery streamed directly from the DSCOVR satellite.
- **Natural Events Layer:** Visualize recent earthquakes, coronal mass ejections (CMEs), and significant geophysical events on the globe.
- **ISS Live Tracker:** Monitor the International Space Station in real time — current crew, live position, and orbital path projection.

### 🗺️ Analysis & Data Tools
- **Advanced Filters:** Sort and filter objects by type (Payload / Debris), altitude band (LEO → GEO), or country of origin.
- **Time Controls:** Simulate orbital motion in real time, fast-forward, or rewind to any historical moment.
- **Conjunction Analysis:** Automatically detect and visualize close-approach events between tracked objects.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 19 (Vite) |
| 3D Engine | Three.js / @react-three/fiber |
| State Management | Zustand |
| Orbital Physics | satellite.js (SGP4) |
| Styling | Tailwind CSS 4 |
| Deployment | Vercel |

---

## 📡 Data Sources

| Source | Data Provided |
|---|---|
| [Celestrak](https://celestrak.org/) | NORAD TLE orbital elements |
| [NASA APIs](https://api.nasa.gov/) | EPIC Earth imagery, NEO asteroids, DONKI space weather, EONET natural events |
| [Open Notify](http://open-notify.org/) | ISS live location and crew status |
| [USGS](https://earthquake.usgs.gov/) | Real-time earthquake feed |

---

## 🚀 Getting Started

### Prerequisites
- Node.js `18.x` or later
- npm or yarn

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Rakesh/Orbital-Command.git
cd space-debris-tracker

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev

# 4. Build for production
npm run build
```

---

## 🏷️ Topics

`space-debris` · `satellite-tracking` · `threejs` · `orbital-mechanics` · `real-time-tracking` · `astrodynamics` · `nasa-api` · `react` · `vite` · `visualization`

---

*Developed by **Rakesh**. Advancing space situational awareness through open visualization.*
