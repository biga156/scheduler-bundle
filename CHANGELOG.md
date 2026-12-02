# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [1.1.3] - 2026-12-02

### Fixed

- Restored relative human-readable output in `scheduler_ago` Twig filter (`Just now`, `X minutes ago`, `X hours ago`, `X days ago`) and added safe handling for future timestamps.
- Updated `CommandDiscoveryService` unit tests to use iterable command fixtures instead of `Application::add()` calls, keeping test compatibility with newer Symfony Console APIs.

### Added

- Added CI workflow for Composer validation and PHPUnit across supported PHP/Symfony version combinations.
- Added Composer security audit workflow with safer fork-PR handling.
- Added Dependabot configuration for Composer and GitHub Actions updates.

## [1.1.1] - 2026-05-03

### Fixed

- Fixed an incorrect Bootstrap 5.3.3 CSS SRI hash in [templates/base.html.twig](templates/base.html.twig#L7).
- This prevented stylesheet loading in strict browsers and could cause broken Scheduler UI rendering.
- Bootstrap JS integrity remained unchanged.
