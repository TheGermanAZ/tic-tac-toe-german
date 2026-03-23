# Tic-Tac-Toe

A real-time multiplayer Tic-Tac-Toe game with AI opponents, ELO ratings, and full observability.

## Features

- **Real-time multiplayer** via WebSockets — create games, join games, watch the lobby update live
- **AI opponents** with 5 difficulty levels (easy → impossible), powered by minimax with tunable mistake rates
- **ELO rating system** (K=32, FIDE-standard) that tracks wins, losses, and draws per player
- **Live leaderboard** broadcast to all connected lobby clients
- **Confetti on wins** because why not
- **OpenTelemetry instrumentation** with Grafana LGTM stack for traces and metrics
- **CI/CD pipeline** with GitHub Actions (lint → test → build → Docker verify)
- **Multi-cloud deployment** with Terraform configs for both AWS and GCP

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Backend | Express 5, express-ws, vite-express |
| Runtime | Bun |
| AI | Minimax algorithm with configurable error rates |
| Ratings | ELO system (K=32, default 1000) |
| Observability | OpenTelemetry SDK, OTLP exporter, Grafana LGTM |
| Testing | Vitest, Supertest, React Testing Library |
| Infrastructure | Docker (multi-stage), Terraform (AWS + GCP), GitHub Actions |

## Getting Started

```bash
bun install
bun run dev
```

The app runs at `http://localhost:3000`.

### With Observability Stack

```bash
docker compose up
```

This starts the app alongside Grafana (port 3001) and the OTLP collector (ports 4317/4318).

## Scripts

| Command | Description |
|---------|-------------|
| `bun run dev` | Start dev server |
| `bun run dev:client` | Vite dev server only |
| `bun run build` | TypeScript compile + Vite build |
| `bun start` | Production server |
| `bun run test` | Run tests |
| `bun run test:watch` | Watch mode tests |
| `bun run lint` | ESLint |

## Architecture

```
src/
├── main.tsx              # React entry point
├── App.tsx               # Lobby + game UI
├── GameBoard.tsx         # Board component
└── server/
    ├── index.ts          # Express/WebSocket server
    ├── tic-tac-toe.ts    # Core game logic
    ├── ai.ts             # Minimax with difficulty levels
    ├── elo.ts            # ELO rating calculations
    └── tracing.ts        # OpenTelemetry setup
infra/                    # Terraform for AWS + GCP
```

## How It Works

**Multiplayer:** Players connect via WebSocket to a lobby, create or join games, and make moves in real time. The server broadcasts state changes to all connected clients.

**AI:** The minimax algorithm computes optimal moves, then introduces random "mistakes" based on difficulty — easy makes mistakes 50% of the time, impossible never does.

**Ratings:** After each game between two identified players, ELO ratings update based on outcome. The expected score formula and K-factor follow FIDE standards.
