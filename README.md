# Calculator

A clean, responsive calculator web app built with **SvelteKit**, **TypeScript** and **Tailwind CSS**. The interface title is in Arabic (آلة حاسبة).

<p align="center">
  <img src="docs/screenshot.png" alt="Calculator screenshot" width="320">
</p>

## Features

- Basic operations: addition, subtraction, multiplication, division and percentage
- Decimal numbers, clear (`C`) and delete (`Del`) buttons
- Full keyboard support: press the key that matches a button
- Click sound on every button press
- The display flashes red when an expression is invalid

## Tech stack

SvelteKit 2, Svelte 4, TypeScript, Tailwind CSS, Vite.

## Getting started

Requirements: Node.js 18 or newer.

```bash
git clone https://github.com/IMawaddah/calculator.git
cd calculator
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### Other scripts

| Command | Description |
|---|---|
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run check` | Type-check the project with `svelte-check` |

GitHub Actions runs `npm run check` and `npm run build` on every push.

## Project structure

```
src/
├── lib/Icons/       # SVG icon components for the operator buttons (PascalCase names)
└── routes/          # +layout.svelte and +page.svelte (the calculator)
docs/                # README screenshot
static/              # Sound effect, favicon and images
```
