# Release management

Each project should document its versioning scheme (for example SemVer or CalVer), supported platforms, release trigger and rollback procedure.

1. Validate the exact source revision and dependencies.
2. Build and test release inputs; verify security evidence and checksums as applicable.
3. Publish only through the project's authorized release path, never from an untrusted pull request.
4. Associate release tags, notes, durable assets and container digests with the same source revision.
5. Verify publication and record any failures before promoting mutable aliases.

Use GitHub Releases for durable downloadable release assets and GHCR for images. Do not rely on short-lived Actions artifacts for distribution. Avoid silently replacing a published release; issue a corrective version when necessary.

Tagged releases, release automation and explicitly authorized manual dispatch are all acceptable when appropriate to the project. Keep repository-specific release rules documented. See [container images](container-images.md) and [supply-chain security](supply-chain-security.md).
