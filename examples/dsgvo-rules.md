# DSGVO Privacy-Policy Rule Set (the "rules decide" layer)

This is the concrete grounding for the guardrail. Each rule is **deterministically checkable from the document text** — that is the entire point. The LLM extracts and explains; this table decides.

Domain chosen: **German privacy-policy (Datenschutzerklärung) DSGVO compliance.** Chosen because the required elements are explicitly enumerated in the GDPR itself (Art. 13/14) and are checkable as "present / absent / present-but-incomplete" — no legal judgment required. This is what makes the rule engine credible instead of naive.

## Rule format

Each rule has: an `id`, a `severity` (`must` = hard fail, `should` = warning), a plain-language `requirement`, and a `check_type` telling the engine *how* it's verified. The LLM returns extracted evidence per rule; the engine applies the check.

| id | severity | requirement | check_type |
|---|---|---|---|
| DPO_CONTACT | must | Names a data controller with a reachable contact (address or email) | presence + contains_contact |
| LEGAL_BASIS | must | States a legal basis for processing (e.g. consent, contract, legitimate interest, Art. 6) | presence + enum_match |
| PURPOSE | must | States the purpose(s) for which data is processed | presence |
| RETENTION | must | States how long data is retained, or the criteria used to decide | presence + mentions_duration_or_criteria |
| DATA_CATEGORIES | must | Lists the categories of personal data collected | presence |
| USER_RIGHTS | must | Informs the user of their rights (access, rectification, erasure, portability, objection) | presence + rights_coverage ≥ 4 of 6 |
| RIGHT_TO_COMPLAIN | must | Mentions the right to lodge a complaint with a supervisory authority (Aufsichtsbehörde) | presence |
| THIRD_PARTY | should | Discloses whether data is shared with third parties / processors | presence |
| INTL_TRANSFER | should | States whether data leaves the EU/EEA and under what safeguards | conditional_presence |
| COOKIES | should | If cookies/tracking are used, describes them and consent mechanism | conditional_presence |
| AUTOMATED_DECISIONS | should | Discloses any automated decision-making / profiling | presence |
| CONTACT_DPO_OFFICER | should | Names a Data Protection Officer if one is required | presence |

## How the engine uses these

1. LLM receives the document + the list of rule `requirement`s and returns **JSON only**: for each rule id, `{found: bool, evidence: "quoted text or null", confidence: low|med|high}`.
2. The **deterministic engine** ignores the LLM's opinion on pass/fail. It applies `check_type`:
   - `presence`: evidence non-null → pass
   - `enum_match`: evidence must contain one of a known legal-basis list
   - `rights_coverage`: count how many of the 6 named rights appear → must be ≥ 4
   - `conditional_presence`: only required if a trigger is present (e.g. INTL_TRANSFER only fails if the doc mentions non-EU services but omits safeguards)
3. Verdict = `FAIL` if any `must` rule fails; `PASS_WITH_WARNINGS` if only `should` rules fail; `PASS` otherwise.
4. The LLM then writes a human-readable explanation **per finding** — but never changes a verdict.

This split is what you screenshot for the portfolio: same document, run 3×, explanations reword but the verdict is byte-identical every time.
