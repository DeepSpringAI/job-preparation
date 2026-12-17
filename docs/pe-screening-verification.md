# Can an agent prove that a company passes a PE screen?

Interview design exercise • Synthetic evidence • Proposed extension to deal-sourcing evaluation

## Start with an attempted disproof

Ask the agent to find a company. Ask a separate verifier whether the company could fail while every accepted fact remains true. If so, show that counterexample. Run the reverse check before rejecting anyone.

For this exercise the mandate requires FY2025 revenue of $20M–$100M inclusive, FY2025 EBITDA margin strictly above 15%, and no institutional equity investment from formation through the screening date. An institutional investment means a completed equity purchase by an investor on the mandate’s institutional list, including secondary purchases. Debt alone does not count. Use the same consolidated entity, reporting period, USD units and EBITDA definition throughout.

Consider $40M revenue, $7M EBITDA and a founder who is still CEO. No funding round appears in the research results. Two possible histories fit perfectly.

| History | Financial criteria | Funding criterion | Outcome |
|---|---|---|---|
| No institutional investor ever bought equity | Pass at 17.5% | Pass | Pass |
| An institution bought 5% and later sold it back | Pass at 17.5% | Fail | Fail |

Even today's cap table could be identical. The second history is a hypothetical counterexample, never a claim about the company. The agent should seek historical transfers and issuances. Another CEO biography cannot resolve this question.

## Define the trust boundary

1. Store the legal entity ID, metric or event, value, units, reporting scope, effective date, publication date, source locator, snapshot hash and originating record ID. Freeze the screening date and policy version.
2. Admit only records that pass explicit checks. For example, require a unique registry ID match and a structured financial field from an allowed source. Block future information, restatements superseded by the cutoff, mismatched periods and currency ambiguity. Treat a name match or free-text extraction as a research lead until independently validated. Two copies of one release supply one observation.
3. One accepted qualifying transaction proves prior institutional equity. Set the opposite only with an accepted completeness assertion covering the entire entity history, all relevant transaction types and investor classifications, plus zero qualifying events. Otherwise leave the variable unconstrained. An empty CRM or PitchBook search alone supplies no such assertion.
4. Treat credible hard bounds as inequalities. Keep estimates out of hard constraints unless the policy explicitly accepts their bounds. Conflicting exact values for the same field and scope require reconciliation. Never average them to manufacture agreement.

The verifier guarantees implications of admitted evidence. It cannot establish the honesty of a source or completeness of a ledger by inspecting its hash. Definitions and trust rules are decisions made when designing the policy. A run can finish automatically with an unresolved outcome.

## Two solver calls per decision

Let E be admitted constraints and Q the conjunction of mandatory rules. A satisfiable query has at least one possible assignment. Apply this table to the full mandate and separately to individual criteria.

| E and Q possible? | E and opposite of Q possible? | Decision |
|---|---|---|
| Yes | No | Verified pass |
| No | Yes | Verified fail |
| Yes | Yes | Unresolved, retain both examples |
| No | No | Inconsistent evidence or model, isolate conflicting constraints |

A timeout or solver response of unknown is a separate technical failure. Withhold the decision. Check that the mandate itself has a passing example before deployment. Record the input snapshot, policy, solver version, queries, results and witnesses or unsatisfiable cores for replay. A core identifies jointly incompatible assumptions and may contain redundant ones.

## Executable exercise

Save this block as screen.smt2 and run `z3 screen.smt2`. Amounts are in millions of USD. Each pair tests pass first and fail second. Multiplication by positive revenue avoids division and floating-point rounding.

```smt2
(set-logic QF_LRA)
(declare-const revenue Real)
(declare-const ebitda Real)
(declare-const priorEquity Bool)
(define-fun qualifies () Bool
 (and (>= revenue 20) (<= revenue 100)
      (> (* 100 ebitda) (* 15 revenue)) (not priorEquity)))
(define-fun fails () Bool (not qualifies))
(assert (= revenue 40))
(push 1)
(assert (= ebitda 7))
; A. No funding evidence
(check-sat-assuming (qualifies))
(check-sat-assuming (fails))
(push 1)
; B. Accepted complete history with zero qualifying events
(assert (not priorEquity))
(check-sat-assuming (qualifies))
(check-sat-assuming (fails))
; C. A verified investment contradicts B
(assert priorEquity)
(check-sat-assuming (qualifies))
(check-sat-assuming (fails))
(pop 1)
; D. Verified investment alone
(assert priorEquity)
(check-sat-assuming (qualifies))
(check-sat-assuming (fails))
(pop 1)
; E. Exactly 15 percent, funding unknown
(assert (= ebitda 6))
(check-sat-assuming (qualifies))
(check-sat-assuming (fails))
```

| Case | Expected pair | Meaning |
|---|---|---|
| A | sat / sat | Funding can change the decision |
| B | sat / unsat | Verified pass under the completeness assumption |
| C | unsat / unsat | Contradiction |
| D | unsat / sat | Verified fail |
| E | unsat / sat | Verified fail regardless of funding |

## Turn the verifier into an automated evaluator

Give the agent frozen evidence and compare its structured verdict with the solver. Test retrieval separately by comparing admitted records against the fixture. Otherwise an agent could omit a decisive record and still reason correctly about its incomplete input.

- Delete the completeness assertion from B. The verdict must return to unresolved.
- Duplicate a news story or add a same-name company with another ID. The verdict must stay unchanged.
- Move the only investment past the cutoff in D. Without complete history the verdict must become unresolved.
- Replace “founder-led” with “founded in 2024.” Neither statement establishes funding history.
- At $40M revenue, move EBITDA from $6M to $6.01M with complete clean history. The verdict must switch from fail to pass.

Track unsupported passes divided by all agent passes, erroneous rejections divided by all agent rejections, and decisive outcomes divided by all cases. Report zero denominators as unavailable. Include coverage so an agent that always abstains cannot appear successful. These are proposed evaluation tests, separate from the five solver cases above.

## Interview practice

**Why use a solver when SQL can filter companies?** SQL works for exact fields. A solver can reason across correlated unknowns. For example, if revenue lies between $35M and $45M and EBITDA equals 20% of revenue, every permitted pair passes the margin test. Combining the lowest EBITDA with the highest revenue ignores that relationship.

**What would you automate first?** Use the verifier as a test oracle on controlled examples. Then run it alongside the agent on live records, checking evidence admission before letting a verdict change the pipeline. Keep subjective judgments such as management quality outside the automatic gate.
