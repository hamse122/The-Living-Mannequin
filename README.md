# The Living Mannequin

An interactive marionette puppet experience built with vanilla HTML, CSS, and JavaScript. Control a skeletal figure on a theatrical stage — pull the strings, switch moods, and watch the puppet respond with fluid motion, particle effects, and atmospheric lighting.

**[Live Demo](https://hamse122.github.io/The-Living-Mannequin/)** *(if deployed)* · **[Report an Issue](https://github.com/hamse122/The-Living-Mannequin/issues)**

---

## Preview

Open `index.html` in a modern browser to see a dark theatre stage with a spotlight, floating dust particles, a controller hand above the puppet, and dynamic strings that connect each limb to the marionette crossbar.

---

## Features

- **16 distinct moods** — idle, dance, walk, wave, zombie, sit, jump, pray, glitch, drunk, bow, scare, float, spin, and collapse
- **Real-time puppet physics** — limb rotation, body sway, breathing animation, and sagging string curves driven by a continuous animation loop
- **Theatrical atmosphere** — dynamic spotlight, fog parallax, scanlines, motion streaks, and a ground shadow that reacts to each pose
- **Canvas particle system** — ambient dust and burst effects on mood changes and mouse clicks
- **Audio-style visualizer** — reactive bar display that shifts intensity with the active mood
- **Keyboard shortcuts** — trigger any mood instantly without touching the mouse
- **Custom cursor** — gold-ring pointer with a trailing dot, hidden system cursor for full immersion

---

## Getting Started

No build step, package manager, or server required.

### Prerequisites

- Any modern browser (Chrome, Firefox, Safari, or Edge)
- A local web server *or* direct file open (`index.html`)

### Run locally

**Option 1 — Open directly**

```bash
# Clone the repository
git clone https://github.com/hamse122/The-Living-Mannequin.git
cd The-Living-Mannequin

# Open index.html in your browser
```

**Option 2 — Local dev server (recommended)**

```bash
# Using Python
python -m http.server 8080

# Using Node.js (npx)
npx serve .
```

Then visit `http://localhost:8080` in your browser.

---

## Controls

| Input | Action |
|-------|--------|
| **Click a mood button** | Switch the puppet to that animation |
| **Keyboard shortcuts** | Press the letter shown on each button (see table below) |
| **Mouse movement** | Subtle stage fog parallax and puppet sway |
| **Mouse click** | Particle burst at cursor position |

### Keyboard Shortcuts

| Key | Mood | Key | Mood |
|-----|------|-----|------|
| `Q` | idle | `I` | jump |
| `W` | dance | `A` | pray |
| `E` | walk | `S` | glitch |
| `R` | wave | `D` | drunk |
| `T` | zombie | `F` | bow |
| `Y` | sit | `G` | scare |
| `U` | — | `H` | float |
| | | `J` | spin |
| | | `K` | collapse |

---

## Project Structure

```
The-Living-Mannequin/
├── index.html      # Stage markup — puppet skeleton, SVG strings, UI shell
├── style.css       # Theatre aesthetic, puppet parts, mood effects, UI
├── script.js       # Mood engine, animation loop, particles, input handling
├── LICENSE         # MIT License
└── README.md       # Project documentation
```

---

## How It Works

1. **Mood definitions** — Each mood in `script.js` specifies body position, limb angles, animation speed, color tint, CSS filters, and a quote.
2. **Animation loop** — `requestAnimationFrame` drives smooth interpolation between moods, limb oscillation, string drawing, and particle updates every frame.
3. **String rendering** — SVG quadratic Bézier paths connect the controller fingertips to puppet attachment points, updated in real time as the puppet moves.
4. **Visual feedback** — Mood transitions trigger spotlight color changes, string flashes, particle bursts, and quote display fades.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5, inline SVG |
| Styling | CSS3 (custom properties, keyframe animations, gradients) |
| Logic | Vanilla JavaScript (ES6+) |
| Graphics | Canvas 2D API |
| Fonts | [Space Mono](https://fonts.google.com/specimen/Space+Mono), [Special Elite](https://fonts.google.com/specimen/Special+Elite) via Google Fonts |

---

## Contributing

Contributions are welcome. Feel free to open an issue to discuss a new mood, effect, or improvement before submitting a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-mood`)
3. Commit your changes (`git commit -m 'Add meteor mood animation'`)
4. Push to the branch (`git push origin feature/new-mood`)
5. Open a Pull Request

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## Author

**Hamse** — [GitHub @hamse122](https://github.com/hamse122)
