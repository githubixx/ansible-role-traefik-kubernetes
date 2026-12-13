# Traefik role update playbook

Use this guide for updates to the Helm chart, Traefik Proxy image, or bundled
CRDs. The worked example is role `13.0.0+43.2.0`: chart `42.1.3` to `43.2.0`,
Proxy `3.7.16` to `3.8.2`, and Gateway API `v1.6.1` to `v1.7.0`. Treat these
as historical versions, not defaults for the next update.

## 1. Select versions and review upstream changes

- Run `git status --short` first. Preserve existing edits and use the actual
  pre-update chart and values as the rendering baseline.
- Read the current chart pin in [role defaults](defaults/main.yml), the Proxy
  `image.tag` in the [bundled values template](templates/traefik_values_default.yml.j2),
  and the `gateway.networking.k8s.io/bundle-version` annotations in both
  [Gateway API bundles](files/crds/). Track these as three independent versions.
- Read all upstream releases between the old and new versions, not just the
  target release:
  [Helm chart releases](https://github.com/traefik/traefik-helm-chart/releases),
  [Proxy releases](https://github.com/traefik/traefik/releases) and the target
  minor's migration guide (for example, [v3.8](https://doc.traefik.io/traefik/v3.8/migrate/v3/)),
  and [Gateway API releases](https://github.com/kubernetes-sigs/gateway-api/releases)
  if changing the bundle. Check the target chart's `Chart.yaml`,
  `templates/requirements.yaml`, and `values.yaml` for Kubernetes, Helm,
  Proxy, and Hub compatibility. Check which API versions the target Proxy
  watches before choosing a Gateway API bundle.
- Verify the exact configured image tag on Docker Hub, not just on GitHub.
  For the official `docker.io/traefik` image, a registry check is:

  ```bash
  docker manifest inspect "docker.io/library/traefik:$proxy_version"
  ```

  If Docker is unavailable, query the same manifest via the Docker Registry
  API (`registry-1.docker.io/v2/library/traefik/manifests/<tag>` with an
  anonymous pull token from `auth.docker.io`). Distinguish an absent tag from
  authentication, rate-limit, or network errors. Proxy `3.8.2` was on GitHub
  before the image appeared in Docker Hub. Flag a missing image as a deployment
  blocker and recheck when it becomes available; do not silently substitute a
  different image. Chart `43.2.0` defaulted to `3.8.1` and warned about the
  explicit `3.8.2` override; the warning was not a render failure.

## 2. Download and stage upstream artifacts

Pull the old and target charts into separate directories in a temporary
workspace, outside the repository. Use exact versions and stop on download
errors. For example, substituting the chosen versions:

```bash
set -euo pipefail
old_chart=42.1.3
chart=43.2.0
gateway=v1.7.0
stage=$(mktemp -d)
printf 'Staging artifacts in %s\n' "$stage"
mkdir "$stage/old" "$stage/new"
helm pull traefik --repo https://helm.traefik.io/traefik \
  --version "$old_chart" --untar --untardir "$stage/old"
helm pull traefik --repo https://helm.traefik.io/traefik \
  --version "$chart" --untar --untardir "$stage/new"
for channel in standard experimental; do
  curl -fsSL \
    "https://github.com/kubernetes-sigs/gateway-api/releases/download/$gateway/$channel-install.yaml" \
    -o "$stage/$channel.yaml"
done
```

- **Traefik and Hub:** Sync only the chart's packaged `traefik/crds/*.yaml`
  into the top level of [files/crds/](files/crds/). Compare filenames and
  bytes with the packaged chart. Also compare the Proxy CRD `spec`s with the
  pinned Proxy release's CRD manifest (for example,
  [v3.8.2](https://raw.githubusercontent.com/traefik/traefik/v3.8.2/docs/content/reference/dynamic-configuration/kubernetes-crd-definition-v1.yml)).
  Investigate mismatches rather than mixing schemas from two versions.
- **Gateway API:** Parse each upstream channel separately. Keep only
  `kind: CustomResourceDefinition` and name each file
  `files/crds/gateway-api-<channel>/<metadata.name>-crd.yaml`. Preserve upstream
  YAML formatting by keeping the original document text after splitting and
  identifying documents with a YAML parser. Verify both staged sets by
  comparing parsed resources keyed by `metadata.name` against the matching
  upstream CRDs. Do not import the safe-upgrade admission policy or binding:
  the role installs only CRDs. In the worked example, `v1.7.0` had 10 standard
  and 14 experimental CRDs, and both channels served `TCPRoute` only as `v1`.
- Review additions and removals before copying staged files. If an upstream
  CRD disappeared or moved channels, investigate the impact rather than
  silently leaving a stale manifest or deleting a live CRD. Do not touch the
  `none` or Knative bundles as part of this sync.

## 3. Update pins, documentation, and checks together

- Update `traefik_chart_version`, the bundled `image.tag`, versioned upstream
  links, and CRD inventories in the defaults and documentation. Keep the
  README values example in sync with the actual template. A custom
  `values.yml.j2` or `values.yaml.j2` replaces the role's template; call out
  any migration it needs, including the image pin if users want to match it.
- Separate [changelog](CHANGELOG.md) sections: **UPDATE** is what changed in
  the role and upstream versions, **UPGRADE NOTES** is what operators need to
  check or do, and **MOLECULE** is what changed in verification. Summarize in
  the [README](README.md) and link to the full entry. Follow the role's
  `<role-version>+<chart-version>` convention; do not tag or publish without
  being asked.
- Focus on rendered behavior and operator impact: image and Kubernetes
  requirements, DaemonSet and host ports, Pod selectors, logging, TLS, entry
  points, provider flags and RBAC, and served CRD APIs. Distinguish upstream
  defaults, inherited changes, and role overrides. For example, this upgrade
  inherited a five-second request-accept grace period; it did not introduce
  the role's existing `aliasHeadersStrategy: delete`. Document warnings and
  compatibility choices rather than changing defaults simply to silence them.
- Document CRD upgrade order. Helm installs missing chart CRDs on a fresh
  install but does not upgrade existing ones. When `traefik_install_crds`
  is enabled, the role applies Traefik/Hub CRDs before Helm. Gateway CRDs
  are handled separately via `traefik_gateway_api_crds` (`none`, `standard`,
  or `experimental`). If externally managed, upgrade them separately before
  the Helm upgrade. Keep the existing channel unless a channel change is
  intentional and validated. Do not change either role default as part of a
  routine version bump.

## 4. Verify offline, then on a disposable cluster

1. Render the pre-update and target Jinja values with their corresponding
   role defaults and run `helm template` with the matched chart, `-f`
   pointing to the rendered values, and `--kube-version` set to the minimum
   supported Kubernetes version. Do not feed the raw Jinja template to Helm.
   Exercise both `traefik_default_path_matcher_syntax` values (`v3` and the
   `v2` migration setting) and, with the Gateway provider enabled, render
   with and without `experimentalChannel`. Compare parsed manifests: exact
   image, DaemonSet and host ports, expected Services or their absence,
   container arguments, Gateway resources and relevant RBAC. Confirm that
   upstream differences are intentional rather than checking only Helm's
   exit code.
2. Update [Molecule verification](molecule/default/verify.yml) for the exact
   image and meaningful CRD changes. The worked example checks the bundle
   annotation, served `TCPRoute` versions and the `ServersTransport`
   `curvePreferences` field. Keep existing behavior checks. Preserve
   `changed_when: false` on temporary Helm values file creation, rendering
   and cleanup in [install](tasks/install.yml) and [upgrade](tasks/upgrade.yml)
   so an unchanged converge does not report spurious changes.
3. Check whitespace, lint the changed Ansible files, and syntax-check the
   verifier. For changes limited to the update inputs and verifier:

   ```bash
   git diff --check
   yamllint defaults/main.yml molecule/default/verify.yml
   ansible-lint --offline defaults/main.yml molecule/default/verify.yml
   ansible-playbook --syntax-check -i test-assets, molecule/default/verify.yml
   ```

4. If Vagrant/libvirt and the scenario dependencies are available, use a
   fresh disposable Molecule scenario for `molecule converge`, `molecule
   idempotence`, and `molecule verify`. To test a real upgrade, first install
   the previous release on a disposable cluster, then run `molecule converge
   -- --extra-vars action=upgrade` with the updated role and verify again.
   See the [scenario requirements](README.md#testing); do not re-prepare an
   old cluster with unmanaged CoreDNS. Never use a shared or production
   kubeconfig for these checks. If a live test is unavailable, report which
   renders, schema comparisons, and checks passed and which cluster paths
   were not exercised.
