# CrowdSec Runtime Threat Detection

![CrowdSec Threat](../diagrams/crowdsec-security-events.png)

CrowdSec is used as a runtime threat-detection component to analyze security-relevant logs and identify suspicious activity.

It complements Cloudflare, Envoy Gateway, and Coraza by analyzing observed traffic and applying detection scenarios to collected events.

## Objectives

- Analyze gateway and application security logs.
- Identify suspicious request patterns.
- Detect repeated malicious activity.
- Generate security decisions based on configured scenarios.
- Support response actions through integrated enforcement components.

## Architecture

The intended processing flow is:

1. Envoy Gateway and other configured sources produce logs.
2. CrowdSec acquires the relevant log streams.
3. Parsers extract structured information from log entries.
4. CrowdSec scenarios evaluate events against detection criteria.
5. Detection decisions are generated for matching activity.
6. Configured remediation components can consume those decisions.

The CrowdSec Local API (LAPI) provides the central interface for decisions and related operations.

The presence of LAPI does not by itself establish that every log source is connected or that decisions are enforced at the gateway.

## Log Acquisition and Parsing

Reliable log acquisition and parsing are essential for accurate detection.

The parser must correctly extract relevant information, including:

- Source IP address.
- Request method and path.
- HTTP response status.
- Timestamp.
- Relevant gateway metadata.

Incorrect parsing can result in missing events, incorrect source attribution, or failed scenario evaluation.

For Envoy access logs, the parser must match the actual log format. Changes to structured log fields or JSON escaping should be validated against real log samples.

## Detection Scenarios

CrowdSec scenarios evaluate parsed events to identify suspicious behavior.

Potential detection categories include:

- Repeated HTTP probing.
- Suspicious access patterns.
- Repeated requests to non-existent resources.
- Known malicious request patterns.
- Excessive or abusive request activity.

Actual detection coverage depends on the enabled scenarios, their thresholds, and the quality of the acquired logs.

Do not assume that every HTTP 404 or 403 response is malicious. Detection should consider request patterns and scenario criteria rather than individual response codes alone.

## Remediation and Enforcement

CrowdSec decisions can be consumed by compatible remediation components to apply enforcement actions.

Before claiming automated blocking, validate:

- The relevant remediation component is deployed.
- It can communicate with CrowdSec LAPI.
- Decisions are retrieved successfully.
- The gateway applies the intended action.
- Decision expiration and removal are handled correctly.

Detection and enforcement are separate capabilities. A detected event does not necessarily mean the source IP has been blocked.

## Monitoring and Troubleshooting

Monitor the following areas:

- Log acquisition health.
- Parser errors and unparsed events.
- Scenario activity.
- Decision creation and expiration.
- LAPI availability.
- Remediation component connectivity.
- Gateway enforcement results.

When troubleshooting parsing problems, compare the original gateway log entry with the parser's extracted fields. This helps identify JSON escaping, field extraction, and metadata mapping issues.

## Operational Considerations

- Keep CrowdSec and its collections updated.
- Review parser changes when gateway log formats change.
- Test scenarios against representative log samples.
- Avoid overly aggressive thresholds that could create false positives.
- Review decisions before relying on them for automated blocking.
- Protect LAPI credentials and access.
- Monitor acquisition and remediation health.

## Implementation Status

CrowdSec and its LAPI are part of the runtime security environment. Gateway log acquisition and parsing are being integrated and validated.

End-to-end detection and automated enforcement should be treated as requiring validation until successful parsing, scenario evaluation, decision retrieval, and gateway remediation have all been confirmed.
