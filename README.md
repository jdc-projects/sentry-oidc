# sentry-oidc

Patched [Sentry](https://sentry.io) Docker image that adds **generic OIDC SSO** for self-hosted deployments.

Sentry ships native SAML2, Google OAuth and GitHub OAuth, but has **no native generic OIDC provider**. Its SAML2 path is also UI/database-driven (no `config.yml` / `sentry.conf.py` keys), which makes it unmanageable from config management / GitOps. This image layers a generic OIDC backend on top of the upstream image using the third-party [`sentry-auth-oidc`](https://github.com/siemens/sentry-auth-oidc) plugin, so an OIDC IdP (e.g. [Keycloak](https://www.keycloak.org/)) can be wired in purely through `sentry.conf.py`.

## How it works

Sentry has a first-class plugin / auth-provider system. The `sentry-auth-oidc` package declares a `sentry.apps` entry point (`oidc = oidc.apps.Config`), so once `pip install`-ed into the image, Sentry auto-discovers the OIDC auth provider at startup. **No source patching, no custom Django settings module, no `INSTALLED_APPS` edit is required.** The provider is activated by the `OIDC_*` settings injected into `sentry.conf.py` at runtime.

This is intentionally a minimal image — unlike a source-patch approach, it tracks upstream Sentry closely: to upgrade Sentry you only change the base tag, and the plugin overlays cleanly as long as Sentry's auth-provider API hasn't diverged.

## Image

Images are published to GitHub Container Registry:

```
ghcr.io/jdc-projects/sentry-oidc
```

Tags include the Sentry release tag and the plugin version:

```
sentry-<sentry-tag>-oidc-<plugin-version>
```

For example:

```
ghcr.io/jdc-projects/sentry-oidc:sentry-26.11.0-oidc-9.1.1
ghcr.io/jdc-projects/sentry-oidc:latest
```

The Sentry base version is pinned in the workflow (`SENTRY_TAG`, a `ghcr.io/getsentry/sentry` semver tag — note GHCR uses semver tags; the Docker Hub `getsentry/sentry` mirror is `nightly` / `sha-<commit>` only). Each published image is tied to that specific Sentry release. The mutable `latest` tag points at the most recent build.

## Configuration

The provider is driven entirely by `OIDC_*` settings in `sentry.conf.py`. With the [sentry-kubernetes Helm chart](https://github.com/sentry-kubernetes/charts), inject these via the chart's `config.sentryConfPy` value (point this image at the chart via `images.sentry.repository`):

```python
OIDC_CLIENT_ID = "sentry"
OIDC_CLIENT_SECRET = "<client-secret>"
OIDC_SCOPE = "openid email profile"
# Issuer base URL — discovery happens at <OIDC_DOMAIN>/.well-known/openid-configuration
OIDC_DOMAIN = "https://idp.example.com/realms/primary"
# Optional: label shown on the Sentry login button (defaults to the issuer)
OIDC_PROVIDER_NAME = "Homelab SSO"
```

| Variable | Description | Example |
| --- | --- | --- |
| `OIDC_DOMAIN` | OIDC issuer base URL (discovery doc fetched from `<OIDC_DOMAIN>/.well-known/openid-configuration`) | `https://idp.example.com/realms/primary` |
| `OIDC_CLIENT_ID` | OAuth/OIDC client id | `sentry` |
| `OIDC_CLIENT_SECRET` | OAuth/OIDC client secret | `********` |
| `OIDC_SCOPE` | OIDC scopes to request | `openid email profile` |
| `OIDC_PROVIDER_NAME` | Provider display name in the Sentry UI (optional) | `Homelab SSO` |

Login is then available at `/auth/sso/`. The OIDC redirect URI to register at the IdP is:

```
https://sentry.example.com/auth/sso/
```

If the IdP does not support OIDC discovery, the individual endpoints can be set explicitly (`OIDC_AUTHORIZATION_ENDPOINT`, `OIDC_TOKEN_ENDPOINT`, `OIDC_USERINFO_ENDPOINT`, `OIDC_ISSUER`) — see the [sentry-auth-oidc README](https://github.com/siemens/sentry-auth-oidc).

> Sentry does not allow the very first user to be created via SSO. Bootstrap the initial administrator with an email/password first (or via the chart's `user` value), then OIDC login (including for that user) becomes available.

## Building

The `Create and publish a Sentry OIDC Docker image` workflow builds and pushes to GHCR on:

- **push to `trunk`** — rebuilds when the recipe changes,
- **manual dispatch** — override the Sentry tag / plugin version for a one-off.

The Sentry version and plugin version are **pinned** in the workflow (`SENTRY_TAG`, `PLUGIN_VERSION`). To upgrade Sentry, bump `SENTRY_TAG` (and `PLUGIN_VERSION` if applicable), then commit to `trunk` — the push triggers a rebuild. Output is tagged both `sentry-<tag>-oidc-<plugin-ver>` and `latest`, with a build-provenance attestation.

Manual dispatch inputs (both optional):

- `sentry_tag`: build from a specific Sentry release tag (defaults to the pinned `SENTRY_TAG`),
- `plugin_version`: override the plugin version (defaults to the pinned `PLUGIN_VERSION`).

To build locally:

```bash
docker build \
  --build-arg BASE_IMAGE=ghcr.io/getsentry/sentry:26.11.0 \
  --build-arg SENTRY_AUTH_OIDC_VERSION=9.1.1 \
  -t sentry-oidc:test \
  docker
```

## Licensing

The build recipe in this repository (Dockerfile, workflow, README) is MIT-licensed — see [LICENSE](./LICENSE). The produced Docker image bundles:

- **Sentry** under the [Functional Source License (FSL-1.1-MIT)](https://fsl.software/) — a Fair Source license that becomes Apache-2.0 after two years. Adding an OIDC plugin does not remove or circumvent any Sentry license enforcement and does not compete with Sentry's offering.
- **sentry-auth-oidc** under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).

This project is not affiliated with or endorsed by Sentry or the sentry-auth-oidc maintainers.
