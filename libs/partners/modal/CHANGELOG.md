<!-- markdownlint-disable MD024 -->

# Changelog

## [0.0.10](https://github.com/q-qp-p/langchain-deepagents/compare/langchain-modal==0.0.9...langchain-modal==0.0.10) (2026-12-30)


### Features

* add partner packages for modal and runloop ([#1207](https://github.com/q-qp-p/langchain-deepagents/issues/1207)) ([497846f](https://github.com/q-qp-p/langchain-deepagents/commit/497846f94432e058981fd7a1f5782d906f4383d2))
* **sdk:** add per-command `timeout` override to `execute()` ([#1154](https://github.com/q-qp-p/langchain-deepagents/issues/1154)) ([49277d4](https://github.com/q-qp-p/langchain-deepagents/commit/49277d45a026c86b5bf176142dcb1dfc2c7643ae))


### Bug Fixes

* **modal:** handle per-file permission and directory errors ([#7241](https://github.com/q-qp-p/langchain-deepagents/issues/7241)) ([841d737](https://github.com/q-qp-p/langchain-deepagents/commit/841d737db72cd1549011426679a4c40aa26201d5))
* **modal:** migrate `ModalSandbox` file I/O to `Sandbox.filesystem` API ([#7664](https://github.com/q-qp-p/langchain-deepagents/issues/7664)) ([ee2f341](https://github.com/q-qp-p/langchain-deepagents/commit/ee2f3413bf6d29a2d6e1defcf5e38bc0d681a334))
* **modal:** require deepagents 0.7.x ([#5148](https://github.com/q-qp-p/langchain-deepagents/issues/5148)) ([ad6d1a3](https://github.com/q-qp-p/langchain-deepagents/commit/ad6d1a3547b5c0f9efc40ee5591c1a54b99652f4))
* **sdk:** guard timeout forwarding for older backend packages ([#1461](https://github.com/q-qp-p/langchain-deepagents/issues/1461)) ([5fb4450](https://github.com/q-qp-p/langchain-deepagents/commit/5fb44505dd327fe88e8db6f3155cb442524b0788))

## [0.0.9](https://github.com/langchain-ai/deepagents/compare/langchain-modal==0.0.8...langchain-modal==0.0.9) (2026-12-12)

### Bug Fixes

- Raised minimum dependency versions to exclude orjson. ([#8346](https://github.com/langchain-ai/deepagents/pull/8346))

### Dependencies

- `deepagents`: `>=0.7.37,<0.8.0` → `>=0.7.49,<0.8.0`

## [0.0.8](https://github.com/langchain-ai/deepagents/compare/langchain-modal==0.0.7...langchain-modal==0.0.8) (2026-11-13)

### Bug Fixes

- Updated `ModalSandbox` file I/O to use the `Sandbox.filesystem` API ([#7664](https://github.com/langchain-ai/deepagents/pull/7664)).

## [0.0.7](https://github.com/langchain-ai/deepagents/compare/langchain-modal==0.0.6...langchain-modal==0.0.7) (2026-10-26)

### Bug Fixes

- Handle per-file permission and directory errors ([#7241](https://github.com/langchain-ai/deepagents/pull/7241)).

## [0.0.6](https://github.com/langchain-ai/deepagents/compare/langchain-modal==0.0.5...langchain-modal==0.0.6) (2026-07-29)

### Bug Fixes

* Require deepagents 0.7.x ([#5148](https://github.com/langchain-ai/deepagents/issues/5148)) ([ad6d1a3](https://github.com/langchain-ai/deepagents/commit/ad6d1a3547b5c0f9efc40ee5591c1a54b99652f4))

## [0.0.5](https://github.com/langchain-ai/deepagents/compare/langchain-modal==0.0.4...langchain-modal==0.0.5) (2026-06-03)

* Version bumps

## [0.0.4](https://github.com/langchain-ai/deepagents/compare/langchain-modal==0.0.3...langchain-modal==0.0.4) (2026-05-12)

### Features

* v0.6 ([4db09ac](https://github.com/langchain-ai/deepagents/commit/4db09acba34b38521192b8f278723524be560779))

---

## Prior Releases

Versions prior to 0.0.4 were released without release-please and do not have changelog entries. Refer to the [releases page](https://github.com/langchain-ai/deepagents/releases?q=langchain-modal) for details on previous versions.
