<p align="center">
  <img src="https://sealstudio.app/logo.png" alt="Seal Studio" width="96" height="96" />
</p>

<h1 align="center">Seal Studio</h1>

<p align="center"><strong>The SQL client with an AI agent built in.</strong></p>

<p align="center">
  One fast desktop app for 25 databases. Write SQL with a proper editor, browse and
  edit data, draw ERDs — or just ask the AI agent, which never touches your data
  without your approval. Free to use locally, forever.
</p>

<p align="center">
  <a href="https://sealstudio.app">Website</a> ·
  <a href="https://sealstudio.app/download">Download</a> ·
  <a href="https://github.com/Seal-Push/seal-studio-releases/releases/latest">Latest release</a> ·
  <a href="https://sealstudio.app/#pricing">Pricing</a>
</p>

---

## Download

Grab the installer for your platform from the
[**latest release**](https://github.com/Seal-Push/seal-studio-releases/releases/latest)
(or from [sealstudio.app/download](https://sealstudio.app/download)):

| Platform | File |
| --- | --- |
| macOS — Apple Silicon (M1+) | `…_aarch64.dmg` |
| macOS — Intel | `…_x64.dmg` |
| Windows 10+ (64-bit) | `…_x64-setup.exe` |
| Linux — any distro | `…_amd64.AppImage` |
| Linux — Debian / Ubuntu | `…_amd64.deb` |

No account needed. The app auto-updates from this repository.

> Not sure which Mac you have? Apple menu → About This Mac — "Apple M…" means
> Apple Silicon, anything with "Intel" means Intel.

---

## Ask your database, in English

A built-in AI agent that can read your schema, explore tables and write SQL
for you — and it **never runs a query without your explicit approval**. Your
data never trains anyone's model; raw rows never leave your machine.

**Bring your own AI** — the agent runs with whichever model you already pay for:

| Provider | How |
| --- | --- |
| Claude | Anthropic API key |
| OpenAI | GPT models, API key |
| Gemini | Google AI API key |
| ChatGPT | Sign in with your subscription — no API key |

## One app for every database

25 dialects behind one editor, one grid, one set of shortcuts:

PostgreSQL · MySQL · MariaDB · SQLite · libSQL / Turso · SQL Server · Oracle ·
MongoDB · Redis · ClickHouse · Cassandra · ScyllaDB · DuckDB · Snowflake ·
BigQuery · Trino · CockroachDB · Amazon Redshift · Greenplum · GreengageDB ·
YugabyteDB · TiDB · Firebird · SurrealDB · DynamoDB

## Everything included — free

- **AI agent with approval** — it writes and explains SQL, but never runs a
  query without your OK.
- **ERD diagrams** — live schema diagrams with draggable tables and
  foreign-key edges.
- **Query insights** — EXPLAIN-backed hints that catch sequential scans
  before production does.
- **Staged data editing** — a data grid built for editing, not just reading;
  review every change as SQL before it's applied.
- **Import & export** — CSV, JSON, XLSX and SQL, in and out.
- **SSH tunnels & SSL** — plus a SQL formatter and Vim mode.
- **Keychain secrets** — passwords live in your OS keychain. Never uploaded,
  never synced, by design.
- **Native performance** — no JVM, no Electron.

## Seal Cloud — the safety net (optional)

The desktop app is free forever. A cloud plan adds: every query versioned,
every AI conversation resumable, every teammate in the same editor — while
your passwords and your data stay on your machine.

- **Sync across machines** — connections (metadata only), queries and folders.
- **Automatic query history** — the last 20 versions of every saved query,
  snapshotted on overwrite; diff and restore from the web dashboard.
- **AI conversations that follow you** — start on your desk machine, resume
  on your laptop with full context. Raw query results are stripped before
  anything syncs.
- **Scheduled queries** — run saved queries on a schedule and keep the
  results history.
- **Ephemeral databases** — one-click throwaway Postgres, MySQL, MariaDB,
  MongoDB or Redis; auto-destroyed after 24 h. 2 at a time on Solo, 3 on Team.
- **Agent files** — named markdown docs (schema notes, house rules) appended
  to every AI request automatically.
- **Live team scratchpad** *(Team)* — a Google Doc for SQL: shared editor,
  named live cursors, run from your own connection.
- **Shared AI conversations, team folders, seat management** *(Team)*.

### Pricing

| Plan | Price | For |
| --- | --- | --- |
| **Free** | £0 forever | The full desktop app, local-only |
| **Solo** | £5.99/mo · £59.99/yr | Your personal cloud, on every machine |
| **Team** | £9.99/seat/mo · £99.99/seat/yr | Everything shared with your team |

Every paid plan starts with a **1-week free trial**. Pay in GBP, EUR or USD at
checkout. Cancel anytime. Full feature matrix at
[sealstudio.app/#pricing](https://sealstudio.app/#pricing).

---

## About this repository

This repo hosts the release binaries and auto-update manifests for Seal
Studio. The application source is developed in a private repository.

- Issues & feedback: via [sealstudio.app](https://sealstudio.app)
- © Seal Push

<p align="center">
  <a href="https://sealstudio.app/download"><strong>Download Seal Studio →</strong></a>
</p>
