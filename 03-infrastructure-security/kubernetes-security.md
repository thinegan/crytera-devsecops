# Kubernetes Infrastructure Security

## Overview

Kubernetes Infrastructure Security focuses on protecting the Kubernetes platform, its control plane, node environment, access mechanisms, and application workloads.

Kubernetes provides the orchestration platform for deploying and operating application containers.

The security approach covers cluster access, authentication, authorization, network isolation, secrets management, workload security, and observability.

## Kubernetes Environment

The environment uses multiple Kubernetes clusters for staging workloads and CI/CD operations.

The Kubernetes platform includes:

| Component | Technology |
|---|---|
| Container orchestration | Kubernetes |
| Container runtime | Container runtime configured per cluster |
| Networking | Calico |
| Load balancing | MetalLB |
| GitOps | Argo CD |
| Identity and access | Authentik |
| Secrets management | Infisical |
| Secret synchronization | External Secrets Operator |
| Observability | Datadog |

Internal cluster addresses, node details, and API endpoints are intentionally excluded from this public documentation.

## 1. Kubernetes API Access

The Kubernetes API is a critical control-plane component.

Unauthorized API access can allow an attacker to inspect workloads, access sensitive resources, modify deployments, or disrupt cluster operations.

Recommended controls:

- Restrict access to the Kubernetes API endpoint.
- Use authenticated access.
- Apply least-privilege RBAC permissions.
- Avoid sharing administrator credentials.
- Keep kubeconfig files protected.
- Use dedicated identities for automation.
- Review access permissions periodically.
- Audit administrative operations where supported.

The environment uses authenticated Kubernetes access with OIDC-based kubeconfig configuration.

## 2. Authentication and Identity

Centralized identity management provides a consistent way to control access to infrastructure management interfaces.

Authentik is used in the environment for identity and access integration.

Recommended practices:

- Use centralized authentication where supported.
- Restrict administrative access.
- Separate read-only and administrator roles.
- Avoid shared accounts.
- Review identity provider integration and redirect configuration.
- Protect client secrets and signing material.
- Remove access when it is no longer required.

Authentication and authorization must be treated separately. A successfully authenticated user should only receive permissions appropriate to their role.

## 3. Role-Based Access Control

Kubernetes RBAC controls access to API resources and operations.

Use the narrowest possible permissions for users, service accounts, and automation components.

Recommended practices:

- Prefer namespace-scoped Roles and RoleBindings.
- Avoid unnecessary ClusterRoleBindings.
- Limit `cluster-admin` access.
- Use dedicated service accounts.
- Review permissions granted to CI/CD and GitOps components.
- Avoid wildcard permissions unless justified.
- Review access to Secrets, Pods, Deployments, and other sensitive resources.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: application-readonly
  namespace: application
rules:
  - apiGroups: ["", "apps"]
    resources:
      - pods
      - deployments
    verbs:
      - get
      - list
      - watch
```

This is an illustrative example. Actual permissions should reflect the resources and operations required by each identity.

## 4. Kubernetes Network Security

The Kubernetes networking layer controls communication between pods, services, nodes, and external endpoints.

The environment uses Calico for Kubernetes networking.

Recommended controls:

- Restrict unnecessary pod-to-pod communication.
- Apply NetworkPolicies where supported.
- Restrict ingress to application workloads.
- Limit egress to required services.
- Avoid exposing internal services publicly.
- Review access to cluster and node management interfaces.
- Monitor unexpected network traffic.

A default-deny NetworkPolicy can be used as a starting point, followed by explicit rules for required communication.

NetworkPolicy enforcement should be tested against the installed CNI and actual cluster configuration before being treated as an active security control.

## 5. Load Balancer and Service Exposure

MetalLB provides load-balancing functionality for Kubernetes services.

Service exposure should be controlled according to application requirements.

Recommended practices:

- Expose only services that require external access.
- Prefer controlled gateway or ingress paths.
- Avoid unnecessary LoadBalancer services.
- Review assigned external addresses and service ports.
- Restrict administrative interfaces.
- Apply appropriate edge security controls.

External traffic should pass through the intended gateway and security layers rather than exposing application workloads directly.

## 6. Kubernetes Workload Security

Application workloads should run with minimum required privileges.

Recommended controls include:

- Run containers as non-root where supported.
- Disable privilege escalation.
- Drop unnecessary Linux capabilities.
- Use read-only root filesystems where practical.
- Avoid privileged containers.
- Avoid unnecessary hostPath mounts.
- Define resource requests and limits.
- Use dedicated service accounts.

Example:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
```

These are recommended controls and should be validated against the application runtime requirements.

See the Container Security documentation for additional workload-level security guidance.

## 7. Secrets Management

Infisical and External Secrets Operator are used to manage and synchronize application secrets.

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

Recommended controls:

- Keep sensitive values outside Git.
- Restrict access to Kubernetes Secret resources.
- Use dedicated identities for external secret access.
- Avoid exposing secrets in logs.
- Review secret synchronization permissions.
- Rotate credentials periodically.
- Avoid granting applications access to secrets they do not require.

Kubernetes Secret objects should also be protected through appropriate API permissions and cluster data-at-rest security configuration.

## 8. Kubernetes Upgrade and Patch Management

Kubernetes components and node operating systems should be maintained to receive security updates.

Recommended practices:

- Track supported Kubernetes releases.
- Plan cluster upgrades.
- Review Kubernetes security advisories.
- Keep CNI and cluster add-ons updated.
- Patch node operating systems.
- Test upgrades in non-production environments.
- Validate application compatibility after upgrades.
- Maintain an appropriate recovery plan.

Cluster and add-on versions should be managed consistently and reviewed as part of infrastructure maintenance.

## 9. GitOps and Deployment Security

Argo CD is used to manage application deployment through GitOps.

The desired application state is maintained in Git and reconciled by Argo CD.

Security considerations:

- Restrict GitOps repository write access.
- Require review for sensitive manifest changes.
- Protect Argo CD administrative access.
- Use least-privilege Argo CD roles.
- Avoid committing plaintext secrets.
- Review application source and destination configuration.
- Monitor synchronization and deployment failures.

Codefresh updates the GitOps repository as part of the application release workflow.

## 10. Resource Governance

Resource governance helps prevent workloads from exhausting cluster resources.

Recommended controls:

- Define CPU and memory requests.
- Define suitable memory limits.
- Use namespace ResourceQuotas where appropriate.
- Use LimitRanges where appropriate.
- Monitor node and pod resource usage.
- Investigate unexpected restarts and OOMKilled events.
- Review workloads with excessive resource consumption.

Resource settings should be based on observed application behaviour and performance testing.

## 11. Observability and Auditability

Datadog is used for Kubernetes observability.

Monitoring should cover both operational health and security-relevant events.

Relevant areas include:

- Node and cluster health.
- Pod and container restarts.
- Resource utilization.
- Deployment and synchronization events.
- Kubernetes API activity where audit logging is enabled.
- Unexpected workload changes.
- Network and service behaviour.

The availability of a monitoring agent does not automatically establish complete Kubernetes audit-log coverage or runtime threat detection. These capabilities should be validated separately.

## Security Validation Checklist

- [ ] Kubernetes API access is restricted.
- [ ] Authentication is configured for administrative access.
- [ ] RBAC permissions follow least privilege.
- [ ] Administrator access is limited.
- [ ] Kubeconfig files are protected.
- [ ] NetworkPolicies are evaluated and enforced where required.
- [ ] External service exposure is reviewed.
- [ ] Workloads run with minimum required privileges.
- [ ] Privileged containers are restricted.
- [ ] Resource requests and limits are configured.
- [ ] Secrets are managed through an approved secrets workflow.
- [ ] Kubernetes and add-ons receive security updates.
- [ ] GitOps access is restricted.
- [ ] Cluster and workload observability is maintained.
- [ ] Kubernetes audit-log coverage is reviewed.

## Implementation Status

| Capability | Status |
|---|---|
| Kubernetes clusters | Implemented |
| OIDC-based Kubernetes access | Configured |
| Authentik integration | Implemented |
| Calico networking | Deployed |
| MetalLB load balancing | Deployed |
| Argo CD GitOps | Implemented |
| Infisical integration | Implemented |
| External Secrets Operator | Deployed |
| Datadog observability | Implemented |
| RBAC least-privilege review | Requires validation |
| NetworkPolicy enforcement | Requires validation |
| Pod Security Standards enforcement | Not confirmed |
| Kubernetes audit logging | Requires validation |
| Node patch-management process | Requires validation |
| Runtime threat detection | Covered separately under Runtime Security |

## Related Documentation

- [Infrastructure Security](README.md)
- [Terraform Infrastructure Security](terraform-security.md)
- [Container Security](../container-security/README.md)
- [Kubernetes Workload Security](../container-security/kubernetes-workload-security.md)

## Security Principle

Kubernetes security requires protection at multiple layers.

The API server, identities, RBAC permissions, network paths, workload configuration, secrets, and node environment must work together to protect the cluster.

Infrastructure security should be continuously reviewed as the Kubernetes platform and application workloads evolve.
