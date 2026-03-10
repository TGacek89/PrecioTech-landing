# PrecioTech

Chrome extension that compares tech product prices across Spain's top stores in real time.

Browse any product on **PcComponentes**, **Amazon.es**, or **MediaMarkt** and instantly see if it's cheaper somewhere else — no tab switching, no manual searching.

## How it works

1. Navigate to a product page on any supported store
2. PrecioTech automatically extracts the product and searches the other stores
3. A banner appears on the page if a better price is found
4. Click the extension icon for a full comparison view

## Features

- **Real-time price comparison** across PcComponentes, Amazon.es, and MediaMarkt
- **Smart product matching** — hybrid system using EAN/GTIN, MPN, fuzzy matching, and AI verification (Claude Haiku)
- **In-page banners** — see savings without opening the popup
- **Price alerts** — set a target price and get notified when it drops
- **Works with all tech products** — laptops, GPUs, phones, monitors, TVs, peripherals, components, and more

## Supported Stores

| Store | Search Method | Content Script |
|-------|--------------|----------------|
| PcComponentes | Algolia API | Full extraction (JSON-LD + DOM) |
| Amazon.es | HTML parsing | Full extraction (JSON-LD + DOM) |
| MediaMarkt | JSON-LD parsing | Full extraction (DOM + JSON-LD) |

## Tech Stack

- **TypeScript** — fully typed codebase
- **Vite** — fast builds with CRXJS-style output
- **Chrome Extension Manifest V3** — service workers, content scripts
- **Claude Haiku** — AI-powered product verification for uncertain matches

## Product Matching Pipeline

```
EAN/GTIN exact match (confidence: 1.0)
    ↓ not found
MPN exact match (confidence: 0.95)
    ↓ not found
Fuzzy spec matching (brand, model, category-specific specs)
    ↓ score 0.3–0.69 (uncertain zone)
LLM verification via Claude Haiku → confirm or reject
    ↓ confirmed
Match accepted (confidence: 0.85)
```

Results are cached (24h for matches, 7 days for LLM responses) to minimize API calls.

## Development

```bash
# Install dependencies
npm install

# Build the extension
npm run build

# Load in Chrome
# 1. Go to chrome://extensions
# 2. Enable "Developer mode"
# 3. Click "Load unpacked"
# 4. Select the dist/ folder
```

## Screenshots

*Coming soon*

## License

MIT
