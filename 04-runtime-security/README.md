# Runtime Security

This section documents the runtime security controls used to protect the MailCamp application and its supporting infrastructure while services are running.

The focus is on edge protection, ingress traffic inspection, threat detection, container and Kubernetes runtime visibility, and security event monitoring.

## Scope

| Area | Technology | Purpose |
|---|---|---|
| Edge security | Cloudflare | DNS, proxy, traffic filtering, and edge protection |
| Gateway security | Envoy Gateway | Kubernetes ingress and HTTP traffic management |
| Web application firewall | Coraza | HTTP request inspection using OWASP Core Rule Set (CRS) |
| Threat detection | CrowdSec | Detection of suspicious activity from application and gateway logs |
| Security monitoring | Datadog | Centralized log collection, observability, and security event visibility |

## Runtime Security Architecture

The runtime security approach uses multiple layers:

1. **Edge protection** – Cloudflare provides the external entry point and edge-level traffic controls.
2. **Gateway protection** – Envoy Gateway manages inbound application traffic into Kubernetes.
3. **Request inspection** – Coraza and OWASP CRS provide web application firewall inspection at the gateway.
4. **Threat detection** – CrowdSec is used to analyze security-relevant logs and identify suspicious behavior.
5. **Monitoring and investigation** – Datadog provides centralized visibility into application, infrastructure, and security-related events.

These controls serve different purposes. A WAF evaluates HTTP requests, threat detection analyzes observed activity, and monitoring supports investigation and operational response.

## Security Controls

### Cloudflare Edge Security

Cloudflare is used as the external edge layer for the application.

Relevant controls include:

- DNS and proxy services.
- Edge traffic filtering and security rules.
- IP-based access controls where appropriate.
- Protection of the origin infrastructure from direct exposure.
- Automated maintenance of an allowlisted home IP address.

The exact rules and enforcement behavior should be reviewed against the active Cloudflare zone configuration.

See [Cloudflare Edge Security](cloudflare-edge-security.md).

### Envoy Gateway and WAF

Envoy Gateway provides the Kubernetes ingress layer. Coraza is used for HTTP request inspection with the OWASP Core Rule Set.

The intended security objectives include:

- Inspecting inbound HTTP requests.
- Detecting common web attack patterns.
- Applying WAF rules at the gateway.
- Centralizing ingress traffic handling.

WAF detection and blocking behavior depends on the deployed policy and rule configuration. Detection should not be described as prevention unless the relevant enforcement mode has been verified.

See [Gateway and WAF Security](gateway-waf.md).

### CrowdSec Threat Detection

CrowdSec is used as a threat-detection component, with log acquisition and parsing feeding its detection engine.

Its intended role is to:

- Analyze gateway and application activity.
- Identify suspicious request patterns.
- Apply detection scenarios to observed events.
- Support decisions about malicious source IPs.

Log parsing, scenario coverage, decision propagation, and enforcement should be validated independently. A successfully running CrowdSec service alone does not prove that all traffic sources are being detected or blocked.

See [CrowdSec Runtime Detection](crowdsec.md).

### Runtime Monitoring

Datadog provides centralized observability for application and infrastructure operations.

Security-relevant telemetry can support:

- Investigation of HTTP response patterns.
- Identification of repeated client errors and suspicious requests.
- Correlation of application and gateway events.
- Monitoring of security scan results and findings.
- Operational troubleshooting and incident investigation.

Log ingestion does not automatically mean that security detection rules, alerting, or automated response are configured. Those capabilities should be documented separately when verified.

See [Runtime Monitoring](runtime-monitoring.md).

## Operational Considerations

Runtime security controls require ongoing maintenance:

- Keep gateway, WAF, and detection components updated.
- Review WAF rules and false positives before changing enforcement policies.
- Validate that relevant logs are collected and parsed correctly.
- Monitor whether threat-detection decisions reach the intended enforcement component.
- Review security events and investigate unusual traffic patterns.
- Test security controls after configuration or application changes.
- Ensure that credentials, tokens, and sensitive request data are not exposed in logs.

## Implementation Status

This documentation distinguishes deployed components from controls that still require validation.

| Component | Status |
|---|---|
| Cloudflare edge protection | In use; individual rules require configuration review |
| Envoy Gateway | Deployed |
| Coraza with OWASP CRS | Deployed; enforcement behavior requires policy validation |
| CrowdSec | Deployed; log parsing and enforcement integration require validation |
| Datadog monitoring | In use; security alerting coverage requires validation |

## Related Documentation

- [Application Security](../application-security/README.md)
- [Container Security](../container-security/README.md)
- [Infrastructure Security](../infrastructure-security/README.md)
