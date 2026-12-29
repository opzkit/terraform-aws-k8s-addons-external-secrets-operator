# Changelog

## [1.0.0](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.38...v1.0.0) (2026-12-29)


### ⚠ BREAKING CHANGES

* **deps:** update External Secrets Operator version to 3.0.0 ([#386](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/386))
  Read the [External Secrets Operator 3.0 migration guide](https://external-secrets.io/v3.0.0/guides/migration-3.0/) before upgrading. `external-secrets.io/v1beta1` is removed from the CRDs, and clusters that still list `v1beta1` in `status.storedVersions` must migrate their stored objects first.

### Features

* **deps:** update External Secrets Operator version to 3.0.0 ([#386](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/386)) ([35184f5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/35184f521e8cd31f205273fb5793928716f67748))


### Miscellaneous Chores

* **deps:** update actions/create-github-app-token digest to acaece7 ([#388](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/388)) ([22e7648](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/22e7648e28428c901433929274355823d4a6b9e8))
* **deps:** update actions/create-github-app-token digest to f418cff ([#373](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/373)) ([5d52c93](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5d52c935d875e6193a331d34aff477a1003ac2ee))
* **deps:** update azure/setup-helm action to v5.1.0 ([#368](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/368)) ([46d7e3f](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/46d7e3f40e5bdd50cfaa29347792d826160ad0bd))
* **deps:** update dependency helm to v4.3.2 ([#372](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/372)) ([c6921ec](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c6921ec2002b31557e402c18a13fe64aaeb98cea))
* **deps:** update dependency helm to v4.3.3 ([#381](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/381)) ([f7356b0](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f7356b0b5e6a5b0650cb327f77ec01c575889a4d))
* **deps:** update googleapis/release-please-action digest to 27f1e90 ([#389](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/389)) ([dd0368a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/dd0368a571ca0a7be11b823de3da9960a374bfe9))
* **deps:** update googleapis/release-please-action digest to 551209b ([#384](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/384)) ([0265670](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/026567066d7dcd169e0fef605db1ad29de8f3370))
* **deps:** update googleapis/release-please-action digest to 668c1de ([#382](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/382)) ([1193982](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/11939825c47279586a7a60979a98a262e7c9c0eb))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.5 ([#370](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/370)) ([f8e2e9c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f8e2e9ce6bf8c893c3bdf497ee67e24376972075))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.6 ([#380](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/380)) ([e5c0b3f](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e5c0b3f970da180cc180c965a1166bf7d0e2a4dd))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.110.0 ([#383](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/383)) ([f2b41d2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f2b41d2cc442234695860b5d2de4e7aadc5061be))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.236.4 ([#371](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/371)) ([ee53b67](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/ee53b6783eaa9ee353231e038b69c74f36d25dad))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.255.1 ([#375](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/375)) ([4a7d254](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/4a7d2546850fcb7992ed00c99923be5201eb17c8))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.264.1 ([#376](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/376)) ([f190e05](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f190e052945fc7ae62fdf502427f31df7a3fd70e))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v45 ([#377](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/377)) ([c774511](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c774511c4a665eb476135c6b686d195fdfc928a4))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v45.40.4 ([#387](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/387)) ([eef4455](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/eef4455950e643b5e3e7531e329cddb538f94851))
* **deps:** update updatecli/updatecli-action action to v3.11.0 ([#374](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/374)) ([68b9df1](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/68b9df1d2fc47ab950c7f18c9d64177b2d3a06b9))
* **deps:** update updatecli/updatecli-action action to v3.12.0 ([#378](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/378)) ([d0fcd2e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d0fcd2e081d4adfb9d6c1e245d6e7e3d37940b16))
* **deps:** update updatecli/updatecli-action action to v3.13.0 ([#379](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/379)) ([66c4535](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/66c4535ed0063bda024704f05663bcd5d58efcf2))
* **deps:** update updatecli/updatecli-action action to v3.14.0 ([#385](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/385)) ([bd0b421](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/bd0b421bf68a4aac7f6d927598cdd685ff821bf4))

## [0.16.38](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.37...v0.16.38) (2026-11-11)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 2.15.0 ([#366](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/366)) ([b594474](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b594474bb12f35e7fd1dca77291fb800e46cb436))

## [0.16.37](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.36...v0.16.37) (2026-11-04)


### Miscellaneous Chores

* **deps:** update actions/setup-python action to v7.1.0 ([#361](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/361)) ([0b8282c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0b8282ca8671ac788c3578e1a626e0a7263b4513))
* **deps:** update dependency helm to v4.3.1 ([#356](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/356)) ([a4d3615](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a4d3615eb68a917a94491fb14ec84c875ab69122))
* **deps:** update External Secrets Operator version to 2.14.0 ([#360](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/360)) ([fe1a59d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/fe1a59d6d3e2520b23bd3bf1b0e1e42e85b75be9))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.3 ([#359](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/359)) ([0f62f91](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0f62f91de1addc7163d5383b9b3de686124d2b6e))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.4 ([#365](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/365)) ([7c589a9](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/7c589a93924ba5a5323206800810fe1567be4706))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.164.7 ([#358](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/358)) ([01f2904](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/01f29047539c5eed1afef62e7295e9b5f2279de6))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.178.3 ([#363](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/363)) ([25d34f5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/25d34f5a832a5a0e10c352fa787e42b7fef68ef1))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.198.0 ([#364](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/364)) ([22741d9](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/22741d9417f5939ab5654912e5055a64a3a3b53d))
* **deps:** update updatecli/updatecli-action action to v3.10.0 ([#362](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/362)) ([29a6f2a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/29a6f2a532a688d53df646a926251d6e18658ba3))

## [0.16.36](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.35...v0.16.36) (2026-10-17)


### Miscellaneous Chores

* **deps:** update actions/create-github-app-token digest to 64ab729 ([#354](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/354)) ([8d2c14b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/8d2c14b9cff81784b81962aa09bd266593f2ff0a))
* **deps:** update azure/setup-kubectl digest to bda439f ([#353](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/353)) ([2ade182](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2ade1822e16ecb22076742fa27883f5a6655541d))
* **deps:** update External Secrets Operator version to 2.13.0 ([#355](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/355)) ([2c5cba9](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2c5cba9fe28828a33b69d6533e8d115dfaf120c0))
* **deps:** update updatecli/updatecli-action action to v3.9.0 ([#351](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/351)) ([8d88738](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/8d887380c952bb428aae4937571f413f045d873c))

## [0.16.35](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.34...v0.16.35) (2026-10-07)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 2.12.0 ([#350](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/350)) ([82c8386](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/82c83865e2b4fc1357411fe8b3b0dec231e735e5))
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.27.0 ([#343](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/343)) ([413b0c5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/413b0c5fcee046bf5b1999f78b4f938e61920f59))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.2 ([#348](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/348)) ([22dd44c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/22dd44c0a17829858cc0ac5bdfb2167a2579860f))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.115.1 ([#345](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/345)) ([eb466f6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/eb466f630a0fe03c2d31d45b372c7f6fa34efe9e))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.131.0 ([#349](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/349)) ([c8249bd](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c8249bd1c5934300e8d47549e8450f7460937c2f))
* **deps:** update terraform-linters/setup-tflint action to v6.3.2 ([#347](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/347)) ([3045569](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3045569cdebef25f7499eb9560fcd4658a8f5d69))
* **deps:** update updatecli/updatecli-action action to v3.8.0 ([#346](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/346)) ([bf45135](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/bf45135d2ea7700918c4656bb560215d223a5bdb))

## [0.16.34](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.33...v0.16.34) (2026-09-22)


### Miscellaneous Chores

* **deps:** update dependency helm to v4.3.0 ([#339](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/339)) ([758668e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/758668ef2f2183739b6247ab1ef7a6b222eec404))
* **deps:** update External Secrets Operator version to 2.11.0 ([#342](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/342)) ([7bc5e00](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/7bc5e0078702cc62d7b589deb691f005612b88d2))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.1 ([#337](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/337)) ([1072e7d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1072e7dcfbd97e118f2eff21bdf694eb8bcef2dd))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.48.2 ([#335](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/335)) ([5ee9849](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5ee9849302b30da14b7761859be9d4ed3c55bf7f))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.97.4 ([#341](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/341)) ([51552be](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/51552bee2612f84fb492e30ad0d0367680dd24e5))
* **deps:** update terraform-linters/setup-tflint action to v6.3.1 ([#338](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/338)) ([40df49f](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/40df49f9d741a0724c03d93f13ee5ef1a05734a1))
* **deps:** update updatecli/updatecli-action action to v3.7.0 ([#340](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/340)) ([1173a53](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1173a536c1ffc1c7d4cf42088ff54438fbdacf38))

## [0.16.33](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.32...v0.16.33) (2026-08-29)


### Miscellaneous Chores

* **deps:** update dependency helm to v4.2.4 ([#330](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/330)) ([284560a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/284560a12a41e67653bea361b39f477e16841ce6))
* **deps:** update External Secrets Operator version to 2.10.0 ([#334](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/334)) ([ba9688f](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/ba9688f3b1d3e1259e707bfb66af74af3d983179))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.0 ([#333](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/333)) ([0d5799c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0d5799c090d3bfb6fab7aa1f1ccbaf4df2fd660a))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.14.3 ([#327](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/327)) ([04ea66b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/04ea66b72ca42b421ce80339903f2e153c5f012c))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44.29.4 ([#331](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/331)) ([6486e31](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/6486e3127b2d0ceca94fe5d3ded9b3d801c14523))
* **deps:** update updatecli/updatecli-action action to v3.5.0 ([#329](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/329)) ([61ca167](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/61ca167c0c5ca3417cf6bc6869bd81937aa94255))
* **deps:** update updatecli/updatecli-action action to v3.6.0 ([#332](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/332)) ([d4b063b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d4b063b1f026472afba9e983f869f6464c56d5e7))

## [0.16.32](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.31...v0.16.32) (2026-08-09)


### Miscellaneous Chores

* **deps:** update actions/checkout digest to 3d3c42e ([#319](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/319)) ([5ddb1ab](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5ddb1abd6bfa8aaa4d6a55b23063555e6dc631f9))
* **deps:** update actions/setup-python action to v7 ([#321](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/321)) ([2b41368](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2b4136850cab4757b6b1df8aa499b790cd5a6da4))
* **deps:** update External Secrets Operator version to 2.9.0 ([#326](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/326)) ([c3816c7](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c3816c7c4dec7195416e7414bc65418d34c18e33))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.108.1 ([#323](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/323)) ([0b28dea](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0b28deaf391c08a7690dd4d34db135c5140fb112))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.279.0 ([#322](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/322)) ([af0c346](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/af0c346cc2722620932f5431a2195a98198556e4))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.288.0 ([#324](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/324)) ([7ad1adf](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/7ad1adfdce645d6a8e52bf6301b6146ecbc5dab4))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v44 ([#325](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/325)) ([9673444](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9673444f7a82f5d106c4e6f2e826562f6e65ed0a))

## [0.16.31](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.30...v0.16.31) (2026-07-19)


### Miscellaneous Chores

* **deps:** update actions/setup-python action to v6.3.0 ([#312](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/312)) ([64f6009](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/64f6009c6ef06f20281ab68a6ee76b1b0fa77d9a))
* **deps:** update dependency helm to v4.2.3 ([#316](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/316)) ([fe9edf6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/fe9edf691994b9b2a228412fd45cbea525b5d7cc))
* **deps:** update External Secrets Operator version to 2.8.0 ([#318](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/318)) ([a23cc2e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a23cc2e351fb5cf51dd0c134a56404d347afe70b))
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.26.0 ([#314](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/314)) ([f315c23](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f315c234e8c2595c20835a6f342b6d4406bcdfeb))
* **deps:** update terraform-linters/setup-tflint action to v6.3.0 ([#315](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/315)) ([b58806b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b58806bf6ccbdc1166e497c3a6fadefcac794c3a))
* **deps:** update updatecli/updatecli-action action to v3.4.0 ([#317](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/317)) ([d4bba88](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d4bba88ad8e9bdc1807aa8ea3aaadae0ab5e4626))

## [0.16.30](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.29...v0.16.30) (2026-06-26)


### Miscellaneous Chores

* **deps:** update actions/checkout action to v7 ([#306](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/306)) ([3549a2d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3549a2d13662b36ecdae9ea5d7351608a21c942a))
* **deps:** update azure/setup-helm action to v5.0.1 ([#310](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/310)) ([1f6999b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1f6999b646e558a34853fde08de1ca0292559e8d))
* **deps:** update dependency helm to v3.21.0 ([#300](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/300)) ([30bd111](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/30bd1114247d59013c04fc80ab27ffbae01e6552))
* **deps:** update dependency helm to v4 ([#301](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/301)) ([106ab4b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/106ab4b5848dd00307f250e1fe0a113d6e83f576))
* **deps:** update dependency helm to v4.2.1 ([#304](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/304)) ([2627379](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2627379a3ffceda0a1a1c03927618b9dae927e58))
* **deps:** update dependency helm to v4.2.2 ([#305](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/305)) ([9d890eb](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9d890ebbf7db964a3cfab38a2619efa553efe9ee))
* **deps:** update External Secrets Operator version to 2.7.0 ([#311](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/311)) ([33b0376](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/33b037627b55fcc957bde7253b86d6cf18331289))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.107.0 ([#307](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/307)) ([a9483ea](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a9483eaa58cf1b46124c777f5f2ab42b6eda83b0))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.108.0 ([#309](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/309)) ([9cc4a1c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9cc4a1c8004c9259c16cb3bcb2fcb6fd6568ebb0))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.218.0 ([#303](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/303)) ([fcd41e8](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/fcd41e84841beccdc8fffaaee011a49d812a360b))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.227.0 ([#308](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/308)) ([3e41c07](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3e41c07802d70066d0b8a6afd4957615354e8e67))

## [0.16.29](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.28...v0.16.29) (2026-06-08)


### Miscellaneous Chores

* **deps:** update actions/checkout action to v6.0.3 ([#296](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/296)) ([db90be6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/db90be62eedf36d8dfacaa9cbef829e60698dca0))
* **deps:** update actions/checkout digest to df4cb1c ([#295](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/295)) ([2aaa883](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2aaa8830108aede67885706076856da19bbf550f))
* **deps:** update External Secrets Operator version to 2.6.0 ([#299](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/299)) ([9d020d3](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9d020d32a4b2be6c69ea02a04e80ed76af069f87))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.106.0 ([#294](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/294)) ([0018c69](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0018c69c4c269e76aeeeb462c1fb99e741549af9))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.201.3 ([#293](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/293)) ([f932cdc](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f932cdcbf4ccc38710578573ddbb03b9848fc15c))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.212.4 ([#298](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/298)) ([003721e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/003721ef478254ec3c5039501516b84feaf23dbd))
* **deps:** update updatecli/updatecli-action action to v3.2.0 ([#291](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/291)) ([bcc68ee](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/bcc68ee2a3ab785c11874ba2a88c65d1b23f0a07))
* **deps:** update updatecli/updatecli-action action to v3.3.0 ([#297](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/297)) ([f60c16b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f60c16ba118fb8fc130444dd053d433474d43e16))

## [0.16.28](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.27...v0.16.28) (2026-05-15)


### Miscellaneous Chores

* **deps:** update actions/create-github-app-token digest to bcd2ba4 ([#288](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/288)) ([db8eb08](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/db8eb089aaf3b24ffd18c84899d02b01e96fb900))
* **deps:** update External Secrets Operator version to 2.5.0 ([#290](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/290)) ([e181dd9](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e181dd92193a98cb5d1e8bbbce00cdbe15893342))
* **deps:** update hashicorp/setup-terraform action to v4.0.1 ([#289](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/289)) ([1994ee8](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1994ee8591df8fc2a9753feffaff87f1c7acc5d0))
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.25.0 ([#284](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/284)) ([04849c4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/04849c421f63f7188a05d65b738ec4c30ae2ae53))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.141.2 ([#286](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/286)) ([f431199](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f431199e6887bcfbda2bb764511218a383239c0e))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.150.0 ([#287](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/287)) ([ad6a638](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/ad6a6382c065b2a8905c712111d261e2b356f9b8))

## [0.16.27](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.26...v0.16.27) (2026-04-29)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 2.4.1 ([#283](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/283)) ([5c951ad](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5c951ad2dece649cf180abb79c688fb8839b2b83))
* **deps:** update googleapis/release-please-action action to v5 ([#280](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/280)) ([0b2e9a0](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0b2e9a0239c87b8819be3e3108962fa478e411fd))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.140.0 ([#281](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/281)) ([3bd954b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3bd954b50ce9b3e1eb9e46cf17d9d0b95156758d))

## [0.16.26](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.25...v0.16.26) (2026-04-25)


### Miscellaneous Chores

* **deps:** update actions/create-github-app-token digest to 1b10c78 ([#271](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/271)) ([0779292](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0779292074aa62336ab4935ee0ec7dcb1e6d7148))
* **deps:** update azure/setup-kubectl digest to 8293235 ([#272](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/272)) ([bdf4fc5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/bdf4fc518651ecf3ad308e76203f01abfd1e66e9))
* **deps:** update External Secrets Operator version to 2.4.0 ([#279](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/279)) ([9e5591f](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9e5591f7b679f8b4c8c6491dd5dcc95fe14370f5))
* **deps:** update googleapis/release-please-action digest to 5c625bf ([#273](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/273)) ([81edae4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/81edae47676527ecc441a72083d946f04c6f7f85))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.126.0 ([#275](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/275)) ([356a837](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/356a8371d210f8dff6357cc8fdddb6101e456111))
* **deps:** update updatecli/updatecli-action action to v3 ([#276](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/276)) ([c64670a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c64670ab4a8075201b40d64fd4960701c995ebda))
* **deps:** update updatecli/updatecli-action action to v3.1.2 ([#277](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/277)) ([8e52f31](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/8e52f31fbdf5f50475c32a1bb209c1f17394d70b))
* **deps:** update updatecli/updatecli-action action to v3.1.3 ([#278](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/278)) ([0549e82](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0549e82d51dcf38c7a97d4a02fbce2e18ac2d3d0))

## [0.16.25](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.24...v0.16.25) (2026-04-13)


### Miscellaneous Chores

* **deps:** update azure/setup-helm action to v5 ([#266](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/266)) ([7b72dbb](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/7b72dbb9aa5d4f4712367983613f7809878ee2b1))
* **deps:** update azure/setup-kubectl action to v5 ([#268](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/268)) ([549b753](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/549b753def9f4d89972d7cd5b649f4b2834b3567))
* **deps:** update External Secrets Operator version to 2.3.0 ([#270](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/270)) ([99890a5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/99890a5eec4fa40f1b39ffe61b04b23ae3833d53))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.99.1 ([#269](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/269)) ([5d7106c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5d7106c573526723e01cd62fbb17d6b43e06f0c5))

## [0.16.24](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.23...v0.16.24) (2026-03-21)


### Miscellaneous Chores

* **deps:** update actions/create-github-app-token action to v3 ([#263](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/263)) ([4ae5a72](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/4ae5a7278a5b0a0fd1a4c4d602d668cc242b3333))
* **deps:** update actions/create-github-app-token digest to fee1f7d ([#261](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/261)) ([39e0aa3](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/39e0aa3329e981c4c6a813604e79b7a36807bf10))
* **deps:** update External Secrets Operator version to 2.2.0 ([#265](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/265)) ([3621f7a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3621f7a0df0077e624c661f3023e7c7332a8c767))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.59.4 ([#259](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/259)) ([a0b3e60](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a0b3e60d8eb1c7b2413e56122fbac73e90ad8029))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.76.2 ([#264](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/264)) ([d6a3417](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d6a3417e962665c4fcb5ce483600c09ccecc0dfb))
* **deps:** update terraform-linters/setup-tflint action to v6.2.2 ([#262](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/262)) ([1e8c557](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1e8c5573652e138e776fe53faf654766df3944b8))

## [0.16.23](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.22...v0.16.23) (2026-03-08)


### Bug Fixes

* update example to use latest k8s module v0.32.1 ([#257](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/257)) ([0ca8f51](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0ca8f5178e984aab3fa74c56a8ae95e24585a4a0))


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 2.1.0 ([#258](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/258)) ([a1cb723](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a1cb72328ad1bc626a5fc4750d8d697dffeefa60))
* **deps:** update hashicorp/setup-terraform action to v4 ([#255](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/255)) ([608bd3d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/608bd3dc31326a8e5571807582befcdd0d71c62d))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.31.1 ([#253](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/253)) ([985f805](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/985f805fcbad729d6a729e327bb14c5c4604b8d1))

## [0.16.22](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.21...v0.16.22) (2026-02-22)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 2.0.1 ([#251](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/251)) ([7934b22](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/7934b2238e808c437f026750acff15774ca4b530))

## [0.16.21](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.20...v0.16.21) (2026-02-18)


### Bug Fixes

* use floor version constraints for provider versions ([#250](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/250)) ([eae912d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/eae912df5fbb1786e1e7b83aee452c5fd533a7d4))


### Miscellaneous Chores

* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.15.1 ([#249](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/249)) ([e49b823](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e49b823b1ee082529e17c1b0807ae1c4262bd679))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43.4.3 ([#247](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/247)) ([cca5c15](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/cca5c15965e4e201a90e4b836ecd6d78374ded64))

## [0.16.20](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.19...v0.16.20) (2026-02-07)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 2.0.0 ([#246](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/246)) ([9571e16](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9571e16ecdd5e5ad5063a380a1e9702dabc6dce8))
* **deps:** update localstack/setup-localstack action to v0.2.5 ([#244](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/244)) ([2346c52](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2346c52aa664670ca9f841e897fb9fd9976c0ff9))

## [0.16.19](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.18...v0.16.19) (2026-02-04)


### Miscellaneous Chores

* **deps:** update actions/checkout digest to de0fac2 ([#242](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/242)) ([d1016ab](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d1016abb9ff44237aea4c83e89a83764a1a2af46))
* **deps:** update External Secrets Operator version to 1.3.2 ([#243](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/243)) ([2505655](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2505655fdbe8a91c2472108f024d6c4a984bd915))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.84.0 ([#238](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/238)) ([267f1e8](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/267f1e8fe5e665c43cdbcfc13fb0c5bf2312238e))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.95.1 ([#240](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/240)) ([7bdd555](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/7bdd5554cb6bd27969e70f8d3e53ed59051bd74d))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v43 ([#241](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/241)) ([9991763](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/99917633c88ff0d0514c65a6f03cbecccfabafcf))

## [0.16.18](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.17...v0.16.18) (2026-01-24)


### Miscellaneous Chores

* **deps:** update actions/checkout action to v6.0.2 ([#236](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/236)) ([1369598](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/13695986480b6e5e95d8cc4e2a7c0897d976cc07))
* **deps:** update actions/setup-python action to v6.2.0 ([#235](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/235)) ([0c44aeb](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0c44aeb7b92dd038cacd00e5de8245d055ef112f))
* **deps:** update External Secrets Operator version to 1.3.1 ([#237](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/237)) ([e9a5677](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e9a567784a1f35502ffee59c0a3940eab74ae1ea))
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.24.0 ([#234](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/234)) ([96684ff](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/96684ff76fcef02ba2cb0ba921b6a830c301ab8b))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.104.1 ([#229](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/229)) ([d86a49b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d86a49ba856cdf776c393ad70f9d07a17d74b790))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.105.0 ([#232](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/232)) ([b1a015a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b1a015a0c2560ca292b53795d37b680330ba5c75))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.71.0 ([#231](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/231)) ([fa7a0ad](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/fa7a0adffb3fe2d2365533f81e76d458d0c73e85))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.78.1 ([#233](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/233)) ([f3eba22](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f3eba2294c74ddb700ba8b528007bffb6d89f4d5))

## [0.16.17](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.16...v0.16.17) (2026-01-03)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 1.2.1 ([#228](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/228)) ([757ae69](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/757ae6934f94290608e760c131f97ca56aa74dbd))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.64.1 ([#225](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/225)) ([736ff99](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/736ff9958968cad7148f862737683a0d9322ea6e))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.66.11 ([#227](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/227)) ([e7ff4fc](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e7ff4fce021e5a0d98962abefb6d868771c52920))

## [0.16.16](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.15...v0.16.16) (2025-12-20)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 1.2.0 ([#224](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/224)) ([89c8e4e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/89c8e4e319149c2afab409ec39cd28941a5f05e2))
* update helm version to 3.19.4 in workflow ([#222](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/222)) ([0ebbd0e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0ebbd0e65c40848f738edb2997176bc14af1ea00))

## [0.16.15](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.14...v0.16.15) (2025-12-08)


### Miscellaneous Chores

* **deps:** update actions/checkout action to v6.0.1 ([#214](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/214)) ([bcb37b1](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/bcb37b1fee2c654989db6fdd2f96765b19750f04))
* **deps:** update actions/checkout digest to 8e8c483 ([#213](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/213)) ([44a012c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/44a012cc694ca9071e3817e4c2d91a1e0911ab1a))
* **deps:** update actions/create-github-app-token digest to 29824e6 ([#216](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/216)) ([a7335ed](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a7335edfc9acdeb1b18902e36a2c09b0dae92975))
* **deps:** update actions/setup-python action to v6.1.0 ([#211](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/211)) ([d05763d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d05763d2b60ac892f5aae37a690dd2d5d5820d2c))
* **deps:** update External Secrets Operator version to 1.1.1 ([#221](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/221)) ([359bdab](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/359bdabfd6616aec694253ee41ccb038b3005375))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.19.3 ([#209](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/209)) ([9ca9229](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9ca92292f27f1277c9753f75fa99335ad93c55d7))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.27.0 ([#212](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/212)) ([da75000](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/da7500029d150979a6ffc9bf7c4b41c18fc094da))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42.39.2 ([#218](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/218)) ([6f7b729](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/6f7b7291b427d4e89a59b18dc01db2f5545def43))
* pin Helm version in CI workflow configuration ([#220](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/220)) ([42aedbb](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/42aedbba857ddd6769c94a6a801acbbc60aed18c))

## [0.16.14](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.13...v0.16.14) (2025-11-22)


### Miscellaneous Chores

* **deps:** update actions/checkout action to v5.0.1 ([#204](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/204)) ([04869f5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/04869f5045351080216ecdbe08b14843daecb76d))
* **deps:** update actions/checkout action to v6 ([#206](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/206)) ([736cd4a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/736cd4a1c1396a78a2f38fc97425b4b274001522))
* **deps:** update actions/checkout digest to 93cb6ef ([#203](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/203)) ([21b55ef](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/21b55ef81819f79b59c4f52a9049890cc7ea28c3))
* **deps:** update actions/create-github-app-token digest to 7e473ef ([#208](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/208)) ([b2901ed](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b2901ed26af93aad6109f0e59d7d760810cf14b6))
* **deps:** update External Secrets Operator version to 1.1.0 ([#207](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/207)) ([fdf4044](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/fdf40445981fa41d7bdeb7c219d24d7c35c52586))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.104.0 ([#205](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/205)) ([9920fd8](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9920fd8f465279c6b05a1e96a930aad7a942b83b))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.173.1 ([#201](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/201)) ([5c8c19b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5c8c19b7d0857be6409d7b3384e617c0981f609f))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v42 ([#202](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/202)) ([c6b2b39](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c6b2b39157f09d777a054823b44e2ca9e7b13bd7))
* **workflows:** enhance PR automerge with dynamic token retrieval ([#199](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/199)) ([f911cc2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f911cc2b72514438b8696fd8e5dc5888995f77b4))

## [0.16.13](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.12...v0.16.13) (2025-11-09)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 1.0.0 ([#198](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/198)) ([bdb7e70](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/bdb7e70f143f575656e4e74c8b0caaf8350a85a6))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.168.1 ([#197](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/197)) ([25c8f34](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/25c8f34b0faddbea18c72a3d932f7d19d6cc53e8))
* **deps:** update terraform-linters/setup-tflint action to v6.2.1 ([#195](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/195)) ([894dc7d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/894dc7d786e8be4ab6786058fe5646cfebe39bf6))

## [0.16.12](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.11...v0.16.12) (2025-10-25)


### Miscellaneous Chores

* **config:** remove outdated package rules for Renovate ([#190](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/190)) ([044c8e2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/044c8e2124356ce12bd1b091dd43ebb47a904786))
* **deps:** update External Secrets Operator version to 0.20.4 ([#194](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/194)) ([3d3936d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3d3936d589352a2fb45b0307ae0488fc4226e628))
* **deps:** update googleapis/release-please-action digest to 16a9c90 ([#193](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/193)) ([7b113f7](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/7b113f74e33a1ee54f71f9e2f5d2e969e96d5391))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.103.0 ([#192](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/192)) ([43135bd](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/43135bde20c706748e0a74bd216028504dabf55d))

## [0.16.11](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.10...v0.16.11) (2025-10-15)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 0.20.3 ([#189](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/189)) ([0bea85a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0bea85ab40c2066beac11ea391e45a7d02d8b007))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.101.1 ([#177](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/177)) ([3b574a0](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3b574a0fd2832a6791af99afc21687901f8b6dcf))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.102.0 ([#188](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/188)) ([a9483cb](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a9483cb276c8c07cb9a408107ae6008cc881fae0))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.135.3 ([#160](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/160)) ([e8f769b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e8f769b0facb104e144e5d3bf764f5ddcfb875c9))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.135.4 ([#162](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/162)) ([caad7ff](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/caad7ffa0a32a88ec4a7f80d1abcc5a9dfc57fac))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.135.5 ([#163](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/163)) ([4dfe6a1](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/4dfe6a1fc95ccc2a8a28fe08a607b301ebd14af6))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.136.0 ([#164](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/164)) ([02efd4c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/02efd4cebd00915f2be9f063c019072ff2d2997d))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.137.0 ([#165](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/165)) ([484f6d7](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/484f6d744d4cef7d91777acbf00f083d7a73a060))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.137.1 ([#166](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/166)) ([d89c9fb](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d89c9fbca2a3255f5f915d607db7d06cda63ce4c))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.137.3 ([#167](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/167)) ([78fe6c3](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/78fe6c385febc096a52dadb5e1aa0162586929a9))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.138.1 ([#169](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/169)) ([ecef104](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/ecef1041b2a1c3c5374827ec1d745b29f4b3e74e))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.138.4 ([#170](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/170)) ([3a812bc](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3a812bc85693793da71989518389a76ef022e1ae))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.138.5 ([#171](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/171)) ([5c256de](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5c256decc8ca313d4d8cf57d3c55739e015f4d2c))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.140.1 ([#172](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/172)) ([4fd35b6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/4fd35b604de229878f7a61b247f7da6c647e92c7))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.141.0 ([#173](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/173)) ([23a5909](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/23a590997883c1333751cb6b1647ca8215ea102d))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.142.0 ([#174](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/174)) ([3371e94](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3371e94de42feb6fbedb273821fba9f0c98c87c0))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.143.0 ([#175](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/175)) ([0c98003](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0c98003e4872add604cb9e2a6b2529d1a815ac05))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.143.1 ([#176](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/176)) ([e3e2ce6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e3e2ce61d62a32645f7fc4f66b9abf19add1d4d8))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.143.3 ([#178](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/178)) ([bb30ff6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/bb30ff6c85f7f320f8a74b71823e69a5913b6705))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.144.0 ([#179](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/179)) ([67ea321](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/67ea3215d8dedae74698bdf8cd7de6b7e6a6e110))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.144.1 ([#180](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/180)) ([c21941e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c21941eca46e276651552b2f179100c5e8621985))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.144.3 ([#181](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/181)) ([0c299d6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/0c299d6cbab3e43289cfa9ab94d01f0b79dfba77))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.144.4 ([#182](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/182)) ([f72a464](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f72a4645ceea6a22150d6f6e96aca46b9ca19221))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.145.1 ([#183](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/183)) ([5506ac3](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5506ac31555eb0ae2aed4cfe4e287db7b39c7450))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.145.3 ([#184](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/184)) ([d03b792](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d03b79202b06da569b2d9a0e6ed78a5bedfa363b))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.146.0 ([#185](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/185)) ([6fd3fc2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/6fd3fc208a86ca7ce5d6f894ab7f0b70dc01173b))
* **deps:** update pre-commit hook renovatebot/pre-commit-hooks to v41.148.1 ([#187](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/187)) ([f1a0b9a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f1a0b9a27a41e6de3c09249c8f6781db43586a3a))
* **deps:** update terraform-linters/setup-tflint action to v6.2.0 ([#168](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/168)) ([d73cbcd](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d73cbcd6b263c17ffc0639de18efb3247c17d107))


### Continuous Integration

* add daily schedule for pre-commit hook updates ([#186](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/186)) ([1ab257d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1ab257dfa8b67ac7d66a4c3ea5bc49e845e12b5a))

## [0.16.10](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.9...v0.16.10) (2025-10-04)


### Miscellaneous Chores

* add renovate pre-commit check ([#155](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/155)) ([5b3404d](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5b3404d1b091c7ee43938aff9e12ee20a7edb6d1))
* **deps:** update External Secrets Operator version to 0.20.2 ([#159](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/159)) ([98d6935](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/98d69354b575e638526b9e65886e055d822c46ea))
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.23.0 ([#156](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/156)) ([dbb38f2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/dbb38f2994e240c4ffe92c8af56caff91c4baf16))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.100.1 ([#152](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/152)) ([3ce8fb7](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3ce8fb778b9d6e50d0e056b91d8ed2644279915d))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.101.0 ([#154](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/154)) ([c87b568](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c87b56832c3c6ebc50f10b7659df26485c5d04fa))
* **deps:** update terraform-linters/setup-tflint action to v6 ([#157](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/157)) ([65dda70](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/65dda7071bbfdf0ee6a4df5820f7638b8689422d))
* **deps:** update terraform-linters/setup-tflint action to v6.1.0 ([#158](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/158)) ([eaf8ec7](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/eaf8ec7b57fb662d4fb26e97a5fb92a464d2879f))

## [0.16.9](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.8...v0.16.9) (2025-09-23)


### Miscellaneous Chores

* **deps:** update actions/checkout action to v5 ([#142](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/142)) ([888ba69](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/888ba69be13043183755160ac0bce919d2af0a30))
* **deps:** update actions/create-github-app-token digest to 6701853 ([#150](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/150)) ([9ed4457](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/9ed445716e284a5ea971b9d17cf54678cb3ef579))
* **deps:** update actions/create-github-app-token digest to a8d6161 ([#143](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/143)) ([f9fcb88](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f9fcb88db1544a1f68137bdac8a8b15405b83c4b))
* **deps:** update actions/setup-python action to v6 ([#149](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/149)) ([69afb4c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/69afb4ce359f2d7fe92219aa1a6be94301c2f09c))
* **deps:** update azure/setup-helm action to v4.3.1 ([#147](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/147)) ([4638f8c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/4638f8c6ce313d3407d4a3c0a429dccf64f0eb76))
* **deps:** update External Secrets Operator version to 0.19.2 ([#145](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/145)) ([1c0d4c3](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1c0d4c327839c0c5a4d749f425aec8e1dea0de5b))
* **deps:** update External Secrets Operator version to 0.20.1 ([#151](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/151)) ([b5a36e4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b5a36e4e7c6a17f444bc7f7c86928059e12c779c))
* **deps:** update googleapis/release-please-action digest to c2a5a2b ([#148](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/148)) ([fd5fe25](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/fd5fe2521be4019829bf05d8b1d360fcdf78fd12))
* **deps:** update pre-commit hook pre-commit/pre-commit-hooks to v6 ([#138](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/138)) ([c707989](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/c70798907a5b73e6e9c4ecdc554324527aec22a1))
* **deps:** update terraform-linters/setup-tflint action to v5 ([#144](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/144)) ([1fff741](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1fff741ec9f2eca5c0a7e30027eed30f321d583d))


### Continuous Integration

* add GitHub Actions workflow for release-please ([#146](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/146)) ([d6d0ac2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d6d0ac2a9723ec475101ebdff03f2ca4e6bd0675))

## [0.16.8](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.7...v0.16.8) (2025-08-09)


### Miscellaneous Chores

* **deps:** update actions/create-github-app-token digest to 0f859bf ([#136](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/136)) ([49d9509](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/49d95098feebff9567c43ee6fd1baf76d53b69be))
* **deps:** update External Secrets Operator version to 0.19.1 ([#137](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/137)) ([f5618cd](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/f5618cdd13bcf1f292958a0b6d678906c55a5793))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.100.0 ([#134](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/134)) ([58c8363](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/58c8363249555e8357b9a51e5ce7ed99cb0a4466))

## [0.16.7](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.6...v0.16.7) (2025-08-03)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 0.19.0 ([#133](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/133)) ([93e80b8](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/93e80b83f82d835b118148f4efdd2557dcb4b6cd))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.99.5 ([#131](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/131)) ([b337a02](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b337a0268af878ded15f38eeefe9e846a00cab47))

## [0.16.6](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.5...v0.16.6) (2025-07-04)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 0.18.2 ([#129](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/129)) ([6ccf10f](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/6ccf10fc6884a6af0936db6616380bbb806093ce))

## [0.16.5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.4...v0.16.5) (2025-06-27)


### Miscellaneous Chores

* **deps:** update azure/setup-kubectl digest to 776406b ([#126](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/126)) ([203b112](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/203b11208fa7e397b394e2765fa13fb5fe00f9a1))
* **deps:** update External Secrets Operator version to 0.18.1 ([#128](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/128)) ([5e029c8](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5e029c89bfdd2a359459fbcce98c8581b0dfd37f))

## [0.16.4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.3...v0.16.4) (2025-06-19)


### Miscellaneous Chores

* **deps:** update terraform aws to v6 ([#124](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/124)) ([dc528e4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/dc528e4f695ade34c34d1d947c4249bcb4bccca2))

## [0.16.3](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.2...v0.16.3) (2025-06-18)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 0.18.0 ([#123](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/123)) ([d3b39aa](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d3b39aadd0d53a96421a3c48c923fea1a4cabc0c))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.99.1 ([#118](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/118)) ([cae6980](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/cae69802790f36a872541a6274fa5407c8d9784c))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.99.3 ([#121](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/121)) ([3bcd8f4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3bcd8f4d0e7856d59465bb8157cddee0aa8e6b24))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.99.4 ([#122](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/122)) ([e9c6b9e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e9c6b9ea5f7e18c884bdfce4f83265a0d751ddca))

## [0.16.2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.1...v0.16.2) (2025-05-17)


### Miscellaneous Chores

* **deps:** update External Secrets Operator version to 0.17.0 ([#114](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/114)) ([86a26b4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/86a26b42094314eef33164b732bbdd3dc6508b1a))
* remove unnecessary work flow for release please ([#117](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/117)) ([27ae61e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/27ae61ef1e01725fb7126853f9780eef1b315023))

## [0.16.1](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.16.0...v0.16.1) (2025-05-15)


### Bug Fixes

* update apiVersion for ClusterSecretStore ([#112](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/112)) ([e66a1c5](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/e66a1c5631104be823da9ca914834a872aaf603f))


### Miscellaneous Chores

* **deps:** update actions/create-github-app-token digest to 30bf625 ([#108](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/108)) ([3008450](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/300845054e1d97f910e661a01e1dc5b53c19900b))
* **deps:** update actions/create-github-app-token digest to db3cdf4 ([#109](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/109)) ([1d6a55b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/1d6a55bfd2dcf5001c7bfe8a51db30c5b8fa02b3))
* **deps:** update actions/create-github-app-token digest to df432ce ([#110](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/110)) ([d86363f](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/d86363fe4310535df7244414784770de1b9368a0))
* **deps:** update actions/setup-python action to v5.6.0 ([#106](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/106)) ([07dfd47](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/07dfd47fe5b787aa6a87ca6071fc028f0fcaa37c))
* **deps:** update External Secrets Operator version to 0.16.2 ([#111](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/111)) ([07724e4](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/07724e4db45a66a617b82f66e0fff2c001e6360b))
* **deps:** update External Secrets Operator version to 0.17.0 ([#113](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/113)) ([5e1eb9c](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/5e1eb9cd8b86e6d3af35bb0b4243deb244c3f82a))

## [0.16.0](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/compare/v0.15.1...v0.16.0) (2025-04-17)


### Features

* **config:** disable kustomize integration in Renovate config ([#101](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/101)) ([3ee0a30](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3ee0a30a7cc07cdc9f4ea822c80928e20f5c4435))
* configure pre-commit hooks and CI workflows ([#89](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/89)) ([a222733](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a222733272b405ff9e0ba92a048371d7383cbe21))
* update Terraform configurations and dependency versions ([#92](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/92)) ([db01f3a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/db01f3ad29e9510c14fc94d1cbd6ffa207940770))


### Miscellaneous Chores

* **deps:** add renovate.json ([#84](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/84)) ([a984629](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a984629c09d7ed2d8bcf05d0b422ac84e82fcc79))
* **deps:** bump actions/create-github-app-token from 1.12.0 to 2.0.2 ([#83](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/83)) ([716823e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/716823eb30a073c3ea1fb4ef5b15c616e764114b))
* **deps:** pin dependencies ([#85](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/85)) ([3808522](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3808522ddddc4bc8dde245c6724db8967b32dd4c))
* **deps:** update actions/create-github-app-token action to v2 ([#87](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/87)) ([23357ee](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/23357ee561be66475b1d035e033e97f5d9930379))
* **deps:** update External Secrets Operator version to 0.16.0 ([#100](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/100)) ([a406b37](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/a406b37097c0829723b4f0f633072fa4d55fc698))
* **deps:** update External Secrets Operator version to 0.16.1 ([#105](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/105)) ([2bf6929](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/2bf6929b5e5a43d9dca2a06b0fb09c4fd6ab612e))
* **deps:** update localstack/setup-localstack action to v0.2.4 ([#93](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/93)) ([3dda1d2](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/3dda1d228e70df3e3608ff453b28f8c473a3bfeb))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.99.0 ([#98](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/98)) ([963875a](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/963875a270a4e89876f22a1ca241e5bb5ae8df1a))
* **deps:** update terraform github.com/opzkit/terraform-aws-k8s to v0.19.1 ([#95](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/95)) ([665589e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/665589e8e3216636c66341c10887a6f9819395d1))
* **deps:** update terraform github.com/opzkit/terraform-aws-k8s-network to v0.1.1 ([#97](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/97)) ([6b8aeba](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/6b8aebaad2eb5ac620edffb33e1a534396ba9651))
* **deps:** update terraform github.com/opzkit/terraform-aws-kops-state-store to v0.6.0 ([#96](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/96)) ([42e7a7b](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/42e7a7b0f5245e23f63bdbbbb8a1755ab0b52d11))
* update pre-commit flow ([#91](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/91)) ([b40213e](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b40213e20873cbd3ad7216cb4db0b8e7f698092c))


### Continuous Integration

* **updatecli:** enable squash merging and title usage for automerge ([#104](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/issues/104)) ([b807d23](https://github.com/opzkit/terraform-aws-k8s-addons-external-secrets-operator/commit/b807d231fc15218bb981afb20b5d2165779b0763))
