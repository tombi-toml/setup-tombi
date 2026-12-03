# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.11.4
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.11.4
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.11.4
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.11.4
  with:
    archive-checksum: '6f9146498d2c3f8a1db9a4ea5b3b3e32ab1000c53d9392b6141aafc0c22d0b6b'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `b80f3efcb6ea9bab05b26855d1c4c2173bddbcf77da89494c0c04c62facaa92c` |
| `aarch64-pc-windows-msvc` | `baf134d9a340404c0dc665db909aab4f3928532a49be7a5330ef2592179bf237` |
| `aarch64-unknown-linux-musl` | `b87d2a5b98e3c489e290da7565173b9578f0bfdd0993b8dbba50396a92efabe8` |
| `arm-unknown-linux-gnueabihf` | `c1f256641d4cdc9098570237e6aa60ee814387f356abb0da6ca9feb34d98a252` |
| `x86_64-apple-darwin` | `50fa598299dc4f4fbd4cdbbfd6bde11c57fbf6853a65511099ad8c886ec2d01f` |
| `x86_64-pc-windows-msvc` | `0a009e3c4ffbe34d02565c56f304a47d5b5a4caed83934c2c3d5d8f5279c1999` |
| `x86_64-unknown-linux-musl` | `6f9146498d2c3f8a1db9a4ea5b3b3e32ab1000c53d9392b6141aafc0c22d0b6b` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.11.4
  with:
    binary-checksum: '9e13c08a3629910465451f5dbfe89423c30094ab2bf3f53419c3a58be6fff22b'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `bf033d4020ee993010db6b19ebefa2d59537a4392c497f59f614edbbc1a69cf8` |
| `aarch64-pc-windows-msvc` | `31020327b8eb43f8b40680cc6be16e6853c1a2e6af2c3f0166ac08eef1845c9a` |
| `aarch64-unknown-linux-musl` | `044090eb92b2ba9d1d44c9c65b2ab557b4aba763d19f927a0165d2e92bef8d34` |
| `arm-unknown-linux-gnueabihf` | `ca8370c1af2f4b27fc39efb52c37c9b57e2449ba739b571a0e837c720f9ec2d6` |
| `x86_64-apple-darwin` | `aba8f511989cb35e10b1d18d2bfb25627b9e3e5f50c03f3a668f373136fff97f` |
| `x86_64-pc-windows-msvc` | `9efbbb3e7e0d8e049cd064b9641dea2beebff4c3fc43a7a72e64638a7dc450ad` |
| `x86_64-unknown-linux-musl` | `9e13c08a3629910465451f5dbfe89423c30094ab2bf3f53419c3a58be6fff22b` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.11.4
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.11.4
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
      - uses: tombi-toml/setup-tombi@v1.11.4
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
