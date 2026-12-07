<!-- TFLint container images: pluggable Terraform linter, using CMD instead of ENTRYPOINT -->

# TFLint container images

[TFLint](https://github.com/terraform-linters/tflint), the pluggable Terraform linter, packaged as a multi-arch container image. Built on Alpine from the official release binaries, and rebuilt for every upstream release.

Source: [github.com/its-me/image.tflint](https://github.com/its-me/image.tflint)

Unlike the [official image](https://github.com/terraform-linters/tflint/blob/master/Dockerfile), which uses `ENTRYPOINT ["tflint"]`, this image uses `CMD ["tflint"]`, so the command can be replaced at runtime: drop into a shell to inspect the environment, debug plugin issues, or use the image as a base.

## Usage

```
docker run --rm -v "$PWD:/builds" 1tsme/tflint:latest
docker run --rm -v "$PWD:/builds" 1tsme/tflint:latest tflint --recursive
docker run --rm -it 1tsme/tflint:latest sh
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

## License

[MIT](https://github.com/its-me/image.tflint/blob/main/LICENSE)
