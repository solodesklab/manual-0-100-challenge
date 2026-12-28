# Manual 0–100 Challenge

![Manual 0–100 Challenge cover](cover.png)

A free browser game built around real manual-transmission physics and a live 4-stroke engine sound synthesizer (AudioWorklet). No MP3 files, no installs — it opens and runs straight in your browser.

**Play now:** https://solodesklab.github.io/manual-0-100-challenge/

## What it is

Can you launch a manual car to 0–100 km/h cleanly — without stalling?

Pick one of **15 real cars**, each with its own gear ratios, weight, power delivery and engine character (inline-4, straight-6 / flat-6, crossplane V8, V12):

F40 · Carrera GT V10 · Murciélago V12 · 488 Pista · R34 GT-R · E46 M3 · 911 GT3 · Mustang Dark Horse · S2000 · Civic Type R · GR86 · MX-5 and more.

## How to play

- Hold the clutch, build revs, find the bite point and release — dump it too early and you stall.
- Shift with the **H-gate gear stick** and clutch, or flip to **paddle-shift mode**.
- Chase three targets: **0–100 km/h**, **0–160 km/h** and **0–230 km/h**.
- Your best runs are saved in your browser.

### Controls

| Action | Key |
| --- | --- |
| Gas | `W` / `↑` / `Space` |
| Clutch (hold) | `Shift` / `Z` |
| Pick a gear | `1`–`6` |
| Neutral | `0` or `N` |
| Shift down / up | `Q` / `E` or `←` / `→` |
| Restart the run | `R` |

On-screen touch buttons (pedals, gear stick, paddles) work on mobile too.

## Made by SelectAuto

Car comparisons, real ownership costs and buying guides on YouTube:  
https://www.youtube.com/@Select_auto_car

Want the full comparison pack? **$3 EV & New Car Buyer's Kit** (early-bird code `EARLY1`):  
https://devtoolstested.gumroad.com/l/ev-buyer-kit/EARLY1

## Tech notes

- Single self-contained `index.html` (~124 KB uncompressed) — no build step, no external dependencies.
- Engine sound is synthesized in real time with a 720° crank-angle model and per-cylinder firing order:
  - **I4** (MX-5, GR86, Type R, S2000): 180° even firing
  - **I6 / Flat-6** (R34 GT-R, E46 M3, 911 GT3): 120° silky howl
  - **Crossplane V8** (Mustang Dark Horse): asymmetric firing intervals
  - **V12** (Murciélago) and **V10** (Carrera GT): high-pitched exotic howl
- Hosted for free on GitHub Pages. Release: `v10`.
