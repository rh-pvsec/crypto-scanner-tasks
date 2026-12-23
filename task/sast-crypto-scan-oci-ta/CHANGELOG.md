# Changelog

<!-- Format guidelines: https://keepachangelog.com/en/1.1.0/#how -->

## 0.4.2

### Changed

- Increased memory requests and limits for the `use-trusted-artifact` step to the recommended
  `4Gi` (from `64Mi` request / `512Mi` limit).
- Increased memory requests for the `rh-crypto-scanner` step from `2Gi` to `8Gi` to match its
  memory limit.

## 0.4.1

### Changed

- A failure of `mobster generate` in the `update-cbom-metadata` step no longer fails the task. A
  warning is logged and the step reports a `WARNING` `TEST_OUTPUT` result (otherwise `SUCCESS`),
  including the number of warnings. Any other failing command in the step still fails it.

## 0.4.0

### Changed

- The `rh-crypto-scanner`, `update-cbom-metadata` and `upload` steps are now skipped, reporting a
  `SKIPPED` test output, when `enable-cbom-generation-task` is not `true` in the `cluster-config`
  ConfigMap. Images built on those clusters no longer receive a `cbom.json` attachment and
  `CBOM_BLOB_URL` is empty. `FORCE_CBOM=true` still bypasses the check.
- A `cluster-config` ConfigMap that cannot be read is no longer treated as an opt-out: the scan
  runs with the open-source rules and the task reports a `WARNING` test output.

## 0.3.2

### Added

- `FORCE_CBOM` parameter to optionally force CBOM generation even if disabled in cluster config.
- `FORCE_RULES_IMAGE` parameter to optionally override the image used for additional proprietary CBOM rules.

### Changed

- Replaced hardcoded cluster names with dynamic configuration using the `cluster-config` ConfigMap (specifically the `enable-cbom-generation-task` and `additional-cbom-generation-rules-image` values) in the `konflux-info` namespace.
- Pinned the `crypto-finder-image` step image by digest instead of the mutable `latest` tag, using the `tag@sha256:` reference form already used by the other pinned images.

## 0.3.1

### Changed

- Tune compute resources in used-trusted-artifact and rh-crypto-scanner steps.

## 0.3.0

### Added

- Task result "CBOM_BLOB_URL" pointing to the blob created by pushing the CBOM to the registry.

## 0.2.2

### Changed

- Add Mobster step to add required metadata to the result CBOM. The CBOM now contains PURLs
  for identifying the scanned image.

## 0.2.1

### Changed

- Update and add computeResources on every step

## 0.2.0

### Changed

- Update list of clusters with mirror of proprietary rules image

### Removed

- Remove the obsolete `CACHI2_ARTIFACT` parameter from user pipelines

## 0.1.3

### Changed

- Use oficial crypto-scanner namespace to pull the crypto-rules-image on every staging cluster

## 0.1.2

### Changed

- Improve error handling when authenticating to quay.io using short lived token
- The task exits with a warning when the scan is expected to use proprietary rules but is unable to do so
- Manage SKIP_SBOM_GENERATION flow at script level

## 0.1.1

### Added

- Support for pulling the proprietary rules from the internal openshift registry when invoked in `stone-stage-p01`

## 0.1

### Added

- Initial release of sast-crypto-scan-oci-ta task
- Scans source code using crypto-finder-image with already provided open source rule sets
- It pulls proprietary rules when running in Red Hat Konflux clusters
- It uploads findings as an artifact
