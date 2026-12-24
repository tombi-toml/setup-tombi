# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.4
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.4
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.4
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.4
  with:
    archive-checksum: '29fd93753c61cef4cbf001b3fceab524087985ed320631dc486797063f142b53'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `c8cabc5ee14bb8ad8d69f7ae6d0b02fd06da12f13a5255dacd473a53d79d52f8` |
| `aarch64-pc-windows-msvc` | `49c3e42a1342c0dcbb33e57b5f507db34fee858c3b990726061c0d6d5efd83f8` |
| `aarch64-unknown-linux-musl` | `97cb219250e6d98ccc39f370c1a1df09efbb7599e8d76eb47a051bccf394033d` |
| `arm-unknown-linux-gnueabihf` | `2b0556906906ca35003eb77485d27b6d52097394db2e3f5d6c372395eca0f32c` |
| `x86_64-apple-darwin` | `0d9ca2765101cdcc11dacc6bd3af450505e0a03a0cac9c0306443dbde922c412` |
| `x86_64-pc-windows-msvc` | `f4e2cde595088d1d001df74b05dbe74f2916adb9e63375ed9382be405388af63` |
| `x86_64-unknown-linux-musl` | `29fd93753c61cef4cbf001b3fceab524087985ed320631dc486797063f142b53` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.4
  with:
    binary-checksum: '84293dba78e0e8c12ea04d7aef379eeb4ebf9864d189ee3ce693ecec84ae63be'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `a240e4d6f3936aeee8642e04a58cd4e478726108d012201992ea6c8f560fc93f` |
| `aarch64-pc-windows-msvc` | `bf3b861a7c22e5bc78313436662f53b80b491a6061b19fc737562c3ea88d740f` |
| `aarch64-unknown-linux-musl` | `191791eed159f45c842a55e9f5ab45636b66302ec772d6e5523db9c886a30964` |
| `arm-unknown-linux-gnueabihf` | `92193127d494198af940bebeaff8c23f28157077a63c9dc74c3e16184bdb4a2a` |
| `x86_64-apple-darwin` | `920ba87481c60653fb9035d1414871f8695bba308b49da907179edb58602a39a` |
| `x86_64-pc-windows-msvc` | `15340eb5fd133b8f912660d80ee2f013e8dd8acad360570637a2e269e1af97ef` |
| `x86_64-unknown-linux-musl` | `84293dba78e0e8c12ea04d7aef379eeb4ebf9864d189ee3ce693ecec84ae63be` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.4
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.4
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
      - uses: tombi-toml/setup-tombi@v1.12.4
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
