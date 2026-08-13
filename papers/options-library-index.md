# Options, options market making, and volatility library

This expansion added a dedicated options research tree:

- `options-theory/` — pricing, hedging, implied-volatility surfaces, neural pricing
- `options-market-making/` — algorithmic quoting and market-making slides
- `volatility-trading/` — rough volatility, volatility options, implied-volatility roughness
- `options-arbitrage/` — reserved for parity, conversions, reversals, boxes, and surface arbitrage
- `options-data-infrastructure/` — reserved for OPRA, exchange feeds, symbology, Greeks, and surface construction
- `options-blogs-notes/` — public educational and practitioner pages rendered as PDFs
- `options-videos/` — public video and lecture watchlist

The overall archive now contains 117 verified PDFs. New options-related files were downloaded from arXiv, Oxford, ICE, MIT OpenCourseWare, Yale Open Courses, and public practitioner sources. Public lecture transcript material is stored in `options-videos/`. Every retained PDF passed the `%PDF-` signature check.

## Core-branch update — 2026-08-11

The volatility/options/market-making branch was rechecked and expanded with:

- rough-volatility-with-jumps calibration for volatility derivatives and VIX options;
- hedging under rough volatility using forward-variance instruments;
- adverse-selection-aware quoting and quote-information leakage;
- further dispersion, correlation, variance-swap, and VIX-skew research.

The complete archive now contains **227 verified PDFs**. Every retained PDF passed the `%PDF-` signature check.
