# Changelog

## [1.6.2](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.6.1...oxc-config-v1.6.2) (2026-12-01)


### Continuous Integration

* remove macos from cross-platform matrix ([ad545e3](https://github.com/Garcia-Ventures/oxc-config/commit/ad545e3fcaa4e92001cdaf0921d91e533d7e5584))

## [1.6.1](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.6.0...oxc-config-v1.6.1) (2026-12-01)


### Build System

* **deps-dev:** bump lint-staged from 17.6.1 to 17.6.2 ([#21](https://github.com/Garcia-Ventures/oxc-config/issues/21)) ([0e2b55b](https://github.com/Garcia-Ventures/oxc-config/commit/0e2b55b22af8e499742b28fe428f0c52bcb0abd4))
* **deps-dev:** bump oxfmt from 0.79.0 to 0.80.0 ([#22](https://github.com/Garcia-Ventures/oxc-config/issues/22)) ([fb529fa](https://github.com/Garcia-Ventures/oxc-config/commit/fb529fa00804f3272afbd436fc1e9117596fef5d))
* **deps-dev:** bump oxlint from 1.94.0 to 1.95.0 ([#23](https://github.com/Garcia-Ventures/oxc-config/issues/23)) ([316c4f9](https://github.com/Garcia-Ventures/oxc-config/commit/316c4f99bff2873131f8d8ba11cdd0b45b342ceb))
* **deps-dev:** bump oxlint-tsgolint from 7.0.2007 to 7.0.2009 ([#24](https://github.com/Garcia-Ventures/oxc-config/issues/24)) ([33de805](https://github.com/Garcia-Ventures/oxc-config/commit/33de805204658b5046166036e5122de367775531))

## [1.6.0](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.5.0...oxc-config-v1.6.0) (2026-11-22)


### Features

* introduce configure function for project-specific Oxlint configurations ([89b745a](https://github.com/Garcia-Ventures/oxc-config/commit/89b745a9ae442cad18c58f617d89c4aa90c09bab))

## [1.5.0](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.4.0...oxc-config-v1.5.0) (2026-11-20)


### Features

* add pure Node.js library preset (@gv-tech/oxc-config/node) ([e5af40a](https://github.com/Garcia-Ventures/oxc-config/commit/e5af40a4581e3926a52c8780f050224560885dc6))
* declare oxlint-tsgolint as an optional peer dependency ([89f1de6](https://github.com/Garcia-Ventures/oxc-config/commit/89f1de6e742066211d862c7ebff878dc9a00090f))


### Bug Fixes

* align committed source with oxfmt 0.79 output ([5de4b46](https://github.com/Garcia-Ventures/oxc-config/commit/5de4b46136733c46b40ad54262ab79f070a425ff))
* replace oxfmt-unstable [@example](https://github.com/example) blocks with regular code fences ([6d88be0](https://github.com/Garcia-Ventures/oxc-config/commit/6d88be000fb69fc039ac84126fe350be624098d8))


### Build System

* auto-build dist/ on install so self-lint works on a fresh clone ([4e2083c](https://github.com/Garcia-Ventures/oxc-config/commit/4e2083c3163bb9b9d34f530200adbb05a1263124))


### Continuous Integration

* add bun version matrix and cross-platform job to CI ([46a70b2](https://github.com/Garcia-Ventures/oxc-config/commit/46a70b2bda10217fb469af8d404cbeeb7d4c9821))

## [1.4.0](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.3.0...oxc-config-v1.4.0) (2026-11-06)


### Features

* expand jsdoc configuration options in oxfmt config and docs ([2b7ff70](https://github.com/Garcia-Ventures/oxc-config/commit/2b7ff70b458306c61597642188523cbad00d869f))


### Build System

* **deps-dev:** bump oxfmt from 0.70.0 to 0.75.0 ([#17](https://github.com/Garcia-Ventures/oxc-config/issues/17)) ([d42c634](https://github.com/Garcia-Ventures/oxc-config/commit/d42c634686248f81f75b15c630d3a639164101db))
* **deps-dev:** bump oxlint from 1.85.0 to 1.90.0 ([#16](https://github.com/Garcia-Ventures/oxc-config/issues/16)) ([1eb50ea](https://github.com/Garcia-Ventures/oxc-config/commit/1eb50ea788bdf6f62e41bbf60f624dea037712ef))
* **deps-dev:** bump oxlint-tsgolint from 7.0.2003 to 7.0.2005 ([#15](https://github.com/Garcia-Ventures/oxc-config/issues/15)) ([bcdcdfa](https://github.com/Garcia-Ventures/oxc-config/commit/bcdcdfa2f5e8e2058d7cdf7f60dc7ad8164a6cff))

## [1.3.0](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.2.0...oxc-config-v1.3.0) (2026-10-09)


### Features

* add objectWrap and softened jsdoc configuration options to oxfmt config ([deb9aa9](https://github.com/Garcia-Ventures/oxc-config/commit/deb9aa97025297f9d5d7b70bd5d14ffd695b11cf))


### Bug Fixes

* **types:** type presets with upstream oxlint/oxfmt configs ([e94e07f](https://github.com/Garcia-Ventures/oxc-config/commit/e94e07f8de5afdbc2d196511023dd235b81d6830))

## [1.2.0](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.1.2...oxc-config-v1.2.0) (2026-10-07)


### Features

* bundle a wrapper so the config can be used without install ([dd258f4](https://github.com/Garcia-Ventures/oxc-config/commit/dd258f4d5359a8adb62f46f65d125bb08a082137))

## [1.1.2](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.1.1...oxc-config-v1.1.2) (2026-10-05)


### Continuous Integration

* gracefully stop if version already published ([cc3fbb1](https://github.com/Garcia-Ventures/oxc-config/commit/cc3fbb10bb3c1111f38a8858ac6794fe71820a72))

## [1.1.1](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.1.0...oxc-config-v1.1.1) (2026-10-05)


### Build System

* **deps-dev:** bump oxfmt from 0.68.0 to 0.70.0 ([#9](https://github.com/Garcia-Ventures/oxc-config/issues/9)) ([67fbcbf](https://github.com/Garcia-Ventures/oxc-config/commit/67fbcbfd892c1c33d7267828183045cd8a85e244))
* **deps-dev:** bump oxlint from 1.83.0 to 1.85.0 ([#8](https://github.com/Garcia-Ventures/oxc-config/issues/8)) ([54e4c72](https://github.com/Garcia-Ventures/oxc-config/commit/54e4c7296e6bcd73f823bdcd42995ab412bb4b5f))
* **deps-dev:** bump oxlint-tsgolint from 7.0.2001 to 7.0.2003 ([#7](https://github.com/Garcia-Ventures/oxc-config/issues/7)) ([7408174](https://github.com/Garcia-Ventures/oxc-config/commit/740817454acc160dfcaba03fb40655a46351d2e3))
* **deps:** bump actions/setup-node from 4 to 7 ([#6](https://github.com/Garcia-Ventures/oxc-config/issues/6)) ([a8733ff](https://github.com/Garcia-Ventures/oxc-config/commit/a8733ff679c31032f618a440bae113feb67ada8c))

## [1.1.0](https://github.com/Garcia-Ventures/oxc-config/compare/oxc-config-v1.0.0...oxc-config-v1.1.0) (2026-09-16)


### Features

* **ts:** enable ts 7 and 6 compatibility ([2419dc9](https://github.com/Garcia-Ventures/oxc-config/commit/2419dc96b589600280bfe43302a707536ce363cd))


### Build System

* bump deps ([16aeb41](https://github.com/Garcia-Ventures/oxc-config/commit/16aeb412dad75b26734f59c18f084500e8f4f845))
* **deps-dev:** bump typescript from 6.0.3 to 7.0.2 ([#4](https://github.com/Garcia-Ventures/oxc-config/issues/4)) ([71cae96](https://github.com/Garcia-Ventures/oxc-config/commit/71cae96b61cf4af8ca58ceaa67a347686d5be78f))


### Continuous Integration

* release all conventional commits ([c74bad8](https://github.com/Garcia-Ventures/oxc-config/commit/c74bad84e8eb8dbbcb00eca78260d9f82e7c4171))
* update permissions ([bb6a026](https://github.com/Garcia-Ventures/oxc-config/commit/bb6a026269040207281d18e7b372484c46f4d9e5))
* update token ([d8a1853](https://github.com/Garcia-Ventures/oxc-config/commit/d8a18530fa369cf6a4c9dfa313764eaabd434dd7))

## 1.0.0 (2026-09-08)


### Features

* initialize project structure with Oxc linting/formatting presets and documentation ([01c4711](https://github.com/Garcia-Ventures/oxc-config/commit/01c47115d62d580da09daa81c17560cd66dc20b8))

## Changelog

All notable changes to this project will be documented here via release-please.
