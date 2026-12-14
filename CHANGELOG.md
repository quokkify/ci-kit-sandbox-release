# Changelog

## [0.4.1](https://github.com/quokkify/ci-kit-sandbox-release/compare/v0.4.0...v0.4.1) (2026-12-14)

<!-- project-toolkit:release-notes v2 source=86e005eb142780c0050b84eb9832a7a865d44af0 -->
**At a glance:** 1 fixed

### 🐛 Fixed

- **ci:** call the reusable echo workflow

## [0.4.0](https://github.com/quokkify/ci-kit-sandbox-release/compare/v0.3.0...v0.4.0) (2026-12-14)

<!-- project-toolkit:release-notes v2 source=c48243a5da96b2bf207790010458738056c75f7c -->
**At a glance:** 1 new · 1 internal

### ✨ New

- **ci:** add a reusable echo workflow — Adds a reusable workflow that prints one line. It is the fixture of rehearsal scenario 10. ([#22](https://github.com/quokkify/ci-kit-sandbox-release/pull/22))

<details><summary>Internal changes (1 PR)</summary>

**Maintenance**

- **ci-kit:** update the template to v4.5.2 ([#21](https://github.com/quokkify/ci-kit-sandbox-release/pull/21))

</details>

## [0.3.0](https://github.com/quokkify/ci-kit-sandbox-release/compare/v0.2.2...v0.3.0) (2026-12-14)

<!-- project-toolkit:release-notes v2 source=cb2370f4c320307ba05db3a923bd993a70f07cca -->
**At a glance:** 1 new · 1 internal

### ✨ New

- **sandbox:** extend the first feature and drop the orphaned caller — The first feature file gains a second line, and the caller workflow that the last back-merge left without its reusable workflow is removed, so `dev` validates again. ([#16](https://github.com/quokkify/ci-kit-sandbox-release/pull/16))

<details><summary>Internal changes (1 PR)</summary>

**Maintenance**

- **sandbox:** remove the reusable echo workflow ([#13](https://github.com/quokkify/ci-kit-sandbox-release/pull/13))

</details>

## [0.2.2](https://github.com/quokkify/ci-kit-sandbox-release/compare/v0.2.1...v0.2.2) (2026-12-14)

<!-- project-toolkit:release-notes v2 source=2dbdf9e5045dc762f25fc03e50e44cf0c40d2d0e -->
**At a glance:** 1 fixed

### 🐛 Fixed

- **sandbox:** correct the first feature on main

## [0.2.1](https://github.com/quokkify/ci-kit-sandbox-release/compare/v0.2.0...v0.2.1) (2026-12-14)

<!-- project-toolkit:release-notes v2 source=a9a19ee11a21b2e3eab9c571c190766edb5d6179 -->
**At a glance:** 1 fixed

### 🐛 Fixed

- **ci:** call the reusable echo workflow

## [0.2.0](https://github.com/quokkify/ci-kit-sandbox-release/compare/v0.1.0...v0.2.0) (2026-12-14)

<!-- project-toolkit:release-notes v2 source=fd74d9593796c3c972cf8d4129430c48d51f0191 -->
**At a glance:** 1 new · 1 fixed

### ✨ New

- **sandbox:** add the second feature file — The sandbox now ships a second feature file, used to rehearse a release that runs through the release App. ([#7](https://github.com/quokkify/ci-kit-sandbox-release/pull/7))

### 🐛 Fixed

- **sandbox:** add the reusable echo workflow — The sandbox gains a reusable echo workflow, added as a fix before the release to rehearse a cherry-pick onto the release branch. ([#9](https://github.com/quokkify/ci-kit-sandbox-release/pull/9))

## 0.1.0 (2026-12-11)

<!-- project-toolkit:release-notes v2 source=c6ea3ac7f574f4e6fe719eaca9c7287da2fd76a5 -->
**At a glance:** 1 new · 1 other · 1 internal

### ✨ New

- **sandbox:** add the first feature file — The sandbox now ships a first feature file, so the rehearsal has something to release. ([#2](https://github.com/quokkify/ci-kit-sandbox-release/pull/2))

### 📝 Other changes

- Initial commit

<details><summary>Internal changes (1 PR)</summary>

**Maintenance**

- **ci-kit:** add the core and release modules at v4.5.1 ([#1](https://github.com/quokkify/ci-kit-sandbox-release/pull/1))

</details>
