# Changelog

## [4.0.1](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v4.0.0...plugin-heroku-repo-v4.0.1) (2026-12-22)


### Dependencies

* bump semver ([#252](https://github.com/heroku/heroku-repo/issues/252)) ([8ebf196](https://github.com/heroku/heroku-repo/commit/8ebf1964e36607bd2560cdf000755fd4a9e6b845))

## [4.0.0](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.7...plugin-heroku-repo-v4.0.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* drops Node 20 support; tar 8 requires Node >= 22.

### Dependencies

* bump cross-spawn from 7.0.6 to 7.1.2 ([#246](https://github.com/heroku/heroku-repo/issues/246)) ([5147c29](https://github.com/heroku/heroku-repo/commit/5147c29c5db4339061a8bdada0ef9f0d5a616cd3))
* bump fast-xml-parser from 5.12.0 to 5.12.1 ([#249](https://github.com/heroku/heroku-repo/issues/249)) ([1d400df](https://github.com/heroku/heroku-repo/commit/1d400dfadd229c8c9b1696cc7fbc992afcdc3a77))
* bump tar from 7.5.22 to 8.1.5 and require node &gt;= 22 ([#245](https://github.com/heroku/heroku-repo/issues/245)) ([48180ba](https://github.com/heroku/heroku-repo/commit/48180bace9498db2266334e3c7c3fc2b5b1b80d5))
* bump ws from 8.21.3 to 8.23.1 ([#247](https://github.com/heroku/heroku-repo/issues/247)) ([83c5659](https://github.com/heroku/heroku-repo/commit/83c5659022cba73d388c76029547d2f3710ec52d))
* override minimatch and glob to patched majors (security) ([#250](https://github.com/heroku/heroku-repo/issues/250)) ([2b3b467](https://github.com/heroku/heroku-repo/commit/2b3b4676d02ec22b77648cb55cb596dd079a0760))

## [3.0.7](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.6...plugin-heroku-repo-v3.0.7) (2026-11-20)


### Dependencies

* bump @heroku-cli/command from 13.2.5 to 13.2.6 ([#238](https://github.com/heroku/heroku-repo/issues/238)) ([d7119f6](https://github.com/heroku/heroku-repo/commit/d7119f6c08874f3d6c40e73508cb2ed04aeaba2d))

## [3.0.6](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.5...plugin-heroku-repo-v3.0.6) (2026-11-09)


### Dependencies

* bump @heroku-cli/command from 13.2.3 to 13.2.5 ([#233](https://github.com/heroku/heroku-repo/issues/233)) ([a954e58](https://github.com/heroku/heroku-repo/commit/a954e58c2b75e07c826acc35d4c7f0f4829530e2))
* bump @heroku/http-call from 5.6.2 to 5.6.3 ([#234](https://github.com/heroku/heroku-repo/issues/234)) ([a232508](https://github.com/heroku/heroku-repo/commit/a23250836a2eb3bda2cc837e2ec0773b0f23911b))

## [3.0.5](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.4...plugin-heroku-repo-v3.0.5) (2026-10-29)


### Dependencies

* bump @heroku-cli/command from 13.2.0 to 13.2.3 ([#223](https://github.com/heroku/heroku-repo/issues/223)) ([0100e0a](https://github.com/heroku/heroku-repo/commit/0100e0a9cfaf508095e6870ccec8ca33e5271452))
* bump @heroku-cli/notifications from 1.2.9 to 1.2.10 ([#229](https://github.com/heroku/heroku-repo/issues/229)) ([f1a8718](https://github.com/heroku/heroku-repo/commit/f1a87189262799b951658c0004ef5471b398f5f0))
* bump @heroku/http-call from 5.6.0 to 5.6.2 ([#224](https://github.com/heroku/heroku-repo/issues/224)) ([98ecb7e](https://github.com/heroku/heroku-repo/commit/98ecb7eebd5ee31e739f78605d37b82686cba63f))
* bump @oclif/core from 4.11.14 to 4.14.0 ([#228](https://github.com/heroku/heroku-repo/issues/228)) ([59a23fa](https://github.com/heroku/heroku-repo/commit/59a23fac82f1135b8833d708b623e82f51de71b0))

## [3.0.4](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.3...plugin-heroku-repo-v3.0.4) (2026-10-06)


### Bug Fixes

* detect HEAD branch instead of hardcoding main/master in repo:clone ([#220](https://github.com/heroku/heroku-repo/issues/220)) ([89a0fc3](https://github.com/heroku/heroku-repo/commit/89a0fc3b80e9a1d64e2468167f922618b152b64d))

## [3.0.3](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.2...plugin-heroku-repo-v3.0.3) (2026-10-01)


### Bug Fixes

* correct broken source links in generated command docs ([#217](https://github.com/heroku/heroku-repo/issues/217)) ([140aa1c](https://github.com/heroku/heroku-repo/commit/140aa1ca3fffec2a11cf1c7735dd21db2f7ab92e))


### Dependencies

* bump @heroku/heroku-cli-util from 10.10.0 to 10.10.1 ([#214](https://github.com/heroku/heroku-repo/issues/214)) ([d2a3957](https://github.com/heroku/heroku-repo/commit/d2a3957d8ba508f135a7c014d4923eaa70974cae))
* bump brace-expansion ([#218](https://github.com/heroku/heroku-repo/issues/218)) ([f617548](https://github.com/heroku/heroku-repo/commit/f617548433a04c2f48b616de0074aee79e1050e4))
* bump tar and @types/tar ([#187](https://github.com/heroku/heroku-repo/issues/187)) ([eecc394](https://github.com/heroku/heroku-repo/commit/eecc394b53af27246b84dba9dd2b2966c83ed76c))

## [3.0.2](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.1...plugin-heroku-repo-v3.0.2) (2026-09-22)


### Dependencies

* bump @heroku-cli/command from 13.0.0 to 13.2.0 ([#201](https://github.com/heroku/heroku-repo/issues/201)) ([35adb40](https://github.com/heroku/heroku-repo/commit/35adb40b074cc25fae0bb6f1f02cc16ccb0c63b6))
* bump @heroku-cli/notifications from 1.2.7 to 1.2.9 ([#199](https://github.com/heroku/heroku-repo/issues/199)) ([473e05c](https://github.com/heroku/heroku-repo/commit/473e05cc1af889d42249d153226575e2ebd82fe6))
* bump @heroku/heroku-cli-util from 10.8.0 to 10.10.0 ([#209](https://github.com/heroku/heroku-repo/issues/209)) ([08b1aff](https://github.com/heroku/heroku-repo/commit/08b1aff9867a9d32cfb555e974c3a9fb7caf4808))
* bump @heroku/http-call from 5.5.3 to 5.6.0 ([#198](https://github.com/heroku/heroku-repo/issues/198)) ([67c9bf8](https://github.com/heroku/heroku-repo/commit/67c9bf80f88dd2153b38da9319cd2c27752550a0))
* bump @vitest/mocker, @vitest/coverage-v8 and vitest ([#206](https://github.com/heroku/heroku-repo/issues/206)) ([3d3438b](https://github.com/heroku/heroku-repo/commit/3d3438b5e5442763175f96b41ffa2e3da01c711a))

## [3.0.1](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v3.0.0...plugin-heroku-repo-v3.0.1) (2026-08-20)


### Dependencies

* bump postcss from 8.5.16 to 8.5.25 ([#190](https://github.com/heroku/heroku-repo/issues/190)) ([d634843](https://github.com/heroku/heroku-repo/commit/d6348431c262316c8edcb9ccc50d91abcaa9ff84))
* bump tar from 7.5.19 to 7.5.21 ([#189](https://github.com/heroku/heroku-repo/issues/189)) ([92b0076](https://github.com/heroku/heroku-repo/commit/92b00763431355bae453af8d788e0fe1608eba52))

## [3.0.0](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v2.0.2...plugin-heroku-repo-v3.0.0) (2026-07-14)


### ⚠ BREAKING CHANGES

* package is now ESM-only and requires oclif v4.

### Code Refactoring

* migrate to oclif v4, ESM, and vitest ([#179](https://github.com/heroku/heroku-repo/issues/179)) ([252ea81](https://github.com/heroku/heroku-repo/commit/252ea815a5cef63373f5f99800d21d5d67002f41))

## [2.0.2](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v2.0.1...plugin-heroku-repo-v2.0.2) (2026-06-11)


### Dependencies

* bump fast-xml-builder from 1.1.5 to 1.2.0 ([#167](https://github.com/heroku/heroku-repo/issues/167)) ([836bb46](https://github.com/heroku/heroku-repo/commit/836bb46dd23eaf8ed8b46c36eedfe0dc618d8cbf))
* resolve yarn audit vulnerabilities ([#170](https://github.com/heroku/heroku-repo/issues/170)) ([4983799](https://github.com/heroku/heroku-repo/commit/4983799828e2e89a10878c7d5ac4498b76ae53a0))

## [2.0.1](https://github.com/heroku/heroku-repo/compare/plugin-heroku-repo-v2.0.0...plugin-heroku-repo-v2.0.1) (2026-05-04)


### Bug Fixes

* 'repo:gc' doesn't work on Heroku-24 stack (W-17980956) ([#164](https://github.com/heroku/heroku-repo/issues/164)) ([488d5b1](https://github.com/heroku/heroku-repo/commit/488d5b1366a976ba21d9a91fda555365e22b022b))
