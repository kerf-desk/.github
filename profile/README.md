## KERF — Microstructure Execution Desk for Hyperliquid

Open-source, local-first execution terminal built in Rust for Hyperliquid Perps, HIP-3, and Spot.

- **Single native binary (~8 MB)** — no Electron, no cloud backend, no external CDNs or telemetry.
- **Zero-trust by construction** — operates strictly via a Hyperliquid trade-only API agent (withdrawals and transfers are impossible at protocol level).
- **2-host network lock** — compiled and runtime-verified to communicate exclusively with `api.hyperliquid.xyz` and `api.hyperliquid-testnet.xyz`.
- **Execution suite** — Edge Radar, Smart Maker & Passive TWAP, Spot–Perp Cash & Carry, native candles with drag-and-drop SL/TP, local Execution Journal & CSV export.
- **Verifiable releases** — public GitHub Actions builds with `SHA256SUMS.txt` and build provenance attestations (`gh attestation verify`).

### Links

- **Main repository:** [kerf-desk/kerf](https://github.com/kerf-desk/kerf)
- **Website & fee calculator:** [kerfdesk.app](https://kerfdesk.app)
- **License:** GNU GPL-3.0-only

> Independent open-source software. Not affiliated with Hyperliquid.
