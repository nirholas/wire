# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

A news-link resolver for traders. It races eight lanes under a latency budget and streams a progressively sharper answer plus a structured trading read. See `README.md`.

- Live bot: https://t.me/paywallbypassbot
- Source: https://github.com/nirholas/wire
- Language: JavaScript (ES modules, no build step). The package is private and not on npm.

## Repository layout

- `src/index.js`: orchestration (post, target, race, read, late upgrades). `src/race.js`: race engine and scoring. `src/resolvers/`: one file per lane (`tweet`, `subscription`, `direct`, `reader`, `siblings`, `primary`, `wayback`, `archive`).
- `src/fetch.js` and `src/ssrf.js`: the single outbound door (SSRF guard, timeouts, byte caps, redirect re-validation). `src/llm.js`, `src/summarize.js`: provider chain and the trading prompt.
- `src/cache.js` (LRU plus `node:sqlite`), `src/cookies.js`, `src/paywall.js`, `src/extract.js`, `src/rss.js`, `src/feeds.js`, `src/config.js`.
- `server/index.js` (HTTP, SSE, static, Telegram webhook), `telegram/` (bot and message renderer), `web/` (browser client), `bin/wire.js` (CLI).
- `test/unit.test.js`: `node --test` suite. `Dockerfile`, `fly.toml`, `deploy/wire.service`, `docs/deploy.md`: deployment.

## Setup

```bash
npm install
cp .env.example .env
```

Node `^22.20.0 || >=24.5.0`. No API key is needed to run the tests.

## Commands

| Task | Command |
|---|---|
| dev server | `npm run dev` |
| start | `npm start` |
| Telegram bot | `npm run bot` |
| CLI | `node bin/wire.js <url>` |
| check lanes and models | `npm run doctor` |
| tests (no network) | `npm test` |
| build image | `docker build .` |

Run the tests before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Rules specific to this repo

- Every outbound request must go through `safeFetch`. Never call `fetch` directly on a URL that came from a user.
- Never add per-publisher paywall circumvention rules (cookie wipes, user-agent spoofing, script stripping). The subscription lane uses only cookies the user supplies.
- Parse feeds as XML (`src/rss.js`), not HTML, and keep the regression test.
- Never commit `.env`, `data/cookies/` or the sqlite files.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/wire/issues
- Questions and ideas: https://github.com/nirholas/wire/discussions
- Security issues: report privately at https://github.com/nirholas/wire/security/advisories/new, never in a public issue.
