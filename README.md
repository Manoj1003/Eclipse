# ECLIPSE 3

A minimalist, precision geometry puzzle game built as a single, zero-dependency HTML file. Drag three smaller discs onto a larger stationary target circle to achieve **100.00% coverage**—with one catch: once a disc is dropped inside the arena, it locks permanently in place.

---

## Gameplay & Mechanics

* **The Objective:** Completely cover the locked center target circle ($R = 120\text{px}$) using 3 smaller movable discs. If even a **single pixel** of the target remains exposed after the final drop, you fail.
* **One-Shot Lock-On-Drop:** Releasing a disc inside the target arena permanently latches it with a crisp lock ring. It cannot be dragged or repositioned again until you reset the round.
* **Automatic Verification:** Locking the 3rd disc triggers a pixel-accurate coverage check using an offscreen `<canvas>` with `destination-out` compositing and `getImageData()` pixel buffer scanning.
* **Visual Feedback:**
  * **Exposed (Fail):** Highlights the exact uncovered pixel slivers on the target so you can see precisely where you missed.
  * **Total Eclipse (Win):** Triggers a completion celebration when 0 target pixels remain visible.
* **Solution Hint:** Toggle the hint icon in the top bar to reveal the optimal equilateral triangle ghost rings ($R/2 = 60\text{px}$ from center).

---

## Geometry & Difficulty Modes

By Euclidean geometry, the theoretical minimum radius required for 3 equal circles to completely cover a circle of radius $R$ is:

$$r_{\min} = \frac{\sqrt{3}}{2} R \approx 0.866 \times R$$

For a target radius of $R = 120\text{px}$, $r_{\min} \approx 103.92\text{px}$. Every difficulty mode stays strictly above this threshold so every round is mathematically winnable:

| Mode | Disc Radius ($r$) | Margin for Error |
| :--- | :--- | :--- |
| **Relaxed / Novice** | `114 px` | Generous overlap |
| **Precision** *(Default)* | `108 px` | Tight, balanced |
| **Master / Grandmaster** | `105.5 px` | Unforgiving, near-exact |

---

## Features

* **Zero Dependencies:** Pure HTML5 Canvas, embedded CSS, and vanilla JavaScript in a single `eclipse3.html` file.
* **Light & Dark Mode:** Switch seamlessly between crisp studio Light Mode (`#F2F2F7`) and Obsidian Dark Mode (`#0A0A0C`).
* **iPadOS Glass UI:** Layered frosted-glass floating bars, segmented controls, and popover menus.
* **Color Studio:** Customize both the target circle and movable disc colors on the fly with curated presets or custom color pickers (includes low-contrast warning).
* **Cross-Platform Input:** Smooth mouse and touch drag-and-drop via Pointer Events with `devicePixelRatio` scaling for sharp Retina rendering.
* **Synthesized Audio:** Subtle mechanical clicks, lock latches, suspense sweeps, and win/fail chimes powered by the Web Audio API (toggleable).

---

## Getting Started

1. Clone or download this repository (or save `eclipse3.html` locally).
2. Open `eclipse3.html` directly in any modern web browser (Chrome, Safari, Firefox, Edge).
3. No build step, server, or package installation required.

```bash
# Optional: serve locally
python3 -m http.server 8000
# Then visit http://localhost:8000/eclipse3.html
