# Business impact and control matrix

Management-oriented analysis derived from the revised final assessment presentation (slides 4–17). These are simulated lab findings and proposed security controls, not independently validated production risks.

![Vulnerability severity distribution](Severity-Distribution.svg)

## Risk and control priorities

| Finding | Reported severity | Potential business impact | Recommended control | Proposed retest outcome |
| --- | --- | --- | --- | --- |
| IDOR | High | Cross-customer disclosure of address and transaction information | Server-side object ownership checks | Only authorised object access succeeds |
| LFI / path traversal | High | Disclosure of server-side files | Approved file references and enforced path boundaries | Retrieval remains within approved resources |
| SSRF | High | Exposure of internal service information | Approved backend destinations and restricted egress | Unapproved destinations are blocked |
| XXE | High | Disclosure of local information through unsafe XML processing | Harden XML and document parsers; disable unnecessary external entities | Prohibited external resolution and local disclosure are prevented |
| XSS | Medium | Manipulation of trusted page content and session-related risk | Contextual output encoding and CSP as defence-in-depth | Untrusted content is rendered safely |
| CSRF | Medium | Unintended changes to account information | Server-side anti-CSRF validation | Invalid state-changing requests are rejected |
| Open redirect | Medium | Loss of trust in application links and phishing risk | Approved redirect destinations | Unapproved redirects are rejected |

## Management interpretation

The primary risk theme is failure to enforce customer and server-side trust boundaries. The assessment prioritises four High classes because they expose data or internal resources. The Medium classes also warrant remediation. No numerical likelihood or financial loss estimates are assigned because the presentation does not establish them.

![Proposed remediation roadmap](Remediation-Roadmap.svg)

## Retesting and residual risk

The proposed acceptance criteria describe desired control outcomes, not completed fixes. All seven classes remain pending remediation verification. The original presentation proposes zero remaining High findings as a release objective, subject to focused retesting. Any residual risk should be documented and reviewed by authorised stakeholders.

The diagrams are newly created analytical summaries, not original assessment evidence. No confidential slides, customer data, lab answers, exploit payloads or raw telemetry are reproduced. The separate written report remains outstanding.
