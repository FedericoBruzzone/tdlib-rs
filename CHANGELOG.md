# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased] - yyyy-mm-dd

### Changed

- Updated the vendored `td/` sources to TDLib 1.8.73 at
  `61f2c63ee8aa0020f00d1d937b3eefb47a466767`, preserving the existing `td-fs` patches.
  TDLib's new `FileFd::open_locked` also works for files of an application file system.
- Synced `tdlib-rs/tl/api.tl` and the native version requirement with TDLib 1.8.73.
  The generated Rust API follows the new schema: `getUpgradedGiftWithdrawalUrl`,
  `withdrawUpgradedGift` and `inputStoryAreaTypeFoundVenue` are gone, and some existing
  types and functions changed their fields or arguments.

### Fixed

- Branch and PR CI build and test artifacts from the current commit without
  requiring a published release. CD runs Rust checks and native artifact checks,
  publishes a complete draft, then tests `download-tdlib` through explicit job
  dependencies; detached `workflow_run` reruns are removed.
- Cargo metadata now supplies the TDLib version and release repository to both
  build helpers and CI. Shared native configuration owns runner matrices and
  toolchain versions; CI verifies Cargo and vendored TDLib versions agree.
- Native cache keys include the build recipe as well as the source tree and
  target and runner image version. Packaged pkg-config metadata no longer points
  at build-runner paths. Release validation checks every required static library,
  the shared library and public headers, including Android dependencies.
- Native test jobs install their link dependencies independently. The smoke
  check also requires the fork's `td_set_file_system` export to link.
- Windows build helpers no longer copy hardcoded x64 DLLs into `~/.cargo/bin`.
  Runtime DLL lookup uses the application's `PATH`. macOS static builds link
  the platform C++ runtime without a separate `c++abi` library.
- Example Telegram API credentials are read at runtime instead of requiring
  embedded credentials in every CI job.

## [1.7.1] - 2026-11-02

### Fixed

- Android and Linux CI install only the required build packages instead of
  upgrading the entire runner image. This avoids unrelated Firefox/Snap updates
  failing the TDLib build before compilation starts.

## [1.7.0] - 2026-11-02

### Added

- `tdlib_rs::file_system`: `set_file_system(prefix, Box<dyn FileSystem>)` keeps every TDLib
  file below a prefix in an application-provided file system. Needs a tdjson built from `td/`
  with the file-system hook (`td_set_file_system`).

### Changed

- Updated the vendored `td/` sources to TDLib 1.8.69 at
  `4c6377aa7386c39217878a9a56d581922ad37ca4`, preserving the existing `td-fs` patches.
- `build-tdlib.yml` builds the checked-out `td/` instead of cloning tdlib/td.
  TDLib cache keys include the `td/` tree hash, so a source change is never
  served a stale cached build; artifact names stay `tdlib-<version>-<os>-<arch>`.
- Synced `tdlib-rs/tl/api.tl`, native version requirements, and CI artifact names
  with TDLib 1.8.69. The generated Rust API follows the new schema; downstream
  callers may need to update changed types and function arguments.
- Updated `zip` from 8 to 9 and adapted both TDLib archive extractors to its API.

### Fixed

- The public build helper now downloads archives from this fork's releases using
  the current crate version, matching the crate's own build script.
- Both archive extractors validate entry paths with `enclosed_name` before
  writing files.

## [1.6.0] - 2026-09-04

### Changed

- Updated TDLib to 1.8.67 (`d1085f9cebc5a62379991ae1652673954f229c1f`).
- Regenerated `tdlib-rs/tl/api.tl` from the TDLib 1.8.67 scheme.
- Prebuilt TDLib archives are downloaded from this fork's releases.

### Fixed

- `tdlib-rs-gen` now follows bare parameter types when detecting recursive
  definitions. TDLib 1.8.67 introduced `richTextButton button:inlineButton`,
  whose cycle back to `RichText` is only reachable through a bare type, so the
  generated enum variant was not boxed and the crate failed to compile with
  E0072.

## [1.4.0] - 2026-04-12

### Added

- Static linking support via `static` Cargo feature
- Android support
 






# [1.3.0] - 2026-02-19

### Added

Supported TDLib version: 1.8.61.



# [1.2.0] - 2026-01-31

### Added

- Added Windows ARM (aarch64) support: build and CI now handle Windows arm64 targets (see PR #24).
- Added Windows (arm64) to the list of precompiled TDLib binaries in the README.
- Added Windows CI coverage (windows-11-arm) to the CI matrices.

### Changed

- CI/build: Updated the `build-tdlib` workflow to support multiple architectures and set the minimum CMake policy to 3.5.
- CI: Removed unnecessary Rust installer on the `windows-11-arm` runner and adjusted workflow steps for cross-arch downloads.
- Examples: Updated `examples/get_me.rs` and enabled `tokio`'s `time` feature in `tdlib-rs/Cargo.toml`.
- Code: Modernized string formatting and applied small refactors across the codebase.

### Fixed

- Fixed README formatting and maintainers list indentation.
- Addressed Clippy warnings and small CI/workflow issues.

## [1.1.0] - 2025-04-17

### Added

- Added support for Linux ARM architecture.

### Fixed

- Fixed some small issues in the continuous integration pipeline.

## [1.0.5] - 2024-08-08

### Added

- Add `CHANGELOG.md` file to the project.

### Changed

- Now windows is linked correctly with `tdjson.lib` and `tdjson.dll`. But need to be fixed because the solution is not the best; we need to find the same solution for all platforms.

### Fixed

- Now the documentation is generated correctly. All functions in `src/build.rs` are documented.

## [1.0.4] - 2024-06-24

### Added

- Feature `local-tdlib` for local usage of TDLib.
- New build functions for enhanced customization and control.

### Changed

### Fixed

## [1.0.3] - 2024-06-20

### Added

### Changed

- Upgraded TDLib to version `1.8.29`.

### Fixed

## [1.0.2] - 2024-05-20

### Added

- CI/CD pipeline for the project.
- Feature `download-tdlib` to download TDLib directly.
- Ability to link TDLib without using `pkgconfig`.

### Changed

### Fixed
