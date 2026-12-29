# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.16.4](https://github.com/wcampbell0x2a/zerus/compare/v0.16.3...v0.16.4) - 2026-12-29

### Other

- Update the TLS crates to fix six advisories
- Install musl-gcc in the mdbook workflow

## [0.16.3](https://github.com/wcampbell0x2a/zerus/compare/v0.16.2...v0.16.3) - 2026-10-20

### Added

- Add a [book](https://wcampbell0x2a.github.io/zerus/) with the usage docs and screenshots of the web UI. The README is now short.
- Add `just book` and `just book-screenshots`

### Fixed

- `serve`: Make the error text of the web UI easy to read in dark mode

## [0.16.2](https://github.com/wcampbell0x2a/zerus/compare/v0.16.1...v0.16.2) - 2026-10-20

### Added

- `serve`: Cache mirror and manifest scans, and refresh them in the background. Pages show the age of the data
- `serve`: Add `--rescan-after` to rescan stale data on page load
- `serve`: Page the manifest listings, and show in-mirror and culled counts for each manifest
- `serve`: Search also finds crates that are in no manifest. Search hits link to their rows and show if they are culled
- `serve`: Click a column header again to reverse the sort
- Add `just demo`

### Fixed

- `serve`: Refuse crate and index paths outside the mirror. An encoded `..` in a request could read any file on the server
- Write mirror, index, and manifest files atomically, so `serve` does not read a half-written file
- Remove duplicate manifest entries

### Changed

- `serve`: Serve files off the async runtime, and cache the search API index until the next `update-index`
- Use mimalloc in musl builds
- Document `--dl-url`

## [0.16.1](https://github.com/wcampbell0x2a/zerus/compare/v0.16.0...v0.16.1) - 2026-09-06

### Added

- Add a web UI at the root path of `serve`, which shows the crates in the mirror
- Add `--manifests` to `serve`, to browse the manifests from previous transfers

### Other

- Update github actions
- Add release-plz for automated releases

## [0.16.0] - 07-07-2026
- Add multi-threaded `update-index` and progress bar

## [0.15.0] - 06-18-2026
- Add subcommand `generate-manifest`: write sorted `name@version` lines for all crates in a mirror (to a file or stdout)
- Add subcommand: `cull` : remove the crates listed in one or more manifests from a mirror, pruning now-empty directories,
  with `--dry-run` to preview
- Retry transient transport failures when downloading crates with backoff, and report non-200 responses as not found

## [0.14.0] - 05-25-2026
- Add `serve` subcommand for serving crate registry with sparse index, downloads, and search support.
- Add `--crate` option to mirror specific crates without a `Cargo.toml` (e.g. `--crate reqwest@0.12.8`)
- Add `--get-feature-gated` to extract and grab all depends for each crate, ignoring enabled features.
  This is enabled by default for `-crate`.
- Add progress bars for downloads and processing, with `--verbose` flag for line-by-line output
- Compute subcommand `update-index` crates in parallel

## [0.13.0] - 05-04-2026
- Add `update-index` subcommand to generate registry index from `.crate` files
- Change `mirror` to not grab crates.io git index by default, using `update-index` subcommand is recommended
  - Ensures the git index correctly reflects the partial crates.io mirror
  - Enables anyone to update and bring their own .crate files, and fix/add to the index on their own
- Add User-Agent to zerus http usage
- build-std: Show output of rustup when needed, run `rustup` to get `rust-src` by automatically

## [0.12.0] - 04-16-2026
- Enable all features to get all child crates for every feature
- Limit Fetch depth to 1 for git

## [0.11.0] - 02-09-2025
- Add `-V` for version, and about text to help output
- Add instructions for using https://github.com/rust-lang/rust-playground
- Update depends

## [0.10.1] - 10-24-2024
- Add `lto` to github release binaries

## [0.10.0] - 10-21-2024
- Add instructions for use with [integer32llc/Margo](https://github.com/integer32llc/margo)
- Add `--git-index-url` to configure mirror `config.json` [#95](https://github.com/wcampbell0x2a/zerus/pull/95)
- Add check of status code when downloading [#97](https://github.com/wcampbell0x2a/zerus/pull/97)
- Add better message for not finding `Cargo.toml` [#96](https://github.com/wcampbell0x2a/zerus/pull/96)

### Dependencies
- Bump clap from 4.5.9 to 4.5.20
- Bump git2 from 0.18.3 to 0.19.0
- Bump anyhow from 1.0.82 to 1.0.90
- Bump reqwest from 0.12.3 to 0.12.8

## [0.9.0] - 10-12-2024
- Add support for latest nightly
- Add `--skip-git-index` to not download git index crates.io

## [0.8.1] - 05-30-2024
- Force checkout when using Fast-Forward when updating git `crates.io-index`

## [0.8.0] - 05-29-2024
- Properly set local HEAD to fetched git repo `crates.io-index` when updating from previous zerus invocation

## [0.7.0] - 04-11-2024
- Add automatic crates.io git clone and fetch for mirror

## [0.6.0] - 02-25-2024
- Download crates in parallel

## [0.5.0] - 02-03-2024
- Support vendoring rustc build-std dependencies for specific nightly versions with `zerus --build-std`
- Improve performance
- Update README.md

## [0.4.0] - 02-02-2023
- Update example usage of `spare-registry` in readme to latest stabilized config
- Fix path of crates of filename length 3
- Add example `config.json` to README

## [0.3.0] - 12-30-2022
- Deprecate need for `cargo vendor`, instead resolving depends from Cargo.toml files ourself using `guppy`.

## [0.2.0] - 08-07-2022
- Deprecate `serve`, we only support the nightly feature `sparse-registry`

## [0.1.0] - 07-27-2022
- Initial Release
