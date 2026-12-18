# Changelog

## [1.0.8](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.7...v1.0.8) (2026-12-18)


### Bug Fixes

* **deps:** bump go-spaceship-sdk to 0.2.4, golang.org/x/net to 0.64.0 and Go toolchain to 1.26.12 ([#166](https://github.com/namecheap/terraform-provider-spaceship/issues/166)) ([5afb818](https://github.com/namecheap/terraform-provider-spaceship/commit/5afb818e3468a9c683fdffcbcc74445bd6e8749f))

## [1.0.7](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.6...v1.0.7) (2026-11-20)


### Bug Fixes

* **provider:** stop SPACESHIP_BASE_URL from redirecting API credentials ([#155](https://github.com/namecheap/terraform-provider-spaceship/issues/155)) ([6ff2922](https://github.com/namecheap/terraform-provider-spaceship/commit/6ff29224509fdc82b1f22a15076478c2e54398b6))

## [1.0.6](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.5...v1.0.6) (2026-11-12)


### Bug Fixes

* **deps:** bump golang.org/x/sync from 0.24.0 to 0.25.0 in the go-deps group ([#157](https://github.com/namecheap/terraform-provider-spaceship/issues/157)) ([fdf323c](https://github.com/namecheap/terraform-provider-spaceship/commit/fdf323c13b9ed61170e59e897535016a9bd98b31))

## [1.0.5](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.4...v1.0.5) (2026-10-22)


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.10 ([#152](https://github.com/namecheap/terraform-provider-spaceship/issues/152)) ([7407994](https://github.com/namecheap/terraform-provider-spaceship/commit/7407994f773492f6f66dd0361c4d6bb614df4c91))

## [1.0.4](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.3...v1.0.4) (2026-10-19)


### Bug Fixes

* **deps:** bump golang.org/x/sync from 0.23.0 to 0.24.0 in the go-deps group ([#144](https://github.com/namecheap/terraform-provider-spaceship/issues/144)) ([d053d83](https://github.com/namecheap/terraform-provider-spaceship/commit/d053d8334e02ca73bd8df86b2851fb7d9912f6ae))
* **domain:** accept nameserver hosts that are not yet known ([#148](https://github.com/namecheap/terraform-provider-spaceship/issues/148)) ([cd2cc0c](https://github.com/namecheap/terraform-provider-spaceship/commit/cd2cc0c456208c17da26e775b4147de7535321ff))
* **provider:** reject unknown credentials instead of using env vars ([#149](https://github.com/namecheap/terraform-provider-spaceship/issues/149)) ([9fd0434](https://github.com/namecheap/terraform-provider-spaceship/commit/9fd043436b528feeeaafc7c5d484ebaef75c0290))
* **records:** accept unknown values for required record fields ([#147](https://github.com/namecheap/terraform-provider-spaceship/issues/147)) ([3819d27](https://github.com/namecheap/terraform-provider-spaceship/commit/3819d27b809189c7b00510331c0a219d7983a65c))

## [1.0.3](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.2...v1.0.3) (2026-10-12)


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.9 and golang.org/x/net to v0.60.0 ([#142](https://github.com/namecheap/terraform-provider-spaceship/issues/142)) ([9e052cf](https://github.com/namecheap/terraform-provider-spaceship/commit/9e052cf5f4a9480c254df0866b6155456618a28d))

## [1.0.2](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.1...v1.0.2) (2026-09-09)


### Bug Fixes

* bump Go toolchain and vulnerable deps, let auto_renew writes propagate ([#137](https://github.com/namecheap/terraform-provider-spaceship/issues/137)) ([8732dcf](https://github.com/namecheap/terraform-provider-spaceship/commit/8732dcf478d13b062352de13bc19986882cd2a31))

## [1.0.1](https://github.com/namecheap/terraform-provider-spaceship/compare/v1.0.0...v1.0.1) (2026-08-13)


### Bug Fixes

* **deps:** bump github.com/namecheap/go-spaceship-sdk from 0.2.0 to 0.2.1 ([#135](https://github.com/namecheap/terraform-provider-spaceship/issues/135)) ([32d27f4](https://github.com/namecheap/terraform-provider-spaceship/commit/32d27f453bee04b89989117fe3580b9bb144af04))

## [1.0.0](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.6.0...v1.0.0) (2026-08-05)


### Bug Fixes

* **deps:** bump github.com/hashicorp/terraform-plugin-log from 0.10.0 to 0.11.0 in the go-deps group ([#128](https://github.com/namecheap/terraform-provider-spaceship/issues/128)) ([7f70177](https://github.com/namecheap/terraform-provider-spaceship/commit/7f70177e649488358f229f890d015ece39e674e8))
* **docs:** prepare v1.0 release ([#127](https://github.com/namecheap/terraform-provider-spaceship/issues/127)) ([899800f](https://github.com/namecheap/terraform-provider-spaceship/commit/899800fc5ebb477067c6d420fd622b4ffeee646a))


### Miscellaneous Chores

* release 1.0.0 ([97f6182](https://github.com/namecheap/terraform-provider-spaceship/commit/97f618273750caf085292736679fb8c45ae2f326))

## [0.6.0](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.9...v0.6.0) (2026-07-29)


### Features

* retry rate-limited API calls with configurable operation timeouts ([#122](https://github.com/namecheap/terraform-provider-spaceship/issues/122)) ([d269a52](https://github.com/namecheap/terraform-provider-spaceship/commit/d269a524c08d05253a8d762627cc4d6df8a8961c))

## [0.5.9](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.8...v0.5.9) (2026-07-23)


### Bug Fixes

* **deps:** bump google.golang.org/grpc to v1.82.1 and GitHub Actions group ([#120](https://github.com/namecheap/terraform-provider-spaceship/issues/120)) ([8728719](https://github.com/namecheap/terraform-provider-spaceship/commit/87287190cf480eb8e117a9af35cdbb81aab6e6a4))

## [0.5.8](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.7...v0.5.8) (2026-07-13)


### Bug Fixes

* **docs:** improve registry documentation ([#118](https://github.com/namecheap/terraform-provider-spaceship/issues/118)) ([327419f](https://github.com/namecheap/terraform-provider-spaceship/commit/327419fc89063aa18a79897808ca559519f3d9df))

## [0.5.7](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.6...v0.5.7) (2026-07-10)


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.5 to patch crypto/tls (GO-2026-5856) ([d81e4ee](https://github.com/namecheap/terraform-provider-spaceship/commit/d81e4eed6369cfac059f5395827cb27fb242a3e0))
* **records:** reject duplicate records in one list at plan time ([#115](https://github.com/namecheap/terraform-provider-spaceship/issues/115)) ([d81e4ee](https://github.com/namecheap/terraform-provider-spaceship/commit/d81e4eed6369cfac059f5395827cb27fb242a3e0))

## [0.5.6](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.5...v0.5.6) (2026-07-08)


### Bug Fixes

* **deps:** bump github.com/hashicorp/terraform-plugin-testing ([#108](https://github.com/namecheap/terraform-provider-spaceship/issues/108)) ([1693bd8](https://github.com/namecheap/terraform-provider-spaceship/commit/1693bd8c20755976d8620a0b30683e7d6205fe10))
* **deps:** bump golang.org/x/sync from 0.20.0 to 0.21.0 ([#106](https://github.com/namecheap/terraform-provider-spaceship/issues/106)) ([db7d6eb](https://github.com/namecheap/terraform-provider-spaceship/commit/db7d6eb05687ddc078ced8d81a0f4574dcbc80a9))
* **deps:** bump golang.org/x/sync in the go-deps group ([#113](https://github.com/namecheap/terraform-provider-spaceship/issues/113)) ([98e974a](https://github.com/namecheap/terraform-provider-spaceship/commit/98e974ae9d575d21515d70af2934ac77a42591f9))
* **domain:** apply configured auto_renew and nameservers on create ([#114](https://github.com/namecheap/terraform-provider-spaceship/issues/114)) ([63f92f2](https://github.com/namecheap/terraform-provider-spaceship/commit/63f92f228842d533b41e0dc76c6a4456fe3859f9))

## [0.5.5](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.4...v0.5.5) (2026-07-03)


### Bug Fixes

* **records:** reject apex ALIAS records at plan time ([#100](https://github.com/namecheap/terraform-provider-spaceship/issues/100)) ([5d31d9f](https://github.com/namecheap/terraform-provider-spaceship/commit/5d31d9fd58e46106f1ed3cf57c1c28f1a969573e))

## [0.5.4](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.3...v0.5.4) (2026-06-30)


### Bug Fixes

* **deps:** build provider on external go-spaceship-sdk ([#98](https://github.com/namecheap/terraform-provider-spaceship/issues/98)) ([d7fc636](https://github.com/namecheap/terraform-provider-spaceship/commit/d7fc6364f2514bb7d99e1af3fab312260940d6a1))

## [0.5.3](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.2...v0.5.3) (2026-06-25)


### Bug Fixes

* **client:** paginate domain list ([#96](https://github.com/namecheap/terraform-provider-spaceship/issues/96)) ([1677ea6](https://github.com/namecheap/terraform-provider-spaceship/commit/1677ea621326bddabeb58c891d74c918ca572404))

## [0.5.2](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.1...v0.5.2) (2026-06-24)


### Bug Fixes

* **deps:** bump golang.org/x/crypto to v0.52.0 ([#94](https://github.com/namecheap/terraform-provider-spaceship/issues/94)) ([98b19fc](https://github.com/namecheap/terraform-provider-spaceship/commit/98b19fc905f095f32e5c936a780f1185328ba62c))

## [0.5.1](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.5.0...v0.5.1) (2026-06-17)


### Bug Fixes

* **deps:** bump dependencies to patch security vulnerabilities ([#90](https://github.com/namecheap/terraform-provider-spaceship/issues/90)) ([11cc5b4](https://github.com/namecheap/terraform-provider-spaceship/commit/11cc5b4c07538908ec089a557ca38bb5d18dc56c))

## [0.5.0](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.4.1...v0.5.0) (2026-06-15)


### Features

* dns record read cache ([#88](https://github.com/namecheap/terraform-provider-spaceship/issues/88)) ([a61bc9a](https://github.com/namecheap/terraform-provider-spaceship/commit/a61bc9a05239ccd916316728b5c9d8ba94d694f0))

## [0.4.1](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.4.0...v0.4.1) (2026-06-12)


### Bug Fixes

* improvider provider published docs, remove warnings, add useful links ([#86](https://github.com/namecheap/terraform-provider-spaceship/issues/86)) ([a5b4801](https://github.com/namecheap/terraform-provider-spaceship/commit/a5b48015f86d492218b97df2ff4736b080815c44))

## [0.4.0](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.3.0...v0.4.0) (2026-06-08)


### Features

* introduce personal nameserver resource ([#78](https://github.com/namecheap/terraform-provider-spaceship/issues/78)) ([ff27c4f](https://github.com/namecheap/terraform-provider-spaceship/commit/ff27c4f539502106a6ceaba84d45c899c06966b7))

## [0.3.0](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.2.0...v0.3.0) (2026-06-03)


### Features

* add single domain resource record ([#75](https://github.com/namecheap/terraform-provider-spaceship/issues/75)) ([22bf7a4](https://github.com/namecheap/terraform-provider-spaceship/commit/22bf7a40d16ed3491dc78480d9600ff98c3d8101))

## [0.2.0](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.1.0...v0.2.0) (2026-04-28)


### Features

* add TXT record validation checks ([#74](https://github.com/namecheap/terraform-provider-spaceship/issues/74)) ([7183e1d](https://github.com/namecheap/terraform-provider-spaceship/commit/7183e1d6b74ab29a7d32f98ff61d5baac13426b8))
* add validation and tests for https record ([#65](https://github.com/namecheap/terraform-provider-spaceship/issues/65)) ([fc4fd50](https://github.com/namecheap/terraform-provider-spaceship/commit/fc4fd5049858a9dad473f7d82206f86cfe59b3b8))
* add validation and tests for svcb record ([#72](https://github.com/namecheap/terraform-provider-spaceship/issues/72)) ([d24b060](https://github.com/namecheap/terraform-provider-spaceship/commit/d24b060ccb439d90a500c4e4790ea36d4914d078))
* add validation for mx record ([#66](https://github.com/namecheap/terraform-provider-spaceship/issues/66)) ([c4e9bdd](https://github.com/namecheap/terraform-provider-spaceship/commit/c4e9bdd41bd9130f9e8eb3a568ebac9f09c49cf9))
* add validation for ns records ([#70](https://github.com/namecheap/terraform-provider-spaceship/issues/70)) ([a1edbd5](https://github.com/namecheap/terraform-provider-spaceship/commit/a1edbd58b0a2f5f65ff11f4e89db63d5236ec470))
* add validation for ptr records ([#71](https://github.com/namecheap/terraform-provider-spaceship/issues/71)) ([6785211](https://github.com/namecheap/terraform-provider-spaceship/commit/6785211d01da00248dede1002d43329487a2a47d))
* add validation with tests for cname record ([#64](https://github.com/namecheap/terraform-provider-spaceship/issues/64)) ([79c6856](https://github.com/namecheap/terraform-provider-spaceship/commit/79c68561cf375a346da2cdb680960e33447d0cb9))
* add validators and tests for caa record ([#62](https://github.com/namecheap/terraform-provider-spaceship/issues/62)) ([56d9c24](https://github.com/namecheap/terraform-provider-spaceship/commit/56d9c2474618cf05c21d19a1c6ef7c302e4f1aac))
* implement tlsa record creation and validation ([#73](https://github.com/namecheap/terraform-provider-spaceship/issues/73)) ([2348294](https://github.com/namecheap/terraform-provider-spaceship/commit/23482945aab4718271b61a5ad46568ee0ad4498f))

## [0.1.0](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.20...v0.1.0) (2026-04-17)


### Features

* add validators and tests for alias record ([#61](https://github.com/namecheap/terraform-provider-spaceship/issues/61)) ([fbbd85c](https://github.com/namecheap/terraform-provider-spaceship/commit/fbbd85c5a5cb42b6b1173b946d824052f6bf6967))


### Bug Fixes

* add validation for a record ([#50](https://github.com/namecheap/terraform-provider-spaceship/issues/50)) ([aced141](https://github.com/namecheap/terraform-provider-spaceship/commit/aced141d509db52a4d3d42c0ee6f070c9350db08))
* add validation for aaaa record ([#58](https://github.com/namecheap/terraform-provider-spaceship/issues/58)) ([3ec57e4](https://github.com/namecheap/terraform-provider-spaceship/commit/3ec57e44d1d5b5ceba68f8ea111df7b5093b4e91))
* address code quality findings from AI scan ([#57](https://github.com/namecheap/terraform-provider-spaceship/issues/57)) ([83eeda2](https://github.com/namecheap/terraform-provider-spaceship/commit/83eeda2f1c0e4a570101d0c5e88c67bb6226b85e))
* **ci:** use default GITHUB_TOKEN for PR title check ([#52](https://github.com/namecheap/terraform-provider-spaceship/issues/52)) ([6317463](https://github.com/namecheap/terraform-provider-spaceship/commit/6317463d1d6ab686d25fd3448b4bf6d2f4b22d2c))

## [0.0.20](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.19...v0.0.20) (2026-04-08)


### Bug Fixes

* add warning for using force param ([#45](https://github.com/namecheap/terraform-provider-spaceship/issues/45)) ([5269d12](https://github.com/namecheap/terraform-provider-spaceship/commit/5269d120b847cda361c77700f80fb9bd033baaa8))

## [0.0.19](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.18...v0.0.19) (2026-04-03)


### Bug Fixes

* make records optional+computed and add initial fetching acceptance tests ([#42](https://github.com/namecheap/terraform-provider-spaceship/issues/42)) ([f5c81d9](https://github.com/namecheap/terraform-provider-spaceship/commit/f5c81d996bcf83ff1947688fc537dc1a17b0034f))

## [0.0.18](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.17...v0.0.18) (2026-04-02)


### Bug Fixes

* correct doc comments for DNS client functions ([18e1d06](https://github.com/namecheap/terraform-provider-spaceship/commit/18e1d06b3dca21c34c87f707748fec42894bef0d))
* filter DNS records to only manage custom group records ([3a874f8](https://github.com/namecheap/terraform-provider-spaceship/commit/3a874f8e00f32240fabe88566fd13112acb9f132)), closes [#21](https://github.com/namecheap/terraform-provider-spaceship/issues/21)
* filter out only custom dns records ([#36](https://github.com/namecheap/terraform-provider-spaceship/issues/36)) ([46435fa](https://github.com/namecheap/terraform-provider-spaceship/commit/46435fa4df3b85ff8697c9cb8596c1b6e97f0935))
* lowercase SvcParams in HTTPS/SVCB record signature ([74c8e82](https://github.com/namecheap/terraform-provider-spaceship/commit/74c8e8286c525ce8d80ba31187cd010ac1cc88a9))
* use case-insensitive comparison for CAA record value in diff ([a33a27e](https://github.com/namecheap/terraform-provider-spaceship/commit/a33a27ec2e2fcfee761d1691f33e3efdf3408bab))

## [0.0.17](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.16...v0.0.17) (2026-04-01)


### Bug Fixes

* trigger release with latest updates ([#32](https://github.com/namecheap/terraform-provider-spaceship/issues/32)) ([bf34a00](https://github.com/namecheap/terraform-provider-spaceship/commit/bf34a00e3a2c70f78859a6c6c3488b9384b83eea))

## [0.0.16](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.15...v0.0.16) (2026-03-28)


### Bug Fixes

* handle eventual consistency for auto_renew and nameservers updates ([#23](https://github.com/namecheap/terraform-provider-spaceship/issues/23)) ([fa3afcc](https://github.com/namecheap/terraform-provider-spaceship/commit/fa3afccae64cc064b7326d5cdc217ce9267d89a3))

## [0.0.15](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.14...v0.0.15) (2026-03-21)


### Bug Fixes

* make tests green ([d59d9c6](https://github.com/namecheap/terraform-provider-spaceship/commit/d59d9c68ef901ee2a7e3c4c2799fd70e119b46f1))
* upgrade GitHub Actions to Node.js 24 versions ([aa21be4](https://github.com/namecheap/terraform-provider-spaceship/commit/aa21be42541188024845cb43c799eea591cc1fcd))
* upgrade golangci-lint to v2.11 for action v9 compatibility ([71e6c51](https://github.com/namecheap/terraform-provider-spaceship/commit/71e6c5133632399991b35c0feb249b92be771ac6))

## [0.0.14](https://github.com/namecheap/terraform-provider-spaceship/compare/v0.0.13...v0.0.14) (2026-01-28)


### Bug Fixes

* create ci workflow with automatic docs generation ([9c01eaf](https://github.com/namecheap/terraform-provider-spaceship/commit/9c01eafee1034f3388b4ae8fbb2ca7e638b9d0d9))
