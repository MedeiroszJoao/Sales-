# Engineering value: decision quality, economics and implementation

Companion to value-pricing and the fieldbook. V01, V04, V05 and V13 inform the conceptual links; the mathematical examples are original educational derivations.

## 1. Value is counterfactual
For a buyer's action a and uncertain state s, define U(a,s) as incremental monetary contribution (or another explicit utility unit) over the relevant horizon, relative to doing nothing. The best decision absent research is max_a E[U(a,s)]. Research signal z has value only insofar as it can change the selected action or reduce other costs.

EVSI = E_z[max_a E[U(a,s)|z]] - max_a E[U(a,s)].
This is the expected value of sample information under the stated decision model. Net value subtracts fee, internal interpretation effort and any additional costs not already included in U. Perfect-information value bounds gross EVSI under consistent assumptions. If research will not change the decision, and saves no effort or other benefit, its decision value can be zero even when the findings are technically accurate.

Do not calculate a buyer's WTP from EVSI unless probabilities, payoffs, alternatives and preferences are supported. Risk attitude, liquidity, implementation, trust and alternative research costs affect actual acceptance.

## 2. Worked decision model
Fictional buyer considers changing onboarding. If underlying uncertainty is real (probability .30), changing yields +$600 net of implementation; otherwise changing yields -$200. Not changing yields $0 in both states. Without new information: .30*600+.70*(-200)=$40; change is optimal.

An illustrative diagnostic has sensitivity .80 and specificity .80. P(positive)=.30*.80+.70*.20=.38. Posterior P(real|positive)=.24/.38=.63158. P(real|negative)=.06/.62=.09677. Change if posterior >200/800=.25. Change after positive, abstain after negative. Expected optimized payoff = .24*600-.14*200=$116. Gross EVSI=$76. Perfect information gross improvement = .30*600-40=$140. A $147 fee is greater than even perfect-information value in this one-decision model; do not sell it by claiming speculative upside. A smaller fee or another genuinely valuable decision might change the result, but cannot be assumed.

This demonstrates the difference between accurate intelligence and economically valuable intelligence. All probabilities are deliberately fabricated for the exercise; they must never become priors for prospects.

## 3. Operational break-even maps
For a product with N eligible sessions and baseline conversion c, contribution per extra order m, hypothesized conversion change delta, time horizon H already reflected in N, and implementation cost K:
incremental contribution=N*delta*m-K-fee.
Threshold delta=(K+fee)/(N*m) if N*m>0. At fee $147, K=$153, N=2000, m=$50, threshold=.003=0.30 percentage points. If baseline c=.02, that is a 15% relative change. Neither figure predicts uplift. Include incremental returns, discounts, acquisition or service costs when material; avoid treating gross revenue as contribution.

For a reduction in support workload: savings=avoided cases*net marginal cost per case; time freed is not necessarily cash saved. For avoided returns: use incremental cost/contribution difference, not full retail value, and avoid overlapping refunded revenue and recovered inventory. For recurring software: use retained net contribution over a disclosed horizon, not a guessed lifetime. For no-action risk avoidance: define the decision and realistic downside, not a fear-based sales story.

## 4. Price and feasibility are separate
Buyer economics: expected incremental value relative to existing alternative, after internal adoption costs. Seller economics: realized collections less acquisition, fulfillment, refund/rework and payment costs. Feasible agreement requires overlap between willingness to pay and the seller's minimum acceptable economics. Having an apparently valuable opportunity does not imply available budget, decision authority, priority or trust.

V04 asks for evidence before segmenting prices. For a small new service, default to a clearly disclosed scope and approved price. A differentiated scope may have distinct economics (number of comparisons, data complexity, revision needs), but each option must stand on its own, not a fake decoy. Do not charge different people based on inferred wealth, age or gender. No live price change is authorized by these notes.
