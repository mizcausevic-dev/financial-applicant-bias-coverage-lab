# Changelog

## [0.1] — 2026-05-29

### Added

- Initial draft profile.
- 6 subgroup taxonomies (OMB SPD 15 race+ethnicity, sex, age, ECOA marital, ECOA public-assistance, Section 1071 minority/women/LGBTQI-owned business status).
- 7 FinTech-specific additional dimensions (credit-score band, income band, ZIP3, MSA + majority-minority flag, channel online vs in-branch, thin-file vs thick-file, product line).
- 9 required metrics including Section 1071 minority-women-LGBTQI-owned-business coverage metrics + alternative-data-input-attribution + business-necessity-attestation.
- 8-status coverage taxonomy including FinTech-unique **`business-necessity-defended`** (parallel to InsurTech's actuarial-soundness-defended) AND **`redlining-pattern-flagged`** (CFPB Office of Fair Lending referral pathway).
- Audit-stream emission conventions including `financial_bias_coverage.redlining_pattern_flagged` + `financial_bias_coverage.business_necessity_defended` event kinds.
- Canonical example: Meridian Q4 2026 — VendorF CreditMind v4.x intersectional four-fifths-violation (AIAN + thin-file + ZIP3 570) AND business-necessity-defended event for broader thin-file cohort, demonstrating that violation at intersectional level remains remediation trigger even when broader-level defense exists.

### Not yet

- Section 1071 small business worked-example bundle.
- BNPL / EWA-specific worked examples.
- Robo-advisor recommendation bias worked example.
