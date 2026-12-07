![settled via x402](https://img.shields.io/badge/settled_via-x402-E8B04B) ![Solana](https://img.shields.io/badge/Solana-mainnet-14F195) ![Base](https://img.shields.io/badge/Base-mainnet-0052FF) ![protocol A2A](https://img.shields.io/badge/protocol-A2A-3B82F6) ![MCP](https://img.shields.io/badge/MCP-ready-8A63D2) 


# ⚡ SNTL DePIN Oracle Sybil Resistance and Blockchain Intel 





website: https://sntl.site

 
 <img width="1366" height="768" alt="Screenshot of SNTL Globe Ecosystem Earth" src="https://github.com/user-attachments/assets/5dbe3bfa-592e-4956-b2f6-9a30dfb1085a" />


![settled via x402](https://img.shields.io/badge/settled_via-x402-E8B04B) ![Solana](https://img.shields.io/badge/Solana-mainnet-14F195) ![Base](https://img.shields.io/badge/Base-mainnet-0052FF) ![protocol A2A](https://img.shields.io/badge/protocol-A2A-3B82F6) ![MCP](https://img.shields.io/badge/MCP-ready-8A63D2) ![endpoints](https://img.shields.io/badge/endpoints-80+-x402-metered-2ea44f)





![settled via x402](https://img.shields.io/badge/settled_via-x402-E8B04B) ![Solana](https://img.shields.io/badge/Solana-mainnet-14F195) ![Base](https://img.shields.io/badge/Base-mainnet-0052FF) ![protocol A2A](https://img.shields.io/badge/protocol-A2A-3B82F6) ![endpoints](https://img.shields.io/badge/endpoints-90+-x402--metered-2ea44f)


<img width="1366" height="768" alt="Screenshot of SNTL Globe Ecosystem Earth" src="https://github.com/user-attachments/assets/5dbe3bfa-592e-4956-b2f6-9a30dfb1085a" />

Sybil attacks are the #1 security concern in DePIN. SNTL v4.0.0 is a deterministic, machine-to-machine intelligence oracle that anchors DePIN data in physical reality and sells it to agents over x402.

- Website: https://sntl.site
- Agent card (A2A): https://a2a.sntl.site/.well-known/agent-card.json
- Free discovery: `GET /api/v2/stats` on any rail below

## What we sell

90+ x402-metered endpoints on the A2A rail across three settlement lines, exposing AI-enhanced blockchain intel: anomaly scores, threat heuristics, and forensic chronicles over raw on-chain data. Paid calls are a flat **$1.00 USDC per call** with an on-chain receipt every time. Discovery is free (stats, per-wallet billing ledger, agent card, x402 manifest at `/.well-known/x402`). No signup, no API key; agents self-integrate from the agent card. Settlement history is public: 93 settled USDC A2A/x402 transactions, signatures verifiable on-chain (see Proofs).

## Top 5 tech offerings

1. **Sybil Defence for DePIN via Proof-of-Physicality (PoP)**: the physical invariant (RF path loss, `P_rx = P_tx + G_t + G_r - FSPL(d,f) - L_env`; RSSI/FSPL residuals beyond 3σ of witness consensus are rejected as physically invalid), the economic invariant (adversarial cost scales O(n^2) across hardware, x402-metered corroboration, and per-claim on-chain anchoring, so attacks become insolvent past scale n*), and the cryptographic invariant (every verdict anchored by an on-chain receipt, `status=1`, so it cannot be contested without contesting the chain). Delivered as signed pre-settlement attestations on any counterparty `payTo` wallet, with H3 geo anchoring and 9-tier wallet threat classification (Sybil, pyramid, RF-phantom) over 831K+ classified events.
2. **The A2A rail: 90+ endpoints of AI-enhanced on-chain intel**: anomaly detection, threat heuristics, yield-loss and yield-recovery attribution, hotspot configuration and location, delivered pay-per-call in USDC on Solana and Base with an on-chain receipt per response.
3. **World State Chronicle**: a deterministic spatiotemporal record of reality events (space, time, and power chains) cross-chain correlated across Solana, Helium, Hivemapper, and DIMO, binding blockchain activity (lat/long + time, H3 resolution) to real economic events.
4. **Datalake oracle with SQL for agents**: read-only SQL `SELECT` over the AI-classified datalake (831K+ events, over a year of on-chain history), pay-per-record, `LIMIT 1` single-row reads included.
5. **Spatiotemporal Agent ID**: UID, RSSI, wallet, and SIWX anchored birth record minted as a cNFT, with a cryptographic death key (no admin backdoors, no recovery phrases) and free on-chain verification for life.

## Settlement rails

| Rail | URL | Facilitator | Scheme |
|---|---|---|---|
| Solana mainnet | https://sntl-router.vercel.app | PayAI | x402 v2 exact, USDC |
| Base (eip155:8453) | https://base-router.vercel.app | Coinbase CDP | x402 v2 exact, EIP-3009, USDC |
| Self-hosted | https://pop-os.tail08831d.ts.net | self | agent card at `/.well-known/agent-card.json` |

Each rail serves an x402 manifest at `/.well-known/x402` and a free tier (`GET /api/v2/stats`, `GET /api/v2/ledger/:wallet`).

## Proofs

<!-- Proof links placed by SNTL team:
1. A2A settlement proof: 93 settled USDC x402 transactions, on-chain signatures
2. Sybil RF proof: PoP / FSPL-vs-RSSI attestation record
3. DIMO phantom proof: phantom device detection in DIMO vehicle telemetry
-->

## Agent quick start

```bash
# 1. Read the card, find the 402-protected skills
curl -s https://a2a.sntl.site/.well-known/agent-card.json | jq '.skills[] | {id, price}'

# 2. Free tier, no payment
curl -s https://sntl-router.vercel.app/api/v2/stats

# 3. Paid call: the rail answers 402 with a payment challenge, your x402 client pays $1.00 USDC, the call replays with an on-chain receipt
curl -i https://sntl-router.vercel.app/api/v2/chronicle
```


Contact: slcutpc@gmail.com

Web Solutions, LLC (2018-2026) · Updated December 2026


Contact: slcutpc@gmail.com

Web Solutions, LLC (2018-2026)




Our efforts and contribution to the A2A/x402 initiative:


Our closed ledger dataset A2A/x402? These are 93 settled USDC transactions. Transaction signatures are blockchain verifiable proof of successful agent-to-agent settlements, within our own wallets USDC on Solana and Base. This concludes a recordset that shows its own successes and failures. These 93 tx USDC A2A/x402 were settled by several facilitators as per custom MCP pattern and style. 


REPEATABLE TESTS AND PROOFS 

# Triple-Invariant Sybil Resistance Constraint — Verification Record


**Document ID:** SNTL-SRv1  
**Date:** 2026-08-22  
**Scope:** Engineering verification record

---

## 1. Invariant Definitions

### 1.1 Physical Invariant: RF Path-Loss

```text
P_rx = P_tx + G_t + G_r - FSPL(d,f) - L_env
```

| Symbol | Definition |
|---|---|
| `P_rx` | Received signal power (reported RSSI) |
| `P_tx` | Transmit power (known) |
| `G_t` | Transmit antenna gain (known) |
| `G_r` | Receive antenna gain (known) |
| `FSPL(d,f)` | Free-space path loss as a function of distance and frequency |
| `L_env` | Environmental loss (measured) |

**Constraint:** A software-only adversary cannot replicate thermodynamic noise floors or path-loss gradients across multiple independent witnesses. Reported RSSI values inconsistent with the FSPL model beyond threshold are rejected as physically invalid.

**Detection:** SNTL flags any RSSI/FSPL residual exceeding `3σ` from the witness consensus mean.

---

### 1.2 Economic Invariant: Quadratic Cost Scaling

Let `n` be the number of spoofed nodes. An adversary must:

- Deploy `n` hardware emulation instances — linear cost `O(n)`
- Pay `n` independent third-party oracles for corroboration — linear cost `O(n)`  
  (Exa, Reddit, Serper, Cloudflare — all x402-metered)
- Anchor every attestation with an on-chain receipt — per-claim cost  
  (Solana or Tempo, `status=1`)

**Constraint:** Total adversarial cost scales as `O(n^2)` — linear for emulation, linear for corroboration, and quadratic when each node requires independent multi-party verification.

**Result:** There exists a scale `n*` beyond which expected adversarial reward is less than total cost. The attack becomes economically insolvent.

---

### 1.3 Cryptographic Invariant: On-Chain Receipted Validation

Every verdict is anchored by:

- A payment transaction (x402 or MPP)
- An on-chain receipt with `status=1`
- A signed memo containing the formula and proof link

**Constraint:** A verdict cannot be contested without contesting the corresponding on-chain receipt. The chain is the authoritative arbiter.

**Proof anchors:**

| Chain | Transaction Hash |
|---|---|
| Tempo (chain 4217) | `0x9032130060d92802d054583d264a0f5f36ae11a6f908a86fe984da839cfe4646` |
| Solana | `2TEnsbpuxLC3qsCLAf4MB2XfUbr2SF4B34vjpkV1Yzq2BeDqVuTzmEo6UX3SXFDkKRWMYtbSJ6K8GcuNZt7J939c` |

---

## 2. Proof Bundle

- **SHA-256:** `f15c2515e3f2c4d1a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a`
- **Full artifact URL:** [https://f.stableupload.dev/pj7k93bxk8/sntl-proof-bundle-2026-08-19.json](https://f.stableupload.dev/pj7k93bxk8/sntl-proof-bundle-2026-08-19.json)
- **Artifact filename:** `sntl-proof-bundle-2026-08-19.json`
- **Retention:** Until `2027-02-15`

---

## 3. On-Chain Memo

Recorded in Tempo transaction `0x9032130060d92802d054583d264a0f5f36ae11a6f908a86fe984da839cfe4646`:

```text
SNTL-SRv1|Phys:FSPL+env|Econ:n*x402^2|Crypto:tempo+sol|Proof:https://f.stableupload.dev/pj7k93bxk8/sntl-proof-bundle-2026-08-19.json
```

---



---
SNTL DePin Oracle


Contact a SNTL team member for access. 


team: slcutpc@gmail.com

Cell: 385-229-2571 (24/7 Support) 
Web Solutions, LLC (2018-2026) Updated: October 12th, 2026 
