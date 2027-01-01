# DevSecOps Engineering

Practical documentation of DevSecOps implementation, security automation, architecture, and operational security practices within the Crytera engineering environment.

This repository documents how security is integrated into the software delivery lifecycle, from source-code analysis and container vulnerability scanning to infrastructure protection and runtime threat detection.

The documentation is based on an existing Codefresh CI/CD pipeline and its associated security tooling. It focuses on actual implementation, engineering decisions, operational experience, known limitations, and continuous security improvements.

## Security Domains

The DevSecOps implementation is organized into four security domains.

### 1. Application Security

Application Security focuses on identifying vulnerabilities in source code, third-party dependencies, exposed web applications, and application components.

**Implemented pipeline controls:**

| Control | Technology | Purpose |
|---|---|---|
| Secret Detection | Gitleaks | Detect accidentally committed secrets |
| Static Analysis | Snyk Code | Identify source-code vulnerabilities |
| Static Analysis | SonarQube | Source-code analysis and quality gate |
| Dependency Scanning | Composer Audit | Identify vulnerable PHP dependencies |
| Dynamic Analysis | OWASP ZAP | Authenticated testing of the running application |

**Additional assessment:**

- Qualys Web Application Scanning (WAS) — evaluated for external web application vulnerability scanning.

**Documentation:** [01-application-security](01-application-security/README.md)

### 2. Container Security

Container Security focuses on building, assessing, distributing, and operating secure container images.

**Implemented pipeline controls:**

| Control | Technology | Purpose |
|---|---|---|
| Image Build | Docker | Build separate PHP and Nginx images |
| Container Vulnerability Scanning | Snyk Container | Identify vulnerabilities in container images |
| Container Monitoring | Snyk Container Monitor | Monitor image vulnerabilities |
| Image Distribution | Private Container Registry | Store application container images |

Container security documentation also covers image lifecycle management, base image maintenance, Dockerfile security, container hardening, and Kubernetes workload security.

**Documentation:** [02-container-security](02-container-security/README.md)

### 3. Infrastructure Security

Infrastructure Security focuses on protecting infrastructure provisioning, Kubernetes platforms, deployment workflows, identity, and secrets.

**Technologies and workflows:**

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| Checkov | Terraform IaC security scanning |
| Atlantis | Terraform plan and apply workflow |
| Kubernetes | Container orchestration and workload platform |
| Argo CD | GitOps-based deployment management |
| Infisical | Centralized secrets management |
| External Secrets Operator | Synchronize external secrets into Kubernetes |

**Documentation:** [03-infrastructure-security](03-infrastructure-security/README.md)

### 4. Runtime Security

Runtime Security focuses on protecting applications and infrastructure after deployment through edge protection, traffic inspection, threat detection, and centralized security monitoring.

**Technologies and workflows:**

| Technology | Purpose |
|---|---|
| Cloudflare | Edge protection and traffic filtering |
| Envoy Gateway | Kubernetes gateway and traffic management |
| Coraza WAF | Web application firewall |
| OWASP CRS | Common web attack detection rules |
| CrowdSec | Threat detection and response |
| Datadog | Security telemetry, monitoring, and investigation |

**Documentation:** [04-runtime-security](04-runtime-security/README.md)

## CI/CD Security Integration

Codefresh is used to orchestrate application builds, automated tests, security scans, image distribution, and deployment workflows.

The existing pipeline integrates security testing into the application delivery process.

### Pipeline Execution

```text
Source Repository
       |
       v
Prepare and Build
       |
       +---- Build PHP Image
       |
       +---- Build Nginx Image
       |
       v
Push Images to Private Registry
       |
       v
Application Testing
       |
       +---- PHPUnit and Coverage
       |
       v
Security Scanning
       |
       +---- Gitleaks
       +---- Snyk Code (SAST)
       +---- SonarQube (SAST)
       +---- Composer Audit (SCA)
       +---- Snyk Container Scanning
       |
       v
Security Telemetry
       |
       +---- Datadog
       |
       v
GitOps Manifest Update
       |
       v
Helm Validation
       |
       v
Staging Deployment
       |
       +---- OWASP ZAP Authenticated DAST
       |
       +---- k6 Performance Testing
       |
       v
Test Results and Reporting
       |
       +---- Datadog Security Findings
       |
       +---- Rollback on Configured k6 Failure
```

The pipeline separates pre-deployment security scanning from post-deployment application testing.

Pre-deployment scans assess source code, dependencies, and container images. OWASP ZAP performs authenticated DAST against the deployed staging application.

### Security Findings and Observability

Datadog is used as the centralized destination for security scan telemetry.

The pipeline exports results from:

- Snyk Container
- Snyk Code
- SonarQube
- Composer Audit
- OWASP ZAP

The objective is to make security findings available beyond individual CI/CD executions, supporting visibility, investigation, and continuous improvement.

Exporting findings does not automatically mean that vulnerabilities are remediated or that every finding blocks deployment. Pipeline enforcement is documented separately for each scanner.

## Security Architecture

```mermaid
flowchart TB

    subgraph APP["1. APPLICATION SECURITY"]
        direction TB
        A1["Gitleaks"]
        A2["Snyk Code"]
        A3["SonarQube"]
        A4["Composer Audit"]
        A5["OWASP ZAP"]
        A6["Qualys WAS"]

        A1 ~~~ A2
        A2 ~~~ A3
        A3 ~~~ A4
        A4 ~~~ A5
        A5 ~~~ A6
    end

    subgraph CON["2. CONTAINER SECURITY"]
        direction TB
        B1["Docker Build"]
        B2["Snyk Container"]
        B3["Private Registry"]
        B4["Kubernetes Workloads"]

        B1 --> B2
        B2 --> B3
        B3 --> B4
    end

    subgraph INF["3. INFRASTRUCTURE SECURITY"]
        direction TB
        C1["Terraform"]
        C2["Checkov"]
        C3["Atlantis"]
        C4["Kubernetes"]
        C5["Argo CD"]
        C6["Infisical / External Secrets Operator"]

        C1 ~~~ C2
        C2 ~~~ C3
        C3 ~~~ C4
        C4 ~~~ C5
        C5 ~~~ C6
    end

    subgraph RUN["4. RUNTIME SECURITY"]
        direction TB
        D1["Cloudflare"]
        D2["Envoy Gateway"]
        D3["Coraza WAF"]
        D4["CrowdSec"]

        D1 --> D2
        D2 --> D3
        D3 ~~~ D4
    end

    subgraph OBS["CENTRALIZED SECURITY OBSERVABILITY"]
        E["Datadog"]
    end

    APP ~~~ CON
    CON ~~~ INF
    INF ~~~ RUN

    A6 -.-> E
    B4 -.-> E
    C6 -.-> E
    D4 -.-> E

    classDef app fill:#263B57,color:#fff,stroke:#52769C,stroke-width:1px
    classDef container fill:#285348,color:#fff,stroke:#4E927C,stroke-width:1px
    classDef infra fill:#55436E,color:#fff,stroke:#9275B4,stroke-width:1px
    classDef runtime fill:#654B32,color:#fff,stroke:#AD8155,stroke-width:1px
    classDef observability fill:#344C58,color:#fff,stroke:#6D9EAD,stroke-width:2px

    class A1,A2,A3,A4,A5,A6 app
    class B1,B2,B3,B4 container
    class C1,C2,C3,C4,C5,C6 infra
    class D1,D2,D3,D4 runtime
    class E observability
```

*This diagram represents the overall security architecture and intended integration. It does not imply that every tool or telemetry integration is fully operational.*

## Implementation Status

The documentation distinguishes implementation status to provide an accurate view of the security posture.

| Status | Definition |
|---|---|
| Implemented | Integrated into the environment or pipeline |
| Partially implemented | Operational, but coverage or integration remains incomplete |
| Under validation | Requires further testing or verification |
| Evaluated | Assessed but not necessarily integrated |
| Planned | Identified as a future improvement |

Known limitations, outstanding findings, and incomplete integrations are documented transparently.

## Repository Structure

The repository uses numbered directories to organize the four DevSecOps security domains in a consistent order.

```text
crytera-devsecops/
│
├── .gitignore
├── README.md
│
├── 01-application-security/
│   ├── README.md
│   ├── dast-owasp-zap.md
│   ├── dependency-scanning.md
│   ├── qualys-was.md
│   ├── sast-sonarqube.md
│   ├── secret-scanning.md
│   └── snyk-code.md
│
├── 02-container-security/
│   ├── README.md
│   ├── container-hardening.md
│   ├── docker-image-security.md
│   ├── kubernetes-workload-security.md
│   ├── sbom.md
│   └── snyk-container-scanning.md
│
├── 03-infrastructure-security/
│   ├── README.md
│   ├── gitops-security.md
│   ├── kubernetes-security.md
│   ├── secrets-management.md
│   └── terraform-security.md
│
├── 04-runtime-security/
│   ├── README.md
│   ├── cloudflare-security.md
│   ├── coraza-waf.md
│   ├── crowdsec.md
│   ├── datadog-monitoring.md
│   └── envoy-gateway.md
│
└── diagrams/
    ├── cloudflare-security-events.png
    ├── coraza-waf-event.png
    ├── crowdsec-security-events.png
    ├── dast-zap-dashboard.png
    ├── envoy-gateway-event.png
    ├── MailCamp Security Architecture Infographic.webp
    ├── owasp-zap-dast-dashboard.png
    ├── qualys-report.png
    ├── qualys-scan.png
    ├── sbom-dashboard.png
    ├── secret-infisical.png
    ├── snyk-dashboard.png
    ├── snyk-sast-dashboard.png
    ├── snyk-security-dashboard.png
    ├── sonarqube-composer-dashboard.png
    └── sonarqube-dashboard.png
```

The `diagrams/` directory contains shared architecture diagrams, security event examples, dashboards, and implementation evidence used across the four security domains.

Individual domain directories contain their own README files and technical documentation.

## Engineering Principles

1. **Security throughout the lifecycle** — integrate security into development, build, deployment, and runtime operations.
2. **Automation first** — automate repeatable security checks and vulnerability assessments.
3. **Defense in depth** — use multiple complementary controls across the four security domains.
4. **Least privilege** — restrict access to credentials, infrastructure, applications, and deployment operations.
5. **Centralized visibility** — collect security findings and operational events for investigation.
6. **Evidence-based security** — distinguish verified controls from assumptions and planned improvements.
7. **Continuous improvement** — use security findings and operational experience to improve the security posture.

## Scope and Disclosure

This repository is intended for technical documentation and engineering knowledge sharing.

Sensitive operational information is intentionally excluded, including credentials, tokens, private keys, internal IP addresses, private infrastructure endpoints, and confidential configuration values.

Environment-specific examples may be generalized to protect internal infrastructure.

---

**Security Domains:** Application Security · Container Security · Infrastructure Security · Runtime Security

**CI/CD Platform:** Codefresh

**Security Observability:** Datadog
