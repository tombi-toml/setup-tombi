# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.1
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.1
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.1
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.1
  with:
    archive-checksum: 'd7b4d8e8934e28fce9675e6bab8208c0f640867c1fffc32f611da0203c6b3f3c'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `1ca8be7d5be04c18287559d5021056e85669e36d3e770e65eff5b1674bbbf21e` |
| `aarch64-pc-windows-msvc` | `c403075596df5ab524cc8dfc44ce143d3f35e79f156ffe8d39d8d47b4d831638` |
| `aarch64-unknown-linux-musl` | `44cb07157f8638423b6c3f78f5f7c99286cbc2ff7c70d0de12f68039c4a63d61` |
| `arm-unknown-linux-gnueabihf` | `7be632dae5f6f3c184866de81bac4099eeb09b8c5e42457c746d9dfe142e639d` |
| `x86_64-apple-darwin` | `cc4bcc81229226cf8be9ced9125718211232799ff577563fb68b63f29c92fd29` |
| `x86_64-pc-windows-msvc` | `0eb30c574f434a2037e7785d5a9de54574d5424bc9249826493003aa33a39d40` |
| `x86_64-unknown-linux-musl` | `d7b4d8e8934e28fce9675e6bab8208c0f640867c1fffc32f611da0203c6b3f3c` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.1
  with:
    binary-checksum: '6d9f8663f27e0ac220ca3f71c58d14e60ecc61addb30d179fe3c832ef42c3033'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `12c44c14d4546fb18e3b35ffd0800a82a37bcd23310892e41647c264d358d8cb` |
| `aarch64-pc-windows-msvc` | `8d25f1f779c2d1b89d263138dcf3cbced7fb94e5a33903836c097b187cdea315` |
| `aarch64-unknown-linux-musl` | `8ae8fc3f5dac0921c94686b48eee6de04f7bde7fbedd21564027c32f4ebfe0ed` |
| `arm-unknown-linux-gnueabihf` | `9eec4c6361dd9418cac97702983f7a67074e9a145bf2babb4554ab1e5231891b` |
| `x86_64-apple-darwin` | `c776c1d89d7e58e0f266642e36aadfb92d81c81dbce54ae517e60d59369a4630` |
| `x86_64-pc-windows-msvc` | `972d7f5d92878262f55cdffc98f794c5a463a0e336135d97744aa2dee7d2e850` |
| `x86_64-unknown-linux-musl` | `6d9f8663f27e0ac220ca3f71c58d14e60ecc61addb30d179fe3c832ef42c3033` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.1
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.1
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
      - uses: tombi-toml/setup-tombi@v1.12.1
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
