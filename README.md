# setup-tombi

This action sets up [Tombi](https://github.com/tombi-toml/tombi) in your GitHub Actions workflow.

## Usage

### Basic usage

```yaml
- uses: tombi-toml/setup-tombi@v1.12.0
```

This is the recommended form from `setup-tombi@v1.1.0` onward. When `with.version` is omitted, the action installs the `tombi` CLI version that matches the `setup-tombi` release version.

### Install a specific version

```yaml
- uses: tombi-toml/setup-tombi@v1.12.0
  with:
    version: '1.0.0'
```

### Install a version from a lock file

```yaml
- uses: tombi-toml/setup-tombi@v1.12.0
  with:
    lockfile: 'uv.lock'
```

### Install with checksum verification

The checksum examples below are for GitHub-hosted Linux x64 runners (`x86_64-unknown-linux-musl`).

#### For the archive

```yaml
- uses: tombi-toml/setup-tombi@v1.12.0
  with:
    archive-checksum: '54dc0e8041b5e0cf4e8ad51687789a88c251cc478f299899bf0d2a2a7dc9b474'
```

<details>
<summary>🔐 Archive checksums for all supported targets</summary>

| Target | Archive checksum |
|--------|----------|
| `aarch64-apple-darwin` | `84b81a11b2ad176496d8e244aab65cc92643ca873d500d8e6a83052250e0c15a` |
| `aarch64-pc-windows-msvc` | `d200e19b775397fe9b76099051292e8d88edc21b5674f19f91c834d34e638233` |
| `aarch64-unknown-linux-musl` | `cddbe3a4cf0ca32e1ad92041d5db28f27feb4403c784aca53e25bae5245179b3` |
| `arm-unknown-linux-gnueabihf` | `472af5c3e370038c7ca11e22851b9ff810c27c590050be121646b17b6e3e9d75` |
| `x86_64-apple-darwin` | `52c17958abb5a445fd9d06544d4c0c617e927c753cd010b7feb55609003d6a17` |
| `x86_64-pc-windows-msvc` | `9e58fccae8a9af1d293ab905cc12cfa3a019c6ba6cdd70af8ac8ec6ccc3ea2a3` |
| `x86_64-unknown-linux-musl` | `54dc0e8041b5e0cf4e8ad51687789a88c251cc478f299899bf0d2a2a7dc9b474` |

</details>

#### For the executable binary

```yaml
- uses: tombi-toml/setup-tombi@v1.12.0
  with:
    binary-checksum: '6e073aa6d423bb2c4c3498d488892303e0b535084f242015390cb9b02aab5403'
```

<details>
<summary>🔐 Executable binary checksums for all supported targets</summary>

| Target | Binary checksum |
|--------|----------|
| `aarch64-apple-darwin` | `fa2b1f031ad80f61c011fcce5de070c7b050d915d9019a11f37b5e55590952a3` |
| `aarch64-pc-windows-msvc` | `0208443a4057992eee0794af342f6b0b806de9f6bea1b86c691a9abeee4ca358` |
| `aarch64-unknown-linux-musl` | `05d6ffb83433267417a6fd8749b8ab967ccf53654893a6d95a1ea5efec00352a` |
| `arm-unknown-linux-gnueabihf` | `5199bbba19129f89bc1e1f892abe9a5ca03ea5a203625d6cf76b4dd684587d42` |
| `x86_64-apple-darwin` | `2196338c5a45b42992505244d76255d90e3f432a8f08953b377f2541599b29b7` |
| `x86_64-pc-windows-msvc` | `661ad167f79ddbcc8b0d908fc17198d8b5378de4a9a8d828a348c216aa3a965a` |
| `x86_64-unknown-linux-musl` | `6e073aa6d423bb2c4c3498d488892303e0b535084f242015390cb9b02aab5403` |

</details>

### Cache behavior
- `true`: always enables cache.
- `false`: always disables cache.
- `auto` (default): enables cache unless the runner environment is `self-hosted` runner.

Use `enable-cache: true` only when you want to force cache on, for example on self-hosted runners.

```yaml
- uses: tombi-toml/setup-tombi@v1.12.0
  with:
    enable-cache: true
```

### Use a custom cache directory

```yaml
- uses: tombi-toml/setup-tombi@v1.12.0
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
      - uses: tombi-toml/setup-tombi@v1.12.0
      - name: Validate TOML files
        run: tombi lint
```

## License

MIT
