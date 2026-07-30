# pilot-macrofeed-mcp

A **paid MCP server** on Cloudflare Workers that exposes the macro / geopolitical /
congressional-trading data feed from the Bedrock trading bot (formerly "Pilot") as tools
other AI agents can discover and **pay per call** via [x402](https://x402.org) (USDC on Base).

It is a **read-only spinoff** — it re-implements Bedrock's data-fetching logic in
TypeScript and queries the same upstream sources (GDELT, FRED, QuiverQuant). It does not
touch, import from, or run the live trading bot.

## Tools

| Tool | Source ported from | Needs a key? | Default price |
|---|---|---|---|
| `get_macro_snapshot(country?, indicators?)` | `macro_feed.py` (FRED + regime) | No | $0.02 |
| `get_congressional_trades(ticker?, since?)` | `quiver_client.py` | **QuiverQuant** | $0.02 |
| `get_geopolitical_risk_score(region?)` | `macro_feed.py` (GDELT + regime) | No | $0.03 |

Prices, network, and facilitator are all env-driven (see `wrangler.jsonc` / `.dev.vars.example`) — nothing money-related is hardcoded.

## Architecture

- **Cloudflare Agents** `McpAgent` (a Durable Object) hosts the MCP server.
- **`withX402` + `paidTool`** (from `agents/x402`) gate each tool with a USDC charge.
- In-memory caches on the DO instance mirror the Python caches (FRED 6h, GDELT 30m,
  Quiver per-call) so we don't hammer the free upstreams.
- `.well-known/x402` and `.well-known/agent-card` are served for broader discovery.

## Status

**Deployed and live.** ~750 lines of TypeScript, `tsc --noEmit` passes. Running as
a Cloudflare Worker on its own custom domain, serving `/.well-known/x402` and
`/.well-known/agent-card` for discovery, with the PAYTO wallet configured. The x402
network is still **base-sepolia (testnet)** — no mainnet settlement and no Bazaar
listing yet, so it is live and callable but not yet earning real USDC. This is the
first of the three MCP servers to go live.

Note the naming: this ports data logic from the trading bot formerly called Pilot,
which is now **Bedrock**. The worker name still says `pilot-macrofeed`.

## Setup

```bash
npm install
npm run typecheck
```

### Configure (you do these — the agent never handles your keys or funds)

1. Edit `PAYTO_ADDRESS` in `wrangler.jsonc` to your receiving wallet.
2. Set the QuiverQuant secret:
   ```bash
   wrangler secret put QUIVER_API_KEY
   # optional:
   wrangler secret put FRED_API_KEY
   ```
3. Local dev: copy `.dev.vars.example` → `.dev.vars` and fill it in (never commit it).

## Test it for $0 (Base Sepolia)

The default config points at Base Sepolia + the public test facilitator, so the whole
payment loop runs on **test money**.

```bash
npm run dev            # or: npm run deploy

export WORKER_URL="http://localhost:8787"          # or your workers.dev URL
export TEST_WALLET_PRIVATE_KEY="0x..."             # a THROWAWAY test wallet
export X402_NETWORK="base-sepolia"
npm run self-test
```

Fund the test wallet from the [Circle faucet](https://faucet.circle.com) (test USDC) plus
a little Base Sepolia ETH for gas. The script lists the tools, then runs
402 → pay → retry → receive for each and prints the full cycle.

## Going live + getting listed on Bazaar (you run the payment step)

1. Switch to mainnet in `wrangler.jsonc`:
   ```jsonc
   "X402_NETWORK": "base",
   "X402_FACILITATOR_URL": "https://api.cdp.coinbase.com/platform/v2/x402"
   ```
   (The CDP facilitator needs your CDP API credentials — set per Coinbase CDP docs.)
2. `npm run deploy`.
3. Make **one real, tiny mainnet call** with a funded wallet (rerun the self-test with
   `X402_NETWORK=base` and a mainnet key). **Settlement on mainnet — not just verify — is
   what triggers CDP Bazaar indexing.**
4. Confirm the listing (no key needed):
   ```bash
   curl "https://api.cdp.coinbase.com/platform/v2/x402/discovery/resources" | grep pilot-macrofeed
   # or the semantic search endpoint: .../v2/x402/discovery/search
   ```
5. If it doesn't appear shortly after a settled mainnet payment, re-check the discovery
   metadata (malformed schema, or the known facilitator header gotcha — x402 issue #2112)
   before assuming failure.

## Notes / caveats

- **QuiverQuant rate limits:** the client caps returned trades and relies on Quiver's
  hourly-fresh data; heavy traffic to `get_congressional_trades` may hit Quiver's plan
  limits (429). Consider a paid Quiver tier if call volume grows.
- **FRED / GDELT** need no keys and are cached; they're the cheap tools.
- Data is informational, **not investment advice** — tool outputs say so explicitly.

## Next steps

Now live on testnet; the remaining work is the path to real revenue.

1. **Run the self-test against the live worker** to confirm the deployed
   `/.well-known/x402` discovery and each paid tool round-trip end to end.
2. **Flip to mainnet and settle once.** Switch `X402_NETWORK` to `base` and make one
   tiny mainnet settlement — that (not testnet verify) is what triggers CDP Bazaar
   indexing and makes the service discoverable + earning.
3. **Settle the `pilot-` name before the Bazaar listing bakes it in.** The worker
   name still says `pilot`; the bot it was named after is now Bedrock. Renaming
   after a public listing is far more annoying than now.
4. **Verify the ported logic still matches Bedrock's.** This re-implements
   `macro_feed.py` and `quiver_client.py` in TypeScript; the two can drift silently
   since nothing tests them against each other. A parity check on a known date range
   would catch that.
5. **Confirm the QuiverQuant plan** covers expected call volume — it's the only tool
   here that needs a paid key, and the free tiers (FRED, GDELT) carry the other two.

---

_Source code is private. This repository is a public write-up of what the project does, how it's built, and the decisions behind it — not the implementation._
