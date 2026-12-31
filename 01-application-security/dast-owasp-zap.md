# Dynamic Application Security Testing with OWASP ZAP

![ZAP DAST](../diagrams/dast-zap-dashboard.png)

## Overview

OWASP ZAP is used to perform authenticated Dynamic Application Security Testing (DAST) against the deployed MailCamp staging application.

Unlike Static Application Security Testing (SAST), which examines source code, DAST tests the running application through HTTP requests and responses.

The ZAP scan runs after deployment, allowing it to assess the application in its deployed environment.

## Tooling

| Component | Configuration |
|---|---|
| Scanner | OWASP ZAP |
| Container image | `ghcr.io/zaproxy/zaproxy:stable` |
| Scan type | Authenticated DAST |
| Target | Deployed staging application |
| Automation | ZAP Automation Framework |
| Script | `mailcampdev/cf-pipelines/scripts/zap-dast.sh` |
| Pipeline | Codefresh |
| Reporting | Datadog |

## Codefresh Integration

The DAST scan is executed as a post-deployment pipeline step.

The pipeline uses the `ENABLE_DASTEST_PIPE` toggle to control execution.

The scan uses a dedicated shell script:

```text
mailcampdev/
└── cf-pipelines/
    └── scripts/
        └── zap-dast.sh
```

The script runs ZAP using its Automation Framework configuration.

The scanner is executed in the official ZAP container:

```text
ghcr.io/zaproxy/zaproxy:stable
```

## Authenticated Scanning

The scan is configured to authenticate to the staging application so that ZAP can access pages and functionality that require a logged-in session.

The authentication workflow includes:

1. Accessing the application's sign-in page.
2. Submitting the configured DAST test account credentials.
3. Establishing an authenticated session.
4. Verifying successful authentication.
5. Running the configured scan against the application.
6. Collecting scan findings and generating reports.

The test account credentials and authentication-related values are supplied through protected Codefresh variables.

They should not be committed to the repository or included in public documentation.

## Scan Configuration

The ZAP Automation Framework configuration defines the scan context and authentication workflow.

The configuration is responsible for:

- Defining the target application.
- Establishing the authenticated scan context.
- Configuring authentication.
- Verifying the authenticated session.
- Controlling which application paths are included or excluded.
- Running the configured active scan.
- Generating scan reports.

The logout endpoint should be excluded from automated crawling or scanning where appropriate to prevent the scanner from unintentionally terminating its own authenticated session.

## Reporting and Datadog

The pipeline includes a separate reporting step:

```text
zap-dast.sh
zap-datadog.sh
```

The ZAP scan generates findings and a scan summary. The reporting script exports the available results to Datadog.

The reporting integration uses:

| Datadog event | Purpose |
|---|---|
| `zap_finding` | Individual ZAP findings |
| `zap_scan_summary` | Scan-level summary |

The Datadog service is identified as:

```text
mailcampdev-DAST
```

The log source is:

```text
owasp-zap
```

The pipeline uses `codefresh` as the reporting host identifier.

## Pipeline Execution

The relevant post-deployment sequence is:

1. Deploy the application through the GitOps workflow.
2. Execute the configured wait step.
3. Run the OWASP ZAP authenticated DAST scan when `ENABLE_DASTEST_PIPE` is enabled.
4. Export ZAP findings and scan summary to Datadog.

The ZAP reporting step is controlled by the pipeline's DAST execution configuration.

**Important:** In the supplied Codefresh YAML, the rollback condition is tied to the k6 load-test result. ZAP findings are not shown as an automatic rollback trigger.

## Operational Considerations

- Use a dedicated DAST account rather than a personal account.
- Store credentials in protected CI/CD variables.
- Keep the scan target restricted to authorized environments.
- Review scan scope to avoid unintended testing of external services.
- Exclude logout and other session-disrupting paths where appropriate.
- Review findings before treating them as confirmed vulnerabilities.
- Distinguish genuine findings from false positives.
- Monitor scanner execution failures separately from security findings.
- Avoid exposing authentication tokens, cookies, or credentials in reports and logs.

## Limitations

Automated DAST is useful for identifying common web application security issues, but it does not replace manual security testing.

A successful scan does not prove that the application is free from vulnerabilities.

The results depend on authentication coverage, crawling, scan configuration, application behaviour, and the rules used by ZAP.

## Implementation Status

| Capability | Status |
|---|---|
| ZAP container execution | Implemented |
| Authenticated DAST workflow | Implemented |
| Automation Framework configuration | Integrated |
| Post-deployment execution | Implemented |
| Findings export to Datadog | Integrated |
| Automatic rollback on ZAP findings | Not configured in supplied pipeline |
| Independent manual penetration test | Not covered by this integration |