# Customer economics, learning and experiments

Sources C05, C06, C09, C10 and previous evidence index. This module is a calculation and validation guide. All numerical examples below are fictional and deliberately independent of the live business.

## 1. Transaction economics
Define realized price P after discounts, variable delivery cost C (labor at stated economic rate, fees, incremental tools and rework), acquisition effort A, refunds and payment risk. Contribution on fulfilled order = realized collected revenue less attributable costs. If a payment processing fee is nonrefundable, account for it even when refunded. Avoid both ignoring founder labor and double-counting it. Distinguish accounting cash, economic cost, gross contribution, overhead and profit.

Example: price 150, payment/other direct costs 10, fulfillment labor 2 h × 35 = 70, expected rework cost 10. Order contribution before acquisition = 60. If screening/contact preparation costs 3 per assigned entity, break-even order probability is 3/60 = 5%, assuming full collections and no additional costs. A cheaper qualification path costing 0.60 changes the threshold to 1%. This is why reducing per-entity work can dominate optimizing prose. It is not evidence either probability is achievable.

With a sequential process, expected contribution per starting candidate = product of stage probabilities × contribution per completed order − sum of expected stage costs. Use actual conditional denominators and avoid multiplying dependent factors estimated from incompatible samples. Treat unmeasured probabilities as unknown. Build threshold tables rather than outputting a single invented expected revenue.

## 2. Time and capacity
If one analyst has H usable production hours per week and one accepted order consumes t hours including QA and rework, capacity ≤ H/t before variability and interruptions. Use conservative capacity until actual duration is observed. Acquisition and fulfillment may share the same person: production hours are not the full working week. A time promise is a commitment, not an aspiration. A queue can cause late deliveries even if average work is feasible. Track actual active time and elapsed delivery time separately.

## 3. Customer heterogeneity
Customer centricity focuses on the differences in customer value; it does not justify stereotypes or treating today's largest order as necessarily the most valuable future relationship. Contractual retention differs from noncontractual repeat buying. With no transaction history, avoid CLV estimates and do not assume subscription churn for one-off reports. In a noncontractual relationship, an inactive customer may still buy later.

Maintain event-level records privately: entity, offer version, date, amount billed, amount collected, fees/refunds, delivery costs, status, relevant segment, acquisition route, approval and outcome. First measure cohorts and contribution. Only estimate repeat purchase or retention after adequate observed history. A Pareto concentration pattern is an empirical possibility, not an 80/20 constant.

## 4. Experiment design
Start with a decision question and smallest outcome difference that changes an action. Predefine eligible entity, assignment, unit of analysis, treatment, comparator, time window, primary outcome, safety outcomes, budget and stopping rule. Keep original assignment even if not delivered where intention-to-treat is the meaningful policy question; separately analyze exposure with its limitations. Avoid changing offer and copy simultaneously if the goal is to identify a copy effect. Do not repeatedly peek and declare a winner at a transient threshold. Protect against spillover across contacts at the same business.

Rare-event illustration: to distinguish 0.5% from 1.0% under a simple two-sided two-proportion normal approximation, alpha .05, power .80, equal independent arms, roughly 4,670 entities per arm are needed. At 0.15% vs 0.30%, roughly 15,660 per arm. These are design examples, not observed rates or recommendations to contact that many entities. Exact methods, clustering, sequential designs, exposure and practical risk change the calculation. A tiny pilot can establish that at least some buyers paid and expose operational problems; it usually cannot distinguish small conversion effects statistically.

For zero events in n independent representative trials, the exact one-sided 95% upper bound is 1−0.05^(1/n); for n=100 it is about 2.95%. Zero is not proof of zero probability, and independence/representativeness can fail. A positive reply is not paid purchase. Test metrics should not substitute for contribution. Report uncertainty and what was learned, not "validated product-market fit" from one sale.

## 5. Staged validation under constraints
Stage A: is the analysis deliverable with real comparable inputs? Evaluate quality and elapsed labor.
Stage B: do suitable buyers recognize a real decision and request a next action? Qualitative learning is useful; do not infer market conversion from it.
Stage C: does a paid, accepted order exist? Measure actual collected revenue and contribution.
Stage D: can repeated authorized transactions sustain contribution and capacity? Only now consider calibrated acquisition decisions.

These stages are decision gates, not permission to contact people. No automated sending, budget spending or CRM changes are implied. When authorization is missing, prepare an evidence-based decision packet or stop at the boundary.