<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Netresearch DTT GmbH -->
# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [2.0.0] - 2026-12-09

### Added
- TYPO3 v12 LTS and v13 LTS support
- PHP 8.2, 8.3, 8.4, 8.5, and 8.6 support (`ext_emconf.php`, `composer.json`); CI tests PHP 8.3 to 8.6, with PHP 8.5 and 8.6 on TYPO3 13.4 only
- Complete rewrite using Matomo DeviceDetector instead of legacy WURFL library
- No external database required - uses bundled device patterns updated via Composer
- Device Type Context: Match mobile phones, tablets, desktop/laptop, or bots
- Browser Context: Match specific browsers (Chrome, Firefox, Safari, Edge, Opera, etc.)
- Bot/Crawler detection for search engine bots
- Full type safety with strict PHP 8.2+ typing
- Comprehensive unit and functional test suite
- PHPStan level 10 compliance (strict static analysis)
- Mutation testing to ensure code quality
- CI/CD integration with GitHub Actions
- Full documentation in reStructuredText format
- Migration guide from legacy WURFL extension
- Works with the contexts extension 4.x and 5.x (`composer.json` and `ext_emconf.php`)

### Changed
- **Breaking**: Complete architectural rewrite from WURFL to Matomo DeviceDetector
- **Breaking**: Minimum TYPO3 version now 12.4 LTS (dropped TYPO3 4.5-6.2)
- **Breaking**: Minimum PHP version now 8.2 (dropped PHP 5.3-5.6)
- **Breaking**: No database required anymore (WURFL tables no longer used)
- **Breaking**: Data updates now managed via Composer instead of manual import
- Detection library changed from WURFL DB-API to Matomo DeviceDetector
- All classes moved to Netresearch\ContextsDevice namespace
- FlexForms configuration updated for TYPO3 12/13
- TCA configuration modernized for current TYPO3 versions
- Context type names updated for clarity
- References to reusable workflows, container images, Renovate presets and the GitHub API name the renamed organisation `lufox-digital`.
- The extension icon is the Lufox head in white on the blue Lufox tile, and its title names the extension and Lufox Digital GmbH. It replaces the Netresearch logo.
- `Build/Scripts/verify-harness.sh` is re-synced with `verify-harness.sh` from agent-harness-skill v1.11.2. The CaptainHook check reads `composer.json` as JSON and counts a permitted `captainhook/hook-installer` unless `composer.lock` or the installed-package list lacks it, the platform comes from `PLATFORM`, then from the CI variables (`GITHUB_ACTIONS`, `GITLAB_CI`), then from the origin remote's host, then from the CI configuration in the repository, and is GitHub when none of these names one, and the shipped-checkpoint check finds the runner in GitLab `include: local` files and `.gitea/workflows` but not in comments.
- `Build/Scripts/verify-harness.sh` is re-synced with the agent-harness skill's current `verify-harness.sh`. Level 3 now also reports a missing `.harness/checkpoints.yml` (a warning, or a failure when a CI job runs `run-shipped-checkpoints`) and counts an enabled `captainhook/hook-installer` plugin as git-hook auto-setup.
- The extension author and copyright holder is Lufox Digital GmbH (formerly Netresearch DTT GmbH), and the repository lives in the GitHub organisation `lufox-digital` (formerly `netresearch`). The rename leaves the Composer package name, the PHP namespace and the extension key unchanged.

### Removed
- Support for TYPO3 4.5 through 11.5
- Support for PHP 5.3 through 8.1
- Legacy WURFL database integration
- Screen dimension filtering (screenWidthMin, screenWidthMax, screenHeightMin, screenHeightMax)
  - Modern web development uses CSS media queries for responsive layouts
- WURFL database tables (safe to remove after migration)
- Legacy extension settings in TYPO3 backend
- The `CLAUDE.md` files (symlinks to `AGENTS.md`) are no longer in the repository or the release archive. `AGENTS.md` replaces them.

### Fixed
- Improved device detection accuracy using Matomo DeviceDetector
- More reliable browser identification
- Better bot/crawler detection
- Simplified setup process (no database configuration needed)

### Dependencies
- Updated to Matomo DeviceDetector ^6.0
- Updated to TYPO3 12.4/13.4 LTS versions
- Updated contexts dependency to ^4.0
- Updated all dev dependencies to latest versions supporting PHP 8.2+

## [0.x] - Legacy (WURFL)

The WURFL-based implementation was released as 0.x, up to v0.4.4; see the tags at https://github.com/netresearch/t3x-contexts_wurfl/tags.
