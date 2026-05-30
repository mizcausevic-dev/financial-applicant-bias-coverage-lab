# financial-applicant-bias-coverage-lab

> **Financial Applicant Bias Coverage Lab v0.1 draft.** Profile of the [Evidence Bundle spec](https://github.com/mizcausevic-dev/evidence-bundle-spec) scoped to **pre-deployment + ongoing-monitoring bias / equity-coverage evidence for AI financial-services tools** — consumer credit underwriting + credit line management + deposit account opening + payment fraud + small business lending (Section 1071) + BNPL + EWA + robo-advisor. Anchored to **ECOA Reg B (12 CFR Part 1002)** protected classes (broader than mortgage), **CFPB Section 1071** small business demographic dimensions, **CFPB UDAAP** fairness expectations, **OCC/FRB/FDIC joint AI statement** bias-monitoring expectations, **EEOC four-fifths-rule** as canonical disparate-impact threshold, and **business-necessity defense** framework.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example at [`examples/meridian-creditmind-2026q4/`](./examples/meridian-creditmind-2026q4/).

## Why this exists

FinTech bias-coverage has unique structural differences from the PropTech mortgage version:

1. **Section 1071 small business** introduces a NEW demographic category — minority-owned + women-owned + LGBTQI+-owned business status — that has no equivalent in mortgage / employment / insurance.
2. **Thin-file vs thick-file** is a recurring disparate-impact issue for alternative-data credit models.
3. **Channel (online vs in-branch)** is a digital-redlining risk CFPB has flagged.
4. **CFPB Office of Fair Lending** explicitly looks for redlining patterns at the ZIP3 level.
5. **Business-necessity-defended** coverage status is the parallel of the insurance `actuarial-soundness-defended` — recognizes that some apparent gaps are legitimately defensible under UGESP §1607.6 adapted for credit.

## Coverage status taxonomy

| Code | Description |
| --- | --- |
| `met` | n ≥ 30 AND gap ≤ threshold AND four-fifths ratio ≥ 0.80 |
| `below-threshold` | n < 30 |
| `not-represented` | n = 0 |
| `gap-exceeded` | n adequate but gap > threshold |
| `remediation-pending` | Gap acknowledged with documented remediation |
| **`four-fifths-violation`** | Selection-rate ratio < 0.80; CFPB / DOJ / state-AG referral pathway evaluation REQUIRED |
| **`business-necessity-defended`** | Apparent gap supported by documented business-necessity evidence (UGESP §1607.6 adapted for credit) |
| **`redlining-pattern-flagged`** | Geographic pattern suggests redlining; CFPB Office of Fair Lending referral evaluation REQUIRED |

## Canonical example

[`examples/meridian-creditmind-2026q4/`](./examples/meridian-creditmind-2026q4/) — Meridian Financial's 2026 Q4 quarterly fair-lending self-test for VendorF CreditMind v4.x credit-card underwriting. 11 evidence items. Worked decision document is for the **intersectional four-fifths-violation**: AIAN + thin-file + ZIP3 570 candidates, selection-rate ratio 0.58. Also includes the **`business_necessity_defended`** event for the broader thin-file cohort (defended) — demonstrating that the violation at the intersectional level remains a remediation trigger even when a broader-level defense exists.

## Composes with

| Repo | Role |
| --- | --- |
| [`evidence-bundle-spec`](https://github.com/mizcausevic-dev/evidence-bundle-spec) | Base spec |
| [`financial-decision-record-audit-stream`](https://github.com/mizcausevic-dev/financial-decision-record-audit-stream) | Audit events feed bias analysis |
| [`cfpb-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/cfpb-readiness-evidence-bundle) | Broader CFPB readiness bundle this feeds into |
| [`state-financial-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-financial-ai-disclosure-tracker) | Identifies state / local overlays |
| [`clinical-bias-cohort-coverage-lab`](https://github.com/mizcausevic-dev/clinical-bias-cohort-coverage-lab) | Sibling HealthTech bias lab |
| [`student-cohort-bias-coverage-lab`](https://github.com/mizcausevic-dev/student-cohort-bias-coverage-lab) | Sibling EdTech bias lab |
| [`mortgage-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/mortgage-applicant-bias-coverage-lab) | Sibling PropTech bias lab (mortgage-specific dimensions) |
| [`insurance-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/insurance-applicant-bias-coverage-lab) | Sibling InsurTech bias lab |
| [`employment-candidate-bias-coverage-lab`](https://github.com/mizcausevic-dev/employment-candidate-bias-coverage-lab) | Sibling HR Tech bias lab |

## Compliance posture

FinTech-readiness scaffolding for AI financial-services bias / equity-coverage evidence. Supports an institution's program toward ECOA Reg B fair-lending readiness, CFPB Section 1071 readiness, CFPB UDAAP readiness, OCC/FRB/FDIC joint AI statement readiness, EEOC four-fifths-rule alignment (where applicable), and state-banking-regulator examination readiness. Does not by itself establish compliance with any of them. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "CFPB-compliant" or "fair-lending-attested" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
