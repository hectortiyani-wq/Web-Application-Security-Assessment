# Remediation roadmap and retest objectives

The original presentation recommends prioritising High findings first, followed by regression testing and longer-term secure development improvements. The time horizons below are proposed implementation targets, not completed actions.

## Remediation roadmap

| Horizon | Priority | Recommended controls |
| --- | --- | --- |
| Immediate: 0–7 days | High findings | Enforce object ownership checks; constrain file access; disable unsafe XML features; restrict backend destinations and egress |
| Short term: within 30 days | Medium findings and regression | Apply contextual output encoding; validate anti-CSRF tokens server-side; restrict redirect destinations; retest all seven classes |
| Strategic: within 90 days | Prevention | Centralise authorisation; strengthen secure coding and code review; introduce SAST and DAST in CI/CD; schedule security retesting |

## Proposed acceptance criteria

| Finding | Defensive retest objective |
| --- | --- |
| IDOR | Authorised users can access their own objects only; unauthorised object access is denied |
| LFI / path traversal | File retrieval stays within approved resources and intended boundaries |
| SSRF | Server requests are restricted to approved destinations; unauthorised outbound access is blocked |
| XXE | XML and document parsers do not resolve prohibited external entities or disclose local data |
| XSS | Untrusted data is rendered safely in all relevant contexts |
| CSRF | State-changing requests require valid server-side protections |
| Open redirect | Unapproved redirect destinations are rejected |

These acceptance criteria are derived defensive objectives, not evidence of a completed retest.

## Release recommendation

The original presentation assesses the lab application's overall posture as High risk and proposes a release gate of zero remaining High findings after remediation and retesting. A focused retest of all seven classes should precede any release decision. Record residual risks and obtain appropriate approval.

Source: revised final assessment presentation, slides 16–17. No fixes have been verified or implemented as part of this portfolio summary.
