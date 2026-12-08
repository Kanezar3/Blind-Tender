# GenLayer Portal Submission Note — Blind Tender

## Title
Blind Tender — Sealed-Bid Vickrey Reverse Auction with Price-Blind Consensus Eligibility

## Notes / Description (<= 1,000 characters)
Blind Tender is a domain-reusable commit-reveal sealed-bid Vickrey reverse auction with price-blind consensus eligibility. Vendors lock ceiling-5% native bid bonds and SHA-256 commitments binding hidden price + dossier digest. Validators fetch commit-pinned unstructured prose dossiers without seeing prices to classify compliance into disjoint reason codes with exact leader/validator equality; deterministic code awards the lowest-price ELIGIBLE bid at the second-lowest ELIGIBLE price. Early systemic-outage unwind requires the reveal phase to be complete (all committed bids revealed or reveal_deadline reached). Live byte-identically on StudioNet (0x944Ea82b26E21f0FBC7C6a6a808a97E02c922121, 54 finalized txs): disqualified a 417-wei lowballer, awarded the 673-wei compliant bid at 829 wei, blocked early unwind while a rival was unrevealed (X12) while allowing completed-phase outage unwind (S7), balance = 0. Does not prove mainnet capital or live deadline-expiry waiting (11/11 pytest).

## Evidence & Supporting Information URLs
1. StudioNet Contract Explorer: `https://explorer-studio.genlayer.com/address/0x944Ea82b26E21f0FBC7C6a6a808a97E02c922121`
2. Repository: `https://github.com/Kanezar3/Blind-Tender`
3. Pinned Contract Source (`417785f`): `https://github.com/Kanezar3/Blind-Tender/blob/417785f58a2898a0c5a5ff77c05deb4f3eb9eeec/contracts/blind_tender.py`
4. Pinned Release Manifest (`3cef25a`): `https://github.com/Kanezar3/Blind-Tender/blob/3cef25a090a391fb3a339778b5c75b15e8d54d82/release_manifest.json`
5. Key Demo Tx — Price-Blind Disqualification of 417-wei Lowballer (`S4A`): `https://explorer-studio.genlayer.com/tx/0xac22549e97e55b29039aedf180a078529efb8bd9db36b005d7a0f9a82302344f`
6. Key Demo Tx — Price-Blind Eligibility of 673-wei Winner (`S4B`): `https://explorer-studio.genlayer.com/tx/0x24efbe388119c51c74681c8df474b894f8fbfa17d0a5334229862b68a57d98ad`
7. Key Demo Tx — Deterministic Vickrey Award at 829 wei (`S5`): `https://explorer-studio.genlayer.com/tx/0x889dacf5e5b3e5cd91688054a322496b7d79e45dea611685e6c587281107ab83`
8. Key Demo Tx — Completed-Phase Systemic Outage Unwind (`S7`): `https://explorer-studio.genlayer.com/tx/0x787da34a5ec63ae188a0fc137d65e1067de6c1de6609632f68ebe56dc8579b44`
9. Expected Failure — Early Unwind Blocked While Reveal Window Open (`X12`): `https://explorer-studio.genlayer.com/tx/0xc9f343bacbdcb7218efc4a455672fbd2130e6acc79b8ccf4d543675b6f1a91ef`
10. Expected Failure — Unauthorized Reveal (`X4`): `https://explorer-studio.genlayer.com/tx/0x852a802cd466c6db3c14fcf2c0433de78874fd563c1b791f3badd5570a5314d9`
11. Expected Failure — Tampered Price Reveal (`X5`): `https://explorer-studio.genlayer.com/tx/0xf1442c33afa7f852cfc7ad7b5156614b5fa4ea7e5f243b7b6d61de0b0ac53b6a`
12. Expected Failure — Post-Reveal Dossier Swap (`X6`): `https://explorer-studio.genlayer.com/tx/0x9ca8c3669eb5cb7e6edbf3be9bb380dbce91b179eb9eae817fd6913fa3eff518`
13. Expected Failure — Premature Award (`X9`): `https://explorer-studio.genlayer.com/tx/0xe170b1f4cea0407bc7cca8b76f067ac3ec2103cbf1172e98233691b43f72e245`
14. Expected Failure — Replay Concluded Evaluation (`X10`): `https://explorer-studio.genlayer.com/tx/0x610126140a1dec89890ac31b30cc44f2a499d2ded2adfcc940654ddd48226230`
