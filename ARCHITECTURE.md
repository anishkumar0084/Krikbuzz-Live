# Architecture — Krikbuzz Live

Krikbuzz Live is a real-time, mobile-first cricket match centre with AI commentary, grounded Q&A ("Ask the match"), over-by-over predictions, moderated fan chat, offline PWA scorecard support, voice questions, and wicket push notifications.

For the concise design notes and decision table, see also [docs/DESIGN.md](docs/DESIGN.md).

## 1. High-Level System Topology

```mermaid
flowchart LR
  Fan["Fan's Phone / Browser (PWA)"] -- "HTTPS & WSS" --> Caddy["Caddy 2 (TLS + Reverse Proxy)"]
  Caddy --> API1["api1 (Node / NestJS + Static Web)"]
  Caddy --> API2["api2 (Node / NestJS + Static Web)"]
  API1 & API2 --> PG[("Postgres 16 (Source of Truth)")]
  API1 & API2 <--> Redis[("Redis 7 (Pub/Sub, Cache, Rate Limits)")]
  API1 -. "async LLM calls" .-> LLM["Nemotron (primary) / Gemini (fallback)"]
  Backup["backup (pg_dump every 6h)"] --> PG
```

Every `api` container is a single Node.js (NestJS) process serving:
- The statically exported Next.js frontend (`apps/web/out`)
- The REST API (`/api/*`)
- The WebSocket hub (`/ws`)
- (Leader only) the ball simulator driving the always-live `demo` match

Production runs **two identical instances** (`api1`, `api2`) behind **Caddy**, which handles automatic HTTPS certificates, compression (`zstd`, `gzip`), load balancing, and health checks (`/api/health`).

## 2. Core Components

| Package / Path | Responsibility |
|---|---|
| `packages/cricket` | Deterministic cricket scoring engine, replay logic, Hindi-to-Hinglish normalizer, Ask intent router & typed stat tools. Shared by server, browser (offline mode), and tests. |
| `apps/api` | NestJS backend: auth (`argon2` + JWT + token revocation), match APIs, WS hub, leader-elected ball simulator, predictions, chat + moderation, AI service, voice transcription, push notifications, Prometheus metrics. |
| `apps/web` | Next.js mobile-first PWA (`output: 'export'`), live scoreboard, worm chart, ball-by-ball feed, prediction cards, leaderboard, fan chat, Ask (text + voice), admin Umpire's desk, service worker precache & local ball cache. |
| `apps/api/migrations` | Versioned SQL schema applied on startup (`001_init.sql`, `002_accounts_chat.sql`). |
| `scripts/` | `contract.mjs` (public contract tests), `load.mjs` (WebSocket fan-out load test), `site.mjs` (real-browser responsive & accessibility checks). |

## 3. Lifecycle of One Ball (and Zero-Miss Guarantees)

```mermaid
sequenceDiagram
  participant Sim as Simulator (Leader)
  participant PG as Postgres
  participant Bus as Redis Pub/Sub
  participant Hub as API Instances (api1, api2)
  participant Fan as Connected Fans
  participant AI as AI Commentary (Async)

  Sim->>PG: TX: insert ball (monotonic seq), update score, lock/score predictions, insert outbox_event
  PG-->>Sim: COMMIT
  Sim->>Hub: Deliver to local fans
  Sim->>Bus: Publish event to Redis channel
  Bus-->>Hub: Deliver to other API instance
  Hub-->>Fan: Push WS {"type":"ball","seq":N,...} (< 1s)
  Note over Hub,AI: Strictly after broadcast (never blocks live feed)
  Hub->>AI: Request 1-line commentary (slot template)
  AI-->>PG: Update commentary row
  AI-->>Fan: Push WS {"type":"commentary",...}
```

- **Single leader election:** Both instances compete for a **Postgres advisory lock**. Only the holder bowls balls for `demo`. If the leader crashes, the standby acquires the lock and continues without gaps or duplicate sequence numbers.
- **Transactional consistency:** Saving the ball, updating the match score, locking/scoring predictions, and writing the outbox event happen inside **one Postgres transaction**.
- **At-least-once delivery + idempotent fan-out:** Each `ball` has a strictly increasing integer `seq` that never resets (even across match editions). Each instance tracks sequence numbers: the next expected `seq` is broadcast immediately, duplicates are dropped, and any gap triggers a Postgres backfill before forwarding.
- **Non-blocking AI:** Commentary is generated strictly **after** the ball is committed and broadcast. A slow or unavailable LLM never delays live delivery; a template fallback is saved first and upgraded when AI succeeds.

## 4. Reconnect & Gap Recovery (How No Ball Is Ever Missed)

When a client reconnects with `WS /ws?matchId=demo&since=<lastSeq>`:
1. The server **registers the socket for live events first** (buffering anything that arrives during catch-up).
2. It queries Postgres for every ball with `seq > since`, ordered by `seq ASC`, and sends them to the socket.
3. It deduplicates and flushes buffered live balls with `seq > lastReplayedSeq`, then switches the socket directly to live streaming.
4. No ball can fall between the database read and live subscription, and no ball is sent twice.
5. On the client, received balls are cached locally so the PWA scorecard keeps working offline using the same `packages/cricket` replay engine.

## 5. Predictions & Anti-Cheat Locking

- Fans predict runs (`0-5`, `6-10`, `11+`) for the **next** over (`open_over_key`).
- `POST /api/matches/:id/predictions` runs `INSERT ... SELECT ... FROM matches WHERE open_over_key = $key AND status = 'live' FOR SHARE OF m`.
- `FOR SHARE` serializes against the ball-commit transaction that locks the over on its first delivery, so a late prediction can never slip in after the over begins.
- A database unique constraint prevents double predictions per `(match_id, edition, user_id, innings, over)`, returning `409 Conflict`.
- Scoring runs once per over via `over_results`: **10 points** for exact bucket, **3 points** for adjacent bucket, **0** otherwise. Live leaderboard updates broadcast over WebSocket.

## 6. Auth, Roles & Security

- **Passwords:** Hashed with `argon2` (`@node-rs/argon2`), common/weak passwords rejected.
- **Sessions:** Bearer JWTs with `token_version` and `revoked_tokens` for single-device and logout-all invalidation; recovery codes support password resets without SMTP.
- **Server-enforced roles:** `SignupDto` has no `role` field (extra properties stripped); every signup is always `fan`. Admin-only routes (`POST /api/matches/:id/simulate`, `POST .../chat/:message/remove`) enforce `AdminGuard` (`401` guest, `403` fan).
- **HTTP hardening:** `helmet`, `compression`, payload limits, explicit push host allowlist (SSRF protection), optional Basic-Auth-protected `/metrics` (Prometheus format).

## 7. Fan Chat & Moderation Pipeline

Execution order on `POST /api/matches/:id/chat`:
1. Auth check (`AuthGuard`) & mute check (`403`).
2. DTO validation & control-character stripping (`400`, 1–280 chars).
3. Redis sliding/window rate limit: **5 messages / 10 seconds** per user (`429` with `Retry-After`) + repeat-spam guard.
4. **Local phonetic filter** (fast, catches obfuscated English/Hindi/Hinglish/regional slurs while preserving benign cricket phrases like *"catch chod diya"*).
5. **LLM moderation** (if enabled, cached in Redis by rule hash + normalized text; falls back to stricter local rules if LLM is down, and re-checks later via `secondLook()`).
6. Persist message (both visible and blocked for audit); blocked messages return **HTTP `422 MODERATION_BLOCKED`**.
7. Visible messages broadcast over Redis pub/sub to all subscribers in that chat room (`all`, `a`, `b`).

## 8. AI Grounding Guardrails (Zero Hallucinated Numbers)

**Ask the match** (`POST /api/matches/:id/ask`):
1. Optional Hindi script is transliterated to Hinglish.
2. A deterministic intent router (`packages/cricket`) maps known questions to **typed stat tools** computed directly from stored balls.
3. Unknown/off-match questions (e.g., career stats, weather, outside trivia) receive a **fixed refusal**.
4. The LLM receives verified facts as **named slots** (e.g., `{top.name}`, `{top.runs}`) and may only phrase sentences using those slots.
5. **Strict post-check validator** rejects raw digits, number words, unknown player names, unit words, unsupported comparisons/negations, or stats attached to the wrong player.
6. Any rejected LLM sentence is transparently replaced with a deterministic template built from the exact same facts.

**AI commentary** applies the same slot validator plus event-word checks (e.g., cannot mention *"six"* or *"caught"* unless the ball data confirms it). **Innings summaries** persist a summary and 3 highlights on innings end. **Voice Ask** uses browser speech recognition where available and falls back to server-side WAV transcription (`POST /api/matches/:id/ask/voice`, max 500 KB, audio never stored).

## 9. Database Schema Overview

Migrations live in `apps/api/migrations/`:
- `users`, `revoked_tokens` — accounts, roles, mute expiry, token revocation
- `matches`, `players` — current score, edition, `last_seq`, open/locked over keys, fictional squads
- `balls` — immutable delivery log keyed by `(match_id, seq)`
- `outbox_events` — durable event queue for reliable publish recovery
- `commentary` — one row per ball (fallback replaced in-place by AI line)
- `predictions`, `over_results` — unique fan picks and exactly-once over scoring
- `chat_messages`, `chat_reactions`, `chat_reports` — rooms, moderation status/reason, reactions, reports
- `innings_summaries`, `push_subscriptions` — end-of-innings summaries & Web Push endpoints

## 10. Failure Modes & Graceful Degradation

| Failure | Behavior |
|---|---|
| Leader `api` instance dies | Standby acquires Postgres advisory lock and resumes bowling without missing/repeating a ball |
| Postgres temporarily down | Cached pages/scores keep serving from memory (`LastGood`); simulator pauses cleanly and resumes when Postgres returns |
| Redis temporarily down | Rate limits fall back to in-memory; second instance recovers missed balls from Postgres |
| LLM unavailable / quota hit | Rule-based commentary, template-grounded Ask answers, and stricter local chat moderation take over automatically |
| Disk / backup safety | `backup` service runs `pg_dump -Fc` every 6 hours into 28 rotating slots (7 days) |

## 11. What Breaks First at 100,000 Concurrent Fans

1. **Reconnect storms:** Simultaneous drops trigger replay spikes. Mitigated with in-memory recent ball replay and jittered client backoff; next step is horizontal scaling behind a load balancer.
2. **Hot chat room fan-out:** Chat is already split into 3 rooms (`all`, `a`, `b`); at 100k fans, shard busy rooms into ~1,000-fan channels.
3. **Single Node event loop / WS sockets:** Keep ~10k–20k WS connections per process and scale out to 5–10+ `api` containers.
4. **Single Postgres & single Redis:** Currently one primary of each with 6h backups. Next step: managed Postgres with read replicas (or PgBouncer) and Redis Cluster / Sentinel.
5. **Prediction burst at end of over:** Buffer incoming picks in Redis and batch-flush to Postgres before the lock deadline.

## 12. Deployment (DigitalOcean Droplet + Docker Compose)

- Single always-on Linux Droplet running `docker compose --profile app up -d --build`.
- Services: `caddy` (ports `80`/`443`, automatic Let's Encrypt TLS), `api1`, `api2`, `postgres`, `redis`, and `backup`.
- Rolling zero-downtime updates via `npm run deploy` (rebuilds and restarts `api2`, waits for `/api/ready`, then updates `api1`).
- Verification commands: `npm test`, `npm run evals`, `BASE_URL=https://<domain> npm run test:contract`, `BASE_URL=https://<domain> npm run test:load`, and `BASE_URL=https://<domain> npm run test:site`.
