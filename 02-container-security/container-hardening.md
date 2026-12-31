# Container Hardening

## Overview

Container hardening reduces the attack surface of Docker images and limits the potential impact of a compromised application container.

For MailCamp, container hardening applies to both the PHP application runtime and the Nginx web server images.

The application uses separate Docker images for PHP and Nginx. These images are built through the Codefresh CI/CD pipeline and scanned using Snyk Container.

Container hardening covers more than vulnerability scanning. It also includes secure image construction, secret handling, process privileges, filesystem permissions, network restrictions, and runtime configuration.

Additional hardening controls must be validated against the actual Dockerfiles and Kubernetes workload configuration before they are considered enforced.

## Hardening Objectives

The main objectives are to:

- Minimize the number of packages installed in container images.
- Use trusted and maintained base images.
- Avoid embedding credentials in image layers.
- Run processes with the minimum required privileges.
- Limit writable filesystem paths.
- Reduce unnecessary Linux capabilities.
- Restrict unnecessary network access.
- Keep image builds reproducible.
- Rebuild images when security updates become available.
- Maintain visibility into image vulnerabilities and security changes.

## Container Image Structure

MailCamp separates the PHP application runtime and Nginx web server into independent Docker images.

```text
docker/
└── mailcampdev/
    ├── php/
    │   └── Dockerfile
    └── nginx/
        └── Dockerfile
```

| Image | Responsibility |
|---|---|
| `thinegan/php-mailcampdev` | PHP application runtime |
| `thinegan/nginx-mailcampdev` | Nginx web server |

Both images are built independently using their respective Dockerfiles.

This separation allows each image to be maintained, updated, scanned, and deployed independently.

## 1. Base Image Security

Use trusted and maintained base images and keep them updated.

The PHP and Nginx images should use appropriate base images that receive regular security updates.

Recommended practices:

- Prefer official or trusted base images.
- Pin image versions rather than relying on floating tags.
- Review base image release notes and security advisories.
- Remove obsolete base image versions.
- Rebuild images after relevant security updates.
- Consider digest pinning when reproducibility requirements justify it.
- Avoid using unsupported or end-of-life base images.

Base image updates should be tested before being promoted through the normal application delivery process.

## 2. Minimize Installed Packages

Only install packages required by the container.

Unnecessary packages increase the image size and may introduce additional vulnerabilities or tools that could be abused if a container is compromised.

Avoid including unnecessary:

- Compilers and build tools.
- Debugging utilities.
- Package managers in final runtime images where practical.
- Temporary installation files.
- Development dependencies.
- Unused system services.

Where build dependencies are required, use multi-stage Docker builds so build tools and temporary dependencies are not included in the final runtime image.

For MailCamp, the PHP and Nginx images should contain only the components required for their respective runtime responsibilities.

## 3. Protect Build-Time and Runtime Secrets

Credentials should never be embedded in Dockerfiles or copied into image layers.

Build-time secrets and runtime secrets must be treated as separate security concerns.

The supplied Codefresh pipeline passes Redis-related build arguments to the PHP image build. These arguments should be reviewed carefully because Docker build arguments are not a suitable mechanism for passing sensitive credentials.

Recommended practices:

- Use BuildKit secret mounts for secrets required during image construction.
- Inject application credentials at runtime.
- Use a secrets manager for sensitive configuration.
- Avoid printing credentials in build output.
- Do not commit secret values to Dockerfiles or environment files.
- Avoid copying secret files into image layers.
- Rotate credentials if they are exposed.

Build-time credentials should be available only to the build operations that require them.

Runtime credentials should be supplied through the application's deployment configuration and secrets management mechanism.

## 4. Run Containers with Least Privilege

Where supported by the application and base image, configure containers to run as non-root users.

Running processes with unnecessary privileges increases the potential impact of a container compromise.

Recommended controls:

| Control | Recommendation |
|---|---|
| User | Use a dedicated non-root user. |
| Privileged mode | Avoid privileged containers. |
| Linux capabilities | Drop unnecessary capabilities. |
| Privilege escalation | Disable where compatible. |
| Host access | Avoid unnecessary host mounts. |
| User namespace | Consider user namespace isolation where supported. |

Validate the following before changing runtime users:

- File ownership and permissions.
- PHP-FPM process configuration.
- Nginx process configuration.
- Required application write permissions.
- Port binding requirements.
- Temporary and cache directory access.

The PHP and Nginx containers may have different user and filesystem requirements. Their configurations should be validated independently.

## 5. Filesystem Restrictions

Use read-only filesystems where practical.

Applications should write only to explicitly required paths.

PHP applications may require writable locations for:

- Temporary files.
- Session data, if stored locally.
- Application-generated files.
- Runtime caches.

Nginx may require writable temporary and cache paths depending on its configuration.

Avoid granting write access to the entire application filesystem when only a few paths need it.

Recommended practices:

- Identify all application write locations.
- Restrict directory permissions.
- Use dedicated writable volumes or temporary filesystems where appropriate.
- Avoid writable access to application source files.
- Consider `readOnlyRootFilesystem: true` for Kubernetes workloads after validation.

Filesystem restrictions must be tested against actual application behaviour before enforcement.

## 6. Network Restrictions

Container network access should be limited to required application dependencies.

Recommended practices:

- Avoid exposing unnecessary container ports.
- Restrict inbound access through Kubernetes networking and gateway layers.
- Limit outbound access where practical.
- Avoid unnecessary communication between workloads.
- Use TLS for communication with external services.
- Keep internal service access restricted to required workloads.

Network restrictions should be implemented and validated at the Kubernetes or infrastructure layer where appropriate.

For MailCamp, network access should be limited to the services required by the application, such as its database, Redis, and other explicitly configured dependencies.

## 7. Image Vulnerability Management

The current Codefresh pipeline uses Snyk Container to scan both PHP and Nginx images.

The scans use:

- A high severity threshold.
- Separate image-specific Snyk policies.
- `--exclude-app-vulns` to exclude application dependency vulnerabilities from the container scan.
- Snyk Container Monitor for image monitoring.
- Snyk Container Test for vulnerability testing.

Application dependency scanning is handled separately by Composer Audit under Application Security.

### Vulnerability remediation workflow

When vulnerabilities are identified:

1. Review the affected package and vulnerability.
2. Determine whether a patched version is available.
3. Update the base image or affected package.
4. Rebuild the affected image.
5. Run the vulnerability scan again.
6. Review the resulting scan information.
7. Confirm that the updated image is suitable for deployment.

Container vulnerability findings should be reviewed and addressed as part of the normal application delivery lifecycle.

See [Snyk Container Scanning](snyk-container-scanning.md) for the scanning workflow.

## 8. Image Integrity and Supply Chain

Image integrity helps establish confidence that the image being deployed is the image that was built and approved.

Recommended controls include:

- Generate a Software Bill of Materials (SBOM).
- Sign images using a tool such as Cosign.
- Verify image signatures before deployment.
- Record image digests in deployment manifests.
- Track image provenance and build metadata.
- Restrict who can publish images to the registry.

These controls strengthen image traceability and supply-chain security.

They are recommended hardening measures and should not be interpreted as implemented in the supplied MailCamp pipeline unless separately verified.

See [SBOM](sbom.md) for the repository's SBOM documentation.

## 9. Container Runtime Configuration

Docker image hardening should be complemented by Kubernetes workload security controls.

Examples include:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
```

Other relevant workload controls include:

- Resource requests and limits.
- Restricted service account permissions.
- Appropriate volume mounts.
- Restricted host access.
- Kubernetes network policies.

These settings belong in the Kubernetes workload configuration and must be validated against application requirements.

Do not apply restrictive settings blindly. PHP-FPM and Nginx may require specific filesystem permissions, temporary directories, capabilities, or runtime configuration.

See [Kubernetes Workload Security](kubernetes-workload-security.md).

## Validation Checklist

The following checklist can be used when reviewing Docker image and runtime hardening.

- [ ] Base images are trusted and maintained.
- [ ] Base image versions are controlled.
- [ ] Obsolete base image versions are removed.
- [ ] Unnecessary packages are removed.
- [ ] Build dependencies are excluded from runtime images where practical.
- [ ] Secrets are not embedded in image layers.
- [ ] Build-time secrets use an appropriate secret-handling mechanism.
- [ ] Containers run as non-root where supported.
- [ ] Unnecessary Linux capabilities are removed.
- [ ] Privilege escalation is disabled where compatible.
- [ ] Filesystem write access is restricted.
- [ ] Unnecessary ports and network access are restricted.
- [ ] Images are scanned before deployment.
- [ ] Vulnerabilities are reviewed and remediated.
- [ ] Image provenance and integrity controls are evaluated.
- [ ] Kubernetes workload security settings are reviewed.

## Implementation Status

| Capability | Status |
|---|---|
| Separate PHP and Nginx images | Implemented |
| Automated image builds | Implemented |
| Automated image vulnerability scanning | Implemented |
| Image-specific Snyk policies | Configured |
| Build-time secret handling review | Required |
| Non-root image execution | Requires Dockerfile validation |
| Read-only filesystem | Requires workload validation |
| Linux capability restrictions | Requires workload validation |
| Network restrictions | Requires workload validation |
| Image signing | Not documented as implemented |
| SBOM generation | Documented separately |
| Image signature verification | Not documented as implemented |

## Related Documentation

- [Docker Image Security](docker-image-security.md)
- [Snyk Container Scanning](snyk-container-scanning.md)
- [SBOM](sbom.md)
- [Kubernetes Workload Security](kubernetes-workload-security.md)
- [Infrastructure Security](../03-infrastructure-security/README.md)
- [Runtime Security](../04-runtime-security/README.md)

## Security Principle

A secure container image should contain only what the application needs and should run with the minimum privileges required.

Image vulnerability scanning, secure image construction, secret protection, and runtime restrictions should work together to reduce the overall container attack surface.
