# Application Security

Application Security focuses on identifying and managing security vulnerabilities throughout the application development lifecycle.

The Crytera application security implementation integrates automated source-code analysis, dependency auditing, secret detection, and dynamic application security testing into the Codefresh CI/CD pipeline.

The objective is to identify security issues as early as possible, provide visibility into findings, and improve application security through continuous assessment.

## Security Controls

### Static Application Security Testing (SAST)

Static analysis identifies potential security vulnerabilities and code-quality issues without executing the application.

| Tool | Purpose | Implementation |
|---|---|---|
| SonarQube | Source-code analysis and quality gate enforcement | Integrated into Codefresh |
| Snyk Code | Static application security testing | Integrated into Codefresh |

See:
- [SonarQube SAST](sast-sonarqube.md)
- [Snyk Code SAST](snyk-code.md)

### Software Composition Analysis (SCA)

Dependency scanning identifies known vulnerabilities in third-party libraries and application packages.

| Tool | Purpose | Implementation |
|---|---|---|
| Composer Audit | PHP dependency vulnerability assessment | Integrated into Codefresh |
| Snyk | Additional software security assessment capabilities | Used for source and container scanning |

See:
- [Dependency Scanning](dependency-scanning.md)

### Secret Detection

Secret scanning identifies credentials, API keys, tokens, and other sensitive information accidentally committed to source control.

| Tool | Purpose | Implementation |
|---|---|---|
| Gitleaks | Detect exposed secrets in repository content | Integrated into Codefresh |

See:
- [Secret Scanning](secret-scanning.md)

### Dynamic Application Security Testing (DAST)

Dynamic testing assesses the security of a running application by interacting with its exposed endpoints.

| Tool | Purpose | Implementation |
|---|---|---|
| OWASP ZAP | Authenticated web application security testing | Integrated into post-deployment staging pipeline |
| Qualys WAS | External web application vulnerability scanning | Evaluated separately |

OWASP ZAP executes against the deployed staging application. Its findings are exported to Datadog for security visibility and investigation.

Qualys WAS is documented separately because it is not currently integrated into the supplied Codefresh pipeline.

See:
- [OWASP ZAP DAST](dast-owasp-zap.md)
- [Qualys WAS](qualys-was.md)

## CI/CD Integration

Codefresh orchestrates the application security checks as part of the application delivery workflow.

The existing pipeline performs the following activities:

```text
Application Repository
        |
        v
    Codefresh
        |
        v
  Application Testing
        |
        +---- PHPUnit
        |
        v
  Security Scanning
        |
        +---- Gitleaks
        |
        +---- Snyk Code
        |
        +---- SonarQube
        |
        +---- Composer Audit
        |
        v
  Security Telemetry
        |
        +---- Datadog
        |
        v
  GitOps Deployment
        |
        v
  Staging Environment
        |
        +---- OWASP ZAP
        |
        v
  Datadog DAST Findings
```

The source-code, secret, and dependency checks execute before the GitOps deployment update. OWASP ZAP runs after deployment to assess the running staging application.

## Security Findings and Reporting

Datadog acts as the centralized destination for security scan telemetry.

The current pipeline includes reporting integrations for:

- SonarQube
- Snyk Code
- Snyk Container
- Composer Audit
- OWASP ZAP

This provides a centralized view of security findings beyond the individual Codefresh pipeline execution.

The presence of a reporting integration does not necessarily mean every finding blocks the pipeline. Enforcement behavior is determined by the individual scanner configuration and pipeline conditions.

## Implementation Status

| Security control | Tool | Status |
|---|---|---|
| Static analysis | SonarQube | Integrated |
| Static analysis | Snyk Code | Integrated |
| Dependency auditing | Composer Audit | Integrated |
| Secret detection | Gitleaks | Integrated |
| Authenticated DAST | OWASP ZAP | Integrated |
| External web application scanning | Qualys WAS | Evaluated; not integrated into the supplied pipeline |

## Security Engineering Considerations

The application security implementation follows these principles:

1. Integrate automated security testing into CI/CD.
2. Identify vulnerabilities before application deployment wherever possible.
3. Assess third-party dependencies and application source code.
4. Detect accidentally exposed secrets.
5. Perform dynamic testing against deployed applications.
6. Centralize findings for visibility and investigation.
7. Track unresolved findings and continuously improve security coverage.

## Related Documentation

- [SonarQube SAST](sast-sonarqube.md)
- [Snyk Code SAST](snyk-code.md)
- [Dependency Scanning](dependency-scanning.md)
- [Secret Scanning](secret-scanning.md)
- [OWASP ZAP DAST](dast-owasp-zap.md)
- [Qualys WAS](qualys-was.md)

---

**Scope:** Application Security · SAST · SCA · Secret Detection · DAST