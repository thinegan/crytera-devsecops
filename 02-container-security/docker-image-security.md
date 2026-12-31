# Docker Image Security

## Overview

Docker Image Security covers the practices used to build, scan, and maintain secure container images for the MailCamp application.

The application uses separate Docker images for its PHP application runtime and Nginx web server.

Both images are built through Codefresh and scanned by Snyk Container before the application release workflow proceeds.

## Docker Image Architecture

The application uses two independently built images:

| Image | Purpose | Dockerfile |
|---|---|---|
| `thinegan/php-mailcampdev` | PHP application runtime | `php/Dockerfile` |
| `thinegan/nginx-mailcampdev` | Nginx web server | `nginx/Dockerfile` |

The separation keeps the application runtime and web server responsibilities independent.

```text
                  Codefresh
                      |
              Build Docker Images
                      |
             +--------+--------+
             |                 |
        PHP Image          Nginx Image
             |                 |
             +--------+--------+
                      |
              Push to Private
               Container Registry
                      |
             +--------+--------+
             |                 |
        Snyk PHP Scan     Snyk Nginx Scan
             |                 |
             +--------+--------+
                      |
                Release Workflow
```

## Image Build Process

Codefresh builds both images using their respective Dockerfiles.

The build process is configured to build the images without immediately pushing them.

The pipeline then executes a separate push stage to publish the images to the private container registry.

This separates image construction from image publication.

## Snyk Container Scanning

After the images are pushed, the pipeline runs Snyk Container scanning against the registry images.

The PHP and Nginx scans execute in parallel.

### PHP image scan

The PHP image uses the following policy file:

```text
.snyk-php
```

The scan uses the configured high severity threshold and excludes application dependency vulnerabilities.

### Nginx image scan

The Nginx image uses:

```text
.snyk-nginx
```

It also uses the configured high severity threshold and excludes application dependency vulnerabilities.

### Scan behaviour

The supplied pipeline runs both Snyk Container Monitor and Snyk Container Test.

The relevant scan options include:

| Option | Purpose |
|---|---|
| `--severity-threshold=high` | Set the minimum reported severity threshold |
| `--exclude-app-vulns` | Exclude application dependency vulnerabilities from container scanning |
| `--policy-path` | Use the image-specific Snyk policy |
| `--file` | Provide the Dockerfile for image context |

Snyk Container Monitor provides ongoing image monitoring in the Snyk platform, while the test command performs vulnerability testing during the pipeline.

## Vulnerability Management

Container vulnerabilities should be reviewed based on:

- Vulnerability severity.
- Affected operating system packages.
- Available patched package versions.
- Base image updates.
- Application impact and exposure.
- Whether an exception is justified.

When a vulnerability is identified, remediation may involve:

1. Updating the base image.
2. Updating affected operating system packages.
3. Updating image build dependencies.
4. Rebuilding the affected Docker image.
5. Running the Snyk scan again.
6. Reviewing the updated scan results.

Policy exceptions should be documented and reviewed periodically rather than used to permanently suppress unresolved vulnerabilities.

## Docker Image Hardening Considerations

The following are recommended image hardening practices. They are not all confirmed as enforced by the supplied Codefresh pipeline.

### 1. Use trusted and maintained base images

Use maintained base images from trusted publishers.

Keep base images updated to receive security fixes.

Avoid relying on floating tags where reproducible image builds are required.

### 2. Minimize image contents

Install only the packages and tools required by the container.

Avoid including unnecessary build tools, debugging utilities, temporary files, or development dependencies in production images.

### 3. Avoid embedding secrets

Credentials and sensitive configuration should not be embedded in Dockerfiles or image layers.

Use runtime secret injection through the deployment platform or a secrets manager.

The current pipeline passes Redis-related build arguments to the PHP image build. Review these arguments carefully to ensure secret values are not persisted in image layers, build metadata, or CI logs. Prefer BuildKit secret mounts for build-time secrets and runtime injection for application credentials.

### 4. Run with least privilege

Where supported by the application and image configuration:

- Use a non-root runtime user.
- Avoid unnecessary Linux capabilities.
- Avoid privileged containers.
- Use read-only filesystems where practical.
- Restrict writable paths to those required by the application.

These controls should be validated against the actual Dockerfiles and Kubernetes workload configuration.

### 5. Keep images reproducible

Use controlled base image versions and dependency versions.

Rebuild images when security updates are available and retain traceability between source revisions and published image versions.

## Image Security Reporting

The Codefresh pipeline includes a Datadog reporting stage for Snyk container scan results.

This supports centralized visibility into image vulnerabilities and scan activity.

Reporting should distinguish:

- Successful scans with no findings at the configured threshold.
- Successful scans with vulnerability findings.
- Scanner execution failures.
- Missing or unavailable scan reports.

A missing report must not be interpreted as a clean security scan.

## Pipeline Execution and Release

Container scanning occurs after the images are pushed to the private registry and before the GitOps manifest update and deployment workflow.

The supplied pipeline configures the PHP and Nginx image scans as parallel steps.

The exact release outcome depends on the Codefresh step and stage failure-handling configuration.

Do not assume that every vulnerability finding automatically blocks deployment without validating the scanner exit-code handling and pipeline conditions.

## Implementation Status

| Capability | Status |
|---|---|
| PHP Docker image build | Implemented |
| Nginx Docker image build | Implemented |
| Separate image push stage | Implemented |
| Private registry storage | Implemented |
| Snyk Container vulnerability scans | Implemented |
| High severity threshold | Configured |
| Separate PHP and Nginx policies | Configured |
| Application dependency exclusion | Configured |
| Datadog scan reporting | Integrated |
| Non-root container enforcement | Requires Dockerfile validation |
| Image signing | Not documented as implemented |
| SBOM generation | Not documented as implemented |
| Image admission policy | Not documented as implemented |

## Related Documentation

- [Container Security Overview](README.md)
- [Application Security](../application-security/README.md)

## Security Principle

A container image should be treated as a deployable software artifact.

Its security depends on the base image, installed packages, application dependencies, build process, configuration, and runtime privileges.

Automated vulnerability scanning helps identify known issues, while secure image construction and runtime hardening reduce the overall attack surface.