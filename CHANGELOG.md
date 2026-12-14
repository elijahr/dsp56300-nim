# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Updated Polyform project template from `v0.8.1` to `v0.9.0` (Renovate-only dependency updates with `rangeStrategy: "update-lockfile"`, grouped Nimble/GitHub Actions/dev dependency rules, and `renovate-verify.yml` replacing Dependabot version updates).
- Updated Polyform project template from `v0.2.2` to `v0.8.1` (bounded Nim test runner with portable timeout fallback, bundled `just test-fast`, cross-workspace `ccache` + `-ffile-prefix-map` compiler caching, Nimony 3.0 compatibility check, repository protection scripts, and dotfile-default `.gitignore`).

### Added
- Initial project scaffolding via Polyform.
