# SCIPy-group-project

# Starting Points in SciPy

**How much does the first guess matter for Newton's method and curve fitting?**

Many SciPy tools need a starting guess before they can solve a problem. A good guess finishes in a few
steps; a bad one can be slow, fail completely, or, worse, return a wrong answer without any warning.
This project tests how much the starting point matters for two widely used SciPy functions and gives
simple, practical ways to choose a good one.

## What's inside

**Part 1: Root finding with `scipy.optimize.newton`**
- Sweep of 2,000 starting points per equation, measuring iterations and failures
- Three ways Newton fails: flat spots (f′ ≈ 0), overshooting, and cycling
- A Newton fractal (z³ = 1) showing how tiny changes in the start lead to different roots
- Convergence: why Newton is fast only once it's close
- Strategies for picking x0, compared with `brentq`

**Part 2: Fitting data with `scipy.optimize.curve_fit`**
- Fitting a peak with different starting guesses (`p0`): SciPy's default fails, a guess from the data works
- Sweep of starting guesses: only about 20% of the guesses we tried succeed
- Strategies for picking `p0`

**Conclusion:** both tools are fast and accurate only from a good start. Flat regions cause failures,
failures can be silent, and the best starting points come from the problem itself: a plot, a quick
estimate, or the data.

## How to run
```bash
pip install numpy scipy matplotlib
jupyter notebook
```
Or open the notebook on GitHub to see all results and plots without running anything.

## Project details

**Packages:** SciPy (`scipy.optimize`), NumPy, Matplotlib

**Audience:** students learning numerical methods, and anyone who solves equations or fits data with SciPy

**Contribution:** a tutorial notebook and guide to choosing starting points in SciPy. SciPy's documentation
explains each function, but not how to choose a starting point or how to recognize a silent failure.

**Sharing:** this repository, posted on the Scientific Python Discourse forum (SciPy category) by Dec 4

**Class connections:** Rootfinding and Newton's method (Sep 2–9), Conditioning and Stability (Aug 26–28),
Noisy data and Nonlinear regression (Oct 16–26), Optimization (Oct 30)

**Inspiration:** C. Muñoz Moncayo, M. Quezada de Luna, D. I. Ketcheson, *A Comparative Study of Iterative
Riemann Solvers for the Shallow Water and Euler Equations* (2022), [arXiv:2209.12235](https://arxiv.org/abs/2209.12235).
They studied starting guesses for Newton-type solvers in fluid simulations; we ask the same question for everyday problems.

**Presentation:** Dec 04

## Team
| Task | Owner | Role (Credit) |
|---|---|---|
| Part 1: Newton tests + fractal | [Name] | Software |
| Part 1: strategies + convergence | [Name] | Methodology |
| Part 2: curve_fit tests + strategies | [Name] | Investigation |
| Part 3: Multi-start helpers, experiments, plots, and explanations | Aditya Gupta | Software, Investigation |
| README + Discourse post | [Name] | Writing |
| Slides | Everyone | |