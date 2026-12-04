## 9.2.0 (2026-12-04)

### Features

* ✨ add `flex_container_custom_name` variable 79f1830

### Continuous Integration

* **release:** drop semantic-release-slack-bot, the receiver posts releases f0e9c10

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.13.0 b6cae8d
* **deps:** update dependency opentofu to v1.13.1 d779cb4
* **deps:** update dependency opentofu to v1.13.10 cbdc285
* **deps:** update dependency opentofu to v1.13.2 2dd58bb
* **deps:** update dependency opentofu to v1.13.9 30a1832
* **deps:** update dependency terraform-docs to v0.25.1 f28f2c7
* **deps:** update dependency tflint to v0.65.0 27b4904
* **deps:** update dependency tflint to v0.66.0 4e9751c
* **deps:** update pre-commit hook crate-ci/committed to v1.1.12 d66f110

## 9.1.0 (2026-10-02)

### Features

* **flex:** ✨ deploy zip packages on the Flex Consumption plan dbbaf3d

### Bug Fixes

* **app-insights:** 🐛 keep nullable `_disabled` inputs null-safe 59c1125

## 9.0.2 (2026-09-25)

### Bug Fixes

* **AZ-1694:** 🐛 set default for application_insights_daily_data_cap_notifications_disabled to true b0af15a

### Miscellaneous Chores

* **deps:** ⬆️ update tools 🔗 3cb4e4a

## 9.0.1 (2026-08-25)

### Revert

* **ci:** 👷 restore the examples job e19e95c

## 9.0.0 (2026-08-19)

### ⚠ BREAKING CHANGES

* **SREAA-368:** the minimum OpenTofu version is raised to `1.12` and the AzureRM provider is
constrained to `~> 5.0`, so consumers must upgrade both before using this release.
`site_config.remote_debugging_version` no longer accepts `VS2017` or `VS2019`; the module passes
the value straight through, so configurations using them are rejected by the provider. Two
provider-level behaviour changes shipped with AzureRM 5.0 also apply:
`resource_provider_registrations` now defaults to `none` instead of `legacy`, so no resource
provider is registered automatically anymore, and the `enhanced_validation` block moved inside
`features` with location and resource provider validation now disabled by default, which defers
those errors from plan time to apply time. The `app-service-plan`, `storage-account` and
`diagnostic-settings` submodules move to `~> 9.0`, which require AzureRM `~> 5.0` as well.

### Features

* **SREAA-368:** upgrade module to v9 (OpenTofu >= 1.12, AzureRM ~> 5.0) d5a0fda

### Bug Fixes

* **ci:** 🐛 👷 temporary drop examples in CI because of inter-dependency checks e008b2f

### Documentation

* **SREAA-368:** regenerate submodule READMEs for v9 aa58ea7

### Miscellaneous Chores

* **SREAA-368:** synchronize committed.toml and AGENTS.md from the ci template af89d63
* **v9:** 🐛 synchronize common files and docs 39f9f11

## 8.10.0 (2026-08-11)

### Features

* add key vault reference identity variable 94bf650

## 8.9.0 (2026-08-07)

### Features

* **service-plan:** ✨ add support for existing service plan 794df96

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.12.5 165afd5
* **deps:** update dependency tflint to v0.64.0 2417d4b

## 8.8.6 (2026-07-20)

### Bug Fixes

* **tflint:** 🐛 bump Azure rules version, fix signature bug e97e2e1

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.12.1 5988378
* **deps:** update dependency opentofu to v1.12.2 b781cde
* **deps:** update dependency opentofu to v1.12.3 8bb42dc
* **deps:** update dependency opentofu to v1.12.4 a0c4f72
* **deps:** update dependency tflint to v0.63.1 701653a
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.4.1 c9f5651
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.4.2 f9f33b2

## 8.8.5 (2026-06-02)

### Bug Fixes

* 🐛 default output `resource` now require sensitive with OpenTofu 1.12+ 477b2ab

### Miscellaneous Chores

* **deps:** 🔗 update mise conf for OpenTofu f6c6437
* **deps:** update dependency opentofu to v1.11.7 5db77e2
* **deps:** update dependency opentofu to v1.12.0 68842f5
* **deps:** update dependency terraform-docs to v0.23.0 7b8c548
* **deps:** update dependency terraform-docs to v0.24.0 9b7c6dd
* **deps:** update dependency tflint to v0.62.1 ed8dc8b
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.3.0 92d3ffb
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.4.0 31c00d5
* **deps:** update tools c45be92
* **pre-commit:** 🔧 move to prek e525ad2
* **tfdocs:** bump tfdocs to v0.22 🔧 2798a44

## 8.8.4 (2026-03-27)

### Bug Fixes

* **trivy:** 🐛 drop unsafe trivy pre-commit 🔒️ 0f9abc5

### Code Refactoring

* update module structure and Github actions 👷 a25e1fe

## 8.8.3 (2026-03-16)

### Bug Fixes

* 🐛 handle null values for outbound ip addresses in function app slot outputs 0e72373

## 8.8.2 (2026-03-13)

### Bug Fixes

* 🐛 fix staging slot 36990fb

### Miscellaneous Chores

* **AI:** 🤖 add AI Agents instructions for Contributing eba7955
* **deps:** 🔗 bump tflint rules version 9e07ef4
* **deps:** update dependency trivy to v0.69.2 b47c86c
* **deps:** update dependency trivy to v0.69.3 ead1bbd
* **deps:** update pre-commit hook crate-ci/committed to v1.1.11 6c5e093

## 8.8.1 (2026-02-13)

### Code Refactoring

* **gitlab MR template:** ♻️ update default reviewers group with Azure Factory 🔧 842b149

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.11.2 c2c5b0b
* **deps:** update dependency opentofu to v1.11.3 89c8c5a
* **deps:** update dependency opentofu to v1.11.4 6cbf4ba
* **deps:** update dependency opentofu to v1.11.5 9226ba0
* **deps:** update dependency pre-commit to v4.4.0 c5d202a
* **deps:** update dependency pre-commit to v4.5.0 3497e3d
* **deps:** update dependency pre-commit to v4.5.1 75175c6
* **deps:** update dependency tflint to v0.60.0 2f41b07
* **deps:** update dependency tflint to v0.61.0 38784c1
* **deps:** update dependency trivy to v0.68.1 3ff69bc
* **deps:** update dependency trivy to v0.68.2 b7641c3
* **deps:** update dependency trivy to v0.69.0 632d1f2
* **deps:** update dependency trivy to v0.69.1 c401484
* **deps:** update pre-commit hook crate-ci/committed to v1.1.10 f0236de
* **deps:** update pre-commit hook crate-ci/committed to v1.1.8 7001260
* **deps:** update pre-commit hook crate-ci/committed to v1.1.9 e7f5323
* **deps:** update tools d6cd4fe

## 8.8.0 (2025-11-07)

### Features

* **AZ-1620:** add v4 Premium + Isolated SKUs 513d693

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.10.7 4fe3409
* **deps:** update terraform claranet/app-service-plan/azurerm to ~> 8.3.0 0ad0962

## 8.7.0 (2025-10-27)

### Features

* ✨ add a slot submodule df0d25a

### Documentation

* 📚️ add slot example e60c79a

### Code Refactoring

* ♻️ apply MrAI code improvements suggestions d1455e6
* ♻️ bump example 95f7fff

### Miscellaneous Chores

* 🔧 add moved blocks 38e38c2
* **deps:** update dependency trivy to v0.67.1 2848acd
* **deps:** update dependency trivy to v0.67.2 88f5a97
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.2.2 016eb96

## 8.6.3 (2025-10-06)

### Bug Fixes

* 🔧 fix tags ordering 75414bb

## 8.6.2 (2025-09-30)

### Code Refactoring

* **deps:** 🔗 update claranet/azurecaf to ~> 1.3.0 🔧 618a314

### Miscellaneous Chores

* **deps:** update dependency trivy to v0.67.0 3c0365d

## 8.6.1 (2025-09-26)

### Bug Fixes

* 🐛 update moved block for storage 046d083

## 8.6.0 (2025-09-19)

### Features

* **refactor:** ✨ ♻️ remove submodules, unified module 💥💥💥 501aed9

### Code Refactoring

* ♻️ add moved blocks 24e5ee7
* ♻️ global update 5ba709f
* ♻️ remove lookups ce91ac2
* ♻️ type site_config instead of any baf37ab

### Continuous Integration

* 👷 update CI default vars 5060af4

### Miscellaneous Chores

* 🗑️ rebase 2e27902
* 🗑️ remove submodules fbd5170
* **deps:** update dependency opentofu to v1.10.6 ae3fff5
* **deps:** update dependency tflint to v0.59.1 95d56d8
* **deps:** update dependency trivy to v0.66.0 60c6cf4
* **deps:** update terraform claranet/diagnostic-settings/azurerm to ~> 8.2.0 024a024
* merge branch 'AZ-1613_refactor' into 'refactor' 5aa4faa

## 8.5.0 (2025-08-29)

### Features

* **AZ-1605:** ✨ ignore hidden-links tags changes a87256c
* **GH-15:** ✨ add Flex Consumption Function submodule 539aa0a

### Bug Fixes

* **AZ-1606:** 🐛 fix external data source 08c247f
* **AZ-1606:** 🐛 fix storage account name not found 57ee6bf
* **AZ-1606:** 🐛 remove unnecessary `depends_on` that triggers resources recreation 87257d4

### Code Refactoring

* ♻️ handle flex 54c3b76
* **GH-15:** ♻️ add needed container storage for Flex mode 4133c3f
* **GH-15:** ♻️ update root module c386a0d

### Miscellaneous Chores

* 🔧 fix outputs 7b9650b
* apply suggestion df2b98a
* **deps:** 🔗 bump AzureRM provider version to v4.31+ 4efba37
* **deps:** 🔧 update azurerm provider version to ~> 4.35 9d936dc
* **deps:** update dependency claranet/diagnostic-settings/azurerm to ~> 8.1.0 1b01639
* **deps:** update pre-commit hook pre-commit/pre-commit-hooks to v6 c614add
* **deps:** update terraform claranet/app-service-plan/azurerm to ~> 8.2.0 c66b353
* **deps:** update tools 458946a
* tfdocs f3b5942

## 8.4.0 (2025-08-01)

### Features

* **GH-14:** ✨ add `mount_points` and `staging_slot_mount_points` variables 4ba3cc4

### Bug Fixes

* **GH-13:** 🐛 add missing `public_network_access_enabled` params 3f6d69f

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.10.3 365ab48
* **deps:** update dependency tflint to v0.58.1 5dcfc3b
* **deps:** update tools 97ffb26

## 8.3.0 (2025-07-04)

### Features

* **AZ-1579:** ✨ add storage logs variables af4be6f

### Miscellaneous Chores

* **⚙️:** ✏️ update template identifier for MR review 37427b5
* 🗑️ remove old commitlint configuration files da2797f
* **deps:** update dependency opentofu to v1.10.0 a20219c
* **deps:** update dependency opentofu to v1.10.1 c2def2d
* **deps:** update dependency tflint to v0.58.0 6a7c781
* **deps:** update dependency trivy to v0.63.0 973b8bf
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.2.1 0a1bbd4
* **deps:** update tools c4f5348

## 8.2.0 (2025-05-23)

### Features

* **GH-11:** add public_network_access_enabled variable 71ae741

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.9.1 be7eb38
* **deps:** update dependency terraform-docs to v0.20.0 b3481da
* **deps:** update dependency tflint to v0.57.0 87c0714
* **deps:** update dependency trivy to v0.61.1 298026f
* **deps:** update dependency trivy to v0.62.0 89bfadf
* **deps:** update dependency trivy to v0.62.1 7a69bbf
* **deps:** update terraform claranet/storage-account/azurerm to ~> 8.6.0 f1fbdfc

## 8.1.1 (2025-04-04)

### Bug Fixes

* add `storage_infrastructure_encryption_enabled` option 3b74fed

### Documentation

* update variable name 83d83f1

### Miscellaneous Chores

* **deps:** update dependency claranet/storage-account/azurerm to ~> 8.5.0 7b18488
* **deps:** update dependency pre-commit to v4.2.0 e941ddd
* **deps:** update dependency trivy to v0.60.0 23b3438
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.22.0 b7e7279
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.2.0 916a57a
* **deps:** update terraform claranet/storage-account/azurerm to ~> 8.4.0 c8081b1
* **deps:** update tools 7a469f2

## 8.1.0 (2025-02-28)

### Features

* **AZ-1528:** add firewall default action to site_config 0822f0c

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.6 c0a934c
* **deps:** update dependency opentofu to v1.8.8 21db39f
* **deps:** update dependency opentofu to v1.9.0 c9f329e
* **deps:** update dependency pre-commit to v4.1.0 fe0fbba
* **deps:** update dependency tflint to v0.55.0 5a73b41
* **deps:** update dependency trivy to v0.57.1 2b88740
* **deps:** update dependency trivy to v0.58.1 aeb71b0
* **deps:** update dependency trivy to v0.58.2 1415efd
* **deps:** update dependency trivy to v0.59.1 e7f3d43
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.19.0 f019e59
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.20.0 55cdb89
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.21.0 e5bb385
* **deps:** update terraform claranet/app-service-plan/azurerm to ~> 8.1.0 79236b4
* **deps:** update terraform claranet/storage-account/azurerm to ~> 8.3.0 a6bff6d
* **deps:** update tools 6db6919
* **deps:** update tools 7275af1
* update Github templates ef372a3
* update tflint config for v0.55.0 7ef8e65

## 8.0.0 (2024-11-15)

### ⚠ BREAKING CHANGES

* **AZ-1088:** AzureRM Provider v4+ and OpenTofu 1.8+

### Features

* **AZ-1088:** add Storage Account RBAC variable e0d25ac
* **AZ-1088:** module v8 structure and updates f1d17c5

### Code Refactoring

* **AZ-1088:** apply module structure suggestions 9513a62
* **AZ-1088:** variable name updates 5330eb7

### Miscellaneous Chores

* apply suggestion(s) to file(s) ef80c4f
* **deps:** update dependency claranet/app-service-plan/azurerm to v8 8f296ad
* **deps:** update dependency claranet/diagnostic-settings/azurerm to v8 e72563b
* **deps:** update dependency opentofu to v1.8.4 f54b1c4
* **deps:** update dependency pre-commit to v4.0.1 b4b4722
* **deps:** update dependency tflint to v0.54.0 4de7ea6
* **deps:** update dependency trivy to v0.56.2 569a0fa
* **deps:** update pre-commit hook tofuutils/pre-commit-opentofu to v2.1.0 d1d82c0
* **deps:** update terraform claranet/storage-account/azurerm to v8 27b2ab7
* **deps:** update tools 2556d58
* update examples structure 3b07b1f

## 7.13.1 (2024-10-08)

### Documentation

* update submodule READMEs with latest template 206da17

### Miscellaneous Chores

* **deps:** update dependency claranet/app-service-plan/azurerm to ~> 7.1.0 1a6207a
* **deps:** update dependency claranet/diagnostic-settings/azurerm to v7 a9e1809
* **deps:** update dependency claranet/storage-account/azurerm to ~> 7.14.0 76c1829
* **deps:** update dependency opentofu to v1.8.3 47cb9c5
* **deps:** update dependency pre-commit to v4 d921ca7
* **deps:** update dependency trivy to v0.56.0 f438f0f
* **deps:** update dependency trivy to v0.56.1 021b7b6
* **deps:** update pre-commit hook pre-commit/pre-commit-hooks to v5 68e0f4a
* prepare for new examples structure 96636ab

## 7.13.0 (2024-10-03)

### Features

* use Claranet "azurecaf" provider 4d0faa2

### Documentation

* update README badge to use OpenTofu registry 405b7a7
* update README with `terraform-docs` v0.19.0 499e6ce
* update submodule README with `terraform-docs` v0.19.0 6110b50

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.8.2 8bb9468
* **deps:** update dependency trivy to v0.55.0 2418f2d
* **deps:** update dependency trivy to v0.55.1 afaf6cd
* **deps:** update dependency trivy to v0.55.2 fcb3b93
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.18.0 e4df003
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.0 c19df6d
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.1 d8f20fb
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.2 5446852
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.94.3 5275645
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.95.0 679a55b
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.96.0 52659bf
* **deps:** update tools 0519289

## 7.12.1 (2024-08-29)

### Bug Fixes

* bump `storage-account` to latest version bcf3981

### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.7.3 9b084f2
* **deps:** update dependency opentofu to v1.8.0 7251fe4
* **deps:** update dependency opentofu to v1.8.1 3cc0f59
* **deps:** update dependency pre-commit to v3.8.0 2d81abf
* **deps:** update dependency tflint to v0.51.2 0d52cfd
* **deps:** update dependency tflint to v0.52.0 2d7e48b
* **deps:** update dependency tflint to v0.53.0 4afef03
* **deps:** update dependency trivy to v0.53.0 c448b67
* **deps:** update dependency trivy to v0.54.1 960ce90
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.17.0 dcd3580
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.92.0 6bad414
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.92.1 ea82b32
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.92.2 dbded88
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.93.0 a93c911

## 7.12.0 (2024-06-14)


### Features

* upgrade `service-plan` module to `v7.0` e5b9ef6


### Bug Fixes

* storage module now require AzureRM provider `v3.102+` a210135


### Styles

* typo 2b40bbd


### Miscellaneous Chores

* **deps:** update dependency opentofu to v1.7.1 d71b9cf
* **deps:** update dependency opentofu to v1.7.2 7c4e1ba
* **deps:** update dependency pre-commit to v3.7.1 581d631
* **deps:** update dependency terraform-docs to v0.18.0 6bf1e27
* **deps:** update dependency tflint to v0.51.1 76343ad
* **deps:** update dependency trivy to v0.51.2 a21656e
* **deps:** update dependency trivy to v0.51.4 43344d6
* **deps:** update dependency trivy to v0.52.0 5f271cd
* **deps:** update dependency trivy to v0.52.1 9872c0f
* **deps:** update dependency trivy to v0.52.2 aad4a50
* **deps:** update terraform claranet/storage-account/azurerm to ~> 7.13.0 643593a

## 7.11.0 (2024-05-07)


### Features

* add Authentication Settings V2 9fd91d7


### Miscellaneous Chores

* **deps:** update dependency claranet/app-service-plan/azurerm to ~> 6.5.0 9d3fe74
* **deps:** update dependency tflint to v0.51.0 8eca4e7
* **deps:** update dependency trivy to v0.51.0 9fe6146
* **deps:** update dependency trivy to v0.51.1 20ce53c
* **deps:** update terraform claranet/storage-account/azurerm to ~> 7.12.0 783e3a8

## 7.10.0 (2024-05-03)


### Features

* **AZ-1405:** add `zone_balancing_enabled` parameter to app service plan 376cc63


### Continuous Integration

* **AZ-1391:** update semantic-release config [skip ci] 16e0be0


### Miscellaneous Chores

* **deps:** enable automerge on renovate eb8ed9f
* **deps:** update dependency opentofu to v1.7.0 aa7d2fc
* **deps:** update dependency trivy to v0.50.2 2aaf0a7
* **deps:** update dependency trivy to v0.50.4 2a34ed4
* **pre-commit:** update commitlint hook 97e3aed
* **release:** remove legacy `VERSION` file 677a19f

## 7.9.0 (2024-04-19)


### Features

* **AZ-1362:** add log analytics precondition 7dec34d


### Continuous Integration

* **AZ-1391:** enable semantic-release [skip ci] 7b26f6b


### Miscellaneous Chores

* **deps:** add renovate.json e489349
* **deps:** update dependency claranet/storage-account/azurerm to ~> 7.11.0 c0d3a00
* **deps:** update renovate.json 8c34526
* **deps:** update terraform claranet/app-service-plan/azurerm to ~> 6.4.0 dbc2f66
* **deps:** update terraform claranet/storage-account/azurerm to ~> 7.10.0 4c9ea91

# v7.8.0 - 2023-10-20

Added
  * AZ-1218: Set by default application setting `PYTHON_ISOLATE_WORKER_DEPENDENCIES` to 1 for Python functions

Fixed
  * AZ-1133: Ignore `WEBSITE_CONTENTSHARE`, `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` & `FUNCTIONS_WORKER_RUNTIME` app settings for drift

# v7.7.0 - 2023-09-22

Added
  * AZ-1133: Add dynamic settings

# v7.6.0 - 2023-09-01

Breaking
  * AZ-1153: Remove `retention_days` parameters, it must be handled at destination level now. (for reference: [Provider issue](https://github.com/hashicorp/terraform-provider-azurerm/issues/23051))

# v7.5.1 - 2023-07-17

Fixed
  * AZ-1113: Update sub-modules READMEs (according to their example)

# v7.5.0 - 2023-04-28

Breaking
  * AZ-1056: Fix Function Storage Account name with `client_name`. Use `var.storage_account_custom_name` to keep your Storage Account when upgrading.

# v7.4.2 - 2023-04-13

Fixed
  * [GH-4](https://github.com/claranet/terraform-azurerm-function-app/pull/4): fix: disable always-on for elastic premium plans
  * AZ-1037: Update examples with `run` module

# v7.4.1 - 2023-03-31

Fixed
  * AZ-1042: Fix Windows Function outbound IPs and SAS resource condition

# v7.4.0 - 2023-03-28

Fixed
  * AZ-1037: Fix `ip_restriction` and `scm_ip_restriction` parameters

Added
  * AZ-1034: Add `sticky_settings` block and `site_config` parameters

# v7.3.2 - 2023-03-03

Fixed
  * AZ-1015: Fix Storage Account identity management on Function App staging slot

# v7.3.1 - 2023-03-03

Fixed
  * AZ-1015: Fix Storage Account identity management

# v7.3.0 - 2023-02-06

Added
  * AZ-965: Additional outputs
  * AZ-965: Allow Storage RBAC access

Changed
  * AZ-965: Rework variables files and descriptions
  * AZ-965: Dedicated variable for Storage Account creation

# v7.2.1 - 2022-12-23

Fixed
  * AZ-963: Fix naming

# v7.2.0 - 2022-12-16

Added
  * AZ-931: Add staging slot option and default hostname outputs

Changed
  * AZ-908: Bump App Service Plan module to `v6.1.1`

# v7.1.1 - 2022-12-02

Fixed
  * AZ-907: Fix Storage Account firewall when no VNet integration

# v7.1.0 - 2022-11-25

Changed
  * AZ-908: Use the new data source for CAF naming (instead of resource)

Fixed
  * AZ-907: Fix Storage Account firewall for Consumption functions
  * AZ-907: Bump `storage-account` module and AzureRM provider to `v3.25+`

# v7.0.1 - 2022-10-28

Fixed
  * AZ-887: Rename and fix the ternary condition of the `function_out_ips` local variable

# v7.0.0 - 2022-09-30

Breaking
  * AZ-840: Upgrade to Terraform 1.3+, bump inner modules
  * AZ-835: Remove `function_app_vnet_integration_enabled` variable
  * AZ-835: Remove `function_language_for_linux` variable, use `site_config.application_stack` instead

Changed
  * AZ-835: Code cleanup
  * AZ-835: `azurerm_app_service_virtual_network_swift_connection` resource replaced by the default `virtual_network_subnet_id` parameter
  * AZ-835: Minimal version of the Azurerm provider to `v3.22`

# v6.3.0 - 2022-08-19

Changed
  * AZ-130: Use our `storage-account` module instead of inline resources

# v6.2.2 - 2022-06-24

Fixed
  * AZ-772: Fix deprecated terraform code with `v1.2.3`

# v6.2.1 - 2022-06-23

Fixed
  * AZ-776: Fix outputs reference for linux-function and windows-function

# v6.2.0 - 2022-06-10

Breaking
  * AZ-717: Provider AzureRM v3 new provider `function` resources
  * AZ-717: Use new `service-plan` module (instead of `app-service-plan`)
  * AZ-717: The `azurerm_function_app` resource has been superseded by the `azurerm_linux_function_app` and `azurerm_windows_function_app` resources

# v6.1.0 - 2022-05-20

Changed
  * AZ-717: Revamp `function-app` outputs

Added
  * AZ-586: Add multiple options for Application Insights resource

# v6.0.1 - 2022-05-13

Fixed
  * AZ-588: Fix optional `function_app_vnet_integration_subnet_id` in storage account network rules

# v6.0.0 - 2022-05-10

Breaking
  * AZ-717: Provider AzureRM v3 minimal support

# v5.2.0 - 2022-05-06

Added
  * AZ-694: Minimum AzureRM version required 2.72
  * AZ-694: Add log analytics workspace parameter + site config parameter
  * AZ-694: Add additional function-app options (certificat requierement + built-in login)

Breaking
  * AZ-588: Storage account network rules

# v5.1.0 - 2022-02-11

Added
  * AZ-615: Add an option to enable or disable default tags

# v5.0.0 - 2022-01-13

Breaking
  * AZ-515: Option to use Azure CAF naming provider to name resources
  * AZ-515: Require Terraform 0.13+

# v4.2.0 - 2021-11-18

Changed
  * AZ-572: Revamp examples and improve CI
  * AZ-592: Bump minimum AzureRM provider version to `v2.57`

Added
  * AZ-588: VNet integration option
  * AZ-592: Support for the `site_config.ip_restrictions.headers` property
  * AZ-595: SCM parameters now uses dedicated variables, like in `app-service-web` module

Fixed
  * AZ-589: Avoid plan drift when specifying Diagnostic Settings categories

# v4.1.0 - 2021-09-07

Breaking
  * AZ-565: Add `client_name` to default storage account name

Fixed
  * AZ-530: Fix unused `https_only` variable

Changed
  * AZ-532: Revamp README with latest `terraform-docs` tool

# v4.0.1 - 2021-07-21

Fixed
  * AZ-534: Fix `is-local-zip` for default value of `application_zip_package_path` at `null`

# v4.0.0 - 2021-07-16

Added
  * AZ-488: Merge `function-app-with-plan`  `function-app-single` modules with the second as submodule.
  * AZ-486: Allow deploying ZIP packages

Changed
  * AZ-489: Reuse existing variable for `function_app_os_type`
  * AZ-160: Unify diagnostics settings on all Claranet modules
  * AZ-488: Refactor variables

Fixed
  * AZ-489: Fix submodule default value for `function_app_version`
  * AZ-489: Force user to define `storage_account_name` if `storage_account_primary_access_key` is set
  * AZ-489: Set setting `WEBSITES_ENABLE_APP_SERVICE_STORAGE` to false when using custom Docker image (Azure issue)
