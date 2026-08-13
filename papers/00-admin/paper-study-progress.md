# Paper-study progress

Completed unique PDF contents: **29 / 211**.

## 2026-08-13 — Statistical Arbitrage in the U.S. Equities Market

- **Primary paper:** `papers/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.pdf`
- **SHA-256:** `c40eb1ad5af07234ad2cbcde491e2e781470b44c44b37c7f79b7cefc7106a97d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.ipynb`
- **Experiment/data:** deterministic synthetic one-factor, factor-neutral Ornstein–Uhlenbeck residual; trailing 60-observation beta and OU estimation; one-period delayed residual positions; 5 bp turnover cost. No external data downloaded.
- **Dataset priority used:** synthetic — the paper concerns U.S. equities and sector ETFs; no local dataset could faithfully reproduce its U.S.-equity test.
- **Result:** on the specified simulated OU process, the paper-style 1.25-entry / 0.50-exit rule produced 1.7310 cumulative net return and annualized Sharpe 2.58 after costs; this validates implementation mechanics only, not the paper's historical claims.
- **Related corpus links:** `papers/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.pdf`; `papers/01-core-markets/mean-reversion-pairs/03-ultra-high-frequency-ou-pairs.pdf`; `papers/01-core-markets/arbitrage/15-khandani-lo-quant-meltdown.pdf`; `papers/01-core-markets/arbitrage/16-khandani-lo-nber-version.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.ipynb` — executed 3 code cells with no errors; follow-up structural check found 0 error outputs and 2 embedded plots.

## 2026-08-13 — Cyclic Arbitrage in Decentralized Exchanges

- **Primary paper:** `papers/01-core-markets/arbitrage/03-cyclic-arbitrage-dex.pdf`
- **SHA-256:** `13220fdcc35c02f32fa8947eaa651464ceabfd11a5c0d5fffbf947f5e1559da9`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/03-cyclic-arbitrage-dex.ipynb`
- **Experiment/data:** deterministic synthetic three-pool constant-product AMM cycle; sequential reserve updates, numerical finite-size input optimization, 0.3% per-hop input fee, and 0.20 A fixed gas-equivalent cost. No external data downloaded.
- **Dataset priority used:** synthetic — the paper requires Ethereum/Uniswap V2 pool-state and receipt events; the available Binance Vision cache contains only `symbols.db` and cannot reproduce on-chain reserve dynamics.
- **Result:** the synthetic forward route had infinitesimal multiplier 1.427079 and a grid-optimal 53.80 A input yielding 10.2705 A net utility after fixed cost; the reverse route produced no positive gross utility.
- **Related corpus links:** `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`; `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`; `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf`; `papers/01-core-markets/arbitrage/13-quantitative-economics-amm.pdf`; `papers/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/03-cyclic-arbitrage-dex.ipynb` — executed 3 code cells with no errors; follow-up structural check found 0 error outputs and 2 embedded plots.

## 2026-08-13 — JACK THE RIPPLER: Arbitrage on the Decentralized Exchange of the XRP Ledger

- **Primary paper:** `papers/01-core-markets/arbitrage/04-jack-the-rippler-xrpl.pdf`
- **SHA-256:** `cb8860867a6660639c453d46aedbe8bd3819f4238946bc8ac2f875ba165512be`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/04-jack-the-rippler-xrpl.ipynb`
- **Experiment/data:** deterministic synthetic XRPL-style best-offer graph; Bellman–Ford detection on negative log-rate cycles, finite displayed-depth rejection, and 0.015 A fixed settlement cost. No external data downloaded.
- **Dataset priority used:** synthetic — the paper requires XRPL ledger offer, trustline, and payment-path state; local Binance Vision data contains only `symbols.db` and cannot reproduce it.
- **Result:** the forward cycle had post-fee rate product 1.113373; its best feasible 50.60 A input produced 5.7217 A net utility, while input over the 60 A depth cap was rejected.
- **Related corpus links:** `papers/01-core-markets/arbitrage/03-cyclic-arbitrage-dex.pdf`; `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`; `papers/05-systems/low-latency-systems/02-cointossx-matching-engine.pdf`; `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/04-jack-the-rippler-xrpl.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Non-Atomic Arbitrage in Decentralized Finance

- **Primary paper:** `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`
- **SHA-256:** `d575873850a5760319d1e059f1a0889dc4d2f069c8c208402638076bdd22add2`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.ipynb`
- **Experiment/data:** seeded synthetic two-venue cross-venue arbitrage with external hedge latency, two 8 bp fees, and $12 fixed gas cost. No external data downloaded.
- **Dataset priority used:** synthetic — Ethereum DEX and external-venue execution data are required; local Binance Vision holds only `symbols.db`.
- **Result:** a 30 bp synthetic spread had a $128 zero-latency baseline net profit on $100,000 notional; with volatility 0.006 and nine latency steps, the profitable fraction fell to 0.506.
- **Related corpus links:** `papers/01-core-markets/arbitrage/03-cyclic-arbitrage-dex.pdf`; `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`; `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf`; `papers/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Cross-Rollup MEV: Non-Atomic Arbitrage Across L2 Blockchains

- **Primary paper:** `papers/01-core-markets/arbitrage/06-cross-rollup-mev.pdf`
- **SHA-256:** `e4f04ae1ab11523dfe74a2452f16cb4e9dbe7ae28ff2b36d1583f6d4f8f7fb6d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/06-cross-rollup-mev.ipynb`
- **Experiment/data:** deterministic synthetic persistent net-spread series; consecutive qualifying blocks collapsed into unique opportunity episodes to illustrate the paper's LVR double-counting concern. No external data downloaded.
- **Dataset priority used:** synthetic — rollup state, DEX quotes, bridge state, and finality data are necessary; Binance Vision contains only `symbols.db`.
- **Result:** the executable notebook confirms that qualifying-block counts exceed persistence-adjusted episode counts for the constructed series; it is a bookkeeping illustration, not a live opportunity estimate.
- **Related corpus links:** `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`; `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`; `papers/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.pdf`.
- **Verification:** `python3 /tmp/e.py notebooks/paper-studies/01-core-markets/arbitrage/06-cross-rollup-mev.ipynb` — executed 1 code cell with no errors and embedded its plot.

## 2026-08-13 — Flash Boys 2.0: Frontrunning, Transaction Reordering, and Consensus Instability in Decentralized Exchanges

- **Primary paper:** `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`
- **SHA-256:** `4e8fd09b4655205d37f98eefc3cca038fdc8a12b34648ac2a26a2dd1ef63bdcd`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/07-flash-boys-2.ipynb`
- **Experiment/data:** deterministic synthetic two-bot priority-gas-auction approximation: exponential block stopping time, delayed observation, 12.5% rate-limited self-replacement, normalized opportunity value, and 20% partial all-pay loss; sealed-bid baseline plus equal/asymmetric-latency and longer-block-duration sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — the paper measures historical Ethereum mempool, DEX, and on-chain events; the local Binance Vision directory contains only `symbols.db` and cannot reproduce that evidence.
- **Result:** with the capped reactive policy, faster observation latency raised bot 0 mean payoff from 0.3995 under equal latency to 0.5999 under asymmetric latency; tripling expected block duration lowered both mean payoffs without making either negative, so the stronger unprofitability hypothesis was not supported.
- **Related corpus links:** `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`; `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf`; `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `papers/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/07-flash-boys-2.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Learning to Guide a Saturation-Based Theorem Prover

- **Primary paper:** `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf` — filename/placement mismatch: the PDF is TRAIL, not a DeFi-cost study.
- **SHA-256:** `0ce6fd19a9dec34cc40ac065fab2ff814fc6ac5f12d14b31b590c0e5a184dd9d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/08-defi-costs-arbitrage.ipynb`
- **Experiment/data:** deterministic synthetic saturation-style clause-selection task; scalar softmax policy trained with successful-short-trajectory REINFORCE update, uniform baseline, and reversed-weight-signal failure case. No external data downloaded.
- **Dataset priority used:** none — this is an automated-theorem-proving paper, not a crypto market-data study.
- **Result:** the learned policy solved 0.050 of matched held-out toy tasks versus 0.005 for uniform selection, then solved 0.000 when the learned weight signal was reversed; this illustrates guidance and its distribution-shift brittleness, not TRAIL benchmark performance.
- **Related corpus links:** `papers/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.pdf`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/08-defi-costs-arbitrage.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — On the Running Time of the Shortest Programs

- **Primary paper:** `papers/01-core-markets/arbitrage/09-optimal-statistical-arbitrage.pdf` — filename/placement mismatch: the PDF concerns Busy Beaver machines, not statistical arbitrage.
- **SHA-256:** `76bee93f8334181fde87035ff4f4d51733acf91889dba561eef81590f517cf43`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/09-optimal-statistical-arbitrage.ipynb`
- **Experiment/data:** exact enumeration of 104,976 two-working-state binary-tape transition tables with a halt state; 5/6/20/100-transition cap sensitivity. No external data downloaded.
- **Dataset priority used:** none — this is a computability-theory paper, not a crypto market-data study.
- **Result:** under the explicit implemented convention, the 100-step enumeration found a four-one champion first halting in six transitions; cap five missed it, while caps at least six recovered it. This demonstrates cap sensitivity, not a general result on shortest-program running time.
- **Related corpus links:** `papers/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.pdf` (broad computational-method relation only).
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/09-optimal-statistical-arbitrage.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Supernova neutrino halo and the suppression of self-induced flavor conversion

- **Primary paper:** `papers/01-core-markets/arbitrage/10-optimal-mean-reversion.pdf` — filename/placement mismatch: the PDF concerns neutrino-halo transport, not mean reversion.
- **SHA-256:** `3a696160cd0ac60fd438b6a2bf5aeb5463f3d4b3d21cfb95446319ed30fe9183`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/10-optimal-mean-reversion.ipynb`
- **Experiment/data:** deterministic numerical integration of the paper's Eq. (1) with truncated power-law Eq. (3) intensity: steep $p=6$ baseline, wide-angle $p=3$ sensitivity, and core-only angular-domain ablation. No external data downloaded.
- **Dataset priority used:** none — this is a supernova-neutrino paper, not a crypto market-data study.
- **Result:** the large-radius angular-moment slope was approximately -1.01 for the wide-angle $p=3$ construction versus -1.99 for $p=6$ and -2.00 after core-only ablation; this illustrates the angular-tail mechanism but does not reproduce flavor stability.
- **Related corpus links:** `papers/07-ml-and-methodology/synthetic-data/01-agent-based-matching-engine.pdf` (broad simulation-method relation only).
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/10-optimal-mean-reversion.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Automated Market Making and Loss-Versus-Rebalancing

- **Primary paper:** `papers/01-core-markets/arbitrage/13-quantitative-economics-amm.pdf`
- **SHA-256:** `90c57c7785b696964ecaff0d0720cea79294713218c13e3f2b2b3cbad5295636`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/13-quantitative-economics-amm.ipynb`
- **Experiment/data:** seeded synthetic driftless geometric-Brownian constant-product AMM paths; Theorem 1 / Example 3 LVR formula compared with a predictable left-point discrete rebalancing portfolio under 32/252/4,032 steps and an 80%/160% volatility sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — the paper's validation requires joint Uniswap v2 pool-event and Binance price data; the local Binance Vision cache contains only `symbols.db`.
- **Result:** at 80% annual volatility, mean formula LVR was 0.07668 of initial pool value on the 4,032-step paths and mean absolute discrete-hedge identity error fell from 0.01552 at 32 steps to 0.00138; 160% volatility raised mean formula LVR to 0.27465. This validates the simplified model identity and discretization behavior, not the paper's on-chain empirical claims.
- **Related corpus links:** `papers/01-core-markets/arbitrage/03-cyclic-arbitrage-dex.pdf`; `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`; `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`; `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/03-cyclic-arbitrage-dex.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/13-quantitative-economics-amm.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Pairs Trading: Performance of a Relative Value Arbitrage Rule

- **Primary paper:** `papers/01-core-markets/arbitrage/14-gatev-pairs-trading-author-copy.pdf`
- **SHA-256:** `b2d80d7cfe73aafe1af4133680fd5b571c394825c4d41d6e19c87d8a6fb94f01`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/14-gatev-pairs-trading-author-copy.ipynb`
- **Experiment/data:** seeded synthetic 60-asset universe with 252-day formation and 126-day trading windows; normalized-price squared-distance matching, one-day-delayed two-standard-deviation convergence trades, one-dollar long/short legs, 10 bp per-side costs, random-pair comparator, 3-sigma sensitivity, and no-mean-reversion failure case. No external data downloaded.
- **Dataset priority used:** synthetic — the paper uses CRSP daily total-return prices, liquidity screening, dividends, delistings, and short-selling assumptions; no local dataset can reproduce those inputs.
- **Result:** all ten selected pairs were planted close substitutes and their mean net P&L was 0.01428 per committed dollar, versus -0.00842 for random pairs; the 3-sigma sensitivity yielded 0.00585 and the no-mean-reversion case 0.00433. This validates synthetic selection/state mechanics only, not the paper’s historical excess returns.
- **Related corpus links:** `papers/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.pdf`; `papers/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.pdf`; `papers/01-core-markets/mean-reversion-pairs/03-ultra-high-frequency-ou-pairs.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/14-gatev-pairs-trading-author-copy.ipynb` — executed 3 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — What Happened To The Quants In August 2007?: Evidence from Factors and Transactions Data

- **Primary paper:** `papers/01-core-markets/arbitrage/15-khandani-lo-quant-meltdown.pdf`
- **SHA-256:** `391011ef41c493492df2f6f8c0dc872cb8166579be2cc6b2390ec55b332272ea`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/15-khandani-lo-quant-meltdown.ipynb`
- **Experiment/data:** seeded 200-asset, 20,000-observation synthetic implementation of the Eq. (3) one-day-lag contrarian weights, q-day forward profits, and Eq. (12) holding-period mechanism. It compares liquidity-only rho=0, intermediate rho=0.10, and strong-momentum rho=0.50 regimes after a 500-observation burn-in. No external data downloaded.
- **Dataset priority used:** synthetic — the paper's evidence requires S&P 1500/Compustat factor inputs and TAQ transactions data; no local dataset can reproduce its 1995-2007 liquidity measurements.
- **Result:** Eq. (12) gave intermediate-rho normalized expected profit -0.06250 at one day and 0.15229 at ten days; the finite simulation moved from -0.000004 to 0.000004, while the rho=0.50 failure regime remained negative through ten days (ending -0.000195). This illustrates the stated mechanism, not the August-2007 event.
- **Related corpus links:** `papers/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.pdf`; `papers/01-core-markets/arbitrage/14-gatev-pairs-trading-author-copy.pdf`; `papers/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/15-khandani-lo-quant-meltdown.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — What Happened To The Quants In August 2007?: Evidence from Factors and Transactions Data (NBER Working Paper 14465)

- **Primary paper:** `papers/01-core-markets/arbitrage/16-khandani-lo-nber-version.pdf`
- **SHA-256:** `b19ee3fdf214ef228bda972e14ec3c092ab95ba30921a3f57e7adfa2d3d3f023`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/16-khandani-lo-nber-version.ipynb`
- **Experiment/data:** seeded 1,000-asset synthetic five-factor-decile universe; daily Eq. (1a) return and Eq. (1b) turnover cross-sectional R-squared diagnostics over 60 days, with a five-day concentrated factor-aligned unwind, partial reversal, and otherwise identical no-unwind ablation. No external data downloaded.
- **Dataset priority used:** synthetic — the NBER paper requires point-in-time Compustat/CRSP factor inputs, S&P 1500 membership, and TAQ transactions data; no local dataset can reproduce those observations.
- **Result:** event-window mean return-regression R-squared was 0.99951 and turnover-regression R-squared 0.48033, versus normal means 0.00564 and 0.00466; the no-unwind means remained 0.00542 and 0.00499. This confirms diagnostic response to engineered concentration, not evidence of 2007 deleveraging.
- **Related corpus links:** `papers/01-core-markets/arbitrage/15-khandani-lo-quant-meltdown.pdf`; `papers/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/15-khandani-lo-quant-meltdown.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/16-khandani-lo-nber-version.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Quantifying Blockchain Extractable Value: How dark is the forest?

- **Primary paper:** `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`
- **SHA-256:** `37f05b397525c8bf1acc64adb66a25b712302775ace13ce1b96124e312827358`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.ipynb`
- **Experiment/data:** safe seeded synthetic post-hoc transaction-ledger diagnostic for the paper's same-block sandwich order, common-adversary, asset round-trip, and 90-110% amount-match heuristic; 20% amount-band sensitivity and cross-block exclusion failure case. No external data downloaded or transactions constructed/submitted.
- **Dataset priority used:** synthetic — the paper needs decoded historical Ethereum blocks and DEX/lending protocol events; the inspected local Binance Vision cache contains only `symbols.db`.
- **Result:** the 10% paper band detected one constructed pattern with $1.20 synthetic adversary-leg profit; widening to 20% detected two patterns totaling $1.50, while a cross-block candidate remained excluded. This validates the classifier boundary only, not BEV prevalence or profitability.
- **Related corpus links:** `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`; `papers/01-core-markets/arbitrage/13-quantitative-economics-amm.pdf`; `papers/01-core-markets/arbitrage/20-demystifying-defi-mev-flashbots.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/07-flash-boys-2.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — SoK: Decentralized Finance (DeFi)

- **Primary paper:** `papers/01-core-markets/arbitrage/18-sok-decentralized-finance.pdf`
- **SHA-256:** `9079375c121a8033457a952b58b5dc2fb6f2ad9d94ba9ba247b1994b127c5b2c`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/18-sok-decentralized-finance.ipynb`
- **Experiment/data:** deterministic expected-value illustration of the SoK's atomic technical versus non-atomic economic security distinction: $100 gross value, $5 atomic gas, $30 non-atomic committed cost, probability sweep, and p=20% failure case. No external data downloaded.
- **Dataset priority used:** synthetic — this is a security taxonomy paper; the local Binance Vision directory contains only `symbols.db` and is not evidence for protocol security.
- **Result:** the atomic successful-or-revert case yields $95 under the stated convention; the non-atomic candidate breaks even at 30% success probability, earns $20 at 50%, and loses $10 at 20%. This illustrates the taxonomy, not a protocol exploit or security assessment.
- **Related corpus links:** `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `papers/01-core-markets/arbitrage/13-quantitative-economics-amm.pdf`; `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/18-sok-decentralized-finance.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Maximal Extractable Value in Decentralized Finance: Taxonomy, Detection, and Mitigation

- **Primary paper:** `papers/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.pdf`
- **SHA-256:** `16f89f77320cd161095cb0630ee3528811b0f45e14a3b8963dcb58cb9fd298e8`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.ipynb`
- **Experiment/data:** deterministic synthetic decoded-swap-event diagnostic comparing a consecutive-triple sandwich rule against an all-ordered-triples rule, with 10% baseline and 25% amount-tolerance sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — the local Binance Vision directory contains only `symbols.db`, not Ethereum events or a lawful protocol-security dataset.
- **Result:** the consecutive rule detects 1 of 3 constructed patterns at 10%; allowing nonconsecutive ordered legs detects 2, while a 25% band admits all 3 including the deliberately mismatched candidate. This illustrates lower-bound/precision-recall tension, not real attack prevalence.
- **Related corpus links:** `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.ipynb`; `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`; `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Demystifying DeFi MEV Activities in Flashbots Bundle

- **Primary paper:** `papers/01-core-markets/arbitrage/20-demystifying-defi-mev-flashbots.pdf`
- **SHA-256:** `0e6e2f2a43aa717f8be3516d1cfd896b12108f6f7b275126d0b3c87e8216de2e`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/20-demystifying-defi-mev-flashbots.ipynb`
- **Experiment/data:** deterministic synthetic transaction-transfer example contrasting naive opposite-direction transfer pairing against a known-AMM-aware Swap rule, including the paper's one-leg zero-cost-output failure mode. No external data downloaded.
- **Dataset priority used:** synthetic — the local Binance Vision directory contains only `symbols.db`, not Ethereum execution traces or Flashbots bundle records.
- **Result:** AMM context removes the constructed false-positive pair, improving synthetic precision from 0.50 to 1.00; both rules retain 0.50 recall because neither identifies the one-leg failure case. This illustrates action-identification trade-offs, not ActLifter replication.
- **Related corpus links:** `papers/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.ipynb`; `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `papers/01-core-markets/arbitrage/07-flash-boys-2.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/20-demystifying-defi-mev-flashbots.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — The Writing is on the Wall: Analyzing the Boom of Inscriptions and its Impact on EVM-compatible Blockchains

- **Primary paper:** `papers/01-core-markets/arbitrage/22-writing-on-the-wall-rollups.pdf`
- **SHA-256:** `a6124b6adf544746a20daed256e1b46b8d38e741e9c1d1e80b77f9aceaff041a`
- **Identical local aliases:** `papers/03-crypto/onchain-data/inscriptions-boom-2405.15288.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/22-writing-on-the-wall-rollups.ipynb`
- **Experiment/data:** deterministic synthetic EVM calldata diagnostic implementing the paper’s `data:` prefix criterion, strict JSON parsing, protocol–tick aggregation, and non-self-transfer retention. No external data downloaded.
- **Dataset priority used:** synthetic — the local Binance Vision directory contains only `symbols.db`, which is unrelated to EVM calldata or rollup transaction data.
- **Result:** four prefix candidates become two valid protocol–tick identifiers; one valid non-self-transfer is retained. Prefix-only counting includes two malformed/incomplete payloads, illustrating a specificity versus format-coverage boundary rather than chain-level prevalence.
- **Related corpus links:** `papers/03-crypto/onchain-data/inscriptions-boom-2405.15288.pdf`; `papers/03-crypto/onchain-data/17-quantifying-blockchain-extractable-value.pdf`; `papers/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/22-writing-on-the-wall-rollups.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Towards a Formal Foundation for Blockchain ZK Rollups

- **Primary paper:** `papers/01-core-markets/arbitrage/23-formal-foundation-rollups.pdf`
- **SHA-256:** `91adb834e6cf1485ef3ad3ea964b05ebca2d90cea1fd8cb5f5e936b4dea94a03`
- **Identical local aliases:** `papers/03-crypto/crypto-native-strategies/formal-l2-forced-queue-2406.16219.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/arbitrage/23-formal-foundation-rollups.ipynb`
- **Experiment/data:** deterministic finite-state forced-queue trace comparing immediate blacklist activation with a queued blacklist policy. No external data downloaded.
- **Dataset priority used:** synthetic — no market dataset applies to formal ZK-rollup security mechanisms.
- **Result:** immediate blacklisting freezes the constructed `alice_tx` queue head after one step; a queued policy finalizes `alice_tx`, activates the policy, and finalizes `bob_tx` in three steps. This illustrates a stated queue-ordering invariant, not Alloy verification.
- **Related corpus links:** `papers/01-core-markets/arbitrage/22-writing-on-the-wall-rollups.pdf`; `papers/03-crypto/crypto-native-strategies/formal-l2-forced-queue-2406.16219.pdf`; `papers/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/arbitrage/23-formal-foundation-rollups.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Optimal Execution with Dynamic Order Flow Imbalance

- **Primary paper:** `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`
- **SHA-256:** `01c9b991b6dd87701ba57ff84d85c2dc5ab8ff79f6824b623982f420c84baf88`
- **Identical local aliases:** `papers/01-core-markets/execution-and-signals/03-optimal-execution-dynamic-ofi.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.ipynb`
- **Experiment/data:** seeded 1,000-path synthetic Euler–Maruyama simulation of the paper’s linear OFI footprint and quadratic impact/information/inventory costs; compares VWAP to a stated non-paper sign-sensitive feedback proxy and an `η=0` ablation. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision contains only `symbols.db` and has no order-flow dataset applicable to this equity/LOB execution model.
- **Result:** normalized mean costs were 4.9380 for VWAP, 4.9082 for the feedback proxy, and 4.7251 when its footprint was disabled; all paths force-liquidated at the terminal step. This is a mechanism illustration, not a calibrated HJB/Riccati optimum.
- **Related corpus links:** `papers/01-core-markets/execution-scheduling/01-optimal-execution-dynamic-ofi.pdf`; `papers/01-core-markets/market-making-microstructure/lob-resiliency-1602.00731.pdf`; `papers/01-core-markets/arbitrage/15-khandani-lo-quant-meltdown.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Market Impact in Trader-Agents: Adding Multi-Level Order-Flow Imbalance-Sensitivity to Automated Trading Systems

- **Primary paper:** `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`
- **SHA-256:** `433fde20d7c4ff39a1530e032c36bafc759437393290aaf5d0a111767e538328`
- **Identical local aliases:** `papers/07-ml-and-methodology/ml-trading-signals/01-multilevel-ofi-trader-agents.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.ipynb`
- **Experiment/data:** deterministic synthetic implementation of the paper’s depth-normalized, geometrically decayed MLOFI offset for `f=(0,100,2)`, comparing level-one-only against three-level aggregation and varying decay. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision contains only `symbols.db`, not a LOB depth-update feed.
- **Result:** level-one offset remains 0 across all decay choices; three-level offsets are 12.7500, 20.6400, and 24.6525 for decay .5, .8, and .95. This illustrates deeper-book detection and parameter sensitivity, not predictive impact or agent profitability.
- **Related corpus links:** `papers/07-ml-and-methodology/ml-trading-signals/01-multilevel-ofi-trader-agents.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `papers/01-core-markets/market-making-microstructure/lob-resiliency-1602.00731.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — TimeMixer: Decomposable Multiscale Mixing for Time Series Forecasting

- **Primary paper:** `papers/01-core-markets/execution-scheduling/multiscale-timemixer-2405.14616.pdf`
- **SHA-256:** `a599b338e44af70d8e9c87be3c5417bde7864b2c92074e1346703f3e2b641e3d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/execution-scheduling/multiscale-timemixer-2405.14616.ipynb`
- **Experiment/data:** seeded synthetic one-step forecasting diagnostic implementing average-pooling scales and FMM-style out-of-sample forecast ensembling through ordinary ridge predictors; compares fine-only, two-scale, and three-scale predictions under chronological splits, plus an unseen fast-cycle regime-shift failure case. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision contains only `symbols.db`, not time-series data applicable to this experiment.
- **Result:** test MSE was 0.04360 for fine-only, 0.04350 for two scales, and 0.04343 for three scales; the unseen frequency shift raised the three-scale error to 0.21801. This is a simplified multiscale-ensemble illustration, not a trained TimeMixer or market-forecasting result.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `papers/07-ml-and-methodology/macro-econometrics/bayesian-context-tree-time-series-2106.03023.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/execution-scheduling/multiscale-timemixer-2405.14616.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Limit-Order Book Resiliency after Effective Market Orders: Spread, Depth and Intensity

- **Primary paper:** `papers/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.pdf`
- **SHA-256:** `340f38e2bab5eb9d1ea42e6abdb93e03de78bbf61a246565094ebfa972928eda`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.ipynb`
- **Experiment/data:** seeded synthetic effective-market-order event study implementing the paper’s Fourier Flexible Form intraday spread normalization and best-limit-update event-time normalization; compares raw, FFF with six and two harmonics, and a constant-factor failure case. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision contains only `symbols.db`, not applicable LOB update data.
- **Result:** FFF-$P=6$ synthetic spread rose to 173.76 at the first post-event update and fell to 103.04 by update 20; omitting intraday adjustment ended at 103.55. This validates the measurement mechanics on constructed data, not the paper’s Shenzhen resiliency estimates.
- **Related corpus links:** `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Market Making under a Weakly Consistent Limit Order Book Model

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/05-law-viens-weakly-consistent-lob.pdf`
- **SHA-256:** `c2ba70560c71c6ba3008dbd510621f07314a644197ba9f01993162f6860d1349`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/05-law-viens-weakly-consistent-lob.ipynb`
- **Experiment/data:** seeded 2,000-path synthetic mark-to-market diagnostic coupling market-order direction to post-event price jumps; compares direction-consistent co-jumps, independent directions, and an 80%-correct sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision contains only `symbols.db`, not LOB event data suitable for this model.
- **Result:** independent price jumps raise mean terminal wealth by 399.8 synthetic units and even 80%-correct direction by 158.6 versus the consistent baseline. This illustrates phantom wealth from direction violations, not the paper’s HJBQVI or calibrated 49–63% overstatement.
- **Related corpus links:** `papers/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.pdf`; `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/05-law-viens-weakly-consistent-lob.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Simulating and Analyzing Order Book Data: The Queue-Reactive Model

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/06-queue-reactive-model.pdf`
- **SHA-256:** `1da383203ad6591aff589171a8b62697a04e0c5bf26e554a95975a02957990b1`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/06-queue-reactive-model.ipynb`
- **Experiment/data:** seeded synthetic one-queue state-dependent birth-death simulation, compared with a constant-rate ablation and low-initial-queue sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision contains only `symbols.db`, not LOB depth updates.
- **Result:** state-dependent departure rates stabilize the constructed queue differently from the constant-rate process; neither creates reference-price changes or validates the Euronext calibration.
- **Related corpus links:** `papers/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.pdf`; `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`; `papers/01-core-markets/market-making-microstructure/05-law-viens-weakly-consistent-lob.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/06-queue-reactive-model.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Seven-Year WMAP Observations: Galactic Foreground Emission

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/07-trade-arrival-quote-imbalance.pdf`
- **SHA-256:** `238230cc8e5fd6b41a19ed093857d6cd21ee03a5c81a8e737f3997c07230f839`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/07-trade-arrival-quote-imbalance.ipynb`
- **Experiment/data:** seeded synthetic linear foreground-template subtraction, compared with no cleaning and omitted-template failure. No external data downloaded.
- **Dataset priority used:** synthetic.
- **Result:** two-template cleaning lowers constructed held-out residual MSE; omitted-template cleaning leaves contamination. The PDF is astrophysics content despite its market-microstructure filename, so no trading conclusion is drawn.
- **Related corpus links:** none; no topical index changed because the document’s actual subject is unrelated to the corpus topic.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/07-trade-arrival-quote-imbalance.ipynb` — executed 2 code cells with no errors.

## 2026-08-13 — The Price Impact of Order Book Events

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.pdf`
- **SHA-256:** `40d1d5f0baf7944a1b9f4c12d3644038e657acf4a3dfb500b2057c2269edd25f`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.ipynb`
- **Experiment/data:** seeded synthetic OFI/depth linear-impact regression with OFI-only baseline. Dataset priority: synthetic.
- **Result:** depth-normalized OFI improves synthetic fit; this is not a NYSE TAQ replication.
- **Related corpus links:** `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.ipynb` — executed 2 code cells with no errors.

## 2026-08-13 — Queue Imbalance as a One-Tick-Ahead Price Predictor

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`
- **SHA-256:** `a5051285adfe2d8a2d7f46a758486f357d556a46a964bc89b245de7e7a0bc338`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.ipynb`
- **Experiment/data:** seeded synthetic chronological logistic imbalance classifier versus majority baseline. Dataset priority: synthetic.
- **Result:** imbalance beats majority on constructed labels; not empirical predictability.
- **Related corpus links:** `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`; `papers/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.ipynb` — executed 2 code cells with no errors.

## 2026-08-13 — High-frequency Trading in a Limit Order Book

- **Primary paper:** `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`
- **SHA-256:** `71751ee86de4987a3ae399b6ccecd08355574caf6d609920d01dfda9bf411bc1`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`
- **Experiment/data:** seeded synthetic reservation-price inventory skew and doubled-risk-aversion sensitivity. Dataset priority: synthetic.
- **Result:** higher risk aversion increases constructed inventory skew; no fill/PnL validation.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/05-law-viens-weakly-consistent-lob.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb` — executed 2 code cells with no errors.
