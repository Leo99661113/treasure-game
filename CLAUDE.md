# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install      # install dependencies
npm run dev      # start dev server at http://localhost:3000 (opens browser automatically)
npm run build    # production build → ./build/
```

No test runner is configured.

## Architecture

This is a single-page React + Vite + TypeScript app. All game logic lives in **`src/App.tsx`** — there are no separate pages or routing.

### Game Logic (`src/App.tsx`)

Three treasure boxes are rendered from a `Box[]` state array. Each box has `{ id, isOpen, hasTreasure }`. On mount, `initializeGame()` randomly assigns treasure to one of the three boxes. Clicking a closed box calls `openBox()`, which updates score (+100 for treasure, -50 for skeleton) and sets `gameEnded` when the treasure is found or all boxes are opened.

### Assets

| Path | Purpose |
|------|---------|
| `src/assets/treasure_closed.png` | Closed chest image |
| `src/assets/treasure_opened.png` | Opened chest with treasure |
| `src/assets/treasure_opened_skeleton.png` | Opened chest with skeleton |
| `src/assets/key.png` | Key icon (for hover cursor) |
| `src/audios/chest_open.mp3` | Sound for treasure chest open |
| `src/audios/chest_open_with_evil_laugh.mp3` | Sound for skeleton chest open |

### UI Components (`src/components/ui/`)

Pre-built shadcn/ui components (Radix UI primitives + Tailwind). Use these for any new UI — do not create from scratch. Path alias `@` maps to `src/`.

### Animations

Uses `motion` from `motion/react` (Motion library). Boxes have `whileHover`, `whileTap`, and open/close animations via `animate` props.

### Styling

Tailwind CSS only. Global CSS in `src/index.css` and `src/styles/globals.css`. The amber color palette is used throughout for the pirate/treasure theme.

### `src/components/figma/ImageWithFallback.tsx`

Utility image component that shows a placeholder SVG if the image fails to load. Use this instead of bare `<img>` when the image source may be unreliable.
