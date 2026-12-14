# Scope and methodology

**Assessment period:** 21–24 August 2026

## Rules of engagement

The original presentation documents testing of an authorised TryHackMe e-commerce lab instance and its in-scope virtual hosts. Seven required vulnerability classes were assessed. Optional remote code execution and SQL injection were excluded from the core assessment. No external systems were tested, according to the presentation.

## Methodology

- Reconnaissance to establish the authorised application surface.
- Establish normal application behaviour before evaluating security controls.
- Manual request and response analysis using Burp Suite Community.
- Review observed outcomes against expected access-control, input-handling and server-side security boundaries.
- Classify findings, communicate potential business impact and propose corrective controls.

## Tools and references

Burp Suite Community, ffuf, Kali Linux and OpenVPN were used. The presentation also records use of a Python HTTP server for lab validation. Tool versions were not separately recorded.

The assessment was aligned to the OWASP Web Security Testing Guide and mapped to the OWASP Top 10 (2021) as required by the assignment. CWE identifiers are retained from the presentation in the findings summary. The mappings are historical assignment mappings rather than a claim about the latest OWASP edition.

## Evidence boundary

The portfolio summarises the assessment presentation (slides 3 and 18). Raw request data, target identifiers, technical exploitation instructions and original screenshots are excluded. The separate written report and underlying lab telemetry have not been independently reviewed.
