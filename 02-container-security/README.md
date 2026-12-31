# Container Security

## Overview

Container Security focuses on securing the Docker images used to package and run the MailCamp application.

The objective is to identify vulnerabilities in container images before deployment, reduce the attack surface, and maintain visibility into image security throughout the application delivery lifecycle.

The current implementation uses **Snyk Container** integrated into the Codefresh CI/CD pipeline to scan the PHP and Nginx application images.

Container image vulnerability scanning is performed separately from PHP dependency auditing, source-code analysis, and runtime security monitoring.

## Security Controls

| Control | Tool | Purpose |
|---|---|---|
| Container image vulnerability scanning | Snyk Container | Identify known vulnerabilities in container images. |
| Image monitoring | Snyk Container Monitor | Submit image information to Snyk for ongoing monitoring. |
| Vulnerability policy | `.snyk-php` | Define the PHP image scan policy. |
| Vulnerability policy | `.snyk-nginx` | Define the Nginx image scan policy. |
| Private image storage | Private container registry | Store built application images. |
| CI/CD integration | Codefresh | Automate image builds, registry pushes, and security scans. |
| Security reporting | Datadog | Centralise available container scan reporting information. |

## Container Images

The MailCamp application is packaged into separate PHP and Nginx Docker images.

| Image | Responsibility |
|---|---|
| `thinegan/php-mailcampdev` | PHP application runtime. |
| `thinegan/nginx-mailcampdev` | Nginx web server. |

Both images are built independently using their respective Dockerfiles.

### Docker build structure

```text
docker/
└── mailcampdev/
    ├── php/
    │   └── Dockerfile
    └── nginx/
        └── Dockerfile
```

Separating the PHP and Nginx images allows each container to be built, maintained, scanned, and updated independently.

## Codefresh Security Workflow

Container image security scanning is integrated into the Codefresh CI/CD pipeline.

The workflow covers image construction, registry publishing, vulnerability scanning, and reporting.

### Execution sequence

1. Build the PHP Docker image.
2. Build the Nginx Docker image.
3. Push both images to the private container registry.
4. Execute Snyk Container Monitor against the published images.
5. Execute Snyk Container Test against the published images.
6. Apply the configured severity threshold and image-specific policies.
7. Export available scan results through the Datadog reporting integration.
8. Continue the release workflow according to the configured pipeline conditions and scan results.

The PHP and Nginx image scanning operations run independently and in parallel.

### Workflow overview

```text
                  Codefresh CI/CD
                         |
                         v
                 Docker Image Build
                         |
              +----------+----------+
              |                     |
              v                     v
          PHP Image             Nginx Image
              |                     |
              v                     v
         Registry Push         Registry Push
              |                     |
              v                     v
        Snyk Container         Snyk Container
           Monitor                Monitor
              |                     |
              v                     v
         Snyk Container         Snyk Container
             Test                  Test
              |                     |
              +----------+----------+
                         |
                         v
                 Security Reporting
                         |
                         v
                      Datadog
```

## Snyk Container Scanning

Snyk Container is used to identify known security vulnerabilities in the built PHP and Nginx images.

The pipeline applies separate scanning configurations to each image.

### Scanning configuration

The current implementation uses:

| Configuration | Purpose |
|---|---|
| High severity threshold | Sets the configured vulnerability severity threshold. |
| `.snyk-php` | Applies the PHP-specific Snyk policy. |
| `.snyk-nginx` | Applies the Nginx-specific Snyk policy. |
| `--exclude-app-vulns` | Excludes application dependency vulnerabilities from the container scan. |
| Snyk Container Monitor | Submits image information for monitoring in Snyk. |
| Snyk Container Test | Performs vulnerability testing against the image. |

### Application dependency separation

The container scanning commands use:

```bash
--exclude-app-vulns
```

This excludes application dependency vulnerabilities from the Snyk Container scan.

PHP application dependency auditing is handled separately through Composer Audit, documented under Application Security.

This separation avoids treating the container image scan as a replacement for application-level dependency scanning.

### Image-specific policies

Separate Snyk policy files are used for the two application images:

```text
.snyk-php
.snyk-nginx
```

These files allow the PHP and Nginx image scans to use their respective vulnerability policy configurations.

Any policy exceptions should be reviewed and maintained carefully to avoid suppressing vulnerabilities that require remediation.

## Reporting and Monitoring

The Codefresh pipeline includes a Datadog reporting integration for Snyk Container scan results.

The reporting scripts are maintained separately from the Docker image build and vulnerability scanning steps.

The purpose of this integration is to provide centralised visibility into available container security scan information alongside other application security telemetry.

Datadog reporting complements the Snyk platform; it does not replace the original scan results or Snyk vulnerability monitoring.

## Security Scope

The current implementation focuses on vulnerability detection in the built PHP and Nginx container images.

It should not be interpreted as complete container runtime protection.

The following areas are addressed separately or remain additional hardening considerations:

| Area | Scope |
|---|---|
| Dockerfile best practices | Secure image construction and configuration. |
| Image provenance and signing | Establish image authenticity and integrity. |
| Software Bill of Materials (SBOM) | Generate and maintain component inventory information. |
| Container runtime threat detection | Detect suspicious activity during container execution. |
| Kubernetes workload security | Secure deployed workloads and their configurations. |
| Image admission enforcement | Control which images are permitted to run in Kubernetes. |

Related controls are documented in the Container Security, Infrastructure Security, and Runtime Security sections of this repository.

## Implementation Status

| Capability | Status |
|---|---|
| Separate PHP and Nginx images | Implemented |
| Automated image builds | Implemented |
| Private registry push | Implemented |
| Snyk Container scanning | Implemented |
| Snyk Container Monitor | Configured |
| High severity threshold | Configured |
| Image-specific Snyk policies | Configured |
| Datadog scan reporting | Integrated |
| Image signing and verification | Not documented as implemented |
| SBOM generation | Documented separately |
| Runtime container threat detection | Covered separately under Runtime Security |

## Related Documentation

- [Docker Image Security](docker-image-security.md)
- [Container Security Overview](README.md)
- [Application Security](../01-application-security/README.md)
- [Infrastructure Security](../03-infrastructure-security/README.md)
- [Runtime Security](../04-runtime-security/README.md)

## Security Principle

Container images should be scanned before deployment, and identified vulnerabilities should be reviewed and addressed as part of the normal application delivery lifecycle.

Image vulnerability scanning is one layer of container security. It does not replace secure image construction, image integrity verification, runtime protection, or Kubernetes workload security.
