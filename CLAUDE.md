# Breakpoint by ARC

A free, browser-only system design simulator. Users build an architecture on a canvas, push traffic at it, and watch where it breaks.

## Product

- Canvas: drag in Client, CDN, Load Balancer, App Server, Cache, Database (primary + read replica), Queue; connect them with edges.
- Live traffic: RPS slider. Requests render as moving particles. Every node shows CPU, latency, error rate and shifts green → yellow → red as it saturates.
- Chaos: kill any node and see whether the system survives.
- Scale It mode: 5 levels (100 → 1K → 10K → 100K → 1M users), each with a monthly budget. Score on p99 latency, uptime and cost.
- Share: the whole design is compressed into the URL. No accounts, no database.

Out of v1: accounts, leaderboard, outage replays, sharding.

## Hard constraints

- Must cost ₹0 to run. Everything runs in the browser. No backend in v1.
- Hosting: Vercel Hobby (non-commercial only — no ads, payments or sponsors).
- Persistence: localStorage for local saves, URL for sharing.

## Stack

- Angular 22, standalone components, signals, strict TypeScript, SCSS.
- Simulation engine: pure TypeScript in `src/app/engine/`, no Angular imports, runs in a Web Worker.
- Rendering: HTML canvas for particles; Angular for panels and controls.

## Engine design

- Fixed-step tick loop (e.g. 50 ms) inside the worker; posts snapshots to the UI thread.
- Each node is a queueing station: capacity (req/s), concurrency, base latency, cost/month, failure state.
- Latency grows with utilisation (M/M/1-style curve); queue overflow → dropped requests → errors.
- Cache: hit ratio reduces downstream load. Replica: absorbs reads. Queue: buffers writes, adds delay.
- Deterministic given a seed so levels are fair and testable.

## Build order

1. Engine core + unit tests (no UI).
2. Worker bridge + minimal canvas rendering nodes/edges.
3. Drag/drop editor and connections.
4. Traffic particles + live node metrics.
5. Chaos button.
6. Scale It levels + scoring.
7. URL share + localStorage.
8. Landing page, ARC branding (red on black), Vercel deploy.

## Code style

- No comments unless functionally required.
- Minimal changes scoped to the task.
- Small, focused files. Engine stays framework-free.

## Commands

- `npm start` — dev server
- `npm run build` — production build to `dist/rc-breakpoint/browser`
