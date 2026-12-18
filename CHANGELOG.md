# Changelog

## [8.15.5] 2026-12-18

### Changed

- [TD-8673] Release the tracked `AGENTS.md` and `CLAUDE.md` (TD-8778) under a tag, so the services pin the tip of `master`

## [8.15.4] 2026-12-16

### Changed

- [TD-8673] Update `phoenix` to 1.8.19 in the lockfile.

## [8.15.3] 2026-12-14

### Changed

- [TD-8673] Update `phoenix` to 1.8.18, `plug` to 1.20.6 and `websock` to 0.5.4 in the lockfile. `phoenix` 1.8.18 fixes CVE-2026-121807 and `plug` 1.20.5 fixes CVE-2026-130409 and CVE-2026-135639

## [8.15.2] 2026-12-04

### Changed

- [TD-8673] Update `gettext` to `~> 1.1.0`. Services that depend on this library must use Gettext 1.1

## [8.15.1] 2026-11-25

### Changed

- [TD-8673] Update `phoenix` to `~> 1.8.0` and `gettext` to `~> 1.0.0`. Services that depend on this library must use Phoenix 1.8 and Gettext 1.0

## [8.15.0] 2026-11-25

### Changed

- [TD-8673] Align Renovate configuration: group Mix dependency updates in a single `chore/td-dependency-management` pull request and disable separate lockfile maintenance

## [8.14.0] 2026-11-19

### Added

- [TD-8673] Configure Renovate for Mix dependencies

## [8.11.0] 2026-09-08

### Fixed

- [TD-8469] Bump phoenix to 1.7.24 (CVE-2026-56811)

## [8.6.1] 2026-05-21

### Fixed

- [TD-8162] Bump plug to 1.19.2 (CVE-2026-8468)

## [8.6.0] 2026-05-12

### Fixed

- [TD-8162] Vulnertabilities

## [7.4.0] 2025-04-09

### Changed

- License

## [7.0.0] 2025-01-07

### Changed

- [TD-6911] Bump to Elixir 1.18 and updated dependencies

## [4.54.0] 2022-10-26

### Added

- [TD-5284] Support Phoenix 1.6

### Removed

- Removed support for Phoenix <= 1.5

## [4.0.0] 2020-07-01

### Added

- Support Phoenix 1.5, Canada 2.0

### Removed

- Removed support for Phoenix 1.3, Canada 1.0

## [3.6.1]

### Changed

- ViewHelper.render_many_hypermedia no longer takes a list of resources as it's first argument

## [3.6.0]

### Changed

- [TD-2078] Preserve collection order in ControllerHelper.collection_hypermedia/2

## [3.2.0] 2019-07-22

### Added

- Improve support for embedded resources
- Support Phoenix 1.4.7+
