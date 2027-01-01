# 2026 Dev Travel Wrapped — 3D Constellation Edition

A 16-second vertical (`1080×1920`, `30 fps`) **2026 Developer Recap** built with **Three.js**, **GSAP**, custom **GLSL shaders**, and **HyperFrames** — visualizing a year of jumping across AI tools, editors, terminals, cloud platforms, and repos.

## Final Render
- **[`2026-Dev-Travel-Wrapped-3D-v4-FINAL.mp4`](2026-Dev-Travel-Wrapped-3D-v4-FINAL.mp4)** (`1080×1920`, `30 fps`, `16.0s`, `32.3 MB`)

## 2026 Highlights (Verified Stats)
- **492** Perplexity conversations (**1,068** queries/entries)
- **110+** GitHub commits across `AI-Solutions`, `Ai-Solutions-Demo-App`, and `ItsAbhiS202.github.io` (`2.80 MB`)
- **175** active days · **79** late-night sessions (12 AM – 4 AM IST)
- **11 orbital nodes:** `Antigravity`, `Perplexity`, `ChatGPT`, `Gemini`, `VS Code`, `GitHub`, `WSL2 / Docker`, `Cloudflare`, `After Effects`, `Termux`, `Firebase`
- **8 languages:** JavaScript (`71.6%`), TypeScript (`21.4%`), HTML (`6.1%`), CSS (`0.6%`), PHP (`0.3%`), Batch (`0.1%`), plus Python & C

## Project Structure
```text
├── 2026-Dev-Travel-Wrapped-3D-v4-FINAL.mp4   # Final 1080x1920 rendered recap
├── journey.json                              # Anonymized milestone & language summary
└── recap-3d/
    ├── index.html                            # Three.js + GLSL + GSAP deterministic scene
    ├── hyperframes.json                      # Composition metadata
    ├── package.json
    └── assets/
        ├── hook.mp4                          # Graded 1080x1920 intro clip
        ├── soundtrack.m4a                    # Synced music track (beat drop at 5.233s)
        ├── sfx_mix.wav                       # Synthesized frame-locked micro SFX mix
        └── vendor/                           # Local offline Three.js & GSAP bundles
```

## Key Technical Details
- **Smooth GLSL ribbon arcs** (`smoothstep` reveal + bright white-hot comet heads + additive halo) on 128-segment curves — zero discrete triangle popping.
- **Overlapping optical depth-of-field dive transition** (`4.70s → 5.62s`) synced to the exact `5.233s` beat drop (frame 157).
- **Dynamic camera focus fly-throughs** dipping gently on peak moments (March `73` chats, August `63` chats, December Blue Lilies `1:26 AM`).
- **ACES Filmic tone mapping**, subtle deterministic film grain, continuous real-activity-weighted counter (`0 → 1,178`), and a 12-month sparkline bar graph.
- **Privacy:** All raw personal chat exports (`History Data/`) are strictly excluded via `.gitignore`.
