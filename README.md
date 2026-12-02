<!-- Generated from miti99.yml by `npm run build`. Edit miti99.yml, not this file. -->

# Tien Nguyen Minh

[Website](https://tiennm99.github.io/cv/) · [Show-off version](https://tiennm99.github.io/cv/show-off/) · [PDF](https://tiennm99.github.io/cv/miti99.pdf) · [llms.txt](https://tiennm99.github.io/cv/llms.txt)

**Senior Java Backend Engineer | Real-Time Multiplayer Game Servers**

Ho Chi Minh City, Vietnam · [tiennm99@outlook.com](mailto:tiennm99@outlook.com) · [miti99.com](https://miti99.com/) · [LinkedIn](https://linkedin.com/in/miti99) · [GitHub](https://github.com/tiennm99)

## Experience

### Senior Software Engineer (joined as a university intern) — ZingPlay Game Studios, VNG Corp.

*Jul 2020 – present · HCMC, Vietnam*

Main server engineer for two live multiplayer games. Write proposals and incident post-mortems for leadership, interview backend candidates, and work with client, QA, and ops teams.

- Owned the [Chaos Age 2](https://play.google.com/store/apps/details?id=vn.zps.tl2) server as its only main server coder (strategy game, launched 2025): built clans, clan wars, matchmaking, quests, battle pass, and payments, plus server-side battle validation against cheating ported from the client's battle logic; shipped server builds 20 through 37. Proposed and carried out its Java 8 to 21 upgrade, and moved it to Netty for client sockets and Vert.x for HTTP after trialling Spring Boot and Micronaut, on Couchbase, Redis, and Kafka.
- Took over the [Sky Garden](https://play.google.com/store/apps/details?id=vn.kvtm.js) backend for VN, SEA, and US in 2025: built the Tet 2026 event server and a booster system, and maintained its Apple IAP, Google Play, and web-payment integrations. Fixed a deadlock and a reconnect bug in [Burkozel](https://play.google.com/store/apps/details?id=zps.games.burkozel), and supported [Show](https://play.google.com/store/apps/details?id=zps.games.show).
- Rebuilt Chaos Age 2 matchmaking around in-memory Elo buckets replacing 5–20 Couchbase N1QL queries per search. Investigated production memory and concurrency faults with jstack, heap dumps, Native Memory Tracking, and memory-capped Docker repros comparing G1 and ZGC; built load-test clients that script player sessions.
- Built GitLab CI pipelines for server and Android client builds, later a reusable CI template; moved builds to Gradle Kotlin DSL and to Amazon Corretto for JDK licensing compliance, enforced architecture rules with ArchUnit, and built dbt models on ClickHouse for retention and revenue analytics.
- Built an internal Claude Code plugin marketplace of server-development skills (scaffolding, handlers, module templates), recommended AI coding practices to the team, and used Claude Code with the Serena MCP to remove Guice from a production server.

## Projects

### [Nối từ](https://github.com/tiennm99/noitu)

*Sep 2026 – present*

Real-time Vietnamese word-chain game (bot or 2–4 players): Go WebSocket server, SvelteKit client.

- Built an authoritative Go server with one rule engine for bot and online play, Protocol Buffers checked by shared Go/JS fixtures, and reconnect grace; CI runs go test -race, govulncheck, Vitest, and Playwright.

### [tiennm99bot](https://github.com/tiennm99/tiennm99bot)

*Apr 2026 – present*

Modular Go Telegram bot (games, schedules, paper trading) on Coolify and MongoDB Atlas.

- Migrated it from AWS Lambda to a self-hosted container, with a DynamoDB-to-MongoDB migrator and per-key locks against cron races; CI runs 132 Go test files with -race and Testcontainers.

### [Store Scraper Bot](https://github.com/tiennm99/store-scraper-bot)

*Oct 2025 – present*

Telegram bot that tracks app updates on the Apple App Store and Google Play.

- Built the [original Java 21 implementation](https://github.com/tiennm99/store-scraper-bot/tree/e794000df38c35d3e1a9aa0545d4573a2298a8a9) with MongoDB, Gradle, Docker Compose, and JUnit scraper tests, then ported it to Node.js on Vercel with Upstash Redis and Vercel Cron.

## Skills

- **Languages:** Java, Go, Kotlin, JavaScript, SQL, Shell
- **Frameworks & Libraries:** Netty, Vert.x, Spring Boot, WebSocket, Protocol Buffers, FlatBuffers, SvelteKit
- **Data & Messaging:** Couchbase, Redis, MongoDB, MySQL, Kafka, ClickHouse, dbt
- **Infrastructure & DevOps:** Docker, Linux, Gradle, GitLab CI, GitHub Actions, Grafana, Cloudflare Workers, Vercel
- **Testing & Engineering:** JUnit 5, Mockito, ArchUnit, GC tuning, concurrency debugging, AI-assisted development

## Education

### Ho Chi Minh City University of Technology

*B.E. in Computer Science and Engineering · Sep 2017 – Jun 2023 · HCMC, Vietnam*

- GPA: 8.14/10; Academic Excellence Scholarship; Five Good Student Award.
- Thesis: Survival2D, a multiplayer battle royale server built with Java, Netty/WebSocket, FlatBuffers, behavior-tree AI, and server-side anti-cheat.

---

## About this repo

One data file, [`miti99.yml`](https://github.com/tiennm99/cv/blob/main/miti99.yml), builds the simple web CV, the
animated show-off site, the one-page PDF (Typst), this README and the
`llms.txt` files for the site.

```sh
npm ci
npm run dev     # show-off site at http://127.0.0.1:5199/
npm run build   # dist/ plus the committed miti99.pdf and README.md
```

Needs Node.js 24+ and [uv](https://docs.astral.sh/uv/). Checks, layout and
deployment: [docs/development.md](https://github.com/tiennm99/cv/blob/main/docs/development.md).
