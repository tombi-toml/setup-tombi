# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.6
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.6
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.6
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.6
  with:
    archive-checksum: '5448404fc0e09107037bd8ad5e2e25a5ffdccd0a4f1c1480b48d6b4d16bc3c9c'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `9d4075fefe2357db5920e6b753f2a836ac6820c2eda135b246f0e956b66c9939` |
| `aarch64-pc-windows-msvc` | `ac1813a0fbc17ea78fe253bb7a2f84fd552c6f37b554d78dcd4ff765d5432650` |
| `aarch64-unknown-linux-musl` | `ed7922c2b435a6c45b31d8b10342134f8fcc02a0047f5cafd160d986f42c14ec` |
| `arm-unknown-linux-gnueabihf` | `0495c0c192c506529268e151b5336bf9b8e5524e4fca042dd181aa984134d4d9` |
| `x86_64-apple-darwin` | `b2401d54ae2fd8e4894f8dfc70d48a8f9dcd0ca07a6b104b634608152eaa1220` |
| `x86_64-pc-windows-msvc` | `5da8117fdadc6ae0968a38daba3bb4aa26b10bee84285cbbb9f5ff85bf6d9703` |
| `x86_64-unknown-linux-musl` | `5448404fc0e09107037bd8ad5e2e25a5ffdccd0a4f1c1480b48d6b4d16bc3c9c` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.6
  with:
    binary-checksum: 'f7f2f040ca9dfc6fa3410a62ade0a1249a1ffe26897edef8aec0f9e5e0f28bc3'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `06372d06278d39e6c9d06dcd9b6e520cfd148cc58e4ebf68950557ced79dc853` |
| `aarch64-pc-windows-msvc` | `156a015076a52d52dfe6f6cbcc11aa52718cd56185e93749234e2b2a7d6e8e4b` |
| `aarch64-unknown-linux-musl` | `0f7d77975cb772fd40bda8a749bf2f8e37ffc789ddfd7382ab1d80883bc102c7` |
| `arm-unknown-linux-gnueabihf` | `31ab9c54cfe31c6e617d34c370aac74fb15b6617c0199231ee4b74215b8ebdec` |
| `x86_64-apple-darwin` | `2fa7fdf443d990e35a6037f56f9f4c699441e7ab99bbd57de9d09fddcf3e7d18` |
| `x86_64-pc-windows-msvc` | `10ef881ac48c3d7cedfe8ecfcf046a146efca60d285f96636455bfe83adba78a` |
| `x86_64-unknown-linux-musl` | `f7f2f040ca9dfc6fa3410a62ade0a1249a1ffe26897edef8aec0f9e5e0f28bc3` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.6
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.6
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
      - uses: tombi-toml/setup-tombi@v1.12.6
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
