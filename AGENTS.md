# AGENTS.md

## Project Overview

This is a Tauri v2 + Vue 3 + TypeScript desktop application with a Rust backend.

## Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend | Vue 3, TypeScript, Vite |
| UI Library | Arco Design Vue |
| Backend | Rust, Tauri 2 |
| Build Tool | Bun |

## Architecture

```
startup/
├── src/                    # Vue 3 frontend
│   ├── App.vue            # Main application component
│   ├── main.ts          # Entry point
│   └── assets/          # Static assets
├── src-tauri/            # Rust backend
│   ├── src/
│   │   ├── lib.rs       # Tauri application logic
│   │   └── main.rs      # Binary entry point
│   ├── Cargo.toml      # Rust dependencies
│   └── build.rs        # Tauri build script
├── index.html          # HTML entry
└── package.json       # Node dependencies
```

## Commands

```bash
# Development
npm run dev              # Start Vite dev server

# Build
npm run build           # Build frontend
npm run tauri build    # Build Tauri desktop app

# Tauri CLI
npm run tauri dev      # Run Tauri in dev mode
```

## Rust Commands Available

- `greet(name: &str)` - Returns a greeting message from Rust backend

Example:
```typescript
import { invoke } from "@tauri-apps/api/core";

const greeting = await invoke("greet", { name: "World" });
```

## Development Recommendations

- VS Code + Vue - Official extension
- VS Code + Tauri extension
- VS Code + rust-analyzer