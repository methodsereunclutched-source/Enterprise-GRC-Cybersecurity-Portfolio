# Project 08 – GRC Evidence Register

**Scenario:** Northstar Community Health (fictional) | **Role:** Associate GRC Analyst | **Tools:** LibreOffice Calc, OpenProject CE, Git, Markdown/CSV | **Timebox:** 3–5 working days

## Objective
Maintain a traceable record of requested, received, reviewed and relied-upon evidence. The register links control references to evidence owners, collection dates, assessment periods, validation status and conclusions.

## Step-by-step
1. Agree assessment scope, evidence retention rules, access restrictions and review period.
2. Give every request a unique Evidence ID; never use filenames alone as identifiers.
3. Link each item to a framework/control, objective, request and accountable owner.
4. Define expected evidence attributes before collection: source, approval, scope, period, completeness and operating frequency.
5. Record request date, collection date, version, source system and custodian.
6. Check authenticity/provenance, date, approval, scope coverage, completeness, relevance and whether it demonstrates design, implementation or operation.
7. Record validation status separately from assessment conclusion. “Received” does not mean “validated.”
8. Record sample selection, sample size/population, exceptions and reviewer notes without exposing sensitive details.
9. Link evidence to findings and remediation actions. Preserve a chain of references.
10. Retain, restrict, redact or dispose of evidence according to approved policy. Public portfolio contains synthetic metadata only.

## Status definitions
- Requested: request sent, not yet received.
- Received: artefact received; not yet reviewed.
- Validated: provenance, scope, period and completeness checked.
- Partially Validated: some attributes checked; limitations remain.
- Rejected: unreliable, out of scope, expired or insufficient for stated purpose.
- Not Available: owner confirms it does not exist or cannot be provided; reason documented.

Assessment conclusion examples: Supports Design; Supports Implementation; Supports Operation; Partially Supports; Does Not Support; Unable to Conclude.

## Files
- `evidence-register.csv`: evidence inventory.
- `evidence-review-log.csv`: review steps and validation checks.
- `evidence-handling-standard.md`: safe handling and quality criteria.

## Completion criteria
All evidence IDs unique; control links traceable; owner and assessment period captured; validation separate from conclusion; gaps and exceptions linked to findings; sensitive source artefacts kept outside public GitHub.


## Scenario visual
![Illustrative evidence validation workflow](scenario-visuals/03-evidence-validation-workflow.svg)

This is an illustrative process mockup; evidence metadata is synthetic.
