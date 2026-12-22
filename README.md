# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.2
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.2
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.2
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.2
  with:
    archive-checksum: 'd4b57a0698cc3ddd52817ce7420853d267fd3621338137d2f2f10e380431f6ea'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `cda4edcbb284838858ad3385688b34a4680476145ef2e9d9d5cb9df05fbc1a49` |
| `aarch64-pc-windows-msvc` | `8c29b0c0507ae883da28992122ea84c015d707df44926727ada98c5b4bd1391d` |
| `aarch64-unknown-linux-musl` | `4133e4e8aef439a56c0bc9854f90c245c3d119d4dfc418e375fd86a6d2e8f661` |
| `arm-unknown-linux-gnueabihf` | `82279e32dc454a290044b87c86db3e36a3721df432cd638fd2ee044186e16c36` |
| `x86_64-apple-darwin` | `677b4549a79eb197c56244d7123a271a7f63770536c64545fbd33db377e2071d` |
| `x86_64-pc-windows-msvc` | `8f5bd1dd53b61e7f2af11de195798bcb940b12ad02096e8f5caffa42cd806d32` |
| `x86_64-unknown-linux-musl` | `d4b57a0698cc3ddd52817ce7420853d267fd3621338137d2f2f10e380431f6ea` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.2
  with:
    binary-checksum: 'c91e66b65ab7f6da8f620f7b7862705e435a4ab419ec78c6c185be51ce0cdcdc'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `8c4b8d247199de692b822be6dd639dfda81cafadd8dcfadb8dde24296d9044e9` |
| `aarch64-pc-windows-msvc` | `c800a0f965270a9da934c0c152147ed3e3469ce9b7b7637584bd56a903c78cca` |
| `aarch64-unknown-linux-musl` | `cff3242014365f2a7e31db4ea9d6d9aad477032ccf702e433abe938b9664ca62` |
| `arm-unknown-linux-gnueabihf` | `a078113a5278bcc8277fb10a4a02a3cea6590243def03ad8f299243862cf40de` |
| `x86_64-apple-darwin` | `1623b3acd636bec324bf6f6937d13e25a25c37339add53416e4f47dd83df2452` |
| `x86_64-pc-windows-msvc` | `e76b307a607dcede923e763973a614b4719046f9a7e223a4519b68ee3fa3fab6` |
| `x86_64-unknown-linux-musl` | `c91e66b65ab7f6da8f620f7b7862705e435a4ab419ec78c6c185be51ce0cdcdc` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.2
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.2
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
      - uses: tombi-toml/setup-tombi@v1.12.2
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
