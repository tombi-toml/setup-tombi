# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.9
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.9
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.9
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.9
  with:
    archive-checksum: '5d79cca42574e36a856a8d84b927bdc62ecabbddc4264c2b1e0a905ae0d4023a'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `1dfba3ac36907f63e501713c2c7bbacd632c55ef3d29c7ab8e12801141b57bf3` |
| `aarch64-pc-windows-msvc` | `4eeec26b96ddda2823257daa7b00545427b337d655b410728c40d4d77c66535d` |
| `aarch64-unknown-linux-musl` | `44b1be2f4dc0ba2292e145246328dab234632c2863f4ac06ab36c394656bd74b` |
| `arm-unknown-linux-gnueabihf` | `204830b046df860424b64dd54fbc302a47fc40d261fa343866c8962b721041b5` |
| `x86_64-apple-darwin` | `d121e5765d5d3759587f26987578ae422000574b8c8d737c8836c238643f0fe2` |
| `x86_64-pc-windows-msvc` | `0753b9285a25b6527095ef283a40db938cc1af55372421372f20812f770cc539` |
| `x86_64-unknown-linux-musl` | `5d79cca42574e36a856a8d84b927bdc62ecabbddc4264c2b1e0a905ae0d4023a` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.9
  with:
    binary-checksum: '4572d1163114d00d992d6375917164bfa689e38011f8f2b0680a084a8e1145c6'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `d8919fcc77c74cdf5c5cffe51a175f31da7b66f5b5c183e5335a492db261066e` |
| `aarch64-pc-windows-msvc` | `d27311153159c079bb33fdd63081ac63de38325acfe46eaeeeb7ee31057bdf2d` |
| `aarch64-unknown-linux-musl` | `919f89ca7b0c56d8b9bb46b007366fdd1c15f792d9aba26eaec69bbb818e3bd1` |
| `arm-unknown-linux-gnueabihf` | `d7e718ca8b02dfcad18e732dd4b92f18732f998b66ce3a6a2a9838fb80af6ab6` |
| `x86_64-apple-darwin` | `507d8d326ccd4c1b72a3a73cc773f7c9117c87383ab76930c74fc10ab952163d` |
| `x86_64-pc-windows-msvc` | `9ab318cb29881ac50d4d25c284d2e0f8ccf2c75d3b3e3ffc101cac5af5ca4d44` |
| `x86_64-unknown-linux-musl` | `4572d1163114d00d992d6375917164bfa689e38011f8f2b0680a084a8e1145c6` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.9
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.9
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
      - uses: tombi-toml/setup-tombi@v1.12.9
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
