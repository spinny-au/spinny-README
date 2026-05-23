# Spinny

**Your personal AI — on your account, on your hardware, or both.**

Spinny runs at [spinny.au](https://spinny.au). Sign in with Google and you're ready. No installation required to get started.

Follow us on X: [@spinny_au](https://x.com/spinny_au/)

---

## How it works

Spinny has two parts that work together:

**spinny.au** — the web platform. Handles your account, identity, and intelligent routing. Access it from any browser.

**spinny-local-minimal** — an optional local companion that runs on your own machine. Once paired, your local node handles AI inference privately using a model downloaded through Ollama. Your data never leaves your device.

You can use Spinny entirely through the web, or add a local node for privacy and offline capability. Both modes use the same account.

---

## Install the local node

### macOS / Linux

```bash
curl -fsSL https://spinny.au/install.sh | sh
```

### Windows

```powershell
irm https://spinny.au/install.ps1 | iex
```

### Manual (any platform with Node.js 18+)

```bash
npx spinny-local-minimal
```

After install, run `spinny pairme2` to pair with your spinny.au account.

---

## Uninstall

### macOS / Linux

```bash
spinny uninstall
```

Or manually:

```bash
rm -rf ~/.spinny-local
# Remove the spinny binary from wherever it was installed (e.g. /usr/local/bin/spinny)
```

### Windows

```powershell
spinny uninstall
```

Or manually: remove `%APPDATA%\spinny-local` and delete the `spinny` shortcut from your Start menu.

---

## Get started

**Web only (instant):**
1. Go to [spinny.au](https://spinny.au)
2. Sign in with Google
3. Start chatting

**With a local node:**
1. Sign in at [spinny.au](https://spinny.au)
2. Install the local node (see above)
3. Run `spinny pairme2` — opens a browser to complete pairing
4. Your local model downloads in the background via Ollama

---

## Chat commands

Type these directly in the chat input:

| Command | What it does |
|---|---|
| `/hinodes` | Pings all connected nodes — each replies with a hello |
| `/hibrains` | Pings all brain tiers (LOCAL · CORE · GURU · FENRIR) simultaneously |
| `/listnodes` | Shows all connected nodes, their models, and Ollama status |
| `/brains` | Shows all brain tiers and their configured provider/model |
| `/speedtestnodes <question>` | Sends your question to **all nodes at once** — each node replies in its own bubble with a live elapsed timer |
| `/speedtestbrains <question>` | Sends your question to **all brain tiers at once** — streams each response in parallel |
| `/speedtestall <question>` | Sends to **every node AND every brain tier simultaneously** — full cluster race |

**Examples:**
```
/speedtestnodes what is the capital of France?
/speedtestbrains explain quantum entanglement simply
/speedtestall write a haiku about distributed systems
```

---

## Privacy

- Local node state is encrypted at rest using AES-256-GCM, key derived from your node's Ed25519 identity key
- Your encryption key never leaves your machine
- spinny.au is used for identity and relay routing only — it never holds your raw conversation data
- Every node → server request is signed with Ed25519 and includes replay protection (nonce + 5-minute window)
- Nodes run periodic self-attestation and report tamper detection to your portal
- You can revoke any local node from your account dashboard at any time

---

## Multiple nodes

One spinny.au account can pair with multiple local nodes — home desktop, work laptop, a home server. Each node runs its own model. Spinny routes tasks to the best available node automatically.

Use `/speedtestall <question>` to race all your nodes and brains simultaneously and see which responds first.

---

## Local node requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10, macOS 12, Ubuntu 22.04 | Windows 11 / macOS 14 / Ubuntu 24.04 |
| RAM | 8 GB | 16 GB |
| Disk | 10 GB free | 30 GB free |
| GPU | Not required | NVIDIA (faster inference) |
| Node.js | 18+ | 20+ |

---

## Security

Spinny nodes include a mutual integrity layer:

- **Tamper-evident audit log** — append-only SHA-256 chain on each node, verifiable from your portal
- **Egress allowlist** — nodes only phone home to pre-approved hosts; violations are logged
- **Self-attestation** — nodes hash their own files and report any drift to your portal
- **4-tier self-healing recovery** — surgical file restore → soft reset → full reinstall → factory reset

---

## Repositories

| Repo | Description | Visibility |
|---|---|---|
| [spinny-README](https://github.com/spinny-au/spinny-README) | This document — canonical public reference | Public |
| [spinny-local-minimal](https://github.com/spinny-au/spinny-local-minimal) | Local node installer and relay | Public |

---

## License

spinny-local-minimal is open source (MIT).
spinny.au platform is proprietary.

---

*Built in Australia. Follow [@spinny_au](https://x.com/spinny_au/) on X.*
