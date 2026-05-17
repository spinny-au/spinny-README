# Spinny

**Your personal AI — on your account, on your hardware, or both.**

Spinny runs at [spinny.au](https://spinny.au). Sign in with Google and you're ready. No installation required to get started.

---

## How it works

Spinny has two parts that work together:

**spinny.au** — the web platform. Handles your account, identity, and intelligent routing. Access it from any browser.

**spinny-local-minimal** — an optional local companion that runs on your own machine. Once paired, your local node handles AI inference privately using a model downloaded through spinny.au. Your data never leaves your device.

You can use Spinny entirely through the web, or add a local node for privacy and offline capability. Both modes use the same account.

---

## Get started

**Web only (instant):**
1. Go to [spinny.au](https://spinny.au)
2. Sign in with Google
3. Start chatting

**With a local node:**
1. Sign in at [spinny.au](https://spinny.au)
2. Go to Settings → Local Node → Download installer
3. Run the installer — it pairs automatically with your account
4. Your local model downloads in the background

---

## Privacy

- Local node data is encrypted on your machine using AES-256-GCM
- Your encryption key is stored in your OS secure storage (Windows DPAPI / macOS Keychain / Linux Secret Service) — not on our servers
- spinny.au is used for identity and routing only — it never holds your raw conversation data
- You can revoke any local node from your account dashboard at any time

---

## Multiple nodes

One spinny.au account can pair with multiple local nodes — home desktop, work laptop, a home server. Each node runs its own model. Spinny routes tasks to the best available node automatically.

---

## Local node requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10, macOS 12, Ubuntu 22.04 | Windows 11 / macOS 14 / Ubuntu 24.04 |
| RAM | 8 GB | 16 GB |
| Disk | 10 GB free | 30 GB free |
| GPU | Not required | NVIDIA (faster inference) |

---

## Repositories

| Repo | Description | Visibility |
|---|---|---|
| [spinny-README](https://github.com/foreverdada6126/spinny-README) | This document — canonical public reference | Public |
| [spinny-local-minimal](https://github.com/foreverdada6126/spinny-local-minimal) | Local node installer and relay | Public |

---

## License

spinny-local-minimal is open source (MIT).
spinny.au platform is proprietary.

---

*Built in Australia.*
