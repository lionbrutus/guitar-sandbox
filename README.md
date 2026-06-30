# Guitar Sandbox

**Guitar Sandbox**
The application is one file, vibecoded, just to save the idea, maybe I'll add features.
The metronome runs smoothly, i prefer to use it in 2&4 mode (swing / jazz style), i tested it only in Zen Browser (a Firefox Fork) on macOS.

A clean, modern, high-performance Single Page Application (SPA) designed for guitarists and musicians to streamline their practice sessions. Built entirely with native web technologies in a single file, it functions completely offline and stores data directly in the browser.

## 🚀 Key Features

*   **Advanced Web Metronome:** Driven by the high-precision Web Audio API. Synthesizes pristine audio clicks dynamically using internal oscillators rather than relying on external audio samples.
    *   *Swing/Jazz Mode:* Toggle options to emphasize and loop click signals only on beats 2 and 4.
    *   *Step Trainer Mode:* Automatically scales the tempo (BPM) upward by custom increments after a set amount of bars/beats, supporting customizable maximum boundaries and fallback trajectories ("Wayback" speed recovery).
    *   *Tap Tempo:* Real-time average tracking engine to measure and input ambient beats interactively.
*   **Practice Timer:** Integrated stopwatch and countdown interface equipped with rapid presets (1m to 30m) or targeted custom timers. Includes automated hand-offs to log execution times seamlessly upon expiration.
*   **Persistent Practice Logs & Analytics:** Monitors historic workloads directly using LocalStorage. Consolidates performance stats (session totals, cumulative time, global BPM moving average) and charts daily metrics dynamically using an efficient HTML5 Canvas-based micro-graphing system.
*   **Zero Dependencies:** Implemented using pure, lightweight structural standard components. Portable JSON mechanics allow easy manual snapshots, exports, and imports of presets and session tallies.

## 🛠️ Architecture & Tech Stack

This app relies purely on native "Vanilla" mechanics without requiring bulky framework configurations or external pipelines:
*   **Structure:** Semantic HTML5 layout engineered for screen readers and modern device rendering layout trees.
*   **Styling:** Modern utility CSS3 featuring CSS Custom Properties for structural theme variations, flexbox structures, responsive fluid typography media queries, and dark-mode optimization parameters.
*   **Audio Logic:** Mathematical signal generation via `AudioContext`, utilizing sine and triangle waveform oscillators alongside specialized envelope control gains to prevent pop artifacts.
*   **Visual Charts:** Native pixel rendering on `<canvas>` environments with context scaling for strict Retina and high-DPI displays.

## 📦 Getting Started

Since the software is completely self-contained, no installation, compilation, or web servers are required.
1. Save the code into a file named `index.html`.
2. Double-click `index.html` to open it natively in any standard, modern web browser (Chrome, Firefox, Safari, Edge).
3. Happy practicing!
