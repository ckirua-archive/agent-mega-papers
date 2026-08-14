# Paper-study progress

Completed unique PDF contents: **56 / 211**.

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

## 2026-08-13 — Optimal market making

- **Primary paper:** `papers/01-core-markets/market-making/02-gueant-optimal-market-making.pdf`
- **SHA-256:** `fb61c0cbb5532f35b47aa3aac119e8feaadf9d5926d62619f50a2a7a87cf079e`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/02-gueant-optimal-market-making.ipynb`
- **Experiment/data:** deterministic finite-inventory Model-B ODE illustration using symmetric exponential fill intensities; baseline $\gamma=0.10$, doubled-risk $\gamma=0.20$, and a zero running-and-terminal-inventory-cost failure case. No external data downloaded.
- **Dataset priority used:** synthetic — the paper's model is theoretical and local Binance Vision state contains only `symbols.db`, not market microstructure or fill data.
- **Result:** at $q=+4$, doubling $\gamma$ raised synthetic absolute ask-minus-bid skew from 1.1430 to 1.8259; removing both inventory costs left 0.0011 residual skew from finite-inventory boundary coupling, not an empirical result.
- **Related corpus links:** `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`; `papers/01-core-markets/market-making/03-gueant-lehalle-inventory-risk.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/02-gueant-optimal-market-making.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 2 embedded plots.

## 2026-08-13 — Dealing with the Inventory Risk: A solution to the market making problem

- **Primary paper:** `papers/01-core-markets/market-making/03-gueant-lehalle-inventory-risk.pdf`
- **SHA-256:** `e3d8348e0a3ac0599d30ea56ac7420161979b74b0ddbb788d6800779366f6912`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/03-gueant-lehalle-inventory-risk.ipynb`
- **Experiment/data:** exact matrix-exponential solution of the finite-inventory transformed linear ODE with paper-scale synthetic parameters; baseline, doubled-volatility, and tightened-limit sensitivities. No external data downloaded.
- **Dataset priority used:** synthetic — this is a theoretical fill-intensity model; local Binance Vision state contains only `symbols.db`, not quote/fill data.
- **Result:** at $q=+1$, baseline synthetic ask-minus-bid skew was -0.3552 ticks and high volatility increased its magnitude to 0.4724 ticks; a $Q=2$ limit produced -3.6666 ticks, demonstrating non-uniform boundary effects rather than empirical performance.
- **Related corpus links:** `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`; `papers/01-core-markets/market-making/02-gueant-optimal-market-making.pdf`; `notebooks/paper-studies/01-core-markets/market-making/02-gueant-optimal-market-making.ipynb`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/03-gueant-lehalle-inventory-risk.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A New Quantitative Two Weight Theorem for the Hardy–Littlewood Maximal Operator

- **Primary paper:** `papers/01-core-markets/market-making/04-market-making-alpha.pdf`
- **SHA-256:** `ab07dd6414fa3b437a2709f3421e3e55bff1ce13a56993b5cece253c226949ef`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/04-market-making-alpha.ipynb`
- **Experiment/data:** finite-grid uncentered Hardy–Littlewood maximal-operator diagnostic on a deterministic smooth synthetic signal with an isolated spike and a spike-removal ablation. No external data downloaded.
- **Dataset priority used:** none — this PDF is harmonic analysis, not market making; local Binance Vision state is irrelevant.
- **Result:** the finite-grid transform raised synthetic $L^2$ norm from 0.328138 to 0.482932, and removing the spike reduced its local maximal value from 2.1500 to 0.2801; this is a definition-level diagnostic, not verification of the paper's two-weight theorem.
- **Related corpus links:** none supported by topic. `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf` is a path neighbor only; `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-oos-generalization.pdf` is a separate validation reference.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/04-market-making-alpha.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Optimal Execution of Portfolio Transactions

- **Primary paper:** `papers/01-core-markets/market-making/23-almgren-chriss-optimal-execution.pdf`
- **SHA-256:** `7330f244a8ba7e6ec6817edf62f43ab105ba8a29ef646661333a9b3daab7dd1a`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/23-almgren-chriss-optimal-execution.ipynb`
- **Experiment/data:** deterministic discrete linear-temporary-impact mean–variance optimization with baseline, high-risk-aversion, and risk-neutral equal-slicing ablation. No external data downloaded.
- **Dataset priority used:** synthetic — the paper is a theoretical execution model and local Binance Vision state contains only `symbols.db`, not a suitable execution dataset.
- **Result:** increasing synthetic risk aversion raised the first sale from 98,867.4 to 270,158.4 shares, lowered the cost-variance proxy from 78,895,771.71 to 22,794,006.08, and raised temporary cost from 237,678.04 to 624,753.39; no empirical execution conclusion follows.
- **Related corpus links:** `papers/01-core-markets/market-making/25-volume-dependent-almgren-chriss.pdf`; `papers/01-core-markets/market-making/26-robust-almgren-chriss-execution.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `notebooks/paper-studies/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.ipynb`; `papers/01-core-markets/market-making/03-gueant-lehalle-inventory-risk.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/23-almgren-chriss-optimal-execution.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Exact solutions for optimal execution of portfolio transactions and the Riccati equation

- **Primary paper:** `papers/01-core-markets/market-making/24-exact-optimal-execution-portfolios.pdf`
- **SHA-256:** `47b79ec0f4b5e01dbc13ad159222ad0fb2f648c912c9cd851ac12a2f30926b3c`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/24-exact-optimal-execution-portfolios.ipynb`
- **Experiment/data:** deterministic Eq. (22) exponential-impact exact trajectory compared with an independent finite-difference solve of Eq. (2); faster-schedule sensitivity and an incorrect constant-coefficient ablation. No external data downloaded.
- **Dataset priority used:** synthetic — the paper is theoretical; local Binance Vision state contains only `symbols.db`, not a suitable execution dataset.
- **Result:** formula-versus-boundary-value maximum discrepancies were 1.669 shares (baseline) and 1.284 shares (faster schedule) on a one-million-share synthetic order, while wrongly ignoring time variation produced 32,815.9 shares maximum error; no empirical execution conclusion follows.
- **Related corpus links:** `papers/01-core-markets/market-making/23-almgren-chriss-optimal-execution.pdf`; `notebooks/paper-studies/01-core-markets/market-making/23-almgren-chriss-optimal-execution.ipynb`; `papers/01-core-markets/market-making/25-volume-dependent-almgren-chriss.pdf`; `papers/01-core-markets/market-making/26-robust-almgren-chriss-execution.pdf`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/24-exact-optimal-execution-portfolios.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — An optimal execution problem in the volume-dependent Almgren–Chriss model

- **Primary paper:** `papers/01-core-markets/market-making/25-volume-dependent-almgren-chriss.pdf`
- **SHA-256:** `a799e6237beedba466921046485b2b1dfcd7e12e5de51dd292c09717c8eddf06`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/25-volume-dependent-almgren-chriss.ipynb`
- **Experiment/data:** deterministic known-volume, risk-neutral static VWAP benchmark for the paper’s $\int x_t^2/v_t\,dt$ temporary-impact proxy; U-shaped-volume versus equal-time comparison and flat-volume ablation. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision state contains only `symbols.db`, not suitable execution volume/fill data.
- **Result:** static VWAP lowered the synthetic U-shaped-volume impact proxy by 11.18% versus equal-time slicing; with flat volume, the schedules and costs were identical. This does not evaluate the paper’s adaptive strategy or empirical execution performance.
- **Related corpus links:** `papers/01-core-markets/market-making/23-almgren-chriss-optimal-execution.pdf`; `notebooks/paper-studies/01-core-markets/market-making/23-almgren-chriss-optimal-execution.ipynb`; `papers/01-core-markets/market-making/24-exact-optimal-execution-portfolios.pdf`; `notebooks/paper-studies/01-core-markets/market-making/24-exact-optimal-execution-portfolios.ipynb`; `papers/01-core-markets/market-making/26-robust-almgren-chriss-execution.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/25-volume-dependent-almgren-chriss.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Robust Strategies for Optimal Order Execution in the Almgren–Chriss Framework

- **Primary paper:** `papers/01-core-markets/market-making/26-robust-almgren-chriss-execution.pdf`
- **SHA-256:** `b83964468b0da10ab3c818e45d3782c7a10ca944db3f6dadaa0d1f5320e9bf91`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/26-robust-almgren-chriss-execution.ipynb`
- **Experiment/data:** deterministic implementation of the paper’s Bachelier mean–variance Eq. (6) inventory path, with baseline/high-risk sensitivity and zero-risk linear-liquidation ablation. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision state contains only `symbols.db`, not a suitable execution dataset.
- **Result:** high synthetic risk left 105,670.9 shares at mid-horizon versus 396,639.1 baseline and raised the first-10%-horizon sale from 149,703.6 to 360,713.3 shares; zero risk yielded exactly linear liquidation. This does not establish Theorem 1 robustness across martingale laws.
- **Related corpus links:** `papers/01-core-markets/market-making/23-almgren-chriss-optimal-execution.pdf`; `notebooks/paper-studies/01-core-markets/market-making/23-almgren-chriss-optimal-execution.ipynb`; `papers/01-core-markets/market-making/24-exact-optimal-execution-portfolios.pdf`; `papers/01-core-markets/market-making/25-volume-dependent-almgren-chriss.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/26-robust-almgren-chriss-execution.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Measuring price impact and information content of trades in a time-varying setting

- **Primary paper:** `papers/01-core-markets/market-making/27-time-varying-trade-information-content.pdf`
- **SHA-256:** `3ae2f4ecd694383c46f4180ac14a71ea9ebe4c1fbb502864d7f8beae3a15ca9b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/27-time-varying-trade-information-content.ipynb`
- **Experiment/data:** seeded synthetic Gaussian score-driven instantaneous-impact filter versus constant and 100-trade rolling-OLS baselines; a zero-update ($\kappa=0$) ablation. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision state contains only `symbols.db`, not chronological trade/quote data.
- **Result:** the score filter attained impact-state MSE 0.000394 against 0.003272 for the constant baseline and 0.000585 for rolling OLS; the zero-update ablation exactly matched the constant baseline. This is a mechanism illustration, not a replication of SDAMH, its CIRF, or the paper’s NASDAQ evidence.
- **Related corpus links:** `papers/01-core-markets/market-making/23-almgren-chriss-optimal-execution.pdf`; `notebooks/paper-studies/01-core-markets/market-making/23-almgren-chriss-optimal-execution.ipynb`; `papers/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.pdf`; `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/27-time-varying-trade-information-content.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Continuous Auctions and Insider Trading

- **Primary paper:** `papers/01-core-markets/market-making/28-kyle-author-hosted.pdf`
- **SHA-256:** `044aa02729de96836433a533773b595fe9ce2234dc7783efbf82dd6230d2f2c9`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/28-kyle-author-hosted.ipynb`
- **Experiment/data:** seeded Monte Carlo implementation of the linear-normal single-auction Kyle equilibrium, with competitive-pricing and zero-profit diagnostics, doubled-noise comparative statics, and stale-impact ablation. No external data downloaded.
- **Dataset priority used:** synthetic — the paper’s model is theoretical and the local Binance Vision state contains only `symbols.db`.
- **Result:** doubling noise-order standard deviation doubled equilibrium insider aggressiveness from 40,000 to 80,000 shares/price and halved impact from 0.00001250 to 0.00000625 price/share while simulated price variance remained approximately 2.002; holding impact stale increased variance to 8.009. The maker-profit sample mean had $z=-1.18$ relative to its Monte Carlo standard error, consistent with the competitive zero-profit condition.
- **Related corpus links:** `papers/01-core-markets/market-making/27-time-varying-trade-information-content.pdf`; `notebooks/paper-studies/01-core-markets/market-making/27-time-varying-trade-information-content.ipynb`; `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `papers/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/28-kyle-author-hosted.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — High-frequency market-making with inventory constraints and directional bets

- **Primary paper:** `papers/01-core-markets/market-making/inventory-directional-bets-1206.4810.pdf`
- **SHA-256:** `7feb4d6b2b0c294f222f62871fe337314df0d0394f8ff600185ae460a871ab03`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making/inventory-directional-bets-1206.4810.ipynb`
- **Experiment/data:** seeded Ornstein–Uhlenbeck simulation of Theorem 1’s no-inventory-penalty linear-utility quote rule, comparing correct conditional-terminal-price centering with martingale and wrong-target controls; doubled-$k$ spread sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision state contains only `symbols.db`; the selected paper’s core result is theoretical.
- **Result:** correct synthetic OU centering yielded mean terminal PnL 3.43981 versus −4.47012 for martingale centering and −37.08620 for a wrong target; doubling $k$ narrowed the theoretical spread from 0.0500 to 0.0250 and raised final inventory standard deviation from 115.8 to 201.7 shares. This illustrates a known-target mechanism, not forecastable trading performance.
- **Related corpus links:** `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`; `papers/01-core-markets/market-making/28-kyle-author-hosted.pdf`; `notebooks/paper-studies/01-core-markets/market-making/28-kyle-author-hosted.ipynb`; `papers/01-core-markets/market-making/27-time-varying-trade-information-content.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making/inventory-directional-bets-1206.4810.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — DeepLOB: Deep Convolutional Neural Networks for Limit Order Books

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/10-deeplob.pdf`
- **SHA-256:** `f50d57a80644ac427433824b540c9bc713ffd2249c2042ba975d986078295913`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/10-deeplob.ipynb`
- **Experiment/data:** seeded synthetic L1 order-book snapshots implementing the paper’s Eq. (7) micro-price feature and a causal ten-update temporal FIR-style logistic classifier, versus current-imbalance baseline and time-order permutation ablation. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision state contains only `symbols.db`; the paper uses FI-2010/LSE equities data, which are not locally available.
- **Result:** chronological held-out synthetic accuracy was 0.577 for the temporal micro-price classifier versus 0.567 for current imbalance; time-order permutation reduced it to 0.563. This validates only the constructed spatial-temporal mechanism, not DeepLOB’s CNN/Inception/LSTM or reported FI-2010/LSE performance.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.ipynb`; `papers/01-core-markets/execution-and-signals/02-multilevel-order-flow-imbalance.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-oos-generalization.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/10-deeplob.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Limit order books

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`
- **SHA-256:** `7ac42422db565b2dee81238544efc51f2eb8066e2c7699d88a0b6c36cdf0959b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/11-lob-survey.ipynb`
- **Experiment/data:** seeded discrete-event implementation of active orders, tick/lot constraints, immediate matching, price-time priority, best quotes, spread, and cancellation; cancellation-suppression ablation. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision state contains only `symbols.db`; this selected work is a survey rather than a market-data study.
- **Result:** the FIFO probe executed resting timestamps −2 then −1 and spreads remained positive; suppressing cancellations left 410 active one-lot orders versus 241 with cancellations. This is a mechanics diagnostic, not an empirical LOB calibration or trading result.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.ipynb`; `papers/01-core-markets/market-making-microstructure/10-deeplob.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/10-deeplob.ipynb`; `papers/05-systems/low-latency-systems/02-coinbase-matching-engine.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/11-lob-survey.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Zero-Shot Learning — A Comprehensive Evaluation of the Good, the Bad and the Ugly

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/12-optimal-market-making-partial-information.pdf`
- **SHA-256:** `c151d00d47dbc33fc477007dab070a80a6bce5aebbd23ba7cba527d1fee8fda6`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/12-optimal-market-making-partial-information.ipynb`
- **Content-placement note:** the filename is market-making themed, but the extracted PDF is the Xian–Lampert–Schiele–Akata zero-shot-learning evaluation paper; corpus PDF left unchanged.
- **Experiment/data:** seeded synthetic attribute-prototype ZSL/GZSL projection with seen/unseen per-class accuracy and harmonic-mean evaluation; constructed seen-score-bias and correction sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — the selected content concerns image classification and local Binance Vision state contains only `symbols.db`.
- **Result:** unseen-only ZSL accuracy was 0.739, while the constructed GZSL seen bias yielded seen/unseen accuracy 0.978/0.007 and harmonic mean 0.014; removing that bias gave 0.958/0.506 and harmonic mean 0.662. This is an evaluation-protocol illustration, not an image benchmark or market-making result.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-oos-generalization.pdf`; `papers/01-core-markets/market-making-microstructure/10-deeplob.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/10-deeplob.ipynb`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/12-optimal-market-making-partial-information.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Optimal Market Making in the Presence of Latency

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/13-optimal-market-making-latency.pdf`
- **SHA-256:** `25e5a53b657629560ca5129782e2a41a39c16d078ac2f2f1c2029ba2a10cffed`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/13-optimal-market-making-latency.ipynb`
- **Experiment/data:** seeded one-period competing-exponential-clock order-value diagnostic with safe versus adverse fills, analytic check, latency-exposure sensitivity, and adverse-rate-dominance failure case. No external data downloaded.
- **Dataset priority used:** synthetic — local Binance Vision state contains only `symbols.db`; the paper’s core model is theoretical.
- **Result:** safe/adverse rates 9/s versus 3/s produced simulated order value 0.23727 ticks at zero latency, matching analytic 0.23755; reversing the rate ordering produced −0.24641 ticks. The reduced race increased positive value with exposure, explicitly failing to reproduce the paper’s full latency-risk result because stale-order control and price state are omitted.
- **Related corpus links:** `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`; `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/11-lob-survey.ipynb`; `papers/05-systems/low-latency-systems/max-low-latency-architecture.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/13-optimal-market-making-latency.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Fill Probabilities in a Limit Order Book with State-Dependent Stochastic Order Flows

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/14-fill-probabilities-lob.pdf`
- **SHA-256:** `7b6f6923cb5a1975353f522caa558e29fc9eca6e906530250463b16046a25785`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/14-fill-probabilities-lob.ipynb`
- **Experiment/data:** seeded state-dependent pure-death first-passage race for a best-bid order, varying queue position; constant-rate sensitivity and distance-only failure baseline. No external data downloaded.
- **Dataset priority used:** synthetic — the paper’s empirical source is FX spot LOB data, unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** simulated fill probability decreased from 0.9455 with zero orders ahead to 0.4989 with four; a distance-only baseline missed the four-ahead probability by 0.4466. The state-dependent versus constant-rate four-ahead result was nearly unchanged (0.4989 vs 0.4999), showing this symmetric reduced specification does not identify a material state-dependence effect.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.ipynb`; `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/11-lob-survey.ipynb`; `papers/01-core-markets/market-making-microstructure/13-optimal-market-making-latency.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/14-fill-probabilities-lob.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A mathematical framework for modelling order book dynamics

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/15-mathematical-framework-order-book.pdf`
- **SHA-256:** `931163894920b3b22b255f57c9f11878997f015c1dffdd249fa1235daf818db7`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/15-mathematical-framework-order-book.ipynb`
- **Experiment/data:** seeded finite-grid volume-vector order-flow simulation composed with deterministic price-priority clearing; omitted-clearing failure ablation and doubled batch-size sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — selected work is theoretical and local Binance Vision state contains only `symbols.db`.
- **Result:** clearing matched 310 lots and maintained admissibility for every post-clear state; omitting it produced 500 crossed batches and a final inadmissible state. Doubling events per batch raised matched volume to 563 lots. This validates only discrete clearing invariants, not calibrated order-flow or scaling behavior.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/11-lob-survey.ipynb`; `papers/01-core-markets/market-making-microstructure/14-fill-probabilities-lob.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/14-fill-probabilities-lob.ipynb`; `papers/05-systems/low-latency-systems/02-coinbase-matching-engine.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/15-mathematical-framework-order-book.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Studies of the limit order book around large price changes

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/16-lob-large-price-changes.pdf`
- **SHA-256:** `33d1061c9adec9c382d705478a54b5bbb854df92534331c2e9a17aed0919b784`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/16-lob-large-price-changes.ipynb`
- **Experiment/data:** seeded finite-tick zero-intelligence order-book simulation with unit limit arrivals, market executions, cancellations, and an artificial one-sided liquidity deletion; finite-market-order baseline, zero-market-order sensitivity, and no-replenishment failure check. No external data downloaded.
- **Dataset priority used:** synthetic — the paper's LSE order-book data are unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** the finite-market-order baseline mean spread fell from 27.819 to 14.262 ticks after the imposed shock (48.7%); the no-market-order sensitivity fell from 16.913 to 2.550 ticks, while no replenishment exhausted the finite-grid book after 164 of 250 usable mean-spread points. These are mechanism illustrations, not the paper's empirical power-law estimates.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/11-lob-survey.ipynb`; `papers/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.pdf`; `papers/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/15-mathematical-framework-order-book.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/16-lob-large-price-changes.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Price dynamics in a Markovian limit order market

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/17-short-term-price-prediction-order-events.pdf`
- **SHA-256:** `9d25a6d69ff1e72722fe744f2975f24013acc66d8518ec90c6e337a83ea137a6`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/17-short-term-price-prediction-order-events.ipynb`
- **Experiment/data:** seeded Monte Carlo of the balanced embedded two-queue jump chain, estimating first-depletion next-move probability; queue-label symmetry check, deeper-queue duration sensitivity, and constant-0.5 failure baseline. Paths are right-censored at 800 event steps. No external data downloaded.
- **Dataset priority used:** synthetic — the paper's Citigroup tick data are unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** conditional on completion, the simulation estimated $P(\\text{up}\\mid q_b,q_a)=$ 0.7800 for $(8,3)$ and 0.2182 for swapped queues, with their sum 0.9982. Raising queue sizes from $(8,3)$ to $(12,7)$ increased mean depletion duration from 77.7 to 180.3 events. This validates only the balanced first-depletion mechanism.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/06-queue-reactive-model.pdf`; `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.ipynb`; `papers/01-core-markets/market-making-microstructure/14-fill-probabilities-lob.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/15-mathematical-framework-order-book.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/17-short-term-price-prediction-order-events.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Macroscopic Market Making

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/18-macroscopic-market-making.pdf`
- **SHA-256:** `f9c6f92742be4b0a9818e186b175c5476e088cfaecb76af74b41c9df65f66636`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/18-macroscopic-market-making.ipynb`
- **Experiment/data:** exact constant-flow, risk-neutral solution of the linear-intensity macroscopic control; doubled-flow inventory sensitivity and oversized-inventory linear-capture feasibility failure. No external data downloaded.
- **Dataset priority used:** synthetic — selected work is theoretical and local Binance Vision state contains only `symbols.db`.
- **Result:** with 100-share inventory and flow 80 shares/horizon, the exact policy reduced inventory to 88.652 shares; doubling flow reduced it to 79.618. A 1,500-share initial position produced invalid capture portions (minimum ask-side portion 1.564), demonstrating the paper’s linear-intensity feasibility caveat.
- **Related corpus links:** `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`; `papers/01-core-markets/execution-and-signals/01-optimal-execution-dynamic-ofi.pdf`; `notebooks/paper-studies/01-core-markets/market-making/25-volume-dependent-almgren-chriss.ipynb`; `papers/01-core-markets/market-making-microstructure/13-optimal-market-making-latency.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/18-macroscopic-market-making.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Lecture Notes on Market Microstructure and Algorithmic Trading

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/20-oxford-market-microstructure-lectures.pdf`
- **SHA-256:** `dd88f8be7cfd257cba2d8904bd0d6f8989f86ebcb5b9d09e2b9371599f7f8d86`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/20-oxford-market-microstructure-lectures.ipynb`
- **Experiment/data:** backward-Euler solution of the Section 8 exponential-transient-impact Riccati system plus deterministic feedback liquidation; zero-transient-impact baseline and no-resilience sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — selected lecture material is theoretical and local Binance Vision state contains only `symbols.db`.
- **Result:** finite resilience produced fast-slow-fast selling speeds from -26.276 through -4.938 to -28.603 shares/horizon, ending with 0.02894 shares. Its impact cost was 18.64256 versus 25.93987 with no resilience; the zero-transient-impact speed standard deviation was 0.030674, near TWAP.
- **Related corpus links:** `papers/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.pdf`; `papers/01-core-markets/market-making/25-volume-dependent-almgren-chriss.pdf`; `notebooks/paper-studies/01-core-markets/market-making/25-volume-dependent-almgren-chriss.ipynb`; `papers/01-core-markets/market-making-microstructure/16-lob-large-price-changes.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/16-lob-large-price-changes.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/20-oxford-market-microstructure-lectures.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Deep Hawkes Process for High-Frequency Market Making

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.pdf`
- **SHA-256:** `74483cba980d7a586dba9accfe59836c198a91b500aa773b7a10b35eb6767a33`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.ipynb`
- **Experiment/data:** seeded binary marked-event simulation with decayed self/cross history and synthetic queue-imbalance feedback; state-aware conditional predictor, history-only ablation, and held-out state-permutation failure check. No external data downloaded.
- **Dataset priority used:** synthetic — selected work requires order-event/LOB states unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** state-aware held-out prediction reached 0.625 accuracy and 0.651 NLL, versus 0.606 and 0.660 history-only; permuting held-out imbalance degraded results to 0.600 and 0.664. This isolates feedback-state information in a simplified fixed-step model, not the paper’s trained DHP.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.pdf`; `papers/01-core-markets/market-making-microstructure/17-short-term-price-prediction-order-events.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/17-short-term-price-prediction-order-events.ipynb`; `papers/01-core-markets/market-making-microstructure/10-deeplob.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/16-lob-large-price-changes.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Optimal market making with persistent order flow

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.pdf`
- **SHA-256:** `7427180aee43a91f0355e481efb612c91db7fee0b2effcdf061c7c0f14b9ac5b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.ipynb`
- **Experiment/data:** seeded controlled buy/sell finite-exponential Hawkes-like flow with synthetic quote-dependent thinning; intensity/inventory-aware heuristic quotes versus fixed-spread baseline, and one-decay memory sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — selected work requires order-message histories unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** state-aware heuristic quotes produced reward 7.2610 versus 6.5516 fixed-spread and RMS inventory 3.389 versus 4.096. The controlled three-decay directional diagnostic underperformed the one-decay version (0.418 vs 0.552), so this run does not support a kernel-ranking claim; quote-dependent thinning changes observed event labels.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.ipynb`; `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`; `papers/01-core-markets/market-making-microstructure/18-macroscopic-market-making.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Deep Reinforcement Learning for Market Making Under a Hawkes Process-Based Limit Order Book Model

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/31-deep-rl-hawkes-lob.pdf`
- **SHA-256:** `356940aaedbae4a2530d13db2fb7aa487dde1fdcf0acac4d0d774fe71561846c`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/31-deep-rl-hawkes-lob.ipynb`
- **Experiment/data:** seeded coupled buy/sell Hawkes-like event simulator with directionally consistent price movement, absolute-inventory reward penalty, and a transparent flow/inventory quote-offset policy selected on disjoint training seeds; symmetric baseline and no-flow ablation. No external data downloaded.
- **Dataset priority used:** synthetic — selected work requires order-event/LOB data unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** the state-aware policy did not generalize in this deliberately simplified model: held-out mean reward was -0.1592 versus -0.1271 for symmetric quotes, and MAP was 1.6954 versus 1.5824; its inventory-only ablation was -0.1558. The simulation verifies direction-consistent event/price mechanics, not the paper’s SAC-performance claim.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.ipynb`; `papers/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.ipynb`; `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/31-deep-rl-hawkes-lob.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Optimal Quoting under Adverse Selection and Price Reading

- **Primary paper:** `papers/01-core-markets/market-making-microstructure/adverse-selection-price-reading-2508.20225.pdf`
- **SHA-256:** `4b249b35a881c3065630919baab08423a7c49e4edf5b73062acf7ab8098cd5d2`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/market-making-microstructure/adverse-selection-price-reading-2508.20225.ipynb`
- **Experiment/data:** seeded one-tier/one-size RFQ simulation with exponential offset-dependent fills, conditional post-fill markouts, quote-skew price-reading drift, marked PnL, and inventory penalty; naive inventory skew, heuristic price-reading damping, zero-reading sensitivity, and wrong-sign failure case. No external data downloaded.
- **Dataset priority used:** synthetic — selected work is dealer/RFQ theory and no corresponding lawful data is available locally; Binance Vision state contains only `symbols.db`.
- **Result:** removing positive price reading increased naive-policy mean PnL from 2.3137 to 2.6646, consistent with the implemented adverse quote-skew drift. The heuristic damped policy underperformed (1.9765 PnL; 1.8378 MAP vs 2.3137; 1.7454), while wrong-sign mitigation returned 4.2135; these results reject the heuristic as a substitute for the paper’s derived correction.
- **Related corpus links:** `papers/01-core-markets/market-making/01-avellaneda-stoikov.pdf`; `notebooks/paper-studies/01-core-markets/market-making/01-avellaneda-stoikov.ipynb`; `papers/01-core-markets/market-making/27-time-varying-trade-information-content.pdf`; `papers/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/30-optimal-market-making-persistent-order-flow.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/market-making-microstructure/adverse-selection-price-reading-2508.20225.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — An Application of the Ornstein-Uhlenbeck Process to Pairs Trading

- **Primary paper:** `papers/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.pdf`
- **SHA-256:** `2b5c4dd169b851b4892fdee95fcd87dd091ede9234c09a6d11c7297f5e2865c7`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.ipynb`
- **Experiment/data:** exact seeded OU spread simulation; AR(1)-to-OU calibration using training data only; next-interval execution with a fixed OU-z strategy versus trailing-30-observation rolling-z baseline, transaction costs, and a post-training mean-shift sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — selected work requires point-in-time equities data unavailable locally; UM, CM, and Spot data are not applicable.
- **Result:** on a stationary synthetic test the training-fitted OU strategy produced mean PnL 0.0826 versus 0.0760 rolling; after a mean shift it fell to 0.0285 versus 0.0829, demonstrating parameter staleness and matching the paper’s nonstationarity concern.
- **Related corpus links:** `papers/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.pdf`; `notebooks/paper-studies/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.ipynb`; `papers/01-core-markets/mean-reversion-pairs/05-ornstein-uhlenbeck-mean-reversion.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-oos-generalization.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Evaluation of Dynamic Cointegration-Based Pairs Trading Strategy in the Cryptocurrency Market

- **Primary paper:** `papers/01-core-markets/mean-reversion-pairs/02-crypto-cointegration-pairs.pdf`
- **SHA-256:** `5ab7b697a7ad0787246fc7cb7da93cf13ba1a03ce12cce8498682ac4bb14cf46`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/mean-reversion-pairs/02-crypto-cointegration-pairs.ipynb`
- **Experiment/data:** seeded two-asset linear cointegration simulation; formation-only OLS hedge and residual OU half-life; delayed residual-z execution, generic two-leg taker-cost proxy, equal-notional buy-and-hold baseline, and post-formation hedge-ratio break. No external data downloaded.
- **Dataset priority used:** synthetic — the paper uses BitMEX-specific contracts/data, while local Binance Vision contains only `symbols.db`; no UM/CM/Spot archive was substituted.
- **Result:** formation estimated a stationary residual AR(1) of 0.8946 and a 6.22-step half-life; stable-beta delayed pairs PnL equaled buy-and-hold (0.00059), while a beta break yielded -0.00024 versus 0.00069, demonstrating static-hedge failure.
- **Related corpus links:** `papers/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.pdf`; `notebooks/paper-studies/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.ipynb`; `papers/01-core-markets/arbitrage/02-avellaneda-lee-statistical-arbitrage.pdf`; `papers/03-crypto/crypto-strategies/03-perpetual-funding-design.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/mean-reversion-pairs/02-crypto-cointegration-pairs.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Estimation of Ornstein–Uhlenbeck Process Using Ultra-High-Frequency Data with Application to Intraday Pairs Trading Strategy

- **Primary paper:** `papers/01-core-markets/mean-reversion-pairs/03-ultra-high-frequency-ou-pairs.pdf`
- **SHA-256:** `f8307bdcc9e31c5747296a80cde4263d9a1cf2f31ac26243e069e662dee29459`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/mean-reversion-pairs/03-ultra-high-frequency-ou-pairs.ipynb`
- **Experiment/data:** exact seeded stationary OU with independent equidistant Gaussian observation noise; Eq. 13 four-moment estimator versus direct noise-ignorant AR(1), with low-/high-noise sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — selected work needs ultra-high-frequency trade observations unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** with true reversion 0.160 and high noise standard deviation 0.18, moment reversion was 0.154 and estimated noise 0.195, versus AR(1) reversion 0.198; at low noise AR(1) was 0.162 and nearly undistorted, limiting the robust correction’s incremental value.
- **Related corpus links:** `papers/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.pdf`; `notebooks/paper-studies/01-core-markets/mean-reversion-pairs/01-ou-pairs-trading.ipynb`; `papers/01-core-markets/mean-reversion-pairs/02-crypto-cointegration-pairs.pdf`; `papers/01-core-markets/market-making-microstructure/16-lob-large-price-changes.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/mean-reversion-pairs/03-ultra-high-frequency-ou-pairs.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Data-driven distributionally robust risk parity portfolio optimization

- **Primary paper:** `papers/01-core-markets/portfolio-construction/02-robust-risk-parity.pdf`
- **SHA-256:** `ee2e6daca89a1799884d444216db468a5065bc3cc23b6d6b6bccfa0364f000b9`
- **Identical local aliases:** `papers/01-core-markets/portfolio-construction/06-robust-risk-parity.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-construction/02-robust-risk-parity.ipynb`
- **Experiment/data:** seeded four-asset synthetic scenario returns; nominal long-only risk parity versus a transparent local-TV scenario-reweighting stress loop, with zero/larger-radius sensitivities and an unseen-common-shock failure case. No external data downloaded.
- **Dataset priority used:** synthetic — paper's historical 30-industry dataset was not locally available; Binance Vision state contains only `symbols.db`.
- **Result:** TV radius 0.12 transferred exactly 0.120 scenario probability mass and shifted weights from `[0.247, 0.182, 0.138, 0.433]` to `[0.248, 0.177, 0.165, 0.410]`; increasing the radius to 0.24 intensified reweighting, while an unseen common shock was worse for the robust allocation (0.0778 versus 0.0762 loss), demonstrating support limitation.
- **Related corpus links:** `papers/01-core-markets/portfolio-construction/08-end-to-end-risk-budgeting.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/08-end-to-end-risk-budgeting.ipynb`; `papers/01-core-markets/risk-management/02-calibrate-probabilistic-models.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-oos-generalization.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-construction/02-robust-risk-parity.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Diversified reward-risk parity in portfolio construction

- **Primary paper:** `papers/01-core-markets/portfolio-construction/03-reward-risk-parity.pdf`
- **SHA-256:** `0c7651cc918d651f41d5780aae7aa9292af7f7e757caf4ff486a3c95764d8932`
- **Identical local aliases:** `papers/01-core-markets/portfolio-construction/07-reward-risk-parity.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-construction/03-reward-risk-parity.ipynb`
- **Experiment/data:** seeded five-asset synthetic daily return panel; strictly lagged 60-day individual-Sharpe allocations, equal-weight baseline, positive-intercept sensitivity, and drawdown failure case. No external data downloaded.
- **Dataset priority used:** synthetic — paper’s historical equity/fund/ETF panels were not locally available; Binance Vision state contains only `symbols.db`.
- **Result:** raw clipped-Sharpe weights returned -16.727% annualized with Sharpe -1.308 versus equal weight’s -17.569% and -1.889, but 0.442 mean one-way turnover; a positive intercept reduced turnover to 0.013 yet did not improve performance (-17.439%, Sharpe -1.879).
- **Related corpus links:** `papers/01-core-markets/portfolio-construction/02-robust-risk-parity.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/02-robust-risk-parity.ipynb`; `papers/01-core-markets/portfolio-construction/08-end-to-end-risk-budgeting.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-oos-generalization.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-construction/03-reward-risk-parity.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — End-to-End Risk Budgeting Portfolio Optimization with Neural Networks

- **Primary paper:** `papers/01-core-markets/portfolio-construction/04-end-to-end-risk-budgeting.pdf`
- **SHA-256:** `f1ac091ce9b51b1c0ae125b7498e606ca4b2c76fafc3807fe60083199dbeef0f`
- **Identical local aliases:** `papers/01-core-markets/portfolio-construction/08-end-to-end-risk-budgeting.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-construction/04-end-to-end-risk-budgeting.ipynb`
- **Experiment/data:** seeded four-asset synthetic daily return panel; 60-day training-only feature-to-budget grid selection, closed-form diagonal risk-budget layer, equal-weight and nominal diagonal-risk-parity baselines, exact fixed-budget ablation, and wrong-sign failure test. No external data downloaded.
- **Dataset priority used:** synthetic — paper’s seven-ETF panel was not locally available; Binance Vision state contains only `symbols.db`.
- **Result:** model-based policy returned -11.943% annualized with Sharpe -1.282 versus nominal diagonal risk parity’s -13.378% and -1.535; reversing the feature direction worsened to -15.853% and -1.759, demonstrating direction sensitivity.
- **Related corpus links:** `papers/01-core-markets/portfolio-construction/02-robust-risk-parity.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/02-robust-risk-parity.ipynb`; `papers/01-core-markets/portfolio-construction/03-reward-risk-parity.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/03-reward-risk-parity.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-construction/04-end-to-end-risk-budgeting.ipynb` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Multi-Period Portfolio Optimization using Model Predictive Control with Mean-Variance and Risk Parity Frameworks

- **Primary paper:** `papers/01-core-markets/portfolio-construction/05-multip eriod-portfolio-mpc.pdf`
- **SHA-256:** `35240b7c4ef90221db2743c4df80de6cb0b749eeda331c907a69fe4a30d72034`
- **Identical local aliases:** `papers/01-core-markets/portfolio-construction/09-multip eriod-portfolio-optimization.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-construction/05-multip eriod-portfolio-mpc.ipynb`
- **Experiment/data:** seeded four-asset synthetic daily volatility regimes; training-only inverse-volatility risk-parity target with partial-adjustment turnover-controlled MPC analogue, myopic/equal baselines, and slow-adjustment failure sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — no paper-compatible local market panel; Binance Vision state contains only `symbols.db`.
- **Result:** partial adjustment reduced mean one-way turnover to 0.011 from myopic risk parity’s 0.035 with nearly unchanged annualized return (-8.276% vs -8.254%); excessive inertia (0.003 turnover) degraded to -8.872%.
- **Related corpus links:** `papers/01-core-markets/portfolio-construction/02-robust-risk-parity.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/02-robust-risk-parity.ipynb`; `papers/01-core-markets/portfolio-construction/04-end-to-end-risk-budgeting.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/04-end-to-end-risk-budgeting.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py 'notebooks/paper-studies/01-core-markets/portfolio-construction/05-multip eriod-portfolio-mpc.ipynb'` — executed 2 code cells with no errors; follow-up structural check found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Optimal Stock Portfolio Selection with a Multivariate Hidden Markov Model

- **Primary paper:** `papers/01-core-markets/portfolio-construction/multivariate-hmm-portfolio-2406.02297.pdf`
- **SHA-256:** `efb072ff13e7c2897b51e131be99152b9a21d1bf613673b43abb160444ed1cfa`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-construction/multivariate-hmm-portfolio-2406.02297.ipynb`
- **Experiment/data:** seeded two-state Gaussian HMM; forward filtering and next-period regime-weighted allocation versus equal weight and a wrong-transition sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — paper’s S&P 500 sector data unavailable locally; Binance Vision state contains only `symbols.db`.
- **Result:** exact forward filter classified the latent state at 0.830 accuracy and returned -21.918% versus equal weight -23.244%; the wrong transition matrix returned -18.539%, demonstrating synthetic-path sensitivity rather than a robust advantage.
- **Related corpus links:** `papers/01-core-markets/portfolio-construction/05-multip eriod-portfolio-mpc.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/05-multip eriod-portfolio-mpc.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-construction/multivariate-hmm-portfolio-2406.02297.ipynb` — executed 1 code cell with no errors; output embeds 1 plot.

## 2026-08-13 — A General Framework for Portfolio Theory. Part II: drawdown risk measures

- **Primary paper:** `papers/01-core-markets/portfolio-risk/drawdown-risk-measures-1710.04818.pdf`
- **SHA-256:** `d788f552a77ad040b79e5b77845b1f1d3eb004bc520e096aec3532ede49def18`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-risk/drawdown-risk-measures-1710.04818.ipynb`
- **Experiment/data:** seeded three-system synthetic trade-return paths; holding-period return, terminal wealth, realized maximum drawdown, inverse-volatility sensitivity, and leverage failure case. No external data downloaded.
- **Dataset priority used:** synthetic — theoretical paper with no locally available compatible panel.
- **Result:** inverse-volatility allocation reduced maximum drawdown to -0.393 from equal allocation’s -0.408 on this path, while 2x leverage increased it to -0.639 despite all holding-period returns remaining positive.
- **Related corpus links:** `papers/01-core-markets/portfolio-construction/03-reward-risk-parity.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-construction/03-reward-risk-parity.ipynb`; `papers/01-core-markets/portfolio-construction/05-multip eriod-portfolio-mpc.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-risk/drawdown-risk-measures-1710.04818.ipynb` — executed 1 code cell with no errors; output embeds 1 plot.

## 2026-08-13 — Liquidity Stress Testing in Asset Management Part 2: Modeling the Asset Liquidity Risk

- **Primary paper:** `papers/01-core-markets/portfolio-risk/liquidity-stress-asset-risk-2105.08377.pdf`
- **SHA-256:** `ede5cfb4ed5dd6e0159959a1e1361af934969ec276dcd2d63d27fc5d8093b7c5`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-risk/liquidity-stress-asset-risk-2105.08377.ipynb`
- **Experiment/data:** seeded three-asset portfolio; spread-plus-power-law transaction-cost diagnostic under normal/stressed liquidity and concentrated-sale failure case. No external data downloaded.
- **Dataset priority used:** synthetic — paper-specific stock/bond calibration data unavailable locally.
- **Result:** proportional liquidation cost rose from 7,227 to 18,066 under stress; concentrated stressed sale cost 30,805 despite less notional, illustrating nonlinear illiquidity concentration.
- **Related corpus links:** `papers/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.pdf`; `papers/01-core-markets/portfolio-construction/05-multip eriod-portfolio-mpc.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-risk/liquidity-stress-asset-risk-2105.08377.ipynb` — executed 1 code cell with no errors; output embeds 1 plot.

## 2026-08-13 — Liquidity Stress Testing in Asset Management Part 1: Modeling the Liability Liquidity Risk

- **Primary paper:** `papers/01-core-markets/portfolio-risk/liquidity-stress-liability-risk-2101.02110.pdf`
- **SHA-256:** `b02184a2055f995691fdba33797545d1d117e281cce75844bf04f43f0ec9d457`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-risk/liquidity-stress-liability-risk-2101.02110.ipynb`
- **Experiment/data:** seeded zero-inflated redemption fractions under baseline/stressed frequency and severity; stress-quantile diagnostic. No external data downloaded.
- **Dataset priority used:** synthetic — paper-specific fund-flow calibration data unavailable locally.
- **Result:** stress increased mean redemption from 0.0093 to 0.0417 and the 99th percentile from 0.1027 to 0.2474; unconditional means did not represent tail stress.
- **Related corpus links:** `papers/01-core-markets/portfolio-risk/liquidity-stress-asset-risk-2105.08377.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-risk/liquidity-stress-asset-risk-2105.08377.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-risk/liquidity-stress-liability-risk-2101.02110.ipynb` — executed 1 code cell with no errors; output embeds 1 plot.

## 2026-08-13 — Portfolio Stress Testing and Value at Risk (VaR) Incorporating Current Market Conditions

- **Primary paper:** `papers/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.pdf`
- **SHA-256:** `408ba8682a1cf50b2eb03405593f0c2a948742e937333fbe05f18e985278f979`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.ipynb`
- **Experiment/data:** seeded two-regime, three-category CAVI and current-state-conditioned empirical one-day VaR, with equal-weight historical baseline and out-of-regime sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — the paper's point-in-time cross-market portfolio inputs are unavailable locally.
- **Result:** conditional VaR was 2.106% for the calm state versus 2.903% for the stressed state, compared with 2.417% equal-weight historical VaR; the out-of-regime 3.5 feature extrapolated to 3.986% and is explicitly a failure-case diagnostic.
- **Related corpus links:** `papers/01-core-markets/portfolio-risk/liquidity-stress-liability-risk-2101.02110.pdf`; `papers/01-core-markets/portfolio-risk/drawdown-risk-measures-1710.04818.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-risk/liquidity-stress-liability-risk-2101.02110.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Improving S&P 500 Volatility Forecasting through Regime-Switching Methods

- **Primary paper:** `papers/01-core-markets/regime-detection/02-regime-switching-volatility.pdf`
- **SHA-256:** `1524ff69129fdb3db56a31e81d068644034abacb3e317890f26e503d874289ef`
- **Identical local aliases:** `papers/08-special-topics/mtf-ltf-strategies/01-regime-switching-volatility.pdf`.
- **Notebook:** `notebooks/paper-studies/01-core-markets/regime-detection/02-regime-switching-volatility.ipynb`
- **Experiment/data:** seeded two-regime Gaussian-HMM, soft weighted state-specific AR(1) forecasts, pooled AR baseline, and one-regime ablation. No external data downloaded.
- **Dataset priority used:** synthetic — the paper's Bloomberg SPX 5-minute, VIX, jump, and kurtosis inputs are unavailable locally.
- **Result:** fitted emission means were 10.95/18.92 with persistent transitions, but soft-regime forecasting was worse than pooled AR overall (MAE 1.324 versus 1.228) and in both seeded states; regime complexity was not a performance guarantee.
- **Related corpus links:** `papers/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.pdf`; `papers/01-core-markets/portfolio-risk/drawdown-risk-measures-1710.04818.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/regime-detection/02-regime-switching-volatility.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Explainable Artificial Intelligence Approaches: A Survey

- **Primary paper:** `papers/01-core-markets/risk-management/01-xai-credit-default.pdf`
- **SHA-256:** `02e37f2f286976ebda8036987904a850620cff9e64b652f460af5d40c732e8df`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/risk-management/01-xai-credit-default.ipynb`
- **Experiment/data:** seeded synthetic credit-default classifier, held-out permutation importance, LIME-like weighted local ridge surrogate, grouped-feature sensitivity, and far-region fidelity failure test. No external data downloaded.
- **Dataset priority used:** synthetic — the survey's Freddie Mac mortgage data were not obtained.
- **Result:** held-out AUC was 0.794; credit score and debt-to-income had the largest single-feature permutation AUC losses (0.0541/0.0550), while the local surrogate had only 0.534 near-anchor weighted R-squared and -0.492 far-region R-squared.
- **Related corpus links:** `papers/01-core-markets/regime-detection/02-regime-switching-volatility.pdf`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`; `notebooks/paper-studies/01-core-markets/regime-detection/02-regime-switching-volatility.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/risk-management/01-xai-credit-default.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Calibrate: Interactive Analysis of Probabilistic Model Output

- **Primary paper:** `papers/01-core-markets/risk-management/02-calibrate-probabilistic-models.pdf`
- **SHA-256:** `83e78ac0a113119902bb665afdee5fe898d14fb0b03c9958d361e6ccfbfd52ff`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/01-core-markets/risk-management/02-calibrate-probabilistic-models.ipynb`
- **Experiment/data:** seeded synthetic default probabilities; conventional equal-width/equal-frequency reliability diagrams, transparent kernel learned curve, and high-utilization subgroup diagnostic. No external data downloaded.
- **Dataset priority used:** synthetic — no compatible credit/default probability dataset was locally available.
- **Result:** global holdout ECE was 0.0050 with five uniform bins versus 0.0071 with 20, while the deliberately miscalibrated high-utilization subgroup had ECE 0.1365; aggregation hid a material subgroup failure.
- **Related corpus links:** `papers/01-core-markets/risk-management/01-xai-credit-default.pdf`; `papers/04-prediction-markets/prediction-markets/signal-credibility-prediction-markets-2604.2704.pdf`; `notebooks/paper-studies/01-core-markets/risk-management/01-xai-credit-default.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/01-core-markets/risk-management/02-calibrate-probabilistic-models.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A Statistical Machine Learning Approach to Yield Curve Forecasting

- **Primary paper:** `papers/02-derivatives/fixed-income-rates/01-yield-curve-gp-forecasting.pdf`
- **SHA-256:** `6eabc6853a324e83474b9825300b2e86f188f6f47b6dddf46730b3abc537da2d`
- **Identical local aliases:** `papers/02-derivatives/fixed-income-rates/05-yield-curve-forecasting-gp.pdf`.
- **Notebook:** `notebooks/paper-studies/02-derivatives/fixed-income-rates/01-yield-curve-gp-forecasting.ipynb`
- **Experiment/data:** seeded Nelson-Siegel-like yield curves with maturity-dependent observation noise; GP posterior-mean filter, raw-persistence baseline, and short-length-scale sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — no Treasury curve history was locally available.
- **Result:** overall one-step RMSE was 0.0434 percentage points for the 5-year-scale GP versus 0.0460 for persistence; a 0.25-year scale weakened smoothing and raised RMSE to 0.0456.
- **Related corpus links:** `papers/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.pdf`; `papers/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.pdf`; `notebooks/paper-studies/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/fixed-income-rates/01-yield-curve-gp-forecasting.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Yield Curve Forecasting using Machine Learning and Econometrics: A Comparative Analysis

- **Primary paper:** `papers/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.pdf`
- **SHA-256:** `05eb0faf77992f9c033c2136298025492a275191a57161612416062a88167fd9`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.ipynb`
- **Experiment/data:** seeded two-factor daily yield curves with a level shift; no-look-ahead five-day rolling forecasts, last-value baseline, and refitted univariate AR(1) under sliding and expanding training windows. No external data downloaded.
- **Dataset priority used:** synthetic — no Treasury curve history was locally available.
- **Result:** last-value forecasts had 0.0860 percentage-point RMSE under both windows, lower than AR(1) at 0.0882 sliding and 0.0875 expanding; AR(1) narrowly won only before the designed shift (0.0776 versus 0.0784).
- **Related corpus links:** `papers/02-derivatives/fixed-income-rates/01-yield-curve-gp-forecasting.pdf`; `papers/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.pdf`; `notebooks/paper-studies/02-derivatives/fixed-income-rates/01-yield-curve-gp-forecasting.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Distributionally Robust Recovery of Omitted Factors from Forecast Residuals

- **Primary paper:** `papers/02-derivatives/fixed-income-rates/03-yield-curve-robust-ml.pdf`
- **SHA-256:** `6684b92ec1648b7a921e9dc49e1b7acd6c72b4d8f1f95eb867811d883505bc81`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/fixed-income-rates/03-yield-curve-robust-ml.ipynb`
- **Experiment/data:** seeded 15-dimensional standardized residuals with a rank-one omitted factor; covariance forcing, isotropic shrinkage/inflation invariance check, and competing-anisotropy sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — no compatible Treasury residual panel was locally available.
- **Result:** forcing had 0.995 projected-loading alignment and exact direction invariance across tested shrinkage/inflation settings; competing anisotropy reduced alignment to 0.498.
- **Related corpus links:** `papers/02-derivatives/fixed-income-rates/01-yield-curve-gp-forecasting.pdf`; `papers/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.pdf`; `papers/01-core-markets/portfolio-risk/portfolio-stress-var-2409.18970.pdf`; `notebooks/paper-studies/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/fixed-income-rates/03-yield-curve-robust-ml.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Data-Driven Duration Management: Term Structure Forecasting Using Machine Learning

- **Primary paper:** `papers/02-derivatives/fixed-income-rates/04-duration-management-ml.pdf`
- **SHA-256:** `0bbca47da53daf2a427ae77eaaf26bc3a02407b67fa5a616bef79efeef9c09c9`
- **Identical local aliases:** `papers/02-derivatives/fixed-income-rates/06-duration-management-ml.pdf`.
- **Notebook:** `notebooks/paper-studies/02-derivatives/fixed-income-rates/04-duration-management-ml.ipynb`
- **Experiment/data:** seeded weekly-like seven-maturity DNS curves; fixed-decay cross-sectional OLS reconstruction under three missing-short-rate masks and an out-of-span short-end distortion sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — no compatible zero-rate panel was locally available.
- **Result:** smooth-curve DNS reconstruction R² was 0.998 for 3M alone and 0.934/0.957/0.983 for 3M/6M/1Y jointly missing; a non-DNS short-end distortion reduced 3M R² to 0.901.
- **Related corpus links:** `papers/02-derivatives/fixed-income-rates/01-yield-curve-gp-forecasting.pdf`; `papers/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.pdf`; `papers/02-derivatives/fixed-income-rates/03-yield-curve-robust-ml.pdf`; `notebooks/paper-studies/02-derivatives/fixed-income-rates/02-yield-curve-ml-comparison.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/fixed-income-rates/04-duration-management-ml.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Exploiting the Dynamics of Commodity Futures Curves

- **Primary paper:** `papers/02-derivatives/futures-fx-commodities/commodity-futures-curves-2308.00383.pdf`
- **SHA-256:** `d244f3b2fbc0ab91f955087ab7c87f5d417319115e79371b3c594870ca0b5150`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/futures-fx-commodities/commodity-futures-curves-2308.00383.ipynb`
- **Experiment/data:** seeded 21-commodity, four-contract daily NS price curves with persistent slope innovations; lagged slope-spread cross-sectional sort, random-sign baseline, and next-day cross-sectional permutation sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — no compatible commodity-futures settlement and contract-calendar data was locally available.
- **Result:** NS fit R² was 1.000 in the low-noise synthetic curves; the designed slope sort had annualized Sharpe 4.839 versus 1.086 random-sign and −0.331 after outcome permutation.
- **Related corpus links:** `papers/02-derivatives/fixed-income-rates/04-duration-management-ml.pdf`; `papers/02-derivatives/fixed-income-rates/03-yield-curve-robust-ml.pdf`; `notebooks/paper-studies/02-derivatives/fixed-income-rates/04-duration-management-ml.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/futures-fx-commodities/commodity-futures-curves-2308.00383.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Quasi-Monte Carlo with Domain Transformation for Efficient Fourier Pricing of Multi-Asset Options

- **Primary paper:** `papers/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.pdf`
- **SHA-256:** `09f550f1c2a52cda2960abff2517e1de1412ca16f743d130764cdd2197d6bfbf`
- **Identical local aliases:** `papers/02-derivatives/options-volatility/04-quasi-monte-carlo-multiasset-options.pdf`.
- **Notebook:** `notebooks/paper-studies/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.ipynb`
- **Experiment/data:** seeded six-asset risk-neutral GBM basket-call pricing; iid MC versus independently scrambled Sobol RQMC, with a discontinuous-digital limitation check. No external data downloaded.
- **Dataset priority used:** synthetic — numerical option-pricing experiment.
- **Result:** at 16,384 samples, replicated RMSE was 0.00690 for RQMC versus 0.04978 for MC; this simplified physical-space test does not establish the paper’s Fourier-domain claims.
- **Related corpus links:** `papers/02-derivatives/options-volatility/04-quasi-monte-carlo-multiasset-options.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A Two-Step Framework for Arbitrage-Free Prediction of the Implied Volatility Surface

- **Primary paper:** `papers/02-derivatives/options-arbitrage/arbitrage-free-vol-surface-2106.07177.pdf`
- **SHA-256:** `6a3e00abe6363dbed2b9fefa6053664e6263a098e36e40730623b79782b489af`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-arbitrage/arbitrage-free-vol-surface-2106.07177.ipynb`
- **Experiment/data:** seeded Black–Scholes three-expiry implied-volatility surface with injected strike monotonicity/convexity violations and deterministic call-price shape repair. No external data downloaded.
- **Dataset priority used:** synthetic — option-surface diagnostic.
- **Result:** repair eliminated all seeded discrete strike monotonicity and butterfly-convexity violations; it is not the paper’s learned construction and does not jointly enforce calendar constraints.
- **Related corpus links:** `papers/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-arbitrage/arbitrage-free-vol-surface-2106.07177.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Put-Call Parity

- **Primary paper:** `papers/02-derivatives/options-arbitrage/put-call-parity-2203.16292.pdf`
- **SHA-256:** `82648435529ea72111b22fcb50b8f35bf26c0f26320c14bc833350757d0dc060`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-arbitrage/put-call-parity-2203.16292.ipynb`
- **Experiment/data:** deterministic Black–Scholes European call/put pricing with a deliberately stale put quote. No external data downloaded.
- **Dataset priority used:** synthetic — option-pricing diagnostic.
- **Result:** matched European prices satisfied parity to numerical precision; a $0.80 put overpricing produced a -$0.80 residual, while executable bid/ask, financing, and exercise assumptions remain necessary for an arbitrage claim.
- **Related corpus links:** `papers/02-derivatives/options-arbitrage/arbitrage-free-vol-surface-2106.07177.pdf`; `notebooks/paper-studies/02-derivatives/options-arbitrage/arbitrage-free-vol-surface-2106.07177.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-arbitrage/put-call-parity-2203.16292.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Nonparametric and Arbitrage-Free Construction of Call Surfaces Using l1-Recovery

- **Primary paper:** `papers/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.pdf`
- **SHA-256:** `7ea60cdd86601904c0f38439cc3a6c68d89119270eb181f6b5d9d0cd85e21526`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.ipynb`
- **Experiment/data:** deterministic two-expiry, five-strike synthetic call grid with sparse quote bands; linear-program l1 adjustment subject to strike monotonicity/convexity and zero-rate calendar constraints. No external data downloaded.
- **Dataset priority used:** synthetic — call-surface recovery diagnostic.
- **Result:** the baseline had one seeded static-arbitrage violation, while the LP had zero and stayed within the $1.20 quote tolerance; the $1.10 calendar inconsistency makes a tolerance below $0.55 infeasible.
- **Related corpus links:** `papers/02-derivatives/options-arbitrage/arbitrage-free-vol-surface-2106.07177.pdf`; `notebooks/paper-studies/02-derivatives/options-arbitrage/arbitrage-free-vol-surface-2106.07177.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — An Hilbert Space Approach for a Class of Arbitrage-Free Implied-Volatility Models

- **Primary paper:** `papers/02-derivatives/options-data-infrastructure/hilbert-arbitrage-free-vol-0712.1343.pdf`
- **SHA-256:** `4ed921c2e77c8f286739beeb0cff9ad79e9de5a937356223146462ff4754c3fc`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-data-infrastructure/hilbert-arbitrage-free-vol-0712.1343.ipynb`
- **Experiment/data:** deterministic fixed-strike forward-total-variance state on a 0.01–2.00 year maturity grid, with the Eq. (7) maturity-shift illustration and a negative-state failure case. No external data downloaded.
- **Dataset priority used:** synthetic — implied-volatility dynamics diagnostic.
- **Result:** the positive initial forward state remained positive under the deterministic shift, while the negative-state sensitivity had 30 invalid nodes and locally decreasing total variance; this does not reproduce the SPDE or prove arbitrage freedom.
- **Related corpus links:** `papers/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.pdf`; `notebooks/paper-studies/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-data-infrastructure/hilbert-arbitrage-free-vol-0712.1343.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Algorithmic Market Making for Options

- **Primary paper:** `papers/02-derivatives/options-market-making/01-algorithmic-option-market-making-slides.pdf`
- **SHA-256:** `cfff22799fd98412ead47f1fd76056060107fb357c131727420d1e16f45f32f6`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-market-making/01-algorithmic-option-market-making-slides.ipynb`
- **Experiment/data:** seeded two-option portfolio-vega fill simulation using a linear inventory-aware quote-offset rule and a constant-spread baseline. No external data downloaded.
- **Dataset priority used:** synthetic — option-market-making diagnostic.
- **Result:** mean absolute portfolio vega was 9.12 with the assumed inventory-aware fill response versus 71.27 for constant spreads; the effect disappears if arrivals do not react to quotes.
- **Related corpus links:** `papers/02-derivatives/options-arbitrage/put-call-parity-2203.16292.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-market-making/01-algorithmic-option-market-making-slides.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Risk-Sensitive Option Market Making with Arbitrage-Free eSSVI Surfaces

- **Primary paper:** `papers/02-derivatives/options-market-making/risk-sensitive-essvi-options-mm-2510.04569.pdf`
- **SHA-256:** `d6caacc59039704aefe4de007aeeaecb113d7eff8680a7ee27410ee091234a41`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-market-making/risk-sensitive-essvi-options-mm-2510.04569.ipynb`
- **Experiment/data:** seeded two-maturity eSSVI total-variance lattice with sufficient psi-bound sensitivity and synthetic PnL CVaR diagnostic. No external data downloaded.
- **Dataset priority used:** synthetic — eSSVI/CVaR diagnostic.
- **Result:** valid psi values produced zero sampled variance-calendar and convexity proxies, while psi=2.2 breached both sampled sufficient bounds; tail-shock CVaR95 loss was 2.017 versus 0.941 baseline.
- **Related corpus links:** `papers/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.pdf`; `notebooks/paper-studies/02-derivatives/options-market-making/01-algorithmic-option-market-making-slides.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-market-making/risk-sensitive-essvi-options-mm-2510.04569.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Deep Hedging with Options Using the Implied Volatility Surface

- **Primary paper:** `papers/02-derivatives/options-theory/01-deep-hedging-implied-surface.pdf`
- **SHA-256:** `3593f33d0226dd25412d4fbd212019c28d6d2570402e5cc978c7ae1eab158d35`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-theory/01-deep-hedging-implied-surface.ipynb`
- **Experiment/data:** seeded 12,000-path, 63-business-day Black–Scholes short-ATM-straddle delta-hedging simulation with daily/weekly rebalancing and 0/10 bp underlying transaction-cost sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — terminal hedging-error diagnostic.
- **Result:** daily zero-cost RMSE/CVaR95 were 0.870/2.044 versus weekly 1.881/4.575; 10 bp costs raised daily metrics to 1.045/2.780 without reversing this seeded ranking.
- **Related corpus links:** `papers/02-derivatives/options-market-making/risk-sensitive-essvi-options-mm-2510.04569.pdf`; `notebooks/paper-studies/02-derivatives/options-market-making/risk-sensitive-essvi-options-mm-2510.04569.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-theory/01-deep-hedging-implied-surface.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Pricing Options and Computing Implied Volatilities Using Neural Networks

- **Primary paper:** `papers/02-derivatives/options-theory/02-option-pricing-neural-networks.pdf`
- **SHA-256:** `30a668ad4af719c5a4f618b3b15753920fdac55d9a5caa3f3f9497139700a01b`
- **Identical local aliases:** `papers/02-derivatives/options-volatility/02-neural-option-pricing-implied-vol.pdf`.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-theory/02-option-pricing-neural-networks.ipynb`
- **Experiment/data:** seeded 6,000-sample Black–Scholes normalized-call-price MLP surrogate with independent in-domain and moneyness-extrapolation test sets. No external data downloaded.
- **Dataset priority used:** synthetic — neural pricing-surrogate diagnostic.
- **Result:** in-domain MAE was 0.003899 versus 0.038461 out of domain, with 99th-percentile errors 0.014094 and 0.230237 respectively; no pricing-shape guarantee is established.
- **Related corpus links:** `papers/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.pdf`; `notebooks/paper-studies/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-theory/02-option-pricing-neural-networks.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Reinforcement Learning for Option Hedging: Static Implied-Volatility Fit versus Shortfall-Aware Performance

- **Primary paper:** `papers/02-derivatives/options-theory/04-rl-option-hedging-2026.pdf`
- **SHA-256:** `28f818a3d0060a794467b0eb82a472523320c1c8087bbaf8ce1133793b6c4cd4`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-theory/04-rl-option-hedging-2026.ipynb`
- **Experiment/data:** seeded 16,000-path, 28-business-day Black–Scholes short-call simulation comparing daily delta with a fixed 0.08-delta no-trade band at 20 and 100 bp proportional costs. No external data downloaded.
- **Dataset priority used:** synthetic — shortfall-aware hedge-control diagnostic.
- **Result:** at 20 bp, the band reduced mean cost from 0.432 to 0.349 and shortfall probability from 0.805 to 0.715 while RMSE rose from 0.715 to 0.731; 100 bp cost raised band RMSE to 1.969 and shortfall probability to 0.992.
- **Related corpus links:** `papers/02-derivatives/options-theory/01-deep-hedging-implied-surface.pdf`; `notebooks/paper-studies/02-derivatives/options-theory/01-deep-hedging-implied-surface.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-theory/04-rl-option-hedging-2026.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A Theory of Non-Gaussian Option Pricing

- **Primary paper:** `papers/02-derivatives/options-theory/05-nongaussian-option-pricing.pdf`
- **SHA-256:** `91e75b333c3fa8960d495da4af0fb4536c44200b386b954ef0f3ccacef7361f8`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-theory/05-nongaussian-option-pricing.ipynb`
- **Experiment/data:** seeded variance-matched q=1.4/Student-t tail diagnostic and naive exponential-log-return call-payoff Monte Carlo sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — non-Gaussian return/pricing diagnostic.
- **Result:** the q=1.4 standardized 99.9% absolute-return quantile was 6.113 versus 3.289 Gaussian; naive payoff estimates of 8.281–8.558 are explicitly not option prices because polynomial tails lack the necessary positive exponential moment.
- **Related corpus links:** `papers/02-derivatives/options-theory/02-option-pricing-neural-networks.pdf`; `notebooks/paper-studies/02-derivatives/options-theory/01-deep-hedging-implied-surface.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-theory/05-nongaussian-option-pricing.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Option Pricing Using Quantum Computers

- **Primary paper:** `papers/02-derivatives/options-theory/06-option-pricing-quantum.pdf`
- **SHA-256:** `c572958ff097f6188a70b45b103a7db04ea8d46038c1c887f6cb1ebfd9f42f71`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-theory/06-option-pricing-quantum.ipynb`
- **Experiment/data:** seeded replicated Bernoulli-payoff iid Monte Carlo versus an ideal amplitude-estimation phase-grid resolution calculation for normalized expectation 0.31. No external data downloaded.
- **Dataset priority used:** synthetic — idealized query-complexity diagnostic.
- **Result:** at the largest budget, MC RMSE was 0.003694 versus ideal phase-grid absolute error 0.000076; the latter excludes state loading, payoff encoding, shots, and hardware noise and is not a measured quantum advantage.
- **Related corpus links:** `papers/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.pdf`; `notebooks/paper-studies/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-theory/06-option-pricing-quantum.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Analytic RFR Option Pricing with Smile and Skew

- **Primary paper:** `papers/02-derivatives/options-theory/rfr-option-smile-skew-2301.01260.pdf`
- **SHA-256:** `58c4a4a4045f6c614557535cf859ae7fb9b80732efbc75a3991f7780f02d619b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-theory/rfr-option-smile-skew-2301.01260.ipynb`
- **Experiment/data:** deterministic synthetic Black-76 caplet effective-variance curve, quadratic log-moneyness smile/skew inversion, and widened-domain positivity sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — RFR caplet variance-shape diagnostic.
- **Result:** positive quadratic variance had a 0.044102 minimum and inverted with maximum error 1.78e-13; a widened-domain sensitivity had 130 negative-variance nodes, so the quadratic shape alone is not an admissibility proof.
- **Related corpus links:** `papers/02-derivatives/options-data-infrastructure/hilbert-arbitrage-free-vol-0712.1343.pdf`; `notebooks/paper-studies/02-derivatives/options-data-infrastructure/call-surface-l1-recovery-1506.06997.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-theory/rfr-option-smile-skew-2301.01260.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — From Volatility to Variance: A Skew-Enhanced SABR Model

- **Primary paper:** `papers/02-derivatives/options-theory/sabr-skew-options-2603.27501.pdf`
- **SHA-256:** `8f36d4d6ed796d0423122e0e1de8a0ee49f8662107a9885c52c3526657904fdb`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-theory/sabr-skew-options-2603.27501.ipynb`
- **Experiment/data:** deterministic seeded synthetic implied-volatility cross section generated by Eq. (17), then weighted calibrations of beta=1 Hagan-SABR and skew-SABR with a wider-domain invalidity check. No external data downloaded.
- **Dataset priority used:** synthetic — implied-volatility calibration diagnostic.
- **Result:** skew-SABR reduced the weighted volatility RMSE from 0.001179 to 0.000945 (19.89%) on an Eq. (17)-structured synthetic target; this does not validate the paper's Chinese-market fit claim or static-arbitrage freedom.
- **Related corpus links:** `papers/02-derivatives/options-theory/rfr-option-smile-skew-2301.01260.pdf`; `papers/02-derivatives/options-data-infrastructure/hilbert-arbitrage-free-vol-0712.1343.pdf`; `notebooks/paper-studies/02-derivatives/options-theory/rfr-option-smile-skew-2301.01260.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-theory/sabr-skew-options-2603.27501.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Applying Reinforcement Learning to Option Pricing and Hedging

- **Primary paper:** `papers/02-derivatives/options-volatility/01-rl-option-pricing-hedging.pdf`
- **SHA-256:** `b51c57d356cd73f511a5cfa8ba0e8cc91f2fa2c9bd665312e3b6ed7c950798fb`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/01-rl-option-pricing-hedging.ipynb`
- **Experiment/data:** deterministic independent training/test risk-neutral GBM paths; binned, lambda=0 conditional covariance hedge from Eq. (36) with Eq. (29) recursion versus discrete Black--Scholes delta, using 12 and 4 rehedges. No external data downloaded.
- **Dataset priority used:** synthetic — discrete hedging diagnostic.
- **Result:** test hedging-error RMSE was 1.9768 for the binned QLBS component versus 1.9255 for Black--Scholes delta at 12 rehedges, and 3.2696 versus 3.2540 at 4; fewer rehedges worsened both, while this binned lambda=0 component is neither FQI nor evidence for the thesis's performance claims.
- **Related corpus links:** `papers/02-derivatives/options-theory/04-rl-option-hedging-2026.pdf`; `papers/02-derivatives/options-theory/01-deep-hedging-implied-surface.pdf`; `notebooks/paper-studies/02-derivatives/options-theory/04-rl-option-hedging-2026.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/01-rl-option-pricing-hedging.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A Time-Stepping Deep Gradient Flow Method for Option Pricing in (Rough) Diffusion Models

- **Primary paper:** `papers/02-derivatives/options-volatility/03-time-stepping-option-pricing.pdf`
- **SHA-256:** `0e97c4aa2a411b2ef2e01b65b09f4548eb473e7fad572f2cea67d8df652b9cbe`
- **Identical local aliases:** `papers/02-derivatives/options-volatility/deep-gradient-rough-option-pricing-2403.00746.pdf`.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/03-time-stepping-option-pricing.ipynb`
- **Experiment/data:** deterministic one-dimensional Black--Scholes log-price PDE; exact minimization of the Eq. (3.3)-style finite-difference quadratic energy with explicit drift, at 24 and 96 time steps plus a shrunk-domain sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — PDE pricing diagnostic.
- **Result:** against the 8.393030 Black--Scholes put value, 24 and 96 steps had absolute errors 0.050814 and 0.011722; the discrete energy Hessian was positive, while the finite-domain sensitivity changed the 96-step error to 0.013402 and does not test neural TDGF or rough-volatility accuracy.
- **Related corpus links:** `papers/02-derivatives/options-theory/02-option-pricing-neural-networks.pdf`; `papers/02-derivatives/options-theory/01-deep-hedging-implied-surface.pdf`; `notebooks/paper-studies/02-derivatives/options-theory/02-option-pricing-neural-networks.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/03-time-stepping-option-pricing.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Hedging under rough volatility

- **Primary paper:** `papers/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.pdf`
- **SHA-256:** `f40b1545412295391bd457861ca8dbed0b577da1af202daf50579ecf4905a6e6`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.ipynb`
- **Experiment/data:** seeded 40,000-path Gaussian forward-variance-swap market with a synthetic H=0.10 conditional-variance clock; matched and diffusion-clock VIX-call hedge formulas from PDF p. 11, plus no-hedge and 13-rehedge sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — forward-variance hedge diagnostic.
- **Result:** matched-clock terminal-error RMSE was 0.004783 versus 0.006226 for the diffusion-clock hedge (23.17% reduction) and 0.037250 unhedged; reducing 65 to 13 rehedges raised matched RMSE to 0.006839, while this does not reproduce the paper's historical 27% finding.
- **Related corpus links:** `papers/02-derivatives/options-volatility/03-time-stepping-option-pricing.pdf`; `papers/02-derivatives/options-theory/01-deep-hedging-implied-surface.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/03-time-stepping-option-pricing.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — On options-driven realized volatility forecasting: Information gains via rough volatility model

- **Primary paper:** `papers/02-derivatives/options-volatility/options-driven-rough-vol-2604.02743.pdf`
- **SHA-256:** `026b1468b6df6c67c15118090181c3e45f53a7bb529835c9c7b3b87661fdbbf8`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/options-driven-rough-vol-2604.02743.ipynb`
- **Experiment/data:** seeded 900-day synthetic log-realized-variance process with heterogeneous HAR lags and a genuinely predictive lagged option-derived spot-volatility proxy; OLS train/test HAR, HARX, and separately permuted-proxy control. No external data downloaded.
- **Dataset priority used:** synthetic — realized-volatility forecast diagnostic.
- **Result:** HARX proxy test MSE was 0.000025 versus 0.000027 for HAR (6.32% reduction), with QLIKE 0.005870 versus 0.006290; the shuffled-proxy control returned MSE 0.000027, so the constructed gain depends on timing information and does not validate rough-Heston extraction or the paper's empirical claims.
- **Related corpus links:** `papers/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.pdf`; `papers/07-ml-and-methodology/macro-econometrics/01-yield-curve-gp-forecasting.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/options-driven-rough-vol-2604.02743.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — An Efficient Calibration Framework for Volatility Derivatives under Rough Volatility with Jumps

- **Primary paper:** `papers/02-derivatives/options-volatility/rough-jump-vol-derivatives-calibration-2510.19126.pdf`
- **SHA-256:** `33a377a6bf0a297c129a42ae491bf8aefb872bb0bcda9b8c6da5b661dfefa084`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/rough-jump-vol-derivatives-calibration-2510.19126.ipynb`
- **Experiment/data:** seeded 60,000-increment symmetric alpha-stable pure-jump proxy (alpha=1.70) and Gaussian control; Eqs. (27)--(29) truncated power-variation/activity-signature calculation, root/fallback evaluation, and b(1) truncation diagnostic. No external data downloaded.
- **Dataset priority used:** synthetic — jump-activity diagnostic.
- **Result:** stable b(1) was 1.6879 near alpha=1.70 while Gaussian b(1) was 2.0205; the Eq. (29) root was absent for both finite samples and the paper's nearest-grid fallback hit 1.95, illustrating that the root estimator requires diagnostics and does not calibrate the paper's transform or VIX surface.
- **Related corpus links:** `papers/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.pdf`; `papers/02-derivatives/options-theory/05-nongaussian-option-pricing.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/rough-jump-vol-derivatives-calibration-2510.19126.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Variance Dispersion and Correlation Swaps

- **Primary paper:** `papers/02-derivatives/options-volatility/variance-dispersion-correlation-swaps-1004.0125.pdf`
- **SHA-256:** `ade33c23b6deb5796663187a1e7b6cd26b6061c83ca46e505685d2f419ef96d1`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/variance-dispersion-correlation-swaps-1004.0125.ipynb`
- **Experiment/data:** seeded three-component daily-return simulation with a correlation regime shift; fixed-implied-volatility variance-dispersion/correlation identity on rolling 21-day windows, plus a component-volatility-shock normalization sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — variance-dispersion correlation diagnostic.
- **Result:** the variance-dispersion identity held to 6.94e-18 maximum numerical error; mean fixed-volatility correlation proxy moved from 0.2052 to 0.6113 with the imposed correlation shift, while a component-volatility shock created a 0.2209 gap versus realized-volatility normalization, showing proxy dependence but not the paper's option-volga basis.
- **Related corpus links:** `papers/02-derivatives/options-theory/rfr-option-smile-skew-2301.01260.pdf`; `papers/02-derivatives/options-data-infrastructure/hilbert-arbitrage-free-vol-0712.1343.pdf`; `notebooks/paper-studies/02-derivatives/options-theory/rfr-option-smile-skew-2301.01260.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/variance-dispersion-correlation-swaps-1004.0125.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Weak approximations and VIX option price expansions in forward variance curve models

- **Primary paper:** `papers/02-derivatives/options-volatility/vix-forward-variance-2202.10413.pdf`
- **SHA-256:** `42109942ffc2ec3e976a86818275c055d38813931c7d8c182eea9881c4ed20f4`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/vix-forward-variance-2202.10413.ipynb`
- **Experiment/data:** seeded 80,000-path one-factor exponential-kernel Bergomi forward-variance simulation; arithmetic-average VIX call Monte Carlo versus analytic lognormal geometric-average leading term over 1/12- and 1/4-year windows. No external data downloaded.
- **Dataset priority used:** synthetic — forward-variance VIX-pricing diagnostic.
- **Result:** for the 1/12-year K=0.20 call, arithmetic Monte Carlo was 0.014444 (SE 0.000090) versus geometric-leading 0.014293 (−1.05%); at 1/4 year it was 0.012810 versus 0.012615 (−1.52%), confirming a leading-term discrepancy while omitting the paper's Greek corrections and bounds.
- **Related corpus links:** `papers/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.pdf`; `papers/02-derivatives/options-volatility/03-time-stepping-option-pricing.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/vix-forward-variance-2202.10413.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — On smile properties of volatility derivatives and exotic products: understanding the VIX skew

- **Primary paper:** `papers/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.pdf`
- **SHA-256:** `84e5fe631a86c33376869dd413e2fec016d10faf2a4e9d8cd72cdc434ad8f7c4`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.ipynb`
- **Experiment/data:** deterministic numerical evaluation of Proposition 18's tempered-kernel VIX ATM-skew formula for `f(y)=exp(1.5y)` against the linear `f(y)=1+1.5y` local benchmark; beta and Hurst-index sensitivity sweeps. No external data downloaded.
- **Dataset priority used:** synthetic — VIX-skew asymptotic diagnostic.
- **Result:** the baseline exponential-variance limit was positive at 2.957876, while the zero-curvature linear benchmark was −3.176717; at beta=2 it declined from 9.062706 at H=0.05 to 0.008026 at H=0.45, demonstrating that the Proposition-18 sign depends on variance-function curvature rather than roughness alone.
- **Related corpus links:** `papers/02-derivatives/options-volatility/vix-forward-variance-2202.10413.pdf`; `papers/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/vix-forward-variance-2202.10413.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Nonparametric Pricing and Hedging of Volatility Swaps in Stochastic Volatility Models

- **Primary paper:** `papers/02-derivatives/options-volatility/volatility-swap-hedging-2001.02404.pdf`
- **SHA-256:** `4f1e7d865329427ca3d64f1786b278dcb44086d80ef1f0ae680c44367c4cb373`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/options-volatility/volatility-swap-hedging-2001.02404.ipynb`
- **Experiment/data:** deterministic 20-step synthetic zero-vanna total-implied-volatility path with `q0=0.20`, slope −0.035, curvature 0.18, and `T=0.5`; first- versus second-order variance-swap hedge-ratio evaluation under Eqs. (5.25) and (5.30), plus zero-curvature ablation. No external data downloaded.
- **Dataset priority used:** synthetic — local volatility-swap hedge diagnostic.
- **Result:** the curvature-aware hedge's local change RMSE was 0.00015939 versus 0.00162088 first order (90.17% lower); the ratios were identical in the zero-curvature ablation, demonstrating the stated convexity mechanism but not tradable hedge performance.
- **Related corpus links:** `papers/02-derivatives/options-volatility/variance-dispersion-correlation-swaps-1004.0125.pdf`; `papers/02-derivatives/options-volatility/vix-forward-variance-2202.10413.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/variance-dispersion-correlation-swaps-1004.0125.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/options-volatility/volatility-swap-hedging-2001.02404.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Sizing the Risk: Kelly, VIX, and Hybrid Approaches in Put-Writing on Index Options

- **Primary paper:** `papers/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.pdf`
- **SHA-256:** `d6fd1cce0928631b2451ae49cd0256ff02c08dde0a4bf8291ead882ca6b0dd3d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.ipynb`
- **Experiment/data:** seeded 504-day synthetic short-put outcome process with AR-like VIX state and high-VIX tail-loss regime; strictly 63-day-lagged capped Eq. (4) Kelly, Eq. (21) VIX-rank, Eq. (23) hybrid, and shuffled-VIX failure control. No external data downloaded.
- **Dataset priority used:** synthetic — put-writing sizing diagnostic.
- **Result:** hybrid mean exposure was 0.0336 in low-VIX states versus 0.0033 high-VIX; it had −3.98% maximum drawdown versus −6.70% for capped Kelly, while shuffled VIX yielded a different path (−0.95% return versus −2.80%), showing that this constructed outcome depends on state timing and is not a SPXW performance replication.
- **Related corpus links:** `papers/02-derivatives/options-volatility/volatility-swap-hedging-2001.02404.pdf`; `papers/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Realized GARCH, CBOE VIX, and the Volatility Risk Premium

- **Primary paper:** `papers/02-derivatives/volatility-strategies/realized-garch-vix-vrp-2112.05302.pdf`
- **SHA-256:** `a563feb6d202124d7b6e2e2bb35a0ed4ee2a6a2d82c658069e3cf3549fa29c81`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/volatility-strategies/realized-garch-vix-vrp-2112.05302.ipynb`
- **Experiment/data:** seeded 400-step synthetic dual-shock Realized-GARCH variance path; direct Theorem-1 22-trading-day P/Q VIX recursion, Eq. (9) decomposition, and `xi=0` volatility-risk-compensation sensitivity. No external data downloaded.
- **Dataset priority used:** synthetic — Realized-GARCH VIX/VRP structural diagnostic.
- **Result:** Eq. (9)'s leverage/equity and volatility-shock log-VRP contributions were 0.012060 and 0.053333; mean P forecast was 15.9712 versus Q VIX 16.3470 (0.3758 points), while setting `xi=0` lowered mean Q VIX by 0.3066 points, illustrating the separate volatility-shock mechanism without an empirical fit.
- **Related corpus links:** `papers/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.pdf`; `papers/02-derivatives/options-volatility/vix-forward-variance-2202.10413.pdf`; `notebooks/paper-studies/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/volatility-strategies/realized-garch-vix-vrp-2112.05302.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A note on VIX for postprocessing quantitative strategies

- **Primary paper:** `papers/02-derivatives/volatility-strategies/vix-postprocessing-strategies-2207.04887.pdf`
- **SHA-256:** `170665c2d221c2b7eb8d329ef5089b56db18d6d507a8c4824bf4fcf8fefa6085`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/volatility-strategies/vix-postprocessing-strategies-2207.04887.ipynb`
- **Experiment/data:** seeded 600-day AR-like synthetic VIX and daily strategy with lagged VIX-rise losses; Eq. (1) ER, M/threshold selection on first 300 days only, frozen 300-day test, raw-threshold-bound check, and shuffled-VIX control. No external data downloaded.
- **Dataset priority used:** synthetic — VIX-ER timing-filter diagnostic.
- **Result:** train selected `M=17` and threshold −0.1; test Sharpe/MDD were 2.491/−2.90% filtered versus −1.719/−40.76% baseline, whereas the raw `ER<-1` interpretation produced zero filter events and shuffled VIX yielded −1.492/−36.26%, demonstrating the synthetic benefit requires lagged state alignment and the figure-scaled threshold interpretation.
- **Related corpus links:** `papers/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.pdf`; `notebooks/paper-studies/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/volatility-strategies/vix-postprocessing-strategies-2207.04887.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Rough volatility: evidence from option prices

- **Primary paper:** `papers/02-derivatives/volatility-trading/01-rough-volatility-option-evidence.pdf`
- **SHA-256:** `e3b9fc21ba0c9ee091b31b648938006c3c8ae1892a73e0226e0fc54f4f2a5682`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/volatility-trading/01-rough-volatility-option-evidence.ipynb`
- **Experiment/data:** seeded 800-day fractional-Gaussian log-volatility proxy with true H=0.12; Eq. (1) q=1,2,3 structure-function estimates over 1--40 days, trailing 5/21-day maturity-smoothing sensitivities, and H=0.5 Brownian control. No external data downloaded.
- **Dataset priority used:** synthetic — roughness-estimation and smoothing-bias diagnostic.
- **Result:** raw q=2 H estimate was 0.149 versus 0.724 after 21-day trailing smoothing (upward shift 0.575); q=1/2/3 estimates were 0.158/0.149/0.142 raw and 0.726/0.724/0.712 smoothed, while Brownian control was 0.450 for q=2, illustrating the paper's stated smoothing direction but not its S&P 500 evidence.
- **Related corpus links:** `papers/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.pdf`; `papers/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/volatility-trading/01-rough-volatility-option-evidence.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Roughness of the Implied Volatility

- **Primary paper:** `papers/02-derivatives/volatility-trading/02-roughness-implied-volatility.pdf`
- **SHA-256:** `d51fc870093fd96392255fc56eff831a04fdc7474c965d6d8382514e101f638c`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/volatility-trading/02-roughness-implied-volatility.ipynb`
- **Experiment/data:** seeded 3,600-step fractional-Gaussian rough path (`H=0.15`) and Brownian control; direct Eq. (1)--(3) partition-ratio root estimator with K=30/L=900, sliding windows, trailing-10 smoothing, and shuffled-increment control. No external data downloaded.
- **Dataset priority used:** synthetic — partition-ratio roughness diagnostic.
- **Result:** rough-path mean H was 0.137 (83/90 valid roots) versus 0.506 Brownian and 0.490 after shuffled increments; trailing-10 smoothing raised rough H to 0.621 (90/90 roots), showing estimator sensitivity to temporal dependence and smoothing rather than validating any market claim.
- **Related corpus links:** `papers/02-derivatives/volatility-trading/01-rough-volatility-option-evidence.pdf`; `papers/02-derivatives/options-volatility/vix-skew-vol-derivatives-1808.03610.pdf`; `notebooks/paper-studies/02-derivatives/volatility-trading/01-rough-volatility-option-evidence.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/volatility-trading/02-roughness-implied-volatility.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Volatility options in rough volatility models

- **Primary paper:** `papers/02-derivatives/volatility-trading/03-volatility-options-rough-models.pdf`
- **SHA-256:** `eaf383940e4540dbf34492f3bdf157c0f6b3870a2769b67fe1771a651fa124cb`
- **Identical local aliases:** `papers/02-derivatives/volatility-trading/05-rough-volatility-options.pdf`.
- **Notebook:** `notebooks/paper-studies/02-derivatives/volatility-trading/03-volatility-options-rough-models.ipynb`
- **Experiment/data:** seeded 200,000-path Section-2 lognormal instantaneous-forward-variance call simulation with analytic price/delta, common-random finite-difference hedge check, variance-clock sensitivity, and same-mean nonlognormal-mixture failure case. No external data downloaded.
- **Dataset priority used:** synthetic — lognormal forward-variance option/hedge diagnostic.
- **Result:** at K=0.04, analytic/Monte-Carlo price was 0.006341/0.006313 and analytic/finite-difference delta 0.57926/0.57868; doubling the variance clock raised the price to 0.008908, while a same-mean mixture priced at 0.006105, showing the exact toy hedge depends on the lognormal law rather than forward mean alone.
- **Related corpus links:** `papers/02-derivatives/options-volatility/vix-forward-variance-2202.10413.pdf`; `papers/02-derivatives/options-volatility/hedging-under-rough-vol-2105.04073.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/vix-forward-variance-2202.10413.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/volatility-trading/03-volatility-options-rough-models.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Options Volatility Trading Masterclass for Energy and Commodity Markets

- **Primary paper:** `papers/02-derivatives/volatility-trading/04-ice-options-volatility-masterclass.pdf`
- **SHA-256:** `e113214293a65c547a32bdd878ef8c48b0a8829155590d1cb1c0279090234803`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/02-derivatives/volatility-trading/04-ice-options-volatility-masterclass.ipynb`
- **Experiment/data:** seeded 30-day, 30,000-path Black--Scholes futures-call delta-hedging experiment; fixed 35% implied volatility with 15%, 35%, and 55% realized-volatility scenarios. No external data downloaded.
- **Dataset priority used:** synthetic — long-gamma delta-hedging illustration.
- **Result:** mean delta-hedged P&L was −2.7507 at 15% realized volatility, 0.0062 at 35%, and 2.7594 at 55%; loss probabilities were 100.00%, 50.22%, and 0.37%, illustrating realized-versus-implied volatility exposure but not energy-market trading performance.
- **Related corpus links:** `papers/02-derivatives/options-volatility/volatility-swap-hedging-2001.02404.pdf`; `papers/02-derivatives/volatility-strategies/put-writing-vix-kelly-sizing-2508.16598.pdf`; `notebooks/paper-studies/02-derivatives/options-volatility/volatility-swap-hedging-2001.02404.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/02-derivatives/volatility-trading/04-ice-options-volatility-masterclass.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Designing funding rates for perpetual futures in cryptocurrency markets

- **Primary paper:** `papers/03-crypto/crypto-native-strategies/03-perpetual-funding-design.pdf`
- **SHA-256:** `437775ec55297e2cc200082b9a32fce8664e52c6c29d09c315fb7aab3aa08fae`
- **Identical local aliases:** `papers/03-crypto/crypto-strategies/01-perpetual-futures-funding-rates.pdf`; `papers/03-crypto/crypto-strategies/perpetual-funding-rates-2506.08573.pdf`.
- **Notebook:** `notebooks/paper-studies/03-crypto/crypto-native-strategies/03-perpetual-funding-design.ipynb`
- **Experiment/data:** seeded 4,800-hour synthetic driftless 30%-annualized GBM target with an exogenous mean-reverting quote premium; direct linear Eq. (4.1) funding functional, Eq. (4.4) right-aligned 8-hour trailing funding, 24-hour sensitivity, and `Y=X` zero-funding control. No external data downloaded.
- **Dataset priority used:** synthetic — perpetual-funding window-lag diagnostic.
- **Result:** relative to instantaneous funding, the 8-hour average had RMSE 0.708521 and 14.67% sign mismatch; the 24-hour sensitivity increased these to 1.148798 and 27.27%, while the `Y=X` control was identically zero, illustrating averaging lag without testing price formation or the delayed-BSDE theorem empirically.
- **Related corpus links:** `papers/03-crypto/crypto-strategies/01-perpetual-futures-funding-rates.pdf`; `papers/03-crypto/crypto-strategies/perpetual-funding-rates-2506.08573.pdf`; `papers/03-crypto/crypto-native-strategies/bitcoin-routing-economics-2312.16496.pdf`; `papers/03-crypto/crypto-native-strategies/defi-amm-execution-speculation-2307.03499.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/crypto-native-strategies/03-perpetual-funding-design.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — The four types of stablecoins: A comparative analysis

- **Primary paper:** `papers/03-crypto/crypto-native-strategies/04-stablecoin-agent-simulation.pdf`
- **SHA-256:** `f1bff303d604aba45675379b4000e80d4725f6e64207bb14c44e6a3cf6ff480a`
- **Identical local aliases:** `papers/03-crypto/crypto-native-strategies/stablecoin-market-simulation-2308.07041.pdf`; `papers/03-crypto/crypto-strategies/02-funding-rate-perpetuals.pdf`.
- **Notebook:** `notebooks/paper-studies/03-crypto/crypto-native-strategies/04-stablecoin-agent-simulation.ipynb`
- **Experiment/data:** deterministic 24-step reduced-form central-management diagnostic implementing Eq. (3) price and normalized Eq. (5) endogenous-collateral proportionality; paper-noted 40% step-10 negative shock baseline, 20% sensitivity, 60% failure case, and exogenous-collateral control. No external data downloaded.
- **Dataset priority used:** synthetic — stablecoin collateral-feedback diagnostic.
- **Result:** the 20% endogenous shock recovered to demand/price 100/1.0, while the constructed 40% and 60% endogenous feedback cases reached zero demand, collateral, and price; exogenous control recovered to price 1.0 in every case, illustrating threshold-dependent feedback rather than validating a real stablecoin crash.
- **Related corpus links:** `papers/03-crypto/crypto-native-strategies/stablecoin-market-simulation-2308.07041.pdf`; `papers/03-crypto/crypto-strategies/02-funding-rate-perpetuals.pdf`; `papers/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.pdf`; `papers/03-crypto/crypto-native-strategies/03-perpetual-funding-design.pdf`; `notebooks/paper-studies/03-crypto/crypto-native-strategies/03-perpetual-funding-design.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/crypto-native-strategies/04-stablecoin-agent-simulation.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Rational Economic Behaviours in the Bitcoin Lightning Network

- **Primary paper:** `papers/03-crypto/crypto-native-strategies/bitcoin-routing-economics-2312.16496.pdf`
- **SHA-256:** `1bfa285e78c61ee8aeba71e080370de65040c84fca105b2b8450db6282b568a5`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/03-crypto/crypto-native-strategies/bitcoin-routing-economics-2312.16496.ipynb`
- **Experiment/data:** seeded 14-node synthetic core-periphery payment-channel graph; direct Eq. (1) normalized fee-plus-inverse-capacity Dijkstra weight and Section-III routing-income/capacity ratio over 10,000 fixed 10,000-sat successful payments, with `alpha=0.2` baseline, `alpha=3.0` sensitivity, and `alpha=0` capacity-free control. No external data downloaded.
- **Dataset priority used:** synthetic — Lightning routing economics diagnostic.
- **Result:** ratio/capacity Spearman correlation rose from 0.1716 at `alpha=0` to 0.6429 at baseline and 0.7187 at `alpha=3`; top-three routing-revenue share rose from 69.08% to 88.69% and 100.00%, illustrating route-weight concentration on this synthetic graph rather than the paper's Lightning snapshot result.
- **Related corpus links:** `papers/03-crypto/crypto-native-strategies/formal-l2-forced-queue-2406.16219.pdf`; `papers/03-crypto/crypto-native-strategies/03-perpetual-funding-design.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/crypto-native-strategies/bitcoin-routing-economics-2312.16496.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Liquidation Dynamics in DeFi and the Role of Transaction Fees

- **Primary paper:** `papers/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.pdf`
- **SHA-256:** `d855b0f91d1bfac4105583ad5e7eb7043c52994722ed4d4d2dc7750b650fb687`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.ipynb`
- **Experiment/data:** deterministic Example-1-parameter CPMM diagnostic; direct Eq. (3) swap output and Eq. (8) marginal liquidation profit for a fixed 4-collateral-unit liquidation, fee sweep 0--8%, doubled-depth sensitivity, and 6% fee failure case. No external data downloaded.
- **Dataset priority used:** synthetic — CPMM liquidation-fee diagnostic.
- **Result:** with 5% liquidation bonus, Eq. (8) profit was 373.2371 debt-asset units at 30 bp, zero at the direct boundary `gamma=4.7619%`, and −103.5910 at 6%; this shows the formula-level fee/bonus sign change, not total protocol or sandwich profitability.
- **Related corpus links:** `papers/03-crypto/crypto-native-strategies/04-stablecoin-agent-simulation.pdf`; `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf`; `papers/03-crypto/crypto-native-strategies/03-perpetual-funding-design.pdf`; `notebooks/paper-studies/03-crypto/crypto-native-strategies/04-stablecoin-agent-simulation.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Decentralised Finance and Automated Market Making: Execution and Speculation

- **Primary paper:** `papers/03-crypto/crypto-strategies/defi-amm-execution-speculation-2307.03499.pdf`
- **SHA-256:** `1ef3ce6c293805f643881993641fe692110ff97c53b4896d4b66bd76f4f414b5`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/03-crypto/crypto-strategies/defi-amm-execution-speculation-2307.03499.ipynb`
- **Experiment/data:** seeded fixed-depth synthetic CPMM with direct Eq. (1)/(5) execution costs, Eq. (6) convexity approximation, and Eqs. (9)--(10) oracle-reversion illustration; 1% reserve-sized baseline, 5% sensitivity, and 20% failure check. No external data downloaded.
- **Dataset priority used:** synthetic — CPMM convexity-cost diagnostic.
- **Result:** mean relative error of Eq. (6) versus exact cost was 0.00498 at 1% trade size, 0.02509 at 5%, and 0.09920 at 20%, illustrating the stated small-trade regime without reproducing Uniswap/Binance evidence or a strategy result.
- **Related corpus links:** `papers/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.pdf`; `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf`; `papers/03-crypto/crypto-native-strategies/03-perpetual-funding-design.pdf`; `notebooks/paper-studies/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/crypto-strategies/defi-amm-execution-speculation-2307.03499.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Where Does MEV Really Come From? Revisiting CEX--DEX Arbitrage on Ethereum

- **Primary paper:** `papers/03-crypto/onchain-data/cex-dex-mev-revisited-2604.15973.pdf`
- **SHA-256:** `5d31fcecd7f02a0465bdf22875ef35342775e2cd846e8363a2156dc4a330abc5`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/03-crypto/onchain-data/cex-dex-mev-revisited-2604.15973.ipynb`
- **Experiment/data:** deterministic 200,000-step synthetic log-mispricing Markov-chain diagnostic implementing constant-coefficient Eq. (1) increments and Eqs. (3)--(4) arbitrage-arrival resets; baseline has 1% jump probability, a no-jump ablation, and a `p=1` fast-arbitrage sensitivity. No external data were used; `~/.data/binance-vision/` contains only metadata (`symbols.db`).
- **Dataset market priority:** synthetic.
- **Result:** jump baseline outside-band share was 27.1262% versus 25.6631% without jumps; resetting every eligible prior state (`p=1`) lowered the share to 20.7723%, while new increments could still generate immediate excursions.
- **Related corpus links:** `papers/03-crypto/crypto-strategies/defi-amm-execution-speculation-2307.03499.pdf`; `papers/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.pdf`; `papers/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.pdf`; `notebooks/paper-studies/03-crypto/crypto-strategies/defi-amm-execution-speculation-2307.03499.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/onchain-data/cex-dex-mev-revisited-2604.15973.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Measuring CEX--DEX Extracted Value and Searcher Profitability

- **Primary paper:** `papers/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.pdf`
- **SHA-256:** `576b6d5e60973367175129988fffcab6ef5ccca53509c0338e4d2ea3461a85f0`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.ipynb`
- **Experiment/data:** deterministic 400-trade-per-searcher synthetic implementation of the Section 4.1 median markout-horizon estimator and Eq. (1) extracted-value/PnL accounting; designed peak-decay baseline, near-flat failure control, and CEX taker-fee sensitivity from 1.725 bp to 5 bp. No external data were used; `~/.data/binance-vision/` contains only metadata (`symbols.db`).
- **Dataset market priority:** synthetic.
- **Result:** the designed peak-decay regime recovered its 1.5-second optimum (16.51 bp median gross return), with mean extracted value falling from $18.30 to $14.38 at 5 bp; the flat control nevertheless selected a formal -1-second argmax, demonstrating why such cases cannot identify a hedge horizon.
- **Related corpus links:** `papers/03-crypto/onchain-data/cex-dex-mev-revisited-2604.15973.pdf`; `papers/03-crypto/crypto-strategies/defi-amm-execution-speculation-2307.03499.pdf`; `papers/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.pdf`; `notebooks/paper-studies/03-crypto/onchain-data/cex-dex-mev-revisited-2604.15973.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Quantifying MEV on L2s: A Study of Polygon, Arbitrum, and Optimism

- **Primary paper:** `papers/03-crypto/onchain-data/l2-mev-2309.00629.pdf`
- **SHA-256:** `81a8cc427726725ccf995056258d394b417d7a7b7a1abc9417c0be3eb303297c`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/03-crypto/onchain-data/l2-mev-2309.00629.ipynb`
- **Experiment/data:** deterministic synthetic 12-second-block price path with a brief intraday spike; block-marked USD value versus day-close valuation for a fixed 10,000-token receipt, pre-/at-/post-spike sensitivity, and constant-price ablation. No external data were used; `~/.data/binance-vision/` contains only metadata (`symbols.db`).
- **Dataset market priority:** synthetic.
- **Result:** at the spike the block mark was $94,432.94 versus a $10,285.08 daily-close mark (an $84,147.87 understatement); the constant-price ablation had exactly zero error, illustrating timing sensitivity without estimating realized PnL or L2 MEV totals.
- **Related corpus links:** `papers/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.pdf`; `papers/03-crypto/onchain-data/cex-dex-mev-revisited-2604.15973.pdf`; `papers/03-crypto/crypto-native-strategies/defi-liquidation-dynamics-2602.12104.pdf`; `notebooks/paper-studies/03-crypto/onchain-data/cex-dex-searcher-profitability-2507.13023.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/03-crypto/onchain-data/l2-mev-2309.00629.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Optimal Market Making in Prediction Markets

- **Primary paper:** `papers/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.pdf`
- **SHA-256:** `93692d5e1117f020b388847ec27ca7fc7229fc0a153b033ffe9858bb487acf19`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.ipynb`
- **Experiment/data:** seeded 4,000-path synthetic logistic-belief probability market with fixed-size bounded quoting, binary settlement, paper-style inventory-risk penalties, myopic baseline, inventory-skew heuristic, doubled-skew sensitivity, and zero-skew failure control. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** the inventory-skew heuristic reduced terminal-wealth standard deviation from 1.3493 to 1.3010 and improved the 5th percentile from -3.0375 to -2.7555 versus the myopic rule; the zero-skew control matched the myopic path exactly, but neither policy is the paper's HJB solution.
- **Related corpus links:** `papers/01-core-markets/market-making/02-gueant-optimal-market-making.pdf`; `papers/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.pdf`; `notebooks/paper-studies/03-crypto/onchain-data/l2-mev-2309.00629.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Unravelling the Probabilistic Forest: Arbitrage in Prediction Markets

- **Primary paper:** `papers/04-prediction-markets/prediction-markets/prediction-market-arbitrage-2508.03474.pdf`
- **SHA-256:** `9b55dcf818ff6a7d18d102b4711d86b9c49e374994de4ffd77690469a7d0e930`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/prediction-markets/prediction-market-arbitrage-2508.03474.ipynb`
- **Experiment/data:** deterministic 500-snapshot synthetic exhaustive three-outcome quote process evaluating Definition 3 rebalancing edge and a direct Definition 4 dependent-subset example; 0.2-cent baseline fee, 1-cent sensitivity, and a 1.5-cent final-leg non-atomic adverse-fill control. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** 66.6% of synthetic snapshots retained positive net rebalancing edge after 0.2-cent-per-leg fees, falling to 4.0% at 1-cent fees and 13.8% under the adverse-fill control; the constructed dependent subset difference was 9 cents/share, illustrating gross identities rather than executable Polymarket profit.
- **Related corpus links:** `papers/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.pdf`; `papers/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.pdf`; `papers/03-crypto/onchain-data/l2-mev-2309.00629.pdf`; `notebooks/paper-studies/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/prediction-markets/prediction-market-arbitrage-2508.03474.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Volatility in Prediction Markets: A Structural Approach

- **Primary paper:** `papers/04-prediction-markets/prediction-markets/prediction-market-volatility-2607.08199.pdf`
- **SHA-256:** `b7c09feeaebbbbbe663ab190b65ff9615a35d577d039b008760994ec19087184`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/prediction-markets/prediction-market-volatility-2607.08199.ipynb`
- **Experiment/data:** seeded synthetic 2,400 contract-hour panel implementing Eq. (4) deadline-resolution and Eqs. (6)--(7) DR-AS variances; 1,600/800 train/test split, nonnegative order-flow scale fit, Eq. (10) Winkler interval-score evaluation, square-root-volume sensitivity, and a true-`K=0` ablation. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** fitted log-volume DR-AS had a held-out Winkler score of 0.34891 versus 0.34893 for DR, a tiny designed-panel improvement; square-root volume scored 0.34886, while the `K=0` ablation fitted `K=0` and tied DR exactly, showing proxy choice and signal magnitude matter.
- **Related corpus links:** `papers/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.pdf`; `papers/04-prediction-markets/prediction-markets/prediction-market-arbitrage-2508.03474.pdf`; `papers/02-derivatives/volatility-trading/01-rough-volatility-option-evidence.pdf`; `notebooks/paper-studies/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/prediction-markets/prediction-market-volatility-2607.08199.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — The Signal Credibility Index for Prediction Markets

- **Primary paper:** `papers/04-prediction-markets/prediction-markets/signal-credibility-prediction-markets-2604.27041.pdf`
- **SHA-256:** `aeb4c694253de95322d7e929babd50e16e66af43f6d5734bcb8b9aa7da330c47`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/prediction-markets/signal-credibility-prediction-markets-2604.27041.ipynb`
- **Experiment/data:** seeded synthetic 48-bin post-shock paths implementing logit persistence ratio, two-sided flow, flow-HHI, and Eq. (6) SCI; 600 paths each for informed/liquidity/disagreement baseline regimes, whale and wallet-split-manipulation OOD cases, and 12-bin sensitivity. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** the deliberately separated baseline had AUC 1.000, while the concentrated-whale OOD case averaged SCI 0.204 with 0% above 0.27 and broad wallet-split manipulation averaged 0.784 with 100% above, reproducing the two designed SCI failure modes without external validation.
- **Related corpus links:** `papers/04-prediction-markets/prediction-markets/prediction-market-volatility-2607.08199.pdf`; `papers/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.pdf`; `papers/04-prediction-markets/prediction-markets/prediction-market-arbitrage-2508.03474.pdf`; `notebooks/paper-studies/04-prediction-markets/prediction-markets/prediction-market-volatility-2607.08199.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/prediction-markets/signal-credibility-prediction-markets-2604.27041.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Beating the bookies with their own numbers

- **Primary paper:** `papers/04-prediction-markets/sports-betting/bookies-own-numbers-1710.02824.pdf`
- **SHA-256:** `ae98f6c87887b6561cb83576361325be0349b71c4e56dff92269d96d54a6f602`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/bookies-own-numbers-1710.02824.ipynb`
- **Experiment/data:** seeded 60,000-match synthetic three-outcome, eight-bookmaker odds panel implementing the paper's Eq. (1) inverse-mean-odds consensus proxy and positive-EV maximum-quote screen; consensus-only ablation, 10% stale-quote failure case, and alpha sensitivity. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** the deliberately improved-quote baseline selected 719 bets at +7.35% mean settled return, while removing quote dispersion or applying a 10% quote deterioration produced no eligible bets; this illustrates the strategy's dependence on executable cross-book quote differences rather than validating football-market profitability.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.pdf`; `papers/04-prediction-markets/sports-betting/sports-betting-calibration-2303.06021.pdf`; `papers/04-prediction-markets/prediction-markets/prediction-market-arbitrage-2508.03474.pdf`; `notebooks/paper-studies/04-prediction-markets/prediction-markets/signal-credibility-prediction-markets-2604.27041.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/bookies-own-numbers-1710.02824.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Forecast Sports Outcomes under Efficient Market Hypothesis

- **Primary paper:** `papers/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.pdf`
- **SHA-256:** `13c38862154431e8c9016c39b2cf9d5c0e4c9beef0253b3c47e59cf1f97edc39`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.ipynb`
- **Experiment/data:** seeded synthetic 16,000-match three-outcome odds panel implementing Algorithms 1 (multiplicative), 5 (OO-EPC with fallback), and 6 (one-parameter FL-GLM); 10,000/6,000 chronological train/test split, common-bias sensitivity, and outcome-specific draw-bias failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** in the outcome-specific-bias panel the fitted shared FL-GLM exponent was 0.999 and tied multiplicative test log loss (0.96014), while OO-EPC scored 0.96218 and underpredicted draws; under common-bias sensitivity FL-GLM improved from 0.96756 to 0.96688, illustrating both the intended correction and its draw-specific limitation.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/bookies-own-numbers-1710.02824.pdf`; `papers/04-prediction-markets/sports-betting/sports-betting-calibration-2303.06021.pdf`; `notebooks/paper-studies/04-prediction-markets/sports-betting/bookies-own-numbers-1710.02824.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — A Bayesian approach for determining player abilities in football

- **Primary paper:** `papers/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.pdf`
- **SHA-256:** `cac0944500bc04580f34911995d25da139e2bd0f4d9fa7fd8594af2a8313c0c3`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.ipynb`
- **Experiment/data:** seeded synthetic 30-player, 60-match event-count panel implementing the paper's Eq. (1) Poisson likelihood with fractional-match exposure in a conjugate Gamma posterior special case; 45/15 chronological train/test split, common-rate baseline, weak-prior sensitivity, and low-minute-player failure group. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** player-specific posterior rates reduced held-out Poisson NLL from 0.5081 to 0.4804 and rate MAE from 0.1143 to 0.0642 versus the common-rate baseline; among low-minute players, weak-prior MAE was 0.1407 versus 0.0707 with regular shrinkage, demonstrating sparse-player prior sensitivity.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/football-probabilistic-models-1705.04356.pdf`; `papers/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.pdf`; `notebooks/paper-studies/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Comparing probabilistic predictive models applied to football

- **Primary paper:** `papers/04-prediction-markets/sports-betting/football-probabilistic-models-1705.04356.pdf`
- **SHA-256:** `0f7b19c84c075c3c7568dcba711e55c5c822df664034039a1e31cce1e9b7a449`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/football-probabilistic-models-1705.04356.ipynb`
- **Experiment/data:** seeded synthetic 10-team, 450-match chronological categorical league implementing the pp. 4–5 Dirichlet posterior predictive and equal-weight home/away Mn-Dir1 opinion pool; global-frequency baseline, stronger-prior sensitivity, and mid-test team-strength-shift case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** the Mn-Dir1 pool achieved test log loss 0.8959 and Brier score 0.5213 versus 1.0464 and 0.6365 for the global-frequency baseline; a stronger prior worsened log loss to 0.9345, illustrating the shrinkage tradeoff in the designed panel.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.pdf`; `papers/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.pdf`; `notebooks/paper-studies/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/football-probabilistic-models-1705.04356.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Graph Neural Networks to Predict Sports Outcomes

- **Primary paper:** `papers/04-prediction-markets/sports-betting/gnn-sports-outcomes-2207.14124.pdf`
- **SHA-256:** `c70b40afb400a52090e751274e78335e675020268c1544bbae024c2bffc88a60`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/gnn-sports-outcomes-2207.14124.ipynb`
- **Experiment/data:** seeded synthetic 10-player spatial snapshots using distance-weighted, row-normalized interaction graphs and one-layer graph aggregation; pooled-centroid baseline and adjacency-permutation ablation. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** graph features achieved 0.5840 test log loss and 0.608 accuracy versus 0.7051/0.546 for pooled centroids; permuting adjacency increased loss to 0.6907 and returned accuracy to 0.546, confirming reliance on constructed geometry.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.pdf`; `notebooks/paper-studies/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/gnn-sports-outcomes-2207.14124.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Longitudinal Bayesian networks for assessing NBA team performance

- **Primary paper:** `papers/04-prediction-markets/sports-betting/nba-bayesian-networks-2608.09824.pdf`
- **SHA-256:** `612faec2b204a0632305acd952d042e007bd6365f0309b9d8a686e50c097a97d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/nba-bayesian-networks-2608.09824.ipynb`
- **Experiment/data:** seeded synthetic 300-game binary performance series contrasting smoothed static Bernoulli and first-order dynamic transition models; 200/100 chronological split and no-persistence sensitivity. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** with noisy observations, static test log loss was 0.6979 versus 0.6990 for the dynamic transition model, and no-persistence sensitivity was likewise nearly tied, demonstrating that latent persistence alone does not ensure observable predictive gain.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/football-player-abilities-1710.00001.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/nba-bayesian-networks-2608.09824.ipynb` — executed 2 code cells with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Machine learning for sports betting: accuracy or calibration?

- **Primary paper:** `papers/04-prediction-markets/sports-betting/sports-betting-calibration-2303.06021.pdf`
- **SHA-256:** `60373fb2b63c846c959e19fb3934497a6599c90e0fea68d710d72dda73df5349`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/sports-betting-calibration-2303.06021.ipynb`
- **Experiment/data:** seeded synthetic binary forecasts comparing calibrated and overconfident probability transformations, with accuracy, Brier, log loss, and calibration plot. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** equal 0.6586 accuracy masked Brier/log-loss deterioration from 0.2172/0.6248 to 0.2267/0.7031 under overconfidence.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.pdf`; `notebooks/paper-studies/04-prediction-markets/sports-betting/football-odds-efficiency-2604.17194.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/sports-betting-calibration-2303.06021.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs and 1 embedded plot.

## 2026-08-13 — Prices, Probabilities, and Parlays

- **Primary paper:** `papers/04-prediction-markets/sports-betting/sports-parlays-pricing-bias-2607.14430.pdf`
- **SHA-256:** `839c60d1480b3ddb19b5b72f946e051916b63ea96b9e0f7519e5dd6ce53e75ac`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/sports-parlays-pricing-bias-2607.14430.ipynb`
- **Experiment/data:** seeded synthetic independent four-leg probability panel with contemporaneous product-of-leg benchmark, leg-count parlay markup, and step-like late-time leg-price failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** constructed parlay markups rose from 0.0% for one leg to 6.5% for four legs while middle-life leg prices equalled true probabilities; step-like late prices worsened Brier score, separating product markup from time-conditioned calibration.
- **Related corpus links:** `papers/04-prediction-markets/prediction-markets/signal-credibility-prediction-markets-2604.27041.pdf`; `papers/04-prediction-markets/sports-betting/sports-betting-calibration-2303.06021.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/sports-parlays-pricing-bias-2607.14430.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Bayesian Hierarchical Models for the Prediction of Volleyball Results

- **Primary paper:** `papers/04-prediction-markets/sports-betting/volleyball-bayesian-prediction-1911.08791.pdf`
- **SHA-256:** `92c6648755a562a9d094ebe90ab67d227e7f90e29a136d99d5dc838eccbe2437`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/04-prediction-markets/sports-betting/volleyball-bayesian-prediction-1911.08791.ipynb`
- **Experiment/data:** seeded synthetic eight-team, 300-match point panel implementing the Eq. (1)–(2) Poisson team attack/defence intensity special case; 220/80 chronological split, global-rate baseline, and constructed set-versus-total-points failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** team attack/defence rates reduced held-out aggregate point MAE from 57.429 to 18.411 versus global rates; a constructed 3–2 set score demonstrated that aggregate points do not alone determine the volleyball match winner.
- **Related corpus links:** `papers/04-prediction-markets/sports-betting/football-probabilistic-models-1705.04356.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/04-prediction-markets/sports-betting/volleyball-bayesian-prediction-1911.08791.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Simulation and estimation of an agent-based market-model with a matching engine

- **Primary paper:** `papers/05-systems/agent-based-simulation/01-agent-based-matching-engine.pdf`
- **SHA-256:** `c8613b5b84f86cc9182cd3798aa2fce0dd70353d76cbe637592934ce4a6018a0`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/agent-based-simulation/01-agent-based-matching-engine.ipynb`
- **Experiment/data:** seeded synthetic 6,000-event two-level-book illustration of Eq. (9) imbalance-conditioned provider placement, Pareto-sized orders, a side-blind baseline, and low-κ sensitivity. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** Eq. (9)-style feedback reduced simulated mean spread from 3.6590 ticks under blind placement to 2.3730 ticks at κ=2; the stronger κ=0.25 setting increased it to 3.4763, so stronger feedback was not uniformly beneficial.
- **Related corpus links:** `papers/05-systems/agent-based-simulation/02-market-interventions-virtual-economy.pdf`; `papers/05-systems/agent-based-simulation/market-simulation-agents.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/agent-based-simulation/01-agent-based-matching-engine.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Market Interventions in a Large-Scale Virtual Economy

- **Primary paper:** `papers/05-systems/agent-based-simulation/02-market-interventions-virtual-economy.pdf`
- **SHA-256:** `b28a727a0e27366e0f59f34481c915ecf4a11add65b8ec586ab06370417210ae`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/agent-based-simulation/02-market-interventions-virtual-economy.ipynb`
- **Experiment/data:** seeded synthetic item-week log-price panel implementing the Section 4.2 difference-in-differences contrast; parallel-pretrend baseline and treated-only-pretrend failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** the baseline DiD estimated a 6.74% price effect against the designed 7% intervention, while a treated-only pretrend biased the estimate down to 3.48%, demonstrating the identifying dependence on parallel pretrends.
- **Related corpus links:** `papers/05-systems/agent-based-simulation/01-agent-based-matching-engine.pdf`; `papers/07-ml-and-methodology/causal-trading/01-virtual-market-causal-intervention.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/agent-based-simulation/02-market-interventions-virtual-economy.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — A Financial Market Simulation Environment for Trading Agents Using Deep Reinforcement Learning

- **Primary paper:** `papers/05-systems/agent-based-simulation/market-simulation-agents.pdf`
- **SHA-256:** `7b6bc6310c30f97853be426b23e5eff596c6bf1bf7f1947e591d4988f5b08356`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/agent-based-simulation/market-simulation-agents.ipynb`
- **Experiment/data:** seeded synthetic 4,000-event ZI special case with the Eq. (1) mean-reverting fundamental and Eq. (5)-style threshold execution; η=1 baseline, η=.25 sensitivity, and η=0 failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** lowering η increased simulated fill rate from 0.214 to 0.320 but widened mean spread from 0.720 to 1.725 ticks; η=0 raised fill rate further to 0.373 without establishing allocation, learning, or PnL quality.
- **Related corpus links:** `papers/05-systems/agent-based-simulation/01-agent-based-matching-engine.pdf`; `papers/05-systems/agent-based-simulation/02-market-interventions-virtual-economy.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/agent-based-simulation/market-simulation-agents.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Training Through Failure: Effects of Data Consistency in Parallel Machine Learning Training

- **Primary paper:** `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`
- **SHA-256:** `d81193c0410692d4dbd66427b00ede7f8fb24b3ba376e8d2fefbc149471b95ae`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.ipynb`
- **Experiment/data:** deterministic scalar quadratic optimization with four workers, a 100-step server outage, checkpoint rollback baseline, damped stale-gradient replay, and oversized-replay failure case. No external data used.
- **Dataset market priority:** none.
- **Result:** damped queued-gradient replay reduced final loss to 0.007000 versus 0.036410 after checkpoint rollback; an oversized replay raised loss to 0.064019, illustrating the stale-backlog learning-rate risk.
- **Related corpus links:** `papers/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Latency Bounding by Trading off Consistency in NoSQL Store

- **Primary paper:** `papers/05-systems/data-infrastructure/latency-consistency-nosql-1212.1046.pdf`
- **SHA-256:** `0efbc98ba7791f27e3e89668db45c62c4348032ac1907ff1ec34de711ad058ac`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/data-infrastructure/latency-consistency-nosql-1212.1046.ipynb`
- **Experiment/data:** seeded synthetic ordered staged-replication step-cost model, acquisition-only baseline, increasing latency-budget sensitivity, and execution-cost underprediction failure case. No external data used.
- **Dataset market priority:** none.
- **Result:** a 16 ms budget admitted all five toy steps and benefit 0.86 versus 0 for the 1 ms baseline; underpredicting execution from 9 ms to 4 ms made the chosen 10 ms path cost 14 ms and miss its SLO.
- **Related corpus links:** `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/data-infrastructure/latency-consistency-nosql-1212.1046.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Temporal Logistic Neural Bag-of-Features for Financial Time series Forecasting

- **Primary paper:** `papers/05-systems/data-infrastructure/lob-neural-bag-features-1901.08280.pdf`
- **SHA-256:** `f7fb4ebf29453c3ceebf7be151b3ac352f5cc78927cd07587761e8ba0721c292`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/data-infrastructure/lob-neural-bag-features-1901.08280.ipynb`
- **Experiment/data:** seeded synthetic 60-event sequences with Eq. (7) logistic codeword assignment, Eq. (4) normalized soft assignments, global versus three-region temporal bags, and order-permutation ablation. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** the three-region bag reached 1.000 held-out accuracy on ordering-only labels where global BoF achieved 0.490; after temporal permutation, both were near chance (0.467/0.470).
- **Related corpus links:** `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/data-infrastructure/lob-neural-bag-features-1901.08280.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Redis for Market Monitoring

- **Primary paper:** `papers/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.pdf`
- **SHA-256:** `3d5ccce7d52adaf1aba57cba4ba84f28d64be92b132aa60d13c6ecce8fd6c90b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.ipynb`
- **Experiment/data:** deterministic synthetic 120-snapshot timestamp-keyed cache/pub-sub simulation with 30-record retention, publish-all baseline, paper-style volume-change trigger, and unchanged-volume price-revision failure case. No external data used.
- **Dataset market priority:** none.
- **Result:** publish-all delivered all 120 snapshots and the revision, while volume-change publishing delivered 88 and missed the unchanged-volume revision; both bounded the cache at 30 records.
- **Related corpus links:** `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `papers/05-systems/data-infrastructure/latency-consistency-nosql-1212.1046.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — C++ design patterns for low-latency applications including high-frequency trading

- **Primary paper:** `papers/05-systems/hardware-execution/cpp-low-latency-patterns-2309.04259.pdf`
- **SHA-256:** `504f8375e6eee3098be63123d7858124b0a9917d0430d6ced0a22eb15ac2da8a`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/hardware-execution/cpp-low-latency-patterns-2309.04259.ipynb`
- **Experiment/data:** deterministic 400-tick bounded-ring event-time simulation with identical seeded arrivals, five-tick yield baseline, one-tick spin sensitivity, and capacity-four burst failure case. No external data used.
- **Dataset market priority:** none.
- **Result:** spin checking reduced simulated mean delay from 2.19 to 0.00 ticks but raised checks from 85 to 400; capacity-four buffering dropped 70 events, demonstrating capacity sizing is required.
- **Related corpus links:** `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `papers/05-systems/agent-based-simulation/01-agent-based-matching-engine.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/hardware-execution/cpp-low-latency-patterns-2309.04259.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — CoinTossX: An open-source low-latency high-throughput matching engine

- **Primary paper:** `papers/05-systems/low-latency-systems/02-cointossx-matching-engine.pdf`
- **SHA-256:** `443bbaf82c7689d8699f5b74d9edddd411431107b526a4121f1704a00da8f428`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/02-cointossx-matching-engine.ipynb`
- **Experiment/data:** deterministic integer-tick continuous matching simulation: FIFO price-time baseline, LIFO allocation sensitivity, self-exciting workload sensitivity, and crossing-limit failure check. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** FIFO filled the earlier equal-price order, whereas the LIFO ablation filled the later order; higher feedback increased synthetic arrivals from 160 to 250 and the matcher retained no crossed book.
- **Related corpus links:** `papers/05-systems/agent-based-simulation/01-agent-based-matching-engine.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `papers/05-systems/hardware-execution/cpp-low-latency-patterns-2309.04259.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/02-cointossx-matching-engine.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — FaRM: Fast Remote Memory

- **Primary paper:** `papers/05-systems/low-latency-systems/04-farm-fast-remote-memory.pdf`
- **SHA-256:** `996a7714bec0e9ed493c345fbd5a0e509e294a612c41be2cbb3b362b5dbd6f59`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/04-farm-fast-remote-memory.ipynb`
- **Experiment/data:** deterministic versioned-object state machine with baseline endpoint reads, every-stage writer interleaving sensitivity, and a raw-read mixed-payload failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** five of seven writer-stage snapshots failed version validation; a raw-only reader exposed the mixed `(11, 20)` payload while the fully published `(11, 21)` snapshot passed.
- **Related corpus links:** `papers/05-systems/low-latency-systems/08-fast-rdma-transactions.pdf`; `papers/05-systems/data-infrastructure/latency-consistency-nosql-1212.1046.pdf`; `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `papers/05-systems/low-latency-systems/02-cointossx-matching-engine.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/04-farm-fast-remote-memory.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — IX: A Protected Dataplane Operating System for High Throughput and Low Latency

- **Primary paper:** `papers/05-systems/low-latency-systems/05-ix-dataplane-os.pdf`
- **SHA-256:** `b07760bfdc80b47f45741d14a588eacb628d80eefc456bd5fce1e2712615e8b6`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/05-ix-dataplane-os.ipynb`
- **Experiment/data:** deterministic synthetic event-time batching model: fixed eight-packet baseline, low-load-or-full adaptive sensitivity, and lone final-packet flush failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** adaptive batching reduced mean delay from 4.40 to 2.58 ticks and p95 from 15.30 to 10.65 ticks, while increasing abstract setup work from 186 to 234 units.
- **Related corpus links:** `papers/05-systems/hardware-execution/cpp-low-latency-patterns-2309.04259.pdf`; `papers/05-systems/low-latency-systems/02-cointossx-matching-engine.pdf`; `papers/05-systems/low-latency-systems/04-farm-fast-remote-memory.pdf`; `papers/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/05-ix-dataplane-os.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Flexplane: An Experimentation Platform for Resource Management in Datacenters

- **Primary paper:** `papers/05-systems/low-latency-systems/06-zygos-tail-latency.pdf` (PDF title is Flexplane.)
- **SHA-256:** `89b101a48e2d50cc693aada79f75b74b666ce2b1c0bed61f55d652e12a8fe448`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/06-zygos-tail-latency.ipynb`
- **Experiment/data:** deterministic 250-timeslot synthetic FIFO queue: DropTail baseline, RED EWMA early-drop sensitivity, and an overload-burst failure case. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** RED reduced mean queue from 6.06 to 4.54 packets and mean waiting time from 5.99 to 4.53 ticks, while increasing drops from 105 to 109.
- **Related corpus links:** `papers/05-systems/low-latency-systems/05-ix-dataplane-os.pdf`; `papers/05-systems/low-latency-systems/02-cointossx-matching-engine.pdf`; `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/06-zygos-tail-latency.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Fast Distributed Transactions for RDMA-based Disaggregated Memory

- **Primary paper:** `papers/05-systems/low-latency-systems/08-fast-rdma-transactions.pdf`
- **SHA-256:** `a876c879cf93008f225796cb2252f0a38e8b13ea1310272657f716c78b17914d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/08-fast-rdma-transactions.ipynb`
- **Experiment/data:** deterministic Table-2 RTT lower-bound arithmetic and single-lock FIFO versus strict-priority scheduling sensitivity. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** at an assumed 5-us one-way latency, Table-2 commit lower bounds are 50 us for FaRM, 30 us for FORD, and 20 us for HDTX; priority reduced high-class wait from 6.77 to 0.00 ticks while normal-class wait rose from 0.95 to 3.71.
- **Related corpus links:** `papers/05-systems/low-latency-systems/04-farm-fast-remote-memory.pdf`; `papers/05-systems/data-infrastructure/latency-consistency-nosql-1212.1046.pdf`; `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/08-fast-rdma-transactions.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — P4-compatible High-level Synthesis of Low Latency 100 Gb/s Streaming Packet Parsers in FPGAs

- **Primary paper:** `papers/05-systems/low-latency-systems/09-p4-low-latency-parsers.pdf`
- **SHA-256:** `cc92370f5b5771d282f7d5c4525d56f15e941dbea442cc4b3810f7b22668d2cf`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/09-p4-low-latency-parsers.ipynb`
- **Experiment/data:** deterministic parser-graph pipeline-depth illustration with an inserted spare-stage balancing sensitivity. No external data used.
- **Dataset market priority:** synthetic.
- **Result:** inserting one dummy IPv4 stage reduced path-depth skew from one pipeline stage to zero.
- **Related corpus links:** `papers/05-systems/low-latency-systems/05-ix-dataplane-os.pdf`; `papers/05-systems/hardware-execution/cpp-low-latency-patterns-2309.04259.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/09-p4-low-latency-parsers.ipynb` — executed 1 code cell with no errors.

## 2026-08-13 — Paxos Made Simple
- **Primary paper:** `papers/05-systems/low-latency-systems/11-paxos-made-simple.pdf`
- **SHA-256:** `c83b5141257730d6fd20097ef17ebd02a02dfcb1809bad5873b7739659bb3f2b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/11-paxos-made-simple.ipynb`
- **Experiment/data:** deterministic five-acceptor quorum-intersection enumeration; synthetic.
- **Dataset market priority:** synthetic.
- **Result:** all size-three majorities intersect; size-two quorums admit disjoint pairs.
- **Related corpus links:** `papers/05-systems/low-latency-systems/04-farm-fast-remote-memory.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/11-paxos-made-simple.ipynb` — executed 1 code cell with no errors.

## 2026-08-13 — In Search of an Understandable Consensus Algorithm
- **Primary paper:** `papers/05-systems/low-latency-systems/12-raft.pdf`
- **SHA-256:** `5a5c679b6a7c88007faeff8c3eef19a77e9e5caa8bd7390922584fe8ecf0ce1f`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/12-raft.ipynb`
- **Experiment/data:** deterministic five-server quorum enumeration; synthetic.
- **Dataset market priority:** synthetic.
- **Result:** majority quorums intersect while size-two quorums have disjoint pairs.
- **Related corpus links:** `papers/05-systems/low-latency-systems/11-paxos-made-simple.pdf`; `papers/05-systems/low-latency-systems/04-farm-fast-remote-memory.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/12-raft.ipynb` — executed 1 code cell with no errors.

## 2026-08-13 — Spanner: Google’s Globally-Distributed Database
- **Primary paper:** `papers/05-systems/low-latency-systems/15-spanner.pdf`
- **SHA-256:** `8cf30f4b379da5873dc9f7d82595d5cdc402083091cfff0e7beb00fd84473ea5`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/15-spanner.ipynb`
- **Experiment/data:** synthetic commit-wait arithmetic from clock uncertainty; no external data.
- **Dataset market priority:** synthetic.
- **Result:** increasing the upper clock bound increases required commit wait.
- **Related corpus links:** `papers/05-systems/low-latency-systems/11-paxos-made-simple.pdf`; `papers/05-systems/low-latency-systems/12-raft.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/15-spanner.ipynb` — executed 1 code cell with no errors.

## 2026-08-13 — Dapper, a Large-Scale Distributed Systems Tracing Infrastructure
- **Primary paper:** `papers/05-systems/low-latency-systems/16-dapper-tracing.pdf`
- **SHA-256:** `41baea09d066e0167ca0943968d44f7f07790be700440427f78c034910e5765d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/16-dapper-tracing.ipynb`
- **Experiment/data:** deterministic synthetic trace-ID sampling versus independent-span sampling ablation; no external data.
- **Dataset market priority:** synthetic.
- **Result:** trace-ID sampling retained zero partial traces at 1%, 10%, and 50%, whereas independent sampling produced partial traces at each rate.
- **Related corpus links:** `papers/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `notebooks/paper-studies/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/16-dapper-tracing.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Calvin: Fast Distributed Transactions for Partitioned Database Systems
- **Primary paper:** `papers/05-systems/low-latency-systems/17-calvin-distributed-transactions.pdf`
- **SHA-256:** `097cba7ed0b4500ffd78f3544da23c1561770cbf5bb45aeb7ea89faa25ad6924`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/17-calvin-distributed-transactions.ipynb`
- **Experiment/data:** deterministic synthetic single-hot-record lock queue; preordered execution versus a commit-wait lock-duration baseline.
- **Dataset market priority:** synthetic.
- **Result:** with zero modeled commit wait both policies completed 100 transactions; waits of 1, 3, and 7 ticks reduced the baseline to 50, 25, and 12 completions while preordered execution remained at 100.
- **Related corpus links:** `papers/05-systems/low-latency-systems/11-paxos-made-simple.pdf`; `papers/05-systems/low-latency-systems/12-raft.pdf`; `papers/05-systems/low-latency-systems/15-spanner.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/15-spanner.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/17-calvin-distributed-transactions.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Modeling and Analysis of Cyclic Inhomogeneous Markov Processes
- **Primary paper:** `papers/05-systems/low-latency-systems/19-p4-programming-protocol-independent.pdf` (the filename is misleading; the PDF is the Scholz et al. wind-turbine Markov-process paper).
- **SHA-256:** `b845b75ddd689b66ec13cd30967fc6151276d796a3165487d65bf34e0f12da96`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/19-p4-programming-protocol-independent.ipynb`
- **Experiment/data:** deterministic synthetic two-state, four-phase cyclic Markov simulation; phase-conditioned transition MLE compared with pooled cycle-average baseline.
- **Dataset market priority:** synthetic.
- **Result:** estimated phase-specific $P(0→1)$ values preserved synthetic low/high transitions (0.031, 0.401, 0.368, 0.053), while the pooled baseline was 0.229 at every phase.
- **Related corpus links:** `papers/07-ml-and-methodology/macro-econometrics/bayesian-context-tree-time-series-2106.03023.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.pdf`; `papers/02-derivatives/options-volatility/03-time-stepping-option-pricing.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/19-p4-programming-protocol-independent.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Building on Quicksand
- **Primary paper:** `papers/05-systems/low-latency-systems/building-on-quicksand-fault-tolerance-0909.1788.pdf`
- **SHA-256:** `c63d8240eaf133037cd741f92d6e38e69ee0ad54688ccebacfd1d5d2526c077a`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/building-on-quicksand-fault-tolerance-0909.1788.ipynb`
- **Experiment/data:** deterministic synthetic asynchronous-log-shipping failover with 20 unit-credit requests; idempotent request ledger versus no-identity retry ablation.
- **Dataset market priority:** synthetic.
- **Result:** keyed retries recovered the intended balance of 20 at every tested replicated prefix; no-identity retries over-credited by 5, 15, and 20 when that many requests had already shipped.
- **Related corpus links:** `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `papers/05-systems/data-infrastructure/latency-consistency-nosql-1212.1046.pdf`; `papers/05-systems/low-latency-systems/17-calvin-distributed-transactions.pdf`; `notebooks/paper-studies/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/building-on-quicksand-fault-tolerance-0909.1788.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Ira: Efficient Transaction Replay for Distributed Systems
- **Primary paper:** `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`
- **SHA-256:** `07ff149342513358501fabab64da65c68413a0bd034261e14304524aa4880862`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.ipynb`
- **Experiment/data:** deterministic Figure-1 cache illustration with LRU versus complete advisory working-set prefetch; capacity-one failure case.
- **Dataset market priority:** synthetic.
- **Result:** at capacity two or three the hint fetched C once and yielded zero demand replay misses, versus LRU's two and one misses; capacity one could not hold the working set and fell back to LRU.
- **Related corpus links:** `papers/05-systems/low-latency-systems/12-raft.pdf`; `papers/05-systems/low-latency-systems/17-calvin-distributed-transactions.pdf`; `papers/05-systems/low-latency-systems/08-fast-rdma-transactions.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/17-calvin-distributed-transactions.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Low Latency Trading Architecture
- **Primary paper:** `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`
- **SHA-256:** `dadee61eb49fe94d4947f374d70759597951304eb48c8ea5fde4bac52a4d6252`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`
- **Experiment/data:** deterministic bounded single-producer/single-consumer ring-buffer burst simulation; gated backpressure versus ungated overwrite ablation.
- **Dataset market priority:** synthetic.
- **Result:** gated capacities of four and eight overwrote zero unread events while applying 7 and 3 backpressure events; ungated publication overwrote 7 and 3 unread events respectively.
- **Related corpus links:** `papers/05-systems/low-latency-systems/02-cointossx-matching-engine.pdf`; `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/02-cointossx-matching-engine.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Aeron Repository Overview: Reliable UDP, IPC, Archive, and Cluster
- **Primary paper:** `papers/05-systems/low-latency-systems/web-aeron.pdf` (rendered public repository overview, not a research paper).
- **SHA-256:** `c8675bec3f3980c8977f419e205b1bb28b785fe702166b18c73c8535d9d7d24d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-aeron.ipynb`
- **Experiment/data:** deterministic synthetic ordered stream with two missed live messages; recorded-stream replay versus live-only/unavailable-archive policies.
- **Dataset market priority:** synthetic.
- **Result:** the recorded replay recovered all ten sequence numbers after misses at 3 and 7; without a record, both gaps remained.
- **Related corpus links:** `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/12-raft.pdf`; `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-aeron.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Chronicle Queue Repository Overview: Persisted Low-Latency Messaging
- **Primary paper:** `papers/05-systems/low-latency-systems/web-chronicle-queue.pdf` (rendered public repository documentation, not a research paper).
- **SHA-256:** `0e836776628c9b88242db0c7d731c492299ad7a2d5f8bf15dc054359d5e6992b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-chronicle-queue.ipynb`
- **Experiment/data:** deterministic synthetic persisted-journal reader-index model; successful document close versus failure-before-close restart, plus independent reader positions.
- **Dataset market priority:** synthetic.
- **Result:** successful close advanced restart from `order-0` to `order-1`; failure before close replayed `order-0`, while independent readers retained separate next positions.
- **Related corpus links:** `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-aeron.pdf`; `papers/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.pdf`; `notebooks/paper-studies/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-chronicle-queue.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — The Chubby Lock Service for Loosely-Coupled Distributed Systems
- **Primary paper:** `papers/05-systems/low-latency-systems/web-chubby.pdf`
- **SHA-256:** `35018a7c0f662fe674118b1e2eff37fe857f1f4c01ccdc56a9907c2bc3d31571`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-chubby.ipynb`
- **Experiment/data:** deterministic synthetic delayed-request trace: a former primary's generation-1 write arrives after generation-2 has been issued; recipient-side fencing is compared with an unfenced baseline and reversed-arrival sensitivity.
- **Dataset market priority:** synthetic.
- **Result:** the unfenced resource accepted the delayed generation-1 write and overwrote the newer value, whereas recipient-side monotonic fencing rejected it and retained the generation-2 value.
- **Related corpus links:** `papers/05-systems/low-latency-systems/11-paxos-made-simple.pdf`; `papers/05-systems/low-latency-systems/12-raft.pdf`; `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/11-paxos-made-simple.ipynb`; `notebooks/paper-studies/05-systems/low-latency-systems/12-raft.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-chubby.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — LMAX Disruptor Repository Overview
- **Primary paper:** `papers/05-systems/low-latency-systems/web-disruptor.pdf` (rendered public repository documentation, not a research paper).
- **SHA-256:** `599a726048f272409c3be3edb24f665c0b25653fd4c98904787c151bfa8e6fbe`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-disruptor.ipynb`
- **Experiment/data:** deterministic synthetic capacity-four circular-buffer simulation; consumer-sequence gating versus unsafe modulo-slot reuse, with a slow-consumer sensitivity.
- **Dataset market priority:** synthetic.
- **Result:** a stalled consumer caused the gated model to admit four events and block six without overwrite; unsafe reuse admitted ten and overwrote six unconsumed slots, while periodic consumer progress admitted eight with zero overwrites.
- **Related corpus links:** `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-chronicle-queue.pdf`; `papers/05-systems/low-latency-systems/web-aeron.pdf`; `papers/05-systems/data-infrastructure/redis-market-monitoring-2203.08323.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-disruptor.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — DPDK Programmer’s Guide: Rendered Documentation Index
- **Primary paper:** `papers/05-systems/low-latency-systems/web-dpdk-programmers-guide.pdf` (rendered documentation navigation, not a research paper or substantive guide chapter).
- **SHA-256:** `5ba9946bd21cbe1eb5867a511ede81709d0d480245bb571a5cf678d40453ef2a`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-dpdk-programmers-guide.ipynb`
- **Experiment/data:** deterministic synthetic audit of numbered headings visible in the rendered DPDK 26.07.0 Programmer’s Guide index; narrow packet/device baseline versus the complete index and a device-library ablation.
- **Dataset market priority:** synthetic.
- **Result:** the index contained 67 visible numbered entries across ten families; the narrow packet/device subset had 29, and removing Device Libraries from the full scope removed 15.
- **Related corpus links:** `papers/05-systems/low-latency-systems/web-kernel-bypass-cloudflare.pdf`; `papers/05-systems/low-latency-systems/08-fast-rdma-transactions.pdf`; `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-disruptor.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/08-fast-rdma-transactions.ipynb`; `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-dpdk-programmers-guide.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Kernel Bypass: Cloudflare Operational Note
- **Primary paper:** `papers/05-systems/low-latency-systems/web-kernel-bypass-cloudflare.pdf` (public engineering blog, not a peer-reviewed paper).
- **SHA-256:** `5ea0a89d73ceef9527b33a7904f9766f257b519cc9dc6d38580148a92c8e2b48`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-kernel-bypass-cloudflare.ipynb`
- **Experiment/data:** deterministic arithmetic from the article’s displayed 2015 RX-queue counters; one-queue baseline versus observed four-queue mean and rounded-rate sensitivity.
- **Dataset market priority:** synthetic.
- **Result:** the four stated queue rates summed to 1.8638 Mpps (465,950 pps/core), 0.333 of four independent 1.4-Mpps references; constant-rate projections require 9 cores at the one-queue rate versus 26 at the observed mean.
- **Related corpus links:** `papers/05-systems/low-latency-systems/web-dpdk-programmers-guide.pdf`; `papers/05-systems/low-latency-systems/08-fast-rdma-transactions.pdf`; `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-disruptor.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/08-fast-rdma-transactions.ipynb`; `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-kernel-bypass-cloudflare.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — How to Achieve Low Latency with 10Gbps Ethernet
- **Primary paper:** `papers/05-systems/low-latency-systems/web-low-latency-10gbps-cloudflare.pdf` (public engineering blog, not a peer-reviewed paper).
- **SHA-256:** `ae723c1e43e4a3b69bdc6811defff8c23ce9e2c017fd6e4ac528b11a0b9226dc`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-low-latency-10gbps-cloudflare.ipynb`
- **Experiment/data:** deterministic source-counter analysis of printed three-run UDP echo RTT blocks; naive baseline, minimum-versus-median sensitivity, and RX-interrupt-core placement failure case.
- **Dataset market priority:** synthetic.
- **Result:** transcribed best-case RTT fell from 44.881 microseconds in the naive block to 25.681 after the reported tuning sequence and 17.654 under OpenOnload; polling on the flow’s RX-interrupt CPU was slower than the article’s pinned-polling block.
- **Related corpus links:** `papers/05-systems/low-latency-systems/web-kernel-bypass-cloudflare.pdf`; `papers/05-systems/low-latency-systems/web-dpdk-programmers-guide.pdf`; `papers/05-systems/low-latency-systems/08-fast-rdma-transactions.pdf`; `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/08-fast-rdma-transactions.ipynb`; `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-low-latency-10gbps-cloudflare.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — NetFPGA Website Overview
- **Primary paper:** `papers/05-systems/low-latency-systems/web-netfpga.pdf` (rendered project landing page, not a research paper or hardware specification).
- **SHA-256:** `4a97a47dd200c98b4c501e177855ef0f8596a872fc2b7c8ef6906b811e91a6df`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-netfpga.ipynb`
- **Experiment/data:** deterministic source-audit table of visible NetFPGA platform links and strict lower-bound interpretation of the page’s deployment wording; current-platform baseline versus inclusion of old systems.
- **Dataset market priority:** synthetic.
- **Result:** the page names two current and three old platform links; its deployment wording is compatible with at least 3,501 systems, 301 institutions, and 61 countries, not exact totals.
- **Related corpus links:** `papers/05-systems/hardware-execution/09-p4-low-latency-parsers.pdf`; `papers/05-systems/low-latency-systems/web-kernel-bypass-cloudflare.pdf`; `papers/05-systems/low-latency-systems/web-dpdk-programmers-guide.pdf`; `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-netfpga.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Simple Binary Encoding Repository Overview
- **Primary paper:** `papers/05-systems/low-latency-systems/web-sbe.pdf` (rendered public repository documentation, not a research paper).
- **SHA-256:** `935fab99f969f20616b57854637d5f7dff02307b27cc1f661031217f50c5cf49`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-sbe.ipynb`
- **Experiment/data:** deterministic generic 18-byte fixed-layout codec illustration; exact round trips, signed-price sensitivity, and truncated-frame rejection. It is explicitly not an SBE wire-format reproduction.
- **Dataset market priority:** synthetic.
- **Result:** three fixed frames and a signed-price sensitivity round-tripped exactly; a 17-byte frame was rejected with the expected-length error.
- **Related corpus links:** `papers/05-systems/low-latency-systems/web-aeron.pdf`; `papers/05-systems/low-latency-systems/web-disruptor.pdf`; `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-chronicle-queue.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/lmax-low-latency-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-sbe.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — The Tail at Scale
- **Primary paper:** `papers/05-systems/low-latency-systems/web-tail-at-scale.pdf` (rendered publication record and abstract).
- **SHA-256:** `3a95bed1e3bd5cefb5ee81bb990c203b9538f5964498d651c370b100fc1a3511`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/low-latency-systems/web-tail-at-scale.ipynb`
- **Experiment/data:** deterministic synthetic independent lognormal component-latency simulation; required fan-out baseline/sensitivity and two-replica illustrative ablation.
- **Dataset market priority:** synthetic.
- **Result:** the synthetic 50-shard p99 was 23.781 ms versus 10.165 ms for one shard; selecting the faster of two independent replicas per shard lowered the 50-shard p99 to 9.312 ms.
- **Related corpus links:** `papers/05-systems/low-latency-systems/web-low-latency-10gbps-cloudflare.pdf`; `papers/05-systems/low-latency-systems/web-chubby.pdf`; `papers/05-systems/low-latency-systems/12-raft.pdf`; `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/12-raft.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/low-latency-systems/web-tail-at-scale.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Mechanism Design for Exchange Markets
- **Primary paper:** `papers/05-systems/market-design-auctions/02-mechanism-design-exchange-markets.pdf`
- **SHA-256:** `66132912a2a851707c434baf7e0fd670239c3376fe18370aeb30f418c2bdabf3`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/market-design-auctions/02-mechanism-design-exchange-markets.ipynb`
- **Experiment/data:** deterministic synthetic divisible-resource instance; grid-computed liquid-welfare benchmark with Lemma-4 uniform-price, lower-price, and no-buyer cases.
- **Dataset market priority:** synthetic.
- **Result:** the Lemma-4 price yielded MLW/OPT 0.518 in the illustrative instance, above one half; the lower-price and no-buyer cases yielded the 6.0 original-resource baseline.
- **Related corpus links:** `papers/05-systems/market-design-auctions/03-auction-clearing-randomization.pdf`; `papers/04-prediction-markets/prediction-markets/optimal-prediction-market-making-2607.17991.pdf`; `papers/01-core-markets/market-making/02-gueant-optimal-market-making.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/market-design-auctions/02-mechanism-design-exchange-markets.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Clearing Time Randomization and Transaction Fees for Auction Market Design
- **Primary paper:** `papers/05-systems/market-design-auctions/03-auction-clearing-randomization.pdf`
- **SHA-256:** `24d4aaad9403bc9d23304752e550be0a65da49afa692eac621e1504332acbb12`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/market-design-auctions/03-auction-clearing-randomization.ipynb`
- **Experiment/data:** synthetic timing-payoff illustration of random auction closing and a late-order fee; no market data.
- **Dataset market priority:** synthetic.
- **Result:** deterministic closing selected the latest normalized arrival time; random closing and then a late-order fee selected earlier times in the illustrative model.
- **Related corpus links:** `papers/05-systems/market-design-auctions/02-mechanism-design-exchange-markets.pdf`; `papers/01-core-markets/market-making-microstructure/06-queue-reactive-model.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/market-design-auctions/03-auction-clearing-randomization.ipynb` — executed 1 code cell with no errors.

## 2026-08-13 — P2P Energy Auction Clearing
- **Primary paper:** `papers/05-systems/market-design-auctions/04-p2p-energy-auctions.pdf`
- **SHA-256:** `d4d7a6e465204689b4a36a88a59e47c45bebcc6191ef3054bb11924204288d5f`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/market-design-auctions/04-p2p-energy-auctions.ipynb`
- **Experiment/data:** synthetic sorted bid/ask allocation illustration.
- **Dataset market priority:** synthetic.
- **Result:** compatible bids cleared four synthetic units.
- **Related corpus links:** `papers/05-systems/market-design-auctions/02-mechanism-design-exchange-markets.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/market-design-auctions/04-p2p-energy-auctions.ipynb` — executed 1 code cell with no errors.

## 2026-08-13 — An Open-Source Limit-Order-Book Exchange for Teaching and Research
- **Primary paper:** `papers/05-systems/market-design-auctions/open-source-lob-exchange.pdf`
- **SHA-256:** `ea768aeaa350758511185e6b8848ffb4d3ac2975c695b9fd44b1201711b1f64f`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/market-design-auctions/open-source-lob-exchange.ipynb`
- **Experiment/data:** deterministic synthetic price-time LOB matching; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** a 102-limit buy filled two 101-price units and retained two; a later five-unit market buy filled the three remaining 103-price units and discarded its two-unit shortage.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/06-queue-reactive-model.pdf`; `papers/05-systems/market-design-auctions/03-auction-clearing-randomization.pdf`; `notebooks/paper-studies/05-systems/market-design-auctions/03-auction-clearing-randomization.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/market-design-auctions/open-source-lob-exchange.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — How Industry Tackles Anomalies during Runtime
- **Primary paper:** `papers/05-systems/production-risk-observability/runtime-anomaly-monitoring-2408.07816.pdf`
- **SHA-256:** `ef2c380243e71a4729ff6d3ca6fc8fffafc37b945ca601b8507a4454ae5bb2f3`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/05-systems/production-risk-observability/runtime-anomaly-monitoring-2408.07816.ipynb`
- **Experiment/data:** deterministic synthetic load–latency monitoring diagnostic; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** the latency-only alert generated nine high-load false positives and detected seven of ten injected anomaly minutes; the calibrated load-conditioned residual rule detected all ten with zero false positives in this illustration.
- **Related corpus links:** `papers/05-systems/data-infrastructure/fault-tolerant-checkpoint-replay-2406.05546.pdf`; `papers/05-systems/low-latency-systems/web-tail-at-scale.pdf`; `notebooks/paper-studies/05-systems/low-latency-systems/web-tail-at-scale.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/05-systems/production-risk-observability/runtime-anomaly-monitoring-2408.07816.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — An Exploratory Study of Stock Price Movements from Earnings Calls
- **Primary paper:** `papers/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.pdf`
- **SHA-256:** `954071aa30f46db3fcee6746ab37eab53cc508aa33524664e89bc82d7dbc5fe1`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.ipynb`
- **Experiment/data:** deterministic synthetic event-time labeling and walk-forward feature diagnostic; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** on 40 generated holdout events, the tone threshold attained 0.650 accuracy and 0.905 recall, versus 0.575 and 0.619 for the weaker generated hard-surprise baseline.
- **Related corpus links:** `papers/06-data/news-nlp-sentiment/investor-emotions-earnings-2006.13934.pdf`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Democratization of Retail Trading: Can Reddit’s Wall Street Bets Outperform Investment Bank Analysts?
- **Primary paper:** `papers/06-data/alternative-data/reddit-retail-trading-2301.00170.pdf`
- **SHA-256:** `6f9f88d4c21c432ea030ddfc6c63be0d5a7266bed92a65f3f18785afc90a9db0`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/06-data/alternative-data/reddit-retail-trading-2301.00170.ipynb`
- **Experiment/data:** deterministic synthetic post-flair, ticker-proximity, and consensus-extraction diagnostic; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** proactive posts generated two AAPL buys and a consensus buy; adding two reactive losses removed it under the strict 50%-higher rule, while a post whose buy/sell terms were more than 20 characters from AAPL remained neutral.
- **Related corpus links:** `papers/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.pdf`; `notebooks/paper-studies/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.ipynb`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/alternative-data/reddit-retail-trading-2301.00170.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Object Recognition for Economic Development from Daytime Satellite Imagery
- **Primary paper:** `papers/06-data/alternative-data/satellite-economic-development-2009.05455.pdf`
- **SHA-256:** `1d50f6a3b6f7838f6908223333af5c4f420c1fd78cf48acbebe11e020ffccd7a`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/06-data/alternative-data/satellite-economic-development-2009.05455.ipynb`
- **Experiment/data:** deterministic synthetic rare-object segmentation threshold diagnostic; no external imagery.
- **Dataset market priority:** synthetic.
- **Result:** at a 3% positive-pixel rate, lowering the threshold from 0.50 to 0.25 recovered five additional true pixels but added 71 false positives, decreasing IoU from 0.583 to 0.145.
- **Related corpus links:** `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`; `papers/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.pdf`; `notebooks/paper-studies/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/alternative-data/satellite-economic-development-2009.05455.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Structured Variational Inference in Continuous Cox Process Models
- **Primary paper:** `papers/06-data/data-quality-tick-data/01-structured-variational-point-process.pdf`
- **SHA-256:** `399025e5e82ec7f7e615f9c6848b126ba77d4ac2cae66e58e22b932d5ef7e898`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/06-data/data-quality-tick-data/01-structured-variational-point-process.ipynb`
- **Experiment/data:** deterministic synthetic continuous sigmoidal-Cox thinning simulation; no external tick data.
- **Dataset market priority:** synthetic.
- **Result:** 94 homogeneous proposals partitioned into 44 observed and 50 thinned events; numerical conditional expectations were 38.9 and 41.1, which sum to the 80-event proposal-process expectation.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/06-queue-reactive-model.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/data-quality-tick-data/01-structured-variational-point-process.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — LOBSTER Product Information
- **Primary paper:** `papers/06-data/data-quality-tick-data/lobster-product-information.pdf`
- **SHA-256:** `5123e44c484480ab58dc700da9f2fe21f1923184489f1a0511aeb807880ffaa1`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/06-data/data-quality-tick-data/lobster-product-information.ipynb`
- **Experiment/data:** deterministic synthetic LOBSTER message/orderbook schema parser; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** raw price 911,400 converted to $91.14 and a valid $91.145 midpoint; two hidden-execution/halt messages were retained but their copied book rows were excluded from quote updates.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/06-queue-reactive-model.pdf`; `papers/06-data/data-quality-tick-data/01-structured-variational-point-process.pdf`; `notebooks/paper-studies/06-data/data-quality-tick-data/01-structured-variational-point-process.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/data-quality-tick-data/lobster-product-information.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — BERT-based Financial Sentiment Index and LSTM-based Stock Return Predictability
- **Primary paper:** `papers/06-data/news-nlp-sentiment/01-bert-financial-sentiment.pdf`
- **SHA-256:** `ed82dff8d00b3b920eab58a610536a4c55c75b51971e70c336592a2b4cedce5a`
- **Identical local aliases:** `papers/06-data/news-nlp-sentiment/04-sentiment-lstm-returns.pdf`.
- **Notebook:** `notebooks/paper-studies/06-data/news-nlp-sentiment/01-bert-financial-sentiment.ipynb`
- **Experiment/data:** deterministic synthetic three-class sentiment-index timing diagnostic; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** correctly rolling post-close Friday labels to Monday kept Friday’s index at 1.0; the same-day leakage baseline reduced it to one-third.
- **Related corpus links:** `papers/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.pdf`; `notebooks/paper-studies/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.ipynb`; `papers/06-data/alternative-data/reddit-retail-trading-2301.00170.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/news-nlp-sentiment/01-bert-financial-sentiment.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Financial Sentiment Analysis Using FinBERT with Application in Predicting Stock Movement
- **Primary paper:** `papers/06-data/news-nlp-sentiment/02-finbert-stock-movement.pdf`
- **SHA-256:** `852020613343a77e6a5af1566741acc951ee0b6f419ee6fa29c9b101c63d1605`
- **Identical local aliases:** `papers/06-data/news-nlp-sentiment/03-finbert-sentiment.pdf`.
- **Notebook:** `notebooks/paper-studies/06-data/news-nlp-sentiment/02-finbert-stock-movement.ipynb`
- **Experiment/data:** deterministic synthetic FinBERT-probability aggregation and NSI timing diagnostic; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** rolling a Saturday negative item into Monday changed Monday’s score from the discard-weekend baseline of 0.15 to -0.10, while a -0.98% intraday return remained NSI-neutral under the paper’s 1% threshold.
- **Related corpus links:** `papers/06-data/news-nlp-sentiment/01-bert-financial-sentiment.pdf`; `notebooks/paper-studies/06-data/news-nlp-sentiment/01-bert-financial-sentiment.ipynb`; `papers/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/news-nlp-sentiment/02-finbert-stock-movement.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Causality between Investor Sentiment and the Shares Return on the Moroccan and Tunisian Financial Markets
- **Primary paper:** `papers/06-data/news-nlp-sentiment/05-sentiment-causality-returns.pdf`
- **SHA-256:** `4e9ef5d91581c53d512f2bcc4c67bca077f409c3fbd79713e599f7d7a6fc2e6e`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/06-data/news-nlp-sentiment/05-sentiment-causality-returns.ipynb`
- **Experiment/data:** deterministic synthetic advance/decline and volume process; two-lag restricted-versus-unrestricted Granger-style diagnostic; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** injected lagged-return dependence was detected for the count-only `SENT` proxy (F=504.70691, p<0.00001) but not the volume-normalized `ARMS` proxy, demonstrating proxy sensitivity.
- **Related corpus links:** `papers/06-data/news-nlp-sentiment/01-bert-financial-sentiment.pdf`; `notebooks/paper-studies/06-data/news-nlp-sentiment/01-bert-financial-sentiment.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/news-nlp-sentiment/05-sentiment-causality-returns.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Investor Emotions and Earnings Announcements
- **Primary paper:** `papers/06-data/news-nlp-sentiment/investor-emotions-earnings-2006.13934.pdf`
- **SHA-256:** `aab1a1da1979353db048fb987eefe626df07e874fc98c67d00a83bd2a1d38e05`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/06-data/news-nlp-sentiment/investor-emotions-earnings-2006.13934.ipynb`
- **Experiment/data:** deterministic synthetic seven-emotion message probabilities with follower-weighted `[-10,-2]` event-window aggregation and within-firm fixed-effect diagnostic; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** excluding 24 day-0 messages retained 72 pre-event messages; the injected negative happy-emotion association was recovered by the follower-weighted within-firm slope (-0.0581), with reweighting changing the estimand.
- **Related corpus links:** `papers/06-data/news-nlp-sentiment/01-bert-financial-sentiment.pdf`; `notebooks/paper-studies/06-data/news-nlp-sentiment/01-bert-financial-sentiment.ipynb`; `papers/06-data/alternative-data/earnings-calls-stock-moves-2203.12460.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/06-data/news-nlp-sentiment/investor-emotions-earnings-2006.13934.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning
- **Primary paper:** `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.pdf`
- **SHA-256:** `f722bab98c66401be071ff3a284d80130096421f227cf936a7344dd677405070`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.ipynb`
- **Experiment/data:** deterministic synthetic affine target-shock illustration of FOIL's IRN loss and radius-one temporal environment-label propagation; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** a 1.8-scale/+4-level target shock produced raw MSE 19.946667 but IRN surrogate MSE 0.0, while propagation removed isolated inferred-label flips; this also demonstrates lost original-scale calibration.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.pdf`; `papers/06-data/news-nlp-sentiment/02-finbert-stock-movement.pdf`; `notebooks/paper-studies/06-data/news-nlp-sentiment/02-finbert-stock-movement.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Accounting for Variance in Machine Learning Benchmarks
- **Primary paper:** `papers/07-ml-and-methodology/backtesting-methodology/02-ml-benchmark-variance.pdf`
- **SHA-256:** `1f458f7e606e4db86b207315c049a38b52cacde15ad34def2cc6c29124fc5d4c`
- **Identical local aliases:** `papers/07-ml-and-methodology/backtesting-methodology/benchmark-variance-2103.03098.pdf`.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/02-ml-benchmark-variance.ipynb`
- **Experiment/data:** deterministic Monte Carlo comparison of ideal independent pipeline/tuning reruns with repeated scores sharing a hyperparameter-optimization realization; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** with σ²=0.04 and ρ=0.6, k=500 gives analytic variance 0.024032 for fixed HOpt versus 0.00008 for independent reruns, a 300.4× precision loss; simulated variance matched the identities.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.ipynb`; `papers/06-data/news-nlp-sentiment/02-finbert-stock-movement.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/02-ml-benchmark-variance.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 — Avoiding Backtesting Overfitting by Covariance-Penalties
- **Primary paper:** `papers/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.pdf`
- **SHA-256:** `f144863e04613cedfaf93387b6177485f539ee8ae756eab3a407003f5e183120`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.ipynb`
- **Experiment/data:** deterministic joint-Gaussian signal/return simulation verifying the paper's linear-strategy Sharpe, skewness, and kurtosis formulas at three correlations; no external market data.
- **Dataset market priority:** synthetic.
- **Result:** at ρ=0, simulated strategy kurtosis was 9.0047 despite near-zero Sharpe; at ρ=0.8, simulated/theoretical Sharpe were 0.6245/0.6247, confirming the stated moment relationships and showing why correlation—not raw MSE—matches the objective.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/02-ml-benchmark-variance.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/02-ml-benchmark-variance.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.ipynb` — executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Leakage and the Reproducibility Crisis in ML-based Science
- **Primary paper:** `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`
- **SHA-256:** `c433bceda841ca09fe2fd7ddf857fc0818fdf98553e62e54a37cc394c6f70c42`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.ipynb`
- **Experiment/data source:** deterministic synthetic chronology; compares training-only preprocessing to an illegal train-plus-test transform and applies feature-time availability checks. **Market priority:** synthetic.
- **Result:** the global transform changed the first future observation from 11.0227 to 1.0081 standardized units, while the timestamp check rejected a future feature.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/02-ml-benchmark-variance.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/02-ml-benchmark-variance.ipynb`; `notebooks/paper-studies/06-data/news-nlp-sentiment/02-finbert-stock-movement.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Regularized DeepIV with Model Selection
- **Primary paper:** `papers/07-ml-and-methodology/causal-trading/02-regularized-deepiv.pdf`
- **SHA-256:** `998415fc33f3df80e3fe3c5c31f61288b018abc09e44c80bbb9af77b8f2fa422`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/causal-trading/02-regularized-deepiv.ipynb`
- **Experiment/data source:** deterministic scalar linear-Gaussian IV simulation; OLS learns the conditional first stage and the RDIV second-stage Tikhonov objective is evaluated over weak and strong instruments. **Market priority:** synthetic.
- **Result:** with weak $\pi=0.15$, unregularized standard deviation was 0.9420; $\alpha=0.01$ reduced it to 0.4630 and MSE from 0.9119 to 0.3058, while larger penalties demonstrated shrinkage bias.
- **Related corpus links:** `papers/07-ml-and-methodology/causal-trading/01-virtual-market-causal-intervention.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/causal-trading/02-regularized-deepiv.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - EcoVal: An Efficient Data Valuation Framework for Machine Learning
- **Primary paper:** `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`
- **SHA-256:** `f1e4232c98cc5deb7a308b4fbb8ba4608e6a5b929e899fb95610b3eab5f370e1`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.ipynb`
- **Experiment/data source:** deterministic synthetic two-dimensional classification; known compact clusters are valued using leave-cluster-out utility and the paper's normalized within-cluster corrections. **Market priority:** synthetic.
- **Result:** the intentionally mislabeled cluster member received EcoVal 0.000156192467 versus 0.000156239030 median for the other members, showing the implemented correction can break the equal LCO allocation, although the magnitude was small.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Context-tree Weighting for Real-Valued Time Series
- **Primary paper:** `papers/07-ml-and-methodology/macro-econometrics/bayesian-context-tree-time-series-2106.03023.pdf`
- **SHA-256:** `01b1fbf70965e67e1d71a8887fe469bba3b1a7d7b260e607463f537502db43c0`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/macro-econometrics/bayesian-context-tree-time-series-2106.03023.ipynb`
- **Experiment/data source:** deterministic threshold-AR synthetic series; training-only validation selects a binary observable context, then separate leaf AR slopes are compared with a global AR baseline. **Market priority:** synthetic.
- **Result:** threshold 0 was selected; leaf slopes were -0.4447 and 0.7530, and context AR test MSE was 0.31574 versus 0.39438 for global AR(1).
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/01-time-series-ood-generalization.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/macro-econometrics/bayesian-context-tree-time-series-2106.03023.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Option Pricing with Time-Varying Volatility Risk Aversion
- **Primary paper:** `papers/07-ml-and-methodology/macro-econometrics/option-time-varying-vol-risk-aversion-2204.06943.pdf`
- **SHA-256:** `d861e697b2f90ed52179d637a3082036b8a9d030b669a13678f89f0f4de6b4e8`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/macro-econometrics/option-time-varying-vol-risk-aversion-2204.06943.ipynb`
- **Experiment/data source:** deterministic Monte Carlo mixture over a lognormal variance-risk-ratio state, comparing constant-state, expected-path auxiliary, and scalar second-order option-price approximations. **Market priority:** synthetic.
- **Result:** at log-eta standard deviation 0.60, the second-order absolute error was 0.025377 versus 0.110450 for the expected-path auxiliary approximation; at 0.15 the errors were 0.000081 versus 0.006485.
- **Related corpus links:** `papers/07-ml-and-methodology/macro-econometrics/bayesian-context-tree-time-series-2106.03023.pdf`; `notebooks/paper-studies/07-ml-and-methodology/macro-econometrics/bayesian-context-tree-time-series-2106.03023.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/macro-econometrics/option-time-varying-vol-risk-aversion-2204.06943.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Deep Reinforcement Learning for Stock Portfolio Optimization
- **Primary paper:** `papers/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.pdf`
- **SHA-256:** `266a9ae63df141925f09e818d691c2a29efa6bea0af41a3220becef0bb464add`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.ipynb`
- **Experiment/data source:** deterministic synthetic daily market with cash and three risky assets; implements the paper's price-relative weight transition and proportional-turnover log reward for uniform, follow, and capped-momentum policies. **Market priority:** synthetic.
- **Result:** at a 20-basis-point turnover fee, final wealth fell from 1.01146 to 0.23923 for follow-the-winner and from 1.09552 to 0.92730 for the lower-turnover capped-momentum policy, demonstrating the fee sensitivity of daily reallocations.
- **Related corpus links:** `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/backtesting-covariance-penalties-1905.05023.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Factor Representation and Decision Making in Stock Markets Using Deep Reinforcement Learning
- **Primary paper:** `papers/07-ml-and-methodology/reinforcement-learning/factor-decision-rl-2108.01758.pdf`
- **SHA-256:** `1e5d6e1f6b2880a929b14f8916aa71689071db8a2f0db178c8a78f7044ea0582`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/factor-decision-rl-2108.01758.ipynb`
- **Experiment/data source:** deterministic synthetic factor-return market; trailing-only factor estimates drive long-only softmax targets, which are mixed with price-drifted prior allocations to control turnover. **Market priority:** synthetic.
- **Result:** full retargeting mean risky turnover was 0.034078 versus 0.011725 for 25% target mixing; final wealth was 1.181524 versus 1.189670, illustrating that lower-turnover action persistence can improve the net result in this DGP.
- **Related corpus links:** `papers/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.pdf`; `notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/factor-decision-rl-2108.01758.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - MetaTrader: An Reinforcement Learning Approach Integrating Diverse Policies for Portfolio Optimization
- **Primary paper:** `papers/07-ml-and-methodology/reinforcement-learning/metatrader-2210.01774.pdf`
- **SHA-256:** `a2d32420b337319c4a97d01dbc59df6ffbc53ee4f4683797fadca5e1a3a33b61`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/metatrader-2210.01774.ipynb`
- **Experiment/data source:** deterministic 12-asset, six-regime daily-return simulation. Causal trailing-performance selection switches between frozen momentum and mean-reversion rules; equal-weight, random-selection, and forbidden contemporaneous oracle integrations are explicit controls. **Market priority:** synthetic.
- **Result:** causal selection ended at 0.6936 wealth versus 2.0726 for fixed momentum and 1.0000 for the offsetting average-weight rule, while the invalid same-period oracle reached 225.5802; this failure case demonstrates that causal policy selection need not outperform a persistent expert and that contemporaneous selection is severe leakage.
- **Related corpus links:** `papers/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.pdf`; `notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/deep-rl-portfolio-2012.06325.ipynb`; `papers/07-ml-and-methodology/reinforcement-learning/factor-decision-rl-2108.01758.pdf`; `notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/factor-decision-rl-2108.01758.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/reinforcement-learning/metatrader-2210.01774.ipynb` - executed 3 code cells with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Composable Generative Models
- **Primary paper:** `papers/07-ml-and-methodology/synthetic-data/composable-generative-models-2102.09249.pdf`
- **SHA-256:** `f14356b23cb374c6536986526e276870df11f595975125e736ab6cb488031b4f`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/synthetic-data/composable-generative-models-2102.09249.ipynb`
- **Experiment/data source:** deterministic synthetic three-column categorical table. A shuffled-subset, Laplace-smoothed conditional estimator is compared with a fixed A-B-C autoregressive factorization for predicting A from the otherwise unsupported C-only context; one shuffled prefix draw per row is the ablation. **Market priority:** synthetic.
- **Result:** the fixed-order marginal baseline achieved 0.501333 A-given-C holdout accuracy and had no A|C conditional, while shuffled-subset training achieved 0.892000 and learned both C values' conditionals; reducing to one random prefix draw did not change this result at the available sample size.
- **Related corpus links:** `papers/07-ml-and-methodology/synthetic-data/gan-diffusion-financial-series-2605.27113.pdf`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`; `notebooks/paper-studies/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/synthetic-data/composable-generative-models-2102.09249.ipynb` - executed 2 code cells with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - High-Quality Synthetic Financial Time-Series using a GAN-Diffusion Framework
- **Primary paper:** `papers/07-ml-and-methodology/synthetic-data/gan-diffusion-financial-series-2605.27113.pdf`
- **SHA-256:** `9f096901610a67581bca8e6e20a99e14e1f46f78c274ff0ad22d924c68f8ef3c`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/synthetic-data/gan-diffusion-financial-series-2605.27113.ipynb`
- **Experiment/data source:** deterministic four-asset Gaussian-return simulation. Implements the paper's off-diagonal Pearson cross-correlation-distance diagnostic for independent marginals, a training-correlation-aligned joint generator, and a 50-observation correlation-estimation failure case. **Market priority:** synthetic.
- **Result:** correlation distance was 0.203528 for independent marginals, 0.001736 for the adequately sampled aligned generator, and 0.010648 when alignment used only 50 observations; preserving marginals alone did not preserve dependence.
- **Related corpus links:** `papers/07-ml-and-methodology/synthetic-data/composable-generative-models-2102.09249.pdf`; `notebooks/paper-studies/07-ml-and-methodology/synthetic-data/composable-generative-models-2102.09249.ipynb`; `papers/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.pdf`; `notebooks/paper-studies/07-ml-and-methodology/financial-ml-foundations/01-data-valuation-ml.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/synthetic-data/gan-diffusion-financial-series-2605.27113.ipynb` - executed 2 code cells with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Financial Time Series Augmentation Using Transformer Based GAN Architecture
- **Primary paper:** `papers/07-ml-and-methodology/synthetic-data/transformer-gan-financial-2602.17865.pdf`
- **SHA-256:** `ea11eada16df634eaec9b6c1fc5b63b0e9f4342ba6ffbf9a1455923ef99fdc47`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/07-ml-and-methodology/synthetic-data/transformer-gan-financial-2602.17865.ipynb`
- **Experiment/data source:** deterministic AR(1) simulation with 80 training and 800 untouched test observations. Compares real-only forecasting with 1:1 train-only residual-bootstrap AR augmentation and iid level-resampling augmentation; a nearest-neighbour DTW diagnostic checks temporal fidelity. **Market priority:** synthetic.
- **Result:** AR-preserving augmentation reduced test MSE from 0.65640 to 0.65575 and had nearest-block DTW 7.63608, whereas iid augmentation reduced estimated persistence from 0.82586 to 0.40055, raised MSE to 0.94801, and had DTW 14.97817.
- **Related corpus links:** `papers/07-ml-and-methodology/synthetic-data/gan-diffusion-financial-series-2605.27113.pdf`; `notebooks/paper-studies/07-ml-and-methodology/synthetic-data/gan-diffusion-financial-series-2605.27113.ipynb`; `papers/07-ml-and-methodology/synthetic-data/composable-generative-models-2102.09249.pdf`; `notebooks/paper-studies/07-ml-and-methodology/synthetic-data/composable-generative-models-2102.09249.ipynb`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/07-ml-and-methodology/synthetic-data/transformer-gan-financial-2602.17865.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - A Flash(bot) in the Pan: Measuring Maximal Extractable Value in Private Pools
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/03-flashbot-mev-private-pools.pdf`
- **SHA-256:** `3208f05913628458a3050a4af05ab48ce94fcaf6b66263f2ab386717a7035c04`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/03-flashbot-mev-private-pools.ipynb`
- **Experiment/data source:** deterministic 200,000-confirmed-transaction simulation of the paper's block/pending-transaction intersection classifier, with a fixed 25% true-private share and public-observation coverage sensitivity. Paper Table 1 extraction counts are separately transcribed only for direct-reading share arithmetic. **Market priority:** synthetic.
- **Result:** at 95% public-mempool coverage the classifier labeled 28.712% private instead of the 25.008% truth and private-label precision fell to 87.101%; at 80% coverage the apparent private share rose to 39.968% and precision fell to 62.571%.
- **Related corpus links:** `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `papers/01-core-markets/arbitrage/19-mev-taxonomy-detection-mitigation.pdf`; `papers/01-core-markets/arbitrage/20-demystifying-defi-mev-flashbots.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/03-flashbot-mev-private-pools.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Cross-Chain Arbitrage: The Next Frontier of MEV in Decentralized Finance
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/04-cross-chain-arbitrage-mev.pdf`
- **SHA-256:** `45a8d10b56886bd8827b4e537ff060160ccdb8c3475eeb0478f8ae041e021e3f`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/04-cross-chain-arbitrage-mev.ipynb`
- **Experiment/data source:** deterministic parameter grid implementing Theorem 3.2's inventory-versus-bridge cost inequality for a 2% price gap, negative per-minute token drift, bridge delays from 9 seconds to four hours, and opportunity rates from daily to once per minute. **Market priority:** synthetic.
- **Result:** with a four-minute bridge the model selected bridging at up to one opportunity per five minutes and inventory only at one opportunity per minute; at a four-hour bridge it selected inventory from one opportunity per 30 minutes upward, while daily opportunities still favored bridging.
- **Related corpus links:** `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf`; `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `papers/01-core-markets/arbitrage/20-demystifying-defi-mev-flashbots.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/03-flashbot-mev-private-pools.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/04-cross-chain-arbitrage-mev.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Trading Systems & Market Infrastructure: The 2026 Engineering Guide
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/05-trading-systems-guide.pdf`
- **SHA-256:** `f804996d1d52e5167ef5575cdf0798663c1bf68d7b627842ab9d91b24d324ee2`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/05-trading-systems-guide.ipynb`
- **Experiment/data source:** deterministic FIFO two-stage order-path simulation with fixed 5 microsecond pre-trade risk and 3 microsecond dispatch work, comparing a shared worker against isolated risk/dispatch workers over 20,000 orders and six arrival rates. **Market priority:** synthetic.
- **Result:** at 150,000 orders/s the overloaded shared worker reached 26,406.68 microseconds p99 and 26,673.33 microseconds final latency, while the isolated stages remained at 8.00 microseconds under the explicit fixed-service assumptions; both designs were 8.00 microseconds at 25,000–125,000 orders/s.
- **Related corpus links:** `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-aeron.pdf`; `papers/05-systems/low-latency-systems/16-dapper-tracing.pdf`; `papers/05-systems/production-risk-observability/runtime-anomaly-monitoring-2408.07816.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/05-trading-systems-guide.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Optimize Tick-to-Trade Latency for Digital Assets Exchanges and Trading Platforms on AWS: Part 2
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/07-aws-tick-to-trade.pdf`
- **SHA-256:** `c269992ddebd2138a2fcc8d4badf0614cba615f828819ffb45501e88a062a6f8`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/07-aws-tick-to-trade.ipynb`
- **Experiment/data source:** exact Table 2 arithmetic plus an explicitly illustrative additive p99.9 latency-budget sensitivity using the reported C7i full-slot/metal host values and three placement-path scales. **Market priority:** synthetic.
- **Result:** the transcribed p99.9 metal improvements were 14.54%, 28.39%, and 28.80%; the reported 8.9 microsecond C7i host gain comprised 0.29% of the illustrative cross-region budget, 1.66% cross-AZ, and 15.92% same-AZ.
- **Related corpus links:** `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-kernel-bypass-cloudflare.pdf`; `papers/05-systems/low-latency-systems/06-zygos-tail-latency.pdf`; `papers/01-core-markets/market-making-microstructure/13-optimal-market-making-latency.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/05-trading-systems-guide.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/07-aws-tick-to-trade.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Designing a Production-Grade Low-Latency Trading Platform
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/08-low-latency-platform-architecture.pdf`
- **SHA-256:** `0c4b87d5be9147134fa5ba7aed289afd981674f102db590a0592ecd3b6fab0b7`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/08-low-latency-platform-architecture.ipynb`
- **Experiment/data source:** deterministic six-stage FIFO event-path simulation comparing asynchronous downstream publication against an intentionally blocking 4 microsecond persistence step across 20,000 events and three arrival rates. **Market priority:** synthetic.
- **Result:** at 400,000 events/s the asynchronous critical path remained 3.65 microseconds p99 while its publisher backlog reached 30,006.15 microseconds; the synchronous counterfactual reached 29,706.16 microseconds p99, demonstrating that latency isolation does not remove downstream capacity requirements.
- **Related corpus links:** `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/low-latency-systems/web-disruptor.pdf`; `papers/05-systems/low-latency-systems/web-chronicle-queue.pdf`; `papers/05-systems/low-latency-systems/06-zygos-tail-latency.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/05-trading-systems-guide.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/08-low-latency-platform-architecture.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Matching Engine Architecture: How Price-Time Priority Works in Production
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/09-matching-engine-design.pdf`
- **SHA-256:** `3131fc387048c0e13739ed87228fb4fe7fb50dcf447199d91d1930e4f746e519`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/09-matching-engine-design.ipynb`
- **Experiment/data source:** deterministic integer tick/lot implementation of the article's worked price-time-priority example, with same-price insertion-order sensitivity and client-command duplicate rejection. **Market priority:** synthetic.
- **Result:** a 4-lot buy at 10,100 cents filled A:2 then B:2 at 10,000 cents, leaving B:1; reversing insertion order reversed the first maker, while retrying the same command was rejected without a second mutation.
- **Related corpus links:** `papers/05-systems/low-latency-systems/02-cointossx-matching-engine.pdf`; `papers/05-systems/low-latency-systems/lmax-low-latency-architecture.pdf`; `papers/05-systems/market-design-auctions/open-source-lob-exchange.pdf`; `papers/01-core-markets/market-making-microstructure/20-oxford-market-microstructure-lectures.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/08-low-latency-platform-architecture.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/09-matching-engine-design.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - arbx: I Built an MEV Bot Because a Company Told Me I Was Too Young
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/10-mev-arbitrage-deep-dive.pdf`
- **SHA-256:** `80a677eacf22d20b5d4067281982d24f4c965c9976879f9e84e8e445af7ca86e`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/10-mev-arbitrage-deep-dive.ipynb`
- **Experiment/data source:** deterministic integer-base-unit V2 two-pool route using the post's 0.3% fee formula, L2/L1 cost arithmetic, and dynamic threshold; no local Binance market archive was applicable or used. **Market priority:** synthetic.
- **Result:** the synthetic 1,000 USDC route returned 1,001.95 USDC and cleared at a 15-cent illustrative L1 cost (175-cent net versus 72-cent threshold), but failed when only L1 cost rose to 150 cents (40-cent net versus 220.5-cent threshold).
- **Related corpus links:** `papers/01-core-markets/arbitrage/13-quantitative-economics-amm.pdf`; `papers/01-core-markets/arbitrage/08-defi-costs-arbitrage.pdf`; `papers/01-core-markets/arbitrage/05-non-atomic-arbitrage-defi.pdf`; `papers/01-core-markets/arbitrage/17-quantifying-blockchain-extractable-value.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/04-cross-chain-arbitrage-mev.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/10-mev-arbitrage-deep-dive.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - 7 Ways to Use Order Book Data (MBO) Outside High-Frequency Trading
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.pdf`
- **SHA-256:** `635de71bb98ef9b914ba80d5d2fd59a123ef361c543f6f7f8c3abfb2684b0dc9`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.ipynb`
- **Experiment/data source:** deterministic synthetic order-ID FIFO replay of two MBO sequences with an identical one-level 200-lot bid snapshot and a 150-lot sell. **Market priority:** synthetic.
- **Result:** the same level snapshot produced a 50-lot versus 100-lot passive fill solely from hidden queue order, showing that it identifies only a [50, 100]-lot fill interval for the passive order without MBO sequencing.
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `papers/01-core-markets/market-making-microstructure/06-queue-reactive-model.pdf`; `papers/01-core-markets/market-impact-liquidity/lob-resiliency-1602.00731.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/09-matching-engine-design.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Building High-Frequency Trading Signals in Python with Databento and sklearn
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/12-databento-hft-signals-sklearn.pdf`
- **SHA-256:** `b6080700c5ce85fafae98ca66aa92a8625f64162111b74ff976e35ada43037c2`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/12-databento-hft-signals-sklearn.ipynb`
- **Experiment/data source:** deterministic 6,000-event synthetic order-book feature stream reproducing skew/order-count imbalance definitions and a 3,900/2,100 chronological positive-linear-regression split, with a post-split imbalance-sign-reversal sensitivity. **Market priority:** synthetic.
- **Result:** stable synthetic out-of-sample R² increased from 0.489424 for skew to 0.662097 combined, but all frozen models had negative R² under the explicit relation shift (combined −2.337156).
- **Related corpus links:** `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`; `papers/01-core-markets/market-making-microstructure/10-deeplob.pdf`; `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/12-databento-hft-signals-sklearn.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Databento MBO Schema
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/13-databento-mbo-schema.pdf`
- **SHA-256:** `7c55f0530ef9f8ff20888ababf8fc0a3c8f98365d614ef865a8952b5706fa627`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/13-databento-mbo-schema.ipynb`
- **Experiment/data source:** deterministic synthetic MBO-style add/cancel/reconstruction stream using fixed-point prices and a sequence-gap guard. The local PDF is a one-page documentation shell with no readable schema body; field/action facts are separately attributed to the official source `https://databento.com/docs/schemas-and-data-formats/mbo`. **Market priority:** synthetic.
- **Result:** four contiguous records reconstructed the 100.00/101.00 then 99.50/101.00 touch; a 1→3 sequence gap was rejected before state mutation, preserving the sequence-1 book for snapshot recovery.
- **Related corpus links:** `papers/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.pdf`; `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/13-databento-mbo-schema.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Databento Order Tracking
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/14-databento-order-tracking.pdf`
- **SHA-256:** `64e631f558b7e905f3ef5536a50bcf5984ca58c49ca3c3107c788da147fcbbd6`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/14-databento-order-tracking.ipynb`
- **Experiment/data source:** deterministic synthetic MBO resting-order map covering add, modify, fill, partial cancel, and trade records. The local PDF is a one-page documentation shell with no readable body; action semantics are separately attributed to `https://databento.com/docs/examples/order-book/order-tracking`. **Market priority:** synthetic.
- **Result:** the documented handling retained 7 of 10 bid lots after an `F` then `C(3)` sequence, whereas an intentionally wrong fill-as-removal handler retained zero, demonstrating the double-counting hazard.
- **Related corpus links:** `papers/08-special-topics/blogs-and-engineering-notes/13-databento-mbo-schema.pdf`; `papers/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.pdf`; `papers/01-core-markets/market-making-microstructure/11-lob-survey.pdf`; `papers/05-systems/low-latency-systems/efficient-transaction-replay-2601.21286.pdf`; `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/13-databento-mbo-schema.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/14-databento-order-tracking.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Databento Market Data Documentation
- **Primary paper:** `papers/08-special-topics/blogs-and-engineering-notes/15-databento-market-data-docs.pdf`
- **SHA-256:** `ac3b986d33c028f35ab74e2c184941e85a69d5cadbddae8aa0f7a83d13d6b949`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/15-databento-market-data-docs.ipynb`
- **Experiment/data source:** deterministic two-record synthetic MBP-style availability diagnostic contrasting `ts_recv`-filtered state with a leaky `ts_event`-only filter. The local PDF is a one-page documentation shell; schema/timestamp facts are separately attributed to Databento's official market-data schema and common-field documentation. **Market priority:** synthetic.
- **Result:** at decision receive-time 110, availability-safe filtering used r1 with imbalance 0, while event-time-only filtering leaked delayed r2 and produced imbalance 1.386294.
- **Related corpus links:** `papers/08-special-topics/blogs-and-engineering-notes/12-databento-hft-signals-sklearn.pdf`; `papers/08-special-topics/blogs-and-engineering-notes/13-databento-mbo-schema.pdf`; `papers/08-special-topics/blogs-and-engineering-notes/11-databento-mbo-outside-hft.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`; `notebooks/paper-studies/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/blogs-and-engineering-notes/15-databento-market-data-docs.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Optimising Battery Energy Storage System Trading via Energy Market Operator Price Forecast
- **Primary paper:** `papers/08-special-topics/commodities-energy/bess-trading-aemo-2510.03657.pdf`
- **SHA-256:** `1bbba1035e9ae76fadfc71b962673e882d491b70fe6d6beb01ab666e160461c4`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/commodities-energy/bess-trading-aemo-2510.03657.ipynb`
- **Experiment/data source:** deterministic synthetic 12-interval, 30-minute BESS dispatch diagnostic. It implements a discrete rolling forecast dynamic program consistent with the SOC/revenue mechanics in Eqs. 2.1–2.4 and contrasts it with the thesis’s threshold baseline; no AEMO data or external market archive was used. **Market priority:** synthetic.
- **Result:** on the synthetic path, the rolling forecast controller earned AU$1,745 versus AU$1,425 for the threshold baseline under a six-action cap, while a rank-reversed forecast earned -AU$900.
- **Related corpus links:** `papers/08-special-topics/commodities-energy/probabilistic-electricity-battery-arbitrage-2604.19580.pdf`; `papers/08-special-topics/commodities-energy/decision-focused-energy-arbitrage-2305.00362.pdf`; `papers/05-systems/market-design-auctions/04-p2p-energy-auctions.pdf`; `papers/01-core-markets/arbitrage/09-optimal-statistical-arbitrage.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/commodities-energy/bess-trading-aemo-2510.03657.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Electricity Price Prediction for Energy Storage System Arbitrage: A Decision-focused Approach
- **Primary paper:** `papers/08-special-topics/commodities-energy/decision-focused-energy-arbitrage-2305.00362.pdf`
- **SHA-256:** `6da42a1e810dcdb567f775caaa1ffff0a298af9ee8fd962076c30ce06e9338f3`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/commodities-energy/decision-focused-energy-arbitrage-2305.00362.ipynb`
- **Experiment/data source:** deterministic synthetic four-period, 1 MWh lossless ESS path enumerating constrained actions to calculate the paper’s Eq. 11 decision regret. It contrasts a lower-MSE forecast that misses a useful cycle with a higher-MSE rank-preserving forecast. **Market priority:** synthetic.
- **Result:** the lower-MSE forecast (1,606.25) earned US$80 with US$80 Eq. 11 regret, while the higher-MSE rank-preserving forecast (8,200) earned the US$160 oracle benefit with zero regret.
- **Related corpus links:** `papers/08-special-topics/commodities-energy/bess-trading-aemo-2510.03657.pdf`; `notebooks/paper-studies/08-special-topics/commodities-energy/bess-trading-aemo-2510.03657.ipynb`; `papers/08-special-topics/commodities-energy/probabilistic-electricity-battery-arbitrage-2604.19580.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/commodities-energy/decision-focused-energy-arbitrage-2305.00362.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Probabilistic Forecasting for Day-ahead Electricity Prices, Battery Trading Strategies and the Economic Evaluation of Predictive Accuracy
- **Primary paper:** `papers/08-special-topics/commodities-energy/probabilistic-electricity-battery-arbitrage-2604.19580.pdf`
- **SHA-256:** `0b45efef4c8d1b7de2ee258adb504bf53819b8480fd8183c196a67e2ad0fd4b1`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/commodities-energy/probabilistic-electricity-battery-arbitrage-2604.19580.ipynb`
- **Experiment/data source:** deterministic 100,000-draw synthetic correlated two-hour Gaussian day-ahead price simulation of QBTS coupled limit-order execution. Equal-median Normal forecast cases vary only forecast scale; no electricity-market archive was used. **Market priority:** synthetic.
- **Result:** increasing forecast scale from 10 to 20 reduced acceptance from 1.34% to 0.01% and increased conditional accepted-trade profit from US$65.16 to US$78.29, while the correctly scaled forecast had the better marginal proper log score.
- **Related corpus links:** `papers/08-special-topics/commodities-energy/decision-focused-energy-arbitrage-2305.00362.pdf`; `notebooks/paper-studies/08-special-topics/commodities-energy/decision-focused-energy-arbitrage-2305.00362.ipynb`; `papers/08-special-topics/commodities-energy/bess-trading-aemo-2510.03657.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/commodities-energy/probabilistic-electricity-battery-arbitrage-2604.19580.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Pricing Credit Default Swap Subject to Counterparty Risk and Collateralization
- **Primary paper:** `papers/08-special-topics/credit-default/01-cds-counterparty-risk.pdf`
- **SHA-256:** `3ecc9065a410e64569cfc06eb19618f2f59cadfe9c47106a3835a50e36f9f714`
- **Identical local aliases:** `papers/08-special-topics/credit-default/02-cds-counterparty-risk.pdf`; `papers/08-special-topics/credit-default/03-cds-counterparty-collateral.pdf`.
- **Notebook:** `notebooks/paper-studies/08-special-topics/credit-default/01-cds-counterparty-risk.ipynb`
- **Experiment/data source:** deterministic synthetic one-period trivariate-Bernoulli calculation implementing Eqs. 3–7 with fixed 10% marginals and zero pairwise covariances while varying comvariance. **Market priority:** synthetic.
- **Result:** changing theta from -0.0005 to 0.0005 changed triple-default probability from 0.05% to 0.15% while preserving the C marginal at 10% and B–C covariance at zero; theta=0.01 made an implied state probability negative.
- **Related corpus links:** `papers/01-core-markets/risk-management/02-calibrate-probabilistic-models.pdf`; `papers/01-core-markets/portfolio-construction/08-end-to-end-risk-budgeting.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/credit-default/01-cds-counterparty-risk.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Herding Behavior in Cryptocurrency Markets
- **Primary paper:** `papers/08-special-topics/macro-cross-asset/herding-cryptocurrency-1806.11348.pdf`
- **SHA-256:** `dbf69a2f48a60e99abddb5335ca49aca275eae0245d32758146312a7f7ea2929`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/macro-cross-asset/herding-cryptocurrency-1806.11348.ipynb`
- **Experiment/data source:** deterministic synthetic 400-day, 50-asset cross-section implementing the paper’s CSAD and Eq. 4 CCK regression across known dispersion-contraction and dispersion-expansion regimes. No crypto market data used. **Market priority:** synthetic.
- **Result:** the contraction regime produced gamma2=-0.775975, expansion gamma2=1.058085, and pooling them reduced gamma2 to -0.005909, showing how opposite regimes can mask the static diagnostic.
- **Related corpus links:** `papers/01-core-markets/regime-detection/02-regime-switching-volatility.pdf`; `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/macro-cross-asset/herding-cryptocurrency-1806.11348.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Protecting Retail Investors from Order Book Spoofing using a GRU-based Detection Model
- **Primary paper:** `papers/08-special-topics/market-surveillance/spoofing-gru-2110.03687.pdf`
- **SHA-256:** `18e45e5c996ab3a4a930e4b324d05e4e22d3e4defc318c9e0779c9e29aa78992`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/market-surveillance/spoofing-gru-2110.03687.ipynb`
- **Experiment/data source:** deterministic synthetic 100-update L2-like sequences; a one-layer GRU trains on the pre-cancellation 80-update prefix using six paper-aligned features. `~/.data/binance-vision/` contained only `symbols.db`, so no exchange archive was used. **Market priority:** synthetic.
- **Result:** on the held-out synthetic set, the early GRU obtained 100% recall versus 0% for a cancellation-rule baseline that cannot alert pre-cancellation; lowering precursor strength reduced frozen-model recall to 30%.
- **Related corpus links:** `papers/08-special-topics/market-surveillance/spoofing-interpretable-pnn-2504.15908.pdf`; `papers/01-core-markets/market-making-microstructure/15-mathematical-framework-order-book.pdf`; `papers/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.pdf`; `notebooks/paper-studies/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/market-surveillance/spoofing-gru-2110.03687.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Learning the Spoofability of Limit Order Books With Interpretable Probabilistic Neural Networks
- **Primary paper:** `papers/08-special-topics/market-surveillance/spoofing-interpretable-pnn-2504.15908.pdf`
- **SHA-256:** `f00c84ae4547f984d596ca2e5f9b8a95fa7dc8d768422b388f214168562a35e2`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/market-surveillance/spoofing-interpretable-pnn-2504.15908.ipynb`
- **Experiment/data source:** deterministic synthetic event-level limit/market order flows; a Gaussian probabilistic neural network fits one-second mid-price moves from spread and a distance-aware exponential limit-flow feature. `~/.data/binance-vision/` contained only `symbols.db`, so no exchange archive was used. **Market priority:** synthetic.
- **Result:** the same USD 20,000 synthetic bid insertion had standardized predicted move 1.5241 at 1 bp, -0.0138 at 20 bp, and -0.1739 at 100 bp; a size-only ablation could not distinguish distance.
- **Related corpus links:** `papers/08-special-topics/market-surveillance/spoofing-gru-2110.03687.pdf`; `notebooks/paper-studies/08-special-topics/market-surveillance/spoofing-gru-2110.03687.ipynb`; `papers/01-core-markets/market-making-microstructure/29-deep-hawkes-market-making.pdf`; `papers/01-core-markets/market-making-microstructure/09-queue-imbalance-price-predictor.pdf`; `papers/01-core-markets/market-making-microstructure/08-price-impact-order-book-events.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/market-surveillance/spoofing-interpretable-pnn-2504.15908.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Trend-Following Strategies via Dynamic Momentum Learning
- **Primary paper:** `papers/08-special-topics/mtf-ltf-trend-momentum/dynamic-momentum-learning-2106.08420.pdf`
- **SHA-256:** `635da97a5626d14f9cfa2185b634dce74d27be5040cd7ab73fb326eab095409d`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/mtf-ltf-trend-momentum/dynamic-momentum-learning-2106.08420.ipynb`
- **Experiment/data source:** deterministic 600-month synthetic return process with a fast-to-slow momentum regime change; online logistic candidates use the paper’s model-probability forgetting/likelihood update but not its Laplace state filter. **Market priority:** synthetic.
- **Result:** alpha=0.97 DMS achieved 77.6% full-window direction accuracy versus 69.1% for naive 12-month momentum, but only 71.3% versus 80.3% in the synthetic slow regime; alpha=1.00 retained a lower final slow-model weight (3.1% versus 5.3%).
- **Related corpus links:** `papers/08-special-topics/mtf-ltf-strategies/01-regime-switching-volatility.pdf`; `papers/01-core-markets/regime-detection/02-regime-switching-volatility.pdf`; `papers/07-ml-and-methodology/backtesting-methodology/leakage-reproducibility-2207.07048.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/mtf-ltf-trend-momentum/dynamic-momentum-learning-2106.08420.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Quantum Monte Carlo Algorithm for Option Pricing and Its Complexity Analysis
- **Primary paper:** `papers/08-special-topics/numerical-finance/01-quantum-monte-carlo-black-scholes.pdf`
- **SHA-256:** `9016e3e5cf096a05fff68ac5dc1080ad8058405dabdab866139fd9afdf221349`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/numerical-finance/01-quantum-monte-carlo-black-scholes.ipynb`
- **Experiment/data source:** deterministic classical Monte Carlo pricing of a synthetic two-asset correlated Black–Scholes basket call; no market data or quantum circuit simulation used. **Market priority:** synthetic.
- **Result:** 64,000 paths had standard error 0.05849 versus 0.47424 for 1,000 paths; basket price rose from 6.34305 at correlation -0.5 to 10.62821 at 0.9, rejecting an independence shortcut.
- **Related corpus links:** `papers/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.pdf`; `notebooks/paper-studies/02-derivatives/numerical-finance/quasi-monte-carlo-multi-asset-options-2403.02832.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/numerical-finance/01-quantum-monte-carlo-black-scholes.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Theoretical Option Pricing
- **Primary paper:** `papers/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.pdf`
- **SHA-256:** `2ca1572d78fb93fc656d4a9c3e5464a228df76325a146bc9715f3de2099dbf6b`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.ipynb`
- **Experiment/data source:** deterministic Black–Scholes and CRR evaluation for a synthetic non-dividend European call. **Market priority:** synthetic.
- **Result:** a 250-step CRR call was 9.405474 versus Black–Scholes 9.413403; parity residual was zero, while the call price rose from 5.581877 at 10% volatility to 17.138735 at 40%.
- **Related corpus links:** `papers/08-special-topics/numerical-finance/01-quantum-monte-carlo-black-scholes.pdf`; `notebooks/paper-studies/08-special-topics/numerical-finance/01-quantum-monte-carlo-black-scholes.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Volatility Strategies II: Short Straddles and Strangles
- **Primary paper:** `papers/08-special-topics/options-blogs-notes/03-oic-volatility-strategies.pdf`
- **SHA-256:** `5d3f60be587c07a462166a9cf3ca420924d08a2ea417d2a9f1bcd58c305c735e`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/options-blogs-notes/03-oic-volatility-strategies.ipynb`
- **Experiment/data source:** synthetic expiry-only Black–Scholes-premium comparison of one short straddle and one short strangle. **Market priority:** synthetic.
- **Result:** the USD 100 straddle earned its maximum 4.5729 at USD 100 expiry but lost 15.4271 at USD 80/120; the USD 95–105 strangle earned 1.2183 in its center interval and lost 13.7817 at those tails.
- **Related corpus links:** `papers/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.pdf`; `notebooks/paper-studies/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/options-blogs-notes/03-oic-volatility-strategies.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Options Theory | VolSignals
- **Primary paper:** `papers/08-special-topics/options-blogs-notes/05-volsignals-options-theory.pdf`
- **SHA-256:** `37d2b22abe908768bf32ce2c0bfba9a0f234fa1017364db70d93f077af8e4459`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/options-blogs-notes/05-volsignals-options-theory.ipynb`
- **Experiment/data source:** deterministic Black–Scholes delta and one-step fixed-delta hedge for a synthetic call; no market data used. **Market priority:** synthetic.
- **Result:** the initial delta was 0.5497; fixed-delta hedge residuals were -1.9389 at USD 90 and -1.6871 at USD 110, while a 30% volatility shock at USD 105 changed the residual from -0.4319 to -2.2444.
- **Related corpus links:** `papers/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.pdf`; `notebooks/paper-studies/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.ipynb`; `papers/08-special-topics/options-blogs-notes/03-oic-volatility-strategies.pdf`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/options-blogs-notes/05-volsignals-options-theory.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - MIT OCW 18.642 Lecture 19: Volatility Modeling
- **Primary paper:** `papers/08-special-topics/options-videos/01-mit-volatility-modeling-transcript.pdf`
- **SHA-256:** `7f09b8d1aeb2e958f43685229f012c1859e3954c60bb96e7e65433f58aa84f84`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/options-videos/01-mit-volatility-modeling-transcript.ipynb`
- **Experiment/data source:** deterministic 4,000-day GBM OHLC simulation comparing close-to-close, Parkinson, and Garman-Klass daily variance estimators at 390 and 20 intraday observations. **Market priority:** synthetic.
- **Result:** at 390 observations, Parkinson and Garman-Klass had variance efficiencies of 5.392 and 8.434 relative to close-to-close; at 20 observations their sampled-range estimates fell to 0.0003105 and 0.0002645 versus the true 0.0004000, demonstrating discrete-extrema bias.
- **Related corpus links:** `papers/02-derivatives/volatility-trading/01-rough-volatility-option-evidence.pdf`; `papers/02-derivatives/volatility-strategies/realized-garch-vix-vrp-2112.05302.pdf`; `papers/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.pdf`; `notebooks/paper-studies/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/options-videos/01-mit-volatility-modeling-transcript.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.

## 2026-08-13 - Lecture 23: Options Markets
- **Primary paper:** `papers/08-special-topics/options-videos/02-yale-options-markets-lecture.pdf`
- **SHA-256:** `d90f90cba37ca2dd674b4087a81d901338fa2454d342ae97f7f6c4535dac3308`
- **Identical local aliases:** none.
- **Notebook:** `notebooks/paper-studies/08-special-topics/options-videos/02-yale-options-markets-lecture.ipynb`
- **Experiment/data source:** deterministic one-period, no-dividend binomial call/put replication and put-call-parity check for USD 100 underlying and strike, plus strike sensitivity and an inadmissible-rate failure case. **Market priority:** synthetic.
- **Result:** the baseline risk-neutral probability was 0.48571429, call and put values were USD 9.5238 and USD 7.5630, and both the parity residual and difference between state-contingent hedge values were zero; $R=1.25>u$ correctly failed the no-arbitrage check.
- **Related corpus links:** `papers/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.pdf`; `notebooks/paper-studies/08-special-topics/options-blogs-notes/01-oic-theoretical-option-pricing.ipynb`; `papers/08-special-topics/options-blogs-notes/05-volsignals-options-theory.pdf`; `notebooks/paper-studies/08-special-topics/options-videos/01-mit-volatility-modeling-transcript.ipynb`.
- **Verification:** `python3 /tmp/execute_notebook.py notebooks/paper-studies/08-special-topics/options-videos/02-yale-options-markets-lecture.ipynb` - executed 1 code cell with no errors; structural inspection found 0 error outputs.
