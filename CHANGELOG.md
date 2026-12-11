# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.1.3] - 2026-12-11

### Changed

- The compiler range is `^8`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.2] - 2026-12-11

### Changed

- The compiler range admits mach 8: `mach = ">=7.17.0, <9"`.
- The std dependency moves to 10.8.3, the first std release that admits mach 8.

## [0.1.1] - 2026-12-08

### Changed

- Requires mach `^7` instead of `^7.0.0-rc.1`, and CI and CD build with mach 7.0.0.

## [0.1.0] - 2026-11-23

### Added

- Initial release for Mach 7 and `std` `^10.0.0`: JSON (RFC 8259) parser and DOM tree (`json.parse`, `json.value`), writer and streaming NDJSON emitter (`json.write`, `json.ndjson`), and structured error reporting (`json.error`).
