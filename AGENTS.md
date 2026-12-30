# Agent Guide

This is a Blood `0.0.28` package (`package.blood` + `src/*.blood`).

## Commands

- `blood guide` — Blood syntax and laws
- `blood guide std` — typed standard library signatures
- `blood check` — type, ownership, and effect checking (auto-syncs disk)
- `blood test` — run offline unit tests in `src/*_tests.blood`
- `blood build -o atomic-installer` — compile native binary (`BLOOD_CPU=generic` on Linux arm64)

## Module Map

- `src/pattern.blood` — OS/Arch/Bit detection, compatibility matrix, asset naming
- `src/cli.blood` — CLI flag parsing (Blood's `std.os.args()[0]` is the first argument)
- `src/fsutil.blood` — directory and symlink helpers on `std.sys.Fs`
- `src/github.blood` — GitHub Releases API client and `hashes.sha256` parser
- `src/download.blood` — HTTPS downloads (redirects + retries), SHA-256 verification, two-pass safe `tar.gz` extraction
- `src/prompts.blood` — arrow-key (raw TTY) and numbered menus, confirmation prompts
- `src/atomic.blood` — `Install-AtomicRedTeam` runner via `std.sys.run_raw_inherit`
- `src/main.blood` — CLI orchestration, `--check`, `--uninstall`, `--dry-run`, `--upgrade`, `--json`

## Constraints

- Do not run dynamic/live tests against GitHub, download PowerShell, or mutate `~/.local`.
- Keep all unit tests offline using `std.sys.MemFs` and `std.sys.Stdio.Capture`.
- Never call `std.os.close` on stdin (fd `0`); consume the linear `Fd` with `std.os.into_raw(move fd)`.
