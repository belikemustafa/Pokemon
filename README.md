# PokéSpotle — Pokédex & Creature Guessing Studio

**PokéSpotle** is a single-page Pokémon guessing game across the full **National Pokédex (Gen 1–9, #1–#1025)**. Deduce the mystery Pokémon in up to 10 guesses using color-coded bio, ecology, evolution-family, base-stat, shared-move, and audio clues.

🔗 **Live App / Play:** [https://pokemon-1au.pages.dev](https://pokemon-1au.pages.dev)

---

## Features

- **Full Gen 1–9 Pokédex (#1–#1025):** Instant 0ms startup with live [PokéAPI](https://pokeapi.co/) data hydration, non-blocking evolution-chain resolution, and a `localStorage` LRU cache.
- **Rich Deduction Cards:**
  - **CinePalette Barcode & Types:** Type-color spectrum strip and exact type badge highlights.
  - **Bio & Ecology Tiles:** National Dex `#` (±100), **Gen** (±1), **Region**, **Habitat**, **Stage** (`Basic`, `Stage 1`, `Stage 2`, `Legendary`), **Height** (±0.4 m), and **Weight** (±15 kg) with `🟩` exact, `🟨` close, and `↑` / `↓` directional hints.
  - **7-Tile Base Stats Strip:** **BST** (±45) alongside **HP, ATK, DEF, SPA, SPD, and SPE** (±15) with directional arrows.
  - **Evolution Family & Shared Moves:** Highlights a `🧬 Same Evo Family!` badge when guessing a relative in the target's evolutionary chain, green chips for shared notable moves, and total shared move count.
- **Play Modes & Pool Filters:**
  - **Endless**, **Time Limit** (60s / 90s / 120s presets or custom 15–900s timer), and **Challenge** mode (searchable 1–1025 Pokémon picker generating shareable `#challenge=` links).
  - Filter the mystery pool by **Generation (1–9)** and **Evolution / Tier** (`All`, `Basic`, `Evolved`, `Legendary`), or jump in with **Lucky First Guess** and randomized starter pills.
- **Audio Clues & Pokédex Cries:** Click any guessed Pokémon's artwork to play its official PokéAPI `.ogg` cry, unlock the **Mystery Audio Clue** (official cry + 12s Web Audio synth theme) on Guess 5, and toggle tactile UI sound effects.
- **Progressive Hints & Optional Gemini Clue:** Unlock up to 3 spoiler-free Pokédex clues starting from Guess 3 (1 per guess), plus an optional **Google Search AI Clue (Gemini)** when configured with your own Google AI Studio key in Settings.
- **Studio Customization & Sharing:** 4 color palettes (*Abyssal Carbon*, *Midnight Slate*, *Pure Obsidian Black*, *Matinee Ivory*), 4 accents, 4 classic font pairings, toggleable 60fps ambient particle canvas & victory burst, session streak stats, and a copyable emoji result grid.

---

## Mobile & Phone Compatibility

- **Responsive Phone Layouts:** Dedicated `@media (max-width: 680px)` and `@media (max-width: 440px)` breakpoints tuned for `360px–430px` phone screens, `env(safe-area-inset-*)` notch/gesture-bar padding, and touch-friendly tap targets.
- **Virtual Keyboard & Viewport Stability:**
  - Uses `interactive-widget=overlays-content` in the viewport meta tag alongside `MobileViewportGuard`, which locks `--stable-vh` to width changes so the layout does not jump or reflow when the soft keyboard opens or closes.
  - Enforces `16px` input font sizing on touch/mobile screens to prevent iOS Safari auto-zoom on focus, and restores scroll position cleanly on blur.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, and ES6+ JavaScript in a single self-contained [index.html](index.html) (HTML5 Canvas particles & Web Audio API synthesizer)
- **Data & Media:** [PokéAPI](https://pokeapi.co/) (`pokeapi.co/api/v2/`) and official PokéAPI sprites/cries
- **Hosting:** Cloudflare Pages ([https://pokemon-1au.pages.dev](https://pokemon-1au.pages.dev))

---

## Run Locally

No build step or dependencies are required:

```bash
git clone https://github.com/belikemustafa/Pokemon.git
cd Pokemon
```

Open `index.html` directly in your browser, or serve the directory with any static file server:

```bash
python -m http.server 8000
# or
npx serve .
```