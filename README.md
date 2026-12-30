<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px), (prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-dark.svg"><source media="(max-width: 640px), (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg"><img src="docs/banner-light.svg" alt="Quantum-inspired portfolio optimization. A two-person project at RPI, fall 2025." width="100%"></picture>

**With $1,000 and 25 real ETFs to choose from, which ones should you buy, and how many shares of each?**
Two of us at RPI collaborated on this in fall 2025. We used BQPhy, a vendor's quantum-inspired optimizer, to pick portfolios that trade expected return against risk. It runs on an ordinary computer, not a quantum computer.

**[Open the notebook](notebook.ipynb)** · [Back to my profile](https://github.com/hargrh)

## What we found

| Run | Result |
|---|---|
| Best trial of 20, as the notebook ranks them | 8.89% expected return at 9.32% volatility. It held 6 of the 25 ETFs and spent $970 |
| Average of the 20 trials | 8.01% expected return at 9.48% volatility, 5.55 ETFs held |
| Trials that stayed within the $1,000 budget | 20 of 20 |
| Settings sweep | 180 runs across 36 settings, all within budget |

<img src="docs/sweep-return-volatility.png" alt="Scatter plot of the sweep runs: expected return from about 6% to 10% against volatility from about 4% to 17%, with higher return tending to come with higher volatility." width="520">

*Each dot is one portfolio from the settings sweep. Portfolios with a higher expected return tend to carry more risk. Colour is the notebook's score with the sign flipped, because the optimizer minimizes, so lower is better there.*

## How it works

1. **Enter the data.** Each of the 25 ETFs gets a price, an expected return and a volatility, taken from etfdb.com.
2. **Score a portfolio.** The score is expected return minus a risk penalty. Going over budget adds a very large penalty. Holding fewer than 5 or more than 15 ETFs adds a small one.
3. **Search.** BQPhy tries 500 candidate portfolios per round for 200 rounds and returns the best one it finds. The share counts are rounded down to whole shares.
4. **Repeat.** The search runs 20 times. Then it runs again across 36 combinations of the risk and diversification settings, 5 times each.

## Limits

- **No quantum computer.** BQPhy is quantum-inspired software. The notebook runs it on the CPU.
- **Nothing to compare against.** No ordinary optimizer was run on the same problem, so this does not show that BQPhy is better or worse than one.
- **"Best" is the notebook's own pick.** Other trials had a higher return (9.62%) or lower volatility (6.16%). Each trial also prints two scores, BQPhy's and the notebook's own, and they do not match.
- **Results change from run to run.** Across the 20 trials the expected return ranged from 6.32% to 9.62%.
- **Simple inputs.** One rounded return, volatility and price per ETF, typed in by hand. There is no price history, and the risk figure ignores how the ETFs move together.
- **"Within budget" is the only pass test.** Four of the 20 trials held fewer than the 5 ETFs we preferred.

## What is in this repo

| File | What it is |
|---|---|
| `notebook.ipynb` | The final work: ETF data, the scoring function, the 20 trials, the settings sweep and the plots |
| `script.py` | An earlier version with made-up data and a yes-or-no choice for each of 25 stocks |
| `CVaROptimization.py` | The first draft: 20 made-up stocks scored with a CVaR risk estimate |
| `.gitignore` | Keeps the BQPhy package folder out of the repo |

## Run it

The notebook needs the BQPhy Python package (`BQPhy_PythonPackage_v0.0.1`), which comes from the vendor and is not in this repo. It also needs numpy and matplotlib. The saved outputs can be read in the notebook without running anything.

`script.py` needs BQPhy's `userLibrary_helper` module. The first draft falls back to a stand-in when that module is missing, so it runs with numpy alone:

```
python CVaROptimization.py
```

## Team

Heman Kolla and Harry Hargreaves. Rensselaer Polytechnic Institute, October to December 2025.

Of the 35 commits on the main branch, Heman made 26 and Harry made 9.

---

## Original team README

# IS-BQPhy-Optimization-Proj-F25