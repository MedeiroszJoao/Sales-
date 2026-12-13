# Attribution, counterfactual acquisition and marketing measurement

Sources G11, G13, G14. This module deepens the existing experiment and CI notes. Attribution allocates credit to observed touchpoints; incrementality asks whether the outcome would have occurred without the action.

## 1. Why credited revenue can mislead

The buyer may discover a service via educational content, receive an authorized message, obtain a partner introduction, then navigate directly to a checkout. Last-touch attribution can assign all revenue to direct traffic. First-touch attribution can assign everything to the content. Both are accounting conventions, not necessarily causal effects. A paid search click can occur because a buyer was already looking for the seller; high conversion among clickers does not establish that the ad created the sale.

Blake et al. used eBay field experiments to compare advertising behavior with counterfactual exposure; measured causal returns were much lower than observational estimates in that setting. This does not establish a general prohibition on paid search. Lewis and Rao's 25 large advertising experiments show that ROI estimates can remain imprecise even with very large samples. Avoid claiming tiny tests definitively identify a winning tactic.

## 2. Define the estimand

For an authorized marketing experiment, choose a population of unique eligible accounts. Compare a defined treatment T with a defined baseline C. The effect of assignment (intention-to-treat) on paid customers by a fixed deadline is pT−pC. Assignment is not exposure; exposure may depend on delivery, preferences and other factors. Report assignment-level results, and separately exposure outcomes with their limitations. A post-treatment comparison only among delivered messages can be selected.

Randomize at entity level when feasible; avoid two people at the same entity in different groups. Keep offer, eligibility, observation horizon and unrelated interventions consistent. Check spillover, baseline imbalance, missing outcome data and concurrent channel changes. If randomization is impossible, distinguish observational association from causal inference and state assumptions.

## 3. Numerical example

Synthetic balanced comparison: T receives a new acquisition activity, C retains the existing baseline. Each has 1000 eligible assigned entities. T yields 24 new paying customers; C yields 14. Total additional acquisition cost of T relative to C is $200. Assume comparable contribution of $60 per paid order before acquisition and identical remaining costs.

- Treatment rate 2.4%, control 1.4%, estimated difference 1.0 percentage point.
- Estimated incremental customers in 1000 treated = 10.
- Point incremental CAC = $200/10 = $20.
- If a tracking dashboard attributes 20 purchases to the activity, attributed CAC = $10. It is not the incremental CAC.
- Estimated incremental contribution after extra cost = 10*$60−$200=$400.

Approximate independent two-proportion standard error = sqrt(.024*.976/1000+.014*.986/1000)≈.00610. Approximate 95% interval for the difference ≈−0.20 to +2.20 percentage points; zero is inside. The normal approximation is educational, not a preferred method for sparse decisions; exact or suitable score-based intervals may be better. The ratio $200/10 becomes unstable near zero effect; do not treat $20 as established CAC. Profitability at the point estimate does not establish profitability with confidence.

A decision can still be made under uncertainty if costs, upside, downside and evidence needs are explicit. A small test may establish operational feasibility or reveal objections without resolving a rare-event effect size.

## 4. Attribution for a small operation

Do not require enterprise-level marketing-mix modeling when no meaningful dataset exists. Maintain an authorized account-level event history with dates and channels, including direct buyer self-report where appropriate. Label source of discovery, first meaningful touch, later proof touches, transaction and observed referral separately. Never silently double-count one order across channel totals. Allocate shared costs transparently.

Use simple randomized or staggered comparisons where appropriate. A staggered time comparison is vulnerable to seasonality, changes in audience mix, offer and competition. A before/after rise in revenue is not enough. Brand and content investments may have delayed or cross-channel effects; record lag and recognize uncertainty rather than force immediate attribution.

## 5. Interpretation rules

If paid conversion rises but contribution falls, check delivery mix and acquisition cost. If opens rise but buyer engagement does not, do not assume the treatment created value. If replies rise but paid acceptance does not, examine whether the offer, trust, scope or reply classification changed. If acquisition channel data are incomplete, mark the uncertainty. Avoid surveillance-heavy tracking and do not bypass consent or privacy requirements. Only run approved experiments; this module is not an authorization to collect or send.
