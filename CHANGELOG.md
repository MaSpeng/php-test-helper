<!-- markdownlint-disable MD024 -->

# Changelog

All notable changes to this project will be documented in this file, in reverse chronological order by release.

## [0.5.0] - 2026-12-22

### Added

- Support for PHP 8.6

### Changed

- Updated PHPUnit to 13
- Updated development dependencies
- Updated devcontainer to PHP 8.4
- Pinned GitHub Actions to commit SHAs

### Fixed

- Resolve the original class of test stubs created by PHPUnit >= 12 (`TestStub_` prefix)
- Avoid passing an object when invoking static methods, which is deprecated as of PHP 8.6

### Removed

- Drop support for PHP < 8.4

## [0.4.1] - 2026-07-28

### Added

- Devcontainer lock file

### Changed

- Updated development dependencies
- Updated GitHub Actions

### Fixed

- Removed no-op calls to `setAccessible`, which are deprecated as of PHP 8.5

## [0.4.0] - 2025-12-22

### Added

- Support for PHP 8.2, 8.3, 8.4 and 8.5
- Devcontainer for local development
- GitHub workflows for code, markdown and YAML checks
- Dependabot configuration
- Composer scripts for linting, analysing and testing
- Security policy and code owners

### Changed

- Updated PHPUnit to 11
- Updated PHPStan to 2
- Updated PHP-CS-Fixer and simplified code style configuration
- Updated PHPUnit configuration
- Moved tool dependencies to root `composer.json`
- Improved type information of `ObjectReflectorTrait`

### Removed

- Drop support for PHP < 8.2
- CircleCI configuration
- Makefile
- bamarni/composer-bin-plugin

## [0.3.0] - 2023-12-07

### Added

- friendsofphp/php-cs-fixer

### Changed

- Updated CI config
- Updated Code Style
- Updated language level
- Updated Makefile
- Updated PHPUnit
- Updated PHPStan

### Removed

- Drop support for PHP < 8.1
- Squizlabs/PHP_CodeSniffer

## [0.2.0] - 2021-01-30

### Added

- Support for PHP 8

### Changed

- Updated dependencies

## [0.1.0] - 2018-10-10

Initial Release.

### Added

- Everything.
