# Changelog

## Unreleased

### Added

- Pin github actions

### Changed

- Drop Ruby 3.0, 3.1 and 3.2 support

### Fixed

- Fix an out-of-bounds read when a mention is at the beginning of the text

## 0.23.9.0 - 2023-05-16

### Changed

- [#40](https://github.com/increments/qiita_marker/pull/40)
  - Update base CommonMarker version to `v0.23.9`.
  - Drop Ruby 2.7 support

## 0.23.6.2 - 2022-11-18

### Changed

- [#38](https://github.com/increments/qiita_marker/pull/38): Drop Ruby 2.6 support

## 0.23.6.1 - 2022-11-10

- Finish testing phase and release official version.

## 0.23.6.0 - 2022-10-04

### Changed

- [#33](https://github.com/increments/qiita_marker/pull/33): Update base CommonMarker version to `v0.23.6`.

## 0.23.5.1 - 2022-06-21

### Changed

- [#28](https://github.com/increments/qiita_marker/pull/28): Fix a bug that sourcepos of custom_block is wrong.
- [#30](https://github.com/increments/qiita_marker/pull/30): Fix a bug that contains custom block fence in `data-metadata` when custom block is used in backquote.

## 0.23.5.0 - 2022-06-01

### Changed

- [#26](https://github.com/increments/qiita_marker/pull/26): Update base CommonMarker version to `v0.23.5`.

## 0.23.2.3 - 2022-03-04

### Changed

- [#23](https://github.com/increments/qiita_marker/pull/23): Fixed unintentional license change issue

## 0.23.2.2 - 2022-01-11

### Added

- [#21](https://github.com/increments/qiita_marker/pull/21): Add `AUTOLINK_CLASS_NAME` option for autolink extension.

### Changed

- [#19](https://github.com/increments/qiita_marker/pull/19): Allow a custom block to contain any node type.
- [#20](https://github.com/increments/qiita_marker/pull/20): Allow `data-metadata` to accept strings up to the end of the line.

## 0.23.2.1 - 2021-12-08

### Added

- [#9](https://github.com/increments/qiita_marker/pull/9): Add `CODE_DATA_METADATA` option.
- [#10](https://github.com/increments/qiita_marker/pull/10): Add `custom_block` extension.
- [#11](https://github.com/increments/qiita_marker/pull/11): Add `MENTION_NO_EMPHASIS` option.

## 0.23.2.0 - 2021-11-26

- Initial release
