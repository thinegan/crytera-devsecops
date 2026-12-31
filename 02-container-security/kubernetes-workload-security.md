# Kubernetes Workload Security

## Overview

Kubernetes Workload Security focuses on securing the containers and applications running inside a Kubernetes cluster.

Docker image scanning helps identify vulnerabilities before deployment. Kubernetes workload security adds controls around runtime privileges, service accounts, resource consumption, networking, and access to secrets.

The MailCamp application is deployed through a GitOps workflow using Argo CD.

Infrastructure and workload security controls should be applied through version-controlled Kubernetes manifests and Helm values.

## Deployment Architecture

The deployment workflow follows this general model:

```text
             Codefresh CI/CD
                    |
             Build and Scan
              Docker Images
                    |
              GitOps Update
                    |
              Git Repository
                    |
                 Argo CD
                    |
           Kubernetes Cluster
                    |
             MailCamp Workload
              +-----------+
              |           |
           PHP-FPM      Nginx
```

Argo CD reconciles the Kubernetes deployment from the GitOps repository.

This provides a version-controlled deployment workflow and separates application build activities from cluster deployment management.

## 1. Workload Isolation

Deploy application workloads into dedicated Kubernetes namespaces.

Namespace isolation helps organize workloads and provides a boundary for applying Kubernetes policies and access controls.

Recommended practices:

- Use separate namespaces for different environments or applications.
- Avoid deploying application workloads into system namespaces.
- Apply namespace-level resource quotas where appropriate.
- Restrict access to namespace resources through RBAC.
- Avoid granting application workloads unnecessary cluster-wide permissions.

MailCamp uses dedicated namespaces for its application environments.

## 2. Container Security Context

Kubernetes security contexts define privilege and filesystem-related settings for containers and pods.

Recommended settings include:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
```

The example is a hardening baseline, not a confirmed copy of the current MailCamp workload configuration.

Validate compatibility before applying it.

For example, PHP-FPM and Nginx may require specific writable directories, user IDs, permissions, or capabilities depending on the image configuration.

Where a container requires writable paths, provide dedicated writable volumes rather than making the entire root filesystem writable.

## 3. Service Account Security

Kubernetes service accounts provide workload identities for accessing the Kubernetes API.

Recommended practices:

- Use dedicated service accounts for workloads that need API access.
- Avoid granting broad permissions to application service accounts.
- Set `automountServiceAccountToken: false` when the workload does not need Kubernetes API access.
- Use namespace-scoped Role and RoleBinding resources where possible.
- Review service account permissions regularly.

Example:

```yaml
spec:
  automountServiceAccountToken: false
```

Only enable service account token mounting when the application or an associated component requires it.

## 4. RBAC and Access Control

Role-Based Access Control (RBAC) restricts what users, service accounts, and automation components can do in the cluster.

Recommended controls:

- Follow least-privilege access.
- Prefer namespace-scoped roles over cluster-wide roles.
- Avoid granting `cluster-admin` unnecessarily.
- Separate human access from workload identities.
- Review permissions granted to GitOps controllers and deployment automation.
- Audit changes to sensitive roles and bindings.

Argo CD access should be controlled through the configured identity and access management integration.

## 5. Secrets Management

Sensitive application configuration should not be stored as plaintext in Git repositories.

The infrastructure uses Infisical and External Secrets Operator (ESO) for secrets management and Kubernetes secret synchronization.

The intended workflow is:

```text
       Infisical
           |
    External Secrets
       Operator
           |
   Kubernetes Secret
           |
   Application Pod
```

Recommended practices:

- Keep secret values in the external secrets manager.
- Synchronize only the secrets required by each workload.
- Restrict access to Kubernetes Secret resources.
- Avoid exposing secret values in logs or deployment output.
- Rotate credentials periodically.
- Avoid placing secret values directly in Helm values or Git manifests.

The External Secrets Operator configuration and access permissions should be reviewed as part of the cluster security process.

## 6. Network Policies

Kubernetes NetworkPolicies can restrict traffic between pods and namespaces.

Recommended controls include:

- Define permitted ingress traffic.
- Define permitted egress traffic.
- Restrict application access to only required dependencies.
- Avoid unrestricted pod-to-pod communication.
- Validate that the installed CNI supports the intended NetworkPolicy behaviour.

A default-deny policy can be used as a starting point, followed by explicit allow rules for required application traffic.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

This is an example baseline only. Applying it without corresponding allow policies may interrupt application traffic, DNS resolution, monitoring, and other required services.

## 7. Resource Requests and Limits

Resource requests and limits help prevent workloads from consuming excessive cluster resources.

Recommended practices:

- Define CPU and memory requests.
- Define appropriate memory limits.
- Set CPU limits where required by workload behaviour and cluster policy.
- Monitor resource consumption.
- Review restart and OOMKilled events.
- Use namespace resource quotas where appropriate.

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 512Mi
```

These values are illustrative only. Production resource settings should be based on measured application behaviour and load testing.

## 8. Pod Security Standards

Kubernetes Pod Security Standards provide a baseline for restricting potentially dangerous pod configurations.

The Restricted profile is a useful target for application workloads where compatible.

Review workloads for:

- Privileged containers.
- Host network access.
- Host PID and IPC namespaces.
- HostPath volume mounts.
- Unrestricted Linux capabilities.
- Root execution.
- Privilege escalation.
- Writable root filesystems.

Apply Pod Security Admission labels or equivalent policy enforcement only after validating application and platform compatibility.

## 9. Image Security and Deployment

Kubernetes workloads should use trusted, scanned images.

The MailCamp Codefresh pipeline performs Snyk Container scanning on the PHP and Nginx images before the GitOps release workflow.

Recommended additional controls include:

- Deploy images using immutable digests where practical.
- Restrict which registries workloads can pull from.
- Verify image signatures before admission.
- Prevent deployment of unapproved images.
- Track the source revision associated with each deployed image.

Image signing and admission verification are not documented as implemented in the current pipeline.

## 10. Observability and Runtime Visibility

Workload security should be supported by monitoring and logging.

The Kubernetes environment uses Datadog for observability.

Recommended monitoring areas include:

- Container restarts.
- OOMKilled events.
- Unexpected pod creation.
- Privileged workload deployment.
- Unexpected network traffic.
- Kubernetes API access.
- Workload failures and suspicious behaviour.

Monitoring provides visibility but does not replace preventive controls such as RBAC, NetworkPolicies, and Pod Security Standards.

## 11. GitOps Security

Argo CD deploys workloads from the GitOps repository.

Recommended GitOps security practices:

- Protect the GitOps repository with branch protection.
- Require review for sensitive deployment changes.
- Restrict who can modify production manifests.
- Avoid committing secrets.
- Keep deployment changes auditable.
- Restrict Argo CD permissions.
- Separate application deployment permissions from cluster administration.

The Git repository should remain the source of truth for the desired application deployment state.

## Security Validation Checklist

- [ ] Application workloads use dedicated namespaces.
- [ ] Workloads run with least privilege.
- [ ] Containers run as non-root where supported.
- [ ] Privilege escalation is disabled where compatible.
- [ ] Unnecessary Linux capabilities are dropped.
- [ ] Root filesystem is read-only where practical.
- [ ] Service account token mounting is disabled when unnecessary.
- [ ] RBAC follows least-privilege principles.
- [ ] Secrets are managed through an approved secrets manager.
- [ ] NetworkPolicies restrict unnecessary traffic.
- [ ] CPU and memory requests and limits are defined.
- [ ] Pod Security Standards are evaluated and enforced.
- [ ] Container images are scanned before deployment.
- [ ] GitOps repository access is restricted.
- [ ] Workload events and resource usage are monitored.

## Related Documentation

- [Container Security](README.md)
- [Docker Image Security](docker-image-security.md)
- [Container Hardening](container-hardening.md)
- [Snyk Container Scanning](snyk-container-scanning.md)
- [Infrastructure Security](../infrastructure-security/README.md)
- [Runtime Security](../runtime-security/README.md)

## Security Principle

Kubernetes workload security extends beyond the container image.

Secure workloads require least-privilege execution, controlled access to secrets, restricted network communication, resource governance, and continuous monitoring.

These controls should be managed through version-controlled deployment configuration and validated against the application's operational requirements.
