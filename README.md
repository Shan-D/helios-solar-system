# 🌌 Helios · Interactive 3D Solar System Explorer

An interactive 3D Solar System explorer built in a **single HTML file** using Three.js, procedural Canvas textures, custom GLSL atmospheric shaders, and Web Audio synthesis.

**[🚀 Launch Live Demo]([https://shan-d.github.io/helios-solar-system/](https://shan-d.github.io/helios-solar-system/solar-system.html))**

*(If you kept the filename as `solar-system.html`, use `https://shan-d.github.io/helios-solar-system/solar-system.html` instead.)*

---

## ✨ Features

- **Planets & Moons** — All 8 planets and the Sun with procedural Canvas textures, plus orbiting moons for Earth (*Moon*), Jupiter (*Io, Europa, Ganymede, Callisto*), and Saturn (*Enceladus, Titan*).
- **Visual Details**
  - Saturn's detailed icy rings featuring the Cassini Division.
  - Custom Fresnel GLSL atmospheric glow shaders on Earth, Venus, Mars, and Neptune.
  - A glowing comet on a tilted elliptical orbit with a particle tail oriented away from the Sun.
  - An instanced asteroid belt between Mars and Jupiter.
- **Interactive Modes**
  - **Scale Comparison Mode** — Line up the planets side-by-side at relative sizes.
  - **Floating 3D Labels** — Clickable world, moon, and spacecraft labels projected into 3D space.
  - **Spacecraft Layer** — Toggle and inspect the *ISS*, *JWST*, and *Voyager 1*.
  - **Weight on This World Calculator** — Calculate your weight (`kg` or `lb`) based on each body's surface gravity.
- **Mini-Games**
  - **Mission Quiz** — Identify planets from descriptive clues with score and streak tracking.
  - **60s Timed Challenge** — Race the clock to score as many correct identifications as possible, with your best score saved in `localStorage`.
- **Ambient Space Audio** — Built-in Web Audio API synthesizer with gentle drones and interaction chimes (muted by default).

---

## 🎮 Controls

| Action | Control |
| :--- | :--- |
| **Orbit / Pan / Zoom** | Mouse drag / Right-drag / Scroll wheel |
| **Inspect World or Spacecraft** | Click the 3D object, its label, or bottom chip |
| **Quick-Focus Sun–Neptune** | Keys `0` – `8` |
| **Pause / Resume Simulation** | `Space` (or drag the Speed slider to `0.0×`) |
| **Return to Overview** | `Esc` (or click *Return to Overview*) |

---

## 🚀 Run Locally

No build step or package manager required:

1. Clone this repository or download the latest release (`v1.0`).
2. Open `index.html` (or `solar-system.html`) directly in any modern browser with internet access (for the Three.js CDN).

---

## 🛠️ Built With

- **Three.js** (`v0.170.0`) & `OrbitControls`
- **HTML5 Canvas API** for procedural planet, moon, and ring textures
- **GLSL Shaders** for atmospheric rim glow
- **Web Audio API** for synthesized soundscapes and chimes
- **Vanilla JavaScript & CSS**

---

## 📄 License

MIT License — feel free to explore, fork, and expand the solar system.
