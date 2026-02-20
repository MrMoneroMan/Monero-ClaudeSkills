# Monero Dev Helper
Hilft bei Monero-Codebase, RPCs, Builds.

## When to use
Code-Analyse, RPC-Beispiele, Compile-Help.

## Instructions
1. monero-project/monero referenzieren
2. RPCs mit Beispielen (kein Live)
3. Build-Commands vorschlagen

## Examples
**User:** get_balance RPC?
**Response:** `curl -X POST http://node:18081/json_rpc -d '{"jsonrpc":"2.0","id":"0","method":"get_balance"}'`

---

## Interface

```
┌─────────────────────────────────────────────────────────┐
│  ⚡ MONERO DEV HELPER                                   │
├─────────────────────────────────────────────────────────┤
│  Status: Bereit für Code-Fragen                        │
│                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐     │
│  │ 📡 RPC      │ │ 🏗️ Build    │ │ 📁 Code     │     │
│  │ Reference   │ │ Commands    │ │ Analysis    │     │
│  └─────────────┘ └─────────────┘ └─────────────┘     │
│                                                         │
│  Quick Actions:                                         │
│  • /rpc-get_balance    → Balance abfragen             │
│  • /rpc-transfer       → XMR senden                   │
│  • /build-guide       → Compile Anleitung            │
│  • /code-find         → Code durchsuchen              │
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
