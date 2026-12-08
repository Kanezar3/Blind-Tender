# Blind Tender (`BlindTender`)

**Commit-Reveal Sealed-Bid Vickrey Reverse Auction with Price-Blind GenLayer Consensus Eligibility** — a domain-reusable procurement Intelligent Contract demonstrated on **Utility Grid-Scale Battery Energy Storage System (BESS) Procurement**.

`BlindTender` separates **sealed price discovery** from **subjective technical compliance verification**: vendors lock ceiling-5% native wei bid bonds and commit `sha256(tender_id|bid_id|bidder|price|content_hash|salt)` binding **both** their hidden price and their technical dossier digest before any rival reveals. GenLayer validators independently fetch commit-pinned unstructured technical prose dossiers **without ever seeing bid prices or unverified bidder summaries** to classify compliance (`ELIGIBLE`, `DISQUALIFIED`, or retriable `UNVERIFIABLE`), and deterministic Python code awards the lowest-price `ELIGIBLE` bidder at the **second-lowest `ELIGIBLE` clearing price** (Vickrey reverse auction).

---

## Why This Requires an Intelligent Contract

1. **Unstructured Prose Compliance Without Price Bias**: Real procurement dossiers are heterogeneous engineering submittals, lab attestations, and qualification memos — not uniform JSON flags. `BlindTender` snapshots only the tender's `<MANDATORY_REQUIREMENTS>` and the SHA-256-verified technical dossier bytes before entering `gl.vm.run_nondet_unsafe`, guaranteeing neither bid prices nor unverified bidder summaries ever enter the LLM prompt.
2. **Lowball Disqualification**: In our live StudioNet run, Vendor A bid `417` wei (cheapest) but its engineering submittal prose noted that unit-level UL-9540A thermal-runaway burn testing was deferred to Q4 (`DISQUALIFIED:COMPLIANCE_CERT_MISSING`). Deterministic Vickrey clearing ignored the disqualified lowball bid and awarded Vendor B (`673` wei) at Vendor C's second-lowest eligible price (`829` wei).
3. **Anti-Tampering & Anti-Griefing Economics**: Binding `content_hash` inside `commit_hash` prevents post-reveal dossier swapping; `HASH_MISMATCH`, unrevealed ghost bids, and single-bidder exhausted `UNVERIFIABLE` links forfeit their 5% bid bonds to the Buyer without blocking honest bidders from settling. Early systemic-outage unwind requires the reveal phase to be complete (`revealed_count == committed_count` or `now >= reveal_deadline`), blocking a first-mover bidder from aborting the tender before other committed bidders reveal.

---

## Architecture & Security Invariants

| Property | Enforcement Mechanism |
|---|---|
| **Zero Stranded Native Escrow** | Separate `@gl.public.write.payable def deposit_escrow()` credits `pending_withdrawals[caller]`. Non-payable `open_tender()` and `commit_bid()` debit internal escrow so GenVM `UserError` reverts never strand `msg.value`. |
| **Native Pull Withdrawals** | `withdraw_payout()` follows CEI and transfers real native wei via `_EoaRecipient(sender_addr).emit_transfer(value=u256(amount))`. |
| **Dual-Bound Sealed Commit** | `commit_bid` locks `sha256(f"{tender_id}\|{bid_id}\|{bidder}\|{price}\|{content_hash}\|{salt}")` and exact ceiling-5% bid bond (`max(10, (reserve_price * 5 + 99) // 100)`). `reveal_bid` blocks both price tampering and post-reveal dossier swapping (`COMMITMENT_MISMATCH`). |
| **Commit-Pinned Unstructured Prose** | Every tender freezes `canonical_repo_prefix`. `reveal_bid` rejects `/main/` URLs (`INVALID_EVIDENCE_URL`) and off-repo URLs (`REPO_PREFIX_MISMATCH`); `evaluate_bid` verifies UTF-8, `<= 2500` B cap, and exact SHA-256 match. |
| **Domain-Reusable Disjoint Lattice** | `BID_COMPATIBLE_REASONS`: `ELIGIBLE -> {ALL_REQUIREMENTS_MET}`, `DISQUALIFIED -> {TECHNICAL_SPEC_UNMET, COMPLIANCE_CERT_MISSING, HASH_MISMATCH}`, `UNVERIFIABLE -> {FETCH_OR_PARSE_FAILURE, AMBIGUOUS_DOSSIER}`. Exact canonical JSON equality enforced between leader and validators. |
| **Reveal-Complete Systemic Unwind** | `HASH_MISMATCH` concludes `DISQUALIFIED` immediately and forfeits the bidder's bond. A single bidder exhausting `MAX_EVAL_ATTEMPTS = 5` on a broken URL is marked `FORFEITED_UNVERIFIABLE` (bond forfeited) while `award_tender` proceeds for honest bidders. `unwind_unverifiable_tender` unlocks only when the **reveal phase is complete** (`revealed_count == committed_count` or `now >= reveal_deadline`) and all revealed bids exhaust retries, or when `unwind_deadline` passes. |
| **Global Conservation Invariant** | `total_locked_reserves + total_locked_bonds + total_pending_withdrawals + total_withdrawn == total_deposited` and `contract_balance == total_locked_reserves + total_locked_bonds + total_pending_withdrawals`. |

---

## Live StudioNet Deployment & Verification

- **Network**: GenLayer StudioNet (`https://studio.genlayer.com/api`, Chain ID `61999`, `genlayer-js@2.0.0`)
- **Runner**: `py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6` (probe [`0xA42C3c...`](https://explorer-studio.genlayer.com/address/0xA42C3c77331FCBa0D13a2e31FAe099deB29ADB31))
- **Deployed Contract**: [`0x944Ea82b26E21f0FBC7C6a6a808a97E02c922121`](https://explorer-studio.genlayer.com/address/0x944Ea82b26E21f0FBC7C6a6a808a97E02c922121)
- **Deploy Transaction**: [`0xf12d7f983104fc667fbc3cd3aa49e0c191b95e856270630c74ae2ea3be90fc81`](https://explorer-studio.genlayer.com/tx/0xf12d7f983104fc667fbc3cd3aa49e0c191b95e856270630c74ae2ea3be90fc81) (`FINALIZED`, `MAJORITY_AGREE`)
- **Pinned Source Commit**: [`417785f58a2898a0c5a5ff77c05deb4f3eb9eeec`](https://github.com/Kanezar3/Blind-Tender/blob/417785f58a2898a0c5a5ff77c05deb4f3eb9eeec/contracts/blind_tender.py) (`deployed_source_byte_identical: true`, SHA-256 `3f9dee114ecc53f376dbf27941e7059f6d0e8db6aeb6c992d400aeed02cac7ed`)
- **Full Machine-Readable Proof**: [`release_manifest.json`](./release_manifest.json) (54 finalized StudioNet transactions, `contract_balance == 0`)

### Live End-to-End Vickrey Auction (`bess-live-v2`) & Completed-Phase Unwind (`bess-unwind-guard`)

| Step | Actor | Action / Outcome | StudioNet Tx |
|---|---|---|---|
| `S0`–`S0C` | Buyer & 3 Vendors | Native escrow deposits: Buyer `1000` wei; Vendors A, B, C `50` wei each | [`0xe40d8b...`](https://explorer-studio.genlayer.com/tx/0xe40d8b855ef6d707086bd58e986c0f9235ea6754abb7508f2f236bae5192abbe) |
| `S1` | Buyer | `open_tender("bess-live-v2", reserve=1000, max_bidders=3)` -> `MIN_BOND_50` | [`0x84c3c3...`](https://explorer-studio.genlayer.com/tx/0x84c3c371ca97f07a046d09b8daee283e5813620554c91246ec6596b36a8893e7) |
| `S2A`–`S2C` | Vendors A, B, C | Sealed SHA-256 `(price + dossier_hash + salt)` commits; 3rd commit opens `REVEAL_OPEN` | [`0xf1d0af...`](https://explorer-studio.genlayer.com/tx/0xf1d0af64eab20ed0ad5320e65d5d6255f13b20ba9b511e3b396990311a3ce93a) |
| `S3A`–`S3C` | Vendors A, B, C | Verified reveals with commit-pinned unstructured prose dossiers (`417`, `673`, `829`) | [`0x66f199...`](https://explorer-studio.genlayer.com/tx/0x66f199a6af3b1bbec873a1820ad88b6b96e150aece8b548ca53e013d8d539030) |
| `S4A` | Auditor | Price-blind `evaluate_bid("bid-a")` -> **`DISQUALIFIED:COMPLIANCE_CERT_MISSING`** | [`0xac2254...`](https://explorer-studio.genlayer.com/tx/0xac22549e97e55b29039aedf180a078529efb8bd9db36b005d7a0f9a82302344f) |
| `S4B` | Auditor | Price-blind `evaluate_bid("bid-b")` -> **`ELIGIBLE:ALL_REQUIREMENTS_MET`** | [`0x24efbe...`](https://explorer-studio.genlayer.com/tx/0x24efbe388119c51c74681c8df474b894f8fbfa17d0a5334229862b68a57d98ad) |
| `S4C` | Auditor | Price-blind `evaluate_bid("bid-c")` -> **`ELIGIBLE:ALL_REQUIREMENTS_MET`** | [`0x5bfa7e...`](https://explorer-studio.genlayer.com/tx/0x5bfa7edecdb968073b952d7a301800011dd3986c11169d445f26d20164d66602) |
| `S5` | Auditor | `award_tender("bess-live-v2")` -> **`AWARDED:bess-live-v2:bid-b:PRICE_829`** | [`0x889dac...`](https://explorer-studio.genlayer.com/tx/0x889dacf5e5b3e5cd91688054a322496b7d79e45dea611685e6c587281107ab83) |
| `S6A`–`S6D` | All 4 Actors | Native `withdraw_payout()`: Vendor B `879`, Buyer `171`, Vendor A `50`, Vendor C `50` | [`0x757c9c...`](https://explorer-studio.genlayer.com/tx/0x757c9caf233d56633fc77410ce2026120d902af2e2af399b5d7683f10430c4e4) |
| `S7` | Auditor | Completed-phase outage unwind (`bess-unwind-guard`, 2/2 revealed & 5x `UNVERIFIABLE`) -> **`UNWOUND_REFUNDED`** + 100% refunds (`contract_balance = 0`) | [`0x787da3...`](https://explorer-studio.genlayer.com/tx/0x787da34a5ec63ae188a0fc137d65e1067de6c1de6609632f68ebe56dc8579b44) |

### Live Expected-Failure Abuse Guards (`X1`–`X12`, All `FINALIZED` / `MAJORITY_AGREE`)

| Guard | Expected `UserError` | StudioNet Tx |
|---|---|---|
| `X1` | `INSUFFICIENT_ESCROW_BALANCE` (zero stranded balance) | [`0x58926d...`](https://explorer-studio.genlayer.com/tx/0x58926d0d8eb384d9bd215488ce19f61779cb8f1349021ef655b9327b844ec9f3) |
| `X2` | `INSUFFICIENT_BID_BOND` (`49 < 50`) | [`0x7025a3...`](https://explorer-studio.genlayer.com/tx/0x7025a387ea8c2801fcfe96e9fa85d1ad92b3870adf7d82dee7d8367661922e80) |
| `X3` | `BUYER_CANNOT_BID` | [`0x46ba45...`](https://explorer-studio.genlayer.com/tx/0x46ba4548435dd6b15d979cf82ab5796f09a8b6db6e950b085f1b74cc2d193a44) |
| `X4` | `UNAUTHORIZED_CALLER` (spoofed reveal) | [`0x852a80...`](https://explorer-studio.genlayer.com/tx/0x852a802cd466c6db3c14fcf2c0433de78874fd563c1b791f3badd5570a5314d9) |
| `X5` | `COMMITMENT_MISMATCH` (tampered reveal price) | [`0xf1442c...`](https://explorer-studio.genlayer.com/tx/0xf1442c33afa7f852cfc7ad7b5156614b5fa4ea7e5f243b7b6d61de0b0ac53b6a) |
| `X6` | `COMMITMENT_MISMATCH` (post-reveal dossier swap) | [`0x9ca8c3...`](https://explorer-studio.genlayer.com/tx/0x9ca8c3669eb5cb7e6edbf3be9bb380dbce91b179eb9eae817fd6913fa3eff518) |
| `X7` | `INVALID_EVIDENCE_URL` (mutable `/main/` URL) | [`0xb36a6f...`](https://explorer-studio.genlayer.com/tx/0xb36a6f13e0455868f9af83e3c88306eecd85d7e03d58e5ff31969c03ba168523) |
| `X8` | `REPO_PREFIX_MISMATCH` (foreign repo URL) | [`0xbf4d6a...`](https://explorer-studio.genlayer.com/tx/0xbf4d6aa6e9247e7b574d707d1168a2e9954aa83d9675c6e04f90027d9ed2de33) |
| `X9` | `UNEVALUATED_BID_EXISTS` (premature `award_tender`) | [`0xe170b1...`](https://explorer-studio.genlayer.com/tx/0xe170b1f4cea0407bc7cca8b76f067ac3ec2103cbf1172e98233691b43f72e245) |
| `X10` | `BID_ALREADY_CONCLUDED` (replay evaluation) | [`0x610126...`](https://explorer-studio.genlayer.com/tx/0x610126140a1dec89890ac31b30cc44f2a499d2ded2adfcc940654ddd48226230) |
| `X11` | `NO_PENDING_PAYOUT` (unauthorized withdrawal) | [`0xbe26d5...`](https://explorer-studio.genlayer.com/tx/0xbe26d5f702747ecaacdb87e20a89d246a2b1f5aacd560f919a6173d3446405a7) |
| `X12` | `UNWIND_CONDITIONS_NOT_MET` (early unwind blocked while 2nd bidder unrevealed) | [`0xc9f343...`](https://explorer-studio.genlayer.com/tx/0xc9f343bacbdcb7218efc4a455672fbd2130e6acc79b8ccf4d543675b6f1a91ef) |

---

## Scope & What the Live Demo Does Not Prove

- StudioNet accounts are funded via testnet `sim_fundAccount` wei rather than mainnet capital.
- Technical prose dossiers are commit-pinned inside one canonical demo repository (`Kanezar3/Blind-Tender`) to prevent arbitrary off-repo fetches during automated verification.
- Deadline-expiry ghost-bidder forfeiture, `HASH_MISMATCH` bond slashing, and `unwind_deadline` timeout refunds are verified in local `pytest` unit tests (`11/11`) rather than waiting out live 1-hour testnet windows.

---

## Local Verification

```bash
# Run all 11 unit & invariant tests
pytest tests -v

# Re-run live StudioNet runner probe & end-to-end demonstration
cd scripts && npm install
node probe_runner.js
node live_demo.js
```
