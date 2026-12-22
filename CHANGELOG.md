# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- `deploy-helm`: delete the kubeconfig after the deploy, also when it fails
  or is cancelled, and keep it in the runner's temporary folder, readable
  only by the runner's user. Before, it stayed in the job's workspace
  (BAN-1642).

## [1.1.0] - 2026-11-02

### Added

- `setup-poetry`: set up Python and Poetry and restore the cached
  virtualenv, moved from `hcms`. The cache key includes the workspace
  path, so a self-hosted runner never restores a virtualenv built in
  another runner's directory.

## [1.0.0] - 2026-11-02

### Added

- `deploy-helm`: deploy a Helm chart to Kubernetes, moved from
  `elderbot-android-app`. `main-url` is optional for charts without an
  Ingress, and `namespace` no longer has a default.

[Unreleased]: https://github.com/center-for-humans-and-machines/github-actions/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/center-for-humans-and-machines/github-actions/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/center-for-humans-and-machines/github-actions/releases/tag/v1.0.0
