# THE HOLLOW CROWN

A dark fantasy roguelike deckbuilder built with React, TypeScript, and Vite.

THE HOLLOW CROWN is a single-player card battler set in a bleak, ash-covered fantasy world. Build a deck, choose your path through dangerous dungeons, battle enemies, collect relics, and strengthen your hub between runs.

The project combines turn-based card combat with branching dungeon routes and persistent meta-progression.

## Features

### Turn-based Combat
- Play cards using action points and respond to enemy intentions.
- Build defensive setups with Block and manage incoming damage.
- Apply status effects such as **Burn** and **Weak**.
- Use card effects including damage, piercing damage, healing, drawing cards, gaining actions, and weakening enemies.
- Manage card cooldowns, discard piles, and exiled cards.
- Face enemies with different behavior patterns and multi-phase boss encounters.

### Dungeon Runs
- Explore maps containing battles, elite encounters, events, shops, rest sites, and boss fights.
- Choose between available paths and adapt your route to the current run.
- Earn gold and relic rewards as you progress.
- Explore different dungeon themes with individual progression and encounter configurations.

### Cards, Relics & Deck Building
- Collect cards with different rarities and effects.
- Build and save a deck between runs.
- Open card packs and expand your collection.
- Craft cards using collected dust.
- Collect relics that modify combat mechanics.
- Purchase cards, relics, healing, and deck removal services at shops.

### Hub & Meta-Progression
- Keep progression between runs.
- Earn hub gold and spend it on permanent upgrades.
- Unlock relics and additional dungeons as progression requirements are met.
- Track achievements, victories, defeats, and completed dungeons.

## Tech Stack

- **React 19** — UI and component-based game screens
- **TypeScript 6** — typed game state, mechanics, and data definitions
- **Vite 8** — development server and production bundling
- **Tailwind CSS 4** — styling
- **Vitest 5** — unit tests
- **ESLint 10** — code linting

## Getting Started

### Requirements

- Node.js (current LTS version recommended)
- npm

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/EjinD/hollow-crown-card-roguelike.git
cd hollow-crown-card-roguelike
npm install
```

### Run Locally

```bash
npm run dev
```

Open the local URL printed in your terminal (Vite usually uses `http://localhost:5173`).

### Production Build

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

### Run Tests

```bash
npm test
```

### Lint

```bash
npm run lint
```

## Project Structure

```text
src/
├── components/   # Game screens and reusable UI components
├── consts/       # Shared gameplay constants
├── data/         # Cards, enemies, relics, dungeons, events, and map generation
├── engine/       # Combat rules, card effects, relic modifiers, and rewards
├── state/        # Run flow and persistent meta-progression
├── types/        # TypeScript game and progression models
└── assets/       # Card artwork, characters, enemies, and backgrounds
```

## Game Data & Persistence

Cards, enemies, relics, events, and dungeon definitions are maintained as TypeScript data. Combat and run progression are handled separately from the React presentation layer.

Meta-progression is stored in the browser's `localStorage` under the key `the-hollow-crown-meta`. Progression is saved locally in the current browser and is not synchronized between devices.

## Project Status

THE HOLLOW CROWN is an actively developed personal game project. Gameplay systems and content may change as development continues.

---

Made by [EjinD](https://github.com/EjinD).