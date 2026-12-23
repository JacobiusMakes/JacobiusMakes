# Jacob Galperin — Node.js / Open Source

> Building open-source tooling for [Linagora](https://linagora.com)'s collaboration stack (Matrix · JMAP · Cozy · LinShare) while contributing upstream to the libraries I use.

---

<a id="parlayapi-real-time-sports-odds-for-developers-and-ai-agents"></a>

## ParlayAPI sports odds for developers

Sports odds and player props API. Free 1,000 credits a month, no card. Starter is $5 a month for 20,000 credits ([all plans](https://parlay-api.com/pricing)).

I built [ParlayAPI](https://parlay-api.com) for developers working with sportsbook odds, player props and prediction markets. [Open the NBA odds preview](https://parlay-api.com/try?utm_source=github&utm_medium=profile&utm_campaign=sports_data_preview&utm_content=founder_profile) to see which games came back and inspect a bookmaker, team and price when available. You can switch sports or build a request for the one you selected. The preview works without a key.

[See the NBA JSON response](https://parlay-api.com/v1/try/basketball_nba/odds), [make a first API request](https://parlay-api.com/docs) or [connect an MCP client](https://parlay-api.com/mcp). When you need a key, check the [plan limits](https://parlay-api.com/pricing) and [create an account](https://parlay-api.com/signup?utm_source=github&utm_medium=profile&utm_campaign=sports_data_preview&utm_content=founder_profile_signup).

If you're choosing a data provider, [compare two feeds on one fixture](https://github.com/JacobiusMakes/awesome-sports-betting-data/blob/main/compare-odds-feeds.md). The example shows how two prices of 1.91 can refer to different markets. For a Python migration, [watch two saved NBA moneylines compared locally](https://www.youtube.com/watch?v=INrAItf3wjE) or [run the example](https://github.com/JacobiusMakes/parlay-api-python/tree/main/examples/odds-migration). If you already have a sample, use the [evaluation lab](https://parlay-api.com/tools/evaluation-lab) to check a record against your required fields and plan a polling window. The lab works without an account or API key.

**For agent builders**

| Repo | What it gives you |
|------|-------------------|
| [parlayapi-betting-agent-starter](https://github.com/JacobiusMakes/parlayapi-betting-agent-starter) | Compare four fictional soccer books in Python. See how omitting the draw changes which prices qualify. |
| [parlay-api-mcp](https://github.com/JacobiusMakes/parlay-api-mcp) | [Connect a hosted or local MCP client](https://parlay-api.com/mcp#first-call) and run the public board check. Account tools use your own key. |
| [parlayapi-agent-tools](https://github.com/JacobiusMakes/parlayapi-agent-tools) | Replay a priced board, an empty board and a malformed reply before connecting a model. Includes LangChain, LlamaIndex, OpenAI and Anthropic examples. |

**For data people**

| Repo | What it gives you |
|------|-------------------|
| [Historical match odds notebook](https://github.com/JacobiusMakes/parlayapi-notebooks/tree/main/labs/historical-match) | Match a Premier League fixture to its closing prices in a Football-Data.co.uk season CSV. Includes an offline exercise and answer key. |
| [parlayapi-notebooks](https://github.com/JacobiusMakes/parlayapi-notebooks) | Read NBA odds with pandas. Open the [English walkthrough](https://jacobiusmakes.github.io/parlayapi-notebooks/first-request/) or [cuaderno en español](https://jacobiusmakes.github.io/parlayapi-notebooks/es/cuotas-nba-python/). Both start with fictional data and offer a public sample. |
| [betting-model-starter](https://github.com/JacobiusMakes/betting-model-starter) | Compare prices for the same NBA team across books, then compare an earlier +120 quote with a +105 close. |
| [parlayapiR](https://github.com/JacobiusMakes/parlayapiR) | [Install the R package](https://jacobiusmakes.github.io/parlayapiR/) and use its sample prices to calculate a [two-way market overround](https://jacobiusmakes.github.io/parlayapiR/reference/pa_hold.html). |
| [awesome-sports-betting-data](https://github.com/JacobiusMakes/awesome-sports-betting-data) | Curated map of the whole space: odds APIs, historical datasets, tools, communities |

**For integrators**

| Repo | What it gives you |
|------|-------------------|
| [parlay-api-python](https://github.com/JacobiusMakes/parlay-api-python) | [Install the Python 0.3.6 wheel](https://github.com/JacobiusMakes/parlay-api-python/releases/tag/v0.3.6) and export one public NBA response to CSV with the available bookmaker and market timestamps. The [FastAPI example](https://github.com/JacobiusMakes/parlay-api-python/tree/main/examples/fastapi-coverage) serves a private coverage snapshot. |
| [parlay-api-js](https://github.com/JacobiusMakes/parlay-api-js) | [Run the 0.6.0 moneyline CLI](https://github.com/JacobiusMakes/parlay-api-js/releases/tag/v0.6.0) with Node.js 18 or later, or try the [Next.js scorecard](https://github.com/JacobiusMakes/parlay-api-js/tree/main/examples/next-scorecard) with a fictional result before configuring a server-side key. |
| [parlayapi-collections](https://github.com/JacobiusMakes/parlayapi-collections) | Import the [two-request OpenAPI example](https://github.com/JacobiusMakes/parlayapi-collections/tree/main/openapi) or open the [Postman guide](https://parlay-api.com/postman). |
| [parlayapi-odds-action](https://github.com/JacobiusMakes/parlayapi-odds-action) | Rehearse locally with a fictional NBA fixture. The Action writes JSON or CSV in a private GitHub repository using your own API key. |
| [parlayapi-sheets](https://github.com/JacobiusMakes/parlayapi-sheets) | Live odds and line shopping in Google Sheets. Try the [offline quote freshness workbook](https://github.com/JacobiusMakes/parlayapi-sheets/tree/main/workbooks/quote-freshness) with six practice quotes. |
| [parlayapi-discord-bot](https://github.com/JacobiusMakes/parlayapi-discord-bot) | Check lines, moves and parlay prices with a self-hosted bot. Commands and private replies are limited to the configured owner. |
| [Sports Odds for Raycast](https://github.com/JacobiusMakes/parlayapi-raycast/releases/tag/v0.2.0) | Run the extension from source on macOS. Search a team without a key and compare the available home and away quotes. |
| [parlayapi-obs-overlay](https://github.com/JacobiusMakes/parlayapi-obs-overlay) | Rehearse an OBS ticker offline with three fictional matchups. Check data-use permissions before broadcasting feed prices. |
| [parlayapi-line-shopper](https://github.com/JacobiusMakes/parlayapi-line-shopper) | [Compare prices from your terminal](https://github.com/JacobiusMakes/parlayapi-line-shopper/releases/tag/cli-pipeline-2026-12). The CLI can rank games with comparable quotes and export the selected rows as JSON. |
| [parlayapi-arb-scanner](https://github.com/JacobiusMakes/parlayapi-arb-scanner) | Inspect three fictional soccer boards offline and check whether each bookmaker supplied both teams and the draw. |
| [parlay-api-arb-starter](https://github.com/JacobiusMakes/parlay-api-arb-starter) | Run a fictional basketball example in Python, then use your own key for a private scan. |

For the API contract, open the [current OpenAPI schema](https://parlay-api.com/openapi.json). For a Python client bug, [open an SDK issue](https://github.com/JacobiusMakes/parlay-api-python/issues) with the package version, request parameters and a redacted example. Keep keys and private account data out of public issues.

Use the [provider comparison checklist](https://github.com/JacobiusMakes/odds-api-benchmarks) to evaluate coverage for your project. If you find a discrepancy, [report private request details to Support](https://parlay-api.com/support). The [public data-quality log](https://github.com/JacobiusMakes/parlayapi-data-bounty) explains the reporting process and the proposed credit program, which is awaiting launch.

---

## Twake Workplace Ecosystem

A full ecosystem of tools built around Linagora's open-source collaboration platform - each project filling a real gap, built from scratch.

| Project | What it does |
|---------|-------------|
| [twake-cli](https://github.com/JacobiusMakes/twake-cli) | Unified CLI for Twake — chat, mail, drive, share from your terminal. Matrix · JMAP · Cozy · LinShare |
| [twake-automate](https://github.com/JacobiusMakes/twake-automate) | Workflow automation engine — event triggers, scheduled jobs, LUCIE AI actions |
| [twake-search](https://github.com/JacobiusMakes/twake-search) | Server-side unified search across Chat + Mail + Drive — SQLite FTS5, REST API |
| [twake-rag](https://github.com/JacobiusMakes/twake-rag) | RAG service for Drive documents — LUCIE LLM · transformers.js · vector embeddings |
| [twake-tui](https://github.com/JacobiusMakes/twake-tui) | Terminal dashboard — real-time chat/mail/drive in one view, built with ink |
| [twake-mcp](https://github.com/JacobiusMakes/twake-mcp) | MCP server — exposes Twake to any AI assistant (Claude, Cursor, etc.) |
| [twake-notify](https://github.com/JacobiusMakes/twake-notify) | Email-to-chat bridge — JMAP inbox alerts posted to Matrix rooms |
| [twake-linto-bridge](https://github.com/JacobiusMakes/twake-linto-bridge) | Voice transcription bridge — LinTO speech-to-text → Twake Chat threaded replies |
| [twake-migrate](https://github.com/JacobiusMakes/twake-migrate) | Migration tool — Slack → Matrix, Google Workspace → JMAP/Cozy |
| [twake-dashboard](https://github.com/JacobiusMakes/twake-dashboard) | Web search UI — visual frontend for twake-search with demo mode, source filtering |
| [twake-monitor](https://github.com/JacobiusMakes/twake-monitor) | Health check + uptime monitor — probes 5 real Twake endpoints, Prometheus metrics, TLS cert expiry |

---

## Open Source Contributions

### Linagora

| PR | Repo | Description |
|----|------|-------------|
| [#925](https://github.com/linagora/twake-drive-legacy/pull/925) | twake-drive-legacy | `fix(database)`: PostgreSQL auto-reconnect with exponential backoff |
| [#924](https://github.com/linagora/twake-drive-legacy/pull/924) | twake-drive-legacy | `fix(postgres)`: empty SET clause crash in upsertOne |
| [#923](https://github.com/linagora/twake-drive-legacy/pull/923) | twake-drive-legacy | `fix(i18n)`: missing Russian translations |
| [#922](https://github.com/linagora/twake-drive-legacy/pull/922) | twake-drive-legacy | `fix(i18n)`: sidebar language mixup race condition on first load |
| [#921](https://github.com/linagora/twake-drive-legacy/pull/921) | twake-drive-legacy | `refactor`: consolidate email templates with i18n |
| [#920](https://github.com/linagora/twake-drive-legacy/pull/920) | twake-drive-legacy | `fix`: NaN date display in file browser |
| [#919](https://github.com/linagora/twake-drive-legacy/pull/919) | twake-drive-legacy | `fix`: password visible as plaintext on shared link input |
| [#78](https://github.com/linagora/jmap-client-ts/pull/78) | jmap-client-ts | `fix`: upgrade axios + node-fetch to resolve 4 high-severity CVEs |
| [#349](https://github.com/linagora/ToM-server/pull/349) | ToM-server | `fix`: graceful fallback when LDAP URI is missing — prevents server crash on startup |
| [#722](https://github.com/linagora/twake-calendar-frontend/pull/722) | twake-calendar-frontend | `fix`: type-safe window config replacing `(window as any)` globals |

### Hugging Face

| PR | Repo | Description |
|----|------|-------------|
| [#1609](https://github.com/huggingface/transformers.js/pull/1609) | transformers.js | `feat`: emit `progress_total` events from `PreTrainedModel.from_pretrained()` — aggregate download progress for multi-file models |

### ffmpeg.wasm

| PR | Repo | Description |
|----|------|-------------|
| [#938](https://github.com/ffmpegwasm/ffmpeg.wasm/pull/938) | ffmpeg.wasm | `fix`: AbortSignal actually cancels running WASM exec via `setTimeout(1)` — resolves #719 |
| [#936](https://github.com/ffmpegwasm/ffmpeg.wasm/pull/936) | ffmpeg.wasm | `feat`: restore Node.js support via `worker_threads` — mirrors browser API, resolves #897 |
| [#937](https://github.com/ffmpegwasm/ffmpeg.wasm/pull/937) | ffmpeg.wasm | `feat`: allow passing binary WASM data directly to `FFmpeg.load()` — no CDN required |

### Scaleway

| PR | Repo | Description |
|----|------|-------------|
| [#2860](https://github.com/scaleway/scaleway-sdk-js/pull/2860) | scaleway-sdk-js | `feat`: async config loading + file permission security check |

### Mistral AI

| PR | Repo | Description |
|----|------|-------------|
| [#200](https://github.com/mistralai/client-ts/pull/200) | client-ts | `fix`: graceful handling of malformed JSON in structured output parsing |

---

## Stack

```
Node.js · TypeScript · Fastify · Commander.js · SQLite FTS5
Matrix (m.room.message) · JMAP (RFC 8621) · Cozy API (JSON:API) · OAuth2/PKCE/OIDC
ink (React for terminal) · transformers.js · ffmpeg.wasm · better-sqlite3
```

---

*Based in Atlanta → moving to Paris. Open to R&D Node.js roles.*
