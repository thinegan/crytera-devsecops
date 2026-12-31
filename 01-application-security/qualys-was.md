# External Web Application Scanning with Qualys WAS

![Qualys WAS](../diagrams/qualys-scan.png)

## Overview

Qualys Web Application Scanning (WAS) is evaluated and used as an additional option for external web application security scanning.

Qualys WAS provides automated scanning of web applications from an external perspective. It helps identify common web application vulnerabilities, application weaknesses, and security configuration issues.

Authenticated scanning was successfully established using a Selenium-based setup script. This allows the scanning workflow to authenticate against the target application before performing authenticated security checks.

This evaluation is separate from the OWASP ZAP DAST integration in the Codefresh pipeline.

## Tooling

| Component | Details |
|---|---|
| Product | Qualys Web Application Scanning (WAS) |
| Scan type | External web application vulnerability scanning |
| Target | Authorized staging web application |
| Edition evaluated | Qualys WAS Community Edition |
| Authentication | Successfully established using a Selenium setup script |
| Codefresh integration | Not integrated |
| API access | Restricted by Community Edition account limitations |

## Purpose

The purpose of using Qualys WAS is to provide additional external web application security coverage alongside the existing application security controls.

The intended coverage includes:

- External application vulnerability discovery.
- Automated crawling of accessible application paths.
- Authenticated application scanning.
- HTTP request and response analysis.
- Detection of common web application security weaknesses.
- Identification of sensitive information exposure.
- Reporting of identified findings for security review.

Qualys WAS is an automated vulnerability scanning solution. It should not be described as an independent manual penetration test.

## Authentication Setup

Authenticated scanning was successfully configured using a Selenium-based setup script.

The Selenium script establishes the required authenticated application session, allowing the scanning workflow to access application areas that would otherwise require login.

This improves scan coverage by allowing the scanner to assess authenticated application functionality rather than limiting testing to publicly accessible pages.

Authentication success should be distinguished from API availability. The successful Selenium authentication setup does not remove the Community Edition API access limitation.

## Scan Configuration

The following scan parameters were configured for the evaluation.

### Scan Parameters

| Category | Parameter | Configuration |
|---|---|---|
| General Settings | Form Submission | GET and POST |
| General Settings | Form Crawl Scope | Do not include form action URI in uniqueness calculation |
| General Settings | Maximum links to test in scope | 200 |
| General Settings | User Agent | Default (`-`) |
| General Settings | Request Parameter Set | Initial Parameters |
| General Settings | Document Type | Ignore common binary files |
| Crawl Settings | Enhanced Crawling | Enabled |
| Crawl Settings | SmartScan | Enabled |
| Crawl Settings | SmartScan Depth | 5 |
| Behavior Settings | Timeout Error Threshold | 100 |
| Behavior Settings | Unexpected Error Threshold | 300 |
| Performance Settings | Performance Setting | Pre-defined |
| Performance Settings | Scan Intensity | Medium |
| Performance Settings | HTTP Threads | 5 |
| Bruteforce Settings | Use Password For Bruteforcing | Enabled |
| Bruteforce Settings | Type | System List |
| Bruteforce Settings | Intensity | Exhaustive |

### Search Criteria

| Category | Parameter | Configuration |
|---|---|---|
| Detection Scope | Detection | Everything |
| Detection Scope | Include additional XSS payloads | Exclude |
| Sensitive Content | Credit Card Numbers | Enabled |
| Sensitive Content | Social Security Numbers (US) | Enabled |
| Sensitive Content | Custom Contents | Disabled |
| Keywords URL Search | Keyword Search | Disabled |

These settings define the crawl scope, scan behaviour, detection coverage, and performance characteristics used during the evaluation.

The configured scan intensity and exhaustive bruteforce setting should be used only against authorized targets, with appropriate consideration for application availability and account lockout policies.

## Evaluation Findings

### Authenticated Scanning

Authenticated scanning was successfully established using the Selenium-based setup script.

This resolved the earlier authentication issue and enabled authenticated application coverage for the configured scan workflow.

Successful authentication demonstrates that the application login workflow can be completed. It does not, by itself, establish that every authenticated application feature or endpoint was successfully crawled and tested.

### API Access

The Qualys WAS API returned an authorization response indicating that API access was not available to the Community Edition customer account.

This prevented the planned API-based integration and automated retrieval of scan results.

The limitation affects API-driven automation and reporting, not the ability to configure and execute scans through the available Qualys interface.

### Codefresh Integration

Qualys WAS is not currently included in the supplied Codefresh pipeline.

The existing automated DAST integration uses OWASP ZAP instead.

Qualys WAS remains a separate external scanning workflow.

## Relationship with OWASP ZAP

Qualys WAS and OWASP ZAP both support dynamic web application security testing, but they are separate tools and workflows.

| Area | OWASP ZAP | Qualys WAS |
|---|---|---|
| Usage in this project | Integrated DAST | External DAST evaluation |
| Execution | Codefresh post-deployment step | Separate Qualys scanning workflow |
| Authentication | Authenticated scan workflow configured | Selenium-based authentication setup successfully established |
| Scan configuration | Defined in the Codefresh workflow | Configured through Qualys WAS scan settings |
| Reporting | Datadog integration | No automated pipeline reporting integration |
| CI/CD integration | Yes | No |
| API-based automation | Supported by the existing integration | Blocked by Community Edition API access limitation |

Qualys WAS complements OWASP ZAP by providing an additional external scanning perspective. It does not replace the existing integrated ZAP workflow.

## Scanning Is Not Penetration Testing

Automated web application scanning and penetration testing are not interchangeable.

Automated scanners identify potential vulnerabilities using configured crawling, checks, and detection rules.

An independent manual penetration test involves human-led investigation, validation, and testing of application behaviour and attack paths.

Qualys WAS findings should therefore be described as automated scan results, not as proof that an independent penetration test has been completed.

## Implementation Status

| Capability | Status |
|---|---|
| Qualys WAS evaluated | Yes |
| External web application scanning | Configured |
| Selenium-based authentication setup | Successful |
| Authenticated scanning workflow | Established |
| Scan parameters configured | Yes |
| API-based result retrieval | Blocked by Community Edition access limitation |
| Codefresh integration | Not implemented |
| Datadog reporting | Not implemented |
| Independent manual penetration test | Not covered |

## Conclusion

Qualys WAS provides an additional external web application security scanning capability alongside the existing OWASP ZAP DAST integration.

The Selenium-based setup successfully established application authentication for the Qualys scanning workflow. The scan configuration defines the crawling scope, detection settings, scan intensity, and sensitive-content checks used during the evaluation.

However, the Community Edition API restriction prevents the intended API-based integration and automated retrieval of scan results.

Qualys WAS is therefore documented as a separately configured external DAST capability, rather than an integrated Codefresh security control.

OWASP ZAP remains the integrated DAST scanner in the MailCamp Codefresh pipeline.
