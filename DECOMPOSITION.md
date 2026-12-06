# DECOMPOSITION — the task in named parts, before any code

Task: given the shop, obtain an ordering policy by each of three routes
(order-up-to sweep, value iteration, Q-learning), score all three by one
rule, see what changes when one condition of the shop changes (a delivery
fee), and recommend one route in writing.

## 1. The subproblems

- **A. Shop and scoring (supplied).** The shop (ShopParams) simulates a day:
  stock and an order go in, demand is drawn, next stock and profit come out.
  `score_policy` gives a policy's exact expected discounted return
  (gamma = 0.95, endless shop, starting stock 5). The score has no
  simulation noise. Regret = optimum minus score.
- **B. Order-up-to sweep.** Tries each target level S in "top the shelf up to S"
  in the simulator and keeps the best S. Uses only simulation.
- **C. Value iteration.** Uses the transition table P and rewards R (the
  model) to repeat the Bellman backup until V stops changing, then reads
  the greedy policy. This is the part I write (the backup).
- **D. Q-learning.** Learns Q(s, a) from days of experience without the
  model: choose an order (explore or exploit), observe reward and next
  stock, update Q. This is the part I write (choice and update).
- **E. Comparison.** Scores the three policies with the same shop, gamma,
  scoring rule and the same ten seeds, and reports regret.
- **F. Changed condition.** Sets a delivery fee (order_fixed_cost) and
  repeats E. Also repeats E with every route given the same number of days.
- **G. Justification.** Uses the tables from E and F plus the principles of
  each route to recommend one route for one kind of shop manager.

Overlap and completeness: B, C and D each produce a policy and nothing
else; scoring happens only in A/E, and fee and equal-days experiments only
in F, so no part appears twice. A reader can check completeness by
following the task sentence: obtain (B, C, D), score (A, E), change
a condition (F), recommend (G). A smaller set (merging E and F) would
still cover everything, but I kept them apart because F reuses E with
changed inputs, and a bug in one should not hide in the other.

## 2. Inputs, outputs and data flow

| Part | Input | Output |
|---|---|---|
| A | policy (array: stock -> order quantity) | score (float), regret (float) |
| B | simulator, candidate S values, seeds | best S, policy array |
| C | P (states x actions x states), R (states x actions), gamma | V (array), policy array |
| D | simulator as a source of days (s, a, r, s'), gamma, learning rate, exploration, number of days | Q (states x actions), policy array |
| E | the three policy arrays, seeds | table of score and regret per route |
| F | fee value, equal number of days | the same table under the new condition |
| G | tables from E and F | recommendation and conditions |

Data flow: simulator -> B; simulator -> P, R -> C; simulator -> days -> D;
policies from B, C, D -> A -> E -> F -> G -> results.json and
JUSTIFICATION.md.

Each part can be implemented from this description alone. If an input is
unusable: C must stop at a tolerance or an iteration cap and say it did not
converge; D must give a policy for every stock level, including states it
never visited (the policy must be allowed, i.e. order between 0 and what
fits on the shelf); B must return a valid S inside capacity.

## 3. Constraints, assumptions and the reason for the split

Constraints: C needs the model (P, R), D must not use it, B only needs
simulation. All three must use the same gamma = 0.95, scoring rule and
ten seeds, and orders must stay inside what the shelf allows. Everything
runs with numpy only and no API key.

Assumptions: demand has the same distribution every day; the model P, R
describes the shop exactly; prices and costs are invented; the starting
stock of 5 is representative; ten seeds are enough to see differences
between routes that use randomness.

Why this split: one part per route, plus one common scoring part, so each
route can be written and checked alone and the comparison is fair because
only A scores. Alternative I considered and rejected: one block per route
that tunes and scores itself. It is shorter, but each route would be scored
by its own measure and the numbers could not be compared, and the changed
fee would have to be added in three places.

The assumption that would hurt most: that the model P, R is exact. If it
were wrong, value iteration would be exactly optimal for the wrong shop,
while Q-learning, learning from real days, would not suffer from it.
