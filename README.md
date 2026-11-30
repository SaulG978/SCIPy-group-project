# SCIPy-group-project

Here are four new ideas. Each borrows a theme from the paper (good starting guesses, comparing Newton-type methods, when to stop, solving the same equation many times) but applies it to a different problem. None reuses its equations or results.

1. Solving Kepler's equation: how good does your first guess need to be? (my pick)

To find where a planet or satellite is in its orbit, you solve Kepler's equation, M = E − e·sin(E), for E. It can't be solved by hand, and orbit software solves it millions of times.

Compare a few simple starting guesses (E₀ = M, E₀ = M + e·sin M, E₀ = π) and SciPy's newton, Halley's method (newton with fprime2) and brentq.
Show that as the orbit gets more stretched (e → 1), the bad guesses make Newton slow down or fail. Make a colorful map of iterations needed vs (M, e).
Related to the paper: the same lesson that the starting guess and the method choice matter when you solve an equation over and over.
New: different field (astronomy), different equation, and an all-SciPy notebook.
Course topics: Rootfinding, Newton methods, Conditioning
2. When should Newton stop?

Every root finder needs a rule for when it's done: is f(x) small enough, or has x stopped changing? Test SciPy's xtol and rtol settings on easy roots and on tricky ones like a double root (x−1)², and show when each rule lies to you.

Related to the paper: stopping rules and conditioning.
New: a simple, general guide to SciPy's tolerance settings, which confuse a lot of users.
Course topics: Conditioning and errors, Stability, Newton methods
3. Solving 100,000 equations at once

The paper's setting involves solving huge numbers of similar equations. Compare three ways to do that in SciPy:

a plain Python loop calling brentq
newton with an array of starting points (it's vectorized)
the newer scipy.optimize.elementwise.find_root

Measure speed and reliability.

Related to the paper: speed matters when the solve happens millions of times.
New: a practical speed guide focused on Python and SciPy. Most users don't know the vectorized options exist.
Course topics: Rootfinding, Newton methods
4. Pipe flow: using a cheap approximation as a starting guess

Engineers find the friction in a pipe with the Colebrook equation, which needs a root finder. There's also a quick explicit formula (Swamee–Jain) that gives an approximate answer. Show that starting Newton from that approximation gets the exact answer in 1–2 steps instead of many.

Related to the paper: the idea of using an approximate answer as a starting point.
New: a different field (civil and mechanical engineering) and a different equation.
Course topics: Rootfinding, Newton methods, Conditioning

My recommendation is #1 (Kepler's equation). It's one equation, easy to code, produces a striking picture for the slides, and has a clear "here's which method and guess to use" takeaway for the community. You can cite the paper as inspiration ("Muñoz Moncayo et al. studied how starting guesses and Newton variants affect a fluids root-finding problem; we ask the same question for orbital mechanics") without copying anything.

Want me to build the notebook and README for one of these?

