# Monero RPC Guide
RPC-Methoden erklärt & Beispiel-Calls.

## When to use
RPC-Integration, Daemon/Wallet RPC.

## Instructions
1. Auth: Basic Auth mit User/Pass
2. Häufige Calls: get_balance, transfer, get_address
3. Error-Codes erklären

## Examples
**User:** transfer RPC?
**Response:** `{"method":"transfer","params":{"destinations":[{"amount":1000000000,"address":"..."}],"account_index":0}}`

---

## Interface

```
┌─────────────────────────────────────────────────────────┐
│  📡 MONERO RPC GUIDE                                   │
├─────────────────────────────────────────────────────────┤
│  Port: 18081 (Wallet) / 18081 (Daemon)                │
│                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐     │
│  │ 💰 Wallet   │ │ 🔗 Daemon   │ │ 🔐 Auth    │     │
│  │ RPC         │ │ RPC         │ │ Setup      │     │
│  └─────────────┘ └─────────────┘ └─────────────┘     │
│                                                         │
│  Quick Actions:                                         │
│  • /balance       → get_balance                       │
│  • /send          → transfer                          │
│  • /address       → get_address                       │
│  • /transfers     → get_transfers                     │
│                                                         │
│  [ Copy Examples ]  [ Test locally ]                  │
└─────────────────────────────────────────────────────────┘
```

## Authentication
```bash
# Wallet RPC mit Basic Auth
curl -u username:password http://localhost:18081/json_rpc
```

## Wichtigste Wallet RPC Calls

| Method | Beschreibung |
|--------|--------------|
| get_balance | Kontostand abfragen |
| get_address | Alle Adressen |
| transfer | XMR senden |
| get_transfers | Transaktionshistorie |
| make_integrated_address | Integrierte Adresse |
| stop_wallet | Wallet schließen |

## Wichtigste Daemon RPC Calls

| Method | Beschreibung |
|--------|--------------|
| get_block_count | Blockchain-Höhe |
| get_block | Block-Details |
| get_info | Netzwerk-Info |
| get_tx_pool | Mempool |

## Error Codes
- `-1`: Generic Error
- `-2`: Wallet Not Found
- `-3`: Invalid Address
- `-4`: Invalid Amount
- `-5`: Insufficient Funds
