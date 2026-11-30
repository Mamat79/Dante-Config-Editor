## 2027.3.5 — meters and safe global disconnect

- Meters: UDP port and reception status in device details, automatic fallback port, bounded first-reply recovery and cache refresh without changing audio subscriptions.
- Global disconnect: mandatory confirmation defaulting to No; explicit undo of confirmed removals only, without replacing concurrent subscriptions.
- Latency: source device and receiver channels for observed flows; missing attribution remains explicit.
- Validated with synthetic data. Meter reception on real Dante hardware remains unqualified; these tests changed no real network configuration.

This publication covers Windows. macOS downloads remain at 2027.3.3 until the new DMGs have been qualified.
