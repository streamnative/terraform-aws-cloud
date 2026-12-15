# Changelog

Releases after 4.11.0 are the repository's `vX.Y.Z` tags; each tag's message lists its changes.

## [4.11.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.10.0...v4.11.0) (2026-09-05)


### Features

* **iam:** grant karpenter ec2 instance-status and capacity-reservation reads ([#194](https://github.com/streamnative/terraform-aws-cloud/issues/194)) ([2265e5f](https://github.com/streamnative/terraform-aws-cloud/commit/2265e5f00fca39576313d5432b94f6959e0c8b52))

## [4.10.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.9.0...v4.10.0) (2026-08-26)


### Features

* **dns-bucket:** add optional sqlworkspace S3 bucket ([#191](https://github.com/streamnative/terraform-aws-cloud/issues/191)) ([ae77276](https://github.com/streamnative/terraform-aws-cloud/commit/ae77276ca8fc05c71906df01cf6fcd427a4e6346))
* **rds:** add private PostgreSQL module ([#193](https://github.com/streamnative/terraform-aws-cloud/issues/193)) ([020ae0c](https://github.com/streamnative/terraform-aws-cloud/commit/020ae0cbfb688fe14151c4baf235cc29ef39337f))

## [4.9.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.8.0...v4.9.0) (2026-05-14)


### Features

* allow overriding S3 bucket names in dns-bucket module ([#185](https://github.com/streamnative/terraform-aws-cloud/issues/185)) ([bcd1546](https://github.com/streamnative/terraform-aws-cloud/commit/bcd154652752c70751a31c77d3f99f84b4f40679))
* **iam:** manage AWS Load Balancer Controller policy inline ([#188](https://github.com/streamnative/terraform-aws-cloud/issues/188)) ([682e686](https://github.com/streamnative/terraform-aws-cloud/commit/682e68689ddb409ce2eb0475c72cc81ffcb30c9d))
* **vpc:** add Interface VPC endpoint for S3 Tables ([#190](https://github.com/streamnative/terraform-aws-cloud/issues/190)) ([a1436d8](https://github.com/streamnative/terraform-aws-cloud/commit/a1436d8d718df50c8109ef0b4bec016553703eae))

## [4.8.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.7.0...v4.8.0) (2026-04-29)


### Features

* Migrate to a standard name for adding extra tags ([#186](https://github.com/streamnative/terraform-aws-cloud/issues/186)) ([1c0c27d](https://github.com/streamnative/terraform-aws-cloud/commit/1c0c27d8ecd8e71d4ca4df1efaaa79e64d35c18a))

## [4.7.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.6.0...v4.7.0) (2026-03-10)


### Features

* **bucket:** make velero bucket optional ([#180](https://github.com/streamnative/terraform-aws-cloud/issues/180)) ([61833d5](https://github.com/streamnative/terraform-aws-cloud/commit/61833d5ee10b5df4259bc5e9dfa1ffe537b708bf))
* **iam:** disable velero iam role by default ([#181](https://github.com/streamnative/terraform-aws-cloud/issues/181)) ([b65f251](https://github.com/streamnative/terraform-aws-cloud/commit/b65f251ca62c4d055c133fa6fd46df58e99886e0))

## [4.6.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.5.0...v4.6.0) (2026-02-25)


### Features

* **iam:** support loki s3 iam role ([#176](https://github.com/streamnative/terraform-aws-cloud/issues/176)) ([4af4853](https://github.com/streamnative/terraform-aws-cloud/commit/4af48535efed0ec65e72e957388da3dbee82b9ec))
* support node_pool_ami_type ([#178](https://github.com/streamnative/terraform-aws-cloud/issues/178)) ([d93c41b](https://github.com/streamnative/terraform-aws-cloud/commit/d93c41b0bf7d69bea8043583d4577a2320876367))


### Bug Fixes

* potential inconsistent conditional result types ([#179](https://github.com/streamnative/terraform-aws-cloud/issues/179)) ([20d6310](https://github.com/streamnative/terraform-aws-cloud/commit/20d631018e9556c8a11ecd7b65088c65437299c9))

## [4.5.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.4.0...v4.5.0) (2025-12-24)


### Features

* add capacity type node groups to allow for spot nodes ([#152](https://github.com/streamnative/terraform-aws-cloud/issues/152)) ([eb6f292](https://github.com/streamnative/terraform-aws-cloud/commit/eb6f2926d1b2238136bf5f710e585934d470d51a))
* **iam:** add iam:ListInstanceProfiles permission for karpenter 1.7.0+ ([#171](https://github.com/streamnative/terraform-aws-cloud/issues/171)) ([b49e353](https://github.com/streamnative/terraform-aws-cloud/commit/b49e3534a2f30417d9a69aef87bf18fc9dc103a4))


### Bug Fixes

* **iam:** make karpenter and cluster-autoscaler mutual exclusion ([#175](https://github.com/streamnative/terraform-aws-cloud/issues/175)) ([0998bb4](https://github.com/streamnative/terraform-aws-cloud/commit/0998bb479b13ee4e6adb6b42b50916d5632a3112))

## [4.4.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.3.2...v4.4.0) (2025-07-31)


### Features

* add iam submodule for managing applications iam ([#162](https://github.com/streamnative/terraform-aws-cloud/issues/162)) ([8ea10c0](https://github.com/streamnative/terraform-aws-cloud/commit/8ea10c0e4d4d9d2e5176048c3899c5155f7c6c1a))
* support loki bucket for aws BYOC poolmembers  ([#170](https://github.com/streamnative/terraform-aws-cloud/issues/170)) ([92713e7](https://github.com/streamnative/terraform-aws-cloud/commit/92713e7805b6e66aab0d825e7fea51c2466c3a9a))
* **vpc:** add enable_s3_gateway_endpoint variable ([#168](https://github.com/streamnative/terraform-aws-cloud/issues/168)) ([5211726](https://github.com/streamnative/terraform-aws-cloud/commit/52117262556d3d882a42157a99fc212a3bf0e799))
* **vpc:** add s3 gateway endpoint ([#165](https://github.com/streamnative/terraform-aws-cloud/issues/165)) ([9e5a88b](https://github.com/streamnative/terraform-aws-cloud/commit/9e5a88b6c641354301a12498f0ac23dd4957162b))


### Reverts

* support loki bucket for aws BYOC poolmembers ([#169](https://github.com/streamnative/terraform-aws-cloud/issues/169)) ([055f7f2](https://github.com/streamnative/terraform-aws-cloud/commit/055f7f2a6e54de142ed976f4284fe87200b16e10))

## [4.3.2](https://github.com/streamnative/terraform-aws-cloud/compare/v4.3.1...v4.3.2) (2025-06-19)


### Bug Fixes

* Remove unused applications ([#163](https://github.com/streamnative/terraform-aws-cloud/issues/163)) ([2254307](https://github.com/streamnative/terraform-aws-cloud/commit/2254307595ca1d514073aa6f89e105df6a00603a))

## [4.3.1](https://github.com/streamnative/terraform-aws-cloud/compare/v4.3.0...v4.3.1) (2025-05-14)


### Bug Fixes

* conditional set env rather than null value ([#159](https://github.com/streamnative/terraform-aws-cloud/issues/159)) ([7a4e9c3](https://github.com/streamnative/terraform-aws-cloud/commit/7a4e9c326a266289b30f2fbfd4005cb938fd84a5))

## [4.3.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.2.1...v4.3.0) (2025-05-13)


### Features

* add variable enable_vpc_cni_prefix_delegation ([#157](https://github.com/streamnative/terraform-aws-cloud/issues/157)) ([632789b](https://github.com/streamnative/terraform-aws-cloud/commit/632789bf9edd7a584d08c748e268463b78baa902))

## [4.2.1](https://github.com/streamnative/terraform-aws-cloud/compare/v4.2.0...v4.2.1) (2025-05-07)


### Bug Fixes

* **vpc:** region regex validation ([#155](https://github.com/streamnative/terraform-aws-cloud/issues/155)) ([9b5ce47](https://github.com/streamnative/terraform-aws-cloud/commit/9b5ce47e533642fa282554910384fab7af2665de))

## [4.2.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.1.2...v4.2.0) (2025-03-04)


### Features

* take over self-managed add-ons with Amazon EKS add-ons ([#153](https://github.com/streamnative/terraform-aws-cloud/issues/153)) ([60a8b1d](https://github.com/streamnative/terraform-aws-cloud/commit/60a8b1d0a83d03addb664477a6b32c353187d3c9))

## [4.1.2](https://github.com/streamnative/terraform-aws-cloud/compare/v4.1.1...v4.1.2) (2024-12-12)


### Bug Fixes

* restrict cluster iam role name prefix length ([#150](https://github.com/streamnative/terraform-aws-cloud/issues/150)) ([8c50e1f](https://github.com/streamnative/terraform-aws-cloud/commit/8c50e1fb9f4e971c924549db4226e1c106e81c27))

## [4.1.1](https://github.com/streamnative/terraform-aws-cloud/compare/v4.1.0...v4.1.1) (2024-11-27)


### Bug Fixes

* update release CI ([#148](https://github.com/streamnative/terraform-aws-cloud/issues/148)) ([d2f67da](https://github.com/streamnative/terraform-aws-cloud/commit/d2f67da974035398a8cc6a00ad2c3e4f552cbad9))

## [4.1.0](https://github.com/streamnative/terraform-aws-cloud/compare/v4.0.0...v4.1.0) (2024-11-20)


### Features

* add module for dns and bucket ([#145](https://github.com/streamnative/terraform-aws-cloud/issues/145)) ([8b7202b](https://github.com/streamnative/terraform-aws-cloud/commit/8b7202b17bb7abe4e0f84e7785efbe1fa4c42635))

## [4.0.0](https://github.com/streamnative/terraform-aws-cloud/compare/v3.3.0...v4.0.0) (2024-11-12)


### ⚠ BREAKING CHANGES

* support generic adoption variables ([#140](https://github.com/streamnative/terraform-aws-cloud/issues/140))

### Features

* support generic adoption variables ([#140](https://github.com/streamnative/terraform-aws-cloud/issues/140)) ([5008783](https://github.com/streamnative/terraform-aws-cloud/commit/5008783e9a3d856d9e16309c73aa5930479389f0))

## [3.3.0](https://github.com/streamnative/terraform-aws-cloud/compare/v3.2.0...v3.3.0) (2024-11-03)


### Features

* add new variables for forward compatibility ([#142](https://github.com/streamnative/terraform-aws-cloud/issues/142)) ([269b38f](https://github.com/streamnative/terraform-aws-cloud/commit/269b38fbc31e9464921ddf046629fb4ccaee7c4c))

## [3.2.0](https://github.com/streamnative/terraform-aws-cloud/compare/v3.1.0...v3.2.0) (2024-09-10)


### Features

* Expose route tables info ([#138](https://github.com/streamnative/terraform-aws-cloud/issues/138)) ([13d1412](https://github.com/streamnative/terraform-aws-cloud/commit/13d141209539f4ef25eae9f87284eba0c0397170))

## [3.1.0](https://github.com/streamnative/terraform-aws-cloud/compare/v3.0.0...v3.1.0) (2024-06-30)


### Features

* add availability_zones to vpc module ([#135](https://github.com/streamnative/terraform-aws-cloud/issues/135)) ([c85f5e2](https://github.com/streamnative/terraform-aws-cloud/commit/c85f5e2b737d12543262b6502ac01576879d6113))

## [3.0.0](https://github.com/streamnative/terraform-aws-cloud/compare/v2.8.0...v3.0.0) (2024-05-21)


### ⚠ BREAKING CHANGES

* use shared route table for public subnet ([#125](https://github.com/streamnative/terraform-aws-cloud/issues/125))

### Features

* add new output eks which contains all outputs of module.eks ([#131](https://github.com/streamnative/terraform-aws-cloud/issues/131)) ([6f7739e](https://github.com/streamnative/terraform-aws-cloud/commit/6f7739eb8d41f6dfb971cc2eee6f7c9713977432))
* add output eks for provide convenient approach to access eks module's all outputs ([6f7739e](https://github.com/streamnative/terraform-aws-cloud/commit/6f7739eb8d41f6dfb971cc2eee6f7c9713977432))
* **cluster_autoscaler:** removed old k8s versions, added new ones ([#120](https://github.com/streamnative/terraform-aws-cloud/issues/120)) ([853aba8](https://github.com/streamnative/terraform-aws-cloud/commit/853aba86bd144b3462947f02ce83513569cd67af))
* Disable nodepool logging to cloudwatch by default ([#126](https://github.com/streamnative/terraform-aws-cloud/issues/126)) ([c9be3c1](https://github.com/streamnative/terraform-aws-cloud/commit/c9be3c188be0ab67927c799b52c1d88e6f3bb1e6))
* support disable nat gateway and use public subnet ([#132](https://github.com/streamnative/terraform-aws-cloud/issues/132)) ([4c1b508](https://github.com/streamnative/terraform-aws-cloud/commit/4c1b508055a51ab9a8df3efd92785a6ac9c95736))
* Support single zone node_group ([#133](https://github.com/streamnative/terraform-aws-cloud/issues/133)) ([8038bdf](https://github.com/streamnative/terraform-aws-cloud/commit/8038bdf08874221ac2778253148a97bd0c04aa8c))
* use shared route table for public subnet ([#125](https://github.com/streamnative/terraform-aws-cloud/issues/125)) ([12e5ff0](https://github.com/streamnative/terraform-aws-cloud/commit/12e5ff074f4dfb03d8804ccfdc6adbaa55198400))


### Bug Fixes

* Correct default value ([#128](https://github.com/streamnative/terraform-aws-cloud/issues/128)) ([25d8171](https://github.com/streamnative/terraform-aws-cloud/commit/25d8171ff57a4bb83d697c718289b12cb3030b6a))
* Optimize external-dns args to reduce api calls ([#124](https://github.com/streamnative/terraform-aws-cloud/issues/124)) ([5aa0166](https://github.com/streamnative/terraform-aws-cloud/commit/5aa01668a2735698d7ede1e31354e11529fe0710))

## [2.8.0](https://github.com/streamnative/terraform-aws-cloud/compare/v2.7.0...v2.8.0) (2023-08-24)


### Features

* upgrade istio chart to v0.8.6 ([#116](https://github.com/streamnative/terraform-aws-cloud/issues/116)) ([9cff6cc](https://github.com/streamnative/terraform-aws-cloud/commit/9cff6ccc5e5af0d9bb4814eb9fbe2d1e7bf02ece))

## [2.7.0](https://github.com/streamnative/terraform-aws-cloud/compare/v2.6.0...v2.7.0) (2023-07-28)


### Features

* support custom cluster service CIDR ([#108](https://github.com/streamnative/terraform-aws-cloud/issues/108)) ([e179318](https://github.com/streamnative/terraform-aws-cloud/commit/e17931884a4b1d6795621f8b9a61d3b4e79bef2f))


### Bug Fixes

* set create_iam_policies default to false ([#109](https://github.com/streamnative/terraform-aws-cloud/issues/109)) ([2c4c2b3](https://github.com/streamnative/terraform-aws-cloud/commit/2c4c2b3842b16e884f1bb41b8b66aec0addc6812))
* set create_iam_policies to false ([2c4c2b3](https://github.com/streamnative/terraform-aws-cloud/commit/2c4c2b3842b16e884f1bb41b8b66aec0addc6812))
