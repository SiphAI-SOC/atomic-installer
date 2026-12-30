# Contributing

Thank you for contributing to `atomic-installer` (Blood edition).

## Prerequisites

- [Blood](https://github.com/anomalyco/blood) `0.0.28` (pinned in `package.blood`).
- Clang 16 or newer (`$BLOOD_CC`).

## Setup & Verification Gate

```sh
blood pkg fetch
blood check
blood test
blood build -o atomic-installer
```

On Linux arm64, pass `BLOOD_CPU=generic` for builds.

## Commit Guidelines

- Use **atomic commits**: each commit should cover one logical change, build cleanly, and pass `blood check` and `blood test`.
- Use imperative commit subjects with conventional prefixes (`feat(module): ...`, `fix(module): ...`, `ci: ...`, `docs: ...`, `chore: ...`).

## Release Process

1. Update `version` in `package.blood` and add an entry to `CHANGELOG.md`.
2. Commit the version bump.
3. Create an annotated tag matching the version: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`.
4. Push `main` and the tag (`git push origin main --tags`). GitHub Actions validates the tag, runs checks/tests, builds release binaries for macOS arm64, Linux x86-64, and Linux arm64, and publishes the release with `SHA256SUMS.txt`.
