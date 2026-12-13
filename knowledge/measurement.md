# Commercial experimentation and revenue engineering

## R1 — Define funnel units before reporting
Unique eligible accounts → unique accounts contacted → delivered accounts (if measurable) → human replies → positive replies → qualified conversations → paid orders → completed non-refunded orders. Count messages separately from accounts; follow-ups are not new leads. Keep cohort, start/end date, follow-up horizon and attribution. Report numerator, denominator and exclusions; if incomplete, say so. No opens as primary KPI. If replies can come from multiple individuals at one account, define a deduplication policy.

## R2 — Conditional probabilities and unit economics
P(paid | contacted) = P(human reply | contacted) × P(qualified | human reply) × P(paid | qualified), only if the nested funnel is accurate and all paid orders follow these stages. Direct checkout requires a separate path. Use observations for estimates; industry reply benchmarks are not closing rates. Expected revenue = N × p_paid × realized net price (define treatment of refunds and fees). Expected contribution = revenue minus variable costs. Actual cash receipts, gross bookings and net contribution are distinct.

## R3 — Uncertainty
Under independent, identical Bernoulli trials, P(at least one order) = 1-(1-p)^n. If p=0.005 and n=100, ~39.4%; this is a conditional scenario, not a prediction. If zero sales in n independent trials, one-sided exact 95% upper bound for p is 1-0.05^(1/n), approximately 3/n; with n=100 it is ~2.95%. The bound assumes a common probability and complete observation; clustering, delayed replies, delivery failure and changing offers undermine it. Do not infer nonviability or a winning segment from tiny counts. Report interval and limitations; use cluster-level comparisons where dependence matters.

## R4 — Pilot design
Pre-register hypothesis, segment, offer version, contact method, eligibility, exposure definition, follow-up period, primary metric, costs, safety/quality stop conditions and what evidence changes the decision. Prefer balanced or randomized assignments when feasible; avoid confounding message style with segment. Treat sparse paid data as exploratory. Track time-to-reply and time-to-payment so late cohorts are not unfairly penalized. Review negative outcomes and nonresponses, not just successes.

## R5 — Metric hierarchy
Primary: paid/non-refunded contribution per contacted eligible account and per bottleneck hour. Secondary: positive human replies, paid acceptance among qualified conversations, acceptance/refund rate, satisfaction, and repeat purchase only if observed. Guardrails: evidence traceability, recipient complaints, opt-outs, duplicate rate, delivery feasibility, time/cost and permissions. Separate business goals (desired volume) from demonstrated capability.

## R6 — Evidence and external validity
Empirical finding from a different population is a prior or mechanism, not a parameter for this offer. Vendor datasets may use per-email, per-recipient, per-sequence or per-account denominators. Do not average incompatible benchmarks. Require publication and field dates, inclusion criteria, outcome definition, sample selection, conflicts and confidence/uncertainty. A course framework is not causal evidence. A public founder claim is not audited financial data. Do not score unknowns as failures unless an explicit gate requires evidence.

## R7 — Minimal private experiment schema
account_id, offer_version, segment, source, qualification_state, evidence_ids, contact_authorization, sent_at, delivery_state, reply_class, qualified_at, paid_at, realized_price, refund, acquisition_minutes, delivery_minutes, variable_cost, outcome_observation_date. Store in an authorized private system, never this public repo. Aggregate only when permitted. Use synthetic examples for educational testing.

## Advanced cross-check
B06–B11 in [advanced evidence](study/2026-12-12-advanced-evidence.md) support matching sales effort to value and learning from real buyer feedback before scaling. Never copy illustrative enterprise deal probabilities into our forecasting model. Use actual outcome labels, exposure windows and uncertainty; budget exploratory effort explicitly.
