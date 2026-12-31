# Cloudflare Security

![Cloudflare Security](../diagrams/cloudflare-security-events.png)

Cloudflare provides the external edge layer for the MailCamp application. It acts as the public-facing proxy and provides traffic-management and security capabilities before requests reach the application infrastructure.

## Objectives

- Protect the application origin from unnecessary direct exposure.
- Apply edge-level traffic filtering and access controls.
- Manage DNS and proxied application traffic.
- Restrict access to selected resources where required.
- Provide an additional security layer in front of the Kubernetes ingress gateway.

## Architecture

The request path is designed around the following layers:

1. Client sends an HTTP or HTTPS request to the application hostname.
2. Cloudflare receives and processes the proxied request.
3. Cloudflare applies the configured edge security and traffic rules.
4. Permitted requests are forwarded to the origin ingress layer.
5. Envoy Gateway routes traffic to the appropriate Kubernetes service.

Cloudflare and the origin gateway provide separate security boundaries. Origin access restrictions should ensure that application traffic cannot bypass the intended edge controls.

## Edge Security Controls

### DNS and Proxy

Cloudflare manages the public DNS and proxy configuration for the application.

The proxy layer provides a controlled entry point between clients and the origin infrastructure.

### IP-Based Access Controls

Cloudflare rules can restrict access based on source IP addresses.

A home IP allowlist automation is used to maintain an allowlisted address through a Cloudflare rule. The automation should use protected API credentials and avoid exposing those credentials in logs or source control.

The allowlist is an access-control mechanism, not a replacement for application authentication.

### Traffic Filtering

Cloudflare provides edge-level filtering capabilities that can be used to control unwanted traffic before it reaches the origin.

The active rule configuration should be reviewed to confirm:

- Which hostnames and paths are covered.
- Whether rules are configured to block, challenge, or allow requests.
- Whether trusted monitoring and load-testing traffic is handled intentionally.
- Whether origin access can be reached through an alternate route.

## Operational Considerations

- Keep Cloudflare API credentials in a protected secret store.
- Apply least-privilege permissions to automation tokens.
- Review firewall and custom-rule changes before deployment.
- Monitor blocked and challenged requests.
- Avoid broad allow rules that unintentionally bypass security controls.
- Verify origin restrictions after DNS, ingress, or network changes.
- Keep allowlist automation auditable and handle API failures safely.

## Validation

The following should be verified against the active Cloudflare configuration:

- Proxy status for application DNS records.
- Origin access restrictions.
- Firewall and custom-rule expressions.
- Rule actions and ordering.
- API token scope and rotation.
- Logging and alerting coverage.

## Implementation Status

Cloudflare is used as the application edge layer, and IP allowlist automation is maintained. The exact rule coverage, enforcement behavior, and origin restriction configuration should be validated against the live zone.
