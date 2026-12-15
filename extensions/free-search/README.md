# free-search

Zero-config web search, page fetch, and live engine health probes for Junie.

## Features
- 25 keyless search engines with failure-aware fallback — no API key, no account.
- `engine: "all"` parallel fan-out with consensus-ranked results.
- Live per-engine health probes (`free_search_test`) to see which engines are up.
- Page fetch to clean markdown via `free_fetch`.
- Bundled `consensus-search` skill for the cross-engine consensus workflow (ranking plus fetch-and-cite verification).

## Installation
Add this extension to Junie via your configuration settings.
