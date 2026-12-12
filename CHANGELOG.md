# Changelog

All notable changes to this project are documented here. It is generated from
[Conventional Commits](https://www.conventionalcommits.org) by
[git-cliff](https://git-cliff.org) — do not edit it by hand.

## [0.6.0](https://github.com/sorinirimies/weatherman/compare/v0.5.7...v0.6.0) — 2026-12-12

### ⚠️ Breaking changes

- **core:** Remove the unused AirQuality and WeatherAlert types ([`942abd8`](https://github.com/sorinirimies/weatherman/commit/942abd83c3c63c1f1d1419302d0a3afebe86a707))

### ✨ Features

- **tui:** Theme with tui-nuances (--theme, t/T to cycle) ([`0d3f88d`](https://github.com/sorinirimies/weatherman/commit/0d3f88d07efc339fd4fbdfbfcf67512af1c93585))

### 🐛 Bug fixes

- **security:** Resolve nightly audit/deny findings (lettre, rusqlite, tokio, chrono ignore) ([`5759705`](https://github.com/sorinirimies/weatherman/commit/5759705bb81de89c4b2b93bf2351027f687f294c))

### ♻️ Refactor

- Drop unused dependencies and the never-filled api_keys; gate on unused dependencies ([`fe57f93`](https://github.com/sorinirimies/weatherman/commit/fe57f93dcad27d5b3697727271b7bde231cdfc3d))
- **core:** Remove the unused AirQuality and WeatherAlert types ([`942abd8`](https://github.com/sorinirimies/weatherman/commit/942abd83c3c63c1f1d1419302d0a3afebe86a707))

### 📦 Dependencies

- Nightly cargo update 2026-12-12 ([`6a3c5df`](https://github.com/sorinirimies/weatherman/commit/6a3c5dfe345b4cd41335805681cc6c17916be3cd))
- Nightly cargo update 2026-12-11 ([`4387bb7`](https://github.com/sorinirimies/weatherman/commit/4387bb7ff729d70164620d812e81bdaa39cb49f9))
- Nightly cargo update 2026-12-10 ([`b05bc4e`](https://github.com/sorinirimies/weatherman/commit/b05bc4e04c47798a4a57ce6ae37855bdfbc26891))
- Nightly cargo update 2026-12-09 ([`dc7fec8`](https://github.com/sorinirimies/weatherman/commit/dc7fec8029bf17b232bbab1e831e48fe564e4f17))
- Nightly cargo update 2026-12-05 ([`3986c4d`](https://github.com/sorinirimies/weatherman/commit/3986c4d525d656cea443d39c1649c4abffa8e07e))
- Nightly cargo update 2026-12-04 ([`d11839e`](https://github.com/sorinirimies/weatherman/commit/d11839e12de310bede77471fb52fa6c0f894e467))
- Nightly cargo update 2026-12-02 ([`85641d6`](https://github.com/sorinirimies/weatherman/commit/85641d6bf29877ed259a7d058f66bb09215b6190))
- Nightly cargo update 2026-12-01 ([`a48cdd3`](https://github.com/sorinirimies/weatherman/commit/a48cdd3cb64df883a21bc88b345471bf4a46ef75))
- Nightly cargo update 2026-11-29 ([`fe9e6a9`](https://github.com/sorinirimies/weatherman/commit/fe9e6a9b3b0567ab1f0ff0d42d033aa98e40f15b))
- Nightly cargo update 2026-11-28 ([`e6f756f`](https://github.com/sorinirimies/weatherman/commit/e6f756f95c25dfc8bca1c135c55afa5b284b6638))
- Nightly cargo update 2026-11-27 ([`70ecb9a`](https://github.com/sorinirimies/weatherman/commit/70ecb9a38660b63eb520779c3f1a091024c60671))
- Nightly cargo update 2026-11-26 ([`d786b60`](https://github.com/sorinirimies/weatherman/commit/d786b601946aeff2edfafcd367c01fe64e69455e))
- Nightly cargo update 2026-11-24 ([`fb4c5cf`](https://github.com/sorinirimies/weatherman/commit/fb4c5cf7e72a032488ce77540b30fe6cad772cd0))
- Nightly cargo update 2026-11-24 ([`1f420c5`](https://github.com/sorinirimies/weatherman/commit/1f420c5d675e832d99e47df4147e81eae86584c1))
- Update cookie/url/rustix for RUSTSEC-2026-0594, -0592, -0486 ([`960b048`](https://github.com/sorinirimies/weatherman/commit/960b048db13768fd4a43f82e4f0cc36b07894277))
- Nightly cargo update 2026-11-18 ([`c97cac8`](https://github.com/sorinirimies/weatherman/commit/c97cac802987ef53a38a4d03a5438477a35ab80e))
- Nightly cargo update 2026-11-17 ([`3e75303`](https://github.com/sorinirimies/weatherman/commit/3e75303c4bad4a09561f5c573bacaeddae318c16))
- Nightly cargo update 2026-11-16 ([`232700a`](https://github.com/sorinirimies/weatherman/commit/232700aeeec627ab2f9701497fff360ff0e630b6))
- Nightly cargo update 2026-11-14 ([`b2e3623`](https://github.com/sorinirimies/weatherman/commit/b2e36230e0137dc1db5976cd435de0202f8f0963))
- Nightly cargo update 2026-11-13 ([`11e078b`](https://github.com/sorinirimies/weatherman/commit/11e078b5e02fb4ccf7acc13bfbd3bc16b3d6ec0a))
- Nightly cargo update 2026-11-12 ([`bd6ee04`](https://github.com/sorinirimies/weatherman/commit/bd6ee0488972016d98ab1ff2c9105686fb755069))
- Nightly cargo update 2026-11-11 ([`da79b5a`](https://github.com/sorinirimies/weatherman/commit/da79b5a91a0105ff07a850ba35e61fe62f704c23))
- Nightly cargo update 2026-11-10 ([`224c14c`](https://github.com/sorinirimies/weatherman/commit/224c14c054e2231d0be25a4be76cb855205782c0))
- Nightly cargo update 2026-11-09 ([`7bf4e02`](https://github.com/sorinirimies/weatherman/commit/7bf4e026e09aaf08e49e305053f28054bce63888))
- Nightly cargo update 2026-11-07 ([`90e1bb8`](https://github.com/sorinirimies/weatherman/commit/90e1bb8eb741ccc7e8cdd0d24a067e7b53edf990))
- Nightly cargo update 2026-11-06 ([`fd23015`](https://github.com/sorinirimies/weatherman/commit/fd2301562667003acc15d514e3e0f27fe0238648))
- Nightly cargo update 2026-11-05 ([`d49a9d5`](https://github.com/sorinirimies/weatherman/commit/d49a9d5a9c3c12dd6666950a4cc147f5939ef0b4))
- Nightly cargo update 2026-11-04 ([`f81401b`](https://github.com/sorinirimies/weatherman/commit/f81401b37f3bc9726d522bf23b0a8c671656b96e))
- Nightly cargo update 2026-11-03 ([`3233625`](https://github.com/sorinirimies/weatherman/commit/3233625a3c776b228d77776f50973211bbb27dd2))
- Nightly cargo update 2026-11-02 ([`da837d9`](https://github.com/sorinirimies/weatherman/commit/da837d92f5ed3f426fbbf95688fe38935d12f80e))
- Nightly cargo update 2026-11-01 ([`2ac2659`](https://github.com/sorinirimies/weatherman/commit/2ac26596ebf5c1615b9765b354b7beb6abcdfa21))
- Nightly cargo update 2026-10-31 ([`37dc096`](https://github.com/sorinirimies/weatherman/commit/37dc096c34b49dce546b91daab323c7c327c69b6))
- Nightly cargo update 2026-10-30 ([`6208a7d`](https://github.com/sorinirimies/weatherman/commit/6208a7d92698bf3a10422a42fe32cf3b9a4893a2))
- Nightly cargo update 2026-10-29 ([`2e84dab`](https://github.com/sorinirimies/weatherman/commit/2e84dab3bd037d98a303aaf6c11583fe5d5ecef8))
- Nightly cargo update 2026-10-28 ([`474e9a5`](https://github.com/sorinirimies/weatherman/commit/474e9a5f61a8b0ebc0858910e6432f2c7bbb4621))
- Nightly cargo update 2026-10-27 ([`66a05c5`](https://github.com/sorinirimies/weatherman/commit/66a05c540e0bfb455c075a70b22f6b8a69670082))
- Bump tui-nuances to 0.1.10 ([`cfab386`](https://github.com/sorinirimies/weatherman/commit/cfab3868dc4fcea199abb94550e32c2f35e1e10f))
- Nightly cargo update 2026-10-26 ([`cda2651`](https://github.com/sorinirimies/weatherman/commit/cda265186622d6d27ca7788c97e6453239cab5f9))
- Nightly cargo update 2026-10-24 ([`734a7b5`](https://github.com/sorinirimies/weatherman/commit/734a7b5ef6c5d379f2ebe36d6c3bed9cfe70d0b4))
- Nightly cargo update 2026-10-23 ([`0e7bec8`](https://github.com/sorinirimies/weatherman/commit/0e7bec8684b12e677330f49541953eaee15c98dd))
- Nightly cargo update 2026-10-22 ([`3048c4c`](https://github.com/sorinirimies/weatherman/commit/3048c4c32a76d3134a76c2fe061f54d0fe0cdb6b))
- Nightly cargo update 2026-10-21 ([`29fda24`](https://github.com/sorinirimies/weatherman/commit/29fda2407298d33afbff4edcf9768f9d2bf8eddd))

### 📦 Build

- Align tooling with the project template ([`cca6d79`](https://github.com/sorinirimies/weatherman/commit/cca6d7985653961f7a7a403a06f94e5e127e3b67))

### 🔄 CI and release

- Fix workflow parity tests for the Codeberg mirror; deps: serde_json 1.0.157 ([`26fad7b`](https://github.com/sorinirimies/weatherman/commit/26fad7bcf15857007e7074b75f7983a402c500cd))
- Skip the Git LFS pre-push check when mirroring to Codeberg ([`82958f4`](https://github.com/sorinirimies/weatherman/commit/82958f49b510a16dd2a8d93d8bb4c71a9142e303))
- Mirror the default branch and tags to Codeberg ([`e50e6b5`](https://github.com/sorinirimies/weatherman/commit/e50e6b5dd5ffb9f3401c27b9e712ee477da56753))
- Run macOS nightly in macos.yml, not on every push ([`944939d`](https://github.com/sorinirimies/weatherman/commit/944939db2a0067733e190f120c45b529e96a871f))
- Move the nightly failure notice into scripts/ci/notify_failure.nu ([`27e35d6`](https://github.com/sorinirimies/weatherman/commit/27e35d62bef6d899a9def2910f3a80cc47cc8ed6))
- Open an issue when the nightly fails; fix header comment ([`9ea8073`](https://github.com/sorinirimies/weatherman/commit/9ea80736afb98251aef13fc6a72216f2abccc5e1))
- **gitea:** Check the MSRV on Gitea too, with the same command as GitHub ([`a106456`](https://github.com/sorinirimies/weatherman/commit/a1064568980aeb749e5dca86cb5df947053cdc56))
- Download archives to a file so curl retries a dropped transfer, instead of piping into tar ([`41481bc`](https://github.com/sorinirimies/weatherman/commit/41481bc056dda5c1871a54209655d12204ea2eb5))
- Bump softprops/action-gh-release from 2 to 3 (#3) ([`e3a8853`](https://github.com/sorinirimies/weatherman/commit/e3a88531b7ec4544897fbc62f96214e94e40715f))
- The Dependabot sweep asks for a rebase on conflicts and keeps going after a failed merge ([`f5bf7eb`](https://github.com/sorinirimies/weatherman/commit/f5bf7eb462df0ddd8731d2ae3f95b8e494142bd5))
- Merge green Dependabot PRs, majors included, with a nightly sweep; nightly commits skip ignored lockfiles ([`21a5471`](https://github.com/sorinirimies/weatherman/commit/21a547115f0d430c2317d28af720bd453a4dd8d5))
- Scan the git history for secrets with gitleaks ([`5d87e2b`](https://github.com/sorinirimies/weatherman/commit/5d87e2bfdc1b6aa907a11fdffc2f5d64213b0054))
- Nightly merges lockfile-only updates; bump + release only when a Cargo.toml requirement changes ([`8628228`](https://github.com/sorinirimies/weatherman/commit/86282287a8aea4384e2672543ec12b66f050ba8c))
- Nightly merges lockfile-only updates; bump + release only when a Cargo.toml requirement changes ([`564851e`](https://github.com/sorinirimies/weatherman/commit/564851e514024beeb0fbea9dc3b03eafff58c153))
- Nightly dependency update merges Cargo.lock only, no version bump or release ([`541a93f`](https://github.com/sorinirimies/weatherman/commit/541a93f281f0a8cd4e1103b397f3ee535ddc4ccc))

### 🔧 Chores

- **deny:** List pin-utils (RUSTSEC-2026-0441) in deny.toml; no upgrade path ([`76cc6a9`](https://github.com/sorinirimies/weatherman/commit/76cc6a9b06f408fb39bf47d539a56ea455f1752a))
- Ignore .codegraph index ([`2130589`](https://github.com/sorinirimies/weatherman/commit/213058905d18c1afa310b49a26f813c002c7e6ca))

## [0.5.7](https://github.com/sorinirimies/weatherman/compare/v0.5.6...v0.5.7) — 2026-10-20

### 📦 Dependencies

- Nightly cargo update 2026-10-20 ([`de582a3`](https://github.com/sorinirimies/weatherman/commit/de582a38da088fef983762d25c368736b808c66f))

## [0.5.6](https://github.com/sorinirimies/weatherman/compare/v0.5.5...v0.5.6) — 2026-10-18

### 📦 Dependencies

- Nightly cargo update 2026-10-18 ([`94082a4`](https://github.com/sorinirimies/weatherman/commit/94082a4a421d667a290ff4f0ee094dfb9d969647))

## [0.5.5](https://github.com/sorinirimies/weatherman/compare/v0.5.4...v0.5.5) — 2026-10-17

### 📦 Dependencies

- Nightly cargo update 2026-10-17 ([`33debc4`](https://github.com/sorinirimies/weatherman/commit/33debc40dc588af17c5e01fe9604b61181c98bc6))

## [0.5.4](https://github.com/sorinirimies/weatherman/compare/v0.5.3...v0.5.4) — 2026-10-16

### 📦 Dependencies

- Nightly cargo update 2026-10-16 ([`279227d`](https://github.com/sorinirimies/weatherman/commit/279227d7986698de2fb10aa996740bfd94aff587))

## [0.5.3](https://github.com/sorinirimies/weatherman/compare/v0.5.2...v0.5.3) — 2026-10-15

### 📦 Dependencies

- Nightly cargo update 2026-10-15 ([`b93819f`](https://github.com/sorinirimies/weatherman/commit/b93819fbd50c1a8e0267d904aeb9dff4e4868a3c))
- Nightly cargo update 2026-10-14 ([`39aa0e8`](https://github.com/sorinirimies/weatherman/commit/39aa0e8be8ef92a04220e53d6094e010cce5c6d3))

### 🔄 CI and release

- Prebuilt Nushell, cargo-deny + cargo-audit security workflow ([`bc82675`](https://github.com/sorinirimies/weatherman/commit/bc82675fb950edf25ef020ff0540e1d645c64526))
- Prebuilt Nushell, cargo-deny + cargo-audit security workflow ([`690dccd`](https://github.com/sorinirimies/weatherman/commit/690dccdbbfd503ea4fe4815302f69c80b9376851))

### 🔧 Chores

- **justfile:** Push/pull current branch instead of hardcoded main ([`b0c10c3`](https://github.com/sorinirimies/weatherman/commit/b0c10c30a1c1b4f130947f6ed7bbb82e3ddd6aac))
- **justfile:** Skip unconfigured remotes in *-all recipes ([`49ef39f`](https://github.com/sorinirimies/weatherman/commit/49ef39fb15f3ac8d4c07ae3c0f3c6e688c12d32b))

## [0.5.2](https://github.com/sorinirimies/weatherman/compare/v0.5.1...v0.5.2) — 2026-10-14

### 📚 Documentation

- Add audit badge ([`1250539`](https://github.com/sorinirimies/weatherman/commit/12505399c0016be099159fc90f312c2532fe4770))
- Add audit badge ([`41b46bf`](https://github.com/sorinirimies/weatherman/commit/41b46bffd609bd3f2b9fd23dd56c54fdaec9c141))

### 📦 Dependencies

- Nightly cargo update 2026-10-14 ([`fc92e13`](https://github.com/sorinirimies/weatherman/commit/fc92e139e4d9ef4480b2243727cc7371ef8ce5e5))
- Nightly cargo update 2026-10-13 ([`2bd6bc8`](https://github.com/sorinirimies/weatherman/commit/2bd6bc849b8399be13a56c06a7840501fcf466a8))

## [0.5.1](https://github.com/sorinirimies/weatherman/compare/v0.5.0...v0.5.1) — 2026-10-13

### 🐛 Bug fixes

- **ci:** Patch h2/rustls, ignore build-only quick-xml advisories, fix cargo upgrade flag; justfile multi-remote ([`1dcc9ec`](https://github.com/sorinirimies/weatherman/commit/1dcc9ecdf4b18048ef489107575b57657229acc9))

### 📚 Documentation

- Normalise historical crate names to weatherman in changelog ([`fe5048e`](https://github.com/sorinirimies/weatherman/commit/fe5048e3ca130f817f40c25cff51388900afab0f))

### 📦 Dependencies

- Nightly cargo update 2026-10-13 ([`548d49f`](https://github.com/sorinirimies/weatherman/commit/548d49f0e4c14de05b57f4761bc0abf5519331cb))
- Upgrade all deps; nightly dep-update workflows for GitHub + Gitea; drop auto-release ([`723d505`](https://github.com/sorinirimies/weatherman/commit/723d50531aa68e2807ca3544fb684899fbfa3feb))

### 🔄 CI and release

- **security:** Add cargo-audit workflow and just audit recipe ([`b8dd4e8`](https://github.com/sorinirimies/weatherman/commit/b8dd4e87f4bcf8be1366405eb02f44e37e421668))
- Add nightly dependency-update + auto-release pipeline ([`ce33ffe`](https://github.com/sorinirimies/weatherman/commit/ce33ffe204e7482b40d18746c3317361b27bcaba))
- Replace hustcer/setup-nu with direct binary install ([`6db906b`](https://github.com/sorinirimies/weatherman/commit/6db906bdcd001eea2e6882d56ad117eaba8b498d))

### 🔧 Chores

- Point repository URLs at renamed github repo (weatherman) ([`0002a5b`](https://github.com/sorinirimies/weatherman/commit/0002a5b78dd3b837ef3c26bf8784470adce59c36))

## [0.5.0](https://github.com/sorinirimies/weatherman/compare/v0.4.2...v0.5.0) — 2026-07-13

### ✨ Features

- **gui:** Expandable day details and saved-locations sidebar ([`1898063`](https://github.com/sorinirimies/weatherman/commit/189806383ab04d6513b834728564ea1a0ef05579))
- **core:** Add DayDetail view-model and persistent AppSettings ([`d851fd9`](https://github.com/sorinirimies/weatherman/commit/d851fd91ad05241b7ca6335dd7e904093fea9fc6))

### 📚 Documentation

- Document GUI day details and saved locations ([`1a802ab`](https://github.com/sorinirimies/weatherman/commit/1a802ab7d4d12f8de2986c743d56fdc927deac5d))

## [0.4.2](https://github.com/sorinirimies/weatherman/compare/v0.4.1...v0.4.2) — 2026-07-10

### 📦 Dependencies

- Update all workspace dependencies ([`575efa8`](https://github.com/sorinirimies/weatherman/commit/575efa8ef14eb0bfb15844239c269f35fc3fed95))

## [0.4.1](https://github.com/sorinirimies/weatherman/compare/v0.4.0...v0.4.1) — 2026-07-10

### 📚 Documentation

- Add crates.io GUI and TUI download badges ([`a211aaa`](https://github.com/sorinirimies/weatherman/commit/a211aaac51be42b67b61673e4091404313adad79))

### 🔄 CI and release

- Pin nushell to 0.111.0 for the script test job ([`2139630`](https://github.com/sorinirimies/weatherman/commit/2139630bdbadd3229f00f419363628da9fe6da03))
- Install nushell via cargo instead of setup-nu action ([`c995098`](https://github.com/sorinirimies/weatherman/commit/c995098b3976bf9812e85b0650c13d826e13553b))

## [0.4.0](https://github.com/sorinirimies/weatherman/compare/v0.3.0...v0.4.0) — 2026-07-10

### ⚠️ Breaking changes

- Rename crates to weatherman / weatherman-tui / weatherman-core ([`b7802af`](https://github.com/sorinirimies/weatherman/commit/b7802afef424ad02ee1b055419665624f33843ba))

### ♻️ Refactor

- Rename crates to weatherman / weatherman-tui / weatherman-core ([`b7802af`](https://github.com/sorinirimies/weatherman/commit/b7802afef424ad02ee1b055419665624f33843ba))
- Centralize weather presentation logic in core; reuse across GUI and TUI ([`3dabde9`](https://github.com/sorinirimies/weatherman/commit/3dabde990ee2f0587a224c2210690167541572fb))

### 📚 Documentation

- Add core library examples and demo GIFs (Git LFS) ([`df31023`](https://github.com/sorinirimies/weatherman/commit/df31023462ad6e5f2225bcdd6f0547f15505fe0f))

### 🧪 Tests

- Add Nushell script test suite ([`ce1057f`](https://github.com/sorinirimies/weatherman/commit/ce1057f316edacfc1e45fcff696e0013d495c947))

## [0.3.0](https://github.com/sorinirimies/weatherman/compare/v0.2.10...v0.3.0) — 2026-07-10

### ⚠️ Breaking changes

- Restructure into a Cargo workspace with a shared weather_man-core library ([`8c32b7b`](https://github.com/sorinirimies/weatherman/commit/8c32b7b351cac32aca16138ec8cb6ee84f288b1e))

### ✨ Features

- Add Iced desktop GUI (weather_man) ([`d70803a`](https://github.com/sorinirimies/weatherman/commit/d70803ae9efe85e29a107a9e5fcc18a553be1b5e))
- Add single-page Ratatui TUI (weather_man-tui) ([`13d2dd6`](https://github.com/sorinirimies/weatherman/commit/13d2dd609a5313b5eeb5b623a190540a608d0efe))
- Restructure into a Cargo workspace with a shared weather_man-core library ([`8c32b7b`](https://github.com/sorinirimies/weatherman/commit/8c32b7b351cac32aca16138ec8cb6ee84f288b1e))

### 🐛 Bug fixes

- **core:** Parse naive Open-Meteo timestamps so hourly forecast populates ([`0d84185`](https://github.com/sorinirimies/weatherman/commit/0d8418545db7ac4721465038fce5ac66bb3d84d3))

### 📚 Documentation

- Refresh CHANGELOG for v0.3.0 ([`ede3678`](https://github.com/sorinirimies/weatherman/commit/ede3678943cb4dc6682e8e11fa430ef6c16cb679))
- Add generated TUI demo GIF ([`e87d61c`](https://github.com/sorinirimies/weatherman/commit/e87d61c14bbd53e6094d214eaa4e1482ef9b9180))
- Update CHANGELOG for v0.3.0 ([`f610ce6`](https://github.com/sorinirimies/weatherman/commit/f610ce6af926d3c464bb815d77bf909fd96b328e))
- Rewrite README for the GUI + TUI + core workspace ([`88482b5`](https://github.com/sorinirimies/weatherman/commit/88482b56ce91612a94f9c6450638eb0c18d17125))

### 📦 Build

- Add justfile and nushell release scripts ([`2ca3070`](https://github.com/sorinirimies/weatherman/commit/2ca3070e3d28577da012288217f2971d9388bd84))

### 🔄 CI and release

- Rework release workflow for the workspace and add CI workflow ([`f4d4c3a`](https://github.com/sorinirimies/weatherman/commit/f4d4c3a48f532e5ca0182a525d3c3d8a900006bf))
- Add git-cliff changelog config and VHS demo tapes ([`c326205`](https://github.com/sorinirimies/weatherman/commit/c32620595cd642c9f3605294cece819e80bd632b))

## [0.0.7](https://github.com/sorinirimies/weatherman/compare/v0.0.6...v0.0.7) — 2025-05-31

### 🔧 Chores

- Update version to 0.0.6 ([`ed364f6`](https://github.com/sorinirimies/weatherman/commit/ed364f6997e06da2009559be515447cad26241af))

## [0.0.5](https://github.com/sorinirimies/weatherman/compare/v0.0.4...v0.0.5) — 2025-05-31

### 🔄 CI and release

- Fix GitHub release token permissions ([`d124ab0`](https://github.com/sorinirimies/weatherman/commit/d124ab07d87044a0ac34570a630320c96e39c80b))

## [0.0.4](https://github.com/sorinirimies/weatherman/compare/v0.0.3...v0.0.4) — 2025-05-31

### 🔄 CI and release

- Simplify CI build and release workflow ([`39b86ba`](https://github.com/sorinirimies/weatherman/commit/39b86ba43990336c384a146580ff3d9f1e1d0ff2))

## [0.0.3](https://github.com/sorinirimies/weatherman/compare/v0.0.2...v0.0.3) — 2025-05-31

### 💄 Style

- Fix formatting issues ([`78f4d1b`](https://github.com/sorinirimies/weatherman/commit/78f4d1bdff4056e4347aee2de2a1012d47e73da7))

## [0.1.4](https://github.com/sorinirimies/weatherman/compare/v0.1.3...v0.1.4) — 2025-05-31

### 💄 Style

- Fix formatting issues ([`69e77c6`](https://github.com/sorinirimies/weatherman/commit/69e77c62ca1d359babcc1d06d86b94f41e9a572e))

## [0.1.3](https://github.com/sorinirimies/weatherman/compare/v0.1.2...v0.1.3) — 2025-05-31

### 🐛 Bug fixes

- Remove unused imports and fix clippy warnings ([`e6b457a`](https://github.com/sorinirimies/weatherman/commit/e6b457a77f8d50c6c6ca4cfbd6eaf4bb96d44b81))

## [0.1.2](https://github.com/sorinirimies/weatherman/compare/v0.1.1...v0.1.2) — 2025-05-31

### 💄 Style

- Format code with cargo fmt ([`b89d2e6`](https://github.com/sorinirimies/weatherman/commit/b89d2e6d3bb60c49cb5e41110a403981e734dd6b))

## [0.1.1](https://github.com/sorinirimies/weatherman/compare/v0.1.0...v0.1.1) — 2025-05-31

### 🐛 Bug fixes

- Handle edge cases in degrees_to_direction function ([`b3b93d1`](https://github.com/sorinirimies/weatherman/commit/b3b93d10d4c431eed6af0d2fe78c788061de6e95))

### 🔄 CI and release

- Update release workflow to run tests before publishing ([`b40fc03`](https://github.com/sorinirimies/weatherman/commit/b40fc03c392e84f839f6ebf3473d38c65b5ff2c3))

## [0.1.0](https://github.com/sorinirimies/weatherman/releases/tag/v0.1.0) — 2025-05-31


