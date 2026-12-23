# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.3
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.3
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.3
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.3
  with:
    archive-checksum: '19a25116c0fd414c612a323c6dfe86dd74c2e860e1a9bd8d161466cb12a21dcd'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `19fbfa6dd441ae0058f9e5736ae64aa80499ca9f1a895690a07c6339ac79280f` |
| `aarch64-pc-windows-msvc` | `a4b7899d5e3c6ef9a52f10c75526e425522af3bcc142e2110fb99d1f2ddc08ed` |
| `aarch64-unknown-linux-musl` | `84511e831f222da3e750cd00f9b09c435cd08985513f2aca67123ad863fa3321` |
| `arm-unknown-linux-gnueabihf` | `e851559625c066b6a822e0cbe485dea49e24acf238a3297706d24ec0f5ab6e5e` |
| `x86_64-apple-darwin` | `9b6ccf3ab7f5fc440b8a39608634ad13233270ef4a339ea3b9166484b8c97d9b` |
| `x86_64-pc-windows-msvc` | `1dead64017aba2229b062f23cbb2e87da6d89583621016a61b435888a8059726` |
| `x86_64-unknown-linux-musl` | `19a25116c0fd414c612a323c6dfe86dd74c2e860e1a9bd8d161466cb12a21dcd` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.3
  with:
    binary-checksum: '4d5cd596e46acbc21a9ffc497dad962f827782f9e60e4a3ac9f93b9b011ff6e3'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `012181575f42126661454278c11adbe4f00ef798d203b13d10f4b259429f986e` |
| `aarch64-pc-windows-msvc` | `f90e42516f301f51e8a53edcedc08c0be4738819e10639f58fb6c4fddc4eabcf` |
| `aarch64-unknown-linux-musl` | `d94c1f44245f5bffe2375f37b2b711e8f2c24054758ab7c70f41232e6eca8732` |
| `arm-unknown-linux-gnueabihf` | `1b727488de6419b604e5871523e01a80f1b876a4b5b92879332a0a42ebc2c35d` |
| `x86_64-apple-darwin` | `d285be5e1ac271bdba4dfa0a9d9ac1fab55d2038e618ee064d24d8590649b1ea` |
| `x86_64-pc-windows-msvc` | `6cf37e1e0016f7c1b1d18dc2c9f42a693db9670a51cdc6f645b5837b2123d321` |
| `x86_64-unknown-linux-musl` | `4d5cd596e46acbc21a9ffc497dad962f827782f9e60e4a3ac9f93b9b011ff6e3` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.3
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.3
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
      - uses: tombi-toml/setup-tombi@v1.12.3
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
