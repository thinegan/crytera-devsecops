# Infrastructure Security

## Overview

Infrastructure Security focuses on protecting the infrastructure, configuration, access, and deployment processes that support the MailCamp application.

The infrastructure is managed through Infrastructure as Code (IaC), Kubernetes, GitOps, centralized identity management, and external secrets management.

The objective is to establish secure and repeatable infrastructure changes, restrict access to infrastructure resources, protect sensitive configuration, and maintain visibility into the deployed environment.

## Infrastructure Security Domains

The infrastructure security approach covers the following areas:

| Domain | Technology | Purpose |
|---|---|---|
| Infrastructure as Code | Terraform | Define and manage infrastructure declaratively |
| IaC Security Scanning | Checkov | Detect security misconfigurations and policy violations in Terraform code |
| Infrastructure Automation | Atlantis | Review and execute Terraform changes through pull requests |
| Container Orchestration | Kubernetes | Run and isolate application workloads |
| GitOps Deployment | Argo CD | Reconcile Kubernetes deployments from Git |
| CI/CD Automation | Codefresh | Automate application build and GitOps deployment workflows |
| Secrets Management | Infisical and External Secrets Operator | Manage and synchronize application secrets |
| Identity and Access Management | Authentik | Centralize authentication for supported infrastructure interfaces |
| Infrastructure Observability | Datadog | Monitor infrastructure and workload health |

## 1. Infrastructure as Code with Terraform

Terraform is used to define and manage infrastructure resources.

Infrastructure as Code provides a consistent and reviewable way to manage infrastructure changes.

Security considerations include:

- Keep infrastructure definitions under version control.
- Review infrastructure changes before applying them.
- Avoid hardcoding credentials and sensitive values.
- Use protected variables or a secrets manager for sensitive configuration.
- Pin and review Terraform provider versions.
- Review planned changes before applying them.
- Restrict who can modify and approve infrastructure changes.
- Protect Terraform state because it may contain sensitive resource information.
- Restrict access to Terraform state storage and backend credentials.

Terraform changes should be reviewed as code rather than applied through undocumented manual changes.

### Terraform Security Scanning with Checkov

Checkov is used to perform Infrastructure as Code (IaC) security scanning against Terraform configurations.

It evaluates Terraform resources against security policies to identify misconfigurations, insecure defaults, and potential infrastructure security risks before deployment.

The scanning process helps identify issues such as:

- Insecure network configurations.
- Excessive permissions and access controls.
- Missing encryption configurations.
- Publicly exposed infrastructure resources.
- Missing security configurations.
- Insecure resource settings.

Checkov is integrated into the Terraform automation environment through a custom Atlantis container image.

The Atlantis image includes Checkov, allowing Terraform security validation to be performed within the infrastructure automation environment.

Checkov is also available for local Terraform security assessments during infrastructure development.

Example:

```bash
checkov -d . --framework terraform
```

This command scans Terraform configuration files in the current directory.

## 2. Terraform Automation with Atlantis

Atlantis provides pull-request-based Terraform automation.

It allows infrastructure changes to be reviewed and planned before they are applied.

The general workflow is:

```text
             Developer
                 |
          Terraform Change
                 |
          Git Pull Request
                 |
              Atlantis
                 |
          Terraform Plan
                 |
           Checkov Scan
                 |
             Code Review
                 |
          Approval / Merge
                 |
          Terraform Apply
                 |
           Infrastructure
```

Security benefits include:

- Infrastructure changes are associated with pull requests.
- Terraform plans can be reviewed before execution.
- Changes are traceable through Git history.
- Infrastructure automation can be controlled through repository permissions.
- Terraform execution can be standardized.
- Checkov provides IaC security validation within the Atlantis environment.

Recommended controls:

- Restrict access to Atlantis.
- Protect infrastructure repositories.
- Require appropriate review before applying changes.
- Protect Terraform state and backend credentials.
- Keep provider versions controlled.
- Review Atlantis project and workflow configuration.
- Avoid exposing sensitive Terraform output in pull-request comments or logs.
- Review the permissions granted to Atlantis when accessing repositories and infrastructure.

## 3. Kubernetes Security

Kubernetes provides the platform for running application workloads.

The environment includes separate Kubernetes clusters for staging and production workloads.

The current cluster arrangement includes:

| Environment | Kubernetes Cluster | Purpose |
|---|---|---|
| Staging | `stag-eks-baremetal3` | Staging workloads and Argo CD management |
| Production | `stag-eks-baremetal4` | Production workloads |

Kubernetes security considerations include:

- Restrict access to the Kubernetes API.
- Use authenticated access and appropriate RBAC permissions.
- Separate application workloads using namespaces.
- Avoid granting unnecessary cluster-wide privileges.
- Keep Kubernetes and cluster components updated.
- Apply resource requests and limits.
- Restrict workload network communication.
- Monitor cluster and workload activity.
- Protect Kubernetes configuration and credentials.
- Review service account permissions and workload security contexts.

Kubernetes security includes both control-plane access and workload-level protection.

Network policies, RBAC, resource controls, and workload security contexts should be reviewed as part of ongoing cluster security management.

See the Container Security documentation for additional workload hardening practices.

## 4. GitOps with Argo CD

Argo CD manages Kubernetes application deployment through GitOps.

The desired deployment state is stored in Git, and Argo CD reconciles the cluster against that state.

The deployment model provides:

- Version-controlled deployment configuration.
- Traceable application changes.
- Consistent deployment workflows.
- Separation between application builds and deployment operations.
- A centralized view of application synchronization and health.

The current deployment architecture uses Argo CD in the staging management environment to manage application deployments, including workloads deployed to the production cluster.

Security considerations:

- Protect the GitOps repository.
- Restrict write access to deployment manifests.
- Require review for sensitive deployment changes.
- Use least-privilege Argo CD roles.
- Avoid storing plaintext secrets in Git.
- Protect Argo CD administrative access.
- Review application source and destination configuration.
- Restrict which clusters and namespaces each Argo CD application can manage.

The MailCamp deployment workflow uses Codefresh to build and publish application images and update GitOps deployment configuration.

Argo CD then reconciles the target Kubernetes cluster against the desired state stored in Git.

This separates application build operations from Kubernetes deployment reconciliation.

## 5. Secrets Management with Infisical

Infisical is used as the external secrets management platform.

External Secrets Operator (ESO) integrates external secret stores with Kubernetes workloads.

The intended secret delivery workflow is:

```text
             Infisical
                 |
       External Secrets Operator
                 |
          Kubernetes Secret
                 |
            Application Pod
```

This approach separates sensitive configuration from application deployment manifests.

Security considerations:

- Store secrets in the external secrets manager.
- Avoid committing secret values to Git.
- Restrict access to secret stores and Kubernetes Secret resources.
- Use dedicated identities and permissions for secret synchronization.
- Rotate credentials when required.
- Avoid exposing secret values through CI/CD logs.
- Review secret synchronization and refresh behaviour.
- Restrict access to the Kubernetes namespaces containing synchronized secrets.

Infisical and ESO should be treated as part of the infrastructure security boundary because compromise of either component could expose application credentials.

Infisical integration and ESO deployment are part of the current infrastructure environment.

## 6. Identity and Access Management

Infrastructure access should follow least-privilege principles.

Authentik is used for identity and access management in supported infrastructure administration and Argo CD access workflows.

Security considerations include:

- Use centralized authentication where supported.
- Restrict administrative access.
- Separate read-only and administrative roles.
- Avoid shared administrator accounts.
- Review user and service account permissions.
- Protect authentication and identity provider configuration.
- Audit access to infrastructure management interfaces.
- Review application and provider permissions.

Authentication alone is not sufficient; authorization must also be restricted to the resources and actions required by each identity.

Authentik integration does not replace Kubernetes RBAC or application-specific authorization controls.

## 7. Infrastructure Observability

Datadog provides observability across the Kubernetes environment.

Infrastructure monitoring supports operational visibility and helps identify abnormal behaviour.

Relevant monitoring areas include:

- Kubernetes node and cluster health.
- Pod and container resource usage.
- Application workload health.
- Deployment and restart events.
- Infrastructure component availability.
- Relevant security and audit events.
- Infrastructure monitoring agent health.

Monitoring should be complemented by access controls, policy enforcement, and incident response procedures.

See the Runtime Security documentation for additional monitoring and security event coverage.

## Infrastructure Security Workflow

The infrastructure management workflow can be summarized as follows:

1. Define infrastructure changes using Terraform.
2. Submit infrastructure changes through Git pull requests.
3. Use Atlantis to generate and review Terraform plans.
4. Perform Checkov security validation in the Terraform automation environment.
5. Review and approve infrastructure changes.
6. Apply approved Terraform changes.
7. Manage Kubernetes application deployment configuration in Git.
8. Use Codefresh to build and publish application images and update GitOps configuration.
9. Use Argo CD to reconcile application deployments to the target Kubernetes clusters.
10. Retrieve application secrets through Infisical and External Secrets Operator.
11. Monitor infrastructure and workloads through Datadog.

## Security Responsibilities

| Area | Primary responsibility |
|---|---|
| Terraform | Infrastructure definition and change management |
| Checkov | Terraform security and misconfiguration scanning |
| Atlantis | Terraform plan and apply automation |
| Kubernetes | Workload isolation and cluster access control |
| Codefresh | Application build and GitOps workflow automation |
| Argo CD | GitOps deployment and reconciliation |
| Infisical | External secrets management |
| External Secrets Operator | Kubernetes secret synchronization |
| Authentik | Identity and access management |
| Datadog | Infrastructure observability |

## Implementation Status

The following table distinguishes deployed or integrated capabilities from controls that still require configuration review or validation.

| Capability | Status |
|---|---|
| Terraform infrastructure management | Implemented |
| Atlantis Terraform automation | Implemented |
| Checkov in custom Atlantis image | Implemented |
| Local Checkov scanning | Available |
| Kubernetes environments | Implemented |
| Argo CD GitOps deployment | Implemented |
| Codefresh application deployment workflow | Implemented |
| Infisical integration | Implemented |
| External Secrets Operator | Deployed |
| Authentik integration | Implemented |
| Datadog Kubernetes observability | Implemented |
| Terraform state access controls | Requires configuration review |
| Atlantis least-privilege enforcement | Requires configuration review |
| Kubernetes RBAC review | Requires validation |
| Kubernetes NetworkPolicy enforcement | Requires validation |
| Workload security context enforcement | Requires validation |
| Infrastructure audit-log coverage | Requires validation |

## Related Documentation

- [Application Security](../01-application-security/README.md)
- [Container Security](../02-container-security/README.md)
- [Runtime Security](../04-runtime-security/README.md)

## Security Principle

Infrastructure security begins with controlled and reviewable changes.

Terraform, Checkov, Atlantis, Kubernetes, GitOps, centralized identity, and external secrets management provide the foundation for managing infrastructure securely.

These components should operate together with least-privilege access, protected configuration, continuous monitoring, and regular security reviews.
