# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.5
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.5
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.5
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.5
  with:
    archive-checksum: '231620e05e1fb5a7b44af9323098df4cf299b6ac427c965925613c55e22ee5f2'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `ac90037b2e73327454549454d75c8afd43a10de2757a6b3af6f5a4c51210a109` |
| `aarch64-pc-windows-msvc` | `80b59dfa57218b44f8c7ec67af1739202bd8416f9412682d9db6095a5bcb67a1` |
| `aarch64-unknown-linux-musl` | `f87a646da094ee712a283faa6fc68d24044f976edbad83a5b195263107eac37a` |
| `arm-unknown-linux-gnueabihf` | `0469632f1f4d755e93efb4c90383bd8c5e5a5f332d3d0ffd60945b8141010555` |
| `x86_64-apple-darwin` | `df94e38632caffb4ba38c210b0cdef986a7374eea71fb10ae74e3eedc887b756` |
| `x86_64-pc-windows-msvc` | `5a267843649122a12e8ee9e9452a0c6d7d46456861e5979fe685b59cccd80e66` |
| `x86_64-unknown-linux-musl` | `231620e05e1fb5a7b44af9323098df4cf299b6ac427c965925613c55e22ee5f2` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.5
  with:
    binary-checksum: '53e7dcc4ec30f8927347f7c8bf1fc665f24ecd0b34ea9c4c19af8bed3386f082'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `f9c72da7843351313919aba00e0e4ad172174dc958d9ffd2d00bbdc7d34ef4b7` |
| `aarch64-pc-windows-msvc` | `2da6491a1667bfdd4bf025b838b0b2eb4bbaf81c5eb09bbc223b64db1224de32` |
| `aarch64-unknown-linux-musl` | `f1b0103d8f62a37c7b1d44bf1a38d51f1e566ab484b159fad15e7b4825018a72` |
| `arm-unknown-linux-gnueabihf` | `85fad9113a1d7bcb10d45c9784b1d52f45dd8386612b820651c840bdc9c88bb9` |
| `x86_64-apple-darwin` | `ba4d275437229f7beb68047b807dea3ad8f323bad83861aa29937e29ae15588b` |
| `x86_64-pc-windows-msvc` | `fb891fccf98ff2d18e3e560ca9a93da8ff4b6e1b147ed51ebe5812eaeb4062c7` |
| `x86_64-unknown-linux-musl` | `53e7dcc4ec30f8927347f7c8bf1fc665f24ecd0b34ea9c4c19af8bed3386f082` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.5
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.5
  with:
    enable-cache: true
  env:
    TOMBI_CACHE_HOME: ${{ runner.temp }}/tombi-cache
```


## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `version` | Version of Tombi to install (e.g., "1.0.0", "latest"). When omitted, installs the Tombi version that matches the `setup-tombi` release version. Mutually exclusive with `lockfile` | No | `setup-tombi` release version |
| `lockfile` | Path to a lock file used to resolve Tombi version. Supported: `uv.lock`, `poetry.lock`, `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock`, `mise.lock` | No | - |
| `archive-checksum` | SHA256 checksum to validate the downloaded archive before extraction. Accepts `<hex>` or `sha256:<hex>` | No | - |
| `binary-checksum` | SHA256 checksum to validate the installed executable binary. Accepts `<hex>` or `sha256:<hex>` | No | - |
| `checksum` | ⚠️ Deprecated. Alias for `binary-checksum` | No | - |
| `enable-cache` | Persist the Tombi cache using GitHub Actions cache. Supports `true`, `false`, and `auto` | No | `auto` |

## Example workflow

```yaml
name: TOML Validation

on:
  push:
    paths:
      - '**.toml'
  pull_request:
    paths:
      - '**.toml'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: tombi-toml/setup-tombi@v1.12.5
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
