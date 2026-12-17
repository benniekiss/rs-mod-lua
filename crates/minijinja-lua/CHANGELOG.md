# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.4](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.7.3...minijinja-lua-v0.7.4) - 2026-12-17

### Fixed

- *(deps)* update rust crate serde_json to 1.0.157 ([#277](https://github.com/benniekiss/rs-mod-lua/pull/277))
- *(deps)* update rust crate jiff to 1.1.1 ([#279](https://github.com/benniekiss/rs-mod-lua/pull/279))
- *(deps)* update rust crate jiff to 1.1.0 ([#274](https://github.com/benniekiss/rs-mod-lua/pull/274))
- *(deps)* update rust crate jiff to 1.0.3 ([#253](https://github.com/benniekiss/rs-mod-lua/pull/253))
- *(deps)* update rust crate jiff to v1 ([#250](https://github.com/benniekiss/rs-mod-lua/pull/250))

### Other

- move serde to workspace dep

## [0.7.3](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.7.2...minijinja-lua-v0.7.3) - 2026-11-15

### Fixed

- *(deps)* update rust crate jiff to 0.2.45 ([#245](https://github.com/benniekiss/rs-mod-lua/pull/245))

### Other

- bump lua versions

## [0.7.2](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.7.1...minijinja-lua-v0.7.2) - 2026-11-14

### Fixed

- *(deps)* update rust crate jiff to 0.2.43 ([#235](https://github.com/benniekiss/rs-mod-lua/pull/235))

### Other

- bump lux version

## [0.7.1](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.7.0...minijinja-lua-v0.7.1) - 2026-11-11

### Other

- bump versions

## [0.7.0](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.6.0...minijinja-lua-v0.7.0) - 2026-11-11

### Added

- add render_with_spans
- expose `consume_fuel` on minijinja.State

### Fixed

- *(deps)* update rust crate jiff to 0.2.42 ([#231](https://github.com/benniekiss/rs-mod-lua/pull/231))
- *(deps)* update minijinja to 3.1.0 ([#226](https://github.com/benniekiss/rs-mod-lua/pull/226))
- *(deps)* update rust crate jiff to 0.2.41 ([#225](https://github.com/benniekiss/rs-mod-lua/pull/225))
- *(deps)* update minijinja to 3.0.5 ([#196](https://github.com/benniekiss/rs-mod-lua/pull/196))
- *(deps)* update rust crate jiff to 0.2.39 ([#220](https://github.com/benniekiss/rs-mod-lua/pull/220))
- *(deps)* update rust crate serde_json to 1.0.154 ([#194](https://github.com/benniekiss/rs-mod-lua/pull/194))

### Other

- [**breaking**] bump minijinja version
- bump lux package version
- add test and docs

## [0.6.0](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.5.5...minijinja-lua-v0.6.0) - 2026-10-13

### Added

- [**breaking**] update to minijinja v3 ([#184](https://github.com/benniekiss/rs-mod-lua/pull/184))

### Other

- bump lux package

## [0.5.5](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.5.4...minijinja-lua-v0.5.5) - 2026-10-08

### Other

- bump lux version
- move minijinja/stacker behind module feature

## [0.5.4](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.5.3...minijinja-lua-v0.5.4) - 2026-10-07

### Fixed

- *(deps)* update rust crate jiff to 0.2.38 ([#178](https://github.com/benniekiss/rs-mod-lua/pull/178))

### Other

- share workspace package config
- bump lux package versions

## [0.5.3](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.5.2...minijinja-lua-v0.5.3) - 2026-09-26

### Fixed

- restore `source.dir` for luarocks compat

### Other

- bump lux package versions
- add more documentation/examples about named callback args

## [0.5.2](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.5.1...minijinja-lua-v0.5.2) - 2026-09-23

### Added

- use core module in minijinja-lua ([#141](https://github.com/benniekiss/rs-mod-lua/pull/141))
- add core crate to share code across lua modules ([#139](https://github.com/benniekiss/rs-mod-lua/pull/139))

### Fixed

- *(deps)* update rust crate jiff to 0.2.37 ([#150](https://github.com/benniekiss/rs-mod-lua/pull/150))
- cleanup workspace features

### Other

- bump lux package versions

## [0.5.1](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.5.0...minijinja-lua-v0.5.1) - 2026-09-06

### Fixed

- remove cargo-features from child crates

### Other

- bump lux package versions

## [0.5.0](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.4.5...minijinja-lua-v0.5.0) - 2026-09-06

### Added

- [**breaking**] bump lux package versions

### Fixed

- correct busted config
- use correct library/ types paths
- use correct root_dir path
- *(deps)* update minijinja to 2.24.0 ([#102](https://github.com/benniekiss/rs-mod-lua/pull/102))

### Other

- remove unneeded `readme` config
- deduplicate workspace config
- lua cleanup

## [0.4.5](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.4.4...minijinja-lua-v0.4.5) - 2026-08-10

### Fixed

- *(deps)* update minijinja to 2.23.0 ([#98](https://github.com/benniekiss/rs-mod-lua/pull/98))
- *(deps)* update rust crate jiff to 0.2.35 ([#90](https://github.com/benniekiss/rs-mod-lua/pull/90))

### Other

- *(deps)* update rust to nightly-2026-08-10 ([#94](https://github.com/benniekiss/rs-mod-lua/pull/94))
- bump versions
- *(deps)* update rust to nightly-2026-07-30 ([#79](https://github.com/benniekiss/rs-mod-lua/pull/79))

## [0.4.4](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.4.3...minijinja-lua-v0.4.4) - 2026-07-22

### Other

- bump lua module version
- add keywords and categories to Cargo.toml

## [0.4.3](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.4.2...minijinja-lua-v0.4.3) - 2026-07-21

### Other

- bump version
- fix `new()` method annotations

## [0.4.2](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.4.1...minijinja-lua-v0.4.2) - 2026-07-20

### Other

- bump versions
- additionally build all modules as rlib
- *(deps)* update rust to nightly-2026-07-20 ([#57](https://github.com/benniekiss/rs-mod-lua/pull/57))

## [0.4.1](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.4.0...minijinja-lua-v0.4.1) - 2026-07-20

### Fixed

- *(deps)* update rust crate serde_json to 1.0.151 ([#72](https://github.com/benniekiss/rs-mod-lua/pull/72))
- *(deps)* update rust crate jiff to 0.2.34 ([#71](https://github.com/benniekiss/rs-mod-lua/pull/71))
- *(deps)* update rust crate jiff to 0.2.33 ([#66](https://github.com/benniekiss/rs-mod-lua/pull/66))
- *(deps)* update rust crate serde to 1.0.229 ([#67](https://github.com/benniekiss/rs-mod-lua/pull/67))
- *(deps)* update rust crate jiff to 0.2.32 ([#58](https://github.com/benniekiss/rs-mod-lua/pull/58))

### Other

- bump versions

## [0.4.0](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.3.6...minijinja-lua-v0.4.0) - 2026-07-06

### Fixed

- *(minijinja-lua)* fixup `__eq` userdata metamethod
- *(minijinja-lua)* fixups for mlua v0.12
- *(deps)* update rust crate mlua to 0.12.0 ([#53](https://github.com/benniekiss/rs-mod-lua/pull/53))

### Other

- *(minijinja-lua)* use Value .equals() method
- *(deps)* update rust to nightly-2026-07-05 ([#21](https://github.com/benniekiss/rs-mod-lua/pull/21))
- bump versions
- *(minijinja-lua)* [**breaking**] more ergonomic enum handling

## [0.3.6](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.3.5...minijinja-lua-v0.3.6) - 2026-07-02

### Other

- *(minijinja-lua)* some cleanup
- bump versions
- *(minijinja-lua)* use chained operations
- *(minijinja-lua)* use `chunk!` macro instead of raw string
- *(minijinja-lua)* bump jiff

## [0.3.5](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.3.4...minijinja-lua-v0.3.5) - 2026-07-01

### Fixed

- *(minijinja-lua)* fix setting Environment.UndefinedBehavior

### Other

- *(minijinja-lua)* bump version

## [0.3.4](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.3.3...minijinja-lua-v0.3.4) - 2026-06-30

### Other

- bump versions
- formatting with luafmt
- *(minijinja-lua)* improve type conversions ([#41](https://github.com/benniekiss/rs-mod-lua/pull/41))

## [0.3.3](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.3.2...minijinja-lua-v0.3.3) - 2026-06-22

### Other

- bump version
- *(ci)* is it the panics on windows?
- *(minijinja-lua)* add some more tests
- add luajit/luajit52 targets
- *(minijinja-lua)* add restore-on-drop test

## [0.3.2](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.3.1...minijinja-lua-v0.3.2) - 2026-06-21

### Other

- *(minijinja-lua)* bump version

## [0.3.1](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.3.0...minijinja-lua-v0.3.1) - 2026-06-21

### Fixed

- *(minijinja-lua)* prevent panics when recursively calling `bind`

## [0.3.0](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.2.1...minijinja-lua-v0.3.0) - 2026-06-21

### Added

- *(minijinja-lua)* [**breaking**] bump version
- remove unsafe usage

### Other

- *(minijinja-lua)* rename struct
- *(minijinja-lua)* encapsulate lua binding logic
- *(minijinja-lua)* remove unnecessary map
- *(minijinja-lua)* move lua code to a dedicated module
- *(minijinja-lua)* refactor some code for readability

## [0.2.1](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.2.0...minijinja-lua-v0.2.1) - 2026-06-20

### Other

- *(minijinja-lua)* add safety comment
- bump version
- *(minijinja-lua)* cleanup types/conversions

## [0.2.0](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.1.27...minijinja-lua-v0.2.0) - 2026-06-19

### Added

- *(minijinja-lua)* migrate Environment to macro userdata
- [**breaking**] update to mlua v0.12

### Fixed

- *(minijinja-lua)* support returning multiple values from lua functions/callbacks ([#25](https://github.com/benniekiss/rs-mod-lua/pull/25))
- *(minijinja-lua)* remove deprecated tests
- *(minijinja-lua)* set correct method name
- *(minijinja-lua)* fix `state` userdata type test

### Other

- bump package versions
- *(minijinja-lua)* implement newtypes for several structs ([#26](https://github.com/benniekiss/rs-mod-lua/pull/26))
- *(minijinja-lua)* bump minijinja version
- *(minijinja-lua)* align lifetime annotation names
- *(minijinja-lua)* cleanup userdata impl

## [0.1.27](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.1.26...minijinja-lua-v0.1.27) - 2026-06-11

### Other

- bump lux project version
- release ([#13](https://github.com/benniekiss/rs-mod-lua/pull/13))
- bump lux project version
- Revert "chore: bump lux project versions"

## [0.1.26](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.1.25...minijinja-lua-v0.1.26) - 2026-06-11

### Other

- bump lux project version
- Revert "chore: bump lux project versions"

## [0.1.25](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.1.24...minijinja-lua-v0.1.25) - 2026-06-01

### Fixed

- set the correct `source.dir` value
- update lux.toml with cargo args

### Other

- bump version

## [0.1.24](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.1.23...minijinja-lua-v0.1.24) - 2026-06-01

### Fixed

- remove conflicting `tag` key

### Other

- bump version

## [0.1.23](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.1.22...minijinja-lua-v0.1.23) - 2026-05-31

### Added

- move lua modules to a monorepo

### Fixed

- set package versions in lux.toml
- prefix version var with `v`
- *(ci)* restore build.rs file
- configure source.dir and source.tag
- lua 5.1 and 5.2 compat in path_loader
- *(ci)* duplicate rust-toolchain.toml
- update package metadata

### Other

- bump package versions
- use $(PACKAGE) var in `source.dir`
- release ([#4](https://github.com/benniekiss/rs-mod-lua/pull/4))
- prep for publishing
- update package descriptions [skip ci]
- *(minijinja-lua)* update jiff crate
- remove use some mlua statements
- *(deps)* update rust to nightly-2026-05-30 ([#2](https://github.com/benniekiss/rs-mod-lua/pull/2))
- duplicate LICENSE.md
- *(deps)* remove test_dependencies table

## [0.1.22](https://github.com/benniekiss/rs-mod-lua/compare/minijinja-lua-v0.1.21...minijinja-lua-v0.1.22) - 2026-05-31

### Fixed

- *(ci)* restore build.rs file

### Other

- prep for publishing
- update package descriptions [skip ci]
- *(minijinja-lua)* update jiff crate
- remove use some mlua statements
- *(deps)* update rust to nightly-2026-05-30 ([#2](https://github.com/benniekiss/rs-mod-lua/pull/2))
