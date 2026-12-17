# Changelog

All notable changes to this project are documented here. This file is maintained
automatically by [semantic-release](https://github.com/semantic-release/semantic-release)
on every release to `main`.

## [1.11.1](https://github.com/bauer-group/CS-BackupHelper/compare/v1.11.0...v1.11.1) (2026-12-17)

### 🔧 Maintenance

* **deps:** update base image python-alpine [skip ci] ([361e9e1](https://github.com/bauer-group/CS-BackupHelper/commit/361e9e1c6e17cb5aa416599ae004fe992be0c3dc))

## [1.11.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.11...v1.11.0) (2026-12-15)

### 🚀 Features

* **deps:** updated postgres client to 19 ([#26](https://github.com/bauer-group/CS-BackupHelper/issues/26)) ([1336b9d](https://github.com/bauer-group/CS-BackupHelper/commit/1336b9dc6684057c6f73938ec41c18402a194bd3))

## [1.10.11](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.10...v1.10.11) (2026-12-13)

### 🔧 Maintenance

* **deps:** update base image python-alpine [skip ci] ([ac9244d](https://github.com/bauer-group/CS-BackupHelper/commit/ac9244df43cd3abd3e4515f82648a481751b2858))

## [1.10.10](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.9...v1.10.10) (2026-12-09)

### 🔧 Maintenance

* **deps:** bump mysql from 26.7 to 26.10 ([d676046](https://github.com/bauer-group/CS-BackupHelper/commit/d6760460bd9a3c1cd7ab2d476e451fcba0af7a3f))
* **deps:** update base image python-alpine [skip ci] ([37976ab](https://github.com/bauer-group/CS-BackupHelper/commit/37976ab2bff6d6a78f7ce61bc304ae4a87dc6eb5))

## [1.10.9](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.8...v1.10.9) (2026-11-10)

### 🐛 Bug Fixes

* **docker:** bump python from 3.14-alpine to 3.15-alpine ([#25](https://github.com/bauer-group/CS-BackupHelper/issues/25)) ([4002d90](https://github.com/bauer-group/CS-BackupHelper/commit/4002d909e52718924b9901978b8676c0e633fbf9))

## [1.10.8](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.7...v1.10.8) (2026-11-09)

### 🐛 Bug Fixes

* **e2e:** silenced compose progress output in captured runs ([f9562ba](https://github.com/bauer-group/CS-BackupHelper/commit/f9562badf4b302ff0e4ff6176faca2129bf0fa3b))

### 🔧 Maintenance

* **deps:** update base image python-alpine [skip ci] ([f3f136d](https://github.com/bauer-group/CS-BackupHelper/commit/f3f136da536d6d80cf2e68fa8b576364b07986dd))

## [1.10.7](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.6...v1.10.7) (2026-10-27)

### 🔧 Maintenance

* **deps:** update base image python-alpine [skip ci] ([48fbdc2](https://github.com/bauer-group/CS-BackupHelper/commit/48fbdc282d5062b56c1dd72a88e16be53a4524fb))

## [1.10.6](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.5...v1.10.6) (2026-10-22)

### 🔧 Maintenance

* **deps:** update base image python-alpine [skip ci] ([7f56908](https://github.com/bauer-group/CS-BackupHelper/commit/7f56908316469875584cefdb0cd03589f57ea55a))

## [1.10.5](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.4...v1.10.5) (2026-10-21)

### 🐛 Bug Fixes

* **docker:** updated pip to 26.2.2 for the vendored certifi fix ([6cdb91e](https://github.com/bauer-group/CS-BackupHelper/commit/6cdb91ef755e4e74fe979744cbed6ac4f741e3e0))

## [1.10.4](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.3...v1.10.4) (2026-10-14)

### 🐛 Bug Fixes

* **sources:** restored postgres dumps into PostgreSQL 16 and older ([9ba67b4](https://github.com/bauer-group/CS-BackupHelper/commit/9ba67b473a5a8c3666c663babe722d256ff4cecf))
* **sources:** restored postgres dumps over routines added after them ([65dead3](https://github.com/bauer-group/CS-BackupHelper/commit/65dead35f824102b940f55454c49c04dedb4857d))

## [1.10.3](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.2...v1.10.3) (2026-10-14)

### 🐛 Bug Fixes

* **sources:** kept partitioned_tables_to_replace for its consumers ([34ebd86](https://github.com/bauer-group/CS-BackupHelper/commit/34ebd86df61bfa929077bd66b67076b21de6de73))

## [1.10.2](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.1...v1.10.2) (2026-10-14)

### 🐛 Bug Fixes

* **sources:** restored postgres dumps over a schema migrated after them ([7ce29da](https://github.com/bauer-group/CS-BackupHelper/commit/7ce29da10d45bf4b95eebba4562ed51885d7710b))

## [1.10.1](https://github.com/bauer-group/CS-BackupHelper/compare/v1.10.0...v1.10.1) (2026-10-09)

### 🐛 Bug Fixes

* **encryption:** encrypted to imported gpg keys without ownertrust ([9322e5a](https://github.com/bauer-group/CS-BackupHelper/commit/9322e5ac59116cd34c4abe67d9a3a07ab0c00fa6))
* **encryption:** restored age snapshots with an identity file ([954a9c9](https://github.com/bauer-group/CS-BackupHelper/commit/954a9c947064c35049a77d6b1a4d727730b61b0c))
* **encryption:** surfaced the tool's error output in failures ([e07c6b1](https://github.com/bauer-group/CS-BackupHelper/commit/e07c6b16d80ff3ba1d2806998a59ff19ed7646bd))
* **notify:** bounded HTTP alert deliveries by a timeout ([fdf3276](https://github.com/bauer-group/CS-BackupHelper/commit/fdf32766f01ca7d47f0692eb801721bd40d0e696))
* **runner:** kept the decrypt helper callable without a job ([1d0ea43](https://github.com/bauer-group/CS-BackupHelper/commit/1d0ea43dafc57baae8247ea73ba11c56739b2686))
* **runner:** logged why a source component failed ([a6d4a7b](https://github.com/bauer-group/CS-BackupHelper/commit/a6d4a7b8108f6e58ba9355722b4bc5667b33443e))
* **runner:** reported the run's duration in alerts ([0233252](https://github.com/bauer-group/CS-BackupHelper/commit/0233252582cf9628ce41a6a0a509042616940dee))

### 💄 UI/UX Improvements

* **notify:** put the nosec marker back on the urlopen call ([8637551](https://github.com/bauer-group/CS-BackupHelper/commit/863755196fd773ef9070db940daaae86087c45b2))

### 🔧 Maintenance

* **ci:** bump actions/setup-python from 6 to 7 ([1fb87cf](https://github.com/bauer-group/CS-BackupHelper/commit/1fb87cf2eb23593a2ffaf52baeed8cd00bb4f8fb))
* **deps:** bump mariadb from 11 to 13 ([12dfefd](https://github.com/bauer-group/CS-BackupHelper/commit/12dfefdad28f36207ab9ce7832b00819bc7d525e))
* **deps:** bump mysql from 8.0 to 26.7 ([2cdf28a](https://github.com/bauer-group/CS-BackupHelper/commit/2cdf28a9c78298a6ed5c4dd7c85032ff934eb7b3))

## [1.10.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.9.0...v1.10.0) (2026-10-09)

### 🚀 Features

* **healthcheck:** judged every job on its own with its own max age ([5861dce](https://github.com/bauer-group/CS-BackupHelper/commit/5861dce8d99e82f9013f19625be099c5dabafd3e))

### 🐛 Bug Fixes

* **config:** restored 1.7.7 handling of quoted and null overrides ([b2f640c](https://github.com/bauer-group/CS-BackupHelper/commit/b2f640cffc15aa629795eca54ef7f87567d7eab2))
* **config:** typed discrete env overrides by their target field ([b0bf3e6](https://github.com/bauer-group/CS-BackupHelper/commit/b0bf3e614dd36ee847b3e97b448221e76f45e32c))
* **healthcheck:** kept config error details out of the health log ([757e6b1](https://github.com/bauer-group/CS-BackupHelper/commit/757e6b1e6d95958cb2042927ea6d68d70eba0a3e))
* **retention:** pruned only each job's own snapshots ([f07918f](https://github.com/bauer-group/CS-BackupHelper/commit/f07918f131528f907552d239f9084ccff18194a6))
* **runner:** named the job in snapshot ids of multi-job configs ([75e0835](https://github.com/bauer-group/CS-BackupHelper/commit/75e08350474648169f2e80ce5809fe77bf99492d))

## [1.9.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.8.0...v1.9.0) (2026-10-09)

### 🚀 Features

* **s3:** added TLS verification settings for s3 endpoints ([ed06a3d](https://github.com/bauer-group/CS-BackupHelper/commit/ed06a3de867148af46aedd3478b67feab128cf8f))
* **sources:** added an opt-in to keep postgres privileges ([ad65bd9](https://github.com/bauer-group/CS-BackupHelper/commit/ad65bd963fb012eea776ce3e9c072c834e4ba1e3))

### 🐛 Bug Fixes

* **sources:** dumped mysql 26+ routines in a second pass ([182dd13](https://github.com/bauer-group/CS-BackupHelper/commit/182dd13a47c43fc146f23ab47feef3edf5befcf2))
* **sources:** failed the MySQL 26+ dump on unreadable routines ([ec6f227](https://github.com/bauer-group/CS-BackupHelper/commit/ec6f227a61ca1436bf3aa6573698897a6b906617))
* **sources:** kept s3 objects whose tags cannot be read ([ef734f4](https://github.com/bauer-group/CS-BackupHelper/commit/ef734f4e40969c510ca062bf11d89e386caeb589))
* **sources:** kept the MySQL 26+ routines pass free of table locks ([775c1c1](https://github.com/bauer-group/CS-BackupHelper/commit/775c1c1596d9ce046892e153effe7208938ca57a))
* **sources:** preserved content headers of mirrored s3 objects ([c3b21ce](https://github.com/bauer-group/CS-BackupHelper/commit/c3b21cee7d3ee82541c1fc1baf0fef189a408a67))
* **sources:** restored postgres dumps over partitioned tables ([d523b26](https://github.com/bauer-group/CS-BackupHelper/commit/d523b26fc7be15214db9096023415ed706f2dbd1))
* **sources:** shipped the client authentication plugins ([522ccb2](https://github.com/bauer-group/CS-BackupHelper/commit/522ccb22e36e9f2bfc66307cfb2917fd4c3c8802))
* **sources:** url-encoded s3 object tags on restore ([10c99d7](https://github.com/bauer-group/CS-BackupHelper/commit/10c99d7402c3b075ea07659ce0ba7662c8f7d151))

## [1.8.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.7...v1.8.0) (2026-10-09)

### 🚀 Features

* **notify:** added implicit TLS (SMTPS) to the email channel ([7ecdfd5](https://github.com/bauer-group/CS-BackupHelper/commit/7ecdfd5a97b21c0db5c3a9decf0491c603ffb145))

### 🐛 Bug Fixes

* **notify:** bounded the SMTP session of the email channel by a timeout ([f1aa554](https://github.com/bauer-group/CS-BackupHelper/commit/f1aa5542406e4c26c4bef572227a55ba329d1cf3))
* **notify:** showed duration, size and error line breaks in HTML mails ([8e2f846](https://github.com/bauer-group/CS-BackupHelper/commit/8e2f846e30fe69b9cb1c20415249cc7d6005909d))

## [1.7.7](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.6...v1.7.7) (2026-10-08)

### 🐛 Bug Fixes

* **healthcheck:** stopped reporting failed or missing backups as healthy ([f2d52db](https://github.com/bauer-group/CS-BackupHelper/commit/f2d52db253099d72326d9a1f537b64000458539e))
* **runner:** reported a run with a failed component as error ([a528150](https://github.com/bauer-group/CS-BackupHelper/commit/a528150300f7dff4cafe0e6715f1feb925ec1ffe))

## [1.7.6](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.5...v1.7.6) (2026-10-08)

### 🐛 Bug Fixes

* **notify:** escaped run data in the HTML part of alert emails ([7e9597a](https://github.com/bauer-group/CS-BackupHelper/commit/7e9597a30475f0b8fd8652576eae4b800e998baa))

## [1.7.5](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.4...v1.7.5) (2026-10-06)

### 🐛 Bug Fixes

* **config:** kept secret values out of validation error texts ([51696ca](https://github.com/bauer-group/CS-BackupHelper/commit/51696ca6c20109d894f7cbf84ce12f374a1c5750))
* **logging:** redacted secret_key and other credential keys ([6d123a4](https://github.com/bauer-group/CS-BackupHelper/commit/6d123a4384284f188a953c6575395ee7437b3dbd))
* **notify:** dropped empty email recipients instead of sending to them ([f7249d2](https://github.com/bauer-group/CS-BackupHelper/commit/f7249d2bcf0eff262014572dcced2f8b2a44d90f))
* **restore:** failed fast on an --only name that cannot be restored ([6506bc9](https://github.com/bauer-group/CS-BackupHelper/commit/6506bc978baebb4651ff6cd8c8eda98519782c80))
* **runner:** degraded a failing destination instead of aborting the run ([d1d5072](https://github.com/bauer-group/CS-BackupHelper/commit/d1d5072dbd197c76ac81ac82c3c889d0f5a4e608))
* **runner:** kept the local copy unless an off-site upload succeeded ([1268224](https://github.com/bauer-group/CS-BackupHelper/commit/1268224bef392653da8295f6a8076c2008d8fd8c))
* **runner:** recorded a raising source as an errored manifest component ([85da3d7](https://github.com/bauer-group/CS-BackupHelper/commit/85da3d76eecc53d77e56104fc3fc881d11fd314a))
* **runner:** sent an error alert when a run aborts ([9ffe3d9](https://github.com/bauer-group/CS-BackupHelper/commit/9ffe3d948c32ad0a985b2e53dd14d74fc0bb8de6))
* **runner:** warned loudly when encryption fails and the snapshot ships unencrypted ([a377c11](https://github.com/bauer-group/CS-BackupHelper/commit/a377c1106b7cb41a2e03b863590204f727522a66))
* **sources:** backed up the readable part of a filesystem source and reported the rest ([eea5a73](https://github.com/bauer-group/CS-BackupHelper/commit/eea5a73e6c37524b8559d89f787c34aa3b9be123))
* **sources:** failed a filesystem source on an unreadable directory ([4e3c238](https://github.com/bauer-group/CS-BackupHelper/commit/4e3c2382c0dff9bac6f746f15ea2f3696c3ddaa2))
* **sources:** kept readable subdirs when one subdirs root is unreadable ([f21122b](https://github.com/bauer-group/CS-BackupHelper/commit/f21122b72e0e9a96d799c7750ec37c6ad86c8c85))

## [1.7.4](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.3...v1.7.4) (2026-10-02)

### 🔧 Maintenance

* **ci:** removed issue AI summary workflow ([a6839c2](https://github.com/bauer-group/CS-BackupHelper/commit/a6839c2aac248e7b53999cd50508c92944dbcc5b)), references [bauer-group/automation-templates#105](https://github.com/bauer-group/automation-templates/issues/105)
* **deps:** update base image python-alpine ([3523711](https://github.com/bauer-group/CS-BackupHelper/commit/352371125cf7675f6e666ee65008d1afcced4832))

## [1.7.3](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.2...v1.7.3) (2026-09-18)

### 🔧 Maintenance

* **deps:** update base image python-alpine ([5966745](https://github.com/bauer-group/CS-BackupHelper/commit/5966745c72a7b8722cba27f1bf5c2089269f043b))

## [1.7.2](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.1...v1.7.2) (2026-09-01)

## [1.7.1](https://github.com/bauer-group/CS-BackupHelper/compare/v1.7.0...v1.7.1) (2026-08-06)

### 🐛 Bug Fixes

* **ci:** added the missing permissions block ([f7bfce2](https://github.com/bauer-group/CS-BackupHelper/commit/f7bfce2ba1141e8f4a567fc52bfdc57c59183d91))

## [1.7.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.6.0...v1.7.0) (2026-07-08)

### 🚀 Features

* **postgres:** added exclude_table_data (dump structure, drop rows) ([4d1fc21](https://github.com/bauer-group/CS-BackupHelper/commit/4d1fc21b336849307a243d894df7c068a9106e99))

## [1.6.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.5.4...v1.6.0) (2026-07-08)

### 🚀 Features

* **hooks:** auto-discovered lifecycle hooks via the backuphelper.hooks group ([4dc9986](https://github.com/bauer-group/CS-BackupHelper/commit/4dc9986bd5a750fe1fa0ac68aa887e2f032d21a6))

### 🐛 Bug Fixes

* **cli:** redacted config output by default (--show-secrets to reveal) ([0fd917c](https://github.com/bauer-group/CS-BackupHelper/commit/0fd917c023a6e44d02c46508db7163e5e93671a4))
* **s3:** verified object size after a single-part put ([ade7186](https://github.com/bauer-group/CS-BackupHelper/commit/ade7186b67b8736ff9f11720695ef5e3499b45fd))

## [1.5.4](https://github.com/bauer-group/CS-BackupHelper/compare/v1.5.3...v1.5.4) (2026-07-08)

### 🐛 Bug Fixes

* **filesystem:** accepted a CSV string for subdirs / exclude ([775f4e9](https://github.com/bauer-group/CS-BackupHelper/commit/775f4e95ebf5cfc160c3cf0b2ad1eb8c9a4521e7))

## [1.5.3](https://github.com/bauer-group/CS-BackupHelper/compare/v1.5.2...v1.5.3) (2026-07-08)

### 🐛 Bug Fixes

* **s3:** streamed snapshot download to disk to avoid OOM ([9e27827](https://github.com/bauer-group/CS-BackupHelper/commit/9e27827e56b038a2372ed8c735448ff7a6664aae))
* **scheduler:** drained the running job on SIGTERM/SIGINT ([3697335](https://github.com/bauer-group/CS-BackupHelper/commit/3697335cf963256aed101210461a15af5468aefd))

## [1.5.2](https://github.com/bauer-group/CS-BackupHelper/compare/v1.5.1...v1.5.2) (2026-07-08)

### 🐛 Bug Fixes

* **runner:** matched restore components to sources by the source's own name ([b4b0219](https://github.com/bauer-group/CS-BackupHelper/commit/b4b02198a195c8bb312afffe8a767d19031e035f))

## [1.5.1](https://github.com/bauer-group/CS-BackupHelper/compare/v1.5.0...v1.5.1) (2026-07-08)

### 🐛 Bug Fixes

* **postgres:** failed loudly on a plain-SQL restore error ([3c09d06](https://github.com/bauer-group/CS-BackupHelper/commit/3c09d06fe06fbf9b136c23e7f870ad5c6a9abbf0))

## [1.5.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.4.0...v1.5.0) (2026-07-08)

### 🚀 Features

* **runner:** added a generic per-source enabled toggle ([4f37809](https://github.com/bauer-group/CS-BackupHelper/commit/4f378095ae0bad0be612fb11302b0a4aca4571d6))

## [1.4.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.3.0...v1.4.0) (2026-07-08)

### 🚀 Features

* **cli:** added a plugin command-injection extension point ([79c1857](https://github.com/bauer-group/CS-BackupHelper/commit/79c18570aca7a0d5d9756f4c8c1b3b74e8fc97f8))

## [1.3.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.2.0...v1.3.0) (2026-07-08)

### 🚀 Features

* **runner:** restored off-site S3 fetch + sha256 gate on restore ([e7c0691](https://github.com/bauer-group/CS-BackupHelper/commit/e7c0691a2e537416982e2d4d221dfc5fc59f791e))

## [1.2.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.1.0...v1.2.0) (2026-07-08)

### 🚀 Features

* **runner:** skipped an s3 source with no bucket (opt-in object storage) ([13c0767](https://github.com/bauer-group/CS-BackupHelper/commit/13c0767f05c64ddf4d989af0b18e0cfd995320af))

## [1.1.0](https://github.com/bauer-group/CS-BackupHelper/compare/v1.0.2...v1.1.0) (2026-07-07)

### 🚀 Features

* **config:** accepted a comma-separated string for notification channels ([8a3970e](https://github.com/bauer-group/CS-BackupHelper/commit/8a3970e91db07ff045dbc34fde168a344e34dcd9))

## [1.0.2](https://github.com/bauer-group/CS-BackupHelper/compare/v1.0.1...v1.0.2) (2026-07-07)

### 🐛 Bug Fixes

* **runner:** skipped an S3 destination with no bucket (local-only fallback) ([9954d40](https://github.com/bauer-group/CS-BackupHelper/commit/9954d4054975f069eb99afbe9b52d97e8d559ad8))

## [1.0.1](https://github.com/bauer-group/CS-BackupHelper/compare/v1.0.0...v1.0.1) (2026-07-07)

## 1.0.0 (2026-07-07)

### 🚀 Features

* central reusable backup engine (BackupHelper v1) ([87ed4b3](https://github.com/bauer-group/CS-BackupHelper/commit/87ed4b36365c255b2483480d121a18c95f2fa034))
