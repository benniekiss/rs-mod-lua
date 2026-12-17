# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.4](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.8.3...rsjson-lua-v0.8.4) - 2026-12-17

### Fixed

- *(deps)* update rust crate serde_json to 1.0.157 ([#277](https://github.com/benniekiss/rs-mod-lua/pull/277))

### Other

- move serde to workspace dep

## [0.8.3](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.8.2...rsjson-lua-v0.8.3) - 2026-11-15

### Other

- bump lua versions

## [0.8.2](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.8.1...rsjson-lua-v0.8.2) - 2026-11-11

### Other

- bump versions

## [0.8.1](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.8.0...rsjson-lua-v0.8.1) - 2026-11-11

### Fixed

- *(deps)* update rust crate serde_json to 1.0.154 ([#194](https://github.com/benniekiss/rs-mod-lua/pull/194))

### Other

- bump lux package version

## [0.8.0](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.7.3...rsjson-lua-v0.8.0) - 2026-10-07

### Added

- move EncodeConfig/DecodeConfig types
- move deserializer to core module
- [**breaking**] batch table deserialization
- expose `recursion_limit`

### Fixed

- typo

### Other

- share workspace package config
- bump lux package versions
- update type defs for rsjson
- test null-as-nil table deserialization

## [0.7.3](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.7.2...rsjson-lua-v0.7.3) - 2026-09-26

### Fixed

- restore `source.dir` for luarocks compat

### Other

- bump lux package versions

## [0.7.2](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.7.1...rsjson-lua-v0.7.2) - 2026-09-23

### Added

- move encode/decode config to core crate
- add core crate to share code across lua modules ([#139](https://github.com/benniekiss/rs-mod-lua/pull/139))

### Fixed

- cleanup workspace features
- cleanup project features
- mark encode/decode userdata methods as "must_use"

### Other

- bump lux package versions

## [0.7.1](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.7.0...rsjson-lua-v0.7.1) - 2026-09-06

### Fixed

- remove cargo-features from child crates

### Other

- bump lux package versions

## [0.7.0](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.6.6...rsjson-lua-v0.7.0) - 2026-09-06

### Added

- [**breaking**] bump lux package versions

### Fixed

- correct busted config
- use correct library/ types paths
- use correct root_dir path

### Other

- remove unneeded `readme` config
- deduplicate workspace config
- lua cleanup

## [0.6.6](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.6.5...rsjson-lua-v0.6.6) - 2026-08-10

### Other

- *(deps)* update rust to nightly-2026-08-10 ([#94](https://github.com/benniekiss/rs-mod-lua/pull/94))
- bump versions
- *(deps)* update rust to nightly-2026-07-30 ([#79](https://github.com/benniekiss/rs-mod-lua/pull/79))

## [0.6.5](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.6.4...rsjson-lua-v0.6.5) - 2026-07-22

### Other

- bump lua module version
- add keywords and categories to Cargo.toml

## [0.6.4](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.6.3...rsjson-lua-v0.6.4) - 2026-07-21

### Other

- bump version
- fix `new()` method annotations

## [0.6.3](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.6.2...rsjson-lua-v0.6.3) - 2026-07-20

### Other

- bump versions
- *(deps)* update rust to nightly-2026-07-20 ([#57](https://github.com/benniekiss/rs-mod-lua/pull/57))

## [0.6.2](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.6.1...rsjson-lua-v0.6.2) - 2026-07-20

### Fixed

- *(deps)* update rust crate serde_json to 1.0.151 ([#72](https://github.com/benniekiss/rs-mod-lua/pull/72))
- *(deps)* update rust crate serde to 1.0.229 ([#67](https://github.com/benniekiss/rs-mod-lua/pull/67))

### Other

- bump versions
- cleanup some formatting

## [0.6.1](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.6.0...rsjson-lua-v0.6.1) - 2026-07-06

### Fixed

- *(rsjson-lua)* fixups for mlua v0.12
- *(deps)* update rust crate mlua to 0.12.0 ([#53](https://github.com/benniekiss/rs-mod-lua/pull/53))

### Other

- bump versions
- *(deps)* update rust to nightly-2026-07-05 ([#21](https://github.com/benniekiss/rs-mod-lua/pull/21))

## [0.6.0](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.5.0...rsjson-lua-v0.6.0) - 2026-06-30

### Fixed

- *(rsjson-lua)* fix tests
- *(rsjson-lua)* use correct `array_metatable` field

### Other

- bump versions
- formatting with luafmt
- *(rsjson-lua)* [**breaking**] change `array_mt` var name to `array_metatable`
- *(rsjson-lua)* some more style refactors
- *(rsjson-lua)* remove unnecessary `.to_serializable()`
- *(rsjson-lua)* make benchmarks more rigorous
- *(rsjson-lua)* refactor some code

## [0.5.0](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.4.2...rsjson-lua-v0.5.0) - 2026-06-23

### Other

- *(rsjson-lua)* cleanup packaging config
- *(rsjson-lua)* [**breaking**] update config bindings

## [0.4.2](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.4.1...rsjson-lua-v0.4.2) - 2026-06-22

### Fixed

- *(windows)* set `panic = 'unwind'` for better windows support

### Other

- bump version
- *(rsjson-lua)* disable benchmark test deps
- add luajit/luajit52 targets

## [0.4.1](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.4.0...rsjson-lua-v0.4.1) - 2026-06-20

### Other

- bump version

## [0.4.0](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.3.5...rsjson-lua-v0.4.0) - 2026-06-19

### Added

- *(rsjson-lua)* expose `array_metatable` to lua
- *(rsjson-lua)* [**breaking**] migrate to `#[derive(mlua::UserData)]`
- [**breaking**] update to mlua v0.12

### Fixed

- *(rsjson-lua)* fix type definitions
- *(rsjson-lua)* build with `opt-level = 3`
- *(rsjson-lua)* use correct imports in benchmarks

### Other

- bump package versions
- *(rsjson-lua)* take arg as `BorrowedBytes`
- *(rsjson-lua)* update benchmarks
- *(rsjson-lua)* more rigorous benchmarks
- *(rsjson-lua)* more rigorous benchmarks
- *(rsjson-lua)* simpler typing
- *(rsjson-lua)* reorganize branching in `encode`
- *(rsjson-lua)* cleanup return types
- *(rsjson-lua)* add benchmark deps to test dependencies
- *(rsjson-lua)* micro-optimize for no encode config

## [0.3.5](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.3.4...rsjson-lua-v0.3.5) - 2026-06-11

### Other

- bump lux project version
- release ([#13](https://github.com/benniekiss/rs-mod-lua/pull/13))
- bump lux project version
- Revert "chore: bump lux project versions"

## [0.3.4](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.3.3...rsjson-lua-v0.3.4) - 2026-06-11

### Other

- bump lux project version
- Revert "chore: bump lux project versions"

## [0.3.3](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.3.2...rsjson-lua-v0.3.3) - 2026-06-01

### Fixed

- set the correct `source.dir` value
- update lux.toml with cargo args

### Other

- bump version

## [0.3.2](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.3.1...rsjson-lua-v0.3.2) - 2026-06-01

### Fixed

- remove conflicting `tag` key

### Other

- bump version

## [0.3.1](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.3.0...rsjson-lua-v0.3.1) - 2026-05-31

### Fixed

- set package versions in lux.toml
- prefix version var with `v`

### Other

- bump package versions
- use $(PACKAGE) var in `source.dir`

## [0.3.0](https://github.com/benniekiss/rs-mod-lua/compare/rsjson-lua-v0.2.3...rsjson-lua-v0.3.0) - 2026-05-31

### Added

- move arbitrary_precision support to a feature

### Fixed

- *(rsjson-lua)* fix types path in docs
- return rsjson types table
- *(ci)* restore build.rs file

### Other

- prep for publishing
- update package descriptions [skip ci]
- remove a lot of `use` cruft
- [**breaking**] simplify rsjson package
- *(deps)* update rust to nightly-2026-05-30 ([#2](https://github.com/benniekiss/rs-mod-lua/pull/2))
