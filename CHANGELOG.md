# Changelog

## [0.25.2](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.25.1...v0.25.2) (2026-12-09)


### Bug Fixes

* **renovate:** apply build versioning to ucs-distroless-nginx ([f95b854](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/f95b854dbee6963b5611c92235a58130ba477134)), closes [univention/dev/internal/team-nubus#1692](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1692)

## [0.25.1](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.25.0...v0.25.1) (2026-11-02)


### Bug Fixes

* **distroless:** set PATH in the image config ([82a77a1](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/82a77a12f91d8c7a7f6b4b344b601ee9b6e5ff51)), closes [univention/dev/internal/team-nubus#1685](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1685)

## [0.25.0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.24.5...v0.25.0) (2026-11-02)


### Features

* **distroless:** add an nginx image ([69af7da](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/69af7da974c2b7516e34e456f11596784fe39940)), closes [univention/dev/internal/team-nubus#1685](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1685)

## [0.24.5](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.24.4...v0.24.5) (2026-10-26)


### Bug Fixes

* **renovate:** apply build versioning to the distroless images ([71954ba](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/71954ba10e2855e8b76d846cc04eed7c1ec0a053)), closes [univention/dev/internal/team-nubus#1684](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1684)

## [0.24.4](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.24.3...v0.24.4) (2026-10-08)


### Bug Fixes

* add UCS metadata labels ([4083915](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/408391545564580044a1a5b1d830a6f6ea4551af)), closes [univention/dev/internal/team-horizon#25](https://git.knut.univention.de/univention/dev/internal/team-horizon/issues/25)

## [0.24.3](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.24.2...v0.24.3) (2026-09-10)


### Bug Fixes

* **ci:** match the schedule's CI_PIPELINE_SOURCE for date-based tags ([12a59d0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/12a59d06e413f1237f9d625c959371eed013b06a)), closes [#0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/issues/0)

## [0.24.2](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.24.1...v0.24.2) (2026-09-10)


### Reverts

* Revert "ci(container-build): use buildkit for container builds" ([76e95ec](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/76e95eceecc759dea9fea8dbc0fb20c56be9ad5d))
* Revert "ci(container-build): use fakechroot debootstrap variant" ([352a1a5](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/352a1a565a9c948bdbaf78fa47ee15435fb98239))
* Revert "ci(test-ucs-base-usage-example): do not push image on test" ([7ae2b56](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/7ae2b56d8280a39f13b3426629d15b001fc4519d))

## [0.24.1](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.24.0...v0.24.1) (2026-09-10)


### Bug Fixes

* **ci:** write date-based tags only from the scheduled build ([4fe3117](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/4fe311786a278d965d15621d718167866323b804)), closes [#0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/issues/0)

## [0.24.0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.23.0...v0.24.0) (2026-09-07)


### Features

* **distroless:** Bazel-built distroless Python base image ([a00a39c](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/a00a39c9af6bc1994b71da4487e59ec556eb9b7c)), closes [#0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/issues/0)


### Bug Fixes

* **distroless:** link every busybox applet in the shell variant ([eb321d2](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/eb321d22356a9efeac188aa261e834cd48074819)), closes [#0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/issues/0)

## [0.23.0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.22.0...v0.23.0) (2026-06-05)


### Features

* add UCS 5.3-0 base image ([fed66b9](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/fed66b92275d9f91fd1f1cbbc4125162d648d3c4)), closes [univention/dev/ucs#3515](https://git.knut.univention.de/univention/dev/ucs/issues/3515)


### Bug Fixes

* remove 530 from the test-ucs-base-usage-example ([86834ec](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/86834ec9c60d285bcec9ab67b0de9eb8d3e89a9f)), closes [univention/dev/ucs#3515](https://git.knut.univention.de/univention/dev/ucs/issues/3515)
* return 0 as errata level if no released errata exists ([ca4a84f](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/ca4a84f49af4e605b252b44f2b698600a9280843)), closes [univention/dev/ucs#3515](https://git.knut.univention.de/univention/dev/ucs/issues/3515)

## [0.22.0](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/compare/v0.21.3...v0.22.0) (2026-05-12)


### Features

* add errata level tracking to UCS base images ([2e4ea66](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/commit/2e4ea66808cfe1218449f50dcda88ce21c65f3c2)), closes [#7](https://git.knut.univention.de/univention/dev/projects/ucs-base-image/issues/7)
