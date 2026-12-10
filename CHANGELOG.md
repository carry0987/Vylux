# Changelog

## [2.3.2](https://github.com/carry0987/Vylux/compare/v2.3.1...v2.3.2) (2026-12-09)


### deps

* update Go dependencies ([#64](https://github.com/carry0987/Vylux/issues/64)) ([942f513](https://github.com/carry0987/Vylux/commit/942f513f6b0d423e32e1384dac286a464c299a4c))

## [2.3.1](https://github.com/carry0987/Vylux/compare/v2.3.0...v2.3.1) (2026-12-02)


### deps

* update Go dependencies ([#62](https://github.com/carry0987/Vylux/issues/62)) ([b7a7059](https://github.com/carry0987/Vylux/commit/b7a70590090fa97fcbc0bc3015d6029f46c6b71b))

## [2.3.0](https://github.com/carry0987/Vylux/compare/v2.2.4...v2.3.0) (2026-10-26)


### Features

* **image:** configure animation frame limit ([#60](https://github.com/carry0987/Vylux/issues/60)) ([15baf65](https://github.com/carry0987/Vylux/commit/15baf6595f9c558173bf532940f9a2d9bcb43b14))
* **image:** support encrypted source URLs ([#57](https://github.com/carry0987/Vylux/issues/57)) ([968b6a8](https://github.com/carry0987/Vylux/commit/968b6a89c514aaa7ac719cfa206ed7e20133c9d1))

## [2.2.4](https://github.com/carry0987/Vylux/compare/v2.2.3...v2.2.4) (2026-09-24)


### Bug Fixes

* **image:** enable heif-family input support in Docker ([#53](https://github.com/carry0987/Vylux/issues/53)) ([f0d12fc](https://github.com/carry0987/Vylux/commit/f0d12fc9038d719d11019055903cef15c6fe6232))

## [2.2.3](https://github.com/carry0987/Vylux/compare/v2.2.2...v2.2.3) (2026-09-14)


### deps

* **go:** update aws sdk and transitive dependencies ([6a8c046](https://github.com/carry0987/Vylux/commit/6a8c0462e8384e085b4b43a8f267c37e6458b32c))

## [2.2.2](https://github.com/carry0987/Vylux/compare/v2.2.1...v2.2.2) (2026-09-06)


### Bug Fixes

* **hls:** use absolute packager playlist output paths ([#49](https://github.com/carry0987/Vylux/issues/49)) ([380780e](https://github.com/carry0987/Vylux/commit/380780e66020f8c3bd8301448652a8fda261a955))

## [2.2.1](https://github.com/carry0987/Vylux/compare/v2.2.0...v2.2.1) (2026-08-30)


### Bug Fixes

* **docker:** use edge-only Alpine repos for libvips builds ([#44](https://github.com/carry0987/Vylux/issues/44)) ([751bc66](https://github.com/carry0987/Vylux/commit/751bc66072ba7cebeecd09b8a57f396ab15b0d3c))

## [2.2.0](https://github.com/carry0987/Vylux/compare/v2.1.0...v2.2.0) (2026-08-30)


### Features

* standardize API JSON responses ([#42](https://github.com/carry0987/Vylux/issues/42)) ([e31de0c](https://github.com/carry0987/Vylux/commit/e31de0c5c88f2ca897df9d40ef13e4c2004613f8))

## [2.1.0](https://github.com/carry0987/Vylux/compare/v2.0.0...v2.1.0) (2026-08-25)


### Features

* **audio:** add protected HLS streaming with asset-scoped keys ([#38](https://github.com/carry0987/Vylux/issues/38)) ([311a362](https://github.com/carry0987/Vylux/commit/311a36212fbdf36dd0e740ae45f6e2c7954f6d03))

## [2.0.0](https://github.com/carry0987/Vylux/compare/v1.2.1...v2.0.0) (2026-08-24)


### ⚠ BREAKING CHANGES

* **cleanup:** `DELETE /api/media/:hash` no longer always returns `204 No Content`. It now returns `503 Service Unavailable` when cleanup cannot be confirmed and the caller should retry.
* add audio processing and split media job creation routes ([#31](https://github.com/carry0987/Vylux/issues/31))

### Features

* add audio processing and split media job creation routes ([#31](https://github.com/carry0987/Vylux/issues/31)) ([827c849](https://github.com/carry0987/Vylux/commit/827c84999b47809c41d68638c4b93e8106e7f281))


### Bug Fixes

* **cleanup:** return retryable failures for incomplete cleanup ([#33](https://github.com/carry0987/Vylux/issues/33)) ([08fa114](https://github.com/carry0987/Vylux/commit/08fa114964e1939afe8878b6d23adb55a5a2d38a))

## [1.2.1](https://github.com/carry0987/Vylux/compare/v1.2.0...v1.2.1) (2026-07-23)


### Bug Fixes

* **queue:** always include options in video full task payload ([bf85e8a](https://github.com/carry0987/Vylux/commit/bf85e8acd18134b5a5fb3b55cd639e1fc28e0130))

## [1.2.0](https://github.com/carry0987/Vylux/compare/v1.1.0...v1.2.0) (2026-07-19)


### Features

* standardize canceled job status across jobs and queue flow ([3a7e638](https://github.com/carry0987/Vylux/commit/3a7e638d8b3dc5a3e576c59f3edb28c0a698ae03))


### Bug Fixes

* **ci:** Add formatting & tidy ([3748a81](https://github.com/carry0987/Vylux/commit/3748a816fe4088620f98179158867f16c9fdbbc6))
* Update packages ([c57ce23](https://github.com/carry0987/Vylux/commit/c57ce234e3af267f28bfebc23b9a217ac9d92788))
* Update Shaka Packager to v3.9.2 ([b80608c](https://github.com/carry0987/Vylux/commit/b80608cecf158f2b8b967eff21f757eeff49764f))

## [1.1.0](https://github.com/carry0987/Vylux/compare/v1.0.0...v1.1.0) (2026-04-07)


### Features

* **config:** validate and normalize URL settings ([72b3789](https://github.com/carry0987/Vylux/commit/72b3789387a3ebe50a1d9ba405cc1525b498d146))

## 1.0.0 (2026-04-05)


### Features

* import initial Vylux codebase ([7cf04f2](https://github.com/carry0987/Vylux/commit/7cf04f2bb1a569fdd8ad991fb19662816eaddba7))
