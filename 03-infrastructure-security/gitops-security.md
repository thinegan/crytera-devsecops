# GitOps Security

## Overview

GitOps Security focuses on protecting the deployment configuration, source repositories, automation credentials, and reconciliation processes used to deploy Kubernetes applications.

The MailCamp deployment workflow uses Codefresh to update the GitOps repository and Argo CD to reconcile the desired application state into Kubernetes.

This provides a version-controlled deployment process with traceable configuration changes.

## Tooling

| Component | Purpose |
|---|---|
| Git | Version control for deployment configuration |
| Codefresh | CI/CD automation and GitOps manifest updates |
| GitOps repository | Source of truth for desired deployment state |
| Argo CD | Kubernetes deployment reconciliation |
| Authentik | Identity and access integration |
| Infisical | External secrets management |

## GitOps Architecture

The deployment workflow follows this general model:

```text
              Source Repository
                     |
                  Codefresh
                     |
             Build and Scan Images
                     |
             Update GitOps Manifest
                     |
               GitOps Repository
                     |
                  Argo CD
                     |
             Kubernetes Cluster
                     |
              Application Pods
```

Codefresh handles application build and release automation.

Argo CD monitors the configured GitOps source and reconciles Kubernetes resources against the desired state stored in Git.

## 1. GitOps Repository as the Source of Truth

The GitOps repository stores the desired deployment configuration.

This may include:

- Kubernetes manifests.
- Helm chart configuration.
- Application image references.
- Environment-specific values.
- Deployment settings.
- Application resource definitions.

Recommended practices:

- Keep deployment configuration under version control.
- Protect the repository with branch protection.
- Require reviews for sensitive changes.
- Restrict write access.
- Avoid committing credentials or plaintext secrets.
- Keep production and non-production configuration appropriately separated.
- Maintain a traceable history of deployment changes.

The repository should represent the intended deployment state rather than contain undocumented manual modifications.

## 2. Codefresh GitOps Integration

Codefresh updates the GitOps repository as part of the MailCamp release workflow.

The supplied pipeline performs the following operations:

1. Clones the GitOps repository.
2. Saves the currently deployed image tag for rollback purposes.
3. Updates the application image references and environment configuration.
4. Commits the updated manifests.
5. Pushes the changes to the GitOps repository.
6. Applies the configured Argo CD application manifest.

The application image build and security scanning stages occur before the GitOps manifest update.

This ensures the release workflow is based on images that have passed through the configured pipeline stages.

## 3. Protecting Git Credentials

The Codefresh workflow requires credentials to access the GitOps repository.

Repository credentials should be managed through protected CI/CD variables or an approved Git integration.

Recommended practices:

- Avoid embedding personal access tokens in pipeline YAML.
- Avoid exposing tokens in Git remote URLs or command output.
- Use dedicated automation identities.
- Grant only the required repository permissions.
- Prefer short-lived credentials where supported.
- Rotate credentials periodically.
- Review repository access and automation permissions.
- Revoke credentials when they are no longer required.

The supplied pipeline uses a GitHub token for GitOps repository access. The credential-handling implementation should be reviewed to ensure the token cannot appear in logs, process output, or Git configuration.

## 4. Branch Protection and Change Review

GitOps changes can directly affect deployed infrastructure and application availability.

Repository controls should therefore be applied to deployment configuration.

Recommended controls:

- Protect deployment branches.
- Require pull-request reviews for sensitive changes.
- Restrict direct pushes.
- Require status checks where appropriate.
- Restrict who can modify production deployment configuration.
- Review changes to image references and Helm values.
- Keep an auditable record of deployment approvals.

The exact branch protection and approval settings should be verified against the Git hosting configuration.

## 5. Argo CD Security

Argo CD is responsible for reconciling the desired application state from Git into Kubernetes.

Because Argo CD can create and modify cluster resources, its access must be restricted.

Recommended controls:

- Restrict access to the Argo CD interface.
- Use centralized authentication where supported.
- Apply least-privilege Argo CD RBAC policies.
- Separate read-only and administrative access.
- Restrict application source repositories.
- Restrict permitted deployment destinations.
- Protect repository credentials.
- Review application project permissions.
- Monitor synchronization and deployment failures.

The environment uses Authentik integration for Argo CD access.

The access model should ensure that users can only view or modify applications according to their assigned permissions.

## 6. Application and Project Restrictions

Argo CD Projects can help restrict which repositories, Kubernetes destinations, and resource types an application may use.

Recommended practices:

- Restrict approved source repositories.
- Restrict permitted destination clusters and namespaces.
- Limit resource kinds where practical.
- Avoid unnecessary wildcard permissions.
- Separate application projects where appropriate.
- Review project configuration when deployment scope changes.

These restrictions reduce the impact of an incorrectly configured or compromised GitOps application.

## 7. Secret Protection in GitOps

GitOps repositories should not contain plaintext credentials.

Sensitive configuration should be retrieved through the external secrets management workflow.

The environment uses Infisical and External Secrets Operator to synchronize secrets into Kubernetes.

The general workflow is:

```text
              Infisical
                  |
        External Secrets Operator
                  |
          Kubernetes Secret
                  |
           Application Pod
```

Recommended practices:

- Store secret values outside Git.
- Commit only the references and configuration required for synchronization.
- Restrict access to secret resources.
- Avoid exposing secret values in Helm values or rendered manifests.
- Review generated manifests before deployment.
- Protect repository and Argo CD credentials.

## 8. Deployment Traceability

GitOps provides a traceable record of deployment configuration changes.

The Git history can be used to identify:

- Which application image tag was deployed.
- Which configuration values changed.
- Which commit introduced a deployment change.
- When the desired deployment state was updated.
- Whether a deployment change was reverted.

The image tag and source revision should be retained in a way that allows operators to identify the deployed artifact.

Using immutable image digests is a recommended additional control where practical.

## 9. Rollback and Recovery

The supplied Codefresh pipeline includes a rollback workflow associated with the k6 load-test result.

The pipeline:

1. Saves the previous image tag before updating the GitOps manifest.
2. Updates the manifest to the new image tag.
3. Deploys through the GitOps workflow.
4. Executes the configured load test.
5. Restores the saved image tag if the configured load-test failure condition is met.
6. Updates the GitOps repository and reapplies the previous deployment configuration.

This provides an automated recovery path for the configured load-test failure condition.

Important distinctions:

- The rollback trigger is tied to the k6 load-test result.
- ZAP findings are not shown as an automatic rollback trigger.
- Rollback restores the configured previous image reference; it does not replace incident investigation or security remediation.
- Rollback does not necessarily reverse database schema changes or external infrastructure modifications.

## 10. Monitoring and Operational Review

GitOps operations should be monitored for both deployment health and unexpected configuration changes.

Recommended monitoring areas include:

- Argo CD application synchronization status.
- Deployment health.
- Failed synchronization operations.
- Unexpected changes to desired state.
- Git repository access.
- Failed CI/CD operations.
- Unauthorized changes to deployment configuration.

Datadog provides infrastructure and application observability in the environment.

GitOps audit coverage and alerting should be validated separately from general platform monitoring.

## Security Validation Checklist

- [ ] GitOps repository access is restricted.
- [ ] Deployment branches are protected.
- [ ] Sensitive deployment changes require review.
- [ ] Automation credentials are protected.
- [ ] Git tokens are not exposed in logs or repository configuration.
- [ ] Argo CD access uses centralized authentication where supported.
- [ ] Argo CD RBAC follows least privilege.
- [ ] Argo CD projects restrict source repositories and destinations.
- [ ] Plaintext secrets are excluded from Git.
- [ ] Image references are traceable.
- [ ] Deployment changes are auditable.
- [ ] Rollback procedures are tested.
- [ ] Argo CD synchronization and health are monitored.

## Implementation Status

| Capability | Status |
|---|---|
| GitOps repository | Implemented |
| Codefresh manifest update | Implemented |
| Automated Git commit and push | Implemented |
| Argo CD deployment reconciliation | Implemented |
| Authentik integration | Implemented |
| Previous image tag capture | Implemented |
| k6-triggered rollback workflow | Implemented |
| GitOps branch protection | Requires repository configuration validation |
| GitOps least-privilege access | Requires validation |
| Argo CD project restrictions | Requires configuration review |
| Immutable image digest deployment | Not confirmed |
| Image signature verification | Not documented as implemented |
| GitOps audit-log integration | Requires validation |

## Related Documentation

- [Infrastructure Security](README.md)
- [Terraform Infrastructure Security](terraform-security.md)
- [Kubernetes Security](kubernetes-security.md)
- [Secrets Management](secrets-management.md)
- [Container Security](../container-security/README.md)

## Security Principle

GitOps makes deployment configuration reviewable and traceable, but repository and automation access must be protected.

Secure GitOps requires trusted deployment sources, protected credentials, least-privilege Argo CD permissions, controlled change approvals, and a tested recovery process.
