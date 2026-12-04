# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0] - 2026-12-04

### Added

- Dependabot updates for uv, GitHub Actions and pre-commit hooks
- Secret scanning with gitleaks
- 90% coverage floor on tests and on changed lines (`COV_MIN`)
- Diff coverage check in CI

### Changed

- `pydantic-settings` dependency now accepts any 2.x version (`>=2.16.4,<3.0.0`)
- Dependency bounds widened to major versions
- GitHub Actions pinned to commit SHAs
- `make install` now installs the git hooks
- CI runs only on `main`, and lint and tests run in parallel
- Upgrade dependencies

### Removed

- `make docs-deploy` target
- Coverage report artifact upload in CI

## [0.4.0] - 2026-08-25

### Added

- Static analysis of GitHub Actions workflows with zizmor
- Vulnerability audit of dependencies with `uv audit`

### Changed

- Upgrade dependencies

### Removed

- `uv-lock` and `uv-secure` pre-commit hooks

## [0.3.3] - 2026-06-23

### Changed

- Upgrade dependencies

## [0.3.2] - 2026-03-27

### Changed

- Upgrade dependencies


## [0.3.1] - 2026-03-06

### Changed

- Upgrade dependencies


## [0.3.0] - 2026-01-06

### Changed

- Migrated from Rye to uv
- Type checking with ty


## [0.2.0] - 2025-07-17

### Changed

- Python version to 3.13
- Upgrade dependencies


## [0.1.0] - 2025-03-20

### Added

- Initial release of the configuration library
- ConfigContract abstract base class defining the configuration interface
- Environment enum with DEVELOPMENT, STAGING, and PRODUCTION options
- LogLevel enum mapping to standard Python logging levels
- Settings class using Pydantic for environment variable loading
- Support for .env file configuration
- Type-safe configuration with validation
- Helper methods for environment checking

