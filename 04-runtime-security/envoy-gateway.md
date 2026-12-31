# Envoy Gateway

![Envoy Gateway](../diagrams/envoy-gateway-event.png)

Envoy Gateway provides the Kubernetes ingress and traffic-management layer for the application. It receives inbound traffic from the external edge layer and routes requests to the appropriate Kubernetes services.

## Objectives

- Provide a centralized ingress gateway.
- Manage HTTP and HTTPS routing.
- Apply gateway-level traffic policies.
- Integrate request inspection through the WAF layer.
- Provide a consistent entry point for application workloads.

## Architecture

The intended inbound request flow is:

1. A client sends a request to the application hostname.
2. Cloudflare processes the request at the edge.
3. The request reaches the Envoy Gateway ingress layer.
4. Envoy Gateway evaluates the configured routing and gateway policies.
5. The request is forwarded to the matching Kubernetes service.
6. Application and gateway logs provide operational visibility.

Coraza is integrated as the WAF component in the gateway security design. Its inspection and enforcement behavior depends on the deployed gateway and WAF configuration.

## Gateway Configuration

Envoy Gateway uses Kubernetes Gateway API resources to define ingress behavior.

Relevant resources may include:

- `Gateway` – defines the gateway listener and entry point.
- `HTTPRoute` – defines hostname, path, and request-routing rules.
- Gateway policies – configure supported gateway behavior and security integrations.

The actual deployed resources should be treated as the source of truth for listener, routing, TLS, and policy configuration.

## Security Considerations

### TLS

Verify that TLS is configured correctly between the external edge and the origin gateway.

Review:

- Listener configuration.
- Certificate lifecycle and renewal.
- TLS protocol and cipher policy.
- Whether traffic between Cloudflare and the origin is encrypted.
- Whether the origin accepts traffic only through intended paths.

### Routing

Review HTTPRoute resources to ensure:

- Only intended hostnames are exposed.
- Paths are routed to the correct services.
- Unnecessary routes are not published.
- Default and fallback behavior is understood.
- Internal services are not unintentionally exposed.

### WAF Integration

The gateway security design includes Coraza and OWASP Core Rule Set inspection.

WAF policy behavior should be tested with representative requests. Do not assume that a configured integration is blocking traffic until enforcement has been verified.

### Logging and Monitoring

Gateway logs are useful for:

- Investigating HTTP response codes.
- Identifying repeated client requests.
- Troubleshooting routing failures.
- Providing input to threat-detection systems.
- Correlating gateway activity with application events.

Ensure that log parsing preserves the original request and client metadata accurately. Incorrect parsing can affect downstream security detection.

## Operational Considerations

- Keep Envoy Gateway and its dependencies updated.
- Review Gateway API and HTTPRoute changes.
- Validate routing after application deployments.
- Test TLS and origin connectivity after certificate changes.
- Monitor gateway health and upstream failures.
- Validate log parsing before relying on gateway events for threat detection.
- Test WAF behavior after gateway or policy upgrades.

## Implementation Status

Envoy Gateway is deployed as the Kubernetes ingress layer. Coraza integration and CrowdSec log processing are part of the runtime security environment; individual policy behavior, log parsing, and enforcement paths require validation.
