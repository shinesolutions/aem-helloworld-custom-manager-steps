# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Changed
- Simplify GitHub Actions release workflows to not use custom action

### Fixed
- Fix release workflows to use SHINEOPENSOURCE_GITHUB_TOKEN instead of SHINEWORKS_GITHUB_TOKEN, matching this repo's original token
- Fix .rtk.json jobs.build.steps property path to use array bracket notation (steps[0] instead of steps.0)

## 0.10.0 - 2021-10-06
### Added
- Add release-major, release-minor, release-patch, and publish Makefile targets and GitHub Actions

## 0.9.0 - 2019-03-12
### Added
- Initial version
