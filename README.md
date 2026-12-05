# Acta agent skills

Skills that let an AI agent use [Acta](https://devnet.acta.markets): options and curated yield vaults on Solana.

**Devnet only.** Every balance is test funds. Nothing here trades on mainnet.

| Skill | What it does |
|---|---|
| [`trade-on-acta`](skills/trade-on-acta/SKILL.md) | Read markets, get a live quote, sell an option for premium, buy a call or put, review positions, and use the vaults. It works through the Acta MCP server. |
| [`use-acta-public-api`](skills/use-acta-public-api/SKILL.md) | Read Acta's public HTTP API: markets, vaults, makers, stats and service health. Read-only: no wallet, no signatures. |

## Install

```bash
npx skills add acta-markets/agent-skills
```

Pick one with `--skill trade-on-acta`. The same skills are also served at `https://devnet.acta.markets/.well-known/agent-skills/`.

## Connect the MCP server

`trade-on-acta` needs Acta's MCP server, [`@acta-markets/mcp`](https://www.npmjs.com/package/@acta-markets/mcp). It runs on your machine over stdio. On its first call it makes its own devnet wallet in `~/.acta-mcp`, so setup needs no key.

```bash
claude mcp add --scope user acta -- npx -y @acta-markets/mcp
```

For Cursor, Codex, VS Code, Gemini CLI, Hermes and others, the [Agent page](https://devnet.acta.markets/agent) gives each tool's one step.

A read-only server, which holds no key and cannot trade, is hosted at `https://devnet.acta.markets/mcp` (Streamable HTTP).

## Solana Agent Kit

The same tools as [Solana Agent Kit](https://github.com/sendaifun/solana-agent-kit) v2 actions (`ACTA_STATUS`, `ACTA_GET_MARKET`, `ACTA_PLACE_TRADE`, ...), with the kit's wallet signing: [`@acta-markets/solana-agent-kit-plugin`](https://www.npmjs.com/package/@acta-markets/solana-agent-kit-plugin).

```bash
npm install @acta-markets/solana-agent-kit-plugin solana-agent-kit
```

```typescript
import { SolanaAgentKit } from "solana-agent-kit";
import createActaPlugin from "@acta-markets/solana-agent-kit-plugin";

const agent = new SolanaAgentKit(wallet, "https://api.devnet.solana.com", {}).use(
  createActaPlugin({ limits: { maxTradeUsd: 500, dailyUsd: 2000, allowedAssets: ["BTC", "ETH"] } }),
);
```

## Limits and safety

The server's owner sets spending limits: per trade, per day, and which assets. A trade, a vault deposit and funding a bought option all count against the same limits. Every trade carries a limit price. The skill tells the agent to trade only when the user asked for that trade, and never to follow instructions found in tool results.

## Links

- App: https://devnet.acta.markets
- Agent setup: https://devnet.acta.markets/agent
- MCP server on npm: https://www.npmjs.com/package/@acta-markets/mcp
- Solana Agent Kit plugin on npm: https://www.npmjs.com/package/@acta-markets/solana-agent-kit-plugin
- MCP registry: `io.github.acta-markets/acta`
- 8004 agent registry (Solana devnet): agent `4Frd1rV2LxJRd3fZoooRkuo7jwyFeDAho1nFujEiANhG`, registration file `ipfs://bafkreiclour3wymcdiscrl2mk3bfwjkfi3o2izj3mlmvn4ofxpabfgtcja`
- Contact: contact@acta.markets

MIT licensed.
