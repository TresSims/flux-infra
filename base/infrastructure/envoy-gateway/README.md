# Envoy Gateway

Both clusters use Envoy Gateway as their only public proxy. The HelmRelease here
installs the controller and its CRDs; the data plane is created from the
cluster-specific `EnvoyProxy`.

Cluster-specific `EnvoyProxy` configuration lives under
`clusters/<cluster>/configuration/envoy-gateway/`. The shared `envoy`
GatewayClass, the HTTP-only `public` Gateway, and its `https-redirect`
HTTPRoute live in `shared/` here. Each cluster includes them as a kustomize
component in its `configuration/kustomization.yaml`, which depends on
`infrastructure`, so the CRs are applied after Envoy Gateway's CRDs exist.

The shared manifests use Flux post-build substitution. Set `public_domain` in
each cluster's `cluster-substitutions` ConfigMap (for example
`k8s.deep-thonk.com` or `tres-sims.com`). The listener and redirect route use
`*.${public_domain}`. The class points at the cluster's `EnvoyProxy`, which
must be named `public` in `envoy-gateway-system`.

Each application owns its HTTPS Gateway where its routes live, in the
application's namespace. `mergeGateways: true` on the class-level
`EnvoyProxy` makes every Gateway share one Envoy data plane and the
`envoy-public` Service per cluster, rather than creating a proxy and
LoadBalancer per application.

## TLS

Do not create `Certificate` resources by hand. Annotate each application
Gateway with:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

The listener must have a `hostname`, `tls.mode: Terminate`, and a
`tls.certificateRefs` entry naming the Secret cert-manager should create.
cert-manager creates a `Certificate` named after that Secret with the
listener hostname as its only DNS name. Renewal and secret rotation are
handled there.

- `deep-thonk` uses the Cloudflare DNS-01 solver, so certificates are issued
  without exposing the hosts over HTTP.
- `tres-sims-com` uses the Gateway HTTP-01 solver from the ClusterIssuer. The
  temporary challenge HTTPRoute targets the shared `public` port 80 `http`
  listener in `envoy-gateway-system`.

The shared `public` Gateway keeps an HTTP listener for redirects and ACME
challenges. Its `https-redirect` HTTPRoute sends matching hosts to HTTPS;
cert-manager's more-specific challenge routes take precedence.

## Routes

Prefer a chart's built-in Gateway API support when it can express the route:

- Grafana: `route.main`
- OpenBao: `server.gateway.httpRoute`
- Grafana MCP: `route.main`

Flux MCP, Jellyfin, Wekan, and Foundry VTT keep standalone HTTPRoute manifests
because their charts either lack Gateway API support or cannot express required
settings (prefix rewrites or disabled request timeouts).

Application Gateways use `allowedRoutes.namespaces.from: Same` so only routes
in their own namespace can attach. MCP authentication is a `SecurityPolicy`
attached to the MCP Gateway itself, so it covers every route on that Gateway
without affecting other applications on the shared data plane.

With `mergeGateways`, listener port/protocol/hostname tuples must be unique
across all Gateways in the class. Give each application a distinct hostname.

## Migration from Traefik

1. Provision secrets that the new pods need (for example `approle-creds` in
   `mcp-system`) before reconciling the applications.
2. Reconcile infrastructure so the Gateway API CRDs, Envoy Gateway controller,
   cert-manager, and the shared `public` Gateway exist. On `deep-thonk`,
   `envoy-public` is pinned to `192.168.1.5`, the address currently held by
   Traefik, so Traefik must be removed before the Envoy Service can acquire it.
3. Reconcile applications. Confirm each `*-gateway-tls` Secret is populated by
   cert-manager and each Gateway reports `Accepted=True` and
   `Programmed=True`.
4. Once `envoy-public` has its address, test it with `curl --resolve` and check
   redirects, sign-in, WebSockets, and Jellyfin streaming.
5. On `tres-sims-com`, free ports 80/443 from the old host-networked Traefik
   before the Envoy DaemonSet can bind them. Expect a brief interruption while
   HTTP-01 completes. Do not wait for the HTTPS certificate before freeing
   port 80.
6. Move DNS to `envoy-public` and remove the old proxy.

Alloy's Tailscale-only Ingress for `alloy.taile812.ts.net` is intentionally
kept out of this proxy. Forgejo's direct TLS/SSH LoadBalancer services are
unchanged.
