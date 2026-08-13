# Low-latency trading systems map

## Data acquisition and vendors

- [Databento tick data](https://databento.com/tick-data) — normalized L1/L2/L3, PCAPs, nanosecond timestamps, CME/Nasdaq/ICE/options coverage.
- [Polygon/Massive stock API](https://polygon.io/docs/rest/stocks/overview) — REST/WebSocket and flat-file access.
- [Nasdaq TotalView ITCH](https://www.nasdaqtrader.com/Trader.aspx?id=Totalview) — official depth-feed documentation.
- [CME market-data APIs](https://www.cmegroup.com/market-data/market-data-api.html) — official futures/options material.
- [LOBSTER](https://lobsterdata.com/) — academic reconstructed order books.
- [Oxford-Man realized volatility](https://realized.oxford-man.ox.ac.uk/) — realized-volatility data.

## Storage and replay design

- Preserve raw packets/events in immutable append-only logs with checksums, venue sequence numbers, and timestamps.
- Store research data in partitioned Parquet/Arrow by venue/date/symbol with schema and reference-data lineage.
- Keep hot book and position state in memory; use compact snapshots for recovery rather than placing a database on the matching clock.
- Use one canonical event stream, deterministic sequencing, periodic snapshots, and the same handlers for live and replay.
- Separate the latency-critical single-writer path from durable replication, analytics, and feature computation.

## Distributed architecture

- Feed handlers decode venue protocols while preserving exchange sequence and venue timestamps.
- Normalization creates a canonical event schema without discarding venue-specific fields.
- Strategies consume immutable events and emit versioned decisions.
- Risk and order management stay on the synchronous path; reporting consumes asynchronous projections.
- Use idempotent order IDs, bounded queues, backpressure, circuit breakers, and explicit recovery states.
- Use PTP/chrony clock discipline, hardware/kernel timestamping, and latency histograms.

## Implementation resources

- [LMAX architecture slides](https://qconlondon.com/london-2017/system/files/presentation-slides/lmax-architecture.pdf)
- [Aeron](https://github.com/real-logic/aeron)
- [LMAX Disruptor](https://lmax-exchange.github.io/disruptor/)
- [Chronicle Queue](https://github.com/OpenHFT/Chronicle-Queue)
- [DPDK Programmer’s Guide](https://doc.dpdk.org/guides/prog_guide/)
- [hftbacktest](https://github.com/nkaz001/hftbacktest)
- [QuantReplay](https://www.quodfinancial.com/quantreplay-open-source-trading-simulator/)

## Operational controls

Measure feed-to-decision, decision-to-wire, wire-to-ack, fill-to-risk, and recovery separately. Track p50/p95/p99/p99.9, drops, sequence gaps, clock skew, queue depth, rejects, stale books, and replay divergence. Test duplicates, out-of-order packets, partial fills, halts, auctions, mass cancels, failover, and corrupted snapshots.

The library now contains **201 validated PDFs**. Vendor and implementation links are recorded separately because many are documentation, APIs, or licensed data rather than papers.
