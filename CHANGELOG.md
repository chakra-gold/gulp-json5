# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no git tags; versions come from `package.json`
and the remaining entries are grouped by date.

## [Unreleased]

### Changed
- README license line updated (2023-09-29).

### Fixed
- `json5` is required in lower case, so the plugin works on case-sensitive file systems (2016-02-04, PR #4).
- The output path is the input path with `.json5` replaced by `.json`, so globbing keeps the folder structure
  (2015-05-21, PR #1).

## [0.0.2] - 2014-08-07

### Changed
- New package description ("A gulp plugin to convert JSON5 to strict JSON.") and the `gulpplugin` keyword.
- README usage example reads from `src/**/*.json5`.

## [0.0.1] - 2014-08-07

### Added
- The plugin (`index.js`): parses each `.json5` file and writes it as `.json`, with the `beautify` option
  (on by default, 4-space indentation).
- Example project in `example/` (gulpfile, a JSON5 source and its built output).
- README with installation, usage and options; MIT license; `.editorconfig` and `.npmignore`.
