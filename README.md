# IUBPC — Our People · XP

The **XP (experience) lookbook** for IUB Programming Club — faculty advisors, executives, and sub-executives of the 2025–2026 tenure in an interactive ring/grid experience.

> Prototype/xp variant of the people lookbook: spin the ring, switch to grid, tap a member photo for details.

## Features

- Ring + grid member views
- Member photo cards with details
- Member search
- Lookbook data model (`lookbook.ts`) with tests
- PWA-ready Vite build

## Tech Stack

React 19, Vite 8, TypeScript, Tailwind CSS 4, Motion, Gemini (`@google/genai`)

## Getting Started

```bash
git clone https://github.com/SefatRafeen/iubpc-people-xp.git
cd iubpc-people-xp
npm install
npm run dev   # http://localhost:3000
```

## Build

```bash
npm run build
npm run preview
```

## Project Structure

```
iubpc-people-xp/
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── lookbook.ts
│   ├── lookbook.test.ts
│   └── index.css
├── index.html
├── package.json
└── vite.config.ts
```

## License

IUB Programming Club project. For club/educational use.
