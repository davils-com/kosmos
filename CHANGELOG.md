# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.1.1

### Fixed
- **The weekly GHCR cleanup deleted every image in the registry.** `actions/delete-package-versions`
  with `delete-only-untagged-versions` knows only tagged from untagged, and in an OCI index the
  platform manifest and the attestation manifest carry no tag of their own - only the index does.
  GHCR lists each of them as a package version, so the job deleted exactly what every tag pointed
  at. The damage was invisible from the outside: all tags remained, all of them still resolved to an
  index, and every pull failed with `manifest unknown` on a digest that no longer existed. It took
  every release with it, back to `1.0.0`, on the first Monday it ran.

  Replaced with `dataaxiom/ghcr-cleanup-action`, which reads the indexes first and treats a manifest
  referenced by one as in use whatever its tags. Three things were added with it: `older-than: 7
  days`, because publishing is not atomic and an image is legitimately untagged between the build
  phase and tag promotion; `validate: true`, which fails the job when an index is left without its
  platform manifests, so a repeat cannot be silent; and a `dry-run` input on `workflow_dispatch` for
  checking a change to this file before it runs for real.

  **The images have to be rebuilt and pushed** - the tags are still there and still empty. Nothing
  in the Dockerfile or the build definition changed.

## 1.1.0

### Added
- **Multi-variant image**: build targets `base`, `native`, `android`, `chrome` and `full`, so a
  consumer pulls only the toolchain it needs. Plain tags (`:<ver>`, `:latest`) still point at
  `full` for backward compatibility; variants publish as `:<variant>-<ver>` / `-<major.minor>` /
  `-latest`. Defined in `docker-bake.hcl`.
- **Native toolchain** in `native`/`full`: CMake, `pkg-config`, `libsecret-1-dev`,
  `build-essential` (for JNI / C-interop, e.g. Kreate).
- **Supply-chain hardening** in CI: scan-then-promote flow — every variant is built by digest and
  Trivy-gated (SARIF to code scanning) in one phase, and tag promotion + keyless cosign signing run
  in a separate phase that only starts once all variants pass, so a single failed build publishes
  nothing. Includes CycloneDX SBOM + SLSA provenance attestations.
- **Automation**: Dependabot (base-image digest + Actions), weekly GHCR cleanup of untagged
  manifests, `.dockerignore`.
- **Documentation**: Writerside doc set under `docs/`, published to GitHub Pages via
  `.github/workflows/writerside.yml`.

### Changed
- **Tool versions bumped to latest**: Gradle `9.5.1` → `9.7.0`, Android build-tools `35.0.1` →
  `36.1.0`, command-line tools → `15859902`. JDK stays 17 (LTS target) and Android platform 36.
- **Multi-stage build**: tools are downloaded/extracted in throwaway builder stages and only the
  finished artifacts are copied into the final layers — zips, apt lists and SDK caches no longer
  ship. Base image pinned by digest.
- `rustup` installed with the `minimal` profile; docs stripped.
- All GitHub Actions pinned by commit SHA; CI builds `linux/amd64`.

### Fixed
- `RUn` typo in the Dockerfile.

## 1.0.2

### Added
- Integrated Trivy for automated vulnerability scanning of the Docker image.

### Changed
- Updated Dockerfile base image to `eclipse-temurin:17-jdk-jammy` for improved compatibility and security.

## 1.0.1

### Added
- Comprehensive English documentation in `README.md` including project overview, features, and usage instructions.

### Changed
- Updated Dockerfile to use Eclipse Temurin 17 JDK as the base image.
- Upgraded Gradle from 9.4.1 to 9.5.1.
- Upgraded Android Command-Line Tools to version 14742923_latest.
- Renamed `scripts/install-chore-headless.sh` to `scripts/install-headless-chrome.sh` for clarity.
- Simplified GitHub Actions workflow by removing branch triggers and optimizing tag handling.

## 1.0.0

### Added
- Initial release of the Kosmos development environment.
- Docker-based setup with support for Android, Rust, and Gradle development.
- Android SDK (Version 36) and Build Tools (35.0.1) installation support.
- Rust toolchain installation script and integration.
- Gradle (9.4.1) installation and configuration.
- Google Chrome Headless support for automated testing.
- GitHub Actions workflow for building and pushing Docker images to GitHub Container Registry.
- Project documentation including License (Apache 2.0) and Code of Conduct.
