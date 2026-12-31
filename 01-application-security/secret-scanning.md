# Secret Scanning with Gitleaks

## Overview

Gitleaks is used in the MailCamp CI/CD pipeline to detect potential secrets and credentials committed to the source code repository.

The scan runs as part of the security scanning stage in Codefresh, before the application is released.

## Tooling

| Component | Configuration |
|---|---|
| Scanner | Gitleaks |
| Container image | `zricethezav/gitleaks:latest` |
| Configuration | `.gitleaks.toml` |
| Scan target | Repository working directory |
| Report handling | Redacted findings in pipeline output |
| Pipeline | Codefresh |
| Branch condition | `master` |

## Codefresh Integration

The pipeline executes Gitleaks against the cloned repository:

```bash
gitleaks dir . \
  --config .gitleaks.toml \
  --verbose \
  --redact \
  --exit-code 1
```

### Command options

| Option | Purpose |
|---|---|
| `dir .` | Scan the repository directory |
| `--config .gitleaks.toml` | Use the repository's Gitleaks configuration |
| `--verbose` | Display detailed scan information |
| `--redact` | Redact detected secret values in output |
| `--exit-code 1` | Return a non-zero exit code when findings are detected |

The pipeline runs this step on the `master` branch when the security scanning stage is executed.

## What It Detects

Gitleaks helps identify accidentally committed sensitive material, including:

- API keys and access tokens
- Passwords and credentials
- Private keys
- Cloud provider credentials
- Database connection secrets
- Other patterns matching configured secret detectors

Detection depends on Gitleaks' built-in rules and the repository's `.gitleaks.toml` configuration.

## Pipeline Behaviour

The Gitleaks command is configured to return a non-zero exit code when it detects findings.

This makes secret scanning a pipeline security check rather than simply a reporting activity.

The actual pipeline outcome also depends on Codefresh stage and failure-handling behaviour.

## Operational Considerations

- Keep `.gitleaks.toml` under version control.
- Avoid placing real credentials in test fixtures or documentation.
- Use `--redact` to reduce the risk of exposing detected values in CI logs.
- Review findings before adding any allowlist or exception.
- Rotate credentials if a real secret has been committed; removing it from the latest commit does not invalidate an exposed credential.
- Use a secrets manager and inject secrets at runtime instead of storing them in source code.

## Implementation Status

| Capability | Status |
|---|---|
| Gitleaks in Codefresh | Implemented |
| Repository scanning | Implemented |
| Custom configuration file | Configured |
| Redacted scan output | Configured |
| Pipeline failure on findings | Configured through exit code |
| Centralized Datadog reporting | Not shown in the supplied pipeline |

## Scope

This document covers repository secret detection using Gitleaks.

Runtime secret storage and delivery are covered separately under Infrastructure Security.