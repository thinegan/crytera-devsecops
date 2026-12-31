# Terraform Infrastructure Security

## Overview

Terraform is used to manage infrastructure through Infrastructure as Code (IaC).

The objective is to make infrastructure changes consistent, reviewable, traceable, and repeatable.

The infrastructure workflow uses Terraform with Atlantis to automate Terraform plans and applies through Git pull requests.

This approach helps reduce undocumented manual changes and provides an auditable workflow for infrastructure modifications.

## Tooling

| Component | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| Atlantis | Pull-request-based Terraform automation |
| Checkov | Terraform IaC security scanning |
| Git | Version control and change history |
| Terraform Providers | Integration with infrastructure platforms |
| Infisical | External secrets management |

The infrastructure configuration uses providers including AWS, Cloudflare, and Infisical.

Provider versions should be controlled through Terraform configuration and the dependency lock file.

## Infrastructure as Code Workflow

The general Terraform workflow is:

```text
             Developer
                 |
         Modify Terraform Code
                 |
           Git Pull Request
                 |
              Atlantis
                 |
          Terraform Init
                 |
          Terraform Plan
                 |
          Review Plan Output
                 |
          Approve Changes
                 |
          Terraform Apply
                 |
         Infrastructure Update
```

Atlantis provides a consistent workflow for executing Terraform commands in response to pull-request activity.

## 1. Terraform Version Management

Terraform versions should be controlled to maintain consistent execution across developers and automation environments.

Recommended practices:

- Define the supported Terraform version.
- Use a consistent version in local and CI/CD environments.
- Review Terraform upgrades before adoption.
- Test provider compatibility before upgrading.
- Avoid unexpected version changes in automation.

The infrastructure workflow has used Terraform 1.12.x.

The actual version constraint should be verified against the current repository configuration before publishing a specific version requirement.

## 2. Provider Version Management

Terraform providers communicate with external infrastructure platforms.

The project uses providers for AWS, Cloudflare, and Infisical.

Recommended practices:

- Define provider version constraints.
- Commit `.terraform.lock.hcl`.
- Review provider changes before upgrading.
- Avoid unreviewed provider version changes.
- Test provider upgrades in a non-production environment.
- Use only the provider permissions required by the infrastructure configuration.

Example:

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }

    cloudflare = {
      source = "cloudflare/cloudflare"
    }
  }
}
```

This is an illustrative example. Use the actual provider constraints maintained in the infrastructure repository.

## 3. Terraform State Security

Terraform state contains information about managed infrastructure resources.

Depending on the resources and providers involved, state may contain sensitive values.

State should therefore be treated as sensitive infrastructure data.

Recommended practices:

- Use a secured remote state backend where supported.
- Restrict state read and write permissions.
- Enable state locking where supported.
- Protect backend credentials.
- Encrypt state at rest and in transit.
- Avoid committing state files to Git.
- Restrict access to state backups.
- Avoid exposing state contents in CI/CD logs.

Terraform state access should be limited to authorized users and automation identities.

The actual backend encryption and access-control configuration should be reviewed before claiming these controls are enforced.

## 4. Secrets and Credentials

Infrastructure credentials should not be hardcoded in Terraform configuration.

Use protected environment variables or an approved secrets manager.

The environment uses Infisical for external secrets management.

Recommended practices:

- Keep API tokens outside source control.
- Use dedicated automation identities.
- Restrict credentials to the required infrastructure resources.
- Rotate credentials periodically.
- Avoid passing secrets through command-line arguments when safer alternatives exist.
- Review Terraform outputs for accidental secret exposure.
- Mark sensitive Terraform variables and outputs appropriately.

Example:

```hcl
variable "api_token" {
  description = "API token supplied through a protected secret source"
  type        = string
  sensitive   = true
}
```

The `sensitive` setting helps control display of values but does not by itself prevent secrets from being stored in Terraform state.

## 5. Atlantis Security

Atlantis automates Terraform operations through Git pull requests.

Its permissions and execution environment should be treated as sensitive because it can modify infrastructure.

Recommended controls:

- Restrict access to the Atlantis service.
- Protect the repositories integrated with Atlantis.
- Require pull-request reviews for infrastructure changes.
- Restrict who can approve and execute applies.
- Review Atlantis project configuration.
- Avoid granting unrestricted infrastructure permissions.
- Protect webhook secrets and repository credentials.
- Keep Atlantis and its dependencies updated.
- Review plan output for unintended destructive changes.

Atlantis should execute Terraform using dedicated credentials with the minimum permissions necessary.

## 6. Terraform Plan Review

Terraform plan output should be reviewed before infrastructure changes are applied.

Review the plan for:

- Resource creation and deletion.
- Replacement of existing resources.
- Changes to network access rules.
- Changes to identity and access permissions.
- Changes to encryption configuration.
- Changes to public exposure.
- Changes to secrets or sensitive resource attributes.

Destructive or security-sensitive changes should receive additional review.

A successful Terraform plan does not automatically mean that the proposed infrastructure is secure.

## 7. Infrastructure Change Traceability

Infrastructure changes should be associated with Git history and pull requests.

This provides a record of:

- Who proposed the change.
- What configuration was modified.
- Which Terraform plan was reviewed.
- Whether the change was approved.
- When the change was applied.

Avoid making undocumented infrastructure changes outside the controlled workflow unless an emergency procedure requires it.

Emergency changes should be reconciled back into Terraform configuration to prevent configuration drift.

## 8. Dependency and Configuration Hygiene

Terraform modules and providers should be reviewed as part of infrastructure maintenance.

Recommended practices:

- Use trusted Terraform modules.
- Review module source and version.
- Pin module versions where appropriate.
- Review provider release notes.
- Keep `.terraform.lock.hcl` under version control.
- Remove unused providers and modules.
- Review configuration changes for accidental public exposure.

## Security Validation Checklist

- [ ] Terraform versions are controlled.
- [ ] Provider versions are constrained.
- [ ] `.terraform.lock.hcl` is committed.
- [ ] Terraform state is protected.
- [ ] State locking is configured where supported.
- [ ] Backend access is restricted.
- [ ] Credentials are not hardcoded.
- [ ] Sensitive values are handled appropriately.
- [ ] Atlantis access is restricted.
- [ ] Pull-request review is required for sensitive changes.
- [ ] Terraform plans are reviewed before applying.
- [ ] Destructive changes receive additional scrutiny.
- [ ] Infrastructure changes are traceable through Git.
- [ ] Emergency changes are reconciled into Terraform.

## Implementation Status

| Capability | Status |
|---|---|
| Terraform IaC | Implemented |
| Atlantis integration | Implemented |
| AWS provider | Configured |
| Cloudflare provider | Configured |
| Infisical provider | Configured |
| Terraform dependency locking | Used; current repository configuration should be verified |
| Pull-request-based Terraform workflow | Implemented |
| Terraform plan review | Part of Atlantis workflow |
| Remote state encryption | Requires backend validation |
| State access restrictions | Requires validation |
| Atlantis least-privilege permissions | Requires validation |
| Automated IaC security scanning | Not confirmed in supplied pipeline |

## Related Documentation

- [Infrastructure Security](README.md)
- [Kubernetes Security](kubernetes-security.md)

## Security Principle

Terraform configuration is infrastructure code and should be managed with the same discipline as application code.

Protecting state, controlling provider permissions, reviewing plans, and restricting Atlantis access are essential to reducing infrastructure security risks.

## 9. Terraform Security Scanning with Checkov

Checkov is used to scan Terraform configurations for security
misconfigurations and policy violations.

It evaluates Infrastructure as Code against predefined security
policies and identifies configurations that may introduce
infrastructure security risks.

Checkov complements Terraform validation and planning by providing
additional security-focused checks before infrastructure changes
are applied.

### Checkov Integration

Checkov is installed in the custom Atlantis container image.

The custom image is based on Atlantis v0.45.0 and includes
Checkov v3.4.14.

This allows Checkov to be executed within the Terraform automation
environment.

Checkov is also available locally for developers to assess
Terraform configurations before submitting pull requests.

### Local Security Scanning

Run Checkov against the current Terraform directory:

```bash
checkov -d . --framework terraform