![settled via x402](https://img.shields.io/badge/settled_via-x402-E8B04B) ![Solana](https://img.shields.io/badge/Solana-mainnet-14F195) ![Base](https://img.shields.io/badge/Base-mainnet-0052FF) ![protocol A2A](https://img.shields.io/badge/protocol-A2A-3B82F6) 


# ⚡ SNTL DePIN 

website: https://sntl.site

 
 
<img width="1366" height="768" alt="Screenshot of SNTL Globe Ecosystem Earth" src="https://github.com/user-attachments/assets/5dbe3bfa-592e-4956-b2f6-9a30dfb1085a" />

v4.0.0 is a deterministic, machine-to-machine intelligence oracle that anchors DePIN data in physical reality and sells it to agents over x402.



## What we sell

90+ x402-metered endpoints on the A2A rail across three settlement lines, exposing AI-enhanced blockchain intel: anomaly scores, threat heuristics, and forensic chronicles over raw on-chain data. Paid calls are a flat **$1.00 USDC per call** with an on-chain receipt every time. Discovery is free (stats, per-wallet billing ledger, agent card, x402 manifest at `/.well-known/x402`). No signup, no API key; agents self-integrate from the agent card. Settlement history is public: 93 settled USDC A2A/x402 transactions, signatures verifiable on-chain (see Proofs).


## Top 5 tech offerings


1. **The A2A rail: 90+ endpoints of AI-enhanced on-chain intel**: anomaly detection, threat heuristics, yield-loss and yield-recovery attribution, hotspot configuration and location, delivered pay-per-call in USDC on Solana and Base with an on-chain receipt per response. XRPL rails  exist. 

2. **Spatiotemporal Agent ID**: UID, RSSI, wallet, and SIWX anchored minted as a cNFT (no admin backdoors, no recovery phrases) and free on-chain verification for life.

3. **World State Chronicle**: a deterministic spatiotemporal record of reality and events (space, time, and power chains) cross-chain correlated across Solana, Helium, Hivemapper, and DIMO, binding blockchain activity (lat/long + time, H3 resolution) to real economic events.

4. **Datalake oracle with SQL for agents**: read-only SQL `SELECT` over the AI-classified datalake (5M+ events, over a year of on-chain history), pay-per-record, `LIMIT 1` single-row reads included.

5. **Sybil Defence for DePIN via Proof-of-Physicality (PoP)**: the physical invariant (RF path loss, `P_rx = P_tx + G_t + G_r - FSPL(d,f) - L_env`; RSSI/FSPL residuals beyond 3σ of witness consensus are rejected as physically invalid), the economic invariant (adversarial cost scales O(n^2) across hardware, x402-metered corroboration, and per-claim on-chain anchoring, so attacks become insolvent past scale n*), and the cryptographic invariant (every verdict anchored by an on-chain receipt, `status=1`, so it cannot be contested without contesting the chain). Delivered as signed pre-settlement attestations on any counterparty `payTo` wallet, with H3 geo anchoring and 9-tier wallet threat classification (Sybil, pyramid, RF-phantom) over 5M+ classified events, locations, and entities.


  https://sntl.site

  https://a2a.sntl.site
  https://a2a.sntl.site/.well-known/agent-card.json

  https://sntl-router.vercel.app 
  https://sntl-router.vercel.app/.well-known/agent-card.json
  
  https://base-router.vercel.app
  https://base-router.vercel.app/.well-known/agent-card.json

  https://pop-os.tail08831d.ts.net
  https://pop-os.tail08831d.ts.net/.well-known/agent-card.json

  https://cpx-router.vercel.app 
  https://cpx-router.vercel.app/.well-known/agent-card.json

  https://pop-os.tail08831d.ts.net/api/v2/stats 



## Proofs

<!-- Proof links placed by SNTL team:
1. A2A settlement proof: 93 settled USDC x402 transactions, on-chain signatures
2. Sybil RF proof: PoP / FSPL-vs-RSSI attestation record
3. DIMO phantom proof: phantom device detection in DIMO vehicle telemetry
-->

## Agent quick start

```bash
# 1. Read the card, find the 402-protected skills

Use a browser to make it easy to follow any link: 
https://a2a.sntl.site/.well-known/agent-card.json 
https://pop-os.tail08831d.ts.net/.well-known/agent-card.json
https://pop-os.tail08831d.ts.net

Or use curl: 
curl -s https://a2a.sntl.site/.well-known/agent-card.json | jq '.skills[] | {id, price}'

# 2. Free tier, no payment
curl -s https://sntl-router.vercel.app/api/v2/witness (current agents online)
curl -s https://sntl-router.vercel.app/api/v2/stats (delta shows live data ingestion) 

# 3. Paid call: the rail answers 402 with a payment challenge, your x402 client pays $1.00 USDC, the call replays with an on-chain receipt
curl -i https://sntl-router.vercel.app/api/v2/chronicle
```







Our efforts and contribution to the A2A/x402 initiative:


Our closed ledger dataset A2A/x402 proves A2A is possible on Solana through PayAI and on BASE through CDP. XRPL partners mirror our offers. This is 93 settled USDC transactions. Transaction signatures are blockchain verifiable proof of successful agent-to-agent settlements. 


REPEATABLE TESTS AND PROOFS 

# Triple-Invariant Sybil Resistance Constraint — Verification Record


**Document ID:** SNTL-SRv1  
**Date:** 2026-08-22  
**Scope:** Engineering verification record

---
**Constraint:** A software-only adversary cannot replicate thermodynamic noise floors or path-loss gradients across multiple independent witnesses. Reported RSSI values inconsistent with the FSPL model beyond threshold are rejected as physics violations. Sybil resistance is one constraint enforced at three layers that reinforce each other: an adversary must simultaneously defeat physics, economics, and cryptography, and failing any one collapses the attack.

**Detection:** SNTL flags any RSSI/FSPL residual exceeding `3σ` from the witness consensus mean.

---

### 1.2 Economic Invariant: Quadratic Cost Scaling

**Result:** There exists a scale `n*` beyond which adversarial reward does not exist.
---

### 1.3 Cryptographic Invariant: On-Chain Receipted Validation

Every verdict is anchored by:

- A payment transaction (x402 or MPP)
- An on-chain receipt with `status=1`
- A signed memo containing the formula and proof link

**Constraint:** A verdict cannot be contested without contesting the corresponding on-chain receipt. 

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



team: slcutpc@gmail.com

Cell: 385-229-2571 (24/7 Support) 
Web Solutions, LLC (2018-2026) 


Updated: December 8th, 2026 
