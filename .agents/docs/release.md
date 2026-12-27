# Releasing

1. Change the version in the `FROM` line of `Dockerfile` and the image reference in `action.yml`.
2. Push a semantic version tag:

```bash
git tag v18.1.1
git push origin v18.1.1
```

The release workflow validates the tag, creates a GitHub release, pushes `linux/amd64` and `linux/arm64` images to Docker Hub tagged `v18.1.1`, `18.1.1`, `18.1` and `18`, and attaches SBOM and provenance attestations.
