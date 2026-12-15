# Changelog

## [3.2.1](https://github.com/masterpointio/terraform-spacelift-automation/compare/v3.2.0...v3.2.1) (2026-12-15)


### Bug Fixes

* **ci:** run lint and tf-test on pull_request ([#159](https://github.com/masterpointio/terraform-spacelift-automation/issues/159)) ([414f268](https://github.com/masterpointio/terraform-spacelift-automation/commit/414f268ce80f68c4829e5039436c1300bcf8c528))

## [3.2.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v3.1.0...v3.2.0) (2026-09-21)


### Features

* allow overriding the Spacelift stack name via stack_settings.name if needed ([#149](https://github.com/masterpointio/terraform-spacelift-automation/issues/149)) ([9a79f48](https://github.com/masterpointio/terraform-spacelift-automation/commit/9a79f48393b47304d5fc16406a4e0edfa977e83a))

## [3.1.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v3.0.1...v3.1.0) (2026-09-20)


### Features

* support stack config subdirectories under stacks/ ([#150](https://github.com/masterpointio/terraform-spacelift-automation/issues/150)) ([615e2be](https://github.com/masterpointio/terraform-spacelift-automation/commit/615e2be44c2a826b8daec59c44669d6d8c878829))

## [3.0.1](https://github.com/masterpointio/terraform-spacelift-automation/compare/v3.0.0...v3.0.1) (2026-08-01)


### Bug Fixes

* zizmor cmd name fix (INT-1582) ([#138](https://github.com/masterpointio/terraform-spacelift-automation/issues/138)) ([c435eff](https://github.com/masterpointio/terraform-spacelift-automation/commit/c435effdf0947ccab7a352b3f080f3b819a0844f))

## [3.0.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v2.1.0...v3.0.0) (2026-05-08)


### ⚠ BREAKING CHANGES

* aws_integration read/write split (AIR-1495) ([#124](https://github.com/masterpointio/terraform-spacelift-automation/issues/124))
* add workspace_as_stack_name_prefix for preference in workspace vs root module ([#122](https://github.com/masterpointio/terraform-spacelift-automation/issues/122))
* allow_run_promotion, in favor of github_action_deploy ([#121](https://github.com/masterpointio/terraform-spacelift-automation/issues/121))
* split root_modules_path into discovery + project_root_prefix ([#104](https://github.com/masterpointio/terraform-spacelift-automation/issues/104))

### Features

* add workspace_as_stack_name_prefix for preference in workspace vs root module ([#122](https://github.com/masterpointio/terraform-spacelift-automation/issues/122)) ([5ca2b2e](https://github.com/masterpointio/terraform-spacelift-automation/commit/5ca2b2e430fdc250b0c41cf47c666e1ebb0a5291))
* allow_run_promotion, in favor of github_action_deploy ([#121](https://github.com/masterpointio/terraform-spacelift-automation/issues/121)) ([afdb731](https://github.com/masterpointio/terraform-spacelift-automation/commit/afdb7311e9cc63e056bc3f116d5b0e858da64ade))
* aws_integration read/write split (AIR-1495) ([#124](https://github.com/masterpointio/terraform-spacelift-automation/issues/124)) ([e545e8d](https://github.com/masterpointio/terraform-spacelift-automation/commit/e545e8d39745e49efd2504d6a12e4268032b3ce3))
* split root_modules_path into discovery + project_root_prefix ([#104](https://github.com/masterpointio/terraform-spacelift-automation/issues/104)) ([b8ce0bd](https://github.com/masterpointio/terraform-spacelift-automation/commit/b8ce0bd588270e2abd14fd3dac8e6d6990aff5bc))

### Migration Guide

Refer to the [MIGRATION GUIDE](MIGRATIONS.md) on handling/upgrading from the breaking changes for this release and understanding what the changes are.

## [2.1.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v2.0.0...v2.1.0) (2026-04-21)


### Features

* support sparse checkout git ([#119](https://github.com/masterpointio/terraform-spacelift-automation/issues/119)) ([16a1ce2](https://github.com/masterpointio/terraform-spacelift-automation/commit/16a1ce28a0cff6448ac370dea012e032fa9f8705))


### Bug Fixes

* pin GitHub Actions to commit SHAs (INT-326) ([#116](https://github.com/masterpointio/terraform-spacelift-automation/issues/116)) ([109b50a](https://github.com/masterpointio/terraform-spacelift-automation/commit/109b50af8a705e09d731b36b364572c5f73fb132))

## [2.0.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.10.0...v2.0.0) (2026-03-31)


### ⚠ BREAKING CHANGES

* Enable smart sanitization and local preview by default ([#106](https://github.com/masterpointio/terraform-spacelift-automation/issues/106))
* Remove deprecate administrative flag for stack role attachments replacement (INT-142) ([#108](https://github.com/masterpointio/terraform-spacelift-automation/issues/108))

### Features

* Enable smart sanitization and local preview by default ([#106](https://github.com/masterpointio/terraform-spacelift-automation/issues/106)) ([bea5e68](https://github.com/masterpointio/terraform-spacelift-automation/commit/bea5e687163ed89d946efdcf0ef0d72f243f1f6f))
* Remove deprecate administrative flag for stack role attachments replacement (INT-142) ([#108](https://github.com/masterpointio/terraform-spacelift-automation/issues/108)) ([53f44e9](https://github.com/masterpointio/terraform-spacelift-automation/commit/53f44e90890fd109cf36a189a3dc4cb4b7008fb4))

### Migration Guide

[MIGRATION GUIDE](MIGRATIONS.md)

## [1.10.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.9.0...v1.10.0) (2026-03-31)


### Features

* add spacelift roles and role attachments (INT-142) ([#110](https://github.com/masterpointio/terraform-spacelift-automation/issues/110)) ([bfd13bb](https://github.com/masterpointio/terraform-spacelift-automation/commit/bfd13bb6366fb08e2652fa58eb764e1752bd6917))

## [1.9.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.8.0...v1.9.0) (2026-03-26)


### Features

* dependency label of depends-on to be optional ([#109](https://github.com/masterpointio/terraform-spacelift-automation/issues/109)) ([fee5cc4](https://github.com/masterpointio/terraform-spacelift-automation/commit/fee5cc46557d948843df3de38ad51a53a908e750))


### Bug Fixes

* add mocked resources ([#102](https://github.com/masterpointio/terraform-spacelift-automation/issues/102)) ([bbd29ad](https://github.com/masterpointio/terraform-spacelift-automation/commit/bbd29ad681de45d6520e4da067aca8f563c335f0))

## [1.8.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.7.0...v1.8.0) (2025-09-18)


### Features

* ability to assign AWS integration by name instead of ID only, and add TF Check blocks for mutual exclusivity ([#92](https://github.com/masterpointio/terraform-spacelift-automation/issues/92)) ([8143a92](https://github.com/masterpointio/terraform-spacelift-automation/commit/8143a92b5586d40f14837121d5c13fa802be8e48))
* add remaining VCS integrations ([#98](https://github.com/masterpointio/terraform-spacelift-automation/issues/98)) ([987e24b](https://github.com/masterpointio/terraform-spacelift-automation/commit/987e24b1675ffa315370a049f630c23e52e05f78))

## [1.7.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.6.0...v1.7.0) (2025-09-15)


### Features

* ability to assign workerpool by name ([#89](https://github.com/masterpointio/terraform-spacelift-automation/issues/89)) ([7597e4d](https://github.com/masterpointio/terraform-spacelift-automation/commit/7597e4d10db955b17e70d8075a1dac7e801927f6))
* enable integration with ADO ([#93](https://github.com/masterpointio/terraform-spacelift-automation/issues/93)) ([f3b0da4](https://github.com/masterpointio/terraform-spacelift-automation/commit/f3b0da41fd35a1549825a6665769057aa3a2ec6c))

## [1.6.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.5.0...v1.6.0) (2025-08-17)


### Features

* add spaces as output ([#83](https://github.com/masterpointio/terraform-spacelift-automation/issues/83)) ([bc842db](https://github.com/masterpointio/terraform-spacelift-automation/commit/bc842dbe88e8d836a2feead16a513c8c004c1556))

## [1.5.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.4.0...v1.5.0) (2025-08-01)


### Features

* support root module nested directories  ([#80](https://github.com/masterpointio/terraform-spacelift-automation/issues/80)) ([78b675b](https://github.com/masterpointio/terraform-spacelift-automation/commit/78b675b275ed753b312831ebb21f8d161276cbb7))

## [1.4.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.3.1...v1.4.0) (2025-06-16)


### Features

* set default `terraform_version = null` ([#73](https://github.com/masterpointio/terraform-spacelift-automation/issues/73)) ([b19e782](https://github.com/masterpointio/terraform-spacelift-automation/commit/b19e782461ff8d5dbf37888885e97712068fe538))


### Bug Fixes

* **gha:** trigger test workflow on pull_request_target ([#74](https://github.com/masterpointio/terraform-spacelift-automation/issues/74)) ([0320c70](https://github.com/masterpointio/terraform-spacelift-automation/commit/0320c70da3b2553c0f8376241cc5d1fa638c11f4))

## [1.3.1](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.3.0...v1.3.1) (2025-06-09)


### Bug Fixes

* **gha:** wait for checks and merge with admin ([#71](https://github.com/masterpointio/terraform-spacelift-automation/issues/71)) ([bfc8f23](https://github.com/masterpointio/terraform-spacelift-automation/commit/bfc8f23960d874bb209e9f18b23e33c750d4cf4f))

## [1.3.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.2.0...v1.3.0) (2025-05-12)


### Features

* manage destructor creation and activation separately ([#66](https://github.com/masterpointio/terraform-spacelift-automation/issues/66)) ([af2a2de](https://github.com/masterpointio/terraform-spacelift-automation/commit/af2a2dea6209d00416059ee4c9a38aa41d961445))

## [1.2.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.1.1...v1.2.0) (2025-04-28)


### Features

* **spaces:** adds spaces + consolidates with the template ([#62](https://github.com/masterpointio/terraform-spacelift-automation/issues/62)) ([dd9162f](https://github.com/masterpointio/terraform-spacelift-automation/commit/dd9162fde23bbd596c4d5e687a395f338411e2e5))

## [1.1.1](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.1.0...v1.1.1) (2025-02-12)


### Bug Fixes

* pin tofu 1.8 due to usage of .tofu extension ([#54](https://github.com/masterpointio/terraform-spacelift-automation/issues/54)) ([814d64b](https://github.com/masterpointio/terraform-spacelift-automation/commit/814d64b98ac4e43d8cf677e356d68f78b6ab9254))

## [1.1.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v1.0.0...v1.1.0) (2025-02-11)


### Features

* add spacelift stack's `after_run` config, FINALLY hook ([#52](https://github.com/masterpointio/terraform-spacelift-automation/issues/52)) ([5ad3902](https://github.com/masterpointio/terraform-spacelift-automation/commit/5ad3902cd884648d9ef98c727fd36b707c692b26))

## [1.0.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.7.0...v1.0.0) (2025-02-04)


### ⚠ BREAKING CHANGES

* TF Version pinning has been updated to require terraform v1.9+ and OpenTofu v1.7+. Please update the consuming root module accordingly. (#43)
* Scopes `tfvars` + `default_tf_workspace_enabled` settings under `automation_settings` object in StackConfig schema. [See README](https://github.com/masterpointio/terraform-spacelift-automation?tab=readme-ov-file#what-goes-in-a-stack-config-file-eg-stacksdevyaml-stackscommonyaml-stackyaml-and-similar) for example of StackConfig schema. (#42)

### Features

* adds support for description as a templatestring ([#43](https://github.com/masterpointio/terraform-spacelift-automation/issues/43)) ([1bbb74f](https://github.com/masterpointio/terraform-spacelift-automation/commit/1bbb74f46ef92d643ec560a6aea2aaf3b7a62e02))
* adds the runtime_overrides variable + tests ([#44](https://github.com/masterpointio/terraform-spacelift-automation/issues/44)) ([6030f94](https://github.com/masterpointio/terraform-spacelift-automation/commit/6030f94436a703b2d6a53851f95f9c4d74a00ddf))
* feat: allow specifying `space_name` that maps to space_id #46
* **schema:** adds initial JSON schema + StackConfig changes ([#42](https://github.com/masterpointio/terraform-spacelift-automation/issues/42)) ([f247b5e](https://github.com/masterpointio/terraform-spacelift-automation/commit/f247b5ee371f0c436f97b6a9f5a90bb83c802fec))


### Bug Fixes

* cron validator regex escape characters ([#45](https://github.com/masterpointio/terraform-spacelift-automation/issues/45)) ([81a386b](https://github.com/masterpointio/terraform-spacelift-automation/commit/81a386bf5eb20be7e28ee0fcd24d51d21113de55))
* dont clobber static config with overrides ([#50](https://github.com/masterpointio/terraform-spacelift-automation/issues/50)) ([b352674](https://github.com/masterpointio/terraform-spacelift-automation/commit/b352674bbd53f03be798d256eb5ba541e4940709))
* external space changed so update test data ([#51](https://github.com/masterpointio/terraform-spacelift-automation/issues/51)) ([569d8d4](https://github.com/masterpointio/terraform-spacelift-automation/commit/569d8d4ff438954cc546cbe5221d94fc19445037))
## [0.7.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.6.0...v0.7.0) (2025-01-09)


### Features

* adds a variable to support labels on a root module level ([#39](https://github.com/masterpointio/terraform-spacelift-automation/issues/39)) ([f84d9ac](https://github.com/masterpointio/terraform-spacelift-automation/commit/f84d9ac639664ded004d00796dea3c14c07cc9b2))

## [0.6.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.5.0...v0.6.0) (2024-12-31)


### Features

* runner image and globs paths for stacks ([#34](https://github.com/masterpointio/terraform-spacelift-automation/issues/34)) ([074dae8](https://github.com/masterpointio/terraform-spacelift-automation/commit/074dae8b5ee4f8e07ff7ec484a79f5c2156dac19))

## [0.5.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.4.0...v0.5.0) (2024-12-30)


### Features

* allow project root to be customized for stack ([#32](https://github.com/masterpointio/terraform-spacelift-automation/issues/32)) ([3eb9027](https://github.com/masterpointio/terraform-spacelift-automation/commit/3eb9027dfb0cb6bfeb01153ea56fc3f1126fa9c9))

## [0.4.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.3.1...v0.4.0) (2024-12-26)


### Features

* begins the work to support single vs multi root_module_structure ([#17](https://github.com/masterpointio/terraform-spacelift-automation/issues/17)) ([598f0c7](https://github.com/masterpointio/terraform-spacelift-automation/commit/598f0c7be4fd69de0b598bd83db28ca8960cf715))

## [0.3.1](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.3.0...v0.3.1) (2024-12-19)


### Bug Fixes

* check if tfvars file exists only if when it's expected ([#16](https://github.com/masterpointio/terraform-spacelift-automation/issues/16)) ([72c5a77](https://github.com/masterpointio/terraform-spacelift-automation/commit/72c5a773ba00952359f49b828fe25777f98a2214))
* include stack specific `before_init` even if tfvars disabled + adds initial tests 🎉 ([#13](https://github.com/masterpointio/terraform-spacelift-automation/issues/13)) ([9eb3cd4](https://github.com/masterpointio/terraform-spacelift-automation/commit/9eb3cd42e77e2c41307740142cc7c7b18b2b5b2e))
* pass github_enterprise.id to stacks ([#14](https://github.com/masterpointio/terraform-spacelift-automation/issues/14)) ([f4c6c1b](https://github.com/masterpointio/terraform-spacelift-automation/commit/f4c6c1b2ffca87de178fb8db6a19c552b9a9fbe8))

## [0.3.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.2.1...v0.3.0) (2024-12-18)


### Features

* allow default TF workspace usage ([8ccba9f](https://github.com/masterpointio/terraform-spacelift-automation/commit/8ccba9fb41791f0c8ba31b30fb20e89dd77360e4))

* support more spacelift settings: `enable_well_known_secret_masking` + `github_action_deploy`   ([df259b2](https://github.com/masterpointio/terraform-spacelift-automation/commit/df259b27fb6163e4d2dbc53f70624b6f6e80c2b5))

## Fixes

* Fixes drift detection precondition

## [0.2.1](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.2.0...v0.2.1) (2024-12-13)


### Bug Fixes

* common labels merge with stack labels ([b9e63ae](https://github.com/masterpointio/terraform-spacelift-automation/commit/b9e63ae4bbc020e285be543c1decb953f148a59b))

## [0.2.0](https://github.com/masterpointio/terraform-spacelift-automation/compare/v0.1.0...v0.2.0) (2024-11-14)


### Features

* adds CRabbit custom config ([e9b4889](https://github.com/masterpointio/terraform-spacelift-automation/commit/e9b4889f5d05e390903d01b4485a09c63c0f1af3))

## 0.1.0 (2024-11-11)

### Features

- initial testing ([b831715](https://github.com/masterpointio/terraform-spacelift-automation/commit/b831715cb84960d10e94e23e799eeab6b16656ce))
- support all root modules + add example ([ca711fa](https://github.com/masterpointio/terraform-spacelift-automation/commit/ca711fab4208d79a0870cb2d9e5799e2679f696b))

## [0.1.1](https://github.com/masterpointio/terraform-module-template/compare/0.1.0...v0.1.1) (2024-08-15)

### Bug Fixes

- remove markdown trailing whitespace ([d609646](https://github.com/masterpointio/terraform-module-template/commit/d6096463b916eb536603d4ca3b2f3315e3fec9f2))
- removes redundant editorconfig settings ([bbe0050](https://github.com/masterpointio/terraform-module-template/commit/bbe0050450cece8074f3d9ff5c3bd72ff01d8a1b))
