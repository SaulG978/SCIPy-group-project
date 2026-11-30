# SCIPy-group-project

# SciPy Group Project

A short, hands-on Jupyter notebook that teaches one useful part of **SciPy**, shared with the community and presented in class.

> **Pick one by Dec 1.** We have a starter notebook for each option. Delete the one we don't use.

| Notebook | Question it answers |
|---|---|
| `distribution_fitting.ipynb` | "I have data. Which probability distribution fits it?" (`scipy.stats`) |
| `optimizer_comparison.ipynb` | "Which `scipy.optimize` method should I use?" (`scipy.optimize`) |

## How to run
```bash
pip install numpy scipy matplotlib pandas jupyter
jupyter notebook
```
Or open the `.ipynb` file directly on GitHub to read it with all outputs already shown.

## Project statement

**Packages:** SciPy, NumPy, Matplotlib (plus pandas for the optimizer option)

**Target audience:**
- *Distributions:* students and scientists who have data and don't know which distribution describes it.
- *Optimizers:* students and researchers who use `scipy.optimize.minimize` but don't know which `method=` to pick.

**How we share it:** a Jupyter notebook in this GitHub repo (GitHub shows it with all plots), posted on the Scientific Python Discourse forum (SciPy category) by **Dec 4**.

**Contribution and why it's useful:**
- *Distributions:* a step-by-step guide showing what common distributions look like, how their parameters change them, and how to fit real data and pick the best fit (AIC and Q–Q plots). The SciPy docs list the distributions but don't walk you through choosing one.
- *Optimizers:* a head-to-head race of SciPy's optimizers on classic test problems, with clear advice on which method to use when. Choosing a method is a common question, and this gives an answer backed by evidence.

**Presentation day:** Dec 11

**Repository:** [paste repo link]

## Team & responsibilities
| Person | Role | Due |
|---|---|---|
| [Name] | Notebook sections 1–2 (background, examples) | Dec 2 |
| [Name] | Notebook sections 3–4 (main analysis) | Dec 2 |
| [Name] | Takeaways, clean-up, Discourse post | Dec 4 |
| [Name] | Slides, including a project-planning slide (timeline + roles) | Dec 9 |

**Timeline:** statement Dec 1 → notebook done Dec 3 → shared with community Dec 4 → slides done Dec 9 → present Dec 11
