# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v2.2.3] - 2026-12-28
### :bug: Bug Fixes
- [`8a58678`](https://github.com/clouddrove/github-shared-workflows/commit/8a586789b6ef22f67cdad4f710a6be0000afcba5) - **terraform**: Wait longer and retry more on slow registry answers *(PR [#480](https://github.com/clouddrove/github-shared-workflows/pull/480) by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [v2.2.2] - 2026-12-28
### :bug: Bug Fixes
- [`6908643`](https://github.com/clouddrove/github-shared-workflows/commit/6908643babd026b31d0a43e765a71634faa99b46) - **drift**: Report resources deleted outside Terraform as drift *(PR [#478](https://github.com/clouddrove/github-shared-workflows/pull/478) by [@clouddrove-ci](https://github.com/clouddrove-ci))*
- [`b62a0cb`](https://github.com/clouddrove/github-shared-workflows/commit/b62a0cb5a90744085271ea959184088dbe6c7886) - **drift**: Match the drift issue by exact title in smurf-tf-drift *(PR [#479](https://github.com/clouddrove/github-shared-workflows/pull/479) by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [v2.2.1] - 2026-12-27
### :bug: Bug Fixes
- [`6ed91c8`](https://github.com/clouddrove/github-shared-workflows/commit/6ed91c86d9acb0161d1d07e644edd7ab7011297b) - **runners**: Add runs_on input to infracost and smurf-tf-drift *(PR [#477](https://github.com/clouddrove/github-shared-workflows/pull/477) by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [v2.2.0] - 2026-12-15
### :sparkles: New Features
- [`254e0f6`](https://github.com/clouddrove/github-shared-workflows/commit/254e0f62ad75a4c384c5208fff8df89714535349) - **terraform-test**: add optional terraform test step *(PR [#471](https://github.com/clouddrove/github-shared-workflows/pull/471) by [@vishwanath-acharya-cd](https://github.com/vishwanath-acharya-cd))*
  - :arrow_lower_right: *addresses issue [#465](https://github.com/clouddrove/github-shared-workflows/issues/465) opened by [@tf-bot](https://github.com/tf-bot)*
  - :arrow_lower_right: *addresses issue [#468](https://github.com/clouddrove/github-shared-workflows/issues/468) opened by [@tf-bot](https://github.com/tf-bot)*

### :bug: Bug Fixes
- [`8dec138`](https://github.com/clouddrove/github-shared-workflows/commit/8dec1385547f40d0768df22a09fa24af964de96c) - **tf-diff-checks**: make Azure secrets optional *(PR [#469](https://github.com/clouddrove/github-shared-workflows/pull/469) by [@hahirwar-cd](https://github.com/hahirwar-cd))*
- [`8c44923`](https://github.com/clouddrove/github-shared-workflows/commit/8c44923434cb80f2cb20d16daaab33c1077cd3a9) - **tf-workflows**: respect lockfiles and disable default provider upgrades *(PR [#467](https://github.com/clouddrove/github-shared-workflows/pull/467) by [@ruchit-cd](https://github.com/ruchit-cd))*


## [v2.1.9] - 2026-12-08
### :bug: Bug Fixes
- [`79b036b`](https://github.com/clouddrove/github-shared-workflows/commit/79b036bf7d5a5795618e1eb52163863a3638bb45) - **tf-drift**: match the drift issue by exact title, add drift_issue_title input *(PR [#466](https://github.com/clouddrove/github-shared-workflows/pull/466) by [@clouddrove-ci](https://github.com/clouddrove-ci))*
- [`eeb95c6`](https://github.com/clouddrove/github-shared-workflows/commit/eeb95c666b82dc411a4e8e3ca453528689760308) - **pr-checks**: prevent shell injection in pull-request title validation *(PR [#464](https://github.com/clouddrove/github-shared-workflows/pull/464) by [@hahirwar-cd](https://github.com/hahirwar-cd))*
  - :arrow_lower_right: *fixes issue [#438](https://github.com/clouddrove/github-shared-workflows/issues/438) opened by [@anmolnagpal](https://github.com/anmolnagpal)*


## [v2.1.8] - 2026-12-07
### :sparkles: New Features
- [`7e70346`](https://github.com/clouddrove/github-shared-workflows/commit/7e70346682dcd5f72edb407e76314489a71cec0a) - **smurf-tf**: auto_approve input to skip the approval step *(PR [#456](https://github.com/clouddrove/github-shared-workflows/pull/456) by [@clouddrove-ci](https://github.com/clouddrove-ci))*
- [`600c3ce`](https://github.com/clouddrove/github-shared-workflows/commit/600c3ce637c8bc80a2e61c9c33f0125fedb1ec98) - **tf-diff-checks**: add workflow permission to allow assuming aws oidc role *(PR [#458](https://github.com/clouddrove/github-shared-workflows/pull/458) by [@hahirwar-cd](https://github.com/hahirwar-cd))*

### :bug: Bug Fixes
- [`c766cbb`](https://github.com/clouddrove/github-shared-workflows/commit/c766cbba7ac7ca535b7bd0b5fd95c7264ed1f74c) - **smurf-tf-drift**: false drift detection and add env-specific alerts *(PR [#452](https://github.com/clouddrove/github-shared-workflows/pull/452) by [@sunnymor-cd](https://github.com/sunnymor-cd))*
- [`5ff85ae`](https://github.com/clouddrove/github-shared-workflows/commit/5ff85ae22e330b983d50f0dca797adfbd347192d) - **tf-diff-checks**: do not fail the PR when the target branch does not plan *(PR [#462](https://github.com/clouddrove/github-shared-workflows/pull/462) by [@tf-bot](https://github.com/tf-bot))*
- [`3012458`](https://github.com/clouddrove/github-shared-workflows/commit/3012458fe6e767494d350dcd7f6ad817aa9f5308) - auto-merge only patch and minor Dependabot updates after all checks pass *(PR [#463](https://github.com/clouddrove/github-shared-workflows/pull/463) by [@tf-bot](https://github.com/tf-bot))*
- [`7b34565`](https://github.com/clouddrove/github-shared-workflows/commit/7b345655b5babe3e7fa149b3e9cdb638ca9e87ac) - **auto-assignee**: handle fork PR permissions and external assignees *(PR [#459](https://github.com/clouddrove/github-shared-workflows/pull/459) by [@vishwanath-acharya-cd](https://github.com/vishwanath-acharya-cd))*


## [v2.1.7] - 2026-08-11
### :sparkles: New Features
- [`5a15692`](https://github.com/clouddrove/github-shared-workflows/commit/5a15692ae38a05cc3aa3b7ab6744add91e9b8591) - **naoru-ai**: add naoru AI failure diagnosis to core build/deploy workflows *(PR [#397](https://github.com/clouddrove/github-shared-workflows/pull/397) by [@clouddrove-ci](https://github.com/clouddrove-ci))*
- [`f6ef7e5`](https://github.com/clouddrove/github-shared-workflows/commit/f6ef7e54f3a1f4e2a05a66ed1a8702c07ae94346) - **registry-webhook-sync**: Introducing Terraform Registry webhook sync workflow 🚀  *(PR [#400](https://github.com/clouddrove/github-shared-workflows/pull/400) by [@clouddrove-ci](https://github.com/clouddrove-ci))*
- [`e6583a4`](https://github.com/clouddrove/github-shared-workflows/commit/e6583a4eb6c10299fd0537e2304544579f9beecb) - update tf-smurf shared workflow to support tfvars and non-tfvars deployments *(PR [#406](https://github.com/clouddrove/github-shared-workflows/pull/406) by [@kalyani-cd](https://github.com/kalyani-cd))*
- [`fa3d1e6`](https://github.com/clouddrove/github-shared-workflows/commit/fa3d1e67c55a67327f23e6af2e195c290c484458) - support Terraform execution with and without tfvars in tf-smurf workflow *(PR [#408](https://github.com/clouddrove/github-shared-workflows/pull/408) by [@kalyani-cd](https://github.com/kalyani-cd))*
- [`ed07c00`](https://github.com/clouddrove/github-shared-workflows/commit/ed07c00ef9232249b4d473588ff0573cbeaa9f07) - add smurf stf drift workflows and update workflow names to the new format *(PR [#409](https://github.com/clouddrove/github-shared-workflows/pull/409))*

### :bug: Bug Fixes
- [`52af4dd`](https://github.com/clouddrove/github-shared-workflows/commit/52af4dd15a24e48d757fe773416849d995396a3c) - **tf-checks**: load environment variables for Terraform checks *(PR [#415](https://github.com/clouddrove/github-shared-workflows/pull/415) by [@kalyani-cd](https://github.com/kalyani-cd))*
- [`4df0df2`](https://github.com/clouddrove/github-shared-workflows/commit/4df0df2f9b01542c5ff1927a88451972f53f682b) - stop pr_checks alias forwarding empty inputs as overrides *(PR [#417](https://github.com/clouddrove/github-shared-workflows/pull/417) by [@clouddrove-ci](https://github.com/clouddrove-ci))*

### :wrench: Chores
- [`e7f5acb`](https://github.com/clouddrove/github-shared-workflows/commit/e7f5acb4a950a8df0fdbde5e815019e0973abd21) - update smurf shared workflows for Docker, Helm, and Terraform, and update the documentation. *(PR [#405](https://github.com/clouddrove/github-shared-workflows/pull/405))*


## [v2.1.6] - 2026-05-20
### :bug: Bug Fixes
- [`ae83847`](https://github.com/clouddrove/github-shared-workflows/commit/ae83847a1a595206eca5f3a7ef19b21c2742002d) - **readme**: resolve Push-Readme failure caused by missing GitHub token auth *(PR [#388](https://github.com/clouddrove/github-shared-workflows/pull/388) by [@hahirwar-cd](https://github.com/hahirwar-cd))*
- [`55e9697`](https://github.com/clouddrove/github-shared-workflows/commit/55e9697c9ab5a4a7e13de6bb4818a8a2cd4123f6) - **readme**: update clouddrove/github-actions version to v9.0.4 *(PR [#389](https://github.com/clouddrove/github-shared-workflows/pull/389) by [@hahirwar-cd](https://github.com/hahirwar-cd))*
- [`5025509`](https://github.com/clouddrove/github-shared-workflows/commit/50255096656f373e131cdc946ae8fbd82960ff6f) - Run major tag workflow after changelog without duplicates *(PR [#390](https://github.com/clouddrove/github-shared-workflows/pull/390) by [@anket-cd](https://github.com/anket-cd))*


## [v2.1.4] - 2026-05-13
### :bug: Bug Fixes
- [`c165f93`](https://github.com/clouddrove/github-shared-workflows/commit/c165f939ce9ad3de94da8fc50b3368565bea4fda) - **readme**: update checkout version in readme.yml shared workflow *(PR [#378](https://github.com/clouddrove/github-shared-workflows/pull/378) by [@ruchit-cd](https://github.com/ruchit-cd))*
- [`4b2ff70`](https://github.com/clouddrove/github-shared-workflows/commit/4b2ff708285026c1211445c4acb213af1c6ff3ba) - **release-changelog**: update tag format in release changelog internal workflows *(PR [#379](https://github.com/clouddrove/github-shared-workflows/pull/379) by [@anket-cd](https://github.com/anket-cd))*
- [`4eea1cc`](https://github.com/clouddrove/github-shared-workflows/commit/4eea1ccdd2ab3528330746d2606392c0568b9bac) - remove invalid job dependency and update Smurf version *(PR [#383](https://github.com/clouddrove/github-shared-workflows/pull/383) by [@anket-cd](https://github.com/anket-cd))*


## [2.1.1] - 2026-03-16
### :sparkles: New Features
- [`f9ab1c2`](https://github.com/clouddrove/github-shared-workflows/commit/f9ab1c2430a95d69083cbc5309502a1fc0b5fbcd) - **tf-checks**: add role-to-assume support for AWS authentication in tf-checks workflow *(PR [#332](https://github.com/clouddrove/github-shared-workflows/pull/332) by [@ramnivas-cd](https://github.com/ramnivas-cd))*
- [`a26d1ab`](https://github.com/clouddrove/github-shared-workflows/commit/a26d1abb482f8615f50f54e3e5ca2b9ed0e349d4) - handle PR validation for forked repository contributions *(PR [#336](https://github.com/clouddrove/github-shared-workflows/pull/336) by [@anket-cd](https://github.com/anket-cd))*
- [`3f5f04a`](https://github.com/clouddrove/github-shared-workflows/commit/3f5f04aeaf2695df870f7e3fff6647ea685b8323) - Replace semantic PR action with fork-safe PR title validation *(PR [#337](https://github.com/clouddrove/github-shared-workflows/pull/337) by [@anket-cd](https://github.com/anket-cd))*
- [`e84897b`](https://github.com/clouddrove/github-shared-workflows/commit/e84897b38bb66b47925c80e5482c2e32ee76c26b) - **ci**: add workflow to update major version tag for shared workflows *(PR [#339](https://github.com/clouddrove/github-shared-workflows/pull/339) by [@anket-cd](https://github.com/anket-cd))*

### :bug: Bug Fixes
- [`3be9d9d`](https://github.com/clouddrove/github-shared-workflows/commit/3be9d9d050ad4620cb0e029b35e217540c7068f4) - **ci**: update PR validation workflow pr-checks.yml to use types, subjectPattern and validateSingleCommit inputs *(PR [#338](https://github.com/clouddrove/github-shared-workflows/pull/338) by [@hahirwar-cd](https://github.com/hahirwar-cd))*

### :construction_worker: Build System
- [`a631b4a`](https://github.com/clouddrove/github-shared-workflows/commit/a631b4aa65f9d29e3abfb779be2872ed2bf93c3b) - **deps**: bump docker/build-push-action from 6 to 7 *(PR [#333](https://github.com/clouddrove/github-shared-workflows/pull/333) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`997469c`](https://github.com/clouddrove/github-shared-workflows/commit/997469c290ba5baa6df86d2e3bd0b50c5fadafe0) - **deps**: bump docker/setup-buildx-action from 3.12.0 to 4.0.0 *(PR [#334](https://github.com/clouddrove/github-shared-workflows/pull/334) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`1c43f71`](https://github.com/clouddrove/github-shared-workflows/commit/1c43f71cb95be532a4ee848596eb73953dde517c) - **deps**: bump aws-actions/configure-aws-credentials from 5 to 6 *(PR [#335](https://github.com/clouddrove/github-shared-workflows/pull/335) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`98e51f8`](https://github.com/clouddrove/github-shared-workflows/commit/98e51f8fc9fbabf73d833dac950f39b511badf57) - **deps**: bump webfactory/ssh-agent from 0.9.1 to 0.10.0 *(PR [#341](https://github.com/clouddrove/github-shared-workflows/pull/341) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`c8b6f9c`](https://github.com/clouddrove/github-shared-workflows/commit/c8b6f9c13937799e42d22f7c2740da17aaf69e2e) - **deps**: bump slackapi/slack-github-action from 2 to 3 *(PR [#342](https://github.com/clouddrove/github-shared-workflows/pull/342) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`7bc2965`](https://github.com/clouddrove/github-shared-workflows/commit/7bc2965ff8f6b68db9402316dd5dd7498ec9c0e4) - **deps**: bump anthropics/claude-code-action from 1.0.51 to 1.0.72 *(PR [#343](https://github.com/clouddrove/github-shared-workflows/pull/343) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`9db6ce0`](https://github.com/clouddrove/github-shared-workflows/commit/9db6ce0e27e44d60dfb166a04f7ecddde842ec4f) - update CHANGELOG.md for 2.1.0 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*
- [`3231822`](https://github.com/clouddrove/github-shared-workflows/commit/3231822431947dffc1dc07bb21cb3b46ae7638a4) - refresh documentation for major version v2 *(PR [#340](https://github.com/clouddrove/github-shared-workflows/pull/340) by [@anket-cd](https://github.com/anket-cd))*


## [2.1.0] - 2026-03-06
### :sparkles: New Features
- [`0cdc55f`](https://github.com/clouddrove/github-shared-workflows/commit/0cdc55fad359fed037af4c0c96951f636da01957) - add reusable workflow to deploy images to Cloud Run with auto rollback *(PR [#307](https://github.com/clouddrove/github-shared-workflows/pull/307) by [@kalyani-cd](https://github.com/kalyani-cd))*
- [`1ada629`](https://github.com/clouddrove/github-shared-workflows/commit/1ada629b045ac9d58903b09992905a5a31396dcc) - add clens AWS audit reusable workflow *(commit by [@anmolnagpal](https://github.com/anmolnagpal))*

### :bug: Bug Fixes
- [`e075b2c`](https://github.com/clouddrove/github-shared-workflows/commit/e075b2c8f7a739fc1f2a0d13133abd16c943dec2) - **ci**: repair shared PR validation workflow and add pr_checks alias *(PR [#316](https://github.com/clouddrove/github-shared-workflows/pull/316) by [@anmolnagpal](https://github.com/anmolnagpal))*
- [`3343efe`](https://github.com/clouddrove/github-shared-workflows/commit/3343efe7e5ff41478bb9eb37ca4ca1c5df924ae4) - **tf-checks**: skip azure/login when AZURE_CREDENTIALS is not set *(PR [#317](https://github.com/clouddrove/github-shared-workflows/pull/317) by [@anmolnagpal](https://github.com/anmolnagpal))*
- [`521761c`](https://github.com/clouddrove/github-shared-workflows/commit/521761c1a5cf68d919980a2ed84b755182aeabfe) - remove secret check from conditional expressions *(PR [#318](https://github.com/clouddrove/github-shared-workflows/pull/318) by [@anmolnagpal](https://github.com/anmolnagpal))*
- [`32c193f`](https://github.com/clouddrove/github-shared-workflows/commit/32c193f59dc2bd0d9b8fc375eb323658e18cb40c) - rename security-stf-checks.yml to stf-checks.yml *(PR [#322](https://github.com/clouddrove/github-shared-workflows/pull/322) by [@anket-cd](https://github.com/anket-cd))*
- [`74df2ef`](https://github.com/clouddrove/github-shared-workflows/commit/74df2ef7327ca06f5f7ee4cc7727a6e8b87f0959) - resolve duplicate IDs and align branch version *(PR [#327](https://github.com/clouddrove/github-shared-workflows/pull/327) by [@anket-cd](https://github.com/anket-cd))*
- [`1a77be9`](https://github.com/clouddrove/github-shared-workflows/commit/1a77be93ccd008d6384fc78fb3d567c50cd963fd) - resolve conventional commit validation issue and skip label requirement for forked PRs *(PR [#331](https://github.com/clouddrove/github-shared-workflows/pull/331) by [@anket-cd](https://github.com/anket-cd))*

### :construction_worker: Build System
- [`a0627af`](https://github.com/clouddrove/github-shared-workflows/commit/a0627afed647242b83dca709730eede1c74e3317) - **deps**: bump anthropics/claude-code-action from 1.0.46 to 1.0.51 *(PR [#319](https://github.com/clouddrove/github-shared-workflows/pull/319) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`bd609ee`](https://github.com/clouddrove/github-shared-workflows/commit/bd609ee0d43afddcb0cfb08daad953056686a818) - **deps**: bump actions/upload-artifact from 4 to 6 *(PR [#320](https://github.com/clouddrove/github-shared-workflows/pull/320) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`53128e9`](https://github.com/clouddrove/github-shared-workflows/commit/53128e9bc79fcdc6acba280d4810660e8d2bed10) - **deps**: bump aws-actions/aws-cloudformation-github-deploy from 1 to 2 *(PR [#321](https://github.com/clouddrove/github-shared-workflows/pull/321) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`47dc456`](https://github.com/clouddrove/github-shared-workflows/commit/47dc456edbffb7953d682192bf85ae1bc7ee0083) - **deps**: bump google-github-actions/auth from 2 to 3 *(PR [#323](https://github.com/clouddrove/github-shared-workflows/pull/323) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`f6b4090`](https://github.com/clouddrove/github-shared-workflows/commit/f6b40904f029a7791853597f6b26716a59145918) - **deps**: bump google-github-actions/setup-gcloud from 2 to 3 *(PR [#324](https://github.com/clouddrove/github-shared-workflows/pull/324) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`62909fc`](https://github.com/clouddrove/github-shared-workflows/commit/62909fc10e105bba5cba4ff73b03c020b97789d4) - **deps**: bump actions/setup-python from 5 to 6 *(PR [#325](https://github.com/clouddrove/github-shared-workflows/pull/325) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`7cf7f7b`](https://github.com/clouddrove/github-shared-workflows/commit/7cf7f7b63ae01758cdcb3c7738d9e491c136ad63) - **deps**: bump actions/upload-artifact from 6 to 7 *(PR [#329](https://github.com/clouddrove/github-shared-workflows/pull/329) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`4f3a516`](https://github.com/clouddrove/github-shared-workflows/commit/4f3a5169f60dc5d2ac53949d9487f27d008ca9c8) - **deps**: bump actions/download-artifact from 7 to 8 *(PR [#330](https://github.com/clouddrove/github-shared-workflows/pull/330) by [@dependabot[bot]](https://github.com/apps/dependabot))*


## [2.0.0] - 2026-02-11

### ⚠️ BREAKING CHANGES

**This is a major release with significant breaking changes. Please review the breaking changes section below and migration instructions.**

#### Workflow File Renames

- **Terraform workflows:** All `terraform-*` workflows renamed to `tf-*`
  - `terraform-checks.yml` → `tf-checks.yml`
  - `terraform-drift.yml` → `tf-drift.yml`
  - `terraform-lint.yml` → `tf-lint.yml`
  - `terraform-monorepo-tag-release.yml` → `tf-monorepo-tag-release.yml`
  - `terraform-pr-checks.yml` → `tf-pr-checks.yml`
  - `terraform-smurf.yml` → `smurf-tf-woorkflow.yml`
  - `terraform-workflow.yml` → `tf-workflow.yml`

- **CloudFormation workflows:** All `cloudformation-*` workflows renamed to `cf-*`
  - `cloudformation-deploy.yml` → `cf-deploy.yml`
  - `cloudformation-deploy-stackset.yml` → `cf-deploy-stackset.yml`
  - `cloudformation-lint.yml` → `cf-lint.yml`

- **YAML lint workflows:** All `yl-*` workflows renamed to `yml-*`
  - `yl-lint.yml` → `yml-lint.yml`
  - `yl-lint-internal.yml` → `yml-lint-internal.yml`

- **PR workflows:** Renamed for consistency
  - `lock.yml` → `pr-lock.yml`
  - `auto_merge.yml` → `pr-auto-merge.yml`
  - `auto_assignee.yml` → `pr-auto-assignee.yml`

#### Workflow Merges

- **Merged `tf-checks.yml` and `tf-tf-checks.yml`** into unified `tf-checks.yml`
  - New inputs: `enable_version_check`, `enable_plan`
  - See migration examples in the breaking changes section above

- **Merged `tf-workflow.yml` and `tf-workflow-target.yml`** into unified `tf-workflow.yml`
  - New inputs: `target`, `target_file` for optional targeting
  - See migration examples in the breaking changes section above

#### Documentation Changes

- All documentation files renamed to match workflow names
- Removed numbered prefixes from documentation files
- Updated all internal links and references

### ✨ Added

- **CI/CD Pipeline** - Comprehensive workflow validation and testing (`ci.yml`)
  - YAML syntax validation
  - YAML linting with custom rules
  - Workflow structure validation
  - Security scanning (TFSec, Checkov, secret detection)
  - Documentation validation
  - Naming convention enforcement
  - Actionlint integration
  - Deprecated actions detection

- **Enhanced Documentation**
  - Comprehensive breaking changes documented in CHANGELOG.md
  - Created `QUICKSTART.md` - Quick start guide for common use cases
  - Created `BEST_PRACTICES.md` - Workflow best practices guide
  - Created `ROADMAP.md` - Future development roadmap
  - Created `CONTRIBUTING.md` - Contribution guidelines
  - Created `WORKFLOW_CATALOG.md` - Complete workflow index
  - Created `IMPROVEMENTS_SUMMARY.md` - Repository improvements summary
  - Enhanced issue templates (bug report, feature request, workflow request)
  - Created pull request template
  - Created security policy

- **Repository Improvements**
  - Prefix-based naming convention for all workflows
  - Alphabetical organization by category
  - Enhanced README with badges, statistics, and featured workflows
  - Improved discoverability and SEO

### 🔄 Changed

- **Workflow Organization**
  - All workflows now follow consistent prefix-based naming
  - Improved categorization and discoverability
  - Better alignment with GitHub Actions best practices

- **Documentation Structure**
  - Consistent naming across workflows and documentation
  - Enhanced examples and use cases
  - Improved cross-references and links

### 📚 Documentation

- Added comprehensive documentation for `yml-lint.yml` and `yml-lint-internal.yml`
- Updated all workflow documentation to reflect new names
- Enhanced examples and migration guides

### 🔗 Migration Resources

- **Breaking Changes** - See version 2.0.0 section above for detailed breaking changes and migration guide
- **[QUICKSTART.md](./QUICKSTART.md)** - Updated examples with new workflow names
- **[WORKFLOW_CATALOG.md](./WORKFLOW_CATALOG.md)** - Complete workflow reference

---

## [1.4.2] - 2026-02-11
### :sparkles: New Features
- [`b9dc651`](https://github.com/clouddrove/github-shared-workflows/commit/b9dc651c54f1f76733a2c18f60583a7bac900ed7) - enable terraform plan output in PR comments *(PR [#298](https://github.com/clouddrove/github-shared-workflows/pull/298) by [@sunnymor-cd](https://github.com/sunnymor-cd))*
- [`6e85578`](https://github.com/clouddrove/github-shared-workflows/commit/6e85578b426abd16b9885043d69096987c7ae4b1) - improve terraform plan approval visibility *(PR [#303](https://github.com/clouddrove/github-shared-workflows/pull/303) by [@sunnymor-cd](https://github.com/sunnymor-cd))*
- [`da18bb9`](https://github.com/clouddrove/github-shared-workflows/commit/da18bb9078b28066f6bc335d02271b9b404d3723) - **actions**: add reusable gitleaks PR scan workflow *(PR [#311](https://github.com/clouddrove/github-shared-workflows/pull/311) by [@anmolnagpal](https://github.com/anmolnagpal))*

### :construction_worker: Build System
- [`e60ad3e`](https://github.com/clouddrove/github-shared-workflows/commit/e60ad3e27b0c3235ac9024e3b15dd7da659db31c) - **deps**: bump lewagon/wait-on-check-action from 1.4.1 to 1.5.0 *(PR [#300](https://github.com/clouddrove/github-shared-workflows/pull/300) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`3d7e798`](https://github.com/clouddrove/github-shared-workflows/commit/3d7e798606b496d2236e8e84340bc3a9c97bf5e9) - **deps**: bump anthropics/claude-code-action from 1.0.30 to 1.0.34 *(PR [#301](https://github.com/clouddrove/github-shared-workflows/pull/301) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`cac7abe`](https://github.com/clouddrove/github-shared-workflows/commit/cac7abef9a3f6e31e44949c3e0c277b1a9e7f0e2) - **deps**: bump webiny/action-conventional-commits from 1.3.0 to 1.3.1 *(PR [#302](https://github.com/clouddrove/github-shared-workflows/pull/302) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`6138654`](https://github.com/clouddrove/github-shared-workflows/commit/6138654b46a830e766391093319b8ef0756b51ef) - **deps**: bump google-github-actions/run-gemini-cli from 0.1.18 to 0.1.20 *(PR [#304](https://github.com/clouddrove/github-shared-workflows/pull/304) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`0840c46`](https://github.com/clouddrove/github-shared-workflows/commit/0840c4679954edd6c44d6feae8d0898ee331a0da) - **deps**: bump anthropics/claude-code-action from 1.0.34 to 1.0.41 *(PR [#305](https://github.com/clouddrove/github-shared-workflows/pull/305) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`88efd77`](https://github.com/clouddrove/github-shared-workflows/commit/88efd7724e007c8f721a219498be29e0c9ad471b) - **deps**: bump appleboy/ssh-action from 1.2.4 to 1.2.5 *(PR [#306](https://github.com/clouddrove/github-shared-workflows/pull/306) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`312491e`](https://github.com/clouddrove/github-shared-workflows/commit/312491ee7402f77683c935dd257357f88fa72999) - **deps**: bump anthropics/claude-code-action from 1.0.41 to 1.0.46 *(PR [#309](https://github.com/clouddrove/github-shared-workflows/pull/309) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`bd958ea`](https://github.com/clouddrove/github-shared-workflows/commit/bd958ead76ac7c72acf4976c244c47eef89c84f7) - **deps**: bump aws-actions/configure-aws-credentials from 5 to 6 *(PR [#308](https://github.com/clouddrove/github-shared-workflows/pull/308) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`019bc23`](https://github.com/clouddrove/github-shared-workflows/commit/019bc23daf7a113663c5c5c4dc2540b2b2eb8c0b) - update CHANGELOG.md for 1.4.1 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.4.1] - 2026-01-19
### :sparkles: New Features
- [`5c86710`](https://github.com/clouddrove/github-shared-workflows/commit/5c86710d98f96c4b2b3c55de0189b829d00a32b9) - Updated Tag Release Workflow *(PR [#244](https://github.com/clouddrove/github-shared-workflows/pull/244) by [@vedant-cd](https://github.com/vedant-cd))*
- [`a57eb7a`](https://github.com/clouddrove/github-shared-workflows/commit/a57eb7a2e5001e9f00155465a6687398306bebe7) - added suport for azure checks for auto merge workflow *(PR [#253](https://github.com/clouddrove/github-shared-workflows/pull/253) by [@dverma-cd](https://github.com/dverma-cd))*
- [`92445e8`](https://github.com/clouddrove/github-shared-workflows/commit/92445e88f923b83727d75382c2d72a1ee81a5ef4) - add Gemini AI-powered PR code review workflow and docs *(PR [#247](https://github.com/clouddrove/github-shared-workflows/pull/247) by [@Sunny-Mor](https://github.com/Sunny-Mor))*

### :bug: Bug Fixes
- [`2e66979`](https://github.com/clouddrove/github-shared-workflows/commit/2e6697954c07e0e7a18ca2d790ceab0400fe863e) - Remove deprecated variables and update workflow permissions for … *(PR [#235](https://github.com/clouddrove/github-shared-workflows/pull/235) by [@pendharevaibhav-cd](https://github.com/pendharevaibhav-cd))*
- [`4e18b40`](https://github.com/clouddrove/github-shared-workflows/commit/4e18b40e6eb7ab1870eb1017fa4adb29e8e4972c) - updated alert template *(PR [#239](https://github.com/clouddrove/github-shared-workflows/pull/239) by [@pranaydeokar-cd](https://github.com/pranaydeokar-cd))*
- [`5781f24`](https://github.com/clouddrove/github-shared-workflows/commit/5781f245e67bef074fc2ae416fd7c93b447a2ebe) - Updated Release Condition Logic *(PR [#246](https://github.com/clouddrove/github-shared-workflows/pull/246) by [@vedant-cd](https://github.com/vedant-cd))*
- [`75b06c7`](https://github.com/clouddrove/github-shared-workflows/commit/75b06c7602e895cc45f03d6718840954b35762c8) - auto-merge workflow trailing space *(PR [#295](https://github.com/clouddrove/github-shared-workflows/pull/295) by [@sunnymor-cd](https://github.com/sunnymor-cd))*

### :construction_worker: Build System
- [`cb5845f`](https://github.com/clouddrove/github-shared-workflows/commit/cb5845f3902cd39ced927ab3724edf53c79423dd) - **deps**: bump anthropics/claude-code-action from 1.pre.dev to 1.0.3 *(PR [#236](https://github.com/clouddrove/github-shared-workflows/pull/236) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`e2d4370`](https://github.com/clouddrove/github-shared-workflows/commit/e2d4370b3b3126f62939d0791c4ebe271add53cc) - **deps**: bump google-github-actions/auth from 2 to 3 *(PR [#237](https://github.com/clouddrove/github-shared-workflows/pull/237) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`9d6597e`](https://github.com/clouddrove/github-shared-workflows/commit/9d6597ec31492f60e53aadac01eb1592b0dddf60) - **deps**: bump actions/checkout from 4 to 5 *(PR [#238](https://github.com/clouddrove/github-shared-workflows/pull/238) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`4af549d`](https://github.com/clouddrove/github-shared-workflows/commit/4af549d9c050fa05656ecca5eadf2e9c53540d92) - **deps**: bump aws-actions/configure-aws-credentials from 4 to 5 *(PR [#241](https://github.com/clouddrove/github-shared-workflows/pull/241) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`84eb63b`](https://github.com/clouddrove/github-shared-workflows/commit/84eb63b46e5412f1eec544274301866c7d08a55c) - **deps**: bump actions/setup-python from 5 to 6 *(PR [#242](https://github.com/clouddrove/github-shared-workflows/pull/242) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`9731ac6`](https://github.com/clouddrove/github-shared-workflows/commit/9731ac6496c436c5549dc865b6b85e9ea59261e9) - **deps**: bump actions/github-script from 7 to 8 *(PR [#243](https://github.com/clouddrove/github-shared-workflows/pull/243) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`b73b694`](https://github.com/clouddrove/github-shared-workflows/commit/b73b6940630da7fc83d21c6369d75b98297489b9) - updated syntax for workflow (terraform-difference) *(PR [#245](https://github.com/clouddrove/github-shared-workflows/pull/245) by [@rmalvia-cd](https://github.com/rmalvia-cd))*
- [`e2d672b`](https://github.com/clouddrove/github-shared-workflows/commit/e2d672b84a2bebc18796dec6ff4dfede06519fdc) - **deps**: bump actions/stale from 9 to 10 *(PR [#248](https://github.com/clouddrove/github-shared-workflows/pull/248) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`63feb55`](https://github.com/clouddrove/github-shared-workflows/commit/63feb555e632518df7917f3bdc46a1454079ce53) - **deps**: bump anthropics/claude-code-action from 1.0.3 to 1.0.7 *(PR [#249](https://github.com/clouddrove/github-shared-workflows/pull/249) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`7d6c5c7`](https://github.com/clouddrove/github-shared-workflows/commit/7d6c5c73ec7ad3b4aa8ce6efa4f07d71a65d7ca5) - **deps**: bump anthropics/claude-code-action from 1.0.7 to 1.0.8 *(PR [#252](https://github.com/clouddrove/github-shared-workflows/pull/252) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`3161820`](https://github.com/clouddrove/github-shared-workflows/commit/3161820b0dfcb858c5a552c26cef5e0fb39e331b) - **deps**: bump lewagon/wait-on-check-action from 1.4.0 to 1.4.1 *(PR [#256](https://github.com/clouddrove/github-shared-workflows/pull/256) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`813593c`](https://github.com/clouddrove/github-shared-workflows/commit/813593cbd5d9f4bbdb155c1b1eca6251906cd9a9) - **deps**: bump anthropics/claude-code-action from 1.0.8 to 1.0.9 *(PR [#257](https://github.com/clouddrove/github-shared-workflows/pull/257) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`776f3f6`](https://github.com/clouddrove/github-shared-workflows/commit/776f3f64e7d0de4ee3d38b1858b025bf200c4e27) - **deps**: bump actions/checkout from 4 to 5 *(PR [#258](https://github.com/clouddrove/github-shared-workflows/pull/258) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`29e73d8`](https://github.com/clouddrove/github-shared-workflows/commit/29e73d892f794ac70f3c2ece32c783f3aa5031c5) - **deps**: bump terraform-linters/setup-tflint from 5 to 6 *(PR [#259](https://github.com/clouddrove/github-shared-workflows/pull/259) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`905a091`](https://github.com/clouddrove/github-shared-workflows/commit/905a0917a0395a199de5c931bffacf0a131e7a3f) - **deps**: bump actions/github-script from 6 to 8 *(PR [#260](https://github.com/clouddrove/github-shared-workflows/pull/260) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`27c5d38`](https://github.com/clouddrove/github-shared-workflows/commit/27c5d38e8e6c724ebad7bac1fb6186175a75acb7) - **deps**: bump anthropics/claude-code-action from 1.0.9 to 1.0.10 *(PR [#261](https://github.com/clouddrove/github-shared-workflows/pull/261) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`309d776`](https://github.com/clouddrove/github-shared-workflows/commit/309d7764f57b2e835b0bb66ea790df6615fce9c2) - **deps**: bump anthropics/claude-code-action from 1.0.10 to 1.0.12 *(PR [#262](https://github.com/clouddrove/github-shared-workflows/pull/262) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`dbdcd41`](https://github.com/clouddrove/github-shared-workflows/commit/dbdcd41d893bf8a1fcdbf6d041ad2ce70945ea95) - **deps**: bump peter-evans/create-or-update-comment from 4 to 5 *(PR [#263](https://github.com/clouddrove/github-shared-workflows/pull/263) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`9f4856a`](https://github.com/clouddrove/github-shared-workflows/commit/9f4856a58cc49aea1694a78c8940d285ac912650) - **deps**: bump github/codeql-action from 3 to 4 *(PR [#264](https://github.com/clouddrove/github-shared-workflows/pull/264) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`249ecff`](https://github.com/clouddrove/github-shared-workflows/commit/249ecff41618fd37a9775ada7a5ad383fc7ac65e) - **deps**: bump google-github-actions/run-gemini-cli from 0.1.12 to 0.1.13 *(PR [#265](https://github.com/clouddrove/github-shared-workflows/pull/265) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`94b7ed1`](https://github.com/clouddrove/github-shared-workflows/commit/94b7ed1622713125bd893cb84a559a06de21a901) - **deps**: bump stefanzweifel/git-auto-commit-action from 6 to 7 *(PR [#266](https://github.com/clouddrove/github-shared-workflows/pull/266) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`dbbc478`](https://github.com/clouddrove/github-shared-workflows/commit/dbbc478bcd6ee516b6e817e1012c036ff8bcaec2) - **deps**: bump anthropics/claude-code-action from 1.0.12 to 1.0.13 *(PR [#267](https://github.com/clouddrove/github-shared-workflows/pull/267) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`630d8e5`](https://github.com/clouddrove/github-shared-workflows/commit/630d8e530c0d09886be15d4b70670c7cb6bb5e3b) - **deps**: bump anthropics/claude-code-action from 1.0.13 to 1.0.14 *(PR [#268](https://github.com/clouddrove/github-shared-workflows/pull/268) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`66beba9`](https://github.com/clouddrove/github-shared-workflows/commit/66beba90eec9dbc8ca29f1ebe31fb234b3e11183) - **deps**: bump actions/download-artifact from 5 to 6 *(PR [#269](https://github.com/clouddrove/github-shared-workflows/pull/269) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`a19f8b5`](https://github.com/clouddrove/github-shared-workflows/commit/a19f8b5a55065fded8e2d090aff50d94e316dc3b) - **deps**: bump actions/upload-artifact from 4 to 5 *(PR [#270](https://github.com/clouddrove/github-shared-workflows/pull/270) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`c17fc6f`](https://github.com/clouddrove/github-shared-workflows/commit/c17fc6f1b25c2b38871873210a6a77dd03411b52) - **deps**: bump google-github-actions/run-gemini-cli from 0.1.13 to 0.1.14 *(PR [#272](https://github.com/clouddrove/github-shared-workflows/pull/272) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`3b61f6c`](https://github.com/clouddrove/github-shared-workflows/commit/3b61f6c472e49ecfef7372dac0b4158b429c863f) - **deps**: bump anthropics/claude-code-action from 1.0.14 to 1.0.16 *(PR [#271](https://github.com/clouddrove/github-shared-workflows/pull/271) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`b8e01d5`](https://github.com/clouddrove/github-shared-workflows/commit/b8e01d5b5d5ca45b599fdedddc786caf679429dd) - **deps**: bump appleboy/ssh-action from 1.2.2 to 1.2.3 *(PR [#273](https://github.com/clouddrove/github-shared-workflows/pull/273) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`a49ad93`](https://github.com/clouddrove/github-shared-workflows/commit/a49ad9320233d4ea2bdff9a490d1b117f13a408f) - **deps**: bump google-github-actions/run-gemini-cli from 0.1.14 to 0.1.15 *(PR [#274](https://github.com/clouddrove/github-shared-workflows/pull/274) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`fbff856`](https://github.com/clouddrove/github-shared-workflows/commit/fbff8565a2999d2566e45edcc1bcc69aadb6c258) - **deps**: bump anthropics/claude-code-action from 1.0.16 to 1.0.20 *(PR [#275](https://github.com/clouddrove/github-shared-workflows/pull/275) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`8977e34`](https://github.com/clouddrove/github-shared-workflows/commit/8977e341ac1c31cddfaa57816764623b8a18dbea) - **deps**: bump actions/checkout from 5 to 6 *(PR [#276](https://github.com/clouddrove/github-shared-workflows/pull/276) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`cb82ee3`](https://github.com/clouddrove/github-shared-workflows/commit/cb82ee3a6802a3bedd2d525ec9a246c687880f1f) - **deps**: bump actions/cache from 4 to 5 *(PR [#279](https://github.com/clouddrove/github-shared-workflows/pull/279) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`04ddba3`](https://github.com/clouddrove/github-shared-workflows/commit/04ddba3a638459d10812342d287b02d34a99dbe5) - **deps**: bump anthropics/claude-code-action from 1.0.20 to 1.0.23 *(PR [#280](https://github.com/clouddrove/github-shared-workflows/pull/280) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`d12218f`](https://github.com/clouddrove/github-shared-workflows/commit/d12218f1a495e92cd2566bacafd769bc5dc0f389) - **deps**: bump google-github-actions/run-gemini-cli from 0.1.15 to 0.1.16 *(PR [#281](https://github.com/clouddrove/github-shared-workflows/pull/281) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`c49028b`](https://github.com/clouddrove/github-shared-workflows/commit/c49028b73e21ce4df15532db46fbc147caa114e2) - **deps**: bump int128/diff-action from 1 to 2 *(PR [#285](https://github.com/clouddrove/github-shared-workflows/pull/285) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`380af44`](https://github.com/clouddrove/github-shared-workflows/commit/380af44331be83e39c355a0cd410b4c58608de1a) - **deps**: bump appleboy/ssh-action from 1.2.3 to 1.2.4 *(PR [#286](https://github.com/clouddrove/github-shared-workflows/pull/286) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`f2244d1`](https://github.com/clouddrove/github-shared-workflows/commit/f2244d1f0f910bc8d78d4e300fe65e6d360dbc95) - **deps**: bump actions/checkout from 5 to 6 *(PR [#287](https://github.com/clouddrove/github-shared-workflows/pull/287) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`00165e1`](https://github.com/clouddrove/github-shared-workflows/commit/00165e171c0448ef7d6d4a58f3fcd3c1352f6d03) - **deps**: bump google-github-actions/run-gemini-cli from 0.1.16 to 0.1.18 *(PR [#289](https://github.com/clouddrove/github-shared-workflows/pull/289) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`0d9a2a7`](https://github.com/clouddrove/github-shared-workflows/commit/0d9a2a7e66e03e9feef45d2d933f5a05b1cc443c) - **deps**: bump docker/setup-buildx-action from 3.11.1 to 3.12.0 *(PR [#290](https://github.com/clouddrove/github-shared-workflows/pull/290) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`406d897`](https://github.com/clouddrove/github-shared-workflows/commit/406d8970422b3d7ddefc621f6a7ec4db5d09ac27) - **deps**: bump anthropics/claude-code-action from 1.0.23 to 1.0.27 *(PR [#291](https://github.com/clouddrove/github-shared-workflows/pull/291) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`3ec9f8e`](https://github.com/clouddrove/github-shared-workflows/commit/3ec9f8ebc5f04ec6c3e01dbbe25e003a014f7f19) - **deps**: bump actions/download-artifact from 6 to 7 *(PR [#294](https://github.com/clouddrove/github-shared-workflows/pull/294) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`f01817b`](https://github.com/clouddrove/github-shared-workflows/commit/f01817b590cab1fa9bf3a4850964850b32d1bb86) - **deps**: bump dessant/lock-threads from 5 to 6 *(PR [#293](https://github.com/clouddrove/github-shared-workflows/pull/293) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`b96221f`](https://github.com/clouddrove/github-shared-workflows/commit/b96221f754688f96dfaddb669cdf6f5cdecd8f83) - **deps**: bump actions/upload-artifact from 5 to 6 *(PR [#292](https://github.com/clouddrove/github-shared-workflows/pull/292) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`12f0c9a`](https://github.com/clouddrove/github-shared-workflows/commit/12f0c9ade75f66c5ede3542ec9addd3d6590431a) - **deps**: bump anthropics/claude-code-action from 1.0.27 to 1.0.29 *(PR [#296](https://github.com/clouddrove/github-shared-workflows/pull/296) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`966f901`](https://github.com/clouddrove/github-shared-workflows/commit/966f9015aa0e126ff7035d4b33bc646a4abb4bb1) - **deps**: bump anthropics/claude-code-action from 1.0.29 to 1.0.30 *(PR [#297](https://github.com/clouddrove/github-shared-workflows/pull/297) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`8818b41`](https://github.com/clouddrove/github-shared-workflows/commit/8818b410ffc431869b42cf27d284950ff5e4e91a) - update CHANGELOG.md for 1.4.0 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.4.0] - 2025-08-26
### :sparkles: New Features
- [`09c2f96`](https://github.com/clouddrove/github-shared-workflows/commit/09c2f962e18248c8b25ae3361d07d11b2b6845c9) - add plan_only input to support only terraform-plan *(PR [#218](https://github.com/clouddrove/github-shared-workflows/pull/218) by [@h1manshu98](https://github.com/h1manshu98))*

### :bug: Bug Fixes
- [`05e9ff8`](https://github.com/clouddrove/github-shared-workflows/commit/05e9ff857e4ed36da72abfb19d58b369b8929633) - yamllint line-length warning *(PR [#233](https://github.com/clouddrove/github-shared-workflows/pull/233) by [@Sunny-Mor](https://github.com/Sunny-Mor))*

### :construction_worker: Build System
- [`aeb4d18`](https://github.com/clouddrove/github-shared-workflows/commit/aeb4d186a34519d4cba9f889d5a5c63039fcd188) - **deps**: bump actions/download-artifact from 4 to 5 *(PR [#223](https://github.com/clouddrove/github-shared-workflows/pull/223) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`2df2912`](https://github.com/clouddrove/github-shared-workflows/commit/2df29121d59f71d8f9aa478d5687f1206c2ec000) - **deps**: bump amannn/action-semantic-pull-request from 5.5.3 to 6.0.1 *(PR [#227](https://github.com/clouddrove/github-shared-workflows/pull/227) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`badc616`](https://github.com/clouddrove/github-shared-workflows/commit/badc6163af38e1aa02d7f7b01c5920e2fd5ad6ce) - **deps**: bump actions/checkout from 2 to 5 *(PR [#226](https://github.com/clouddrove/github-shared-workflows/pull/226) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`debfa54`](https://github.com/clouddrove/github-shared-workflows/commit/debfa54f1825be93263454df663db35bfaf4d734) - **deps**: bump terraform-linters/setup-tflint from 4 to 5 *(PR [#225](https://github.com/clouddrove/github-shared-workflows/pull/225) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`43ede0b`](https://github.com/clouddrove/github-shared-workflows/commit/43ede0bdf74941f12d4aa014b310b018f263a18d) - **deps**: bump actions/checkout from 4 to 5 *(PR [#231](https://github.com/clouddrove/github-shared-workflows/pull/231) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`32ebacd`](https://github.com/clouddrove/github-shared-workflows/commit/32ebacd69940e74f60576415b07abc73cf434422) - **deps**: bump amannn/action-semantic-pull-request from 6.0.1 to 6.1.1 *(PR [#232](https://github.com/clouddrove/github-shared-workflows/pull/232) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`e7c8a32`](https://github.com/clouddrove/github-shared-workflows/commit/e7c8a32c6f0b4b7813d9b0899c5b383fabb86a9d) - update CHANGELOG.md for 1.3.9 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.9] - 2025-08-08
### :sparkles: New Features
- [`242de46`](https://github.com/clouddrove/github-shared-workflows/commit/242de46a0db0c86706c5c35f61d8450428ab1ca5) - Release new tag v1.1.1 *(PR [#202](https://github.com/clouddrove/github-shared-workflows/pull/202) by [@AnketCloudDrove](https://github.com/AnketCloudDrove))*
- [`3410da2`](https://github.com/clouddrove/github-shared-workflows/commit/3410da2114d05b5e08e44e28747fc7729c7cf4b8) - updated helm shared workflow for kubediagram *(PR [#208](https://github.com/clouddrove/github-shared-workflows/pull/208) by [@Kkhandale2024](https://github.com/Kkhandale2024))*
- [`cc90004`](https://github.com/clouddrove/github-shared-workflows/commit/cc90004fe5cd6c3bbbf8993e62d19c698aee1f2c) - add Azure support and AWS OIDC role config to tf-checks workflow *(PR [#217](https://github.com/clouddrove/github-shared-workflows/pull/217) by [@h1manshu98](https://github.com/h1manshu98))*

### :bug: Bug Fixes
- [`a642d51`](https://github.com/clouddrove/github-shared-workflows/commit/a642d51c1a82b9cb29a221c3205ed7841737fb4e) - Added emoji's in all shared workflows *(PR [#219](https://github.com/clouddrove/github-shared-workflows/pull/219) by [@ruchit-sharma09](https://github.com/ruchit-sharma09))*

### :construction_worker: Build System
- [`16877a5`](https://github.com/clouddrove/github-shared-workflows/commit/16877a500e4e1b1b611f6fcc83859478483a374c) - **deps**: bump clouddrove/smurf from 1.1.1 to 1.1.2 *(PR [#204](https://github.com/clouddrove/github-shared-workflows/pull/204) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`77ac669`](https://github.com/clouddrove/github-shared-workflows/commit/77ac669ec939e51b9d1ff10dd0b544af22dc3cee) - **deps**: bump dflook/terraform-fmt-check from 1 to 2 *(PR [#205](https://github.com/clouddrove/github-shared-workflows/pull/205) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`3bb6f6b`](https://github.com/clouddrove/github-shared-workflows/commit/3bb6f6b4e5b9dee1bed9ea72730f321d65837ee8) - **deps**: bump dflook/terraform-validate from 1 to 2 *(PR [#206](https://github.com/clouddrove/github-shared-workflows/pull/206) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`8cd9037`](https://github.com/clouddrove/github-shared-workflows/commit/8cd90378e92b694232fc3900082a1453ee22ae36) - **deps**: bump stefanzweifel/git-auto-commit-action from 5 to 6 *(PR [#210](https://github.com/clouddrove/github-shared-workflows/pull/210) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`7a1abc0`](https://github.com/clouddrove/github-shared-workflows/commit/7a1abc068e173e911cd1b25117071dce0876f561) - **deps**: bump docker/setup-buildx-action from 3.10.0 to 3.11.1 *(PR [#211](https://github.com/clouddrove/github-shared-workflows/pull/211) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`e0108cf`](https://github.com/clouddrove/github-shared-workflows/commit/e0108cf149c6318c359d8789a05ec7cb85a7f55a) - **deps**: bump lewagon/wait-on-check-action from 1.3.4 to 1.4.0 *(PR [#212](https://github.com/clouddrove/github-shared-workflows/pull/212) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`aa0094f`](https://github.com/clouddrove/github-shared-workflows/commit/aa0094fee4da8632531540eccd8bdb1ce6338b22) - update CHANGELOG.md for 1.3.8 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.8] - 2025-05-20
### :sparkles: New Features
- [`99a0037`](https://github.com/clouddrove/github-shared-workflows/commit/99a003718ac89d82aa95e9e124073721b1ca9f53) - changed smurf tag to 1.1.0 *(PR [#201](https://github.com/clouddrove/github-shared-workflows/pull/201) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :construction_worker: Build System
- [`993a391`](https://github.com/clouddrove/github-shared-workflows/commit/993a391fa7be540f9b370783cfcfd7488b19c69b) - **deps**: bump hashicorp/setup-terraform from 2 to 3 *(PR [#200](https://github.com/clouddrove/github-shared-workflows/pull/200) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`4aad8de`](https://github.com/clouddrove/github-shared-workflows/commit/4aad8de151eacf4313bbb2bd217ad4506f6e059f) - update CHANGELOG.md for 1.3.7 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.7] - 2025-05-07
### :sparkles: New Features
- [`b954a4f`](https://github.com/clouddrove/github-shared-workflows/commit/b954a4f1dde6dd52575ea05a09ea0ffac0f88167) - passed target environment from inputs *(PR [#195](https://github.com/clouddrove/github-shared-workflows/pull/195) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`00011b8`](https://github.com/clouddrove/github-shared-workflows/commit/00011b8cc7777d0016126c43b0af1c0d5c4bd500) - changes variable type *(PR [#196](https://github.com/clouddrove/github-shared-workflows/pull/196) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`c1b854b`](https://github.com/clouddrove/github-shared-workflows/commit/c1b854babfcc979452c3462c00a2b29724138116) - added looping logic for helm dependency *(PR [#199](https://github.com/clouddrove/github-shared-workflows/pull/199) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :construction_worker: Build System
- [`49ee794`](https://github.com/clouddrove/github-shared-workflows/commit/49ee7943dda1282462f2d118d46a38f46d95fa8b) - **deps**: bump webfactory/ssh-agent from 0.9.0 to 0.9.1 *(PR [#191](https://github.com/clouddrove/github-shared-workflows/pull/191) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`6445dad`](https://github.com/clouddrove/github-shared-workflows/commit/6445dada4a1ab38b6178548508c44268705c5fb0) - update CHANGELOG.md for 1.3.6 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.6] - 2025-04-30
### :sparkles: New Features
- [`37c6447`](https://github.com/clouddrove/github-shared-workflows/commit/37c6447da54e0b9c5fea3abe0c3fcaa93269ebe4) - added functionality to clone private repos in terraform source *(PR [#187](https://github.com/clouddrove/github-shared-workflows/pull/187) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :memo: Documentation Changes
- [`9afe2a7`](https://github.com/clouddrove/github-shared-workflows/commit/9afe2a76fb8a5fa1d2d130db9fac6f0a54769afa) - update CHANGELOG.md for 1.3.5 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.5] - 2025-04-30
### :sparkles: New Features
- [`770b422`](https://github.com/clouddrove/github-shared-workflows/commit/770b422758d4f99292c2db4cca45365a33d35431) - called v1.0.9 smurf tag *(PR [#190](https://github.com/clouddrove/github-shared-workflows/pull/190) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`e6a9756`](https://github.com/clouddrove/github-shared-workflows/commit/e6a9756f3a8ba0eb6ea02c8f8b13c99e58caa7a5) - add functionality to conditionally create environment  If no environment is passed, no environment will be created. *(PR [#188](https://github.com/clouddrove/github-shared-workflows/pull/188) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :memo: Documentation Changes
- [`ac8cce2`](https://github.com/clouddrove/github-shared-workflows/commit/ac8cce295c3a8d3c897bc86a1bc59164ecda5788) - update CHANGELOG.md for 1.3.4 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.4] - 2025-04-28
### :sparkles: New Features
- [`6a0b100`](https://github.com/clouddrove/github-shared-workflows/commit/6a0b1005bd7a4223686d61eda89cf221dd15abbb) - Added shared workflow for stale pr *(commit by [@NotMaharshi](https://github.com/NotMaharshi))*
- [`a135a00`](https://github.com/clouddrove/github-shared-workflows/commit/a135a009cedcee1fa974148dc29b48692d8a6597) - Added pr-validation workflow *(PR [#183](https://github.com/clouddrove/github-shared-workflows/pull/183) by [@NotMaharshi](https://github.com/NotMaharshi))*
- [`0a11835`](https://github.com/clouddrove/github-shared-workflows/commit/0a1183577f26708afa14924753f04ecd201efe5b) - Addend pr-lock workflow *(PR [#184](https://github.com/clouddrove/github-shared-workflows/pull/184) by [@ruchit-sharma09](https://github.com/ruchit-sharma09))*

### :bug: Bug Fixes
- [`8642463`](https://github.com/clouddrove/github-shared-workflows/commit/8642463d3707fe58114fb5f05c2d4102a1e59221) - removed secret *(commit by [@NotMaharshi](https://github.com/NotMaharshi))*
- [`af03010`](https://github.com/clouddrove/github-shared-workflows/commit/af0301085d72ea072fb4defa27ad550fca74b095) - yaml syntax to pass yaml lint workflow *(commit by [@NotMaharshi](https://github.com/NotMaharshi))*
- [`7751365`](https://github.com/clouddrove/github-shared-workflows/commit/7751365b06ec3c42e5de4e42efadd67fda4ec703) - Added readme for stale-pr *(commit by [@NotMaharshi](https://github.com/NotMaharshi))*
- [`39fc043`](https://github.com/clouddrove/github-shared-workflows/commit/39fc043f6ab4744463156710c76141c0aadae0e2) - Removed the default attribute that was causing issues in AWS and added the required argument for Docker push *(PR [#186](https://github.com/clouddrove/github-shared-workflows/pull/186) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :memo: Documentation Changes
- [`6000f0b`](https://github.com/clouddrove/github-shared-workflows/commit/6000f0ba3f55bbaf5349eaeb42851588f8e37093) - update CHANGELOG.md for 1.3.3 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*
- [`dedb80c`](https://github.com/clouddrove/github-shared-workflows/commit/dedb80cf6c1855e013a47f3c0c68faf7de3fae1d) - Updated README *(commit by [@NotMaharshi](https://github.com/NotMaharshi))*


## [1.3.3] - 2025-04-11
### :memo: Documentation Changes
- [`4f30c9a`](https://github.com/clouddrove/github-shared-workflows/commit/4f30c9add46ddfe734a5fa09d7127baaef71d756) - update CHANGELOG.md for 1.3.2 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.2] - 2025-04-11
### :sparkles: New Features
- [`e8ce9a2`](https://github.com/clouddrove/github-shared-workflows/commit/e8ce9a2818b816bad5d399775934975e89beebd5) - Shared Workflow to Run Prowler Security Scans on Multiple GCP Projects *(PR [#178](https://github.com/clouddrove/github-shared-workflows/pull/178) by [@Kkhandale2024](https://github.com/Kkhandale2024))*

### :construction_worker: Build System
- [`82b8ac6`](https://github.com/clouddrove/github-shared-workflows/commit/82b8ac69b3feab9a1a1734fb7d8b668403dc64ba) - **deps**: bump clouddrove/smurf from 1.0.6 to 1.0.7 *(PR [#177](https://github.com/clouddrove/github-shared-workflows/pull/177) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`6267b23`](https://github.com/clouddrove/github-shared-workflows/commit/6267b233f26033dd2a41d77e73e59edfd9dac8bb) - update CHANGELOG.md for 1.3.1 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.1] - 2025-04-03
### :bug: Bug Fixes
- [`a4e71e1`](https://github.com/clouddrove/github-shared-workflows/commit/a4e71e150d762b728ef8e8bfba21baac3ff094f0) - added needs parameter in helm_lint_template job *(PR [#176](https://github.com/clouddrove/github-shared-workflows/pull/176) by [@Bharadwajshivam28](https://github.com/Bharadwajshivam28))*

### :memo: Documentation Changes
- [`0513af4`](https://github.com/clouddrove/github-shared-workflows/commit/0513af4b31337aefc46894d7202acf73771026b5) - update CHANGELOG.md for 1.3.0 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.3.0] - 2025-04-02
### :sparkles: New Features
- [`27ae321`](https://github.com/clouddrove/github-shared-workflows/commit/27ae32100da2496c5dec629db0be9e1b25a069c4) - Include working directory name in tfdrift issue *(PR [#171](https://github.com/clouddrove/github-shared-workflows/pull/171) by [@Kkhandale2024](https://github.com/Kkhandale2024))*

### :construction_worker: Build System
- [`e1b20d9`](https://github.com/clouddrove/github-shared-workflows/commit/e1b20d9a11452d37e4503a09aabb229f9843a8a4) - **deps**: bump appleboy/ssh-action from 1.2.0 to 1.2.1 *(PR [#168](https://github.com/clouddrove/github-shared-workflows/pull/168) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`644e8e8`](https://github.com/clouddrove/github-shared-workflows/commit/644e8e83ea3d2d60020a6c171331b98dce4ac38c) - **deps**: bump ncipollo/release-action from 1.15.0 to 1.16.0 *(PR [#169](https://github.com/clouddrove/github-shared-workflows/pull/169) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`26e408b`](https://github.com/clouddrove/github-shared-workflows/commit/26e408b0b3d4e0ef582322b9e8a30f82b155bf93) - **deps**: bump docker/setup-buildx-action from 3.9.0 to 3.10.0 *(PR [#172](https://github.com/clouddrove/github-shared-workflows/pull/172) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`989dcc3`](https://github.com/clouddrove/github-shared-workflows/commit/989dcc367444d74cb70766910901e25a0f216958) - **deps**: bump appleboy/ssh-action from 1.2.1 to 1.2.2 *(PR [#174](https://github.com/clouddrove/github-shared-workflows/pull/174) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`2a26a3b`](https://github.com/clouddrove/github-shared-workflows/commit/2a26a3b85f1344f68541ecdd279e044346530056) - update CHANGELOG.md for 1.2.9 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.9] - 2025-02-18
### :sparkles: New Features
- [`8fae76f`](https://github.com/clouddrove/github-shared-workflows/commit/8fae76fb63eb1236c68f46e39bf61810d2842d2e) - Introduce Powerpipe shared workflow *(PR [#156](https://github.com/clouddrove/github-shared-workflows/pull/156) by [@nileshgadgi](https://github.com/nileshgadgi))*

### :construction_worker: Build System
- [`8706174`](https://github.com/clouddrove/github-shared-workflows/commit/8706174ae1b748dd509c18658778a6b109eee33e) - **deps**: bump pascalgn/automerge-action from 0.16.3 to 0.16.4 *(PR [#153](https://github.com/clouddrove/github-shared-workflows/pull/153) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`b53319f`](https://github.com/clouddrove/github-shared-workflows/commit/b53319f13a478fa7a39458526ac4e46a4063c832) - **deps**: bump appleboy/ssh-action from 1.0.3 to 1.1.0 *(PR [#155](https://github.com/clouddrove/github-shared-workflows/pull/155) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`ba43219`](https://github.com/clouddrove/github-shared-workflows/commit/ba43219a04532e2a8932614110963c7da2da1111) - **deps**: bump docker/setup-buildx-action from 3.6.1 to 3.7.1 *(PR [#154](https://github.com/clouddrove/github-shared-workflows/pull/154) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`26e6886`](https://github.com/clouddrove/github-shared-workflows/commit/26e6886ba4c1644291e7bcd214f0186555fc4899) - **deps**: bump triat/terraform-security-scan from 3.1.0 to 3.2.0 *(PR [#157](https://github.com/clouddrove/github-shared-workflows/pull/157) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`206c479`](https://github.com/clouddrove/github-shared-workflows/commit/206c4792e47389743a119f9cccbcbe1938cc809a) - **deps**: bump appleboy/ssh-action from 1.1.0 to 1.2.0 *(PR [#160](https://github.com/clouddrove/github-shared-workflows/pull/160) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`00641dd`](https://github.com/clouddrove/github-shared-workflows/commit/00641dd140b59f0c3fdc2479f2cae21a66daa3f7) - **deps**: bump slackapi/slack-github-action from 1 to 2 *(PR [#159](https://github.com/clouddrove/github-shared-workflows/pull/159) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`25295dc`](https://github.com/clouddrove/github-shared-workflows/commit/25295dc81ef5c1de2e19f5c36886cf337e111c22) - **deps**: bump azure/login from 1 to 2 *(PR [#162](https://github.com/clouddrove/github-shared-workflows/pull/162) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`8f56c76`](https://github.com/clouddrove/github-shared-workflows/commit/8f56c763d1b37185642aa0bd8ffd612a7095166f) - **deps**: bump peter-evans/create-or-update-comment from 3 to 4 *(PR [#161](https://github.com/clouddrove/github-shared-workflows/pull/161) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`eeeb375`](https://github.com/clouddrove/github-shared-workflows/commit/eeeb3759e8445cba2f6820405d14a1a2d9e111a1) - **deps**: bump docker/setup-buildx-action from 3.7.1 to 3.8.0 *(PR [#163](https://github.com/clouddrove/github-shared-workflows/pull/163) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`ea087db`](https://github.com/clouddrove/github-shared-workflows/commit/ea087db61d0e7f462cdeb2c2ecae16c8ec6fb0c8) - **deps**: bump ncipollo/release-action from 1.13.0 to 1.15.0 *(PR [#164](https://github.com/clouddrove/github-shared-workflows/pull/164) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`707f967`](https://github.com/clouddrove/github-shared-workflows/commit/707f9677e89521737eb7cf0bfe4906f9a05459a2) - **deps**: bump docker/setup-buildx-action from 3.8.0 to 3.9.0 *(PR [#166](https://github.com/clouddrove/github-shared-workflows/pull/166) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`8c09ed3`](https://github.com/clouddrove/github-shared-workflows/commit/8c09ed3589608ca2380148fa32c3e21daadcd082) - update CHANGELOG.md for 1.2.8 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.8] - 2024-09-03
### :sparkles: New Features
- [`bd67b58`](https://github.com/clouddrove/github-shared-workflows/commit/bd67b584655bcb467c54dacf6c1ffc8a96757c44) - added conditional paramter for blocking action *(PR [#151](https://github.com/clouddrove/github-shared-workflows/pull/151) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :construction_worker: Build System
- [`3e2d4e8`](https://github.com/clouddrove/github-shared-workflows/commit/3e2d4e8d7853a502cacf414a870d595911d2c067) - **deps**: bump infracost/actions from 3.0.0 to 3.0.1 *(PR [#148](https://github.com/clouddrove/github-shared-workflows/pull/148) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`26ff21b`](https://github.com/clouddrove/github-shared-workflows/commit/26ff21bd735b6b4efe2cd7a8dd7f529809664a2a) - **deps**: bump docker/setup-buildx-action from 3.4.0 to 3.6.1 *(PR [#147](https://github.com/clouddrove/github-shared-workflows/pull/147) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`55b2bf8`](https://github.com/clouddrove/github-shared-workflows/commit/55b2bf876eea5e191fc8ff54be2b8e093ba8f717) - **deps**: bump google-github-actions/auth from 1 to 2 *(PR [#150](https://github.com/clouddrove/github-shared-workflows/pull/150) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`0cb64bf`](https://github.com/clouddrove/github-shared-workflows/commit/0cb64bf97422957f9106660d687ac4be8a0ea6ca) - **deps**: bump actions/upload-artifact from 3 to 4 *(PR [#149](https://github.com/clouddrove/github-shared-workflows/pull/149) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`1e5db60`](https://github.com/clouddrove/github-shared-workflows/commit/1e5db60ce6c5dc4a33520136e809e8a17cb48fa3) - update CHANGELOG.md for 1.2.7 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.7] - 2024-07-15
### :sparkles: New Features
- [`db4c51d`](https://github.com/clouddrove/github-shared-workflows/commit/db4c51dfc1b1b5f4f9c4cb9291e7b4a166eddf3c) - Updated terraform workflow to stored file to GitHub artifact *(PR [#142](https://github.com/clouddrove/github-shared-workflows/pull/142) by [@Tanveer143s](https://github.com/Tanveer143s))*

### :construction_worker: Build System
- [`8dafdc1`](https://github.com/clouddrove/github-shared-workflows/commit/8dafdc18090863e64d2172d4ab2629d76140e3f7) - **deps**: bump docker/build-push-action from 5 to 6 *(PR [#141](https://github.com/clouddrove/github-shared-workflows/pull/141) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`cee2bbc`](https://github.com/clouddrove/github-shared-workflows/commit/cee2bbc0ada2c399033bb5c0147d4c4fa9e8081c) - **deps**: bump docker/setup-buildx-action from 3.3.0 to 3.4.0 *(PR [#143](https://github.com/clouddrove/github-shared-workflows/pull/143) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`145168e`](https://github.com/clouddrove/github-shared-workflows/commit/145168e884e945f2d46be0eb87cdc8ae6084d851) - update CHANGELOG.md for 1.2.6 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.6] - 2024-06-19
### :sparkles: New Features
- [`7372b07`](https://github.com/clouddrove/github-shared-workflows/commit/7372b077c7687243e3f5523bc8e2c6640ceddf40) - Added GCP authentication more inputs *(PR [#139](https://github.com/clouddrove/github-shared-workflows/pull/139) by [@Tanveer143s](https://github.com/Tanveer143s))*
- [`facf438`](https://github.com/clouddrove/github-shared-workflows/commit/facf4386cc894a4f9033acf44e11a3e825fbf545) - Updated gcp authenticate inputs *(PR [#140](https://github.com/clouddrove/github-shared-workflows/pull/140) by [@Tanveer143s](https://github.com/Tanveer143s))*

### :memo: Documentation Changes
- [`3d06831`](https://github.com/clouddrove/github-shared-workflows/commit/3d0683119ff7acf1d740308b8479236c68c3a1cd) - update CHANGELOG.md for 1.2.5 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.5] - 2024-06-03
### :sparkles: New Features
- [`b59f733`](https://github.com/clouddrove/github-shared-workflows/commit/b59f73329b4d274c889e715f86aa3b0d3421d285) - updated gcp auth input & secrets *(PR [#137](https://github.com/clouddrove/github-shared-workflows/pull/137) by [@Tanveer143s](https://github.com/Tanveer143s))*

### :construction_worker: Build System
- [`aa75189`](https://github.com/clouddrove/github-shared-workflows/commit/aa7518996aa125916a5bedc6f44dd4a9e118aad6) - **deps**: bump terraform-linters/tflint-load-config-action from 1 to 2 *(PR [#131](https://github.com/clouddrove/github-shared-workflows/pull/131) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`2da23ba`](https://github.com/clouddrove/github-shared-workflows/commit/2da23bae2189267e26c3edf4bf308163e0d9d103) - **deps**: bump azure/login from 1 to 2 *(PR [#133](https://github.com/clouddrove/github-shared-workflows/pull/133) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`be07dc2`](https://github.com/clouddrove/github-shared-workflows/commit/be07dc245d39e1967f830837ae432eb7b0cc4e91) - **deps**: bump docker/setup-buildx-action from 3.0.0 to 3.3.0 *(PR [#132](https://github.com/clouddrove/github-shared-workflows/pull/132) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`ed0b770`](https://github.com/clouddrove/github-shared-workflows/commit/ed0b77039450a7367365becdc8d1fb7a723120da) - **deps**: bump infracost/actions from 2.1.0 to 3.0.0 *(PR [#134](https://github.com/clouddrove/github-shared-workflows/pull/134) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`e4b7dbc`](https://github.com/clouddrove/github-shared-workflows/commit/e4b7dbcca0ef168913639f8258b877f6c537bc1e) - **deps**: bump pascalgn/automerge-action from 0.16.2 to 0.16.3 *(PR [#135](https://github.com/clouddrove/github-shared-workflows/pull/135) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`ec6886f`](https://github.com/clouddrove/github-shared-workflows/commit/ec6886f859c35806208a7c49b36b2247198d54ea) - **deps**: bump lewagon/wait-on-check-action from 1.3.3 to 1.3.4 *(PR [#136](https://github.com/clouddrove/github-shared-workflows/pull/136) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`709a5a9`](https://github.com/clouddrove/github-shared-workflows/commit/709a5a94d365ecf876897a37f8d966339ac555f8) - update CHANGELOG.md for 1.2.4 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.4] - 2024-04-08
### :memo: Documentation Changes
- [`096ac8b`](https://github.com/clouddrove/github-shared-workflows/commit/096ac8b994db65423c1f1a7b804a547618495a76) - update CHANGELOG.md for 1.2.3 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.3] - 2024-04-08
### :bug: Bug Fixes
- [`ae37686`](https://github.com/clouddrove/github-shared-workflows/commit/ae3768657333fbb850f5521b31cf9018e7ce4963) - terraform destroy data-type and helm --set flag to pass secrets and multiple values. *(PR [#128](https://github.com/clouddrove/github-shared-workflows/pull/128) by [@h1manshu98](https://github.com/h1manshu98))*

### :memo: Documentation Changes
- [`bd27f8d`](https://github.com/clouddrove/github-shared-workflows/commit/bd27f8d9d5fc3a7279576630bdff3ff7ce7e0031) - update CHANGELOG.md for 1.2.2 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.2] - 2024-02-26
### :sparkles: New Features
- [`41d870f`](https://github.com/clouddrove/github-shared-workflows/commit/41d870f2b89f1824b5f07d4e9749ffdc5f3334da) - :rocket:  Added GCP authentication steps in tfdrift *(PR [#120](https://github.com/clouddrove/github-shared-workflows/pull/120) by [@Tanveer143s](https://github.com/Tanveer143s))*

### :construction_worker: Build System
- [`72442df`](https://github.com/clouddrove/github-shared-workflows/commit/72442df07331aaf52929159d61d9448afd3581fb) - **deps**: bump pascalgn/automerge-action from 0.15.6 to 0.16.2 *(PR [#118](https://github.com/clouddrove/github-shared-workflows/pull/118) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`3b39944`](https://github.com/clouddrove/github-shared-workflows/commit/3b399445fffe4c03ef6ba406933894ba6d822a46) - **deps**: bump actions/cache from 3 to 4 *(PR [#119](https://github.com/clouddrove/github-shared-workflows/pull/119) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`8f8260d`](https://github.com/clouddrove/github-shared-workflows/commit/8f8260dff087e4595f566806e9ca591f2393e581) - **deps**: bump actions/upload-artifact from 3 to 4 *(PR [#110](https://github.com/clouddrove/github-shared-workflows/pull/110) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`f61c4c5`](https://github.com/clouddrove/github-shared-workflows/commit/f61c4c5ad1e40a03f1a55014c1182d8b8e1aca8d) - **deps**: bump pre-commit/action from 3.0.0 to 3.0.1 *(PR [#125](https://github.com/clouddrove/github-shared-workflows/pull/125) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`4f36a5f`](https://github.com/clouddrove/github-shared-workflows/commit/4f36a5f6044291274b3845fbf12413dd4f7d5d44) - update CHANGELOG.md for 1.2.1 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.1] - 2024-01-12
### :sparkles: New Features
- [`550af26`](https://github.com/clouddrove/github-shared-workflows/commit/550af26dda0a1f163f5201f7ebc3d06a2b03bbf6) - updated wait for the checks *(PR [#117](https://github.com/clouddrove/github-shared-workflows/pull/117) by [@themaniskshah](https://github.com/themaniskshah))*

### :memo: Documentation Changes
- [`3efbfd8`](https://github.com/clouddrove/github-shared-workflows/commit/3efbfd86089a6f3560a3fa9e5f35d110021f13a8) - update CHANGELOG.md for 1.2.0 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.2.0] - 2024-01-12
### :sparkles: New Features
- [`077e955`](https://github.com/clouddrove/github-shared-workflows/commit/077e95534ef3390bb5ac2e84ed01bc28da40445d) - tfcheck dependency update with versionEvaluate *(PR [#115](https://github.com/clouddrove/github-shared-workflows/pull/115) by [@themaniskshah](https://github.com/themaniskshah))*

### :memo: Documentation Changes
- [`30b42d0`](https://github.com/clouddrove/github-shared-workflows/commit/30b42d0c4116f231944a41c965d5e26027f8cfc4) - update CHANGELOG.md for 1.0.10 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.0.10] - 2024-01-05
### :sparkles: New Features
- [`df2ecaa`](https://github.com/clouddrove/github-shared-workflows/commit/df2ecaad1d7e8ab2ec80b329e9a6348872601e14) - update tfsec *(PR [#112](https://github.com/clouddrove/github-shared-workflows/pull/112) by [@theprashantyadav](https://github.com/theprashantyadav))*

### :construction_worker: Build System
- [`e4b7049`](https://github.com/clouddrove/github-shared-workflows/commit/e4b7049b0ae3e91deb9279fe890ff5a6dda40fc2) - **deps**: bump google-github-actions/auth from 1 to 2 *(PR [#105](https://github.com/clouddrove/github-shared-workflows/pull/105) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`a41a6f4`](https://github.com/clouddrove/github-shared-workflows/commit/a41a6f4db3ba435125609fa4bd4d7c1cc40508ed) - **deps**: bump actions/setup-python from 4 to 5 *(PR [#108](https://github.com/clouddrove/github-shared-workflows/pull/108) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`2ed2745`](https://github.com/clouddrove/github-shared-workflows/commit/2ed27455d38d917a9a11fbedb9b6e7afe4b3bb9f) - **deps**: bump github/codeql-action from 2 to 3 *(PR [#109](https://github.com/clouddrove/github-shared-workflows/pull/109) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`be87cc8`](https://github.com/clouddrove/github-shared-workflows/commit/be87cc826c91e5fcc5d85c8be7f9016deabbeb45) - **deps**: bump lewagon/wait-on-check-action from 1.3.1 to 1.3.3 *(PR [#111](https://github.com/clouddrove/github-shared-workflows/pull/111) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`ab33954`](https://github.com/clouddrove/github-shared-workflows/commit/ab33954c4014ee2cf08e8782a724573590974935) - update CHANGELOG.md for 1.0.9 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.0.9] - 2023-12-15
### :sparkles: New Features
- [`163865b`](https://github.com/clouddrove/github-shared-workflows/commit/163865be402b05d5e4a683de1373165c294fa868) - Updated GCP Authentication step with required attributes *(PR [#102](https://github.com/clouddrove/github-shared-workflows/pull/102) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`05ebccf`](https://github.com/clouddrove/github-shared-workflows/commit/05ebccf87b941a366432b9580118cef261c21d27) - Added GCP authentication step for tf-checks *(PR [#103](https://github.com/clouddrove/github-shared-workflows/pull/103) by [@Tanveer143s](https://github.com/Tanveer143s))*
- [`1ef2195`](https://github.com/clouddrove/github-shared-workflows/commit/1ef2195c5247d3f207e30fff2d33f39e1075eec6) - Add auto-approve and merge shared workflow. *(PR [#107](https://github.com/clouddrove/github-shared-workflows/pull/107) by [@vaibhav7797](https://github.com/vaibhav7797))*

### :construction_worker: Build System
- [`6f7c6fc`](https://github.com/clouddrove/github-shared-workflows/commit/6f7c6fc4d3d935cc44a84c5d6f15dc601cc4a767) - **deps**: bump actions/github-script from 6 to 7 *(PR [#101](https://github.com/clouddrove/github-shared-workflows/pull/101) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`7933c1b`](https://github.com/clouddrove/github-shared-workflows/commit/7933c1b806bdba266a8278da53bcbfc51974c8b4) - update CHANGELOG.md for 1.0.8 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.0.8] - 2023-11-16
### :sparkles: New Features
- [`4ba1097`](https://github.com/clouddrove/github-shared-workflows/commit/4ba109727fcc302269347fe7f4c5c0f74bd5a77a) - Created shared workflow for readme generator *(PR [#100](https://github.com/clouddrove/github-shared-workflows/pull/100) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :construction_worker: Build System
- [`5d41248`](https://github.com/clouddrove/github-shared-workflows/commit/5d412489a03faa352d25c344e0ea6c28a8f54c4e) - **deps**: bump hashicorp/setup-terraform from 2 to 3 *(PR [#99](https://github.com/clouddrove/github-shared-workflows/pull/99) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`0ae9661`](https://github.com/clouddrove/github-shared-workflows/commit/0ae966131a4c1a0daf689e4f790adb9c5fa13fcd) - update CHANGELOG.md for 1.0.7 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.0.7] - 2023-10-31
### :sparkles: New Features
- [`c92588b`](https://github.com/clouddrove/github-shared-workflows/commit/c92588b84705dc33fa5527e4a11145a1861b60c9) - Added attribute for passing environment variables as a input *(commit by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`f85bc2f`](https://github.com/clouddrove/github-shared-workflows/commit/f85bc2f34ec51b8eff2a6bae14d73f0048628d7f) - added uses of env-var secret in readme *(commit by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`6b14cb1`](https://github.com/clouddrove/github-shared-workflows/commit/6b14cb1fdc33f10fb1ba0efa744e1f04ca25d0c9) - 🚀 Added a feature to pass environment variables in Terraform workflows and TFDrift workflows. *(PR [#89](https://github.com/clouddrove/github-shared-workflows/pull/89) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`8bc1e51`](https://github.com/clouddrove/github-shared-workflows/commit/8bc1e51e4a7f204c8b1ccce62309c4f13858940b) - :rocket: Created cloudformation workflow and its readme *(PR [#90](https://github.com/clouddrove/github-shared-workflows/pull/90) by [@Tanveer143s](https://github.com/Tanveer143s))*
- [`68b5370`](https://github.com/clouddrove/github-shared-workflows/commit/68b53701e992da467f627906f9c992bafc2ee986) - 🚀 Docker scout reusable workflow *(PR [#96](https://github.com/clouddrove/github-shared-workflows/pull/96) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*
- [`9e9106e`](https://github.com/clouddrove/github-shared-workflows/commit/9e9106e93b06b3813b619bda628085c33ab34e30) - :rocket: Created cloudformation-stackset workflow and readme *(PR [#95](https://github.com/clouddrove/github-shared-workflows/pull/95) by [@Tanveer143s](https://github.com/Tanveer143s))*
- [`c73c8b5`](https://github.com/clouddrove/github-shared-workflows/commit/c73c8b5394b9dc2da6a05adb31dd017d5a8443d5) - updated instance region for list command *(PR [#98](https://github.com/clouddrove/github-shared-workflows/pull/98) by [@Tanveer143s](https://github.com/Tanveer143s))*

### :construction_worker: Build System
- [`c608cdc`](https://github.com/clouddrove/github-shared-workflows/commit/c608cdc6ea0e5bbc4d88d65239f22d242c4a8daa) - **deps**: bump aws-actions/configure-aws-credentials from 3 to 4 *(PR [#87](https://github.com/clouddrove/github-shared-workflows/pull/87) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`51d21c1`](https://github.com/clouddrove/github-shared-workflows/commit/51d21c170e1badd8c0a21456675df32b19e01b59) - **deps**: bump terraform-linters/setup-tflint from 3 to 4 *(PR [#86](https://github.com/clouddrove/github-shared-workflows/pull/86) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`5a5757d`](https://github.com/clouddrove/github-shared-workflows/commit/5a5757d8c9a4a730425592d476b2817a80322cbd) - **deps**: bump actions/checkout from 2 to 4 *(PR [#91](https://github.com/clouddrove/github-shared-workflows/pull/91) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`eba9f0c`](https://github.com/clouddrove/github-shared-workflows/commit/eba9f0c4867969a3f774a8ee971d142f7b3ea555) - **deps**: bump stefanzweifel/git-auto-commit-action from 4 to 5 *(PR [#92](https://github.com/clouddrove/github-shared-workflows/pull/92) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`0f82da9`](https://github.com/clouddrove/github-shared-workflows/commit/0f82da9b6d5ebc24a7405a85871dcfe4276322a3) - **deps**: bump aws-actions/amazon-ecr-login from 1 to 2 *(PR [#93](https://github.com/clouddrove/github-shared-workflows/pull/93) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`1c231ea`](https://github.com/clouddrove/github-shared-workflows/commit/1c231ea7cd61f58d77fef4ba3af6efa22ff6f71d) - **deps**: bump clouddrove/github-actions from 9.0.2 to 9.0.3 *(PR [#94](https://github.com/clouddrove/github-shared-workflows/pull/94) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`ba5eb58`](https://github.com/clouddrove/github-shared-workflows/commit/ba5eb5826dfd40be99fcf8780b1c2736912d1bbc) - **deps**: bump docker/setup-buildx-action from 2.5.0 to 3.0.0 *(PR [#97](https://github.com/clouddrove/github-shared-workflows/pull/97) by [@dependabot[bot]](https://github.com/apps/dependabot))*

### :memo: Documentation Changes
- [`38907f6`](https://github.com/clouddrove/github-shared-workflows/commit/38907f61aef1517478572b947db4980e5c8845a0) - update CHANGELOG.md for 1.0.6 *(commit by [@clouddrove-ci](https://github.com/clouddrove-ci))*


## [1.0.6] - 2023-09-27
### :sparkles: New Features
- [`bb25820`](https://github.com/clouddrove/github-shared-workflows/commit/bb2582034586acc7e2e5838e9e16e53ff79143d4) - Added workflow for cloudformation linter and security scan *(PR [#83](https://github.com/clouddrove/github-shared-workflows/pull/83) by [@VishwajitNagulkar](https://github.com/VishwajitNagulkar))*

### :construction_worker: Build System
- [`58b7608`](https://github.com/clouddrove/github-shared-workflows/commit/58b76089a047584da0b2d36eecb8ab7864619588) - **deps**: bump docker/setup-qemu-action from 2 to 3 *(PR [#79](https://github.com/clouddrove/github-shared-workflows/pull/79) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`ca5ca81`](https://github.com/clouddrove/github-shared-workflows/commit/ca5ca81c3d78731cdb1faddf87ef5ae1617dce55) - **deps**: bump docker/login-action from 2 to 3 *(PR [#78](https://github.com/clouddrove/github-shared-workflows/pull/78) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`c8a71ea`](https://github.com/clouddrove/github-shared-workflows/commit/c8a71ea677e6f88a8d0978232eedbf502db7a485) - **deps**: bump docker/build-push-action from 4 to 5 *(PR [#77](https://github.com/clouddrove/github-shared-workflows/pull/77) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`11594c7`](https://github.com/clouddrove/github-shared-workflows/commit/11594c73244ab1343eca9ddb76af43fbb6d9f2b2) - **deps**: bump docker/setup-buildx-action from 2 to 3 *(PR [#82](https://github.com/clouddrove/github-shared-workflows/pull/82) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`ebc9389`](https://github.com/clouddrove/github-shared-workflows/commit/ebc9389cc511c91cce4c70870574d88758453abd) - **deps**: bump aws-actions/configure-aws-credentials from 3 to 4 *(PR [#81](https://github.com/clouddrove/github-shared-workflows/pull/81) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`011b5ce`](https://github.com/clouddrove/github-shared-workflows/commit/011b5cebb263e3fdb0fcdae68d5910755c07d049) - added terraform version and aws credentials dynamically *(PR [#84](https://github.com/clouddrove/github-shared-workflows/pull/84) by [@vaibhav7797](https://github.com/vaibhav7797))*


## [1.0.5] - 2023-09-11
### :construction_worker: Build System
- [`b22362c`](https://github.com/clouddrove/github-shared-workflows/commit/b22362c3cf51643a935c00efc35a15c897f282fa) - **deps**: bump infracost/actions from 2.0.0 to 2.1.0 *(PR [#73](https://github.com/clouddrove/github-shared-workflows/pull/73) by [@dependabot[bot]](https://github.com/apps/dependabot))*
- [`c95eaf9`](https://github.com/clouddrove/github-shared-workflows/commit/c95eaf9e6deb13466c66ea49918c4c1d55bee92c) - **deps**: bump actions/checkout from 3 to 4 *(PR [#74](https://github.com/clouddrove/github-shared-workflows/pull/74) by [@dependabot[bot]](https://github.com/apps/dependabot))*


[1.0.5]: https://github.com/clouddrove/github-shared-workflows/compare/1.0.4...1.0.5
[1.0.6]: https://github.com/clouddrove/github-shared-workflows/compare/1.0.5...1.0.6
[1.0.7]: https://github.com/clouddrove/github-shared-workflows/compare/1.0.6...1.0.7
[1.0.8]: https://github.com/clouddrove/github-shared-workflows/compare/1.0.7...1.0.8
[1.0.9]: https://github.com/clouddrove/github-shared-workflows/compare/1.0.8...1.0.9
[1.0.10]: https://github.com/clouddrove/github-shared-workflows/compare/1.0.9...1.0.10
[1.2.0]: https://github.com/clouddrove/github-shared-workflows/compare/1.0.10...1.2.0
[1.2.1]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.0...1.2.1
[1.2.2]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.1...1.2.2
[1.2.3]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.2...1.2.3
[1.2.4]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.3...1.2.4
[1.2.5]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.4...1.2.5
[1.2.6]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.5...1.2.6
[1.2.7]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.6...1.2.7
[1.2.8]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.7...1.2.8
[1.2.9]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.8...1.2.9
[1.3.0]: https://github.com/clouddrove/github-shared-workflows/compare/1.2.9...1.3.0
[1.3.1]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.0...1.3.1
[1.3.2]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.1...1.3.2
[1.3.3]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.2...1.3.3
[1.3.4]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.3...1.3.4
[1.3.5]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.4...1.3.5
[1.3.6]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.5...1.3.6
[1.3.7]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.6...1.3.7
[1.3.8]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.7...1.3.8
[1.3.9]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.8...1.3.9
[1.4.0]: https://github.com/clouddrove/github-shared-workflows/compare/1.3.9...1.4.0
[1.4.1]: https://github.com/clouddrove/github-shared-workflows/compare/1.4.0...1.4.1
[1.4.2]: https://github.com/clouddrove/github-shared-workflows/compare/1.4.1...1.4.2
[2.1.0]: https://github.com/clouddrove/github-shared-workflows/compare/2.0.0...2.1.0
[2.1.1]: https://github.com/clouddrove/github-shared-workflows/compare/2.1.0...2.1.1
[v2.1.4]: https://github.com/clouddrove/github-shared-workflows/compare/2.1.3...v2.1.4
[v2.1.6]: https://github.com/clouddrove/github-shared-workflows/compare/v2.1.5...v2.1.6
[v2.1.7]: https://github.com/clouddrove/github-shared-workflows/compare/v2.1.6...v2.1.7
[v2.1.8]: https://github.com/clouddrove/github-shared-workflows/compare/v2.1.7...v2.1.8
[v2.1.9]: https://github.com/clouddrove/github-shared-workflows/compare/v2.1.8...v2.1.9
[v2.2.0]: https://github.com/clouddrove/github-shared-workflows/compare/v2.1.9...v2.2.0
[v2.2.1]: https://github.com/clouddrove/github-shared-workflows/compare/v2.2.0...v2.2.1
[v2.2.2]: https://github.com/clouddrove/github-shared-workflows/compare/v2.2.1...v2.2.2
[v2.2.3]: https://github.com/clouddrove/github-shared-workflows/compare/v2.2.2...v2.2.3
