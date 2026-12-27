# arc-runners

Custom [Actions Runner Controller (ARC)](https://github.com/actions/actions-runner-controller) runner images for homelab CI/CD.

## Images

| Image | Base | Adds | Use case |
|-------|------|------|----------|
| `homelab-core` | `ghcr.io/actions/actions-runner` | `python3-pip` | CI lint and pre-commit jobs |
| `homelab-pr-impact` | `ghcr.io/actions/actions-runner` | gh, helm, crane, uv, kubectl, node, claude-code | PR impact assessment |

Images are published to `ghcr.io/jlaska/arc-runners/<image>:<tag>`.

## Build locally

```bash
make build    # build both images
make test     # run smoke tests
```

## CI/CD

Pull requests build and test both images. Publishing a GitHub Release builds, tests and pushes both images, tagged with the release version.

Dependabot tracks base image updates and GitHub Actions versions.
Tool versions in `homelab-pr-impact/Dockerfile` are updated by hand.

## Releases

1. Merge the change to `main`.
2. Publish a [GitHub Release](https://github.com/jlaska/arc-runners/releases/new) with a new tag such as `3.0.1` (no `v` prefix).

Bump the patch version for updates, the minor version for new tools, and the major version for breaking changes. A version can't be published twice.

**Release after every runner update.** GitHub stops sending jobs to runners that fall too far behind, and merging the update doesn't publish it.

Versions start at `3.0.0`. Older `2.x` tags are runner versions, and `latest` is no longer updated.
