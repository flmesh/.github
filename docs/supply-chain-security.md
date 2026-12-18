# Supply-chain security

Use controls proportionate to project risk and distribution model.

- Track dependencies and lock versions where supported; review automated dependency updates.
- Generate machine-readable SBOMs for distributed images where practical (SPDX or CycloneDX). Include architecture-specific evidence when contents differ.
- Scan images and dependencies before release. Define severity gates and exception handling per project; document accepted risks and revisit them.
- Preserve failed scan evidence for diagnosis under the [retention policy](artifact-retention.md).
- Verify checksums when transferring release inputs between jobs. Publish checksums for downloadable assets where appropriate.
- Generate and verify build provenance or attestations for distributed artifacts where supported. Associate evidence with the published digest, not only a mutable tag.
- Use narrowly scoped credentials and permissions. Never embed secrets in images, logs, artifacts or public documentation.
- Consider periodic rescanning of published images to detect newly disclosed vulnerabilities.

Report vulnerabilities using the [security policy](../SECURITY.md). These recommendations do not assert that every existing repository implements every control.
