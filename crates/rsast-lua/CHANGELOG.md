# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.7](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.4.6...rsast-lua-v0.4.7) - 2026-12-17

### Fixed

- *(deps)* update pest to 2.9.7 ([#261](https://github.com/benniekiss/rs-mod-lua/pull/261))

### Other

- move serde to workspace dep

## [0.4.6](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.4.5...rsast-lua-v0.4.6) - 2026-11-11

### Other

- bump versions

## [0.4.5](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.4.4...rsast-lua-v0.4.5) - 2026-11-11

### Fixed

- *(deps)* update pest to 2.9.6 ([#230](https://github.com/benniekiss/rs-mod-lua/pull/230))
- *(deps)* update pest to 2.9.5 ([#210](https://github.com/benniekiss/rs-mod-lua/pull/210))
- *(deps)* update pest to 2.9.4 ([#188](https://github.com/benniekiss/rs-mod-lua/pull/188))

### Other

- bump lux package version

## [0.4.4](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.4.3...rsast-lua-v0.4.4) - 2026-10-07

### Added

- do not rely on pest's debug printing for errors

### Fixed

- *(perf)* reuse input string in LuaPair

### Other

- share workspace package config
- bump lux package versions

## [0.4.3](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.4.2...rsast-lua-v0.4.3) - 2026-09-26

### Fixed

- restore `source.dir` for luarocks compat

### Other

- bump lux package versions

## [0.4.2](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.4.1...rsast-lua-v0.4.2) - 2026-09-23

### Added

- add core crate to share code across lua modules ([#139](https://github.com/benniekiss/rs-mod-lua/pull/139))

### Fixed

- *(deps)* update pest to 2.9.2 ([#161](https://github.com/benniekiss/rs-mod-lua/pull/161))

### Other

- bump lux package versions

## [0.4.1](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.4.0...rsast-lua-v0.4.1) - 2026-09-06

### Fixed

- remove cargo-features from child crates

### Other

- bump lux package versions

## [0.4.0](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.3.0...rsast-lua-v0.4.0) - 2026-09-06

### Added

- [**breaking**] bump lux package versions

### Fixed

- *(deps)* update pest to 2.9.1 ([#135](https://github.com/benniekiss/rs-mod-lua/pull/135))
- correct busted config
- use correct library/ types paths
- use correct root_dir path
- *(deps)* update pest to 2.9.0 ([#106](https://github.com/benniekiss/rs-mod-lua/pull/106))

### Other

- remove unneeded `readme` config
- deduplicate workspace config
- lua cleanup

## [0.3.0](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.2.0...rsast-lua-v0.3.0) - 2026-08-10

### Added

- *(rsast-lua)* [**breaking**] dont call `flatten` in `find_tagged`

### Other

- *(deps)* update rust to nightly-2026-08-10 ([#94](https://github.com/benniekiss/rs-mod-lua/pull/94))
- bump versions
- *(deps)* update rust to nightly-2026-07-30 ([#79](https://github.com/benniekiss/rs-mod-lua/pull/79))

## [0.2.0](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.1.3...rsast-lua-v0.2.0) - 2026-07-22

### Added

- *(rsast-lua)* allow configuring call limit and error reporting

### Fixed

- *(rsast-lua)* use optional return type on Pair:pairs()

### Other

- add keywords and categories to Cargo.toml
- *(rsast-lua)* [**breaking**] bump version
- *(rsast-lua)* replace Rc with Arc

## [0.1.3](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.1.2...rsast-lua-v0.1.3) - 2026-07-22

### Added

- *(rsast-lua)* add `find_tagged` method

### Fixed

- *(deps)* update pest to 2.8.8 ([#86](https://github.com/benniekiss/rs-mod-lua/pull/86))
- *(rsast-lua)* mark `as_node_tag` as optional return

### Other

- *(rsast-lua)* bump version
- *(rsast-lua)* refactor `flatten` methods

## [0.1.2](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.1.1...rsast-lua-v0.1.2) - 2026-07-21

### Other

- *(rsast-lua)* more type def cleanup
- *(rsast-lua)* bump version
- *(rsast-lua)* update typedefs

## [0.1.1](https://github.com/benniekiss/rs-mod-lua/compare/rsast-lua-v0.1.0...rsast-lua-v0.1.1) - 2026-07-20

### Fixed

- *(deps)* update rust crate serde to 1.0.229 ([#77](https://github.com/benniekiss/rs-mod-lua/pull/77))

### Other

- *(deps)* update rust to nightly-2026-07-20 ([#76](https://github.com/benniekiss/rs-mod-lua/pull/76))
- *(rsast-lua)* bump version
