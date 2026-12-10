# wire

wire is a news-link resolver for traders: it races eight lanes (the X post itself, your own subscription, a direct fetch, a reader, sibling outlets, primary filings, Wayback and archive.today) under a latency budget, shows the first readable answer in a few hundred milliseconds, and streams a sharper one, ending in a structured trading read of which assets are affected, in which direction, and whether it is priced in. It runs as a Telegram bot, a web page, an HTTP API with server-sent events, a CLI and a JavaScript library.

```bash
git clone https://github.com/nirholas/wire.git && cd wire && npm install
npx wire https://x.com/user/status/1234567890 --no-summary   # no API key needed
```

Resolve a news link to the trade, in about a second.

You are watching an X tracker on padre.gg or gmgn. Something breaks. The link is to
Bloomberg and you cannot read it, and by the time you could, the candle is gone.

wire fires every route at that story simultaneously, shows you the first useful answer
in a few hundred milliseconds, and sharpens it in place while you are still reading.

**Try it in Telegram:** [@paywallbypassbot](https://t.me/paywallbypassbot) is the live
deployment of this repo. Send it a link. It is a personal instance, so it may be
locked down or offline at any given moment; [run your own](#telegram) in a few minutes.

```
  351ms  tweet        @zerohedge: FED SIGNALS 50BPS CUT AT SEPTEMBER MEETING
  480ms  gated        The Wall Street Journal
 1420ms  siblings     Reuters, 4.2k chars
 2890ms  read         groq

The Wall Street Journal · gated → read via independent coverage

Fed signals a 50bp cut at the September meeting

Minutes show officials are prepared to cut by half a point, double the 25bp
the market had assumed.

▲ BTC indirect   ▲ ETH indirect   ▼ DXY direct
reported · partially priced in · days

Counter: Minutes are three weeks stale and two officials dissented; the
September dot plot has not moved.
```

## The idea

A paywalled article is almost never the only account of what happened, and it is
usually not the fastest one. So wire does not try to get through the wall. It races
seven other ways to the same information and takes whichever wins:

| Lane | What it does | Typical |
|---|---|---|
| `tweet` | Reads the X post itself via the public syndication endpoint. Often the whole trade. | 250ms |
| `subscription` | Reads the article with **your own** subscription cookies. | 400ms |
| `direct` | Fetches the page and reads what the server sends, including the JSON-LD body publishers embed for Google. | 300ms |
| `reader` | Renders JavaScript-only pages through Jina Reader. | 400ms |
| `siblings` | Finds free outlets covering the same story and reads one in full. | 900ms |
| `primary` | Resolves to the underlying document: the 8-K, the SEC action, the exchange notice, the release. | 800ms |
| `wayback` | Pulls an existing Internet Archive snapshot. | 1.5s |
| `archive` | Pulls an existing archive.today snapshot. | 2s |

The first usable answer is emitted immediately. Every better answer replaces it. The
budget bounds when wire stops *waiting*, not when it stops *listening*, which is why a
Telegram message can keep improving after it has already been posted.

**What wire does not do:** it does not defeat access controls. There are no
per-publisher cookie-wipe, user-agent-spoof, or paywall-script-strip rules, and there
never will be. That is the thing DMCA §1201 targets, and it is also the slowest and most
fragile route to the information. The lanes above are faster and they keep working when
a publisher tightens their edge.

## Install

```bash
git clone https://github.com/nirholas/wire.git && cd wire
npm install
cp .env.example .env
```

Node `^22.20.0 || >=24.5.0` is required (`engines` in `package.json`; wire uses the built-in `node:sqlite`, which needs 22.5 or newer). The package is private and is not published to npm, so run it from a clone.

wire runs with **zero API keys** and will resolve and return article text. Add one LLM
key to get the trading read. Groq is recommended because the summary is on the critical
path and Groq is the fastest hosted inference available:

```bash
# .env
GROQ_API_KEY=gsk_...
```

Check everything at once:

```bash
npm run doctor
```

```
Models
  groq           llama-3.3-70b-versatile     ok 161ms
Data sources
  tweet syndication    ok 203ms
  google news          ok 486ms
  wayback cdx          ok 343ms
  sec edgar            ok 386ms
```

## Use it

### CLI

```bash
npx wire https://www.wsj.com/articles/some-story
npx wire https://x.com/user/status/1234567890
npx wire <url> --json          # machine readable
npx wire <url> --text          # just the resolved article text
npx wire <url> --no-summary    # skip the LLM
npx wire <url> --only=siblings,primary
```

### Telegram

This is the surface that matters. You are already in Telegram when news breaks, and an
app switch costs more than the entire latency budget.

The reference bot is [@paywallbypassbot](https://t.me/paywallbypassbot). To run your own:

1. Message [@BotFather](https://t.me/botfather), `/newbot`, copy the token.
2. Put it in `.env` as `TELEGRAM_BOT_TOKEN`.
3. `npm run bot`

That is the whole setup. It uses long polling by default, so there is **no domain, no
TLS certificate, and no public URL required**. Send the bot a link, or add it to a group
and paste links there.

**Lock it down before you share the username.** The bot defaults to open access,
and anyone who finds it will spend your model quota. Send it `/whoami`, then:

```bash
TELEGRAM_ALLOWED_USERS=11111111,22222222
```

Restart, and everyone else gets refused. Your friends each send `/whoami` to get
their own id. `/health` warns in bold whenever access is still open.

The bot posts a message immediately and edits it in place three or four times as the
answer sharpens. Edits are paced to stay inside Telegram's rate limits.

For a hosted deployment with a public URL, set `TELEGRAM_MODE=webhook` and
`TELEGRAM_WEBHOOK_BASE=https://your.host`, then `npm start`.

### Web

```bash
npm start   # http://localhost:8787
```

Paste a link and watch the lanes light up. `Cmd/Ctrl+K` focuses the input.

### HTTP API

```bash
# Streaming, the same events the bot consumes
curl -N "localhost:8787/api/resolve/stream?url=https://example.com/story"

# One-shot JSON
curl "localhost:8787/api/resolve?url=https://example.com/story"

curl localhost:8787/healthz
curl localhost:8787/api/recent
```

Set `WIRE_API_TOKEN` to require `Authorization: Bearer <token>` on every API route.

SSE events, in order: `post`, `target`, `text` (repeats as lanes win), `summary`,
`done`, `end`.

### As a library

```js
import { resolve } from 'wire';

const result = await resolve('https://www.wsj.com/articles/some-story', {
  onUpdate: (u) => console.log(u.stage, u.elapsedMs)
});

console.log(result.route);        // which lane won
console.log(result.gated);        // was the original gated
console.log(result.summary);      // the trading read
console.log(result.text);         // the resolved article
await result.settled;             // late lanes may still improve it
```

## Reading outlets you pay for

If you subscribe to WSJ, Bloomberg, or The Information, wire can read those articles
with your own session. This is the only lane that reliably returns the full text of a
hard-gated story, and it is simply what your browser does.

1. Install a `cookies.txt` exporter extension in a browser where you are signed in.
2. Export the cookies for that outlet in **Netscape format**.
3. Save to `data/cookies/jar.txt` (or set `WIRE_COOKIE_JAR`).

```bash
npm run doctor   # confirms which domains have a live session
```

The file is gitignored. wire reloads it automatically when it changes, sends cookies
only to the domain that issued them, and skips expired ones. If a session stops
unlocking articles, wire says so explicitly rather than handing you a teaser.

## The read

"Summarize this article" produces something nobody needs. The prompt asks the four
questions a trader actually has, and it is instructed hard against the two failure modes
that make an LLM summary worse than useless here: inventing specifics that were not in
the text, and hedging every claim into mush.

```json
{
  "headline": "Fed signals a 50bp cut at the September meeting",
  "what_changed": "Minutes show officials prepared to cut by half a point...",
  "why_it_matters": "A faster easing path lowers real yields...",
  "assets": [{ "symbol": "BTC", "exposure": "indirect", "direction": "bullish", "why": "lower real yields" }],
  "status": "reported",
  "priced_in": "partially",
  "horizon": "days",
  "numbers": ["50bp cut signaled vs 25bp expected"],
  "counter": "Minutes are three weeks stale and two officials dissented."
}
```

The model is told exactly what kind of text it received: a full article, a paywall
teaser, independent coverage of the same event, or a primary-source document. That
provenance line is what keeps it honest when the source is thin.

`counter` is mandatory. A read with no counter-argument is a pitch.

### What the read costs

The read is the product. Everything else just fetches text, and hosting is a
rounding error next to it, so this is where a budget belongs.

One read is about 1,516 input and 400 output tokens (measured, not estimated):

| Model | Per read | At 100 links/day |
|---|---|---|
| Groq `llama-3.3-70b` | free tier | $0 |
| `claude-haiku-4-5` | $0.0035 | ~$11/mo |
| `claude-sonnet-5` | $0.0105 | ~$32/mo |
| `claude-opus-5` | $0.0176 | ~$53/mo |

Set `WIRE_LLM_PREFER=quality` to put Claude first and `WIRE_LLM_QUALITY_MODEL`
to choose the tier. Groq stays in the chain underneath as failover, so a
rate-limited or unfunded Claude account degrades to a working read rather than
to nothing.

## Configuration

| Variable | Default | What it does |
|---|---|---|
| `WIRE_BUDGET_MS` | `2500` | When the race stops waiting |
| `WIRE_LLM_BUDGET_MS` | `6000` | Whole-chain ceiling for the read |
| `WIRE_RESOLVER_TIMEOUT_MS` | `4000` | Per-lane ceiling |
| `WIRE_LLM_PREFER` | `speed` | `quality` puts Anthropic first instead of Groq |
| `WIRE_COOKIE_JAR` | `cookies/jar.txt` | Netscape cookie file, resolved against `WIRE_DATA_DIR` (`data/cookies/jar.txt` by default) |
| `WIRE_CONTACT_EMAIL` | none | Sent in the User-Agent; **the SEC blocks callers without one** |
| `WIRE_API_TOKEN` | none | Requires a bearer token on API routes |
| `WIRE_DATA_DIR` | `./data` | Where the sqlite cache and cookie jar live (a mounted volume in production) |
| `WIRE_USER_AGENT` | `wire/0.1 (+repo URL; contact)` | Overrides the User-Agent sent to outlets and APIs |
| `PORT` | `8787` | |

LLM providers are tried in order and any subset can be configured: `GROQ_API_KEY`,
`ANTHROPIC_API_KEY`, `CEREBRAS_API_KEY`, `NVIDIA_API_KEY`, `OPENROUTER_API_KEY`,
`GEMINI_API_KEY`.

## How it fits together

```
src/
  index.js       orchestration: post → target → race → read → late upgrades
  race.js        the race engine, scoring, and the hint registry lanes share
  resolvers/     one file per lane
  extract.js     HTML/markdown → prose (readability-style + JSON-LD body)
  paywall.js     is it gated, how, and where to go instead
  summarize.js   the trading prompt and output normalization
  llm.js         provider chain with per-attempt timeout caps
  fetch.js       the single outbound door: SSRF guard, timeouts, byte caps
  cache.js       in-process LRU + node:sqlite
server/          HTTP, SSE, static, Telegram webhook
telegram/        the bot and the progressive message renderer
web/             the browser client
```

Two details worth knowing before you change anything:

**Feeds are parsed as XML, not HTML.** `<link>` is a void element in HTML, so an HTML
parser silently returns an empty link for every RSS item. This cost real debugging time;
`src/rss.js` uses `fast-xml-parser` and there is a regression test.

**Every outbound request goes through `safeFetch`.** URLs arrive from strangers via
Telegram. Without the SSRF guard the server is an open proxy into whatever network it
runs on, including cloud metadata endpoints. Redirects are re-validated on every hop.

## Running it 24/7

wire is one container. `Dockerfile` and `fly.toml` are in the repo and both are
verified: the image builds, serves, resolves a live article, drains on SIGTERM,
and keeps its sqlite cache on a mounted volume across restarts.

```bash
fly launch --no-deploy --copy-config
fly volumes create wire_data --size 1 --region iad
fly secrets set TELEGRAM_BOT_TOKEN=... GROQ_API_KEY=...
fly deploy
```

About $3-4/month. Long polling needs no domain and no TLS.

**The machine must not sleep.** A host that suspends between HTTP requests stops
the bot receiving anything, with no error to see. `fly.toml` disables
`auto_stop_machines` for exactly this reason; leave it that way. And run only one
instance: two processes polling the same token split updates at random.

Hetzner plus the systemd unit in `deploy/wire.service`, or Cloud Run in webhook
mode, both work too. Full instructions and the hosts to avoid:
[docs/deploy.md](docs/deploy.md).

## Tests

```bash
npm test    # 49 tests, no network required
```

## Limits

- **Breaking news is the hard case for archives.** Nothing has crawled the URL yet, so
  the `wayback` and `archive` lanes miss. The `siblings` and `primary` lanes are what
  carry a genuinely fresh story.
- **The sibling lane needs a headline.** It starts from the URL slug immediately and
  upgrades to the real `og:title` when another lane produces one, usually within 700ms.
  On an outlet that serves a bot interstitial with no metadata at all, only the slug is
  available.
- **archive.today rate limits anonymous callers hard** and is often unavailable. That
  lane is opportunistic.
- **GDELT allows one request per five seconds per IP.** wire gates it client-side and
  treats it as a bonus, never blocking on it.
- **Google News gives coverage evidence, not article URLs.** Its links are redirectors
  that cannot be cheaply unwrapped, so those results tell you *who* ran the story and
  *when*; readable full text comes from the open feed registry in `src/feeds.js`.

## Legal note

wire reads what is public, what public archives already hold, and what you personally
pay for. It contains no circumvention rules for any publisher. Google News results carry
Google's own terms restricting them to personal, non-commercial use, and this tool is
built for personal use. If you are going to run it for a group, run it for a group of
people who are reading, not republishing.

## FAQ

### How do I read a paywalled news article quickly?

wire does not break the paywall. It races other routes to the same information: the X post that linked it, a direct fetch (including the JSON-LD body publishers embed for search engines), a JavaScript reader, free outlets covering the same story, the underlying primary document (8-K, SEC action, exchange notice), and existing Wayback and archive.today snapshots. With your own subscription cookies in a Netscape `cookies.txt`, it also reads the article as your signed-in browser would. Run `npx wire <url>` from a clone.

### Does wire bypass paywalls?

No. The README and the code contain no per-publisher cookie-wipe, user-agent-spoof or paywall-script-strip rules, and the subscription lane only sends cookies you supply, and only to the domain that issued them.

### Does it need API keys?

No key is needed to resolve article text. For the trading read, set at least one of `GROQ_API_KEY`, `ANTHROPIC_API_KEY`, `CEREBRAS_API_KEY`, `NVIDIA_API_KEY`, `OPENROUTER_API_KEY` or `GEMINI_API_KEY`; providers are tried in order and the chain degrades if one is rate-limited. `npm run doctor` probes each model and data source.

### How fast is it?

The race stops waiting after `WIRE_BUDGET_MS` (default 2500 ms) and each lane has a `WIRE_RESOLVER_TIMEOUT_MS` ceiling (default 4000 ms), but late lanes keep listening and can still improve the answer. The README table gives typical per-lane times; your numbers depend on the outlet and your network. `npm run doctor` prints your own latencies.

### How do I run the Telegram bot?

Create a bot with @BotFather, put the token in `.env` as `TELEGRAM_BOT_TOKEN`, set `TELEGRAM_ALLOWED_USERS` (send the bot `/whoami` for your id) and run `npm run bot`. It uses long polling, so it needs no domain or TLS. The bot is open to anyone until you set the allowlist.

### Can I call it from code or over HTTP?

Yes. `npm start` serves `GET /api/resolve?url=...` (JSON), `GET /api/resolve/stream?url=...` (server-sent events), `/api/recent`, `/r/<id>` permalinks and `/healthz`; set `WIRE_API_TOKEN` to require a bearer token. Inside a clone you can also `import { resolve } from 'wire'`.

### Is it safe to expose, given that strangers send it URLs?

Every outbound request goes through `safeFetch`, which blocks private, loopback, link-local and cloud-metadata addresses, re-validates every redirect hop, and caps time and response size. Lock the bot and the API down with `TELEGRAM_ALLOWED_USERS` and `WIRE_API_TOKEN`.

### Is it financial advice?

No. The read is a language-model summary of the resolved text with a mandatory counter-argument. It can be wrong or stale, and the model is told not to invent specifics, which does not guarantee it never does.

<!-- three.ws:growth -->
## Support the project

If wire saves you time, **[star it on GitHub](https://github.com/nirholas/wire)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=wire%3A%20Resolve%20a%20news%20link%20to%20the%20trade%2C%20fast&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwire) · [Share on Bluesky](https://bsky.app/intent/compose?text=wire%3A%20Resolve%20a%20news%20link%20to%20the%20trade%2C%20fast%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fwire) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwire) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwire&t=wire%3A%20Resolve%20a%20news%20link%20to%20the%20trade%2C%20fast) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwire&title=wire%3A%20Resolve%20a%20news%20link%20to%20the%20trade%2C%20fast)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/wire` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/wire/issues) or [start a discussion](https://github.com/nirholas/wire/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/wire)](https://github.com/nirholas/wire/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
