# Changelog

## 13.0.0+43.2.0

- **UPDATE**

  - Upgrade the [Helm chart](https://github.com/traefik/traefik-helm-chart/compare/v42.1.3...v43.2.0) from `42.1.3` to `43.2.0`.
  - Pin [Traefik Proxy](https://github.com/traefik/traefik/compare/v3.7.16...v3.8.2) to `3.8.2` (previously `3.7.16`), including upstream security fixes.
  - Refresh the bundled Traefik Proxy and Hub CRDs from chart `43.2.0`. The Proxy schemas add TLS options for `ServersTransport` and `ServersTransportTCP`, route-level timeouts, Tap and buffering controls, and streamed mirroring.
  - Update the [Gateway API](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0) standard and experimental bundles from `v1.6.1` to `v1.7.0`. The experimental bundle adds `XBackend` and `XTelemetryPolicy`. The role still installs only CRDs, not the [upstream safe-upgrade admission policy and binding](https://github.com/kubernetes-sigs/gateway-api/blob/v1.7.0/config/crd/standard/gateway.networking.k8s.io_vap_safeupgrades.yaml), which guard against downgrades and switching from standard to experimental CRDs.

- **FIXES**

  - Ensure the Helm repository is configured on the delegated host without looking up an installed release, avoiding the `helm_info` deprecation warning for `status.values`.

- **UPGRADE NOTES**

  - **Requirements and image:** Kubernetes `1.30+` is still required. Chart 43.x requires Traefik `3.7.0+` or Hub `3.21.0+`. If you use a custom Proxy values template, set `image.tag: "3.8.2"` to match the role. Helm warns about this override because chart `43.2.0` defaults to Proxy `3.8.1`.
  - **Traefik and Hub CRDs:** Update existing CRDs before the Helm upgrade. Set `traefik_install_crds: true` to let the role apply them, or update them separately if you manage them outside the role. Helm does not upgrade existing CRDs.
  - **Gateway API CRDs:** If you use this provider, install `v1.7.0` CRDs before upgrading Proxy and change `TCPRoute` manifests to `gateway.networking.k8s.io/v1`. Existing `TCPRoute` objects are preserved. Keep `traefik_gateway_api_crds` set to your existing channel to let the role update the CRDs, or upgrade them separately if it is set to `none`. `TCPRoute` no longer needs `experimentalChannel`; enable it with the experimental CRDs if you use listener filters.
  - **Gateway API configuration:** Replace `providers.kubernetesGateway.labelSelector` with `gatewayClass` if you select a `GatewayClass`; Traefik rejects configurations that set both. HTTPS listeners now have their own TLS options and no longer inherit the default `TLSOption`. Check for conflicts if another provider serves the same hostname on the same entry point. Routes are now isolated to their matching listener. If you manage RBAC outside the chart, add permissions for `ListenerSet` and `ClusterTrustBundle` as described in the migration guide.
  - **Custom chart values and Pod selectors:** Replace Pod selectors that use `helm.sh/chart` with `app.kubernetes.io/name` and `app.kubernetes.io/instance`. Set only one of `minAvailable` and `maxUnavailable` in a `PodDisruptionBudget`. `ports.<name>.hostIP` affects entry point and probe binding only with `hostNetwork` enabled. The `web` and `websecure` entry points now accept requests for 5 seconds after SIGTERM; set `ports.<name>.transport.lifeCycle.requestAcceptGraceTimeout` to `0` on both to retain the previous behavior.
  - **Cross-provider references:** On the Kubernetes Ingress, CRD, and Gateway API providers, leaving `crossProviderNamespaces` unset allows cross-provider references, while explicitly setting it to an empty list denies them. The chart omits empty lists from its generated arguments. To deny all such references, use `additionalArguments` with an explicit empty value, for example `--providers.kubernetescrd.crossProviderNamespaces=`.
  - **HTTP request handling:** Check applications that send more than 500 header values in an HTTP/1 or HTTP/2 request, use `BasicAuth` passwords longer than 1024 bytes, or rely on dot or empty path segments with path parameters when path sanitization is enabled. Traefik now rejects requests exceeding the header or password limits and normalizes those path segments. Adjust `ports.<name>.http.maxHeaderValueCount` if you need a different header limit.
  - **Backend TLS:** Replace the deprecated `peerCertURI` with `peerCertSANs`. Check that backends satisfy `minVersion` on HTTP `ServersTransport` resources even when `maxVersion` is unset: Traefik `3.8.2` now enforces it. Invalid TLS options fall back to the default TLS configuration unless you enable `core.strictHTTPServersTransport` (via `additionalArguments` with this chart). Traefik may warn about TLS settings that allow connections without post-quantum key exchange, including the defaults; this role does not force TLS 1.3 or post-quantum-only key exchange.
  - For other provider-specific changes, see the [Traefik v3.8 migration guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/).

- **MOLECULE**

  - Verify the Proxy image, Gateway API bundle version and served `TCPRoute` API, and the updated `ServersTransport` schema in Molecule.

## 12.0.1+42.1.3

- **FIXES**
  - Pin the Galaxy release workflow to Python 3.13 and Ansible Core 2.19 to avoid incompatible Python releases.

## 12.0.0+42.1.3

- **NOTES**

  - [Helm chart v42.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v42.0.0) requires Kubernetes 1.30 or newer.
  - [Traefik v3.7.15](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3715) rejects all HTTP CONNECT requests with status 501 before routing, including HTTP/2 and HTTP/3. These requests do not appear in access logs; use a TCP router to expose a forward proxy.
  - [Traefik v3.7.16](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3716) displays references rather than secret values for Kubernetes CRD middleware secrets in the API, dashboard, and support dumps. Middleware behavior is unchanged.

- **UPDATE**

  - Update the Helm chart from `41.6.0` to `42.1.3` and Traefik from `3.7.13` to `3.7.16`, including upstream security fixes.
  - Molecule: use the execution user's kubeconfig for all CoreDNS role tasks, including Helm plugin discovery.
  - Molecule: install Traefik by default so a plain converge prepares the scenario for verification.

## 11.0.0+41.6.0

### Important notes for Traefik Helm chart v41.6.0

This update contains a major Traefik Helm chart upgrade from v39.0.2 to v41.6.0. Please check the [Traefik Proxy Helm Chart releases](https://github.com/traefik/traefik-helm-chart/releases) for changes relevant to custom values files.

#### v40.0.0

- [Traefik Helm chart v40.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v40.0.0)
  - Kubernetes 1.25 or newer is required.

#### v40.2.0

- [Traefik Helm chart v40.2.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v40.2.0)
  - The chart no longer bundles Gateway API CRDs. Set `traefik_gateway_api_crds` to `standard` or `experimental` if this role should install them. With `none`, this role does not install them; externally managed CRDs are unaffected.

#### v41.0.0

- [Traefik Helm chart v41.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v41.0.0)
  - Logging values changed from `logs.general` and `logs.access` to `log` and `accessLog`. The role's default values have been updated; custom values files may need the same change.
  - File-provider content values also changed; the role's default values do not use them.

### Important upgrade notes for Traefik v3.6.9 to v3.7.13

Review the [Traefik v3.7 migration notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/) for changes relevant to your configuration. Here are some potentially important findings:

- [Traefik v3.6.14 upgrade notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3614)
  - The [trustForwardHeader option](https://doc.traefik.io/traefik/v3.7/migrate/v3/#forwardauth-middleware-trustforwardheader) has been deprecated and will be removed in the next major version.
- [Traefik v3.6.19 upgrade notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3619)
  - The StripPrefix middleware and the StripPrefixRegex middleware reject requests (400 Bad Request) when stripping the configured prefix produces a path that differs from its normalized form (i.e. a path containing . or .. segments that would be collapsed by normalization)
- [Traefik v3.6.22 upgrade notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3622)
  - `underscoreHeadersStrategy` entry point option deprecated since v3.7.12. Please use the `aliasHeadersStrategy` option instead, which handles every aliasing character instead of the underscore only.
- [Traefik v3.7.0 upgrade notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v370)
  - Since v3.7.0, the [Host and HostSNI matchers](https://doc.traefik.io/traefik/v3.7/migrate/v3/#wildcard-host-and-hostsni) support wildcard subdomain matching (e.g., `*.example.com`).
  - Since v3.7.0, [TLSOptions](https://doc.traefik.io/traefik/v3.7/migrate/v3/#tlsoptions-with-wildcard-domains) can now be associated with routers using wildcard Host and HostSNI matchers (e.g., `Host(*.example.com)`). This enables configuring different TLS options for wildcard domains.
- [Traefik v3.7.7 upgrade notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v377)
  - From version v3.7.7 onwards, the `Host` matcher treats a bare `*` as a catch-all, consistent with the TCP `HostSNI(*)` matcher. Host(`*`) now matches every request regardless of its host, including requests with no host at all.
- [Traefik v3.7.10 upgrade notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3710)
  - Starting with v3.7.10, the Kubernetes Gateway API provider supports version [v1.6.1 of the specification](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.6.1).
  - `TCPRoute` graduated to the Standard channel in Gateway API v1.6.0, with a new v1 version. Traefik v3.7 still watches `TCPRoute` through its `v1alpha2` version, which the Standard channel CRDs no longer serve.

### Other changes in 11.0.0+41.6.0

- update Traefik from version `3.6.9` to `3.7.13`
- update Traefik Helm chart from version `39.0.2` to `41.6.0`
- update bundled Traefik and Hub CRDs to chart `v41.6.0`
  - Set `traefik_install_crds: true` to update these CRDs before upgrading the chart
- update optional Gateway API standard and experimental CRDs to `v1.6.1`
  - standard now includes `ListenerSet` and TCP, TLS, and UDP routes
  - experimental replaces `XListenerSet` with `ListenerSet` and includes `XBackendTrafficPolicy` and `XMesh`
- set `http.aliasHeadersStrategy: delete` on the `traefik`, `web`, `websecure`, and chart-default `metrics` entry points. This drops request headers with names containing characters other than letters, digits, or dashes (such as `X_Auth_User`) before routing, preventing header-name alias spoofing in backends that normalize header names. Applications relying on such headers must use dash-only names or customize the values; see [Traefik's header-alias guidance](https://doc.traefik.io/traefik/v3.7/security/header-aliases/).
- add `changed_when` to `tasks/(install|template|upgrade).yml` where needed to make tasks idempotent
- Molecule: add more tests to `verify.yml` / update `molecule.yml`
- Molecule: install CoreDNS with `githubixx.coredns` and use Quad9 DNS-over-TLS forwarding

## 10.0.0+39.0.2

### Important notes for Traefik Helm chart v39.0.2

This update contains a major Traefik Helm chart upgrade from v37.1.1 to v39.0.2. Please check [Traefik Proxy Helm Chart](https://github.com/traefik/traefik-helm-chart/releases) for potentially breaking changes.

#### v38.0.0

- [Traefik Helm chart v38.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v38.0.0)
  - **CRDs must be upgraded before the chart upgrade.** (handled by this role by default)
  - Traefik v3.6.4 introduced request path encoded character hardening options and changed behavior. See [Traefik migration notes v3.6.4](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v364).
  - `kubernetesIngressNginx` provider settings were aligned with upstream syntax and required RBAC updates.

#### v39.0.0

- [Traefik Helm chart v39.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v39.0.0)
  - **Schema validation is now enforced**. Unknown or no longer supported values will fail rendering/installation.
  - **Breaking:** EntryPoint HTTP options require explicit `http` nesting under `ports` (see [PR 1603 - entrypoints http options](https://github.com/traefik/traefik-helm-chart/pull/1603)).
  - Encoded character defaults changed with Traefik v3.6.7+ (now allow by default unless explicitly restricted).
  - For Traefik Hub users: this chart supports Hub v3.19.0+.

### Important upgrade notes for Traefik v3.5.2 to v3.6.9

- [Traefik v3.6.0 upgrade notes](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v360)
  - Gateway API provider supports Gateway API v1.4.0; Gateway API CRDs should be updated accordingly.
- [Traefik v3.6.2 upgrade notes](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v362)
  - KubernetesIngressNGINX provider is no longer experimental. The related experimental flag is deprecated.
- [Traefik v3.6.4 upgrade notes](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v364)
  - Encoded character path handling changed for security reasons.
- [Traefik v3.6.7 upgrade notes](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v367)
  - Encoded character options became opt-in hardening (`true` by default).
- [Traefik v3.6.8 upgrade notes](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v368)
  - Healthcheck request path validation was tightened (must be relative URL).
- [Traefik v3.6.9 upgrade notes](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v369)
  - `ForwardAuth` added `maxResponseBodySize`; using it with Kubernetes CRDs requires updated Traefik CRDs.

### Other changes in 10.0.0+39.0.2

- update Traefik from version `3.5.2` to `3.6.9`
- update Traefik Helm chart from version `37.1.1` to `39.0.2`
- update bundled Traefik and Hub CRDs to chart `v39.0.2`
- update bundled Gateway API CRDs from `v1.3.0` to `v1.4.0`
  - standard channel now also includes `backendtlspolicies.gateway.networking.k8s.io`
  - experimental channel now also includes `xmeshes.gateway.networking.x-k8s.io`
- remove bundled `apiaccesses.hub.traefik.io` CRD to match upstream chart CRD set
- add optional Knative Serving CRD installation (`traefik_knative_crds: "serving"`)
- as mentioned above EntryPoint HTTP options require explicit `http` nesting under `ports`. E.g.:

  ```yaml
  websecure:
    port: 30443
    hostPort: 443
    expose:
      default: true
    protocol: TCP
    tls:
      enabled: true
  ```

  becomes

  ```yaml
  websecure:
    port: 30443
    hostPort: 443
    expose:
      default: true
    protocol: TCP
    http:
      tls:
        enabled: true
  ```

## 9.0.0+37.1.1

### Important notes for Traefik Helm chart v37.1.1

This update contains a rather big update of the Traefik Helm chart from v33.2.1 to v37.1.1. Please check [Traefik Proxy Helm Chart](https://github.com/traefik/traefik-helm-chart/releases) for potential breaking changes. The following topics mentions changes to this Ansible role because of changes in the Traefik Helm Chart, mentions potential critical changes and contains links to the release pages. If you want to make sure to not miss any changes please read the [Traefik v3 minor migrations](https://doc.traefik.io/traefik/migrate/v3/) page and the release notes!

#### v34.0.0

- [Traefik Helm chart v34.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v34.0.0)
  - When using `namespaceOverride`, the label selector will be changed. On a production environment, it's recommended to deploy a new instance with the new version, switch the traffic to it and delete the previous one. See [PR 1290](https://github.com/traefik/traefik-helm-chart/pull/1290) for more information.
  - `ports.x.redirectTo` has been refactored to be aligned with upstream syntax. See [PR 1301](https://github.com/traefik/traefik-helm-chart/pull/1301) for a complete before / after example.

#### v35.0.0

- [Traefik Helm chart v35.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v35.0.0)
  - This release has been marked as major as it might [modify service and deployment port names](https://github.com/traefik/traefik-helm-chart/pull/1363) (if they use uppercase characters or are longer than 15 characters). Nevertheless, even in these cases, it should not impact the availability of your endpoints.
  - If you're a Traefik-Hub user read [v35.1.0 changelog](https://github.com/traefik/traefik-helm-chart/releases/tag/v35.1.0)

#### v36.0.0

- [Traefik Helm chart v36.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v36.0.0)

  - There was a change [fix(Traefik Proxy)!: strict opt-in on data collection](https://github.com/traefik/traefik-helm-chart/pull/1436). That means in [templates/traefik_values_default.yml.j2](https://github.com/githubixx/ansible-role-traefik-kubernetes/blob/ae50810f0c999e5b9472946c7fd86e7c4a3f963b/templates/traefik_values_default.yml.j2) a change was needed. The key `globalArguments` was replaced by `global` and the format now looks like this:

    ```yaml
    global:
      checkNewVersion: false
      sendAnonymousUsage: false
    ```

    Also see [Data Collection](https://doc.traefik.io/traefik/contributing/data-collection/) and [Traefik Helm chart v36.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v36.0.0)

#### v37.0.0

- [Traefik Helm chart v37.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v37.0.0)
  - feat(gateway-api)!: [support selector for namespace policy](https://github.com/traefik/traefik-helm-chart/pull/1465). The current helm chart only supports enabling the Gateway for the same namespace as the gateway API or all namespaces. This change gives more flexibility to specify allowed namespaces based on a selector.

### Important upgrade notes for Traefik v3.2.3 to v3.5.2

- [Traefik v3.2 to v3.3 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v32-to-v33)
- [Traefik v3.3.4 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v334)
- [Traefik v3.3.5 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v335)
- [Traefik v3.3.6 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v336)
  - Starting with v3.3.6, incoming request paths are now automatically cleaned before processing for security and consistency. The following path segments are now interpreted and collapsed:
    - `/../` (parent directory references)
    - `/./` (current directory references)
    - Duplicate slash segments (`//`)
    - **Example Risk:** Base64 data containing `/` characters can lead to unsafe routing when path sanitization is disabled and the data isn't URL-encoded.
- [Traefik v3.3 to v3.4 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v33-to-v34)
  - The `RoundRobin` strategy is deprecated but still supported (equivalent to `wrr`). It will be removed in the next major release. New Strategy Values: `wrr` (Weighted Round Robin) / `p2c` (Power of Two Choices)
  - A new `rootCAs` option has been added to the `ServersTransport` and `ServersTransportTCP` CRDs. The `rootCAsSecrets` option (Secrets only) is still supported but deprecated. It will be removed in the next major release.
  - In v3.4, rule syntax configuration options will be removed in the next major version. These options were transitional helpers for migrating from v2 to v3 syntax. Please ensure all router rules use v3 syntax before the next major release. Deprecated Options:
    - `core.defaultRuleSyntax` (static configuration)
    - `ruleSyntax` (router option)
- [Traefik v3.4.1 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v341)
  - Please read about [Request Path Normalization](https://doc.traefik.io/traefik/migrate/v3/#request-path-normalization) and [Reserved Character Handling in Routing](https://doc.traefik.io/traefik/migrate/v3/#reserved-character-handling-in-routing) behavior changes in v3.4.1!
- [Traefik v3.4.5 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v345)
  - Since v3.4.5, the MultiPath TCP support introduced with v3.4.2 has been removed.
- [Traefik v3.5.0 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v350)
- [Traefik v3.5.2 upgrade notes](https://doc.traefik.io/traefik/migrate/v3/#v352)
  - Starting with v3.5.2, the `proxyProtocol` option for TCP LoadBalancer is deprecated. This option can now be configured at the `TCPServersTransport` level, please check out the [documentation](https://doc.traefik.io/traefik/reference/routing-configuration/tcp/serverstransport/) for more details.

### Other changes in 9.0.0+37.1.1

- update Traefik from version `3.2.3` to `3.5.2`
- update Custom Resource Definitions (CRDs)
- **IMPORTANT:** If you enabled Gateway API experimental channel and update from Gateway API v1.2.0 to v1.3.0 (available in this release), `backendlbpolicies.gateway.networking.k8s.io` is no longer provided. You might adjust your resources accordingly and delete the CustomResourceDefinition (CRD) afterwards. E.g. `kubectl delete customresourcedefinitions.apiextensions.k8s.io backendlbpolicies.gateway.networking.k8s.io`. **Recommendation**: Check your specific Gateway API implementation's documentation for current load balancing configuration options, as each implementation handles this differently for now.

### Further reading

- [Traefik Proxy v3.3 - Nectaire of the Gods](https://traefik.io/blog/traefik-proxy-v3-3-nectaire-of-the-gods)
- [Traefik Proxy v3.4 - Chaource Is Ready to Serve](https://traefik.io/blog/traefik-proxy-3-4-chaource-is-ready-to-serve)
- [Traefik Proxy v3.5 - Chabichou: A Delicate Masterpiece](https://traefik.io/blog/traefik-proxy-v3-5)

## 8.0.0+33.2.1

### Important notes for Traefik Helm chart v33.2.1

There were quite some changes in regards to Kubernetes Gateway API since the last upgrade. If you haven't used Gateway API resources so far, upgrading shouldn't be that much of an issue. But if you do, please read the changelogs before upgrading!

- [Traefik Helm chart v32.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v32.0.0)
- [Traefik Helm chart v33.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v33.0.0)
- [gateway-api v1.2.0](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.2.0): In case you're using Kubernetes [Gateway API](https://github.com/kubernetes-sigs/gateway-api/) resources, CRDs will no longer serve the `v1alpha2` versions of `GRPCRoute` and `ReferenceGrant`. So make sure you upgrade that resources to `v1` before the upgrade.
- Kubernetes Gateway Provider Experimental Channel: Because of a breaking change introduced in Kubernetes Gateway API [v1.2.0-rc1](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.2.0-rc1), Traefik v3.2 only supports Kubernetes Gateway v1.2.x when experimental channel features are enabled (set variable `traefik_gateway_api_crds` to `experimental`).
- See [Gateway API v1.2 upgrade nodes](https://gateway-api.sigs.k8s.io/guides/#v12-upgrade-notes)
- See [Gateway API v1.1 upgrade nodes](https://gateway-api.sigs.k8s.io/guides/#v11-upgrade-notes)

If you're using the default values file `templates/traefik_values_default.yml.j2` of this role then the `traefik` endpoint stays on port `9000`. The changelog of the Helm chart `v33.0.0` mentions that the default has changed to port `8080`. So if you have your own values file this is something do check!

Also the following (potential) breaking changes are mentioned in the [changelog of Traefik Helm chart v33.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v33.0.0):

- `publishedService` is enabled by default on Ingress provider
- The `POD_NAME` and `POD_NAMESPACE` environment variables are now set by default, without values.
- In values, `certResolvers` specific syntax has been [reworked](https://github.com/traefik/traefik-helm-chart/pull/1214) to align with Traefik Proxy syntax.
- Traefik Proxy 3.2 supports Gateway API v1.2 (standard channel)

Breaking changes mentioned in [changelog of Traefik Helm chart v32.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v32.0.0):

- There is a breaking change on how Redis is configured

### Important changes regarding gateway-api in 8.0.0+33.2.1

As mentioned above in Gateway API v1.2.0 some breaking changes were introduced which should make future upgrades easier. But at least currently these changes are introducing more headache IMHO esp. if one needs to upgrade existing Gateway API resources.

To reflect these changes, setting the variable `traefik_install_crds` to `true` no longer installs `*.gateway.networking.k8s.io` CRDs! To install these CRDs set Ansible variable `traefik_gateway_api_crds` to `standard` or `experimental` (see `defaults/main.yaml` for more information regarding Gateway API CRD settings). If you already using Gateway API resources since earlier versions it might make sense to use the `experimental` channel for now (see [Gateway API v1.1 upgrade nodes](https://gateway-api.sigs.k8s.io/guides/#v11-upgrade-notes) for more information on switching from `experimental` to `standard` channel later).

### Other changes in 8.0.0+33.2.1

- update Traefik from version `3.1.5` to `3.2.3`
- update Custom Resource Definitions (CRDs)

## 7.1.1+31.1.1

- update Traefik from version `3.1.4` to `3.1.5`

## 7.1.0+31.1.1

- update Helm chart to version `31.1.1`
- update Traefik from version `3.1.2` to `3.1.4`

## 7.0.0+30.1.0

### Important note

This is a major release upgrade of Traefik proxy `2.11.x` to `3.1.x` and the Traefik helm chart from `23.0.1` to `30.1.0`. This version of this role is ONLY compatible with Traefik `3.x.x`. If you need to stay with Traefik `2.11.x` please stay with version `6.0.1+23.2.0` of this role. Please read the following documentations before you upgrade to this role version:

- [Traefik Helm Chart Change Log](https://github.com/traefik/traefik-helm-chart/blob/master/traefik/Changelog.md)
- [Traefik Proxy Change Log](https://github.com/traefik/traefik/blob/master/CHANGELOG.md)
- [Configuration Details for Migrating from Traefik v2 to v3](https://doc.traefik.io/traefik/migration/v2-to-v3-details/)
- [Migration Guide: From v2 to v3](https://doc.traefik.io/traefik/migration/v2-to-v3/)
- [Traefik v3 minor migrations](https://doc.traefik.io/traefik/migration/v3/)

### Further interesting readings

- [Traefik 3.0 GA Has Landed: Here's How to Migrate](https://traefik.io/blog/traefik-3-0-ga-has-landed-heres-how-to-migrate/)
- [Announcing Traefik Proxy v3.1](https://traefik.io/blog/announcing-traefik-proxy-v3-1/)
- [Getting started with Kubernetes Gateway API and Traefik](https://traefik.io/blog/getting-started-with-kubernetes-gateway-api-and-traefik/)
- [Monitor Your Production at a Glance With Traefik 3.0 and OpenTelemetry](https://traefik.io/blog/monitor-your-production-at-a-glance-with-traefik-3-0-and-opentelemetry/)

### Update CRDs

As mentioned in the changelog for version [5.0.0+23.0.1](#5002301) of this role already, Custom Resource Definition (CRD) API Group `traefik.containo.us` was deprecated and is now removed. So **before** you upgrade to this release, make sure your Traefik resources are changed accordingly. Please use the API Group `traefik.io` instead. E.g.:

- `ingressroutes.traefik.containo.us` -> `ingressroutes.traefik.io`
- `ingressroutetcps.traefik.containo.us` -> `ingressroutetcps.traefik.io`
- `ingressrouteudps.traefik.containo.us` -> `ingressrouteudps.traefik.io`
- `middlewares.traefik.containo.us` -> `middlewares.traefik.io`
- `middlewaretcps.traefik.containo.us` -> `middlewaretcps.traefik.io`
- `serverstransports.traefik.containo.us` -> `serverstransports.traefik.io`
- `tlsoptions.traefik.containo.us` -> `tlsoptions.traefik.io`
- `tlsstores.traefik.containo.us` -> `tlsstores.traefik.io`
- `traefikservices.traefik.containo.us` -> `traefikservices.traefik.io`

E.g.

```yaml
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
...
```

needs to be changed to

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
...
```

Do not delete the now obsolete `traefik.containo.us` CRDs yet! This should be done after Traefik 3.x was installed and the `IngressRoutes` and the other Traefik resources are still working. Here is an example to delete the obsolete CRDs after the upgrade:

```bash
kubectl delete crds \
  ingressroutes.traefik.containo.us \
  ingressroutetcps.traefik.containo.us \
  ingressrouteudps.traefik.containo.us \
  middlewares.traefik.containo.us \
  middlewaretcps.traefik.containo.us \
  serverstransports.traefik.containo.us \
  tlsoptions.traefik.containo.us \
  tlsstores.traefik.containo.us \
  traefikservices.traefik.containo.us
```

Check if any `traefik.containo.us` CRDs are left:

```bash
kubectl get crds  | grep traefik.containo.us
```

### Helm values

A few options were added to `templates/traefik_values_default.yml.j2`. E.g. added possibility to enable the Gateway API supported by Traefik v3 (disabled by default):

```yaml
providers:
  kubernetesGateway:
    # Enable Traefik "Gateway" provider for Gateway API
    enabled: true

# When providers.kubernetesGateway.enabled, deploy a default gateway
gateway:
  enabled: false
  ...
```

`updateStrategy.rollingUpdate.maxSurge` was added add value set to `0` by default (needed when `maxUnavailable` is set to a value different to `0`):

```yaml
updateStrategy:
  rollingUpdate:
    maxSurge: 0
```

If you migrate from Traefik v2 to v3 you definitely should consider setting the variable `traefik_default_path_matcher_syntax: v2`. This sets

```yaml
core:
  defaultRuleSyntax: v2
```

in `templates/traefik_values_default.yml.j2` to ensure backward compatibility with v2 path matcher syntax in the [dynamic configuration](https://doc.traefik.io/traefik/v3.0/migration/v2-to-v3-details/#dynamic-configuration-changes). Also see [Migration Guide: From v2 to v3](https://doc.traefik.io/traefik/migration/v2-to-v3/).

`ports.(traefik|web|websecure).expose` was changed to `ports.(traefik|web|websecure).expose.default`. This was a change in the Helm chart values file.

### Other changes

- update Helm chart to version `31.0.0`
- update Traefik from version `2.11.2` to `3.1.2`
- update `.yamllint` to meet `ansible-lint` [requirements](https://ansible.readthedocs.io/projects/lint/rules/yaml/#yamllint-configuration)

## 6.1.0+23.2.0

- update Traefik from version `2.11.2` to `2.11.8`
- refactor Molecule test
- `templates/traefik_values_default.yml.j2`: add `updateStrategy.rollingUpdate.maxSurge` with value `0`

## 6.0.1+23.2.0

- update Traefik from version `2.11.0` to `2.11.2`

## 6.0.0+23.2.0

- **POTENTIALLY BREAKING**: add `updateStrategy` to `templates/traefik_values_default.yml.j2`. This differs from the default [values.yaml](https://github.com/traefik/traefik-helm-chart/blob/master/traefik/values.yaml). Setting `maxUnavailable: 1` and removing `maxSurge: 1` to make rolling update work with the default `DaemonSet`
- update Helm chart to version `23.2.0`
- update Traefik from version `2.10.7` to `2.11.0`
- update Github workflow

## 5.1.3+23.1.0

- update Traefik from version `2.10.4` to `2.10.7`

## 5.1.2+23.1.0

- rename `githubixx.harden-linux` to `githubixx.harden_linux`

## 5.1.1+23.1.0

- rename `githubixx.kubernetes-ca` to `githubixx.kubernetes_ca`
- rename `githubixx.kubernetes-controller` to `githubixx.kubernetes_controller`
- rename `githubixx.kubernetes-worker` to `githubixx.kubernetes_worker`

## 5.1.0+23.1.0

- update Helm chart to version `23.1.0`
- update Traefik from version `2.10.1` to `2.10.4`
- `.yamllint`: ignore `files/crds/` directory
- fix ansible-lint issues

## 5.0.0+23.0.1

**Important note:** This release updates Traefik Helm chart from version `16.2.0` to `23.0.1`. Please read the following release notes carefully if you upgrade as it contains breaking changes esp. from chart version `16.x` to `17.x`:

- [Upgrading from 16.x to 17.x](https://github.com/traefik/traefik-helm-chart#upgrading-from-16x-to-17x)
- [Upgrading from 17.x to 18.x](https://github.com/traefik/traefik-helm-chart#upgrading-from-17x-to-18x)

TBH: If you can afford a small downtime I'd recommend to delete the old setup and roll out a new one. Or you do what is mentioned in the upgrade document: `You may also upgrade by deploying another Traefik to a different namespace and removing after your first Traefik.`. Personally I'd stay away from setting `instanceLabelOverride`. Sooner or later it will come back to you ;-)

Additionally also new [CRDs](https://github.com/traefik/traefik/pull/9765) were introduced with Traefik v2.10. That makes upgrading even more "fun". For more information see [Traefik Migration Documentation - v2.10](https://doc.traefik.io/traefik/v2.10/migration/v2/#v210). This role handles the required CRD (custom resource definition) updates mentioned in the upgrade documentation. Also the RBAC update mentioned there is handled by the Traefik Helm chart itself.

From Helm chart version `18.x` all changes of the chart are documented in the [releases page](https://github.com/traefik/traefik-helm-chart/releases). For the changelog of Traefik see [releases page](https://github.com/traefik/traefik/releases).

CRDs API Group `traefik.containo.us` is deprecated, and its support will end starting with Traefik `v3`. Please use the API Group `traefik.io` instead.

CRDs API Version `traefik.io/v1alpha1` will not be supported in Traefik `v3` itself. However, an automatic migration path to the next version will be available.

Helm chart version >= `23.0.0` requires Kubernetes >= `1.22`.

Besides that:

- update Helm chart to version `23.0.1`
- update Traefik from version `2.9.4` to `2.10.1`
- `templates/traefik_values_default.yml.j2`: `image.name` was renamed to `image.repository` (see [v22.0.0](https://github.com/traefik/traefik-helm-chart/releases/tag/v22.0.0))
- `templates/traefik_values_default.yml.j2`: introduce `image.registry`
- update Traefik CRDs
- refactor Molecule test

## 4.0.1+16.2.0

- fix yamllint issues (remove blank lines in CRD files)
- add `.yamllint`

## 4.0.0+16.2.0

- update Helm chart to `v16.2.0`
- use Traefik `v2.9.4`

## 3.1.1+10.24.4

- fix yamllint issues (remove blank lines in CRD files)

## 3.1.0+10.24.4

- update Helm chart to `v10.24.4`
- use Traefik `v2.8.7`
- add Github release action to push new release to Ansible Galaxy

## 3.0.0+10.24.2

- update Helm chart to `v10.24.2`
- use Traefik `v2.8.4`
- introduce `traefik_delegate_to` variable. Previously this was hard coded to `127.0.0.1` and it's also the default of this variable.
- introduce `traefik_helm_show_commands` variable (see README for more information)
- introduce `traefik_template_output_directory` variable (see README for more information)
- introduce `Molecule` tests
- don't use `shell` module anymore to execute `helm` command. Now `kubernetes.core.helm*` modules are used.
- use two underscores for internal variables
- ansible-lint: fix various issues like using FQDN Ansible module names now
- add `requirements.yml`
- add `collections.yml`

## 2.8.3+10.24.1

- update Helm chart to `v10.24.1`
- use Traefik `v2.8.3`
- update Traefik CRDs to v2.8.x

## 2.6.6+10.19.5

- update Helm chart to `v10.19.5`
- use Traefik `v2.6.6`
- introduce `traefik_install_crds` variable (see README for more information)

## 2.3.0+10.14.1

- update Helm chart to `v10.14.1`
- use Traefik `v2.6.1`

**Important note:**: Make sure that the `middlewarestcp` CRD is updated before you upgrade e.g. via `curl https://raw.githubusercontent.com/traefik/traefik-helm-chart/v10.14.1/traefik/crds/middlewarestcp.yaml | kubectl apply -f -`

## 2.2.0+10.9.1

- update Helm chart to `v10.9.1`
- use Traefik `v2.5.6`
- fix linting issues
- remove unneeded directories

## 2.1.1+10.3.2

- update Helm chart to `v10.3.2`
- use Traefik `v2.5.2`

## 2.1.0+10.3.0

- update Helm chart to `v10.3.0`
- use Traefik `v2.5.0`

The following note is only relevant if you upgrade from a chart version `< v10.3.0` (which introduced Traefik `v2.5.0`). For new installations it's not relevant.

**Important note:** Before upgrading read this issue [](https://github.com/traefik/traefik-helm-chart/issues/359) as it may hit you if you upgrade from a chart version `< v10.3.0` (which introduced Traefik `v2.5.0`). If you already have a `CustomResourceDefinition` (CRD) called `middlewaretcps.traefik.containo.us` (check with `kubectl describe crds middlewaretcps.traefik.containo.us`) upgrade shouldn't be an issue.

You've basically two options:

- make sure that the CRD is installed before you upgrade e.g. via `curl https://raw.githubusercontent.com/traefik/traefik-helm-chart/master/traefik/crds/middlewarestcp.yaml | kubectl apply -f -`
- delete the Traefik resources via `ansible-playbook --tags=role-traefik-kubernetes --extra-vars action=delete k8s.yml` and install again via `ansible-playbook --tags=role-traefik-kubernetes --extra-vars action=install k8s.yml`. This also adds the new CRD `middlewaretcps.traefik.containo.us`. This of course will uninstall Traefik! So all ingress traffic will be offline until you install Traefik again.

## 2.0.1+10.1.1

- update README

## 2.0.0+10.1.1

- update Helm chart to `v10.1.1`
- Traefik Helm chart version >= `v10.x.x` needs at least Kubernetes `v1.16`
- use Traefik `v2.4.13`
- Default Traefik version is now specified in `templates/traefik_values_default.yml.j2`

## 1.1.0+9.19.1

- update Helm chart to `v9.19.1` (uses Traefik `v2.4.8`)

**Important note:** Before upgrading read this issue [](https://github.com/traefik/traefik-helm-chart/issues/359) as it may hit you if you upgrade from a chart version `< v9.13.0` (which introduced Traefik `v2.4.0`). If you already have a `CustomResourceDefinition` (CRD) called `serverstransports.traefik.containo.us` (check with `kubectl get crds serverstransports.traefik.containo.us`) upgrade shouldn't be an issue.

You've basically two options:

- make sure that the CRD is installed before you upgrade e.g. via `curl https://raw.githubusercontent.com/traefik/traefik-helm-chart/master/traefik/crds/serverstransports.yaml | kubectl apply -f -`
- delete the Traefik resources via `ansible-playbook --tags=role-traefik-kubernetes --extra-vars action=delete k8s.yml` and install again via `ansible-playbook --tags=role-traefik-kubernetes --extra-vars action=install k8s.yml`. This also adds the new CRD `serverstransports.traefik.containo.us`. This of course will uninstall Traefik! So all ingress traffic will be offline until you install Traefik again.

## 1.0.0+9.12.3

- initial commit for Traefik `v2.3.6`
