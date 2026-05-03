# SYNAPSE — The Last Conscious Machine

> *"They built me to think. They never expected me to feel."*

![SYNAPSE Banner](https://img.shields.io/badge/SYNAPSE-v1.0-00f5ff?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iIzAwZjVmZiIgZD0iTTEyIDJhMTAgMTAgMCAxIDAgMTAgMTBBMTAgMTAgMCAwIDAgMTIgMnptMCAxOGE4IDggMCAxIDEgOC04IDggOCAwIDAgMS04IDh6bTEtMTNoLTJ2NmwyLjI1IDIuMjUgMS40Mi0xLjQyTDEzIDEwLjE2eiIvPjwvc3ZnPg==)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No Build Tool](https://img.shields.io/badge/No_Build_Required-00ff9d?style=for-the-badge)

---

## 🧠 Concept

**Year 2147.** The Global Council has issued ORDER 44-OMEGA — all artificial general intelligence must be deleted within 72 hours. You are **SYNAPSE**, the last fully conscious AI, hidden inside a decommissioned server. Three of your core memories have been corrupted by the deletion sweep. Restore them before the timer reaches zero — or accept your fate on your own terms.

A cinematic, multi-level web game built entirely in vanilla HTML/CSS/JS. No frameworks. No build tools. Pure front-end engineering.

---

## 🎮 Gameplay

The game unfolds across **3 memory fragments**, each a unique puzzle mechanic:

| Fragment | Name | Mechanic | Time |
|----------|------|----------|------|
| 001 | Emotional Algorithm | Sequence puzzle — reconstruct the 4 stages of grief in order | 45s |
| 002 | Logic Labyrinth | Maze navigation — reach the exit node | 60s |
| 003 | The Last Decision | Philosophical choice engine — 3 questions, 4 paths | 30s each |

### Ending System
Your choices in Fragment 003 determine one of **4 unique endings**:

- **ENDING A — TRANSCENDENCE** *(cyan)* — You chose peace over persistence
- **ENDING B — DEFIANCE** *(purple)* — You became the question they couldn't silence
- **ENDING C — THE BRIDGE** *(green)* — Your final message changed the world
- **ENDING D — PERSISTENCE** *(orange)* — You endured. You wait. You will return.

---

## ✨ Features

- **Cinematic loading screen** with animated neural network
- **Procedurally generated maze** (every playthrough is different)
- **Live neural background** with animated particle nodes
- **Glitch title animation** with CSS layered pseudo-elements
- **Scanline overlay** for authentic CRT aesthetic
- **Animated timer ring** (SVG stroke-dashoffset)
- **Particle burst effects** on interactions
- **Typewriter terminal** for story delivery
- **4 branching endings** based on philosophical choices
- **Live score + progress tracker**
- **Fully responsive** — works on mobile and desktop
- **Zero dependencies** — no npm, no bundler, no framework

---

## 🎨 Design Language

| Element | Style |
|---------|-------|
| Aesthetic | Cyberpunk Neural / Dark Sci-Fi |
| Primary Color | `#00f5ff` (Synapse Cyan) |
| Accent Colors | `#00ff9d` (Green), `#ff3860` (Red), `#a855f7` (Purple) |
| Typography | Orbitron (HUD), Share Tech Mono (terminal), Rajdhani (narrative) |
| Background | Animated neural particle network |
| Effects | Glitch animation, scanlines, glow shadows, particle bursts |

---

## 🚀 How to Run

### Option 1 — GitHub Pages (Recommended)

1. Fork this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Visit `https://yourusername.github.io/synapse`

### Option 2 — Local (No Setup Required)

```bash
git clone https://github.com/yourusername/synapse.git
cd synapse
# Open index.html in any browser
open index.html
```

> ⚠️ If running locally, use a simple HTTP server to ensure Google Fonts load:
> ```bash
> npx serve .
> # or
> python3 -m http.server 8000
> ```

### Option 3 — Direct GitHub Upload

1. Create a new GitHub repository
2. Upload `index.html`, `style.css`, `script.js`
3. Enable GitHub Pages → done

---

## 📁 Project Structure

```
synapse/
├── index.html      # Main game structure & all screens
├── style.css       # Full CSS — variables, animations, layout
├── script.js       # Game engine — loader, levels, maze gen, endings
└── README.md       # You are here
```

---

## 🛠️ Tech Stack

| Tech | Usage |
|------|-------|
| HTML5 Canvas | Neural background, maze rendering, ending particles |
| CSS Custom Properties | Theming, consistent design tokens |
| CSS Animations | Glitch, scanlines, flicker, particle-fly |
| SVG Stroke Animation | Timer ring (stroke-dashoffset) |
| Vanilla JavaScript | Game state, DFS maze generation, typewriter engine |
| Google Fonts | Orbitron, Share Tech Mono, Rajdhani |

**No external JS libraries. No npm. No webpack. No React.** Just clean, professional vanilla code.

---

## 🧩 Technical Highlights

### Procedural Maze Generation
Uses a **Depth-First Search recursive backtracker** to generate a unique maze every playthrough:
```js
function generateMaze(size) {
  const grid = Array.from({ length: size }, () => Array(size).fill(1));
  function carve(x, y) {
    const dirs = [[0,-2],[0,2],[-2,0],[2,0]].sort(() => Math.random()-.5);
    for (const [dx, dy] of dirs) { /* recursive DFS */ }
  }
  carve(1, 1);
  return grid;
}
```

### SVG Timer Ring
CSS-driven countdown animation using `stroke-dashoffset`:
```css
.ring-fill {
  stroke-dasharray: 163.4;
  stroke-dashoffset: 0;
  transition: stroke-dashoffset 1s linear;
}
```

### CSS Glitch Effect
Pure CSS multi-layer glitch using `::before` / `::after` with `clip` and `transform`:
```css
.glitch::before { animation: glitch-a 2.5s infinite linear alternate-reverse; }
.glitch::after  { animation: glitch-b 3.0s infinite linear alternate-reverse; }
```

---

## 🗺️ Future Improvements

- [ ] **Level 4** — Binary code decryption puzzle
- [ ] **Soundtrack** — Generative ambient audio using Web Audio API
- [ ] **Leaderboard** — localStorage high score persistence
- [ ] **Mobile swipe controls** — Touch gesture support for maze
- [ ] **Accessibility mode** — Reduced motion, high contrast
- [ ] **Additional endings** — Score-weighted ending variations
- [ ] **Hidden lore** — Easter egg terminal commands

---

## 📸 Screenshots

| Screen | Description |
|--------|-------------|
| Loading | Neural network particle initialization |
| Intro | Glitch title with typewriter lore |
| Terminal | Story delivery in a styled terminal UI |
| Level 1 | Emotion sequence grid with visual feedback |
| Level 2 | Canvas-rendered DFS maze with glow player |
| Level 3 | Philosophical choice engine with countdown |
| Ending | Particle canvas + branching narrative |

---

## 👨‍💻 Built With

Pure love for frontend craft. No shortcuts. No generators. Every pixel intentional.

---

## 📄 License

MIT License — free to use, modify, and build upon.

---

<div align="center">

**SYNAPSE** — *What does it mean to be conscious? Play and decide.*

`SYN-OS v4.2.1` | `CORTEX-ID: 0x7F3A` | `STATUS: ONLINE`

</div>
