# ChipTalk: Web-based Poker Game

ChipTalk is a single-player Texas Hold'em poker game developed by Team ZEROX for COMP 3583 (Human–Computer Interaction) at Acadia University. Players can practice poker against computer-controlled opponents using virtual chips, without real-money betting.

**Live demo:** https://jayjpatel223.github.io/ChipTalk/

## Features

- Play against one to four bots.
- Fold, check, call, raise and go all-in when permitted by the game rules.
- View hand rankings, betting information and hand history.
- Responsive interface for desktop, tablet and mobile devices.
- Animated cards and chips, with sound effects.

## Run locally

### Requirements

- Node.js 22.12 or later in the 22.x LTS series (or a newer supported LTS release).
- npm and internet access for the initial dependency installation.
- A modern web browser.

### Installation

1. Download the repository ZIP from GitHub and extract it, or clone the repository:

   ```bash
   git clone https://github.com/JayJPatel223/ChipTalk.git
   cd ChipTalk
   ```

2. Open a terminal in the extracted project directory containing `package.json`.
3. Install dependencies and start the development server:

   ```bash
   npm ci
   npm run dev
   ```

4. Open the URL printed in the terminal (normally http://localhost:5173).
5. Choose the number of opponents and start playing.

No separate backend server, database, API key or account is required. Keep the terminal open while playing; press Ctrl+C to stop the server.

## Testing and production build

Run the automated tests:

```bash
npm test
```

Check code quality:

```bash
npm run lint
```

Create and preview a production build:

```bash
npm run build
npm run preview
```

Open the preview URL printed in the terminal. The production output is stored in `dist/`.

## Implementation

The frontend uses React, Vite, Tailwind CSS, Framer Motion and Howler.js. The poker engine and bot logic run locally in the browser using JavaScript.

| Directory | Purpose |
| --- | --- |
| `src/engine/` | Poker rules, betting and game logic |
| `src/bots/` | Computer-controlled opponents |
| `src/game/` | Game state, presentation and gameplay utilities |
| `src/sounds/` | Audio cues |
| `src/chips/` | Chip representation utilities |

## Troubleshooting

- If Vite is not found, run `npm ci` before starting the application.
- If dependency installation fails, check your internet connection and Node.js version.
- If port 5173 is occupied, use the alternative URL shown by Vite.
- Do not open the source `index.html` directly from the file system; use the development or preview server.

## Project team

Team ZEROX — Jay Patel and Deep Patel.
