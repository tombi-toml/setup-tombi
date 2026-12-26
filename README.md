# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.8
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.8
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.8
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.8
  with:
    archive-checksum: 'd44543644993567702348fb0014339e4c134f48b203abd419893bb3c34adb902'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `757f955e427e08597b269a676654bea835d09e77f66a8937ebe98baaa2eea474` |
| `aarch64-pc-windows-msvc` | `e1f58772b8801016cfadd247e5586434dcf5b3675bad66ecffdf1c26e4279aae` |
| `aarch64-unknown-linux-musl` | `0ff1a0ca40e0f8abfcec5f548af92d569210088338f786f90ab1930949d28b05` |
| `arm-unknown-linux-gnueabihf` | `2a10d59fd9044f322a19c4ccb1ab5b084fc060796d7df7918ba6507da2321673` |
| `x86_64-apple-darwin` | `d0cbcf3910e91596e32556d60ff3744d207ea557479f270dbe309234b014fa5a` |
| `x86_64-pc-windows-msvc` | `95546f28485e6db512fe51258b110c4d7a32ed8616a9e35ad328f4a515d2d54f` |
| `x86_64-unknown-linux-musl` | `d44543644993567702348fb0014339e4c134f48b203abd419893bb3c34adb902` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.8
  with:
    binary-checksum: 'e7c26d485cdac73dcd9cca41d2dc995d5f7b4ef9e2829864308caea8d7a8bed2'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `f5175312acb1a9250273ecacd0583203f192ffbfd033d9542ffb6d79737a2c59` |
| `aarch64-pc-windows-msvc` | `0737e6be8775391fe0e3027e393bd6ac49847acf93ca83b8cdb184534165e537` |
| `aarch64-unknown-linux-musl` | `7aa480df37cadb6fc452e4ab226eaf8269e2f1a5b46b86e6fd4193b758a4b0cd` |
| `arm-unknown-linux-gnueabihf` | `0dd4a79df00a9437c523623b4b429a18795f65a01d52827f143aee95e56b67aa` |
| `x86_64-apple-darwin` | `663736522faaa4aebbecc5d785dc7e84208577cc915f853e6ecb331297b74747` |
| `x86_64-pc-windows-msvc` | `50a8f58b6b7fb2b04417059826616c694dda3606f1aa999dbade76533396bb18` |
| `x86_64-unknown-linux-musl` | `e7c26d485cdac73dcd9cca41d2dc995d5f7b4ef9e2829864308caea8d7a8bed2` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.8
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.8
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
      - uses: tombi-toml/setup-tombi@v1.12.8
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
