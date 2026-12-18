# Actions artifact retention

Use short, explicit retention for temporary build artifacts and retain diagnostic evidence long enough for review.

| Artifact type | Retention |
| --- | --- |
| Intermediate container images | 1 day |
| Intermediate release bundles and OCI layouts | 1 day |
| Successful build evidence | 3 days |
| Failed security scan reports | 7 days |
| Published image security reports | 14 days |
| Docker build records | 7 days |
| Organization default (recommended setting) | 7 days |

Publish durable release assets to GitHub Releases and container images to GHCR. Do not use Actions artifacts as a permanent release archive.

Set `retention-days` explicitly on upload-artifact steps. For Docker build records, set `DOCKER_BUILD_RECORD_RETENTION_DAYS: "7"` where supported, or disable record upload when not useful. These settings do not disable image provenance.

Upload large artifacts only when needed by a downstream job or an explicit diagnostic requirement. Keep sufficient time for dependent jobs and reruns; document exceptions. Consider cleanup after verified publication as a separate, carefully reviewed optimization.

Changing retention does not retroactively change existing artifact expiration dates. Monitor private-repository storage and billing separately from GHCR package inventory. Deleting artifacts prevents further storage accrual, not charges already incurred.

References: [GitHub Actions artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts), [Docker build action](https://github.com/docker/build-push-action).
