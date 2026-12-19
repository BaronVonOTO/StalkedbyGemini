# Picnic Protocol

A browser-based, large-scale 3D survival horror game set across two distinct chapters. Collect fragmented memories, uncover what happened at Fernwood Park, and evade relentless stalkers before your **Stalked Bar** drops to 0%.

**Play Live:** [baronvonoto.github.io/StalkedbyGemini](https://baronvonoto.github.io/StalkedbyGemini/)

---

## Gameplay & Levels

### Level 1: Fernwood Picnic (Expanded Fernwood Park)
* **Objective:** Explore the park, touch **6 glowing story orbs** to collect fragmented memories with brief captions, and inspect the **framed picnic photograph**.
* **Survival Mechanic:** Monitor your **Stalked Bar** (starts at 100%) and watch the Stalker's patrol state. If your bar reaches **0%**, you lose.

### Level 2: Sunken Streets & Pine Woods
* **Objective:** Play from the perspective of the woman in the photograph across a wide city-and-forest environment.
* **Stealth & Evasion:** Stalkers attack using blinding **camera flashes**. Break line of sight by ducking behind walls for cover and put distance between yourself and pursuers until they lose interest.

---

## Controls & Interface

Picnic Protocol supports both desktop keyboard/mouse controls and mobile/touch on-screen buttons:

| Action | Desktop Controls | On-Screen / Touch Controls |
| :--- | :--- | :--- |
| **Move** | `W` `A` `S` `D` | Directional Arrows (`▲` `◀` `▼` `▶`) |
| **Look / Rotate Camera** | Mouse pointer or `Arrow Keys` | Touch drag / Camera controls |
| **Interact (Photo Frame)** | `E` | `INTERACT` button |

### In-Game HUD & Settings
* **Stalked Bar:** Tracks your remaining survival meter (`100%` down to `0%`).
* **Fragment Counter:** Displays collected story orbs (`0 / 6`).
* **Stalker Status Indicator:** Shows current AI behavior (e.g., *Patrol*).
* **Brightness Slider:** Adjustable in-game gamma/brightness control for visibility.
* **Level Select:** Start from the beginning or jump straight into Level 2 from the main menu.

---

## Getting Started (Local Development)

Because this is a static web project hosted on GitHub Pages, you can run it locally with any simple HTTP server:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate to the project folder:**
   ```bash
   cd StalkedbyGemini
   ```
3. **Start a local server** (e.g., using Python or VS Code Live Server):
   ```bash
   # Using Python 3
   python -m http.server 8000
   ```
4. Open `http://localhost:8000` in your browser.

---

## Project Structure

```text
StalkedbyGemini/
├── index.html             # Main game container, HUD, and menus
├── picnic-reference.webp  # Reference artwork for the Fernwood Picnic scene
└── ...                    # 3D engine scripts, level logic, and audio/visual assets
```

---

## License

This project is open source. See the repository for license details.
