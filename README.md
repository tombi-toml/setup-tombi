# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.11
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.11
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.11
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.11
  with:
    archive-checksum: '526c5f97d356a40d0d242b9c8c967065918f8a9d62a2a88285ca68052a51a2a3'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `c18679afac44e373d49ba75b9d1cff0878f4b615866809ca9441a4314d59b654` |
| `aarch64-pc-windows-msvc` | `c2669dc063ee376e8e9c13116bb0dc137a53cabe62e979092dbe51927ce889a4` |
| `aarch64-unknown-linux-musl` | `2fa68baebde8f731a87d0e897cb8fc305945674855adb41275a6f42c190ef639` |
| `arm-unknown-linux-gnueabihf` | `ad0e0796d32c7a219f7c214c3b793efb9d9abf8e1734fcb665ea004c67c8d5fc` |
| `x86_64-apple-darwin` | `97cf0940c801c399e3419bae54c405037dac15c3d58f324e12c3796965fda986` |
| `x86_64-pc-windows-msvc` | `4b8efb030559909f8026e9b49877be899492ca8b067c9657e7470edb08dbbb4b` |
| `x86_64-unknown-linux-musl` | `526c5f97d356a40d0d242b9c8c967065918f8a9d62a2a88285ca68052a51a2a3` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.11
  with:
    binary-checksum: '77b5877f840b0d9a6701c0e7d42d991136ccc058c522e56f704237c8a2075461'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `d45a5909bd547f6349ec2e7cb1f10a01e508e67ca1e288f3550d374ce7feaba4` |
| `aarch64-pc-windows-msvc` | `e4fd961e44bdfaaf2d4e2dc8e6f060400caca7990f7ee0a859ca74a705f6cea3` |
| `aarch64-unknown-linux-musl` | `8a0146c6beb115964147b2ed71214470ba6e66765ede1fa7442c44d6854f002f` |
| `arm-unknown-linux-gnueabihf` | `1834cbecd1384362c74ba3071b15afe21a5cd5f2c9876d9318bb20749b5efa20` |
| `x86_64-apple-darwin` | `07522d653348e27c8ac2e8e041b8bebd0762728ea754025af01e00ee61eb2613` |
| `x86_64-pc-windows-msvc` | `273fdafb885ab9194c30412815cbd0a0540335052b0d88bb471ad06c3c125d5d` |
| `x86_64-unknown-linux-musl` | `77b5877f840b0d9a6701c0e7d42d991136ccc058c522e56f704237c8a2075461` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.11
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.11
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
      - uses: tombi-toml/setup-tombi@v1.12.11
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
