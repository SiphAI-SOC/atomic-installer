# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-12-30

### Added
- `--tmp-dir <dir>` CLI flag overriding the `TMPDIR` environment variable for temporary archive downloads (defaults to `/tmp`).

## [0.1.1] - 2026-12-30

### Changed
- Resolved all `blood lint` warnings and structural advice (`@derive(Copy)` on `AtomicExit`/`MenuState`, `AtomicOptions`, `SummaryOptions`, `InstallPaths`, removed needless `.clone()`, propagated `make_dir_all` errors during tar extraction).
- Enforced `blood lint` in both GitHub Actions CI and Release workflows.

## [0.1.0] - 2026-12-30

### Added
- Complete rewrite of `atomic-installer` in Blood (`0.0.28`).
- `pattern` module: OS/Arch/Bit parsing, host detection, compatibility matrix, and exact PowerShell release asset naming.
- `cli` module: full CLI flag parsing (`--os`, `--arch`, `--bit`, `-a`/`--auto`, `-u`/`--uninstall`, `--force`, `--skip-atomic`, `--no-atomics-repo`, `--version`, `--dry-run`, `--keep-archive`, `--check`, `--retries`, `--prefix`, `--get-prereqs`, `--upgrade`, `--json`, `--completions`, `-h`/`--help`).
- `fsutil` module: directory and symlink helpers built on `std.sys.Fs`.
- `github` module: GitHub Releases API client and defensive UTF-8 / UTF-16LE / UTF-16BE `hashes.sha256` parser (with BOM and binary-mode `*` handling).
- `download` module: redirect-following HTTPS downloads with retries and progress output, streaming SHA-256 verification, and two-pass path-traversal-safe `.tar.gz` extraction preserving POSIX file modes.
- `prompts` module: interactive arrow-key (raw TTY) and numbered fallback menus with confirmation prompts.
- `atomic` module: `Install-AtomicRedTeam` invocation with inherited stdio and exit-code propagation.
- `main` module: full orchestration, `--check`, `--uninstall`, `--dry-run`, `--upgrade`, `--json`, and shell completions.
- Offline unit test suites (`src/*_tests.blood`, 69 tests) using `std.sys.MemFs` and `std.sys.Stdio.Capture`.
- GitHub Actions CI (`.github/workflows/ci.yml`) and tagged binary release workflow (`.github/workflows/release.yml`) for `aarch64-apple-darwin`, `x86_64-unknown-linux-gnu`, and `aarch64-unknown-linux-gnu` with `SHA256SUMS.txt`.
- Production repository documentation (`README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`, `AGENTS.md`).
