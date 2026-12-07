# TFLint container images

[TFLint](https://github.com/terraform-linters/tflint), the pluggable Terraform linter, packaged as a multi-arch container image. Built on Alpine from the official release binaries, and rebuilt for every upstream release.

Unlike the [official image](https://github.com/terraform-linters/tflint/blob/master/Dockerfile), which uses `ENTRYPOINT ["tflint"]`, this image uses `CMD ["tflint"]`, so the command can be replaced at runtime: drop into a shell to inspect the environment, debug plugin issues, or use the image as a base.

## Usage

```
docker run --rm -v "$PWD:/builds" ghcr.io/its-me/tflint:latest
docker run --rm -v "$PWD:/builds" ghcr.io/its-me/tflint:latest tflint --recursive
docker run --rm -it ghcr.io/its-me/tflint:latest sh
```

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Latest TFLint release |
| `<version>` | Specific TFLint release (e.g. `0.66.0`) |

## Platforms

`linux/amd64` · `linux/arm64` · `linux/arm/v7` · `linux/386`

## Registries

| Registry | Image |
|----------|-------|
| GitHub Container Registry | [`ghcr.io/its-me/tflint`](https://ghcr.io/its-me/tflint) |
| Docker Hub | [`1tsme/tflint`](https://hub.docker.com/r/1tsme/tflint) |
| Quay.io | [`quay.io/itsme/tflint`](https://quay.io/repository/itsme/tflint) |

## How it's built

- A daily check (00:00 UTC) dispatches the release workflow for every stable [TFLint release](https://github.com/terraform-linters/tflint/releases) that has no tag in this repository yet
- The release workflow builds each platform, pushes it by digest to GHCR, assembles a multi-arch manifest, then copies it to Docker Hub and Quay.io
- The repository tag is created once the release is published everywhere, so a failed release is retried by the next check
- `latest` only moves when the built version is the newest upstream release

## License

[MIT](LICENSE)
