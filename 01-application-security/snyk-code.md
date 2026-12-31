# Snyk Code – Static Application Security Testing (SAST)

![Snyk SAST](../diagrams/snyk-sast-dashboard.png)

## Overview

Snyk Code is used to perform static application security testing (SAST) against the MailCamp application source code.

It analyzes application code to identify potential security vulnerabilities without executing the application.

Snyk Code is integrated into the Codefresh CI/CD pipeline and runs alongside SonarQube as part of the application security scanning process.

The implementation focuses on identifying high-severity security issues, generating machine-readable scan reports, and exporting findings to Datadog.

## Architecture

```mermaid
flowchart TD
    A["MailCamp Source Repository"] --> B["Codefresh CI/CD"]
    B --> C["Security Scanning Stage"]
    C --> D["Snyk Code CLI"]
    D --> E["Application Source Code"]
    E --> F["Static Security Analysis"]
    F --> G["JSON Scan Report"]
    F --> H["Snyk Platform Report"]
    G --> I["Datadog Export Script"]
    I --> J["Datadog Security Logs"]
```

## Technology Stack

| Component | Implementation |
|---|---|
| SAST platform | Snyk Code |
| CLI image | `snyk/snyk:docker` |
| CI/CD platform | Codefresh |
| Application | MailCamp |
| Snyk project name | `mailcampdev-code` |
| Organization | Configured through Codefresh variable |
| Severity threshold | High |
| Scan target | `app-code` |
| Scan report | `snyk-code.json` |
| Status file | `snyk-code.exit` |
| Findings destination | Datadog |

The Snyk authentication token and organization identifier are supplied through protected Codefresh environment variables.

## Codefresh Pipeline Integration

Snyk Code runs inside the `SnykSecurityScans` parallel step group.

The scan is configured to execute on the `main` and `master` branches when the security pipeline is enabled.

### Execution Conditions

**Branch restrictions**

```yaml
when:
  branch:
    only:
      - main
      - master
```

**Security pipeline toggle**

```text
ENABLE_SECURITY_PIPE=true
```

This allows the security scanning workflow to be controlled through a Codefresh pipeline variable.

### Authentication

The pipeline authenticates using the Snyk API token:

```bash
snyk auth "$SNYK_TOKEN"
```

The token is injected through the Codefresh environment:

```yaml
environment:
  - SNYK_TOKEN=${{SNYK_AUTH_TOKEN}}
  - SNYK_ORG=${{SNYK_ORG_NAME}}
  - SNYK_API_ENDPOINT=https://api.snyk.io/
```

Credentials are not stored in the application repository.

## Snyk Code Scan

The existing pipeline executes the following command:

```bash
snyk code test app-code \
  --org="$SNYK_ORG" \
  --project-name="mailcampdev-code" \
  --severity-threshold=high \
  --report \
  --json-file-output="$SAST_FILE"
```

The command performs the following operations:

1. Analyzes the application source code under `app-code`.
2. Uses the configured Snyk organization.
3. Associates the scan with the `mailcampdev-code` project.
4. Applies a High severity threshold.
5. Submits a report to the Snyk platform using `--report`.
6. Generates a local JSON scan report.

The report is written to the repository root:

```text
snyk-code.json
```

The scan exit status is stored separately:

```text
snyk-code.exit
```

## Scan Result Handling

The pipeline distinguishes between vulnerability findings and execution failures.

The existing implementation captures the scanner exit code:

```bash
snyk code test app-code \
  --org="$SNYK_ORG" \
  --project-name="$SAST_PROJECT" \
  --severity-threshold=high \
  --report \
  --json-file-output="$SAST_FILE"

SAST_EXIT_CODE=$?
```

The result is handled as follows:

| Exit code | Meaning | Pipeline handling |
|---|---|---|
| `0` | No findings at the configured threshold | Report generated and processing continues |
| `1` | Vulnerability findings at the configured threshold | Finding status recorded; telemetry export continues |
| Greater than `1` | Scanner execution error | Step fails |

When no findings are detected and the expected report is missing or empty, the script generates an empty report with a SARIF-shaped structure.

The report is then checked before continuing.

### Important: Reporting versus Enforcement

The current pipeline intentionally allows the Snyk Code step to complete successfully when the scanner returns exit code `1`.

This is done so the Datadog export process can execute.

Therefore:

- High-severity findings are recorded.
- Scan results are exported for visibility.
- Findings do not automatically fail the Snyk Code step.
- Scanner execution errors still cause the step to fail.

This is a reporting-oriented implementation rather than a strict vulnerability-blocking gate.

## Datadog Integration

Snyk Code findings are exported through the dedicated pipeline script:

```bash
bash cf-pipelines/scripts/snyk-sast-datadog.sh
```

The reporting step receives the report location:

```yaml
environment:
  - SAST_FILE=snyk-code.json
```

The integration follows this flow:

```text
Snyk Code Scan
      |
      v
snyk-code.json
      |
      v
snyk-sast-datadog.sh
      |
      v
Datadog Logs Intake
      |
      v
Security Findings and Monitoring
```

The purpose is to centralize security findings and make them available for investigation beyond the Codefresh execution.

## Operational Considerations

### Snyk Usage and Scan Quota

Snyk usage is subject to the organization's subscription and scan allowance.

The current implementation is designed around a limited Snyk scanning allocation. Scan frequency and project scope should therefore be managed deliberately.

The Snyk Code project is maintained as:

```text
mailcampdev-code
```

### Report Validation

The pipeline verifies that the generated report exists and is not empty.

The reporting script should also handle missing or invalid reports gracefully and distinguish a genuine empty result from a scanner execution failure.

### Branch Coverage

The scan runs on `main` and `master`.

The branch policy should be reviewed to ensure that the intended development and release branches receive the required security checks.

### Finding Management

High-severity findings should be reviewed and tracked through remediation.

A successful Datadog export is not evidence that the underlying vulnerability has been fixed.

## Current Implementation Summary

| Capability | Status |
|---|---|
| Snyk authentication | Implemented |
| Snyk Code CLI integration | Implemented |
| Application source-code scanning | Implemented |
| High severity threshold | Configured |
| Snyk platform reporting | Configured using `--report` |
| Local JSON report | Implemented |
| Scan exit-code handling | Implemented |
| Datadog findings export | Integrated through script |
| Automatic blocking on high findings | Not enforced by current script |

## Future Improvements

1. Review Snyk Code findings and establish a vulnerability remediation process.
2. Consider a separate enforcement policy for critical or high-severity findings.
3. Verify the generated report format and the Datadog parser.
4. Ensure missing reports are distinguished from empty reports.
5. Review scan frequency against the available Snyk quota.
6. Align branch filters with the organization's source-control protection policy.

---

**Security Domain:** Application Security

**Control:** Static Application Security Testing (SAST)

**Platform:** Snyk Code

**CI/CD Integration:** Codefresh

**Security Observability:** Datadog