# Dependency Scanning

## Overview

Dependency scanning is part of the Application Security controls used to identify known vulnerabilities in third-party packages used by the MailCamp application.

The current implementation uses **Composer Audit** to scan PHP dependencies against known security advisories. The audit uses the dependency versions recorded in `composer.lock`, ensuring that the scan evaluates the dependencies selected for the application rather than resolving a new set of package versions.

The scan is integrated into the Codefresh CI/CD pipeline and produces a JSON report that can also be exported to Datadog for security monitoring.

## Objectives

- Identify known security vulnerabilities in PHP application dependencies.
- Audit the exact dependency versions recorded in `composer.lock`.
- Generate a machine-readable JSON report.
- Fail the audit step when Composer reports vulnerabilities or encounters an execution error.
- Export dependency audit results to Datadog for centralised monitoring.
- Keep application dependency scanning separate from container image vulnerability scanning.

## Software Composition Analysis (SCA)

Software Composition Analysis (SCA) identifies security risks in third-party and open-source components used by an application.

MailCamp uses Composer for PHP dependency management. Composer Audit provides the current SCA capability by checking the dependencies recorded in `composer.lock` against known security advisories.

### Composer Audit

Composer Audit is executed using the Composer CLI.

The audit command is:

```bash
composer audit --locked --format=json > composer-audit.json
```

Command options:

| Option | Description |
|---|---|
| `audit` | Checks installed dependencies against known security advisories. |
| `--locked` | Audits the dependency versions recorded in `composer.lock`. |
| `--format=json` | Produces machine-readable JSON output. |

The generated report is named:

```text
composer-audit.json
```

The report is written into the MailCamp application directory:

```text
docker/mailcampdev/app-code/composer-audit.json
```

The exact application path depends on the configured `APP_NAME`.

### Audit exit-code handling

The Codefresh audit step captures the Composer Audit exit code and returns it after report generation.

This allows the pipeline to identify an unsuccessful audit instead of treating every completed command as a successful security check.

The audit step can therefore fail when Composer reports vulnerabilities or when the audit command encounters an execution error.

The JSON report is retained as the input for the Datadog export process.

## Codefresh CI/CD Integration

Composer Audit is integrated into the Codefresh pipeline as a dedicated security scanning step.

### Pipeline configuration

| Configuration | Value |
|---|---|
| Step name | `ComposerAudit` |
| Stage | `security scans` |
| Image | `composer:2` |
| Branch | `master` |
| Condition | `ENABLE_SECURITY_PIPE=true` |
| Audit command | `composer audit --locked --format=json` |
| Output | `composer-audit.json` |

The Composer Audit step is configured to run on the `master` branch when the security pipeline is enabled.

The relevant environment variable is:

```text
ENABLE_SECURITY_PIPE=true
```

The audit is performed against the locked PHP dependencies rather than allowing Composer to resolve different package versions during the scan.

### Pipeline execution flow

```text
Codefresh Pipeline
       |
       v
Security Scanning Stage
       |
       v
ComposerAudit
       |
       v
composer audit --locked --format=json
       |
       v
composer-audit.json
       |
       v
Capture Composer Audit Exit Code
       |
       v
Return Audit Result
       |
       v
Datadog Export Script
       |
       v
Datadog Security Monitoring
```

## Datadog Integration

Composer Audit results are also integrated with Datadog to provide centralised visibility of dependency security findings.

The Codefresh pipeline uses the following script:

```text
cf-pipelines/scripts/composer-audit-datadog.sh
```

The script processes the Composer Audit JSON report and exports the audit information to Datadog.

The report location used by the integration is:

```text
docker/mailcampdev/app-code/composer-audit.json
```

The path depends on the configured application directory.

### Datadog pipeline execution

The `DatadogLog` step runs on both the `main` and `master` branches.

This is separate from the Composer Audit step, which is configured for `master` only.

Because the Datadog export step can run when the Composer Audit step has not generated a report, the export script must handle a missing report appropriately. A missing report must not be interpreted as a successful, vulnerability-free audit.

### Monitoring purpose

The Datadog integration provides a central location for reviewing exported dependency audit information alongside the other application security monitoring data.

It complements the Codefresh pipeline result by making the audit output available for operational and security monitoring.

## Dependency Management Practices

The following practices apply to PHP dependency management and auditing:

1. **Maintain `composer.lock`**

   Commit `composer.lock` to the Git repository so that dependency versions remain consistent between development, CI/CD and deployment environments.

2. **Audit locked dependencies**

   Use `composer audit --locked` to check the versions recorded in the lock file.

3. **Review security advisories**

   Investigate reported vulnerabilities and determine whether the affected package requires an update or another appropriate remediation.

4. **Update dependencies carefully**

   Apply dependency updates through the normal development and testing workflow.

5. **Verify the audit result**

   Run Composer Audit again after dependency changes to confirm that the updated dependency set has been checked.

## Separation from Other Security Scanning

Dependency scanning is different from source-code analysis and container image scanning.

| Security control | Tool | Purpose |
|---|---|---|
| Software Composition Analysis (SCA) | Composer Audit | Identifies known vulnerabilities in PHP Composer dependencies. |
| Static Application Security Testing (SAST) | SonarQube | Analyses source code for code quality and security issues. |
| Static Application Security Testing (SAST) | Snyk Code | Identifies security vulnerabilities in application source code. |
| Container Security | Snyk Container | Scans container images for vulnerabilities in operating-system packages and application dependencies included in the image. |
| Dynamic Application Security Testing (DAST) | OWASP ZAP | Tests the running application for security vulnerabilities. |

Snyk Code and Snyk Container are separate security controls. Their presence in the security pipeline does not mean that Snyk Open Source dependency scanning is configured.

Composer Audit remains the documented PHP dependency-scanning implementation.

## Implementation Status

| Capability | Status |
|---|---|
| Composer dependency management | Implemented |
| Locked dependency auditing | Implemented |
| Composer Audit CLI integration | Implemented |
| JSON report generation | Implemented |
| Audit exit-code propagation | Implemented |
| Datadog export script | Integrated |
| Automated dependency remediation | Not implemented by this step |

## Scope and Limitations

The current Composer Audit implementation focuses on PHP dependencies managed through Composer.

It does not replace:

- SAST scanning of application source code.
- Container image vulnerability scanning.
- Dynamic testing of the running application.
- Manual review and remediation of reported vulnerabilities.

Composer Audit identifies known security advisories associated with the dependencies being audited. It does not guarantee that the application is free from security vulnerabilities.

Reported findings must still be reviewed and addressed through the application's dependency management and release process.
