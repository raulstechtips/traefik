# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

### Fixed

## [1.1.1] - 2026-12-28

### Changed

- Dependency updates
  - Upgrade `actions/checkout` from `v4.3.1` to `v7.0.1`.

### Fixed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Check the image name in the chart tests, but not its exact version. A version update no longer fails the tests.

## [1.1.0] - 2026-12-24

Upgrade Traefik from v3.7.4 to v3.8.3

### Changed

- [DEVSECOPS-246](https://raulstechtips.atlassian.net/browse/DEVSECOPS-246)
  - Upgrade the upstream `traefik` chart from `40.3.0` to `43.4.0`. This upgrades Traefik from `v3.7.4` to `v3.8.3`. The value `logs.access` is now `accessLog`. At shutdown, the Traefik pods accept new requests for 5 more seconds.

## [1.0.0] - 2026-12-24

Upgrade Traefik from v3.3.6 to v3.7.4

### Added

- [SWEALTH-329](https://raulstechtips.atlassian.net/browse/SWEALTH-329)
  - Add a ClusterRole that aggregates to `admin`, so namespace admins such as `jenkins-deployer` can manage namespaced Traefik resources.

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
  - Add `activeProfile` (default `prod`, `global.activeProfile` wins). With `prod`, the NetworkPolicy `<release>` denies all traffic to and from the Traefik pods, then allows ingress from any address on the exposed entry point ports, and egress to DNS, the API server, any pod in the cluster, the external service endpoints and `networkPolicy.extraEgress`.

### Changed

- [DEVSECOPS-246](https://raulstechtips.atlassian.net/browse/DEVSECOPS-246)
  - Upgrade the upstream `traefik` chart from `35.2.0` to `40.3.0`. This upgrades Traefik from `v3.3.6` to `v3.7.4`. The values `globalArguments` and `ports.websecure.tls` are now `global` and `ports.websecure.http.tls`.

- [DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)
  - Set `argo-deploy-targets` and `argo-release-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a `main` build updates `argo/dev/traefik.yaml` in `cluster-config`; a release opens a `cluster-config` pull request for `argo/prod/traefik.yaml`. The library no longer uses `project-name` as a default target.

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
  - Run Traefik with the `RuntimeDefault` seccomp profile, for Pod Security `restricted`.

### Removed

- [DEVSECOPS-246](https://raulstechtips.atlassian.net/browse/DEVSECOPS-246)
  - Remove the optional `appVersion` from `charts/Chart.yaml`. The chart version is sufficient.

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
  - Remove the unused `postgres` (5432) and `redis` (6379) entry points and their LoadBalancer ports. No route used them.

### Fixed

- [DEVSECOPS-246](https://raulstechtips.atlassian.net/browse/DEVSECOPS-246)
  - Stop the Argo CD sync error on the Gateway API CRDs. The chart no longer contains them. K3s installs a newer version, and its admission policy blocked the older CRDs from the chart.

- [DEVSECOPS-200](https://raulstechtips.atlassian.net/browse/DEVSECOPS-200)
  - Unauthenticated requests on `oauth-chain` routes now get a `302` to Keycloak, and after login the browser goes back to the original app URL. Before, the browser showed a blank "Found" page and stayed on oauth2-proxy after login. `oauth-verify` now calls the oauth2-proxy root. The `oauth-signin` Middleware and the `middlewares.oauth.signIn` values are removed; prune `default/oauth-signin` on the next sync.

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
  - Mark the static external service endpoints ready in the `EndpointSlice` (Kubernetes 1.33 and later). Traefik skips endpoints that are not ready or serving, so the firewall and Pi-hole routes returned "no available server".

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/traefik/compare/1.1.1...HEAD
[1.1.1]: https://github.com/raulstechtips/traefik/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/raulstechtips/traefik/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/raulstechtips/traefik/compare/0.1.0...1.0.0
[0.1.0]: https://github.com/raulstechtips/traefik/releases/tag/0.1.0
