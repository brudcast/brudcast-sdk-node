# Changelog

## [0.4.0](https://github.com/brudcast/brudcast-sdk-node/compare/v0.3.0...v0.4.0) (2026-12-28)


### Features

* **errors:** add SendingLimitReachedError for a reached daily or monthly limit ([19e1394](https://github.com/brudcast/brudcast-sdk-node/commit/19e1394aaafcaa33304937677649d0c55f2b48b5))

## [0.3.0](https://github.com/brudcast/brudcast-sdk-node/compare/v0.2.0...v0.3.0) (2026-12-27)


### Features

* **suppressions:** add the mailbox_full suppression reason ([9de9b5b](https://github.com/brudcast/brudcast-sdk-node/commit/9de9b5b85291a934d1e076f43b37e520b4e5e6ff))

## [0.2.0](https://github.com/brudcast/brudcast-sdk-node/compare/v0.1.2...v0.2.0) (2026-12-14)


### ⚠ BREAKING CHANGES

* **transport:** requires a core service with the user surface at /api/v1. Versions 0.1.x call /api/v1/user, which no longer exists.

### Bug Fixes

* **transport:** call core routes at /api/v1 ([69bf0d0](https://github.com/brudcast/brudcast-sdk-node/commit/69bf0d0dd950a5d9343adb613927a0f1e0e34c09))

## [0.1.2](https://github.com/brudcast/brudcast-sdk-node/compare/v0.1.1...v0.1.2) (2026-10-19)


### Bug Fixes

* **readme:** describe only the channels and reports the public docs cover ([c3881fd](https://github.com/brudcast/brudcast-sdk-node/commit/c3881fd00d06f89371c8587fdf1ff3e4f6a1fdeb))

## [0.1.1](https://github.com/brudcast/brudcast-sdk-node/compare/v0.1.0...v0.1.1) (2026-10-19)


### Bug Fixes

* **readme:** show everything the library covers, with a tour of each area ([d364218](https://github.com/brudcast/brudcast-sdk-node/commit/d36421897d17f7e9a65d869cb6cd2c53e2c5e62e))

## 0.1.0 (2026-10-19)


### Features

* add the brudcast node.js sdk ([324e302](https://github.com/brudcast/brudcast-sdk-node/commit/324e3022dfeba0266c07a0bbe49a179ec4104d37))
