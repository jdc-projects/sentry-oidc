# Default pins a specific immutable Sentry release tag; the CI workflow passes
# the same pin via BASE_IMAGE. Keep this in sync with SENTRY_TAG in the workflow.
# GHCR uses semver tags (26.11.0) — the Docker Hub `getsentry/sentry` mirror is
# `nightly` / `sha-<commit>` only, so always pull from ghcr.io/getsentry/sentry.
ARG BASE_IMAGE=ghcr.io/getsentry/sentry:26.11.0

FROM ${BASE_IMAGE}

# Layer generic OIDC SSO on top of the upstream Sentry image using the
# third-party sentry-auth-oidc plugin (Apache-2.0, https://github.com/siemens/sentry-auth-oidc).
#
# Sentry ships native SAML2, Google OAuth and GitHub OAuth, but NO native
# generic OIDC provider. This plugin adds one. It registers itself via the
# `sentry.apps` entry point (`oidc = oidc.apps.Config`) on install, so Sentry
# auto-discovers the auth provider at startup — no source patching, no
# INSTALLED_APPS edit, no custom Django settings module. The provider is
# activated at runtime by the OIDC_* settings injected into sentry.conf.py
# (e.g. via the Helm chart's `config.sentryConfPy` value).
ARG SENTRY_AUTH_OIDC_VERSION=9.1.1
# From 26.11.0 the base image's venv (/.venv, and its site-packages) is owned
# by root with no write bit for the `sentry` user the image runs as, so the
# install has to happen as root. Switch back afterwards so the image keeps
# running unprivileged, as the base image does.
USER root
RUN pip install --no-cache-dir "sentry-auth-oidc==${SENTRY_AUTH_OIDC_VERSION}"
USER sentry
