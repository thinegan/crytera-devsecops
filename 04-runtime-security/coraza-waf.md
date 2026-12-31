# Coraza Web Application Firewall (WAF)

![Coraza Firewall](../diagrams/coraza-waf-event.png)

Coraza provides web application firewall inspection for HTTP traffic handled by the Envoy Gateway layer.

It is used with the OWASP Core Rule Set (CRS) to detect common web application attack patterns.

## Objectives

- Inspect inbound HTTP requests.
- Detect suspicious request patterns.
- Apply OWASP CRS rules to incoming traffic.
- Provide an additional security layer in front of application workloads.
- Generate security-relevant events for investigation and monitoring.

## Architecture

Coraza is integrated with the Envoy Gateway ingress layer.

The request inspection flow is:

1. A request passes through the Cloudflare edge layer.
2. Envoy Gateway receives the request.
3. Coraza evaluates the request using the configured WAF policy and OWASP CRS rules.
4. The configured policy determines whether the request is allowed, detected, or blocked.
5. Gateway and WAF logs provide information for monitoring and investigation.

The actual inspection and enforcement behavior depends on the deployed Coraza integration and policy configuration.

## OWASP Core Rule Set

The OWASP Core Rule Set provides generic detection rules for common web application attack categories.

Examples include:

- SQL injection patterns.
- Cross-site scripting patterns.
- Local and remote file inclusion patterns.
- Protocol and request anomalies.
- Common malicious payload patterns.

CRS rules are detection mechanisms. They do not guarantee that every attack will be detected or prevented.

## Detection and Enforcement

WAF behavior depends on the configured operating mode and rule actions.

Before treating the WAF as an enforcement control, validate:

- Whether the policy is operating in detection or blocking mode.
- Which CRS rules are enabled.
- Whether selected rules are excluded or modified.
- Whether requests matching rules are actually blocked.
- Whether false positives are reviewed and handled appropriately.

A detection event should not be described as a blocked attack unless the corresponding enforcement result confirms it.

## Logging and Monitoring

WAF and gateway logs are important for understanding request inspection results.

Useful information includes:

- Request hostname and path.
- HTTP method and response status.
- Matched rule identifiers.
- Rule messages and severity.
- Client IP information.
- Whether the request was allowed or blocked.

Log parsing should preserve the relevant fields and avoid treating untrusted request content as trusted metadata.

Where logs are forwarded to CrowdSec or Datadog, validate that the expected fields are extracted correctly. Malformed or incomplete parsing can reduce the reliability of downstream detection and investigation.

## Tuning and Maintenance

WAF policies require ongoing maintenance.

Recommended activities:

- Keep Coraza and OWASP CRS updated.
- Review rule changes before upgrading.
- Test representative application requests.
- Investigate false positives.
- Use narrow exclusions with documented reasons.
- Avoid disabling broad rule categories to resolve isolated issues.
- Revalidate blocking behavior after policy changes.

WAF tuning should be performed carefully to avoid weakening protection for the entire application.

## Validation

A practical validation process should include:

1. Confirm that Coraza is loaded and integrated with the gateway.
2. Confirm the active OWASP CRS version and enabled rules.
3. Send controlled test requests in an approved test environment.
4. Verify that expected rules generate events.
5. Confirm whether the configured policy detects or blocks those requests.
6. Check that logs contain the expected rule and request metadata.
7. Verify that legitimate application traffic is not unnecessarily blocked.

## Implementation Status

Coraza with OWASP CRS is deployed in the gateway security environment. The active rule configuration, operating mode, exclusions, and end-to-end blocking behavior should be verified before claiming comprehensive WAF enforcement.
