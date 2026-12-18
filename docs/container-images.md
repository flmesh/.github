# Container image standards

Use GitHub Container Registry (GHCR) for published container images. Choose package visibility deliberately; repository and package visibility are separate settings.

- Build for the architectures supported by the project; do not claim support for untested platforms.
- Validate the image and scan dependencies before publication. For multi-platform releases, verify each architecture and the final OCI index.
- Publish immutable version identifiers by convention; do not overwrite released version tags. Mutable aliases such as latest should only identify approved releases.
- Record source revision, version and appropriate OCI labels. Publish SBOMs and provenance according to the project's supply-chain policy.
- Grant package write permissions only to publication jobs that require them. Pull request validation must not publish production images.
- Verify published digests and expected platform manifests.

## Package lifecycle

For projects adopting a latest-two release policy, retain the latest and immediately preceding supported releases, plus their referenced platform manifests, attestations, provenance and necessary digest-tagged artifacts. Preserve additional versions required for rollback or support. Do not delete by raw package-version count: a single multi-platform release can span several registry entries.

Inventory and dry-run any cleanup, verify the retained image graph, and verify pulls and attestations afterward. Package cleanup is separate from [Actions artifact retention](artifact-retention.md).
