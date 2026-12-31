# Secrets Management

![Secrets Management](../diagrams/secret-infisical.png)

## Overview

Secrets Management focuses on protecting sensitive configuration and credentials used by applications, CI/CD pipelines, and infrastructure components.

The infrastructure uses Infisical as an external secrets management platform, integrated with Kubernetes through External Secrets Operator (ESO).

This approach separates sensitive values from application source code and GitOps deployment manifests.

## Tooling

| Component | Purpose |
|---|---|
| Infisical | Centralized secrets management |
| External Secrets Operator | Synchronizes external secrets into Kubernetes |
| Kubernetes Secrets | Provides secret values to workloads |
| Codefresh | CI/CD pipeline and protected pipeline variables |
| Argo CD | GitOps deployment management |

## Secrets Management Architecture

The general secret synchronization workflow is:

```text
             Infisical
                 |
        External Secrets
            Operator
                 |
        ExternalSecret
            Resource
                 |
        Kubernetes Secret
                 |
          Application Pod
```

Infisical stores the sensitive values, while External Secrets Operator retrieves and synchronizes configured secrets into Kubernetes.

Applications consume the resulting Kubernetes Secrets through their deployment configuration.

## 1. Centralized Secrets Storage

Infisical provides centralized storage and management of sensitive configuration.

Secrets may include:

- Database credentials.
- API tokens.
- Application passwords.
- Redis authentication values.
- Third-party service credentials.
- Infrastructure provider credentials.
- Other environment-specific configuration.

Recommended practices:

- Store sensitive values in the secrets manager rather than source control.
- Separate secrets by application and environment.
- Restrict access to the minimum required identities.
- Rotate credentials periodically.
- Review access permissions.
- Avoid exposing secret values in application logs or CI/CD output.

## 2. External Secrets Operator

External Secrets Operator integrates external secrets providers with Kubernetes.

It uses Kubernetes custom resources to define which external secrets should be retrieved and how they should be synchronized.

The general relationship is:

```text
Infisical Secret
       |
       v
SecretStore / ClusterSecretStore
       |
       v
ExternalSecret
       |
       v
Kubernetes Secret
       |
       v
Application Workload
```

The exact resource configuration depends on the selected provider integration and the required secret scope.

## 3. Kubernetes Secret Synchronization

External Secrets Operator can create or update Kubernetes Secret objects based on the external secret configuration.

Recommended practices:

- Retrieve only the secrets required by each workload.
- Use namespace-scoped secret access where practical.
- Restrict access to Secret resources through RBAC.
- Review secret refresh and synchronization settings.
- Avoid unnecessary duplication of credentials.
- Monitor synchronization failures.
- Validate that stale or deleted credentials are handled appropriately.

A successful synchronization does not automatically guarantee that the consuming application uses the correct or latest secret. Application reload and credential rotation behaviour should also be considered.

## 4. Environment Separation

Secrets should be separated between development, staging, and production environments.

Recommended practices:

- Use separate environment scopes or projects.
- Avoid sharing production credentials with non-production environments.
- Apply separate access permissions.
- Use dedicated service identities where appropriate.
- Keep environment-specific configuration out of shared deployment files.
- Review cross-environment access permissions.

The goal is to prevent access to one environment from unintentionally exposing credentials belonging to another.

## 5. CI/CD Secret Handling

Codefresh uses protected variables for sensitive pipeline configuration.

These may include:

- Registry credentials.
- Snyk authentication.
- SonarQube authentication.
- Datadog intake credentials.
- Application DAST test credentials.
- Git repository access credentials.

Recommended practices:

- Store sensitive values as protected CI/CD variables.
- Avoid hardcoding credentials in pipeline YAML.
- Do not print secret values in pipeline logs.
- Restrict access to pipeline configuration.
- Rotate exposed credentials immediately.
- Use short-lived credentials where supported.
- Prefer secure credential mechanisms over embedding tokens in command strings or repository URLs.

Build-time secrets should be handled separately from runtime application secrets. Docker build arguments should not be treated as secure secret storage.

## 6. Kubernetes Access Control

Kubernetes Secrets are sensitive resources and should be protected through RBAC.

Recommended controls:

- Restrict `get`, `list`, and `watch` permissions on Secrets.
- Avoid granting broad Secret access to application service accounts.
- Use namespace-scoped permissions where possible.
- Review permissions granted to External Secrets Operator.
- Protect the Kubernetes API endpoint.
- Review access to secret synchronization resources.

Kubernetes Secret values are base64-encoded in their serialized representation. Base64 encoding is not encryption.

Encryption at rest should be reviewed as part of the cluster configuration.

## 7. Secret Rotation and Lifecycle

Credentials should have a defined lifecycle.

A recommended process is:

1. Generate or update a credential in Infisical.
2. Allow the configured synchronization mechanism to retrieve the updated value.
3. Confirm the Kubernetes Secret has been updated.
4. Verify that the consuming application can use the new credential.
5. Revoke the previous credential when safe.
6. Review logs for synchronization or authentication failures.

Rotation should be coordinated with application behaviour to avoid unnecessary service interruptions.

## 8. Monitoring and Troubleshooting

Secret synchronization should be monitored.

Useful areas include:

- ExternalSecret synchronization status.
- Provider authentication failures.
- Secret refresh failures.
- Missing or invalid external secret references.
- Kubernetes Secret update events.
- Application authentication failures after rotation.

Monitoring should not expose the actual secret values.

## Security Validation Checklist

- [ ] Sensitive values are stored outside Git.
- [ ] Infisical access is restricted.
- [ ] Secrets are separated by environment.
- [ ] External Secrets Operator is configured.
- [ ] ExternalSecret resources retrieve only required values.
- [ ] Kubernetes Secret access is restricted through RBAC.
- [ ] Secret synchronization failures are monitored.
- [ ] Secret refresh behaviour is reviewed.
- [ ] Credential rotation is supported.
- [ ] CI/CD credentials use protected variables.
- [ ] Secrets are not printed in pipeline logs.
- [ ] Kubernetes encryption-at-rest configuration is reviewed.
- [ ] Exposed credentials can be revoked and replaced.

## Related Documentation

- [Infrastructure Security](README.md)
- [Terraform Infrastructure Security](terraform-security.md)
- [Kubernetes Security](kubernetes-security.md)
- [GitOps Security](gitops-security.md)

## Security Principle

Secrets should never be treated as ordinary application configuration.

Centralized secrets management, controlled synchronization, least-privilege access, and a defined credential lifecycle help reduce the risk of accidental exposure and unauthorized access.
