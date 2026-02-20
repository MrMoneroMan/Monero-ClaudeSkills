# Monero Dev Helper
Helps with Monero codebase, RPCs, builds.

## When to use
Code analysis, RPC examples, compile help.

## Instructions
1. Reference monero-project/monero
2. Show RPC examples (no live)
3. Suggest build commands

## Examples
**User:** get_balance RPC?
**Response:** `curl -X POST http://node:18081/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_balance"}'`

---

## Interface

```
┌─────────────────────────────────────────────────────────┐
│  ⚡ MONERO DEV HELPER                                   │
├─────────────────────────────────────────────────────────┤
│  Status: Ready for code questions                      │
│                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐     │
│  │ 📡 RPC      │ │ 🏗️ Build    │ │ 📁 Code     │     │
│  │ Reference   │ │ Commands    │ │ Analysis    │     │
│  └─────────────┘ └─────────────┘ └─────────────┘     │
│                                                         │
│  Quick Actions:                                         │
│  • /rpc-get_balance    → Query balance                │
│  • /rpc-transfer       → Send XMR                     │
│  • /build-guide       → Compile guide                  │
│  • /code-find         → Search code                    │
│                                                         │
│  [ Ask Question ]  [ Browse Docs ]                    │
└─────────────────────────────────────────────────────────┘
```

## RPC Quick Reference

| Endpoint | Port | Method |
|----------|------|--------|
| Wallet RPC | 18081 | JSON-RPC |
| Daemon RPC | 18081 | JSON-RPC |
| ZMQ | 18081 | Push |

## Codebase Links
- Source: github.com/monero-project/monero
- Docs: doc.monero.org
- RPC: www.getmonero.org/resources/developer-guides/daemon-rpc
