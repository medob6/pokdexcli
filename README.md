# Pokedex (Go + React)

This project contains a Pokedex CLI (Go) with optional TUI and a small React frontend showing Pokemon cards.

## Quick Start (Recommended)

From the project root:

```bash
make dev
```

This starts the Go proxy and the React frontend together. When you are done:

```bash
make stop
```

Open the Vite URL printed in the terminal. The dev server proxies `/api` to the Go server.

## Features

- CLI REPL with commands: `map`, `mapb`, `explore`, `catch`, `inspect`, `pokedex`, `help`, `exit`
- Disk cache for API responses
- Persistent store saved to `.pokedex/store.json`
- Optional Bubble Tea TUI for visual terminal interface
