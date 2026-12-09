# Data view test

Test site with two markets, used to show how a multi-market site maps into one Amplitude project and how data views can be split by market.
Products, prices and orders are sample data.

| Page | Path |
|---|---|
| Market chooser | `/` |
| Netherlands (English) | `/nl/en/` |
| Sweden (English) | `/se/en/` |

All three files are the same page; it reads the market from the URL path.

## Tracking
- Amplitude Browser SDK 2.50.1, Session Replay plugin 1.38.2, US data centre, one project for both markets
- `[Amplitude] Page Viewed` sent per page with `[Amplitude] Page Path` = `/`, `/nl/en/` or `/se/en/`
- `page_path` added to every event
- Custom events: `Market Selected`, `Product Added to Cart`, `Order Completed`
- Revenue: one revenue event per product, always in EUR (SEK converted at 11.2 SEK/EUR)
- Autocapture: sessions, clicks, forms, file downloads, attribution; Session Replay at 100% sample rate

## Publishing
Settings → Pages → Deploy from a branch → `main` / root.

## Second test: one website, two projects
See [`multi/`](multi/): market chooser at `/multi/`, Sweden at `/multi/se/en/`, Saudi Arabia at `/multi/sa/en/`, each market sending to its own Amplitude project.
