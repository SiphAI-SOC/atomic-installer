# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `0.1.x` | Yes |

## Security Model

- **User-local install only**: Files are written strictly under `--prefix` (default `~/.local`). No `sudo` or system paths are touched.
- **Checksum verification before extraction**: Every downloaded PowerShell `.tar.gz` archive is verified against the release's `hashes.sha256` (supporting UTF-8, UTF-16LE, and UTF-16BE with or without BOM) using SHA-256 before any extraction occurs.
- **Path-traversal protection**: `download.extract_tar_gz` performs a full validation pass over every tar entry (and link target) before writing any files, rejecting empty paths, absolute paths (`/` or `\`), and any `..` segment.
- **Exact asset selection**: Release assets are matched by exact filename so near-miss builds (e.g. `linux-musl-x64`) are never substituted for `linux-x64`.

## Blood Pre-Alpha Cryptography Notice

> **Important:** Blood is currently pre-alpha (`0.0.28`). As documented in Blood's official package catalog, `std.crypto`, `http.tls`, and `tls.Unaudited` are **unaudited**. Users requiring audited TLS/cryptography for high-assurance production environments should evaluate the original Rust implementation or wait for audited Blood backends.

## Reporting a Vulnerability

Please report security vulnerabilities privately to the repository maintainers via GitHub Security Advisories rather than opening a public issue.
