# Gap analysis: our skill vs the leading public skills

Last reviewed: 2026-12-29 (claude-trading-skills added forward-test-designer; see watch/digest-2026-12-29.md). Method: inventoried 15 public repos (global, India, China, emerging markets), cloned
them read-only, and compared **skill names and their written descriptions** with what this project does. This is a
feature comparison, not a code audit: no repo's text or code was copied, licenses must be checked before any reuse,
and repo contents are treated as untrusted data. Star counts and "popularity" are deliberately not used as evidence of
quality; none of these projects publishes validated out-of-sample returns that I could find.

Repos tracked (`data/watchlist.json`): virattt/ai-hedge-fund, TauricResearch/TradingAgents,
AI4Finance-Foundation/FinRobot, tradermonty/claude-trading-skills (94 skills), himself65/finance-skills,
yennanliu/InvestSkill (34), xvary-research/claude-code-stock-analysis-skill, prof-little-bear/cc-equity-research,
quant-sentiment-ai/claude-equity-research, Jelly13124/stock-analyze-skills, gauss314/skills (emerging markets),
vishalmdi/india-equity-report-skill (India), spikeHongg/china-stock-research-skills, ZhuLinsen/daily_stock_analysis,
liuhao1024/open-skills.

## Where others were ahead, and what we did

| Capability seen elsewhere | Example (skill name) | Status here |
|---|---|---|
| Fundamental quality and forensic screens (Piotroski, Altman, Beneish) | InvestSkill `stock-eval`, gauss314 skills | **Added** `fundamentals.py`; feeds the screening gates (any size segment) through optional `piotroski_f` / `altman_z` universe columns |
| Valuation: DCF, sensitivity, reverse DCF | InvestSkill `dcf-valuation`, `stock-valuation`; finance-skills `company-valuation` | **Added** `valuation.py` (reverse DCF = what growth the price already assumes) |
| Thesis tracker with invalidation triggers, pre-mortem | InvestSkill `thesis-tracker`; cc-equity-research | **Added** `thesis.py` (intact / review / broken; bear case required). Not yet: decision log, KPI history |
| Pre-trade discipline gate (planless, oversized, revenge, regime-blocked) | claude-trading-skills `pre-trade-discipline-gate` | **Added** `discipline.py` with a journal |
| Loss circuit breaker (losing streaks, weekly/monthly limits) | `drawdown-circuit-breaker` | **Added** (we previously had only a peak-drawdown halt) |
| Post-trade review of signals | `signal-postmortem`, `trade-performance-coach` | **Added** round-trip post-mortem (`paper-review`). Not yet: per-signal attribution and feedback into weights |
| Market posture / exposure ceiling | `exposure-coach` | **Added** `posture.py` and a `--max-invested-pct` cap in `propose --universe`. You pass the ceiling yourself; nothing computes it automatically from live cues or breadth yet (heuristic, unvalidated) |
| Market breadth and sector strength | `market-breadth-analyzer`, `sector-analyst` | **Added** `breadth.py` from bhavcopy. Not yet: composite 0-100 score |
| Stress tests: named-crisis replay, correlation spike, risk budget | InvestSkill `risk-stress-test` | **Added** `replay_window`, `correlation_spike_vol`. Not yet: rate/USD/oil sensitivities, risk-budget score |
| Liquidity: price impact, Amihud | finance-skills `stock-liquidity` | **Added** `liquidity.py` (square-root impact, Amihud) |
| Staged entries (position ladder) | InvestSkill `position-ladder` | **Added** `ladder.py` (no lot accounting) |
| Risk-based sizing from a stop, Kelly | claude-trading-skills `position-sizer`, Jelly13124 | **Added** `risk_based_qty`, capped fractional `kelly_fraction` |
| Tax mechanics | InvestSkill `tax-lens` (US) | **Added** India estimator `tax.py`. Rates must be confirmed (news on 13 Oct 2026 mentions an FM statement on LTCG and STT; the Budget 2026 STT hike of 1 Apr 2026 is for F&O only, and the delivery STT of 0.1% used by `papertrade.CostModel` is reported unchanged, but the Finance Act text was not read). Not yet: lot selection, loss harvesting |
| Earnings and event calendars | `earnings-calendar`, `catalyst-calendar` | **Added** `events.py` caveat in screening (calendar data is supplied, not fetched) |
| Head-to-head comparison of 2-5 stocks on one table, then a reasoned pick | InvestSkill `compare` (MIT, added 2026-10-24) | **Revisit / adopt, small effort.** Fits `picks` output: line up consensus, quality, valuation and liquidity side by side. Not implemented |
| Basket report: 2-5 stocks as one linked deliverable from a single shared as-of snapshot (hub page plus one report per ticker) | InvestSkill `basket-report` (MIT, added 2026-11-16) | **Revisit with `compare`, small effort.** The useful idea is one shared dated snapshot so two pages never quote different prices; fits `picks` output. Not implemented |
| Trend-pullback technical rules (MA5>MA10>MA20 alignment, bias to MA5 under 5%, shrinking-volume pullbacks) | daily_stock_analysis `stock_analyzer` (MIT, added 2026-11-22; written for China A-shares) | **Skip for now.** A technical timing rule with no validation shown; it would need our point-in-time validation on Indian data before it earns a place. Effort small to code, large to validate |
| Relative valuation: multiples against peers (P/E, forward P/E, PEG, P/B, P/S) and value at the peer median | TradingAgents `relative-valuation` (Apache-2.0, added 2026-11-25) | **Revisit, small effort.** We have DCF and reverse DCF but no peer comparison; needs peer multiples we do not load (Indian data source required) |
| Bull/base/bear case per stock with drivers, implied value and what would show it unfolding | TradingAgents `scenario-analysis` | **Revisit, small effort.** Our `scenarios.py` is portfolio stress, `thesis.py` holds one bear case; a per-stock three-case template would fit `thesis.py` |
| Devil's-advocate and pre-mortem challenge of a view; difference from consensus | TradingAgents `thesis-review` | **Partly covered** by `thesis.py` (bear case and invalidation required); a pre-mortem prompt is a small add |
| Company snapshot, full analysis, earnings preview/review, filing review (10-K/10-Q), macro outlook (US), market brief, technical analysis, performance comparison, portfolio review, risk assessment, sector review, DCF | TradingAgents (other new skills) | **Skip or already covered.** US filings and US macro are out of scope; DCF, comparison (`picks`), portfolio and risk work, and sector breadth exist here in some form |
| Exit rules for open positions: stop loss, take profit, trailing stop, timeout, regime exit, drawdown exit, cooldown after a stop; sell/hold per position with rationale, no orders | claude-trading-skills `exit-manager` (MIT, added 2026-12-05) | **Adopt (re-implement), small effort.** We size from a stop and halt on drawdown, but nothing evaluates open paper positions against exit rules; fits `paper-review`/`PaperLedger` and `discipline.py`. Not implemented |
| Volatility-targeted holding weight and the trade quantity to reach it (realized volatility, cap, no-trade band, optional trend multiplier, multi-asset portfolio volatility) | claude-trading-skills `volatility-target-sizer` (MIT, added 2026-12-07) | **Adopt (re-implement), small effort.** We size from a stop (`risk_based_qty`) and a capped Kelly; sizing from realized volatility is a missing method and reuses `scenarios.py` volatility. Pure arithmetic; not a signal. Not implemented |
| Intraday entry check of a daily VCP plan against 5-minute bars | claude-trading-skills `vcp-intraday-entry` | **Skip.** Needs US regular-session intraday data and a short-term breakout style we do not use |
| Dividend-growth screen and ranking (years of regular dividends, 3-year DPS growth, no cuts, minimum yield) with a transparent rejection audit | claude-trading-skills `dividend-growth-ranker` (MIT, added 2026-12-08; written for US stocks) | **Skip for now.** A dividend-growth style we do not use; the transparent rejection audit is a good pattern and our `picks` already explains exclusions. Revisit only if we add a dividend/income segment with Indian dividend data |
| Cross-sectional relative-strength ranking of a declared universe (multi-period returns, true percentiles, common dated adjusted prices, versus an index) | claude-trading-skills `relative-strength-ranker` (MIT, added 2026-12-13; written for US stocks) | **Adopt (re-implement), small-to-medium effort.** Fits well: our bhavcopy loaders give adjusted daily returns (`scenarios.daily_returns`) and `breadth.py` already ranks sectors; a stock-level RS ranking would feed `picks`/segment screens. Must be validated point-in-time before any weight |
| Guidance on choosing statistical tests, ML and validation methods for edge discovery and judging whether a backtest improvement is credible | claude-trading-skills `quant-method-selector` | **Skip as code; borrow the idea in docs.** Our `validation.py` already uses permutation p-values, rank IC and point-in-time entry; a short 'which test, and when ML is not warranted' section in `docs/TESTING.md` would capture the value |
| Breakout follow-through breadth: how many recent 63-session-high breakouts still showed a gain five sessions later, pooled over 20 sessions and compared with the prior 20 | claude-trading-skills `breakout-breadth-analyzer` (MIT, added 2026-12-14; US stocks) | **Revisit, small effort.** A concrete, testable market-regime reading from price data we can load (bhavcopy); it could feed `posture.py` instead of a hand-set ceiling, but only after point-in-time validation on Indian data |
| Cross-sectional edge mining: does a ranking predict later stock returns (Rank IC, quintile returns, residual momentum) on identical month-end universes, research only | claude-trading-skills `cross-sectional-edge-miner` (MIT, added 2026-12-15; needs a US research-panel snapshot) | **Partly covered.** `validation.py` already computes rank IC with a permutation p-value and point-in-time entry; quintile spreads and residual momentum would be a small extension once real Indian history is loaded. Revisit then |
| Post-earnings drift versus same-industry peers from historical release timestamps and consensus vintages | claude-trading-skills `event-edge-miner` | **Skip.** Needs earnings timestamps and consensus vintages we do not have for India |
| Failed-rally screen: major run-up, correction, then a failed rebound, on completed daily and weekly bars; watch candidates kept separate from observed breakdowns | claude-trading-skills `failed-rally-screener` (MIT, added 2026-12-16; US stocks and ETFs) | **Skip.** A short-side technical pattern; our cash-delivery retail scope has no shorting, though the 'run-up then break' pattern could be a risk flag on picks (for example Sterlite after an 8x run). Revisit as a flag only |
| Independent audit of a finished backtest before forward testing: record the claim, bind evidence files by SHA-256, recompute metrics from dated NAV or return series, end with one disposition (invalid, insufficient evidence, archive, hold, shadow-review candidate) | claude-trading-skills `trading-strategy-auditor` (MIT, added 2026-12-17) | **Revisit, small-to-medium effort.** Matches our honesty-first approach: `validation` and `paper-report` could recompute headline numbers from the dated series and refuse a verdict when evidence is missing. Not implemented |
| Append-only research journal for a strategy family: hypotheses and revisions, every trial and run, rejections with reasons, validation periods already seen (guards against data snooping and counts attempted trials) | claude-trading-skills `strategy-research-journal` (MIT, added 2026-12-19) | **Revisit, small effort.** We have an audit log for proposals but nothing that counts how many variants were tried before a `validate` result, so p-values can flatter; a JSONL trial counter next to `validation.py` would address that. Not implemented |
| Compare fully funded long-only allocations across several strategies: base vs candidate, cash and passive controls, leave-one-out, redundancy from returns and from holdings, risk contributions | claude-trading-skills `strategy-portfolio-analyzer` (MIT, added 2026-12-20) | **Skip for now.** We run one screen, not a book of strategies; revisit only if several validated strategies exist. The 'keep every result including the losers' habit pairs with the research-journal idea |
| Lookahead-bias test: do earlier decisions (selections, orders, weights, NAV) change when future observations are removed or modified, compared at several cutoffs | claude-trading-skills `lookahead-bias-tester` (MIT, added 2026-12-28) | **Adopt (re-implement), small-to-medium effort.** Directly relevant to `validation.py` and `backtest.py`: rerun a decision on data truncated at each cutoff and flag any change. Our point-in-time rule enters the day after publication, but nothing yet proves the code never peeks. Not implemented |
| Ablation: what each strategy rule contributes (paired runs, leave-one-out, selected interactions), including a filter that only helps by holding more cash | claude-trading-skills `strategy-ablation-analyzer` | **Revisit, small effort.** Fits our segment gates and `picks` flags (does each gate earn its keep?), and pairs with the research-journal idea. Needs real history first |
| Replay frozen long-only order intents against timestamped quotes, shared cash and settlement calendars; explain rejected and partial fills | claude-trading-skills `execution-feasibility-analyzer` | **Skip for now.** We model costs and slippage (`CostModel`) and liquidity (`liquidity.py`) but have no quote data; revisit if intraday data is ever loaded |
| Blind replication of a backtest by an independent author; rebound-episode grouping of repeated signals | claude-trading-skills `blind-backtest-replication`, `rebound-episode-analyzer` | **Skip.** Process-heavy or short-term technical; the auditor and journal ideas above cover the useful part |
| Forward-test design: how many independent trades and how much calendar time are needed to detect a worthwhile effect, power and false-alarm checks by seeded simulation, fixed stop rules, a hashed plan, and review of recorded signals against the plan | claude-trading-skills `forward-test-designer` (MIT, added 2026-12-29) | **Adopt (re-implement), small effort.** Directly answers a question our paper-trading report only hedges on (the 'too early to judge' thresholds of 60 days and 20 trades are fixed constants in `papertrade.py`): derive the minimum from effect size and variance, and commit the plan before trading. Not implemented |
| Earnings-quality forensics beyond Beneish and Altman (Sloan accruals, cash-vs-earnings divergence, SBC-adjusted FCF) | InvestSkill `forensic-accounting` | **Partly covered** by `fundamentals.py`. Adding the Sloan accruals ratio and a cash-conversion check is small effort. Not implemented |
| Debt maturity wall, interest coverage trend, refinancing cost | InvestSkill `credit-check` | **Revisit, medium effort.** Needs debt schedules from filings we do not load; banks and NBFCs need different measures |
| Process-vs-outcome review and bias tags on closed trades | InvestSkill `trade-postmortem` | **Partly covered** by `paper-review`. Process/outcome matrix is a small add once real trades exist; low value on synthetic data |

## Where we are ahead (keep)

Executable data-quality gates (two-source price check, source-tag audit), broker-call ingestion with explicit
rejection reasons, **point-in-time validation of whether broker targets predicted returns**, a deny-by-default
approval gate, NSE/BSE official-feed support with ISIN cross-check, segment-aware screening for small and micro caps,
paper trading judged against a benchmark after costs, and a layered automated test suite (see the README's quality gates).

## Not adopted, on purpose

Social-media and chat readers (Twitter, Telegram, Discord), crypto and options-income strategies, US-only filings
(SEC EDGAR), and persona "debate" agents. They need data or licenses we do not have, or add opinion without
evidence. Revisit if a data source and a validation plan exist.

## Open gaps (next candidates)

1. Multi-market adapters. **Started 2026-10-16:** HKEX and KRX file loaders (`markets.py`, `corporate.py`), spec-driven with a
   verifier because the real schemas are unconfirmed. Still open: SGX, B3 and JSE; live API clients; tick sizes, board lots,
   calendars; local-currency liquidity floors; validation on real files.
2. Promoter and institutional activity for India: bulk/block deals, promoter holding changes, FII/DII flows.
3. Signal attribution so post-mortems can say which source (broker, segment, rule) was wrong.
4. Rate, USD and oil sensitivity in stress tests; a composite risk-budget score.
5. India-specific sector playbooks (banks and NBFCs need different quality measures than Altman or Beneish).
6. Validation of the posture and tone heuristics on real history (needs data the sandbox cannot download).

## How this stays current

`quant-agents skillwatch` compares each watched repo's HEAD and skill manifest with the last saved state
(`watch/state.json`) and writes `watch/digest-YYYY-MM-DD.md`: skills added, removed and edited, with names that match none of
our capability keywords flagged as possible gaps. A daily routine runs it. Adoption stays a human decision: check the
license, re-implement rather than copy, add tests, and update this table.
