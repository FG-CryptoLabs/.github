# FG Labs

Tools for DeFi, trading cards, and automated content — built to scratch our own itches.

---

## 🔷 FG-CryptoLabs — DeFi Tooling

| Project | Description | Stack |
|---------|-------------|-------|
| [pendle-analyzer](https://github.com/FG-CryptoLabs/pendle-analyzer) | Fixed-yield recommendation engine for Pendle Finance. Fetches live markets, calculates net APY after all fees, and ranks PT positions with transparent reasoning. | Python · MCP · SQLite · Claude API |

---

## 🔵 FG-CryptHub — Crypto Portfolio Tracking

| Project | Description | Stack |
|---------|-------------|-------|
| [fg-crypt-core](https://github.com/FG-CryptHub/fg-crypt-core) | Backend API for the FG-CryptHub crypto tracking suite. Portfolio XIRR calculations, BigQuery analytics, Firebase Auth. | Python · FastAPI · BigQuery · GCS |

---

## 🟢 FG-CollectLabs — TCG Market Analysis

| Project | Description | Stack |
|---------|-------------|-------|
| [market-tracker-backend](https://github.com/FG-CollectLabs/market-tracker-backend) | OLTP layer and HTTP API for the TCG market tracker. Owns product catalog, weekly snapshots, graded card data. | Go · PostgreSQL · BigQuery · sqlc |
| [sellthrough-analyzer](https://github.com/FG-CollectLabs/sellthrough-analyzer) | Tracks sealed TCG products across TCGPlayer and eBay. Produces sell-through metrics for price prediction. | Python · Polars · DuckDB · BigQuery |
| [ev-calculator](https://github.com/FG-CollectLabs/ev-calculator) | Box EV calculator — prices every card in a sealed product, applies fees, returns ROI. CLI + HTTP API. | Go |
| [card-identifier-backend](https://github.com/FG-CollectLabs/card-identifier-backend) | pHash + OCR card image identification API with pricing from TCGPlayer, eBay, and ManaPool. | Go · PostgreSQL · pHash |
| [card-identifier-frontend](https://github.com/FG-CollectLabs/card-identifier-frontend) | Drag-drop card scanner UI. Review matches, export eBay File Exchange CSV. | TypeScript · Vite |
| [slab-cracker-frontend](https://github.com/FG-CollectLabs/slab-cracker-frontend) | Card centering measurement tool. Draw card bounds, get centering ratio and PSA grade ceiling. | TypeScript · Vite · Canvas |

---

## 🟡 FG-CollectShop — Retail Storefront

| Project | Description | Stack |
|---------|-------------|-------|
| [fg-collect-core](https://github.com/FG-CollectShop/fg-collect-core) | Backend API for inventory management, order processing, and storefront data. | Go · PostgreSQL · Stripe · Firebase |
| [fg-collect-admin](https://github.com/FG-CollectShop/fg-collect-admin) | Staff-only admin UI: intake, bin assignment, pricing, pick/pack workflows. | React · TypeScript · TailwindCSS |
| [fg-collect-storefront](https://github.com/FG-CollectShop/fg-collect-storefront) | Public storefront — browse, filter, and purchase cards via Stripe checkout. | Hugo · GitHub Pages |

---

## 🩷 FG-SlopShop — Content Automation

| Project | Description | Stack |
|---------|-------------|-------|
| [fg-hype-cycle-orchestrator](https://github.com/FG-SlopShop/fg-hype-cycle-orchestrator) | Master controller of the content pipeline. Orchestrates services, manages state, uploads to YouTube. | Python · FastAPI · SQLite · MCP |

---

## Design Principles

- **Explanation-first.** Tools show their work. No black-box recommendations.
- **Own your data.** BigQuery + GCS for analytics; no vendor lock-in on the data layer.
- **Small surface area.** Each service does one thing. Composition over monoliths.
- **Personal tools first.** Build what we actually use. Public alpha when the tool is proven.

---

> **Project hub →** [fg-cryptolabs.github.io/fg-labs-hub](https://fg-cryptolabs.github.io/fg-labs-hub)
