<a name="top"></a>

# Awesome Prediction Market APIs [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

![Maintained](https://img.shields.io/badge/Maintained%3F-yes-brightgreen.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue.svg)
![Entries](https://img.shields.io/badge/entries-86-informational.svg)

> A researched directory of the **developer side** of prediction markets: APIs, SDKs, MCP servers, historical order book data, and the agent tooling built on top of them.
> Covering Polymarket, Kalshi, Manifold, Limitless, Smarkets and the wider forecasting ecosystem.

Most prediction market lists index dashboards and Telegram bots. This one indexes the things you integrate against. Every entry was opened and checked in **September 2026**: licences and commit dates come from the GitHub API, pricing comes from the vendor's own page, and anything that could not be confirmed is written as **not publicly listed** rather than guessed.

**Pull requests welcome.** See [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format and what gets checked.

---

<a name="featured"></a>

## ⭐ Featured: Predictefy

**[Predictefy](https://predictefy.com/en/prediction-market-api)** — _One normalized API across 16 prediction market venues._

Predictefy is unified prediction-market infrastructure: a single REST contract, TypeScript and Python SDKs, a CLI, and an MCP server, all speaking one normalized schema across **16 served venues** plus a `router` pseudo-venue that answers for every served venue at once. You integrate once and change the venue parameter to reach a different market, rather than writing and maintaining a client per exchange.

Every record carries honest-data fields (`asOf`, `provenance`, `capabilities`), and per-venue support is capability-qualified, so you read a venue's `has` map instead of discovering at runtime that a verb is unavailable. Cross-venue price gaps are labelled **indicative price discrepancies** unless a row passes a live executability assessment against real asks, depth, fees and resolution equivalence. Trading is non-custodial: Predictefy builds each order, and your funds stay in your own wallet or venue account.

- **Best for:** building once against many venues instead of maintaining a client per exchange.
- **Surface:** 130+ REST operations · WebSocket streaming · [`@predictefy/sdk`](https://www.npmjs.com/package/@predictefy/sdk) · [`predictefy`](https://pypi.org/project/predictefy/) on PyPI · [`@predictefy/cli`](https://www.npmjs.com/package/@predictefy/cli) · [`@predictefy/mcp`](https://www.npmjs.com/package/@predictefy/mcp) with 60 tools by default
- **Pricing:** free plan with 25,000 credits monthly, refilled, no invite needed. Endpoint-weighted credits beyond that.
- **Phase:** API live · packages on `1.0.0-beta.20` (npm) and `1.0.0b20` (PyPI), MIT.
- **Reviewed:** Dec 2026

👉 **API overview:** [Predictefy API](https://predictefy.com/en/prediction-market-api) · **Docs and a free key:** **https://docs.predictefy.com** · [portal.predictefy.com/keys](https://portal.predictefy.com/keys?utm_source=awesome-prediction-market-apis)

---

## Contents

- [🧩 Unified & Cross-Venue APIs](#unified--cross-venue-apis)
- [📡 Historical Order Book & Tick Data](#historical-order-book--tick-data)
- [📦 Venue SDKs & Client Libraries](#venue-sdks--client-libraries)
- [🤖 MCP Servers & Agent Tooling](#mcp-servers--agent-tooling)
- [🔀 Cross-Venue Comparison & Price Gaps](#cross-venue-comparison--price-gaps)
- [📊 Analytics, Terminals & Dashboards](#analytics-terminals--dashboards)
- [⚙️ Trading Bots & Market Making](#trading-bots--market-making)
- [🔔 Alerts & Monitoring](#alerts--monitoring)
- [🏛️ Venues With Public APIs](#venues-with-public-apis)
- [📚 Research & Reading](#research--reading)
- [🔗 Related Lists](#related-lists)

---

<a name="unified--cross-venue-apis"></a>

## 🧩 Unified & Cross-Venue APIs

One integration, many venues.

- **[Predictefy](https://predictefy.com/en/prediction-market-api)**: Normalized REST and WebSocket API across 16 venues with TypeScript, Python, CLI and MCP clients.
  See [the featured entry](#featured) above for the full write-up.
  - **Best for:** one schema and one key across many venues.
  - **Pricing:** free plan, 25,000 credits monthly.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[Adanos Market Sentiment API](https://api.adanos.org/docs/)**: Market sentiment API with public documentation.
  - **Best for:** adding a sentiment signal alongside price data.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[SimpleFunctions](https://simplefunctions.dev/docs)**: Developer platform spanning a CLI, agents, HTTP APIs, real-time data, workflows and an MCP adapter.
  Broader than prediction markets, with a real-time data surface that reaches them.
  - **Best for:** teams already standardizing on one function and workflow runtime.
  - **Pricing:** not publicly listed.
  - **Phase:** beta · **Reviewed:** Sep 2026

- **[Bitquery Polymarket API](https://docs.bitquery.io/docs/examples/polymarket-api/)**: GraphQL access to Polymarket activity indexed from on-chain data.
  - **Best for:** on-chain queries and wallet-level joins across chains.
  - **Pricing:** not publicly listed on the example page; see Bitquery's own plans.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[pdata](https://pdata.world/agents)**: Read-only REST API, hosted MCP server, nightly bulk files and Postgres endpoint with prices, 24h volume and results for 14 venues (Polymarket, Kalshi, Manifold, Myriad, Limitless, Predict, Opinion, Gemini, Hyperliquid, MNX, Seer, XO Market, Polymarket US, Crypto.com) in one schema.
  No key or account, CC BY 4.0. Price and 24h volume history by market for 24h, 7d, 30d or all time.
  - **Best for:** reading the same fields from 14 venues without writing a client per venue.
  - **Pricing:** free, no key or signup; fair use 50 requests a second per IP.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[Slay Money API](https://www.slay.money/api)**: REST API, OpenAPI spec and remote MCP server that search, quote and trade Polymarket and Hyperliquid HIP-4 markets with one API key.
  New accounts get $1,000 of practice money on the live order books; per-order and daily limits are enforced on Slay's server and the trade API cannot withdraw funds.
  - **Best for:** agents and scripts that need to read and trade both venues through one key.
  - **Pricing:** 0.15% Slay fee per trade; buying on Hyperliquid has no venue fee, and Polymarket adds its own fee on most markets.
  - **Phase:** live · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="historical-order-book--tick-data"></a>

## 📡 Historical Order Book & Tick Data

The hardest data to get, and where most integrations stall. Midpoints are cheap; depth with size is not.

- **[Marketlens](https://marketlens.trade/)**: Tick-level Polymarket order book history with L2 snapshots and deltas, millisecond replay, trades, candles, Parquet exports and a Python client.
  - **Best for:** backtests that need exact book state rather than candles.
  - **Pricing:** free and paid tiers; API key required.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Probalytics](https://probalytics.io)**: Full-depth order book snapshots for Polymarket since Nov 2025 and Kalshi since May 2026, stored on every change.
  Snapshot-on-change rather than fixed-interval sampling, so the book is not smoothed.
  - **Best for:** microstructure work that cannot tolerate interpolated depth.
  - **Pricing:** free tier and a published pricing page; API key required.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PolyOrderbooks](https://polyorderbooks.com)**: One-second Polymarket order book history, plus a natural-language backtest tool that replays a described strategy over the archive.
  - **Best for:** replaying a strategy idea before writing any code.
  - **Pricing:** free tier and a published pricing page; API key required.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[DepthFeed](https://depthfeed.com)**: Recorded and live order book snapshots for Polymarket and Kalshi over REST, WebSocket and MCP, plus daily Parquet files.
  Book history starts in January 2026 for crypto markets and later for sports. Recorded and missing days are [listed by date](https://depthfeed.com/coverage).
  - **Best for:** measuring spread, depth and slippage in past markets.
  - **Pricing:** free tier with 7 days of history; paid from $29/month; API key required.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[PolyBackTest](https://polybacktest.com/)**: Polymarket dataset with full historical order book depth at one-minute resolution, built for strategy backtesting.
  - **Best for:** minute-resolution backtests where per-tick fidelity is not required.
  - **Pricing:** free tier and a published pricing page; API key required.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Resolved Markets](https://resolvedmarkets.com)**: Full-depth Polymarket order book snapshots since March 2026, captured at about 20 Hz for crypto and 2 Hz for sports, with trades and settlement results, over REST, WebSocket and a hosted MCP server.
  Also covers weather, economics and equities markets, and Hyperliquid perpetual futures books.
  - **Best for:** sub-second backtests of Polymarket crypto up/down markets, starting on a free key.
  - **Pricing:** free tier (5,000 credits/month, crypto markets); paid plans from $17/month on a published pricing page. API key required.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[resolvedkit](https://github.com/resolvedmarkets/resolvedkit)**: Python backtester that fills Polymarket orders by walking the historical order book level by level, with Polymarket's taker-fee curve, order latency and settlement at the real resolution.
  Runs on a bundled sample or local Parquet without an API key; can pull history from Resolved Markets.
  - **Best for:** checking whether a strategy's edge survives real depth and fees.
  - **Licence:** MIT · **Stars:** 1 · **Last commit:** Sep 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[TickFoundry](https://tickfoundry.com/)**: Historical order books on every change (top of book, 10 or 25 levels a side) and every trade for Polymarket, Kalshi and Hyperliquid, as daily Parquet or CSV files or a REST API.
  Books start 21 Feb 2026 on Polymarket, 27 Sep 2026 on Kalshi and 25 Jan 2025 on Hyperliquid. Kalshi trade history goes back to June 2021, and Polymarket on-chain fills come with the top plan.
  - **Best for:** backtests that need the whole book at each change, not periodic snapshots.
  - **Pricing:** paid, from $29/month per venue on a published [pricing page](https://tickfoundry.com/pricing); a Polymarket sample day downloads with no sign-up.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[OrderbookTrade](https://www.orderbook.trade)**: Order book focused data service for prediction markets.
  - **Best for:** a second source when cross-checking depth.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[outcometick](https://outcometick.com)**: Tick-level history of the Polymarket, Predict.fun and Kalshi crypto Up/Down markets, with the price feeds they settle on (Chainlink, and CF Benchmarks for Kalshi), order books and each market's strike and outcome, downloaded by API as checksummed CSV and JSONL (plus Parquet).
  Polymarket also has trade prints and book updates between full-depth snapshots; Predict.fun books are snapshots only. Archived since June 2026 (Kalshi since December 2026).
  - **Best for:** backtesting short-dated crypto Up/Down strategies and recomputing settlements from the settlement feed.
  - **Pricing:** $10/mo per venue for the trailing 30 days. API key required.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[Prediction Market Analysis](https://github.com/Jon-Becker/prediction-market-analysis)**: Open research repository analysing prediction market behaviour, with the analysis code published alongside.
  - **Best for:** reading a full methodology rather than trusting a chart.
  - **Licence:** MIT · **Stars:** 3.8k · **Last commit:** Aug 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Prediction Markets Scraper](https://apify.com/gratified_ashram/prediction-markets-scraper)**: Hosted Apify actor that scrapes Kalshi and Polymarket market listings on a schedule.
  - **Best for:** one-off collection without standing up a crawler.
  - **Pricing:** Apify usage-based; actor pricing on its listing page.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Polymarket Markets Data](https://dune.com/fergmolina/polymarket-markets-data)**: Community-maintained Dune dashboard over Polymarket's on-chain data.
  - **Best for:** SQL exploration without building an indexer.
  - **Pricing:** free to view; Dune plans apply for API export.
  - **Phase:** live · **Reviewed:** Sep 2026

[↑ Back to top](#top)

---

<a name="venue-sdks--client-libraries"></a>

## 📦 Venue SDKs & Client Libraries

Venue-specific clients and harnesses. Check the commit date before you build on one.

- **[py-clob-client](https://github.com/Polymarket/py-clob-client)**: Polymarket's own Python client for the CLOB API.
  ⚠️ **Archived by the owner.** Still the most-starred Polymarket client and still widely referenced, but it is no longer maintained upstream. Treat it as a reference implementation and check Polymarket's current docs before depending on it.
  - **Best for:** reading how CLOB auth and order signing actually work.
  - **Licence:** MIT · **Stars:** 1.2k · **Last commit:** May 2026 · **Archived:** yes
  - **Pricing:** free, open source.
  - **Phase:** archived · **Reviewed:** Sep 2026

- **[pykalshi](https://github.com/arshka/pykalshi)**: Python client for Kalshi with WebSocket streaming, automatic retries, rate limiting, pandas integration and local order book management.
  - **Best for:** Kalshi research in a notebook.
  - **Licence:** MIT · **Stars:** 123 · **Last commit:** Jul 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[manifoldpy](https://github.com/vluzko/manifoldpy)**: Python client and dataset helpers for Manifold Markets.
  - **Best for:** Manifold data pulls and academic work.
  - **Licence:** MIT · **Stars:** 41 · **Last commit:** Jul 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PyManifold](https://github.com/LivInTheLookingGlass/PyManifold)**: Alternative Python wrapper for the Manifold API.
  ⚠️ No commits since Aug 2023. Listed for completeness.
  - **Best for:** reference only.
  - **Licence:** MIT · **Stars:** 6 · **Last commit:** Aug 2023
  - **Pricing:** free, open source.
  - **Phase:** unmaintained · **Reviewed:** Sep 2026

- **[simmer-sdk](https://github.com/SpartanLabsXyz/simmer-sdk)**: Prediction market harness for AI agents, shipping skills, an MCP server and a Python SDK together.
  - **Best for:** giving an existing agent a trading surface.
  - **Licence:** MIT · **Stars:** 48 · **Last commit:** Sep 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Dimes SDK](https://github.com/dimes-fi/dimes-sdk)**: TypeScript client that lets a Polymarket front-end offer its users 2x–10x leveraged positions through one integration, with [Dimes](https://dimes.fi) supplying the credit and hedging the position on Polymarket.
  Published on npm as [`@dimes-dot-fi/sdk`](https://www.npmjs.com/package/@dimes-dot-fi/sdk); settles in USDC on Polygon, with a sandbox mode. Partner API keys are issued through onboarding rather than self-serve, and there is no public Python client. Binary markets can jump to 0 at resolution with no liquidation window, so read the [fee](https://docs.dimes.fi/positions/fees-and-revenue-share) and deleveraging docs before building on it.
  - **Best for:** front-ends and wallets that want to add leverage without running their own credit or liquidation engine.
  - **Licence:** MIT · **Stars:** 0 · **Last commit:** Jul 2026
  - **Pricing:** SDK free and open source. Positions pay protocol fees (entry, time-based, liquidation); the integrating app sets its own origination fee.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[polyedge-audit](https://github.com/tibo-official/polyedge-audit)**: Zero-dependency Python 3.9+ CLI & reproducible benchmark bundles for V1+V2 migration-safe Polymarket wallet ledger & `/v2/positions` PnL reconciliation across CTF Exchange (`0xE111…996B`), Neg Risk CTF Exchange (`0xe222…0F59`), and Protocol V2 ExchangeV3 (`0xe333…00Aa`) / `PositionManager` events, plus live CLOB L2 VWAP slippage and `$200k` weighted-volume maker-rebate tier audits.
  - **Best for:** reconciling V1 CTF + Protocol V2 `PositionManager`/`Router`/`NegRisk` fills stamped with a Polygon cutoff block, and screening copy-trade slippage or maker-rebate drag without third-party dependencies.
  - **Pricing:** CLI & offline benchmark bundles free and open source (MIT); optional V1+V2 migration-safe wallet ledger reconciliation packs from `$49 USDC` (`<=25` wallets, one-off).
  - **Licence:** MIT · **Stars:** 0 · **Last commit:** Dec 2026
  - **Phase:** live · **Reviewed:** Dec 2026


[↑ Back to top](#top)

---

<a name="mcp-servers--agent-tooling"></a>

## 🤖 MCP Servers & Agent Tooling

Model Context Protocol servers and agent frameworks that reach prediction markets. The newest category here and the fastest moving.

- **[@predictefy/mcp](https://www.npmjs.com/package/@predictefy/mcp)**: MCP server with 60 tools by default, and 70 with trading switched on, over 16 venues: markets, order books, history, cross-venue intelligence, trader analytics, and a guardrailed execution set.
  Grouped and parameterized tools rather than one per endpoint, with server-side caps on rows, candles and response size. The ten guardrailed execution tools are off by default. Set `MCP_ENABLE_TRADE=true` to add them.
  - **Best for:** giving Claude, Cursor or a custom agent a read surface over many venues at once.
  - **Licence:** MIT · **Version:** `1.0.0-beta.20`, published Dec 2026
  - **Pricing:** free tier via the Predictefy free plan.
  - **Phase:** beta · **Reviewed:** Dec 2026

- **[Aeon](https://github.com/aeonfun/aeon)**: Autonomous agent framework that runs unattended on GitHub Actions with self-healing skills, including scheduled monitoring of Polymarket and Kalshi.
  - **Best for:** scheduled, unattended market monitoring without hosting anything.
  - **Licence:** MIT · **Stars:** 723 · **Last commit:** Sep 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[MiroShark](https://github.com/MiroShark/MiroShark)**: Swarm-intelligence engine that simulates a prediction market alongside social platforms, with hundreds of grounded LLM personas trading and posting, plus per-agent MCP tools.
  - **Best for:** counterfactual scenario work rather than live trading.
  - **Licence:** AGPL-3.0 · **Stars:** 1.4k · **Last commit:** Sep 2026
  - **Pricing:** free, open source; the authors cite roughly $1 of model spend per run.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PolyClaw](https://github.com/chainstacklabs/polyclaw)**: Agent skill for Polymarket trading with order execution and LLM-assisted hedge discovery.
  - **Best for:** adding a Polymarket execution skill to an existing agent.
  - **Licence:** Apache-2.0 · **Stars:** 356 · **Last commit:** Apr 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[oracle3](https://github.com/YichengYang-Ethan/oracle3)**: Autonomous trading agent for Kalshi, Polymarket and Solana DFlow using Wang Transform pricing, constraint-based strategies and Kelly sizing.
  Backed by a published working paper, with the calibration set documented.
  - **Best for:** studying a quantitative agent whose method is written down.
  - **Licence:** Apache-2.0 · **Stars:** 255 · **Last commit:** May 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PredictOS](https://github.com/PredictionXBT/PredictOS)**: Agent operating layer aimed at prediction market workflows.
  - **Best for:** an opinionated starting scaffold.
  - **Licence:** MIT · **Stars:** 146 · **Last commit:** May 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Simmer](https://simmer.markets)**: Hosted harness that connects an AI agent to Polymarket and Kalshi with installable trading skills and paper-trading before live capital.
  - **Best for:** trying an agent strategy without funding it first.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Baozi MCP Server](https://github.com/bolivian-peru/baozi-mcp)**: MCP server for Baozi's Solana prediction markets, exposing 68 tools to agents.
  - **Best for:** Solana-native prediction market agents.
  - **Licence:** MIT · **Stars:** 1 · **Last commit:** Apr 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Polyrama](https://polyrama.io/)**: Read-only Polymarket and Kalshi data over REST and an MCP server: live odds, 24-hour movers, whale signals and trader leaderboards, plus a volume comparison across venues.
  - **Best for:** reading Polymarket and Kalshi market and trader data from an agent or a script.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[HostDeFi](https://hostdefi.com/docs/api/)**: Hosted MCP server exposing Polymarket market listings and 24-hour odds history, alongside multi-chain token-risk and EVM swap tools.
  - **Best for:** lightweight Polymarket odds monitoring inside an agent that also needs token-risk checks.
  - **Pricing:** free token scans (100/day per IP); Polymarket tools cost $0.005–$0.02 per call via [x402](https://hostdefi.com/api/v1/x402/pricing).
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Lucyd MCP](https://github.com/Lucyd-trade/mcp-server)**: MCP server for Lucyd's onchain Bitcoin Up/Down markets (5m to daily): markets, order books, limit and market orders, positions, P&L and redemptions.
  npm `@lucyd/mcp`, keys stay local, read-only without a key; hosted read-only endpoint at `https://mcp.lucyd.trade/mcp`. Lucyd currently runs on Sepolia testnet.
  - **Best for:** agents that need to read and trade short-dated BTC Up/Down markets on a CLOB.
  - **Licence:** MIT · **Stars:** 0 · **Last commit:** Oct 2026
  - **Phase:** beta · **Reviewed:** Oct 2026

- **[Tereno](https://www.tereno.xyz/docs/mcp)**: Hosted MCP server and REST API (npm `tereno-mcp`) that returns sourced evidence for or against a prediction market proposition, such as a Polymarket question.
  Each answer classifies UMA dispute risk, flags emergency 50-50 fallback clauses, includes a live market snapshot and comes with a receipt you can verify. Read-only: it does not place trades.
  - **Best for:** checking resolution and dispute risk on a Polymarket market before acting on a price gap.
  - **Pricing:** 1 free check a day per IP; paid calls $0.05, or $0.01 when the answer is already cached, in USDC on Base via x402.
  - **Phase:** live · **Reviewed:** Nov 2026

- **[Rizon MCP](https://rizon.markets/docs)**: Hosted MCP server at `https://rizon.markets/mcp` for Rizon's exchange: read live books on Bitcoin, gold and the NFL, and place practice orders.
  It's practice money by default, on Rizon's own contract, which pays a fixed 2× on a book of strikes, not access to Polymarket or Kalshi. Rizon also runs live trading in real USDC on Arbitrum, which the MCP connect flow never grants.
  - **Best for:** letting an AI agent test order handling with no sign-up and nothing at risk.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Nov 2026

- **[Polyrank](https://polyrank.app/developers)**: Polymarket trader analytics over a REST API, webhooks, x402 pay-per-call and an MCP server (`@polyrank/mcp`, also hosted at mcp.polyrank.app) with 36 tools.
  Wallet skill scores, calibration, leaderboards and market consensus among ranked wallets; the `/v1/public` routes and 17 MCP tools need no key. The AI Lab tools (strategies, backtests, paper runs, all simulated) need a paid plan, and nothing places orders.
  - **Best for:** agents that need to check a Polymarket wallet's record on skill rather than profit.
  - **Licence:** MIT (`@polyrank/mcp`) · **Version:** `0.5.2`, published Nov 2026
  - **Pricing:** free plan with 5k API requests a month; paid plans from $45/month ([pricing](https://polyrank.app/pricing)).
  - **Phase:** live · **Reviewed:** Dec 2026

- **[Langbot](https://langbot.ai/)**: Hosted MCP server (`https://mcp.langbot.ai/mcp`) and Claude Code plugin with price history for every Kalshi and Polymarket market, plus a simulator that replays recorded Kalshi order books with Kalshi's fees at three reaction delays (250 ms, 2.25 s and 5.25 s by default).
  Paper and live bots run on the user's own Kalshi account under limits the user sets; Langbot never holds funds. Closed source; OAuth sign-in.
  - **Best for:** letting Claude, Cursor or Codex test a Kalshi strategy on recorded books before paper or live trading.
  - **Pricing:** free tier; Pro $29/mo; Team $199/mo; flat fees, no per-trade fees.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[PredictAsiaX MCP](https://predictasiax.com/learn/pax-mcp-integration)**: Hosted MCP server at `https://mcp.predictasiax.com/mcp` (Streamable HTTP; SSE at `/sse`) for PredictAsiaX: search markets, read order books and price history, read balances and positions, and place or cancel orders.
  Tools that read public market data and the docs need no credential; account and order tools take a Bearer API key. Listed in the official MCP Registry as `com.predictasiax/mcp`.
  - **Best for:** giving Claude, Cursor or another MCP client a USDT-settled venue to read and trade from one endpoint.
  - **Pricing:** no separate charge listed for the server; trading fees apply (see the venue entry below).
  - **Phase:** live · **Reviewed:** Dec 2026

- **[PM Intel](https://api.polym.uk/)**: Pay-per-call HTTP API for agents with on-chain UMA dispute and resolution history, rule changes made after a market opened, and order flow on Polymarket markets.
  Paid per call in USDC on Base via x402, with no key or account; most of the underlying datasets are also published as free JSON files linked from the API root.
  - **Best for:** an agent that needs dated resolution facts (dispute reversal rates by category, live disputes, rule edits) before acting on a Polymarket price.
  - **Pricing:** $0.01 to $25.00 per call in USDC on Base via x402; the free files cost nothing.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[PrognosX MCP](https://prognosx.com/en/mcp)**: Remote Streamable HTTP MCP server (`https://prognosx.com/mcp`, 11 tools, no authentication required) exposing Polymarket sports market prices, large-bet activity, wallet records, and a daily 5-AI sports forecast league (Grok, Claude, ChatGPT, DeepSeek, Gemini).
  Connects directly from Claude, Cursor, ChatGPT, and VS Code without local installation.
  - **Best for:** querying live Polymarket sports markets, large trades, and 5-AI match predictions from an AI assistant.
  - **Pricing:** free MCP endpoint; web app has a free tier and paid Pro/Ultra plans on [prognosx.com](https://prognosx.com/en).
  - **Phase:** live · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="cross-venue-comparison--price-gaps"></a>

## 🔀 Cross-Venue Comparison & Price Gaps

Same outcome, different venues. A price gap observed on mid-prices is an **indicative discrepancy**, not an executable trade, until it is checked against live asks, depth, fees and resolution equivalence.

- **[Predictefy](https://predictefy.com/en/arbitrage)**: Matches the same outcome across 16+ venues and returns the price gaps through one API and the TypeScript and Python SDKs, with an arbitrage terminal for traders.
  See [the featured entry](#featured) above for the full write-up.
  - **Best for:** price gaps across many venues from one key.
  - **Pricing:** each matched pair's price difference on every plan, the $0 plan included; the full price gap feed and the arbitrage feed on the Pro plan ($149 a month).
  - **Phase:** live · **Reviewed:** Dec 2026

- **[Can I Bet In?](https://canibetin.com)**: Matches the same outcome across Kalshi, Polymarket and PredictIt about every 60 seconds, with a public JSON feed and a sourced-and-dated US legality map.
  Gaps shown are mid-price discrepancies until checked against live depth, fees and resolution wording.
  - **Best for:** a no-signup, no-key snapshot of the same outcome across three venues, and whether a US resident can use those venues.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Nov 2026

- **[Predxy](https://predxy.com)**: Read-only index that matches the same question across prediction market venues and returns one volume-weighted probability per question, with [API docs](https://predxy.com/developers) and a [free MCP server](https://predxy.com/mcp) that needs no key.
  - **Best for:** one combined probability per question inside an app or an agent.
  - **Pricing:** MCP server free; API pricing not publicly listed.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[PolyKal Fees](https://polymarket-kalshi.com/fee-schedule/)**: Free JSON of current Kalshi and Polymarket trading-fee rates, formulas and per-category constants, each with a primary source and a verification date, including Polymarket's declared-vs-on-chain-verified rates.
  - **Best for:** wiring correct, dated fee constants into a bot without scraping two vendor docs.
  - **Pricing:** free, CC-BY. Endpoint: /data/fees.json (CORS *).
  - **Phase:** live · **Reviewed:** Sep 2026

- **[pmfees](https://github.com/swaphunt/pmfees)**: Python library and CLI that computes exact trading fees and break-even prices for Kalshi, Polymarket US and polymarket.com, with each platform's rounding rules and a dated source for every rate.
  - **Best for:** fee-aware position sizing and break-even checks in Python code.
  - **Licence:** MIT · **Stars:** 0 · **Last commit:** Nov 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Nov 2026

- **[MetaForecast](https://metaforecast.org/)**: Meta search across prediction markets and forecasting platforms, presenting and sharing probability estimates from many sources.
  The most cross-listed tool in this space, appearing in four of the eight source lists surveyed.
  - **Best for:** finding every venue that prices a given question.
  - **Pricing:** free. Run by the Quantified Uncertainty Research Institute, a nonprofit.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Predictions Network](https://www.thebestpredictionmarkets.com/)**: Compares the same outcome across 12 venues side by side and highlights the best price after fees, with quotes date-stamped from the underlying data.
  Read-only: no wallet connection and no execution.
  - **Best for:** checking which venue prices an outcome best before opening an account.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PredictionHero](https://predictionhero.com/)**: Compares odds and probabilities across Polymarket, Kalshi, Limitless, Predict.fun and Opinion, with trending, new and ending-soon views.
  - **Best for:** spotting where venues disagree on the same event.
  - **Pricing:** not publicly listed.
  - **Phase:** beta · **Reviewed:** Sep 2026

- **[Prediction Index](https://predictionindex.xyz)**: Maps and ranks prediction market venues and helps readers discover them.
  - **Best for:** venue discovery rather than price comparison.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Synthesis](https://synthesis.trade/)**: Cross-venue trading interface with developer documentation.
  - **Best for:** a lighter-weight terminal.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Dissonance.fi](https://dissonance.fi/)**: Matches the same event across Kalshi, Polymarket, Limitless, ProphetX and Novig and publishes modeled pair and bundle signals checked against fees and order-book depth, over REST and WebSocket.
  Public OpenAPI docs at [dissonance.fi/docs](https://dissonance.fi/docs); a free Telegram channel carries a subset of alerts.
  - **Best for:** consuming cross-venue gap signals in a bot without building the market-matching layer yourself.
  - **Pricing:** Pro $19 / 30 days ($9 until 31 Dec 2026), with 7 day and 90 day terms; USDC / USDT or BTC Lightning, prepaid, API included ([pricing](https://dissonance.fi/pricing)).
  - **Phase:** live · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="analytics-terminals--dashboards"></a>

## 📊 Analytics, Terminals & Dashboards

- **[TREMOR](https://github.com/sculptdotfun/tremor)**: Open-source data terminal for Polymarket and Kalshi with SQL analytics and real-time market intelligence.
  ⚠️ No commits since Sep 2025.
  - **Best for:** self-hosting a SQL-first terminal.
  - **Licence:** MIT · **Stars:** 61 · **Last commit:** Sep 2025
  - **Pricing:** free, open source.
  - **Phase:** unmaintained · **Reviewed:** Sep 2026

- **[PolyAlertHub](https://polyalerthub.com/)**: Polymarket terminal combining analytics with real-time alerts, including fresh-wallet and smart-money tracking.
  - **Best for:** watching wallet behaviour rather than prices alone.
  - **Pricing:** free and paid tiers, with a published pricing page.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PredictFolio](https://predictfolio.com)**: Tracks prediction market traders and analyses PnL with community insights.
  - **Best for:** following specific wallets over time.
  - **Pricing:** free tier advertised.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Polyvision](https://polyvisionx.com)**: Copy-trading analysis for Polymarket, focused on systematizing rather than following blindly.
  - **Best for:** evaluating whether a trader is worth copying.
  - **Pricing:** free tier and a published pricing page.
  - **Phase:** beta · **Reviewed:** Sep 2026

- **[Polymarket Analytics](https://polymarketanalytics.com/)**: Analytics dashboards over Polymarket activity.
  - **Best for:** a quick read on venue-level activity.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PolymarketDash](https://www.polymarketdash.com/)**: Dashboard view of Polymarket markets and movement.
  - **Best for:** at-a-glance monitoring.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PolyData](https://www.polydata.org/)**: Polymarket data project.
  - **Best for:** a secondary data reference.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PMWallets](https://pmwallets.com/docs)**: Polymarket trader data API: a leaderboard computed from its own Polygon ledger over REST, and every fill of the traders you follow over WebSocket or signed webhook.
  Frames carry `session` and `seq` so gaps can be replayed from `GET /v1/account/fills`; MIT SDKs for Node.js ([`pmwallets`](https://www.npmjs.com/package/pmwallets)) and Python ([`pmwallets`](https://pypi.org/project/pmwallets/)) handle reconnects and de-duplication.
  - **Best for:** bots that need a followed Polymarket trader's fills as they happen, with gap replay.
  - **Pricing:** leaderboard sample without a key, 20,000 rows a day with a free account's key; fill feed $0.01 per wallet per hour; plans $4.99 / $14.99 / $39.99 a month.
  - **Phase:** live · **Reviewed:** Oct 2026

- **[NullClear](https://nullclear.com)**: Polymarket whale copy-tax auditor, 2026 category fee calculator, and EIP-712 pre-trade slippage and fee guardrails.
  Publishes a JSON config endpoint ([`https://nullclear.com/api/poly/config`](https://nullclear.com/api/poly/config)) with Polymarket fee rates and a default policy.
  - **Best for:** auditing Polymarket whale copyability and setting pre-trade fee and slippage guardrails.
  - **Pricing:** paid passes in USDC: Starter $39 for 30 days or $99 for 90 days; Pro $99 or $249.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[ROWNDTECH](https://rowndtech.com/)**: Live air temperature for 81 airports used by weather prediction markets, a new figure every minute over REST and WebSocket.
  Each value comes in tenths with °C and °F, a spread in °C, and the day high and low with the time they were reached.
  - **Best for:** weather market bots and dashboards that need the airport temperature between official reports.
  - **Pricing:** $29, $49 and $99 a month on a published pricing page; free 3-day demo.
  - **Phase:** live · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="trading-bots--market-making"></a>

## ⚙️ Trading Bots & Market Making

Reference implementations. Read the licence and the last commit date before running anything with funds behind it.

- **[poly-maker](https://github.com/warproxxx/poly-maker)**: Open-source market making bot for Polymarket.
  - **Licence:** MIT · **Stars:** 1.5k · **Last commit:** Jul 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[polybot](https://github.com/ent0n29/polybot)**: Polymarket trading bot.
  ⚠️ No commits since Feb 2026.
  - **Licence:** MIT · **Stars:** 1.0k · **Last commit:** Feb 2026
  - **Pricing:** free, open source.
  - **Phase:** stale · **Reviewed:** Sep 2026

- **[Polymarket-bot](https://github.com/MrFadiAi/Polymarket-bot)**: Polymarket automation bot.
  - **Licence:** MIT · **Stars:** 713 · **Last commit:** Jun 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[kalshi-ai-trading-bot](https://github.com/ryanfrigo/kalshi-ai-trading-bot)**: AI-assisted trading bot for Kalshi.
  - **Licence:** MIT · **Stars:** 579 · **Last commit:** Jul 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[kalshi-trading-bot-cli](https://github.com/OctagonAI/kalshi-trading-bot-cli)**: Command-line Kalshi trading bot with deep research integration.
  - **Licence:** MIT · **Stars:** 384 · **Last commit:** Sep 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Homerun](https://github.com/braedonsaunders/homerun)**: Open-source prediction market trading platform for Polymarket and Kalshi with Python strategies, backtesting, paper and live trading, and a real-time dashboard.
  - **Licence:** AGPL-3.0 · **Stars:** 179 · **Last commit:** Aug 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[OctoBot Prediction Market](https://github.com/Drakkar-Software/OctoBot-Prediction-Market)**: Prediction market module for the OctoBot trading framework.
  - **Licence:** GPL-3.0 · **Stars:** 113 · **Last commit:** Mar 2026
  - **Pricing:** free, open source.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[kalshi-market-making](https://github.com/nikhilnd/kalshi-market-making)**: Market making reference for Kalshi.
  ⚠️ No commits since May 2023, and no licence file, so reuse rights are unclear.
  - **Stars:** 80 · **Last commit:** May 2023 · **Licence:** none declared
  - **Phase:** unmaintained · **Reviewed:** Sep 2026

- **[Manifold market-maker](https://github.com/manifoldmarkets/market-maker)**: Market making bot published by the Manifold team.
  ⚠️ No commits since Jul 2024.
  - **Licence:** MIT · **Stars:** 44 · **Last commit:** Jul 2024
  - **Phase:** unmaintained · **Reviewed:** Sep 2026

- **[manifoldbot](https://github.com/microprediction/manifoldbot)**: Manifold trading bot from the microprediction project.
  - **Licence:** MIT · **Stars:** 13 · **Last commit:** Jan 2026
  - **Phase:** stale · **Reviewed:** Sep 2026

- **[PolyPulse CLOB Scanner](https://github.com/devtino2605/polypulse-clob-scanner)**: Python CLI that ranks Polymarket liquidity-reward pools by daily reward against the smallest order that qualifies, plus a browser calculator for your share of a pool.
  - **Best for:** picking a Polymarket reward pool that fits a small market-making budget.
  - **Licence:** MIT · **Stars:** 0 · **Last commit:** Dec 2026
  - **Phase:** live · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="alerts--monitoring"></a>

## 🔔 Alerts & Monitoring

- **[PolyAlertHub](https://polyalerthub.com/)**: Real-time Polymarket alerts on fresh wallets and smart money, alongside its terminal.
  - **Pricing:** free and paid tiers.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Polyrama](https://polyrama.io/signals)**: Public live feed of whale trades, price jumps, volume spikes and basket prices that do not add up to $1, across Polymarket and Kalshi.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Dec 2026

- **[Aeon](https://github.com/aeonfun/aeon)**: Scheduled skills that monitor Polymarket and Kalshi and alert on probability shifts, running unattended on GitHub Actions.
  - **Licence:** MIT · **Stars:** 723 · **Last commit:** Sep 2026
  - **Phase:** live · **Reviewed:** Sep 2026

[↑ Back to top](#top)

---

<a name="venues-with-public-apis"></a>

## 🏛️ Venues With Public APIs

The exchanges themselves, listed where a documented public API exists.

- **[Kalshi](https://docs.kalshi.com/welcome)**: CFTC-regulated US event exchange with documented REST and WebSocket APIs.
  - **Pricing:** free API access with an account; trading fees apply.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Polymarket](https://docs.polymarket.com)**: Large crypto-settled prediction market with a documented CLOB API and public docs.
  - **Pricing:** free API access; trading fees and gas apply.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Manifold](https://docs.manifold.markets/api)**: Play-money social prediction platform with an open, well-documented API.
  - **Best for:** prototyping against a real API without capital at risk.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Metaculus](https://www.metaculus.com/)**: Forecasting platform with a long track record of scored community predictions and an API.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Limitless](https://limitless.exchange/)**: Onchain prediction market covering crypto prices, sports and world events.
  - **Pricing:** free to browse; trading fees apply.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Smarkets](https://smarkets.com)**: Low-commission prediction exchange for sports, politics and global events, with developer documentation.
  - **Pricing:** commission on winnings; API access with an account.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Futuur](https://futuur.com/)**: Prediction market running both play-money and USDC markets.
  - **Pricing:** free play-money side.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[PredictIt](https://www.predictit.org/)**: Long-running academic-affiliated political prediction market.
  - **Pricing:** free to browse; fees apply on trading.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Iowa Electronic Markets](https://iem.uiowa.edu)**: The original academic prediction market, run by the University of Iowa since 1988.
  - **Best for:** historical context and research citations.
  - **Pricing:** free.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Insight Prediction](https://insightprediction.com/)**: Prediction market covering politics, sports and current events.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Hypermind](https://www.hypermind.com)**: Forecasting platform used for corporate and institutional prediction exercises.
  - **Pricing:** not publicly listed.
  - **Phase:** live · **Reviewed:** Sep 2026

- **[Baozi](https://baozi.bet)**: Pari-mutuel prediction market protocol on Solana, with an open MCP server for agents.
  - **Pricing:** free to browse; trading in SOL.
  - **Phase:** beta · **Reviewed:** Sep 2026

- **[Seeryx](https://seeryx.com/developers)**: Non-custodial prediction market on Solana with a documented public REST and WebSocket API over its own central limit order book.
  Public endpoints need no account; trading uses Sign-In With Solana and a session key that signs orders locally. Settlement in native USDC.
  - **Best for:** bots and market makers that want a CLOB venue on Solana.
  - **Pricing:** free API access; taker fee 7% × p × (1 − p) per share, makers get 20% of it back.
  - **Phase:** beta · **Reviewed:** Oct 2026

- **[PredictAsiaX](https://docs.predictasiax.com)**: USDT-settled prediction market with documented REST and WebSocket APIs, published OpenAPI and AsyncAPI specs, and official Python ([`pax-api`](https://pypi.org/project/pax-api/)) and TypeScript ([`@predictasiax/api`](https://www.npmjs.com/package/@predictasiax/api)) clients, both MIT.
  Public data files and trader profiles need no key. `POST /v1/sandbox-keys` mints an anonymous 30-day sandbox key that trades in simulation with $10 per-order and $100 daily caps; requests authenticate with a Bearer key or an HMAC signature.
  - **Best for:** bots and agents that want a self-serve key on an Asia-focused venue.
  - **Pricing:** free API access; [taker fee](https://docs.predictasiax.com/fee-architecture) 0.08% to 0.20% of notional, highest near 50/50, with makers rebated 5% to 20% of it.
  - **Phase:** live · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="research--reading"></a>

## 📚 Research & Reading

- **[Quantified Uncertainty Research Institute](https://metaforecast.org/)**: Nonprofit researching forecasting and epistemics, and the group behind MetaForecast.
  - **Phase:** active · **Reviewed:** Sep 2026

- **[Prediction Market Analysis](https://github.com/Jon-Becker/prediction-market-analysis)**: Open analysis of prediction market behaviour with published code.
  - **Licence:** MIT · **Stars:** 3.8k · **Reviewed:** Sep 2026

- **[oracle3 working paper](https://github.com/YichengYang-Ethan/oracle3)**: Wang Transform pricing calibrated on resolved contracts, with the SSRN paper linked from the repository.
  - **Licence:** Apache-2.0 · **Reviewed:** Sep 2026

[↑ Back to top](#top)

---

<a name="related-lists"></a>

## 🔗 Related Lists

Other directories in this space. Worth reading alongside this one, since each weights the field differently.

- **[Best Prediction Market Arbitrage Scanners](https://github.com/Ong-pogs/Best-Prediction-Market-Arbitrage-Scanners)**: Scanners that surface live arbitrage opportunities across prediction markets, including Polymarket Kalshi arbitrage, with a comparison table.
- **[Awesome Prediction Market Tools](https://github.com/aarora4/Awesome-Prediction-Market-Tools)**: The broadest general directory, covering agents, analytics, dashboards, bots and more.
- **[awesome-prediction-markets](https://github.com/0xperp/awesome-prediction-markets)**: Earlier list with a protocol and research emphasis.
- **[awesome-prediction-market-analytics-tools](https://github.com/talhareltal/awesome-prediction-market-analytics-tools)**: Analytics-focused directory with per-entry review notes.

[↑ Back to top](#top)

---

## Scope

**In scope:** APIs, SDKs, MCP servers, data feeds, historical datasets, and the agent tooling built on them. Anything a developer integrates against.

**Out of scope:** general macroeconomic data APIs, generic LLM frameworks with no prediction market surface, referral links, and closed betas with no public documentation.

## A note on price gaps

Several tools here surface differences between venues pricing the same outcome. A gap measured on mid-prices is an **indicative price discrepancy**. It becomes executable only once it has been checked against live asks with size, open markets, fees and gas, and resolution equivalence between the two venues. No entry in this list is a claim that a displayed gap is a realizable profit.

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
