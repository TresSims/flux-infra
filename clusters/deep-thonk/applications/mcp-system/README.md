# MCP servers

Both servers run behind the `mcp` Gateway in `mcp-system`:

| Server | Streamable HTTP endpoint | Authentication |
| --- | --- | --- |
| Grafana | `https://mcp.k8s.deep-thonk.com/grafana/mcp` | Existing bearer token |
| Flux | `https://mcp.k8s.deep-thonk.com/flux/mcp` | Same bearer token |

The HTTPRoutes rewrite each backend's prefix to `/mcp`. Grafana's route is
created by the chart's `route.main` values; Flux's route stays a standalone
manifest because the chart cannot add a prefix rewrite. HTTP redirects to
HTTPS through the shared HTTP Gateway. The MCP Gateway is annotated with
`cert-manager.io/cluster-issuer: letsencrypt-prod`, so cert-manager creates the
`mcp-gateway-tls` Certificate and Secret from the listener hostname. Envoy
merges this Gateway with the other applications onto the shared `envoy-public`
load balancer. Point `mcp.k8s.deep-thonk.com` DNS there; clients use ports
80/443.

## Grafana migration

Before reconciling, provision the `approle-creds` Secret in `mcp-system` using
the same bootstrap process as the other application namespaces. It must contain
`openbao-role-id` and `openbao-role-secret`, with permission to read the existing
OpenBao `kubernetes` KV v2 path `o11y/grafana-mcp`. The ExternalSecret continues
to read `grafana-service-account-token` and `server-token` from that path;
no token rotation or OpenBao path migration is needed.

Moving the HelmRelease replaces the old `o11y` installation. Expect a brief
interruption during reconciliation, and update clients from
`https://grafana-mcp.k8s.deep-thonk.com/mcp` to the Grafana endpoint above.

## Flux access

Flux MCP runs with `readonly: true`. The chart's default cluster-admin binding
is disabled; explicit bindings grant Kubernetes `view` plus read-only access
to Flux resources and cluster inventory. Secret reads and writes are not
granted. Tools requiring Secret reads or server-side dry-run patch permissions
will return authorization errors rather than receive elevated permissions.

Envoy validates `Authorization: Bearer <server-token>` using the `mcp-auth`
SecurityPolicy attached directly to the MCP Gateway. This protects both
HTTPRoutes, including any future routes on this Gateway, without affecting
other applications on the shared data plane. Its dedicated ExternalSecret reads
only `server-token` from the same OpenBao path into the `mcp-auth` Secret.
Do not point the SecurityPolicy at the full `grafana-mcp` Secret: every entry
would be treated as an accepted API key, including the Grafana service token.

No separate authentication proxy or additional OpenBao credential is needed.
Flux's NetworkPolicy permits backend access only from `envoy-gateway-system`.
Grafana also retains its existing server-side token check, so Envoy forwards
the Authorization header unchanged.

After rotating the token in OpenBao, wait for both ExternalSecrets to
synchronize. Envoy picks up Secret changes automatically; restart the
`grafana-mcp` Deployment to refresh its environment variable.
