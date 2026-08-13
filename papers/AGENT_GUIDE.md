# Quant research library — agent handoff guide

This folder is a research corpus for quantitative trading, market making, arbitrage, options/volatility, sports betting, prediction markets, and low-latency trading infrastructure.

## Current status

- Current validated inventory: see [`manifest-status.md`](manifest-status.md).
- Current topic map: [`coverage-matrix.md`](coverage-matrix.md).
- Original acquisition history: [`manifest.csv`](manifest.csv). This is an early log and is not guaranteed to include later batches.
- Missing or inaccessible public sources: [`missing-and-access-options.md`](missing-and-access-options.md).
- Systems architecture map: [`low-latency-trading-systems-map.md`](low-latency-trading-systems-map.md).
- Sports and prediction-market map: [`sports-and-prediction-markets-index.md`](sports-and-prediction-markets-index.md).

## Main research areas

Use the existing folders rather than creating near-duplicate names. Important areas include:

- `market-making`, `market-making-microstructure`, `options-market-making`
- `options-theory`, `options-volatility`, `volatility-trading`, `volatility-strategies`
- `arbitrage`, `mean-reversion-pairs`, `crypto-strategies`, `crypto-native-strategies`, `onchain-data`
- `execution-and-signals`, `execution-scheduling`, `market-impact-liquidity`
- `low-latency-systems`, `hardware-execution`, `data-infrastructure`, `production-risk-observability`
- `backtesting-methodology`, `financial-ml-foundations`, `synthetic-data`, `reinforcement-learning`
- `portfolio-construction`, `portfolio-risk`, `risk-management`, `regime-detection`
- `futures-fx-commodities`, `commodities-energy`, `fixed-income-rates`, `macro-cross-asset`
- `alternative-data`, `news-nlp-sentiment`, `sports-betting`, `prediction-markets`

## Collection workflow

1. Search deeply across arXiv, NBER, SSRN records, RePEc, university repositories, USENIX, official exchange/regulator pages, author pages, and reputable engineering blogs.
2. Prefer direct open PDFs, public lecture notes, official manuals, datasets, and public repository documentation.
3. Save each item in exactly one most-specific existing folder. For secondary relevance, record the primary file path in the relevant topical index rather than copying the PDF.
4. Use descriptive filenames containing the topic or title and the paper identifier where available.
5. Validate every downloaded PDF by checking that its first five bytes are `%PDF-`. Do not retain HTML error pages, installers, executables, archives, or unknown file types as papers.
6. For public pages that do not have a PDF, render or save them only when lawful and useful; otherwise record the URL in `missing-and-access-options.md` or the relevant topical index.
7. Update the relevant topical index and `manifest-status.md` after each substantial batch.

## Safety and access rules

- Do not bypass paywalls, login walls, geoblocks, DRM, CAPTCHAs, or access controls.
- Do not use Archive.ph or other mirrors to circumvent restrictions.
- Prefer the author manuscript, institutional repository, arXiv version, DOI landing page, publisher abstract, or official documentation as the lawful access option.
- Treat third-party downloads, archives, scripts, and binaries as untrusted. Do not run downloaded code merely to inspect a paper.
- Preserve existing user files and do not delete or overwrite unrelated material.

## Indexing conventions

For each new batch, record:

- title and topic folder;
- source URL;
- whether the local file is a validated PDF or a link-only access option;
- duplicate/rejection reason where relevant;
- updated total validated-PDF count.

The validated file count should be computed from the actual `papers` tree, not inferred from an old manifest. Keep the original manifest for provenance and use `manifest-status.md` for the current inventory note.

## High-value future searches

- Options: volatility surfaces, SVI/eSSVI, VIX futures, variance swaps, dispersion, hedging error, rough volatility, jumps, and options market making.
- Market making: inventory, adverse selection, queue position, fill probabilities, multi-asset quoting, client flow, and latency.
- Systems: feed handlers, ITCH/OUCH/MDP, PCAP replay, PTP, FPGA/RDMA, Aeron, Disruptor, storage tiers, event sourcing, snapshots, failover, and observability.
- Prediction markets: calibration, market scoring rules, binary-contract market making, resolution/oracles, cross-market arbitrage, and sports odds efficiency.
- Risk: liquidity stress, drawdown, model risk, scenario generation, capital allocation, and execution-aware portfolio construction.

## Handoff principle

Add breadth first, then improve metadata and deduplicate. The goal is a large, lawful, inspectable research corpus that a later agent can filter and curate.

## Current organized layout

Subject folders are grouped beneath these sections:

- `01-core-markets/` — market making, microstructure, arbitrage, execution, impact, portfolio, and risk.
- `02-derivatives/` — options, volatility, rates, futures, and derivatives infrastructure.
- `03-crypto/` — crypto strategies, DeFi, MEV, and on-chain research.
- `04-prediction-markets/` — sports betting and prediction markets.
- `05-systems/` — low latency, hardware, data infrastructure, replay, simulation, and market design.
- `06-data/` — market-data quality, alternative data, and news/sentiment.
- `07-ml-and-methodology/` — financial ML, reinforcement learning, causal methods, synthetic data, and backtesting.
- `08-special-topics/` — macro, surveillance, credit, numerical finance, MTF/LTF, blogs, and videos.
- `00-admin/` and `99-inbox/` are reserved for administration and uncategorized future material.

The master indexes remain at the `papers/` root so agents can discover them without searching through subfolders. Links in older notes may still use the former subject-folder paths; resolve them by checking the section folders above.

## Single-copy rule

Each PDF is stored once, in its primary subject folder. Do not cross-list or copy PDFs between folders; use topical indexes to reference items relevant to secondary subjects.
