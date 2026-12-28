# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.10
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.10
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.10
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.10
  with:
    archive-checksum: '632201daaf811923bce6a8104da1f4a62fdf2e0a443b840904dc07a73cf39a64'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `5eb6e8b18ecfb828964ec1ca51763f6039a760768bdbcc1c458b2b4efd3f183e` |
| `aarch64-pc-windows-msvc` | `ea82b7665d13bcdaa1205d47d1b4834b912c50d3f445d4a462f0ecb9ee23b2fb` |
| `aarch64-unknown-linux-musl` | `a168fd635fc52626bd634f7b254e5af51f7847f16a0e21485e572a2433bad4a0` |
| `arm-unknown-linux-gnueabihf` | `ff08a9af57b462ddac62e2683104b3dce005ae778058fc022d73fb423201cc3a` |
| `x86_64-apple-darwin` | `87712b8335ecae97fddee2509ddcac3728b876a9292396cafbf8d84cd7883e39` |
| `x86_64-pc-windows-msvc` | `bb4a3cbe0ea88ac465c20fcfe57ab8b7fb6f82cf7aa584bc74e2e1861083105d` |
| `x86_64-unknown-linux-musl` | `632201daaf811923bce6a8104da1f4a62fdf2e0a443b840904dc07a73cf39a64` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.10
  with:
    binary-checksum: '2f7069a5ceb374a9847bbcc4ddf4c33c5bd5520fe119e76aeb407d3232bde3f2'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `8747b6078788d2f912cc31716584da72f4505cff7df06c74b480f0f06a0d76b4` |
| `aarch64-pc-windows-msvc` | `cb5ceaff01f12ccbc49e5332e723ce9c9675402bf0c74ab4cf2811557ff4321b` |
| `aarch64-unknown-linux-musl` | `a870ed4908ebf7dbbd3a6e0c63ed7a62089c76efac788d1c69aeace8d24672a4` |
| `arm-unknown-linux-gnueabihf` | `7a1fd260190f61a17c5471724c23de746dfb57f223d8dcf540ea00ce485cc8fb` |
| `x86_64-apple-darwin` | `779e09cadf7dd3b07bd509d15fed754b6493c9149fa82a3fb6d75600f8b93f25` |
| `x86_64-pc-windows-msvc` | `05222cc5c4b9d7a33fda2ba4454c64301c02e6c0ca994b720efc79bb579ce06e` |
| `x86_64-unknown-linux-musl` | `2f7069a5ceb374a9847bbcc4ddf4c33c5bd5520fe119e76aeb407d3232bde3f2` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.10
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.10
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
      - uses: tombi-toml/setup-tombi@v1.12.10
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
