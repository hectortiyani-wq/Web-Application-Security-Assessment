# Web Application Security Assessment

**Application security | Vulnerability assessment | Risk and remediation**

A sanitised portfolio summary of an authorised e-commerce application assessment performed in an isolated TryHackMe training environment on 21–24 August 2026.

## Assessment snapshot

| Severity | Vulnerability classes |
| --- | ---: |
| High | 4 |
| Medium | 3 |
| Total | 7 |

The original assessment rated IDOR, LFI/path traversal, SSRF and XXE as High, and XSS, CSRF and open redirect as Medium. These are the assignment's severity ratings, not independently calculated CVSS scores.

## Portfolio documentation

- [Scope and methodology](assessment/Scope-and-Methodology.md)
- [Vulnerability findings and business impact](assessment/Vulnerability-Findings.md)
- [Remediation roadmap and retest objectives](assessment/Remediation-and-Retest.md)

## Supporting analytical visuals

![Severity distribution](analysis/Severity-Distribution.svg)

- [Business impact and control matrix](analysis/Business-Impact-and-Control-Matrix.md) — risk, proposed controls and retest outcomes for all seven classes.
- [Remediation roadmap visual](analysis/Remediation-Roadmap.svg) — prioritised implementation horizons and release objective.

The visuals are newly created summaries of the assessment, not original screenshots or independently validated evidence.

## Core competencies

OWASP-aligned assessment, manual request/response analysis, object-level authorisation review, vulnerability classification, business impact analysis and technical reporting.

## Scope and confidentiality

This is a training portfolio, not a production engagement or an independent audit. The source is the revised final 19-slide assessment presentation. The separate written report has not yet been reviewed. The reported findings have not been independently reproduced or revalidated. The original presentation is marked confidential; no source slides, screenshots, lab identifiers, flags, customer records, session credentials, payloads or step-by-step exploit instructions are included. Keep this repository private until permission to share derived assessment material is confirmed. All remediation and retesting activities described are recommendations, not completed fixes.
