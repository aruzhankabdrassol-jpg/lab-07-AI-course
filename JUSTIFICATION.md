# JUSTIFICATION — which route, and why

## 1. What was held identical

I wrote three functions: `bellman_backup` (value iteration), `epsilon_greedy` and
`q_update` (Q-learning). Supplied: the shop (`ShopParams`), the drivers
(`run_value_iteration`, `run_q_learning`, `run_order_up_to_sweep`), the scoring
(`score_policy`) and `compare_strategies`.
Both checks passed in my notebook: `check_bellman_backup: all three tests passed`
and `check_q_learning: all tests passed`. The first tests that v = 0 gives the expected
reward, that a constant v gives R + gamma*c, and that a lumpy v matches the demand
average computed from `day_outcome`. The second tests epsilon = 0 (greedy), epsilon = 1
(legal and spread), epsilon = 0.2 (about 80-90 % greedy) and one update (18.7, and
only that entry changes). They do not test whether Q-learning converges, how the
episode cut-off is handled, or how the routes behave in a long run.
Identical for all routes: the shop, GAMMA = 0.95, the scoring rule (exact expected
discounted return from start stock 5 in an endless shop) and SEEDS = range(10);
all are set in Part 1 and used by `compare_strategies`.
Not identical: the days. In Parts 3 and 4b the sweep used 33,000 simulated days,
value iteration 0, Q-learning 100,000. Part 4c gives both learners the same budget.

## 2. Why each route behaves as it does

**Order-up-to sweep.** Principle: Monte Carlo estimation inside one family of rules
("top up to S"). I expected it to be optimal only if the best policy is in that family.
At fee 0 the optimum is "order up to 4 when stock <= 3", which is in the family: the sweep
picked level 4 on all ten seeds, regret 0.0. At fee 200 the optimum is
"order up to 6 when stock <= 2", which is not in the family: it still picked 4, regret 983.3,
and more days did not help (983.3 at 30,000 and at 100,000 days). It stops applying when
the best rule is not of the "top up" form or when no simulator exists.
**Value iteration.** Principle: the Bellman optimality backup is a contraction for
gamma < 1, so repeating it converges to the optimal values. Confirmed: 386 sweeps at
fee 0 and score 8,460.2, which is the optimum by construction. It stops applying when
the model P, R is unknown or wrong, or the state table is too large to sweep.
**Q-learning.** Principle: the same backup, but as one sampled update per day, with
no model; it needs every (state, action) to be visited and a decaying step size.
Confirmed in part: at fee 200 the mean regret fell from 641.8 (1,000 days) to 46.2
(30,000 days). Not confirmed: at 100,000 days it was 86.2, higher than at 30,000.
I did not investigate why. It stops applying when days are too few or demand changes.

## 3. What was measured

Conditions: lecture shop (fee 0) and the same shop with fee K = 200 tenge per
delivery; gamma 0.95; ten seeds (0-9); Q-learning alpha 0.5, half-life 50, epsilon 0.2;
sweep with 30 episodes per level (Parts 3 and 4b). All numbers are printed in the
notebook and stored in `results.json`.
Fee 0: optimum 8,460.2 tenge. Sweep 8,460.2 (sd 0.0, regret 0.0). Value iteration
8,460.2 (25,476 backups, 0 days, 0.03 s). Q-learning at 100,000 days: mean 8,421.0,
sd 41.5, min 8,341.5, max 8,460.2, regret 39.2.
Fee 200: optimum 6,065.5. Sweep 5,082.2 (sd 0.0, regret 983.3). Value iteration
6,065.5 (24,882 backups). Q-learning at 100,000 days: mean 5,979.3, sd 108.2,
min 5,691.6, max 6,044.3, regret 86.2.
Equal days at fee 200 (Q-learning mean regret, sd, max | sweep mean regret, max):
1,000 days: 641.8, 355.3, 1,424.8 | 1,004.2, 1,192.5;
3,000: 351.4, 221.3, 747.6 | 1,004.2, 1,192.5;
10,000: 204.6, 203.2, 687.3 | 1,004.2, 1,192.5;
30,000: 46.2, 40.5, 135.5 | 983.3, 983.3;
100,000: 86.2, 108.2, 373.9 | 983.3, 983.3.
Why K = 200: in the table of Part 4a the best order-up-to rule had regret 54.3 at
K = 50, 352.1 at 100, 983.3 at 200, so at 200 it already loses clearly and 200 is also
one unit's margin.
Why regret: with a fixed fee scores can be low or negative, so a percentage means
nothing; regret measures the loss against the same optimum. The same seeds for every
route make the stochastic routes comparable run for run.

## 4. The choice, and what would reverse it

I recommend **value iteration** for a manager who has sales records and can estimate
the demand distribution, so a model P, R can be built: it needs no days from the real
shop, took 24,882 backups (0.03 s) and gave regret 0.0 at fee 200, against 983.3
for the sweep and a mean 86.2 (sd 108.2) for Q-learning at 100,000 days.
For a manager who has no trustworthy model but has thousands of days, I recommend
**Q-learning**: its mean regret was below the sweep's at every budget I tried,
from 641.8 against 1,004.2 at 1,000 days to 46.2 against 983.3 at 30,000 days.
What would reverse this: with no fee (regret 0.0 at K = 0; 54.3 at K = 50) the
sweep is enough and simplest; if the model is wrong or demand changes, value iteration
is exactly optimal for the wrong shop and Q-learning should be preferred; at about
1,000 days Q-learning's worst run (1,424.8) was worse than the sweep's worst (1,192.5),
so a manager who cannot risk a bad run might choose the sweep.

## 5. What this comparison cannot settle

One synthetic shop, one fee (200) in Parts 4b and 4c, ten seeds. I did not vary or
tune Q-learning (alpha, half-life, epsilon fixed), and I did not test value iteration
with a wrong model, so "the model is exact" is an assumption. Some differences are
inside the spread: Q-learning's regret of 46.2 at 30,000 days and 86.2 at
100,000 days come with sd 40.5 and 108.2, so I cannot say whether the drop-and-rise is
real. The ranking value iteration > Q-learning > sweep at fee 200 is large against the
spread, but the order of Q-learning against the sweep at 1,000 days is not (the maxima
cross). To make it more reliable I would run more seeds, more fees and shops, and several
learner settings. Scores are expected returns from start stock 5 in an endless shop,
not real profit; seconds per run are from one machine.

## 6. AI-use declaration

I used Claude and Google Colab.Claude was used as a consultant to check the syntax of the code, verify mathematical formulas, calculate numbers, an auxiliary tool for consulting on formulations and checking the correctness of calculations.I studied the assignment and the heading on my own, and developed the solution logic.I did not share my data or answers with other students.
