# Changelog

## [0.5.4](https://github.com/zackwag/remindersync/compare/v0.5.3...v0.5.4) (2026-12-29)


### Miscellaneous Chores

* **deps:** bump github.com/BRO3886/go-eventkit ([ae33d49](https://github.com/zackwag/remindersync/commit/ae33d49517c1d04df36f001a58960a0ac3158afb))
* **deps:** bump github.com/BRO3886/go-eventkit from 0.18.0 to 0.19.0 in the minor-and-patch group ([#41](https://github.com/zackwag/remindersync/issues/41)) ([ae33d49](https://github.com/zackwag/remindersync/commit/ae33d49517c1d04df36f001a58960a0ac3158afb))

## [0.5.3](https://github.com/zackwag/remindersync/compare/v0.5.2...v0.5.3) (2026-12-22)


### Miscellaneous Chores

* **deps:** bump the minor-and-patch group with 2 updates ([#37](https://github.com/zackwag/remindersync/issues/37)) ([ab95ea6](https://github.com/zackwag/remindersync/commit/ab95ea66c68ce1ad02fb6c948b8486710657ab8b))

## [0.5.2](https://github.com/zackwag/remindersync/compare/v0.5.1...v0.5.2) (2026-12-10)


### Miscellaneous Chores

* **deps:** bump the minor-and-patch group with 2 updates ([#32](https://github.com/zackwag/remindersync/issues/32)) ([ceacd77](https://github.com/zackwag/remindersync/commit/ceacd7766c0390665f3c5c4e84b9f7b335c4fc8e))

## [0.5.1](https://github.com/zackwag/remindersync/compare/v0.5.0...v0.5.1) (2026-11-03)


### Bug Fixes

* keep the daemon running across brew upgrade ([#27](https://github.com/zackwag/remindersync/issues/27)) ([c85c925](https://github.com/zackwag/remindersync/commit/c85c925a3627869053b828ae70b75d180c2cc0c4))

## [0.5.0](https://github.com/zackwag/remindersync/compare/v0.4.0...v0.5.0) (2026-10-29)


### Features

* rotate the daemon's log at 5 MB ([#23](https://github.com/zackwag/remindersync/issues/23)) ([fc93e9a](https://github.com/zackwag/remindersync/commit/fc93e9a217926cdfdfc8402c3834449af99c9f07))


### Bug Fixes

* call the app ReminderSync in permission messages ([#26](https://github.com/zackwag/remindersync/issues/26)) ([a79d4a9](https://github.com/zackwag/remindersync/commit/a79d4a905829fbd3f93ecea43780f2d3b4a7c386))
* name config's file flag -config like the other commands ([#24](https://github.com/zackwag/remindersync/issues/24)) ([242780e](https://github.com/zackwag/remindersync/commit/242780ec40ba5b6e1e90263d9a49a1f4601f3d3d))

## [0.4.0](https://github.com/zackwag/remindersync/compare/v0.3.0...v0.4.0) (2026-10-29)


### Features

* alert when a pair keeps failing ([#16](https://github.com/zackwag/remindersync/issues/16)) ([4fc4a0f](https://github.com/zackwag/remindersync/commit/4fc4a0f2e439ecb884e22d1be2c8f96c44ac1b46))
* give ReminderSync.app an icon ([#20](https://github.com/zackwag/remindersync/issues/20)) ([5fc28f3](https://github.com/zackwag/remindersync/commit/5fc28f34fbd98389202fc2c0bc68063d86eb0a2a))

## [0.3.0](https://github.com/zackwag/remindersync/compare/v0.2.0...v0.3.0) (2026-10-29)


### Features

* ship ReminderSync.app, signed and notarized, through the Homebrew tap ([#17](https://github.com/zackwag/remindersync/issues/17)) ([c50c394](https://github.com/zackwag/remindersync/commit/c50c394b6bc41ac58e33151ccd5ed6605bcac6c6))

## [0.2.0](https://github.com/zackwag/remindersync/compare/v0.1.0...v0.2.0) (2026-10-29)


### Features

* hold reminders back until they're due soon ([#15](https://github.com/zackwag/remindersync/issues/15)) ([4c7bfa6](https://github.com/zackwag/remindersync/commit/4c7bfa6304c983b19baef7021a021929e9594e46))
* sync Reminders lists to Skylight chores ([#13](https://github.com/zackwag/remindersync/issues/13)) ([313b1bf](https://github.com/zackwag/remindersync/commit/313b1bf0b86bbb7bcb9acf1e08ae7edf6d5a20df))

## 0.1.0 (2026-10-28)


### Features

* add config file and interactive pair setup ([#10](https://github.com/zackwag/remindersync/issues/10)) ([b2428df](https://github.com/zackwag/remindersync/commit/b2428dfce8c926a1eba05902c58481a4cee30729))
* add daemon, install and uninstall commands ([#12](https://github.com/zackwag/remindersync/issues/12)) ([e19a0ca](https://github.com/zackwag/remindersync/commit/e19a0ca156e3d9a99e1161bc02e247657bb4749f))
* add Reminders and Skylight stores ([#9](https://github.com/zackwag/remindersync/issues/9)) ([36ad7ee](https://github.com/zackwag/remindersync/commit/36ad7ee77caa03a5dc9fcbf3120b952418674d91))
* add reminders lists and items commands ([#5](https://github.com/zackwag/remindersync/issues/5)) ([4ede183](https://github.com/zackwag/remindersync/commit/4ede183c2a6b5fcae8ae3be038c17d4920957aa6))
* add Skylight API client with OAuth login ([#1](https://github.com/zackwag/remindersync/issues/1)) ([3335b89](https://github.com/zackwag/remindersync/commit/3335b89d8b7e1254c49f69439a8b1a3ee416fa9b))
* add sync and status commands ([#11](https://github.com/zackwag/remindersync/issues/11)) ([8a388a7](https://github.com/zackwag/remindersync/commit/8a388a775c73582abe722f82e04cff5d998a18c9))
* **engine:** add sync engine with in-memory tests ([#7](https://github.com/zackwag/remindersync/issues/7)) ([98b04ce](https://github.com/zackwag/remindersync/commit/98b04ce32cf92a98359ef25805aec0d6a21e1c14))
* **state:** add SQLite state store ([#8](https://github.com/zackwag/remindersync/issues/8)) ([0779819](https://github.com/zackwag/remindersync/commit/0779819627e5a4e3fae52dafe143d4bfeb3c29c1))


### Miscellaneous Chores

* reset release-please version to 0.0.0 ([#2](https://github.com/zackwag/remindersync/issues/2)) ([91567b6](https://github.com/zackwag/remindersync/commit/91567b66074e1936893795cf9a946bbd5cde8b47))
* start releases at 0.1.0 and let release-please create the changelog ([#4](https://github.com/zackwag/remindersync/issues/4)) ([e3c34e8](https://github.com/zackwag/remindersync/commit/e3c34e8c0d16a7ae7f711131d924af992d2d832f))
