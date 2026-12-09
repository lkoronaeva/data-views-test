# Multi-project test

One website, two franchisees: each market sends its data to its own Amplitude project. Sample data only.

| Page | Path | Amplitude project |
|---|---|---|
| Market chooser | `/multi/` | Franchisee A |
| Sweden (English) | `/multi/se/en/` | Franchisee A (SEK) |
| Saudi Arabia (English) | `/multi/sa/en/` | Franchisee B (SAR) |

- Each page initialises one API key only; switching market loads a new page, so the SDK restarts with the other project
- Separate device IDs per project (default Amplitude cookies are keyed per API key)
- Same events as the single-project test: `[Amplitude] Page Viewed`, `Market Selected`, `Product Added to Cart`, `Order Completed`, revenue per product in local currency
- Analytics Browser SDK 2.50.1, Session Replay plugin 1.38.2, US data centre
