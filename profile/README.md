# KERF: Local-First Execution Desk for Hyperliquid

Source-available (BSL 1.1) execution terminal built in Rust for Hyperliquid Perps, HIP-3, and Spot.

* **Native Rust binary (~10.3 MiB):** Runs locally on Windows, Linux, and macOS (Apple Silicon), or headless on your own VPS. No Electron, no cloud backend, no telemetry.
* **Direct connection & trade-only key:** Connects directly to Hyperliquid (plus optional opt-in public CEX feeds for Anti-Snipe). Uses a Hyperliquid trade-only API agent; withdrawals and transfers are impossible at the protocol level.
* **Execution & risk tooling:** Smart Maker, Chase Exit, Chase + IOC, Ladder, TWAP, Breakout, Iceberg, Anti-Snipe Shield, 1-click breakeven, and verified `FLATTEN ALL` (zero builder fee on stop-losses and emergency flatten).
* **Audit & automation:** Post-Trade TCA reconciled against exchange fills, L2 Replay, local loopback HTTP/WS API, and a read-only local MCP bridge for Claude Desktop and Cursor.
* **Verifiable builds:** Compiled on public GitHub Actions runners with `SHA256SUMS.txt` and signed build-provenance attestations (`gh attestation verify`).

## Links

* **Repository:** [kerfdesk/kerf](https://github.com/kerfdesk/kerf)
* **Website & Docs:** [kerfdesk.app](https://kerfdesk.app) · [kerfdesk.app/docs](https://kerfdesk.app/docs)
* **License:** Business Source License 1.1 (free for live trading on your own accounts under the Additional Use Grant; see `LICENSE`)

> Independent software. Not affiliated with Hyperliquid.
