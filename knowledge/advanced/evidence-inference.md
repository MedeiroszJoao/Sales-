# Evidence inference: selection, comparability and actionability

Companion to the fieldbook's voice-of-customer and CI chapters. V05, V09–V11 supply the source grounding. The following quantitative models are original didactic examples, not estimated corrections from those papers.

## 1. Four populations, four claims
Separate all potential buyers (P), purchasers (B), reviewers (R), and eligible observable reviews (E). A review theme fraction estimates the descriptive fraction in E, not P(theme | B) or the size of demand in P. Even if every visible review is collected, purchaser selection, review participation, display and moderation are separate mechanisms.

For a reported problem Y, if actual purchaser prevalence is q, participation among affected purchasers is s1 and among unaffected purchasers is s0, then in a simplified truthful binary-report model:
r = q*s1 / (q*s1+(1-q)*s0).
Set k = s1/s0. Invert: q = r/[k*(1-r)+r].
The observed r does not identify q without k. For observed r=.24: if k=1, q=.24; if k=2, q=.13636; if k=.5, q=.38710. This is sensitivity, not a corrected estimate. k is unknown; selective reporting, inaccurate self-report and eligibility add further uncertainty. More reviews narrow sampling error only under a sampling model; they do not fix bias.

V10 models selection into buying on preferences; our illustrative formula instead models selection into reviewing. Keep those distinct. V11 demonstrates why manipulated evidence can undermine even large review volumes. Suspicious patterns are flags for corroboration, not proof of fraud. Never allege manipulation by a named competitor without reliable specific evidence.

## 2. Simpson reversal and product mix
Synthetic counts:
| Variant | A theme | A reviews | B theme | B reviews |
|---|---:|---:|---:|---:|
| Entry | 2 | 20 | 12 | 80 |
| Premium | 32 | 80 | 10 | 20 |
| Total | 34 | 100 | 22 | 100 |

A's observed overall fraction is higher (34% vs 22%). Within entry it is lower (10% vs 15%); within premium also lower (40% vs 50%). If a common target mix weights each equally, standardized shares are 25% A and 32.5% B. The reversal exposes the importance of product mix. Standardization only answers a meaningful question when the target weights and within-stratum comparisons are justified; it does not address unobserved selection. Do not pool different variants to inflate n. Preserve counts and source populations.

## 3. From voice to decision matrix (V05)
Use a small needs-to-actions matrix, inspired by the needs/engineering linkage in Hauser's lecture. Rows are customer needs, columns are actions. Document: source IDs; need and context; observed salience; elicited importance if available; current capability; feasible action; expected mechanism; engineering and communication costs; counterevidence; validation. Do not invent importance weights or an overall weighted score. If importance is unknown, describe the tradeoff, use scenario sensitivity or ask the buyer.

Example: customers report confusion between two incompatible formats. Potential need: choose compatible version before purchase. Actions: clarify compatibility table, change selector, add a compatibility quiz. Current product page already contains a table, so a new table may be redundant. Check visibility and comprehension before recommending development. A communication issue may not require a product redesign. Validate with user task success, support question or return-reason evidence. No return-rate prediction from comments alone.

## 4. Information relevance versus sentiment
V09 shows why information that helps resolve uncertainty matters, above and beyond aggregate ratings in the studied retail setting. Operationally: code decision-specific attributes, contradictions with declared capabilities, and comparative evidence. A negative emotional adjective with no context may be less actionable than a neutral description of a buyer's workaround. A positive review explaining why a product solved a job can expose a positioning opportunity. Do not filter to negative reviews in discovery or misstate positive evidence.

## 5. Qualification grades are epistemic, not sales scores
- Observed: accurately attributed report with locator.
- Corroborated: independent evidence supports a bounded interpretation.
- Decision-relevant: a feasible action and actual or explicitly hypothetical decision are specified.
- Tested: intervention or buyer choice was assessed with a suitable design.
- Unknown or contradicted: report why; do not silently promote.

These are different claims, not automatic steps from repeated mentions to buyer intent. A single strong direct statement can confirm a current buyer decision; ten weak proxy sources cannot. Recheck the target's own product, version, plans and already-addressed features before assigning novelty.
