# Internet Computer (ICP) — QMoosa PQC Project Collection (`qmoosa-icp`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Internet Computer (ICP)** (`icp`)
- **Ecosystem / VM:** Wasm L1 · `Wasm (Motoko/Rust)`
- **Primary Wallets:** Internet Identity / Oisy
- **PQC Migration Note:** Chain Fusion canisters + Wasm PQC execution
- **Total Unique Projects in this Repo:** **2,500** (scientist: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-icp/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Internet Computer (ICP)**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 21 | `CUR` | Curie Prime | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 61 | `PLA` | Planck Prime | `scientist` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 101 | `PAS` | Pasteur Prime | `scientist` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 141 | `CAN` | Cantor Prime | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 181 | `EINS` | Einstein Alpha | `scientist` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 221 | `BOHR` | Bohr Alpha | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 261 | `WUJC` | Kepler Alpha | `scientist` | `B36/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 301 | `DXYA` | Lagrange Alpha | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 341 | `LBMY` | Goodall Alpha | `scientist` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 381 | `SFBW` | Euler Beta | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 421 | `ZIQU` | Ibn-al-Haytham Beta | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 461 | `GMFS` | Shannon Beta | `scientist` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 501 | `NPUQ` | Bose Beta | `scientist` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 541 | `UTJO` | Ramanujan Gamma | `scientist` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 581 | `BWYM` | Dirac Gamma | `scientist` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
