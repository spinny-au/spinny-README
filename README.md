# Spinny — Self-Hosted AI OS

**Your own AI. On your own hardware. No cloud, no subscriptions, no data leaving your machine.**

Spinny is an AI operating system you install once and own forever. It runs local models via Ollama, plugs in cloud APIs with your own keys, and ships with live blockchain intelligence out of the box.

[**→ Try the live demo**](https://spinny-au.vercel.app) · [**Install in 60 seconds**](#install)

---

## What makes it different

| | ChatGPT / Claude.ai | Spinny |
|---|---|---|
| Your data | Sent to OpenAI/Anthropic | Never leaves your machine |
| Cost | $20–200/month | One-time hardware |
| Model choice | Locked to their model | Ollama + any cloud API |
| Blockchain data | None | Live ETH, BTC, DeFi, wallets |
| Runs offline | No | Yes |

---

## Live blockchain intelligence

Ask Spinny anything on-chain — it fetches real data, not training-set memory:

```
"What's the ETH gas price right now?"
"Show me the best DeFi yields over 10% APY"
"Screen this wallet for risk: 0x..."
"What's Bitcoin's current price?"
"Top DeFi protocols by TVL"
"Is this contract safe to interact with?"
```

Supports **20+ chains** including Ethereum, Polygon, BSC, Arbitrum, Optimism, Avalanche, Base, Bitcoin, Solana, and more.

Powered by public RPCs (no API keys needed to start) with optional upgrades to private nodes.

---

## Core capabilities

- **Multi-model AI** — Ollama (local, private) + OpenAI, Anthropic, xAI, Google (BYOK)
- **Live blockchain data** — gas, prices, balances, DeFi yields, NFT floors, wallet forensics
- **Code & Git agents** — write code, manage repos, run shell commands
- **Persistent memory** — Spinny remembers things about you across sessions
- **Multi-agent** — Claude, Gemini, and Codex collaborate on the same codebase
- **Web UI** — clean chat interface, no terminal required for daily use

---

## Install

> Requires: Ubuntu 22.04+ · 8 GB RAM minimum · 20 GB disk

```bash
curl -fsSL https://raw.githubusercontent.com/foreverDaDa/spinny/main/setup.sh | bash
```

That's it. The installer:
1. Installs Docker, Ollama, and dependencies
2. Pulls a default local model
3. Starts Spinny on port 8080
4. Generates your admin token

Open `http://localhost:8080` and start chatting.

---

## Configuration

All config lives in `~/.spinny/.env`. Key variables:

```bash
# Use your own cloud API keys (optional — local models work without these)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
XAI_API_KEY=xai-...

# Blockchain RPC (public endpoints work by default, private = faster)
ETH_RPC_URL=https://your-node.example.com
```

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                  Spinny Home                     │
│  FastAPI backend · React UI · Tool loop          │
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │  Models  │  │  Tools   │  │  Blockchain   │  │
│  │  Ollama  │  │  Git     │  │  20+ chains   │  │
│  │  OpenAI  │  │  Shell   │  │  DeFi/NFT     │  │
│  │  Claude  │  │  Memory  │  │  Forensics    │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## Sub-repositories

Spinny is modular. Core intelligence packages:

| Repo | Purpose |
|------|---------|
| `spinny-chain-adapters` | Multi-chain RPC adapter (20 chains) |
| `spinny-token-analyzer` | Token prices, trending, search |
| `spinny-defi-intelligence` | DeFi protocols, yield pools, TVL |
| `spinny-onchain-forensics` | Wallet risk screening, hop tracing |
| `spinny-mev-shield` | MEV/sandwich detection, safe RPCs |
| `spinny-orchestration` | Multi-agent task orchestration |
| `spinny-soul` | Personality, memory, long-term context |
| `spinny-byok` | Bring-your-own-key vault |

---

## Self-hosting on a VPS

Spinny runs fine on a $5–20/month VPS (4 GB RAM for cloud-only, 8+ GB for local models).

```bash
ssh user@your-vps
curl -fsSL https://raw.githubusercontent.com/foreverDaDa/spinny/main/setup.sh | bash
```

Then point your domain or use the IP directly. Firewall: open port 8080 (or put Nginx in front).

---

## Requirements

- **OS**: Ubuntu 22.04 / 24.04 (Debian 12 also works)
- **RAM**: 8 GB minimum (16 GB recommended for local 7B models)
- **Disk**: 20 GB minimum (50 GB+ for multiple models)
- **CPU**: Any x86-64; GPU optional but accelerates local inference

---

## License

MIT for the core platform. Blockchain intelligence packages are open source.

---

## Contributing

Issues and PRs welcome. For major features, open an issue first to align on direction.

---

*Built by humans and their AI collaborators.*
