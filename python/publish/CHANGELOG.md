# Changelog

## [2.0.1](https://github.com/DataLabHell/ci-actions/compare/python/publish-v2.0.0...python/publish-v2.0.1) (2026-12-07)


### Bug Fixes

* **deps:** update action dependencies ([a90db95](https://github.com/DataLabHell/ci-actions/commit/a90db9523a755b77f87e2619bd5ea0ebbc6c9fea))
* **deps:** update astral-sh/setup-uv action to v10.4.2 ([91bf83e](https://github.com/DataLabHell/ci-actions/commit/91bf83e77c1c6b057403703cf61176c0eeb56546))

## [2.0.0](https://github.com/DataLabHell/ci-actions/compare/python/publish-v1.1.0...python/publish-v2.0.0) (2026-11-10)


### ⚠ BREAKING CHANGES

* **python/publish:** `url`, `username` and `password` are now required. Pass them from the org secrets:

### Features

* **python/publish:** take the devpi url and credentials as inputs instead of vault ([011b339](https://github.com/DataLabHell/ci-actions/commit/011b339863cbe2f28f2bf4557f84a044307bdd1e))

## [1.1.0](https://github.com/DataLabHell/ci-actions/compare/python/publish-v1.0.0...python/publish-v1.1.0) (2026-09-16)


### Features

* **python/publish:** use PR number for devN ([e21d143](https://github.com/DataLabHell/ci-actions/commit/e21d143964b25b9a433955b6985629feeedb3279))

## 1.0.0 (2026-08-25)


### Features

* add publish action for python packages [#2](https://github.com/DataLabHell/ci-actions/issues/2) ([de9a74d](https://github.com/DataLabHell/ci-actions/commit/de9a74da29b94e9af34f34f3ee5e3d05b701bea4))
* use vault to read secrets for python publish ([df36992](https://github.com/DataLabHell/ci-actions/commit/df3699273591390831103b31aa077d4febbe136a))
