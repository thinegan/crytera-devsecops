# SonarQube – Static Application Security Testing (SAST)

![sonarqube dashboard](../diagrams/sonarqube-composer-dashboard.png)

## Overview

SonarQube is used to perform static source-code analysis as part of the Crytera application security process.

It analyzes application source code to identify potential vulnerabilities, security hotspots, code-quality issues, and maintainability problems.

SonarQube is integrated into the Codefresh CI/CD pipeline to automate source-code analysis during application delivery.

The implementation uses SonarQube Community Build and the SonarScanner CLI.

## Architecture

```mermaid
flowchart TD
    A["Application Repository"] --> B["Codefresh CI/CD"]
    B --> C["Security Scan Stage"]
    C --> D["SonarScanner CLI"]
    D --> E["SonarQube Server"]
    E --> F["Source Code Analysis"]
    F --> G["Quality Gate Evaluation"]
    G --> H["Codefresh Pipeline Result"]

    E --> I["SonarQube Findings"]
    I --> J["Datadog Export"]

    K["Composer Audit"] --> L["Composer Audit Results"]
    L --> M["Datadog Export"]

    J --> N["Datadog Logs"]
    M --> N

    N --> O["SonarQube MailCampaign Dashboard"]
    O --> P["Security Monitoring and Investigation"]
```

The architecture represents the integration between source-code analysis, dependency auditing, CI/CD execution, and centralized security observability.

Datadog provides additional visibility into security findings and scanning activity. It does not replace the original scanning platforms or their enforcement mechanisms.

## Technology Stack

| Component | Implementation |
|---|---|
| SAST platform | SonarQube Community Build |
| SonarQube version | 26.3.0.120487 |
| Scanner | SonarScanner CLI |
| Scanner image | `sonarsource/sonar-scanner-cli:12.3` |
| CI/CD platform | Codefresh |
| Project | `mailcampdev` |
| Pipeline branch filter | `master` |
| Quality profile | `Sonar way Crytera` |
| Quality gate | Enabled with pipeline waiting |
| Findings destination | Datadog |

The SonarQube server and authentication token are configured through Codefresh environment variables.

Sensitive server credentials and internal service endpoints are intentionally excluded from this documentation.

## Codefresh Pipeline Integration

SonarQube runs in the `security scans` stage of the Codefresh pipeline.

The scanner uses the official SonarScanner CLI container image.

### Pipeline Configuration

The following is a sanitized representation of the existing Codefresh configuration:

```yaml
sonarqube:
  title: "Sonar Code Scan (SAST)"
  type: freestyle
  image: "sonarsource/sonar-scanner-cli:12.3"

  environment:
    - SONAR_HOST_URL=${{SONAR_HOST_URL}}

  working_directory: "${{clone}}/docker/${{APP_NAME}}"

  cmd:
    - "-Dsonar.token=${{SONARQUBE_TOKEN}}"
    - "-Dsonar.qualitygate.wait=true"
    - "-Dsonar.qualitygate.timeout=300"

  when:
    branch:
      only:
        - master
    condition:
      all:
        enableDatadogLog: '"${{ENABLE_SECURITY_PIPE}}" == "true"'
```

The example uses generic names for the SonarQube server URL and token. In the actual pipeline, these are supplied through protected Codefresh variables.

### Execution Conditions

SonarQube execution is controlled by two conditions:

**Branch restriction**

The scan runs only for the `master` branch.

**Security pipeline toggle**

The scan runs when:

```text
ENABLE_SECURITY_PIPE=true
```

This allows security scanning to be enabled or disabled through the pipeline configuration.

### Quality Gate Enforcement

The scanner is configured with:

```text
-Dsonar.qualitygate.wait=true
-Dsonar.qualitygate.timeout=300
```

These settings instruct the scanner to wait for the SonarQube quality gate result.

The configured timeout is 300 seconds.

The intention is to make the SonarQube quality gate part of the CI/CD pipeline result rather than simply submitting an analysis and continuing without waiting.

## Analysis and Quality Profile

The SonarQube project uses the `Sonar way Crytera` quality profile.

The quality profile defines the active analysis rules used to evaluate the application source code.

The analysis can identify issues in areas such as:

- Security vulnerabilities.
- Security hotspots requiring manual review.
- Reliability and potential defects.
- Code maintainability.
- Coding standards and quality issues.

The exact rules and quality-gate conditions are managed in SonarQube.

This documentation does not assume that every detected issue automatically blocks deployment. Pipeline enforcement depends on the configured quality gate and scanner execution result.

## PHPUnit Coverage Integration

The existing Codefresh pipeline executes PHPUnit before the security scanning stage.

The PHPUnit step enables Xdebug coverage and generates:

```text
coverage.xml
```

This provides a coverage report that can potentially be consumed by SonarQube.

However, the supplied SonarQube pipeline configuration does not explicitly specify a PHP coverage report path.

Therefore, generating `coverage.xml` does not by itself establish that SonarQube imports the PHPUnit coverage data.

Coverage integration should be verified by checking the SonarQube analysis configuration and the resulting project coverage metrics.

## Datadog Integration

SonarQube findings are also exported to Datadog through a dedicated pipeline script.

The existing pipeline executes:

```bash
chmod +x cf-pipelines/scripts/sonarqube-datadog.sh

bash cf-pipelines/scripts/sonarqube-datadog.sh
```

The export runs in the security telemetry step after the security scanning stage.

The reporting workflow is:

```text
Codefresh
    |
    v
SonarQube Analysis
    |
    v
SonarQube Findings
    |
    v
sonarqube-datadog.sh
    |
    v
Datadog Logs Intake
```

The purpose of this integration is to make SonarQube findings available beyond individual CI/CD executions, supporting centralized security visibility and investigation.

Datadog reporting is separate from SonarQube quality-gate enforcement.

## Datadog Security Dashboard

Datadog provides a centralized dashboard for monitoring SonarQube analysis results and Composer dependency security audit activity.

The `SonarQube MailCampaign` dashboard consolidates security metrics, quality gate results, detected issues, Composer Security Audit findings, and recent scanning events.

This provides an operational view of application security without requiring users to access the SonarQube interface for every monitoring activity.

### Dashboard Overview

The dashboard contains the following monitoring components:

| Dashboard Widget | Purpose |
|---|---|
| Last Security Hotspot | Display the latest SonarQube security hotspot review rating |
| Last Quality Gate Check | Display the latest SonarQube quality gate result |
| Last Total Open Issues | Show the latest total open issue count |
| Composer (SCA) | Display the latest Composer dependency audit status |
| Last Issue/Bug Detected | Display detected issues, including severity, affected file, message, and creation date |
| Last Composer Security Audit | Display affected dependency versions, package names, project information, and scan timestamps |
| SonarQube Recent Logs Event | Display recent SonarQube and Composer Audit pipeline events |

### Dashboard Monitoring

The dashboard provides visibility into several aspects of application security.

**1. SonarQube Security Analysis**

The dashboard displays:

- Latest security hotspot review rating.
- Latest quality gate status.
- Total open issue count.
- Recently detected issues and their severity.
- Affected source files and issue descriptions.

**2. Composer Software Composition Analysis (SCA)**

The Composer monitoring section displays:

- Latest Composer dependency audit status.
- Affected dependency packages.
- Vulnerable or affected package version ranges.
- Project identification.
- Security audit execution timestamps.

**3. Security Pipeline Activity**

The recent logs section provides visibility into:

- SonarQube scanning events.
- Composer Audit execution events.
- Security scan completion activity.
- Historical security reporting events.

### Dashboard Status Example

The dashboard screenshot demonstrates the following reported states at the time it was captured:

| Metric | Displayed Result |
|---|---|
| Security hotspot review rating | A (≥ 80%) |
| Latest Quality Gate | PASSED |
| Total open issues | All Clear (0) |
| Composer dependency audit | All Clear (0) |

The issue and audit tables also provide additional detail beyond the summary widgets.

For example, the captured dashboard includes a previously detected MAJOR issue and Composer package audit records for `phpmailer/phpmailer`.

These are historical records shown in the dashboard and should not be interpreted as necessarily representing the current outstanding security status.

### Dashboard Data Integration

The dashboard uses security telemetry exported from the existing security scanning workflow.

The reporting architecture is:

```text
Codefresh CI/CD
      |
      +----------------------+
      |                      |
      v                      v
SonarQube Analysis      Composer Audit
      |                      |
      v                      v
SonarQube Findings      Audit Results
      |                      |
      +----------+-----------+
                 |
                 v
       Datadog Export Scripts
                 |
                 v
          Datadog Logs
                 |
                 v
       SonarQube MailCampaign
             Dashboard
                 |
                 v
       Security Monitoring
```

The Datadog dashboard complements the native SonarQube interface by providing centralized visibility into security analysis and dependency audit results.

Datadog reporting is separate from SonarQube quality-gate enforcement. The dashboard does not replace the original security scanning or vulnerability assessment processes.

### Operational Considerations

The dashboard should be used to:

- Monitor the latest SonarQube quality gate result.
- Track security hotspot review ratings.
- Identify newly detected source-code issues.
- Monitor Composer dependency audit results.
- Review historical security findings.
- Confirm that security scan events are being exported to Datadog.

A successful dashboard data export does not necessarily mean that all security findings have been remediated.

The underlying SonarQube and Composer Audit results remain the source of truth for their respective security assessments.

## Security and Operational Considerations

### Authentication

The SonarQube authentication token is supplied through a protected Codefresh variable.

The token should not be:

- Committed to source control.
- Printed in pipeline logs.
- Embedded in Docker images.
- Included in generated public documentation.

### Scanner Version Management

The pipeline currently uses:

```text
sonarsource/sonar-scanner-cli:12.3
```

Scanner and server compatibility should be reviewed when either component is upgraded.

For reproducible CI/CD execution, consider pinning the scanner image to an immutable digest.

### Quality Gate Governance

Quality-gate rules should be reviewed periodically to ensure they reflect the intended application security and code-quality requirements.

Changes to quality profiles and quality gates should be managed deliberately to avoid unexpected pipeline failures or weakened security enforcement.

### Coverage Verification

The PHPUnit coverage report should be explicitly configured and verified as a SonarQube analysis input if coverage reporting is required.

### Pipeline Failure Handling

The pipeline should be monitored for both:

- Analysis execution failures, such as authentication or server connectivity problems.
- Quality gate failures caused by the analysis result.

These are different failure conditions and should be distinguishable when investigating Codefresh executions.

### Datadog Monitoring

The Datadog dashboard should be monitored for:

- Missing or delayed security scan events.
- Unexpected changes in quality gate status.
- Newly detected source-code issues.
- Changes in Composer dependency audit results.
- Inconsistencies between scanner results and exported dashboard data.

Dashboard metrics should be interpreted alongside the underlying scan results and their execution timestamps.

## Current Implementation Summary

| Capability | Status |
|---|---|
| SonarQube server | Implemented |
| Codefresh scanner integration | Implemented |
| Source-code analysis | Implemented |
| Quality gate waiting | Configured |
| Quality gate timeout | Configured at 300 seconds |
| Protected authentication token | Configured through Codefresh variables |
| Datadog reporting | Integrated through export script |
| SonarQube MailCampaign dashboard | Implemented |
| Security hotspot monitoring | Dashboard configured |
| Quality gate monitoring | Dashboard configured |
| Open issue monitoring | Dashboard configured |
| Composer SCA monitoring | Dashboard configured |
| Historical issue reporting | Dashboard configured |
| Recent security scan events | Dashboard configured |
| PHPUnit coverage generation | Implemented |
| SonarQube PHPUnit coverage import | Not confirmed from the supplied pipeline YAML |

## Future Improvements

Potential improvements to consider:

1. Verify that PHPUnit coverage is imported into SonarQube.
2. Review quality-gate conditions and document the enforced thresholds.
3. Confirm that the intended source directories and exclusions are configured.
4. Pin the scanner image by digest for reproducible execution.
5. Review whether the current `master`-only scan trigger matches the desired branch protection policy.
6. Validate that Datadog exports the expected SonarQube findings and analysis metadata.
7. Review dashboard queries and monitors to ensure security findings and scan events are reported consistently.
8. Consider alerting on quality gate failures and newly detected high-severity issues.

---

**Security Domain:** Application Security

**Control:** Static Application Security Testing (SAST)

**Platform:** SonarQube Community Build

**CI/CD Integration:** Codefresh

**Security Observability:** Datadog
