# Monero RPC Guide
RPC methods explained & example calls.

## When to use
RPC integration, Daemon/Wallet RPC.

## Instructions
1. Auth: Basic Auth with user/pass
2. Common calls: get_balance, transfer, get_address
3. Explain error codes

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
│  [ Copy Examples ]  [ Test Locally ]                  │
└─────────────────────────────────────────────────────────┘
```

## Authentication
```bash
# Wallet RPC with Basic Auth
curl -u username:password http://localhost:18081/json_rpc
```

## Important Wallet RPC Calls

| Method | Description |
|--------|-------------|
| get_balance | Query balance |
| get_address | All addresses |
| transfer | Send XMR |
| get_transfers | Transaction history |
| make_integrated_address | Integrated address |
| stop_wallet | Close wallet |

## Important Daemon RPC Calls

| Method | Description |
|--------|-------------|
| get_block_count | Blockchain height |
| get_block | Block details |
| get_info | Network info |
| get_tx_pool | Mempool |

## Error Codes
- `-1`: Generic Error
- `-2`: Wallet Not Found
- `-3`: Invalid Address
- `-4`: Invalid Amount
- `-5`: Insufficient Funds
