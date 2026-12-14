# Pairs Trading — Research Notes

Compiled 2026-12-14 from web search results (abstracts and summaries; full texts not
reviewed).

## Evidence for
- **Gatev, Goetzmann & Rouwenhorst (2006, Review of Financial Studies)** — US daily data
  1962–2002, pairs matched on minimum distance between normalized prices. Up to ~11%
  annualized excess return for self-financing portfolios; profits exceeded conservative
  cost estimates and differed from ordinary reversal profits.
  [NBER w7032](https://nber.org/papers/w7032)
- **Chen, Chen, Chen & Li (2019, Management Science 65(1))** — pairs chosen by return
  correlation across CRSP stocks; large abnormal returns, but largely explained by
  short-term reversal and a one-month industry momentum factor.
  [Abstract](https://ideas.repec.org/a/inm/ormnsc/v65y2019i1p370-389.html)
- **Zhu (2024, Yale essay)** — distance strategy still earned ~6.2% average annual excess
  return over the last twenty years. Student work, not peer reviewed.
  [PDF](https://economics.yale.edu/sites/default/files/2024-05/Zhu_Pairs_Trading.pdf)

## Evidence against / caveats
- **Do & Faff (2010, FAJ), "Does Simple Pairs Trading Still Work?"** — profitability fell
  steadily: top-20 pairs mean monthly excess return 0.86% (1962–88) to 0.37% (1989–2002),
  lower after. They attribute up to ~70% of the drop to worsening arbitrage risk.
  [RePEc](https://econpapers.repec.org/RePEc:taf:ufajxx:v:66:y:2010:i:4:p:83-95)
- **Do & Faff (2012)** — after commissions, market impact, and short-selling fees, the
  original results lose their profitability.
- Strategy has done relatively well in turbulent periods (incl. the financial crisis).

## The viral claim
The pasted video claims buying Pepsi when it lags Coke and shorting when it leads
returned +46,000% since 1972, and the reverse lost 99%. I could not find a source for
that figure. It looks like a frictionless single-pair backtest. Treat as unverified.
The "thousands of pairs worldwide" paper was not identified by search either; the
closest matches are the studies above (US, UK, China/HK samples).

## Takeaways for this repo
- Real but modest, decaying edge; costs and short borrow decide profitability.
- Much of the signal overlaps with short-term reversal and industry momentum.
- The same logic (two linked prices, bet on convergence) maps to related prediction
  markets, but that needs its own validation before use here.

## Sources
- [NBER w7032](https://nber.org/papers/w7032)
- [Do & Faff 2010](https://econpapers.repec.org/RePEc:taf:ufajxx:v:66:y:2010:i:4:p:83-95)
- [Chen et al. 2019](https://ideas.repec.org/a/inm/ormnsc/v65y2019i1p370-389.html)
- [Zhu 2024](https://economics.yale.edu/sites/default/files/2024-05/Zhu_Pairs_Trading.pdf)
