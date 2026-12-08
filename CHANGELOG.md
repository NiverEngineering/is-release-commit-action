# Changelog

## [2.0.0](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.5.1...v2.0.0) (2026-12-08)


### ⚠ BREAKING CHANGES

* The action now requires the Node.js 24 runtime. Self-hosted runners must be on a runner version that supports node24. Consumers should move from `@v1` to `@v2`; `@v1` stays on v1.5.1.

### 🚀 Features

* Run action on Node.js 24 runtime ([#112](https://github.com/NiverEngineering/is-release-commit-action/issues/112)) ([954fa6f](https://github.com/NiverEngineering/is-release-commit-action/commit/954fa6fa74beec1a4fe18ae95a0058db7e7385a0))


### 📦 Build System & Dependencies

* **deps-dev:** Bump @commitlint/cli from 19.6.1 to 21.3.0 ([#103](https://github.com/NiverEngineering/is-release-commit-action/issues/103)) ([05bf2b1](https://github.com/NiverEngineering/is-release-commit-action/commit/05bf2b15734597a44a16b11b9b7bad68ab74b04d))
* **deps-dev:** Bump @commitlint/config-conventional ([#101](https://github.com/NiverEngineering/is-release-commit-action/issues/101)) ([1558209](https://github.com/NiverEngineering/is-release-commit-action/commit/155820929c34fc911cfeed905ee28fcfc159a34e))
* **deps-dev:** Bump @typescript-eslint/parser from 8.22.0 to 8.74.0 ([#106](https://github.com/NiverEngineering/is-release-commit-action/issues/106)) ([a37e63c](https://github.com/NiverEngineering/is-release-commit-action/commit/a37e63c3312679b69812fec92999a978a7fdcb29))
* **deps-dev:** Bump pretty-quick from 4.0.0 to 4.2.2 ([#83](https://github.com/NiverEngineering/is-release-commit-action/issues/83)) ([14c6028](https://github.com/NiverEngineering/is-release-commit-action/commit/14c60289fc5db0d74b1451b5855109d6e23f576c))

## [1.5.1](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.5.0...v1.5.1) (2026-05-13)


### 🐛 Bug Fixes

* Add missing dist/ content ([882e69e](https://github.com/NiverEngineering/is-release-commit-action/commit/882e69e33c7654151e30ae82a97fca93fbdf7b00))

## [1.5.0](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.4.0...v1.5.0) (2026-05-12)


### 🚀 Features

* Support multi-digit semver tags ([#107](https://github.com/NiverEngineering/is-release-commit-action/issues/107)) ([1986dd4](https://github.com/NiverEngineering/is-release-commit-action/commit/1986dd48f3dd0475dde2257af8eea9dbf55699a5))


### 📦 Build System & Dependencies

* **deps-dev:** Bump @typescript-eslint/eslint-plugin ([4b0eef5](https://github.com/NiverEngineering/is-release-commit-action/commit/4b0eef5ee290ed8e0fdb8a639841cea9eaf9f7a9))
* **deps-dev:** Bump typescript-eslint from 8.22.0 to 8.26.1 ([470a007](https://github.com/NiverEngineering/is-release-commit-action/commit/470a007eaa2e292e38131e1b4c133ac25a1fce7f))

## [1.4.0](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.9...v1.4.0) (2025-01-28)


### 🚀 Features

* Add `is-fallback-tag` to outputs ([52d8aad](https://github.com/NiverEngineering/is-release-commit-action/commit/52d8aadbe8d85b0f713e6029e118f6653d67c45d))


### 🐛 Bug Fixes

* Fix first build if no tag is present yet ([73bd090](https://github.com/NiverEngineering/is-release-commit-action/commit/73bd0901681ebaa292402edc47560dd7020f5c5a))
* Make calculating next version work in new repo without any tags ([5856fe6](https://github.com/NiverEngineering/is-release-commit-action/commit/5856fe6d0b38e2c331e2632128fe2b0f5fc47a62))


### 📦 Build System & Dependencies

* **deps:** Update dependencies ([106a77e](https://github.com/NiverEngineering/is-release-commit-action/commit/106a77e0226288d4c7ca84d85643c5a0652fd7c8))

## [1.3.9](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.8...v1.3.9) (2025-01-17)


### 🐛 Bug Fixes

* Downgrading to `node20` since `node22` is not supported yet ([d259b1e](https://github.com/NiverEngineering/is-release-commit-action/commit/d259b1efbbfc9387c545847c183ea6fffe0e26c0))


### 📦 Build System & Dependencies

* Update dependencies ([b88079d](https://github.com/NiverEngineering/is-release-commit-action/commit/b88079d141dac9392fb08b770cf48a4831319221))

## [1.3.8](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.7...v1.3.8) (2024-12-20)


### ✅ Tests

* Remove console outputs in tests ([a0cb257](https://github.com/NiverEngineering/is-release-commit-action/commit/a0cb2573a3cbcf2bdcccb29ac1ab1eb77293aa6d))


### 📦 Build System & Dependencies

* **deps-dev:** Bump @commitlint/cli from 19.6.0 to 19.6.1 ([c3ece69](https://github.com/NiverEngineering/is-release-commit-action/commit/c3ece69349d27bf46b82258ca49c38831cf435f5))
* **deps-dev:** Bump @eslint/js from 9.16.0 to 9.17.0 ([483423c](https://github.com/NiverEngineering/is-release-commit-action/commit/483423ce533d290b0bf0e0c664394967fd5eda69))
* **deps-dev:** Bump @typescript-eslint/eslint-plugin ([984ac50](https://github.com/NiverEngineering/is-release-commit-action/commit/984ac50eda02319009642d741c51b00eaeffb28c))
* **deps-dev:** Bump @typescript-eslint/parser from 8.18.0 to 8.18.1 ([bbd1b91](https://github.com/NiverEngineering/is-release-commit-action/commit/bbd1b918217dfc838218950a7b787130b9aa49b1))
* **deps-dev:** Bump eslint from 9.16.0 to 9.17.0 ([b117458](https://github.com/NiverEngineering/is-release-commit-action/commit/b117458e9543aec078d3ecbbb7ffee932d939cad))
* Update dependencies and `package-lock.json` ([345a03f](https://github.com/NiverEngineering/is-release-commit-action/commit/345a03f14ac732e9f2df5fd51083517f00fc86e0))

## [1.3.7](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.6...v1.3.7) (2024-12-13)


### 🐛 Bug Fixes

* Streamline GitHub marketplace action name ([a7b923a](https://github.com/NiverEngineering/is-release-commit-action/commit/a7b923ab04693e77b40adc7193b08db13cf90a3f))

## [1.3.6](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.5...v1.3.6) (2024-12-13)


### 🐛 Bug Fixes

* Fix `name` and `description` in `action.yml` ([e24666c](https://github.com/NiverEngineering/is-release-commit-action/commit/e24666c63e6b13811e1a591e23a8a1950e19e7d0))

## [1.3.5](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.4...v1.3.5) (2024-12-13)


### 🐛 Bug Fixes

* Fix linting with new config ([64894bf](https://github.com/NiverEngineering/is-release-commit-action/commit/64894bf88b53eee295e72c088de5c3c73c4431f5))

## [1.3.4](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.3...v1.3.4) (2024-12-13)


### 📖 Documentation

* Use major version only in readme example ([b490cc8](https://github.com/NiverEngineering/is-release-commit-action/commit/b490cc89672eb670343da5c019aa73437e9a701c))


### 📦 Build System & Dependencies

* Add Dependabot ([f247710](https://github.com/NiverEngineering/is-release-commit-action/commit/f2477109afb0f9c72edbcde38ca82c74b0e2a295))
* Update dependencies ([6f39441](https://github.com/NiverEngineering/is-release-commit-action/commit/6f39441e556fddba12210969416cf69a510f0c2e))

## [1.3.3](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.2...v1.3.3) (2024-11-04)


### 🐛 Bug Fixes

* Trim output for latest commit sha ([b26af01](https://github.com/NiverEngineering/is-release-commit-action/commit/b26af0186b10899e726ea4f0afefe44446fcbda7))

## [1.3.2](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.1...v1.3.2) (2024-10-08)


### 🐛 Bug Fixes

* Fix not correctly determined release commit ([f7a71bd](https://github.com/NiverEngineering/is-release-commit-action/commit/f7a71bdfca3a30eefa18ff6745d84057921375f2))

## [1.3.1](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.3.0...v1.3.1) (2024-10-01)


### 🐛 Bug Fixes

* Add new output to `README.md` and `action.yml` ([1b0f921](https://github.com/NiverEngineering/is-release-commit-action/commit/1b0f921be6531bf6adac8ff58f2e22bd08841f4a))

## [1.3.0](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.2.0...v1.3.0) (2024-10-01)


### 🚀 Features

* Add short sha of current commit to action output ([d09e6f6](https://github.com/NiverEngineering/is-release-commit-action/commit/d09e6f62030896783928c532c54421dfd89337c9))

## [1.2.0](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.1.0...v1.2.0) (2024-07-16)


### 🚀 Features

* Add calculation for next semantic version ([805e881](https://github.com/NiverEngineering/is-release-commit-action/commit/805e8819671451bff451138d8b0868f5471aad7e))
* Sort tags by commit history instead of date the tag was created ([8977730](https://github.com/NiverEngineering/is-release-commit-action/commit/89777302940070b0b3a9e5aeac2b6de52acf7b82))
* Use GitHub logging features instead of `console` ([c0630cf](https://github.com/NiverEngineering/is-release-commit-action/commit/c0630cf6e6b2a77437a32506f4cbf9d8082a5f11))


### 🐛 Bug Fixes

* Fix typos in log messages ([d23986e](https://github.com/NiverEngineering/is-release-commit-action/commit/d23986e2717c2ce0597236a36723c97c0eea8d88))


### 🛠 Refactorings

* Use `exec` instead of `spawn` to check whether to current commit is a release ([4972c1f](https://github.com/NiverEngineering/is-release-commit-action/commit/4972c1fb71fc137b9015bab7a866f0466d6e9139))

## [1.1.0](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.0.2...v1.1.0) (2024-07-15)


### 🚀 Features

* Add version parts to output ([3363c14](https://github.com/NiverEngineering/is-release-commit-action/commit/3363c14495508999c26f839bf81b4e04767b2961))


### 📦 Build System & Dependencies

* Add Jest tests and report to pipeline ([2837cd6](https://github.com/NiverEngineering/is-release-commit-action/commit/2837cd65f70f4a1f3fe81c10d5f8b59157776433))
* Set correct package name (copy/paste error) ([eaf06c8](https://github.com/NiverEngineering/is-release-commit-action/commit/eaf06c8585610a115dc0dc9747801740702b444b))

## [1.0.2](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.0.1...v1.0.2) (2024-07-15)


### 📦 Build System & Dependencies

* Add missing checkout step ([72f879e](https://github.com/NiverEngineering/is-release-commit-action/commit/72f879eec97c2c0cb8a7a0e3aab1f0b0be6c0257))

## [1.0.1](https://github.com/NiverEngineering/is-release-commit-action/compare/v1.0.0...v1.0.1) (2024-07-15)


### 📦 Build System & Dependencies

* Add tags for major (e.g. `v1`) and minor (e.g. `v1.1`) versions ([2439fb7](https://github.com/NiverEngineering/is-release-commit-action/commit/2439fb790932a348bb06f196f580f7f129508642))

## 1.0.0 (2024-07-15)


### 🚀 Features

* Create initial version of `is-release-commit-action` ([5956685](https://github.com/NiverEngineering/is-release-commit-action/commit/595668561f390ab878be9503fbd41cc652f11709))
