# Datadog Runtime Monitoring

Datadog provides centralized observability for application and infrastructure operations. It is also used to collect and monitor security-related telemetry produced by the CI/CD security pipeline and runtime environment.

The objective is to provide operational visibility and support investigation of security-relevant events.

## Objectives

- Centralize application and infrastructure logs.
- Monitor Kubernetes workloads and supporting services.
- Collect security scan findings and summaries.
- Support troubleshooting and incident investigation.
- Correlate application and gateway activity with security events.

## Monitoring Scope

| Area | Monitoring purpose |
|---|---|
| Application | Application logs and runtime behavior |
| Kubernetes | Workload and infrastructure health |
| Ingress gateway | HTTP traffic and gateway errors |
| Security scans | Findings and scan summaries |
| CrowdSec | Security-related events where log integration is configured |

The actual coverage depends on the configured Datadog Agent, log collection settings, integrations, and pipeline exporters.

## Security Scan Telemetry

MailCamp's CI/CD security pipeline exports scan results to Datadog.

The documented integrations include:

| Scanner | Export script / source | Purpose |
|---|---|---|
| Snyk Container | `snyk-datadog.sh` | Container scan telemetry |
| Snyk Code | `snyk-sast-datadog.sh` | Static analysis findings |
| SonarQube | `sonarqube-datadog.sh` | Code analysis and quality results |
| Composer Audit | `composer-audit-datadog.sh` | Dependency vulnerability results |
| OWASP ZAP | `zap-datadog.sh` | DAST findings and scan summaries |

These exporters provide a centralized view of security scan outcomes.

A missing report must not be interpreted as a clean scan. Exporters should distinguish between:

- Successful scan with no findings.
- Successful scan with findings.
- Scanner execution failure.
- Missing or invalid report.

## OWASP ZAP Telemetry

The authenticated OWASP ZAP DAST pipeline exports findings and scan summaries to Datadog.

The documented event types include:

- `zap_finding`
- `zap_scan_summary`

The DAST service is identified as `mailcampdev-DAST`, with source `owasp-zap`.

This telemetry supports tracking scan results and reviewing findings over time. It does not imply that Datadog automatically remediates vulnerabilities or triggers application rollback.

## Runtime Logs and Infrastructure Monitoring

Datadog is also used for application and infrastructure observability.

Useful monitoring areas include:

- Application errors and request behavior.
- Kubernetes workload health.
- Gateway access and error logs.
- Resource utilization.
- Security-related log events.
- Integration health and log ingestion failures.

For security investigations, retain useful request metadata while avoiding unnecessary collection of passwords, tokens, session identifiers, and other sensitive values.

## Dashboards and Alerting

Dashboards and monitors can help operators identify abnormal behavior and operational failures.

Recommended monitoring areas include:

- Increased HTTP 4xx and 5xx response rates.
- Unusual request volume.
- Gateway and upstream service errors.
- Kubernetes workload restarts and availability.
- Security scan failures.
- New high-severity security findings.
- CrowdSec acquisition, parsing, and remediation failures.

These are recommended monitoring areas. Individual dashboards, monitors, alert thresholds, and notification routes should only be described as implemented after verifying their configuration.

## Operational Considerations

- Protect Datadog API and ingestion keys.
- Avoid sending secrets or sensitive user data in logs.
- Use consistent service, source, and environment tags.
- Monitor exporter failures and missing reports.
- Retain enough context to investigate security events.
- Review alert thresholds to reduce noise.
- Verify that important logs are actually being ingested and indexed.

## Implementation Status

Datadog is used for application and infrastructure monitoring and for receiving security scan telemetry from the CI/CD pipeline.

The documented scan exporters cover Snyk Container, Snyk Code, SonarQube, Composer Audit, and OWASP ZAP.

The completeness of runtime security dashboards, alerting, CrowdSec event ingestion, and automated response should be validated independently.
