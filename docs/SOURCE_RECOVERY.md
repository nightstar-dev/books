# Source recovery and integration checklist

This repository remains a planning-stage learning project until its original source is recovered. Do not copy real book records, credentials, editor caches or generated binaries into the repository.

## Recover and verify
- Locate the original project directories, including Maven/Gradle files, Java source, frontend source, package manifests and lockfiles if present.
- Exclude .env files, private keys, local databases, node_modules, target, build output and IDE credentials. Supply placeholder settings separately.
- Determine the confirmed runtime, dependencies, storage and actual feature scope from source.
- Run a clean build and tests against disposable data before documenting any implementation.
- Review licensing and provenance before adding third-party code or assets.

## Integration
Add recovered source on a dedicated review branch, then implement reproducible setup, validation, unit/integration tests and CI. A documentation-only workflow passing is not evidence that an application builds.

No application source has been invented for the portfolio.
