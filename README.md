# atomic-installer (Blood)

A single-binary CLI written in [Blood](https://github.com/anomalyco/blood) (`0.0.28`) that installs the latest PowerShell release from GitHub, symlinks it as `pwsh`, and runs the Atomic Red Team installer.

Aimed at security practitioners and lab environments that want a fresh, user-local PowerShell with Atomic Red Team on macOS or Linux without touching the system package manager.

## What It Does

1. Fetches the **latest (or pinned) PowerShell release** from `github.com/PowerShell/PowerShell/releases`.
2. Selects the release asset for your platform (`powershell-<version>-<os>-<arch>.tar.gz`) with an **exact name match**.
3. Downloads the archive (following redirects, with configurable retries) and its `hashes.sha256`.
4. **Verifies the SHA-256 checksum** before anything is extracted.
5. Validates all archive paths against absolute paths and `..` traversal before extracting into `<prefix>/share/powershell` (default `~/.local/share/powershell`).
6. Symlinks `<prefix>/bin/pwsh` -> `<prefix>/share/powershell/pwsh` and verifies it with `pwsh -v`.
7. Unless `--skip-atomic` is given, runs the **Atomic Red Team installer** (`Install-AtomicRedTeam`) via the installed `pwsh`.

Nothing is installed into system directories and no package manager is used.

## Requirements

- macOS (arm64) or Linux (`x86_64` or `aarch64`).
- To build from source: **Blood `0.0.28`** and **Clang 16+**.
- Outbound HTTPS access to `api.github.com`, `github.com`, `objects.githubusercontent.com`, and `raw.githubusercontent.com`.
- `~/.local/bin` on `PATH` (or your custom `--prefix`).

## Installation

### Homebrew (Recommended)

Supported on macOS (Apple Silicon) and Linux (`x86_64`, `arm64`):

```sh
brew tap siphai-soc/tap
brew install siphai-soc/tap/atomic-installer
```

Upgrade to the latest release:

```sh
brew update && brew upgrade atomic-installer
```

### Prebuilt Release Binary

Download the archive for your platform and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/SiphAI-SOC/atomic-installer/releases), verify the checksum, and install to `~/.local/bin`:

```sh
VER="v0.1.0"
TARGET="aarch64-apple-darwin" # or x86_64-unknown-linux-gnu, aarch64-unknown-linux-gnu
ARCHIVE="atomic-installer-${VER}-${TARGET}.tar.gz"
BASE="https://github.com/SiphAI-SOC/atomic-installer/releases/download/${VER}"

curl -fsSL "${BASE}/${ARCHIVE}" -o "${ARCHIVE}"
curl -fsSL "${BASE}/SHA256SUMS.txt" -o SHA256SUMS.txt
grep "  ${ARCHIVE}\$" SHA256SUMS.txt | sha256sum -c -
tar -xzf "${ARCHIVE}"
install -m 0755 atomic-installer ~/.local/bin/
```

On macOS, replace `sha256sum -c -` with `shasum -a 256 -c -`.

### Build from Source

```sh
git clone https://github.com/SiphAI-SOC/atomic-installer.git
cd atomic-installer
blood pkg fetch
blood build -o atomic-installer
install -m 0755 atomic-installer ~/.local/bin/
```

On Linux arm64, set `BLOOD_CPU=generic` when running `blood build`.

## Usage

```text
atomic-installer [OPTIONS]
```

| Flag | Value | Description |
| --- | --- | --- |
| `--os` | `macos` or `linux` | Operating system (aliases: `mac`, `darwin`, `osx`) |
| `--arch` | `arm` or `x86` | CPU architecture (aliases: `aarch64`, `arm64`, `x64`, `amd64`, `intel`) |
| `--bit` | `32` or `64` | Bit type (aliases: `32-bit`, `64bit`, `i386`, `i686`) |
| `-a`, `--auto` | | Auto-select platform from host detection (falls back to prompts if undetectable) |
| `-u`, `--uninstall` | | Uninstall `pwsh` and Atomic Red Team instead of installing |
| `--force` | | Reinstall `pwsh` even if already working |
| `--skip-atomic` | | Stop after `pwsh` is verified; do not run Atomic Red Team |
| `--no-atomics-repo` | | Install module without the atomics repository |
| `--version` | `<tag>` | Install a specific PowerShell release (e.g. `v7.6.4`) |
| `--dry-run` | | Fetch release metadata and print the plan; do not install |
| `--keep-archive` | | Keep the downloaded `.tar.gz` after extraction |
| `--check` | | Verify the existing `pwsh` installation (no network) |
| `--retries` | `<n>` | Retry count for network downloads (default `0`) |
| `--prefix` | `<dir>` | Install root (default `~/.local`; overrides `HOME`) |
| `--tmp-dir` | `<dir>` | Temp directory for archive downloads (overrides `TMPDIR`; default `/tmp`) |
| `--get-prereqs` | | Pass `-getPrereqs` to `Install-AtomicRedTeam` |
| `--upgrade` | | Reinstall if installed `pwsh` version differs from latest |
| `--json` | | Print machine-readable JSON summary |
| `--completions` | `<sh>` | Print shell completion script (`bash`, `zsh`, `fish`) |
| `-h`, `--help` | | Print help text and exit |

### Examples

```sh
# Interactive: prompts for OS, architecture, and bit type
atomic-installer

# Non-interactive macOS arm64 install, skipping Atomic Red Team
atomic-installer --os macos --arch arm --bit 64 --skip-atomic

# Auto-detect host platform and print JSON summary
atomic-installer --auto --json

# Check an existing install offline
atomic-installer --check

# Uninstall (prompts for confirmation)
atomic-installer --uninstall
```

### Supported Platforms

| Platform | Release Asset |
| --- | --- |
| macOS Apple Silicon | `powershell-<version>-osx-arm64.tar.gz` |
| macOS Intel | `powershell-<version>-osx-x64.tar.gz` |
| Linux ARM64 | `powershell-<version>-linux-arm64.tar.gz` |
| Linux ARM32 | `powershell-<version>-linux-arm32.tar.gz` |
| Linux x86-64 | `powershell-<version>-linux-x64.tar.gz` |

Unsupported combinations (32-bit macOS, 32-bit x86 Linux) are rejected with an explicit error.

### Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Runtime error (network, checksum mismatch, missing asset, filesystem error) |
| `2` | CLI usage error |
| *other* | Non-zero exit code from `Install-AtomicRedTeam`, propagated verbatim |

## Architecture

```text
src/main.blood       CLI orchestration, check, uninstall, dry-run, upgrade, JSON summary
src/cli.blood        Argument parsing and help text
src/pattern.blood    OS/Arch/Bit detection, validation matrix, asset naming
src/prompts.blood    Interactive arrow-key and numbered menus, confirmation prompt
src/github.blood     GitHub Releases API client and UTF-8/UTF-16 hashes.sha256 parser
src/download.blood   Redirect-following HTTP downloads, SHA-256 verification, safe tar.gz extraction
src/fsutil.blood     Directory and symlink helpers built on std.sys.Fs
src/atomic.blood     Atomic Red Team PowerShell installer runner
```

Every module has an offline unit-test suite in `src/*_tests.blood` using Blood's `std.sys.MemFs` and `std.sys.Stdio.Capture` layers.

## Security

See [SECURITY.md](SECURITY.md) for the security model and Blood pre-alpha TLS/crypto disclosure.

## Releases

Pushing a version tag matching `package.blood` (e.g., `v0.1.0`) triggers [`.github/workflows/release.yml`](.github/workflows/release.yml), which verifies the tag matches `version`, runs `blood check` and `blood test`, builds native binaries for macOS arm64, Linux x86-64, and Linux arm64, generates `SHA256SUMS.txt`, and publishes a GitHub Release.

## Development

```sh
blood check && blood test && blood build -o atomic-installer
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## License

Licensed under the terms of [LICENSE](LICENSE).
