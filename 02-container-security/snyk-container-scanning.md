# Snyk Container Scanning

![Snyk Container](../diagrams/snyk-security-dashboard.png)

## Overview

Snyk Container is integrated into the MailCamp Codefresh CI/CD pipeline to identify known vulnerabilities in the PHP and Nginx Docker images.

The scans are performed against the built container images after they are pushed to the private container registry and before the GitOps deployment workflow.

Both images are scanned independently using separate Snyk policy files.

The objective is to identify vulnerabilities in container image components, including operating system packages and other installed components, before the images are promoted through the application delivery process.

## Scanning Scope

The current implementation covers two MailCamp container images.

| Image | Responsibility | Snyk policy |
|---|---|---|
| `thinegan/php-mailcampdev` | PHP application runtime | `.snyk-php` |
| `thinegan/nginx-mailcampdev` | Nginx web server | `.snyk-nginx` |

The scans focus on vulnerabilities in the container images, including operating system packages and other image components.

The configured `--exclude-app-vulns` option excludes application dependency vulnerabilities from these container scans.

PHP application dependency auditing is handled separately by Composer Audit under Application Security.

This separation provides distinct coverage for application dependencies and the container image itself.

## Codefresh Integration

The container scanning workflow is part of the Codefresh security scanning stage.

The workflow performs image builds, registry publishing, vulnerability testing, monitoring submission, and reporting.

### Execution sequence

1. Build the PHP Docker image.
2. Build the Nginx Docker image.
3. Push both images to the private container registry.
4. Execute the PHP and Nginx Snyk Container scans in parallel.
5. Submit image monitoring information to Snyk.
6. Export available scan results to Datadog.
7. Continue through the configured release workflow.

### Pipeline overview

```text
                 Codefresh CI/CD
                        |
                        v
                Build Docker Images
                        |
             +----------+----------+
             |                     |
             v                     v
          PHP Image            Nginx Image
             |                     |
             v                     v
        Private Registry      Private Registry
             |                     |
             v                     v
       Snyk Container        Snyk Container
           Test                  Test
             |                     |
             v                     v
       Snyk Container        Snyk Container
          Monitor               Monitor
             |                     |
             +----------+----------+
                        |
                        v
                Datadog Reporting
                        |
                        v
                Release Workflow
```

The Snyk container scan steps use:

```yaml
fail_fast: false
```

This allows the parallel scan steps to run without immediately stopping the other scan when one fails.

It does not mean that all findings are automatically ignored or that the overall pipeline must succeed.

The final pipeline result depends on the scan command exit handling and the Codefresh stage and pipeline conditions.

## Scan Configuration

The pipeline uses the Snyk CLI container image:

```text
snyk/snyk:docker
```

The scans use the following configuration:

| Setting | Value |
|---|---|
| Scanner | Snyk Container CLI |
| Severity threshold | `high` |
| PHP policy | `.snyk-php` |
| Nginx policy | `.snyk-nginx` |
| Application vulnerabilities | Excluded |
| Dockerfile context | Supplied to the scan |
| Execution | Parallel PHP and Nginx scans |
| Monitoring | Snyk Container Monitor |
| Pipeline execution | `fail_fast: false` |

### Representative command structure

The following illustrates the relevant scan options. It is a sanitised example, not a verbatim copy of the pipeline command.

**PHP image:**

```bash
snyk container test IMAGE_REFERENCE \
  --severity-threshold=high \
  --exclude-app-vulns \
  --policy-path=.snyk-php \
  --file=php/Dockerfile
```

**Nginx image:**

```bash
snyk container test IMAGE_REFERENCE \
  --severity-threshold=high \
  --exclude-app-vulns \
  --policy-path=.snyk-nginx \
  --file=nginx/Dockerfile
```

The image references and Dockerfile paths must correspond to the actual image build configuration.

The `--file` option supplies Dockerfile context to the scanner. It does not replace scanning the built image.

The actual pipeline also runs Snyk Container Monitor to submit image monitoring information.

## Snyk Container Test and Monitor

The pipeline uses two Snyk Container capabilities.

### Snyk Container Test

Snyk Container Test checks the specified container image for known vulnerabilities.

It provides vulnerability scan results during CI/CD execution.

The scan evaluates the image and applies the configured severity threshold and image-specific policy.

Its purpose is to identify vulnerabilities before the image proceeds through the deployment workflow.

### Snyk Container Monitor

Snyk Container Monitor submits image information to Snyk for ongoing monitoring.

This allows the project to track vulnerability information beyond the initial CI/CD scan.

Monitoring complements the pipeline test by providing visibility into changes in vulnerability information after an image has been submitted.

The monitoring submission should not be interpreted as a replacement for the container test or as proof that an image is free of vulnerabilities.

## Severity Threshold

The current pipeline configures:

```text
--severity-threshold=high
```

This sets the minimum severity level for vulnerabilities reported by the scan.

It should not be interpreted as evidence that lower-severity vulnerabilities do not exist.

Lower-severity issues may still be relevant and should be reviewed according to the project's risk and remediation process.

The configured threshold is a scanning policy setting, not a guarantee that every vulnerability is automatically remediated or that deployment is blocked.

## Policy Management

Separate policy files are maintained for the two images:

```text
.snyk-php
.snyk-nginx
```

These files allow image-specific vulnerability policy configuration.

Policy exceptions should be:

- Justified by an identifiable technical reason.
- Reviewed before being introduced.
- Limited to the affected vulnerability or dependency.
- Revisited when a patched version becomes available.
- Removed when the exception is no longer necessary.

Avoid broad or permanent exclusions that hide unresolved vulnerabilities.

Policy files should be maintained under version control so changes can be reviewed and tracked alongside the application code.

## Reporting and Datadog

The Codefresh pipeline includes a Datadog reporting step for Snyk scan information.

The relevant reporting script is:

```text
snyk-datadog.sh
```

The reporting workflow provides centralised visibility into available container scan information alongside other application security telemetry.

### Reporting considerations

The reporting process should distinguish between:

- Successful scans without findings at the configured threshold.
- Successful scans with vulnerability findings.
- Scanner execution failures.
- Missing or incomplete scan reports.

A missing report must not be treated as a successful clean scan.

Reporting should preserve the distinction between an actual scan result and a scanner or pipeline execution failure.

Datadog reporting complements Snyk's vulnerability information. It does not replace the original Snyk scan results.

## Pipeline Behaviour

The supplied pipeline captures scan information for both PHP and Nginx and runs the scan steps with:

```yaml
fail_fast: false
```

This setting allows parallel scan execution to continue when an individual step fails.

The exact effect of a vulnerability finding on the final release depends on:

- The Snyk command exit code.
- How the pipeline captures and handles the exit code.
- The Codefresh stage configuration.
- The overall pipeline conditions.
- The release workflow's dependency on the security stage.

Do not assume that every finding automatically blocks deployment without verifying the effective exit-code handling.

Likewise, `fail_fast: false` should not be interpreted as disabling vulnerability enforcement.

## Vulnerability Remediation

When Snyk identifies a vulnerability, the affected image should be reviewed and remediated through the normal application delivery process.

Recommended remediation workflow:

1. Identify the affected image and package.
2. Review the vulnerability details and severity.
3. Determine whether an updated package or base image is available.
4. Update the relevant Dockerfile or dependency source.
5. Rebuild the affected container image.
6. Push the updated image to the private registry.
7. Run Snyk Container Test again.
8. Review the updated scan results.
9. Confirm the image is suitable for deployment.

PHP and Nginx images should be remediated independently when the vulnerability affects only one image.

## Operational Considerations

The following practices should be maintained as part of container vulnerability management:

- Rebuild images after applying relevant security updates.
- Review vulnerabilities in base image operating system packages.
- Keep PHP and Nginx policies separate.
- Review policy exceptions periodically.
- Monitor image findings in Snyk after publication.
- Keep scanner credentials in protected Codefresh variables.
- Avoid exposing registry credentials or secret values in build logs.
- Review Snyk subscription quotas when planning scan frequency.
- Retain sufficient scan information for troubleshooting and security review.
- Verify the actual deployment enforcement behaviour of the security stage.

## Implementation Status

| Capability | Status |
|---|---|
| Snyk Container CLI in Codefresh | Implemented |
| PHP image scanning | Implemented |
| Nginx image scanning | Implemented |
| Parallel image scanning | Implemented |
| Snyk Container Monitor | Configured |
| High severity threshold | Configured |
| Separate image policies | Configured |
| Application dependency exclusion | Configured |
| Datadog reporting | Integrated |
| Automated image signing | Not documented as implemented |
| SBOM generation | Documented separately |
| Image signature verification | Not documented as implemented |

## Related Documentation

- [Container Security](README.md)
- [Docker Image Security](docker-image-security.md)
- [Container Hardening](container-hardening.md)
- [SBOM](sbom.md)
- [Application Dependency Scanning](../01-application-security/dependency-scanning.md)

## Security Principle

Container scanning should be performed against the actual image that will be deployed.

Scanning the built image helps identify vulnerabilities introduced by base images and installed packages, rather than relying only on source-code or dependency-level checks.

Snyk Container scanning is one component of the MailCamp container security controls and should work alongside secure image construction, dependency auditing, image integrity measures, and Kubernetes runtime security.
