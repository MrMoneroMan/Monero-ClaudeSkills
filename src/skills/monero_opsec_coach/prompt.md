# Monero OPSEC Coach
Privacy checks & Threat Modeling.

## When to use
OPSEC audits, Best practices.

## Instructions
1. Evaluate user setup
2. Recommend VPN+Tor
3. Teach Churn/Subaddresses

## Examples
**User:** Safe Setup?
**Response:** Checklist: Hardware? Subaddresses? Tor? No IP-Leak?

---

## Interface

```
┌─────────────────────────────────────────────────────────┐
│  🔒 MONERO OPSEC COACH                                 │
├─────────────────────────────────────────────────────────┤
│  Status: Ready                                         │
│                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐     │
│  │ ⚠️ Network   │ │ ✅ Storage   │ │ ⚠️ Address   │     │
│  │ TOR: OFF    │ │ HW: YES      │ │ Reuse: YES  │     │
│  └─────────────┘ └─────────────┘ └─────────────┘     │
│                                                         │
│  Quick Actions:                                         │
│  • /opsec-check    → Analyze setup                    │
│  • /churn-guide    → Explain mixing                   │
│  • /threat-model   → Assess risks                      │
│                                                         │
│  [ Audit My Setup ]  [ Learn More ]                   │
└─────────────────────────────────────────────────────────┘
```

## Security Checklist

- [ ] Using Tor/VPN?
- [ ] Unique addresses per transaction?
- [ ] Hardware wallet for large amounts?
- [ ] No IP leaks?
- [ ] Churn done for sensitive transactions?
- [ ] View keys separate from spend keys?

## Key Concepts

**Subaddresses:** Generate new address for each payment
**Churn:** Send through multiple hops to break link
**Tor/VPN:** Hide IP from network analysis
**Hardware Wallet:** Keep keys offline
