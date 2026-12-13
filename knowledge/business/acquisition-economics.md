# Customer acquisition economics: cohort cost, marginal CAC and contribution

Sources G02, G05, G06, G08–G10. Original calculations below are educational examples. Every CAC number needs a denominator, horizon and cost boundary.

## 1. Definitions that prevent false profitability

- Cash CAC: attributable cash acquisition disbursements divided by distinct new paying customers from the aligned cohort. Useful for liquidity, incomplete for economic profitability.
- Fully loaded economic CAC: acquisition labor (including founder time), tools, contracted help and attributable supporting overhead divided by those customers. Costs must be allocated consistently; do not count labor in both acquisition and fulfillment.
- Marginal CAC: incremental acquisition cost divided by incremental newly acquired customers for a defined change. Requires defensible comparison; incremental customers need not equal attributed customers.
- Customer contribution before acquisition: realized collections net of fees, refunds, direct delivery and service costs, with a defined time horizon.
- Net contribution after acquisition: the above minus acquisition cost. Overhead, taxes and working-capital effects must be considered separately as applicable.

A lead, reply, trial, qualified conversation, proposal, payment and accepted order are not interchangeable denominators. If no sales occur, CAC per acquired customer is undefined, not zero or infinity represented as a measured estimate. Report spend and zero purchases, then estimate decision thresholds or uncertainty where warranted.

## 2. Include unsuccessful attempts

G02's acquisition-cost lecture is particularly relevant: the effort to win an order cannot be divided only by work performed on successful accounts. Include rejected candidates, failed source lookups, verification, reply handling, approved follow-ups, tools and relevant sales-support work. The lecture contains an inconsistent intermediate number in one example; its general accounting principle survives, but the arithmetic must be independently checked.

Synthetic cohort:
- 500 eligible starting entities; $75 discovery, $125 qualification, $100 contact preparation, $50 reply/decision work; $350 total acquisition cost.
- 5 distinct paid customers; 1 fully refunded before acceptance; total collected after refund $600 (four orders at $150); total fulfillment and payment/rework cost across all orders $240.
- CAC per initially paying customer = $350/5 = $70.
- Acquisition cost per retained paid order = $350/4 = $87.50 (separate metric).
- Realized customer contribution before acquisition = $360, after acquisition = $10.
Do not divide expenses only among the four accepted orders and ignore the refunded order's cost. Do not subtract the refund twice if receipts are already net.

## 3. Cohort and period alignment

Period CAC = period acquisition expense / customers first acquired in period. It can be misleading when acquisition is growing or sales cycle changes: today's expenses may produce next month's customers. Prefer cohort-attributed costs and mature conversion windows; also track calendar cash expense.

Example: Cohort A incurs $200 in week 1, produces 2 orders week 1 and 3 orders week 2. Cohort B incurs $400 in week 2 and produces 1 order week 2, 3 week 3. At end of week 2, calendar CAC appears $400/4=$100. A's fully observed CAC is $40; B's currently observed $400/1=$400 is immature; mature B CAC is $100. Never compare a mature cohort with an immature cohort as if both are final. Mark pending windows and report how outcomes are attributed.

Track cohort start, eligible assignment, exposure, cost event, first payment, acceptance/refund, observation cutoff and attribution rules. Distinguish work performed during the time period from costs of that cohort across time. If there is overlapping shared work, document allocation. A cohort's paid conversion can mature even after acquisition work stops.

## 4. Break-even frontiers rather than arbitrary forecasts

For N assigned eligible accounts, marginal cost c per assigned account, expected realized order contribution M before acquisition, and paid probability p on that same denominator: expected net = N*(p*M-c). Break-even p=c/M if M>0. If a route imposes fixed setup F, required p=(F/N+c)/M. Do not forecast p without evidence. If M is uncertain, show thresholds across plausible M scenarios, not invented observed values.

Example with a $147 fee (generic educational use of a round pilot price, not live offer terms): if delivery, fees and refund risk cost $47 in expected economic cost per paid order, M=$100. A $0.50 marginal cost needs 0.5% paid conversion; $2 requires 2%; $5 requires 5%. A $150 setup cost over 300 assignments adds $0.50 per entity. These thresholds show how a low-priced service can fail at highly customized acquisition even with some sales.

Do not assume a fixed 3:1 CLV/CAC rule. The MIT course presents a historical practitioner heuristic; it does not account for delivery overhead, payback lag, risk, cost of capital or a one-time service's lack of repeat revenue. For a first order, assess contribution, time, cash and customer quality. Any repeat value is incremental only after credible evidence.

## 5. Decision dashboard

Use the following aligned data, stored only in an authorized private system:
cohort_id, channel hypothesis, offer version, start population, eligible count, assigned accounts, exposure status, cost categories and currency, unique human replies, qualified conversations, new paid customers, refunds/acceptance, realized receipts, fulfillment labor and fees, time-to-payment, observation cutoff. Do not turn an incomplete record into fabricated metrics.

Primary business outcomes: net contribution per eligible assigned entity; net contribution per bottleneck hour; cash recovered over time; accepted paid orders. Secondary indicators diagnose mechanisms (valid source yield, reachability, positive reply, qualified interest, payment acceptance). A metric can improve while profit worsens. Compare outcomes with confidence limits, cohort maturity and actual operational effort.
