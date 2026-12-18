# CI/CD standards

These are baseline recommendations for GitHub Actions workflows. Adapt them to the project and document exceptions.

- Validate pull requests and changes to the default branch with appropriate tests and build checks.
- Prefer explicit least-privilege permissions, normally contents: read for validation; grant write access only to jobs that need it.
- Pin third-party actions to full commit SHAs with version comments where practical; use dependency automation such as Renovate to keep pins current.
- Avoid exposing secrets or privileged tokens to untrusted pull request code. Disable persisted checkout credentials when not needed.
- Use job timeouts and appropriate concurrency controls; cancel superseded PR runs when safe.
- Keep temporary artifacts small and follow [artifact retention](artifact-retention.md).
- Protect the default branch with review and required checks appropriate to each repository. Review configuration changes before enabling enforcement.

Existing projects use different build and release designs. Standardize outcomes before extracting reusable workflows. Workflow templates are starter copies, not automatic enforcement.
