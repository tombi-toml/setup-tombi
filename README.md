# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.7
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.7
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.7
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.7
  with:
    archive-checksum: '5290a3849fdc877c1fc403ed424f2b065d3ff43fa34a40fa7d6df5432114c72d'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `0aa9a21ff6b5fd71bc7c22ff748d6fa90c49358d84ce2191adceab62fe4ba240` |
| `aarch64-pc-windows-msvc` | `1e98775cbf2ed19eaa1a9a7800cb3f21df916e550b481ca010a6ac57c6558b03` |
| `aarch64-unknown-linux-musl` | `4df3a04d485f35069b5a65a93b145aba386591473b8d6a0721e18b3266e90dad` |
| `arm-unknown-linux-gnueabihf` | `c5bcca36e12f3cbb13ada6fd44471efb1234b4d1fc9cc51fb85193850ef17013` |
| `x86_64-apple-darwin` | `1de54fba2182e919404cbc77bb034b6ac1bdfbee184d9a41cbab53d334f588d8` |
| `x86_64-pc-windows-msvc` | `ffad50e16fd3e8fd69c128647e0c8de8964bdeed40a32d41ad5d84c7b5595652` |
| `x86_64-unknown-linux-musl` | `5290a3849fdc877c1fc403ed424f2b065d3ff43fa34a40fa7d6df5432114c72d` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.7
  with:
    binary-checksum: 'b251f2ae707159cd9ba8ad2443a5e31102404e4210d80a1ceadf6dbde3a306bd'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `ac03eb5b46a21657a95ae01d8498e338e4d47abd0277ae8d74f2a638c30444a0` |
| `aarch64-pc-windows-msvc` | `90a77bc8af6791ecbf0d9bf3979d2afea43d823ad12334f979c1d77ff150c31f` |
| `aarch64-unknown-linux-musl` | `31fd03ab7b4a57b89a8a4d07716118d5b706a856fc5d2b0ec36395f736b68f7f` |
| `arm-unknown-linux-gnueabihf` | `4f5d324eeada3f0b6bbd4479a201e4cc4fe9f759933c527cdb167ed0b7dabd82` |
| `x86_64-apple-darwin` | `75496c01cc47532294f2114d157d9a64b993e23ebab56705d8b453fc7a52a240` |
| `x86_64-pc-windows-msvc` | `acefa0569967e0e8e25aecd1139fa5c3f65f0a33763f3b769294ee5c23f6a421` |
| `x86_64-unknown-linux-musl` | `b251f2ae707159cd9ba8ad2443a5e31102404e4210d80a1ceadf6dbde3a306bd` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.7
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.7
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
      - uses: tombi-toml/setup-tombi@v1.12.7
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
