# Do betting systems work? 8 systems × 10,000 simulated sessions

Open data on eight betting systems (Martingale, Labouchère, D'Alembert, Fibonacci, Paroli, Oscar's Grind, 1-3-2-6 and flat
betting) on European roulette and a crash game, plus an exact path count that checks the Martingale rows without random
numbers.

Interactive version with charts and calculators: **[probaframe.com/research/betting-systems](https://probaframe.com/research/betting-systems)**

The same files on Kaggle: [Do Betting Systems Work? 8 Systems × 10K Sessions](https://www.kaggle.com/datasets/vfdvdfdfvdfvdf/do-betting-systems-work-8-systems-10k-sessions)

## The question

Every session starts with $100 and a $1 base bet and stops at $150 (the goal), when the balance cannot cover the next bet,
or after 200 rounds. Which system reaches $150 most often, and what does it cost on average?

- **Roulette:** European wheel, a bet on red pays ×2 and wins 18 of 37 spins (RTP 97.3%), table limit $500.
- **Crash:** cash out at ×2 at RTP 99% (a round reaches ×2 with probability 0.99 / 2).
- 10,000 sessions per system and game, one seed (20261211) for every system, run on 11 December 2026.

## Results

Roulette, red:

| System | Reached $150 (95% CI) | Lost the $100 | Mean result | Loss per $100 wagered | Largest bet |
|---|---:|---:|---:|---:|---:|
| Labouchère | 60.7% (59.8–61.7%) | 39.3% | −$8.81 | $2.50 | $66 |
| Martingale | 59.6% (58.7–60.6%) | 37.8% | −$8.54 | $2.65 | $64 |
| D'Alembert | 54.6% (53.7–55.6%) | 44.3% | −$16.41 | $2.61 | $19 |
| 1-3-2-6 | 9.0% (8.4–9.5%) | 0.3% | −$10.17 | $2.68 | $6 |
| Fibonacci | 6.0% (5.5–6.4%) | 32.0% | −$11.67 | $2.69 | $55 |
| Paroli | 4.4% (4.0–4.8%) | 0.0% | −$8.70 | $2.61 | $4 |
| Oscar's Grind | 3.6% (3.2–3.9%) | 31.0% | −$14.64 | $2.80 | $30 |
| Flat betting | 0.0% (0.0–0.1%) | 0.0% | −$5.33 | $2.67 | $1 |

Crash game, cash-out at ×2:

| System | Reached $150 (95% CI) | Lost the $100 | Mean result | Loss per $100 wagered | Largest bet |
|---|---:|---:|---:|---:|---:|
| Labouchère | 64.7% (63.7–65.6%) | 35.3% | −$2.90 | $0.85 | $63 |
| Martingale | 63.3% (62.4–64.2%) | 34.1% | −$2.99 | $0.95 | $64 |
| D'Alembert | 61.6% (60.6–62.5%) | 37.5% | −$6.08 | $1.00 | $19 |
| 1-3-2-6 | 12.4% (11.8–13.1%) | 0.2% | −$3.65 | $0.97 | $6 |
| Fibonacci | 9.3% (8.8–9.9%) | 27.6% | −$4.20 | $1.00 | $55 |
| Paroli | 6.5% (6.1–7.0%) | 0.0% | −$3.09 | $0.93 | $4 |
| Oscar's Grind | 5.9% (5.5–6.4%) | 25.1% | −$5.15 | $1.01 | $33 |
| Flat betting | 0.0% (0.0–0.1%) | 0.0% | −$1.92 | $0.96 | $1 |

The intervals are 95% Wilson intervals. The loss per $100 wagered stays near the house edge for every system (2.7% on the
wheel, 1% in the crash game): a system changes how often a session reaches the goal and how big the losing sessions are,
not the cost per dollar staked. Martingale reaches $150 in about 60% of roulette sessions and loses the whole $100 in most
of the others.

## Exact check without random numbers

[`exact/roulette-check.py`](exact/roulette-check.py) counts every path of the roulette model with integers (Python 3.9+,
standard library only) for flat betting and Martingale at every round limit from 1 to 200, and writes
[`exact/roulette-check.csv`](exact/roulette-check.csv):

```
python3 exact/roulette-check.py > roulette-check.csv
```

At 200 rounds Martingale reaches $150 with probability 59.51% (the simulation above: 59.63%), and the mean result is
−$8.71: the average turnover of $322.14 divided by 37. The notebook
[`notebooks/stopping-times.ipynb`](notebooks/stopping-times.ipynb) walks through the same count and finds the round limit
where reaching $150 becomes more likely than going broke (spin 102), with exercises.

## Files

| File | What it holds |
|---|---|
| [`data/betting-systems.csv`](data/betting-systems.csv) | One row per game and system: shares that reached the goal (with the 95% interval), lost the bankroll or stopped at the round limit; mean and expected result, median final balance, mean wagered, loss per $100 wagered, largest bet, mean rounds |
| [`data/betting-systems.json`](data/betting-systems.json) | The same rows with the run settings |
| [`exact/roulette-check.csv`](exact/roulette-check.csv) | Exact probabilities for flat betting and Martingale at each round limit 1–200 |
| [`data/plinko-slot-odds.csv`](data/plinko-slot-odds.csv) | Exact slot probabilities of a Plinko board with 8, 12 and 16 rows, C(n, k) ÷ 2ⁿ ([calculator](https://probaframe.com/plinko)) |
| [`charts/`](charts) | The two result charts and the exact-check chart as SVG |

More calculators built on the same models: [roulette odds](https://probaframe.com/roulette),
[Martingale simulator](https://probaframe.com/strategies/martingale), [crash game odds](https://probaframe.com/crash).
How the models, RTP values and seeds are chosen: [methodology](https://probaframe.com/methodology).

## License and citation

Data, charts and text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code (`exact/`, `notebooks/`): MIT.
Please credit *ProbaFrame, "8 betting systems × 10,000 sessions", 2026, https://probaframe.com/research/betting-systems*
and note any changes. [`CITATION.cff`](CITATION.cff) has the same reference for GitHub's "Cite this repository".

These are mathematical models with no real player data. They do not predict real rounds and are not betting advice.
