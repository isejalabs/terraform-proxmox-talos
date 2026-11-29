# Changelog

All _notable_ changes to this project will be documented in this file, following the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. It won't include each and every change and commit (e.g. ci or documentation changes), but only the notable changes, in a human-readable format that commit messages sometimes do not provide.

This project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Hence, a change to the version number X.Y.Z will indicate a

- **X+1: breaking changes** in **major** version numbers,
- **Y+1: feature updates** (and possbily bug fixes) in **minor** version numbers, and
- **Z+1: bug fixes** only in **patch** version numbers.

Alongside this [CHANGELOG.md](CHANGELOG.md), please consult the [UPGRADE.md](UPGRADE.md) file, which is supposed to get enriched with detailed upgrade instructions for each release, especially for handling breaking changes.

<!--
> [!NOTE]
> [!TIP]
> [!IMPORTANT]
> [!WARNING]
> [!CAUTION]
-->

<!---
## [Unreleased Template]
### Changed

### Added

### Removed

### Fixed

## [X.Y.Z] - YYYY-MM-DD
-->

## [Unreleased]
### Changed

### Added

### Removed

### Fixed

## [7.8.0] - 2026-11-29

This feature release adds an optional per-node autostart setting for the Talos VMs, so that a node which is only started on demand can live in the same cluster as nodes that start with their Proxmox host. It is unset by default, so existing callers see no plan change.

### Added

- Optional per-node `on_boot` in `nodes`, which overrides `cluster.on_boot` for that VM, for example a worker on a host that is only powered on at times. Unset (the default) inherits the cluster value, so existing callers see no plan change ([#306](https://github.com/isejalabs/terraform-proxmox-talos/pull/306)).

## [7.7.0] - 2026-11-18

This feature release adds two optional per-node settings for the Talos VMs, so that several clusters sharing the same Proxmox hosts can be shut down in a defined order and be given different CPU priorities. Both are unset by default, so existing callers see no plan change.

### Added

- Allow setting the Proxmox startup order and shutdown timeout per node via the optional `startup` object (`order`, `up_delay`, `down_delay`) in `nodes`, so a host shutdown or reboot gives the VMs enough time and stops them in a defined order ([#301](https://github.com/isejalabs/terraform-proxmox-talos/pull/301)).
- Allow prioritizing and limiting the CPU use of the node VMs on the Proxmox host via the optional per-node `cpu_units` (relative weight under contention) and `cpu_limit` (hard cap in vCPU equivalents), so clusters sharing the same hosts do not starve each other ([#302](https://github.com/isejalabs/terraform-proxmox-talos/pull/302)). Changing either on a running node makes the provider restart that VM, see the [documentation](docs/variables.md#cpu-priority-and-limit).

## [7.6.1] - 2026-10-17

This patch release tightens permissions on the generated Talos machine secrets file.

### Fixed

- Set restrictive `0600` permissions on the generated Talos machine secrets file ([#283](https://github.com/isejalabs/terraform-proxmox-talos/pull/283)).

## [7.6.0] - 2026-10-15

This feature release adds direct USB passthrough to selected Talos VMs, enabling use of a USB Zigbee coordinator such as the ConBee II.

### Added

- Allow passing USB devices through to individual Talos VMs via per-node `usb_devices`, using either a Proxmox host device/port identifier or a cluster-wide USB resource mapping ([#276](https://github.com/isejalabs/terraform-proxmox-talos/pull/276)).

## [7.5.0] - 2026-10-14

This release restores Talos 1.14+ compatibility, broken by Talos's own move of several `v1alpha1` fields into dedicated configuration documents.

### Compatibility Note

The module now supports Talos v1.14 and newer again, in addition to the existing v1.12/v1.13 range (v1.15 untested). See [docs/talos-compatibility.md](docs/talos-compatibility.md) for the full compatibility matrix.

### Changed

- Machine config generation is now version-gated for Talos 1.14+: the fields this module sets that moved to dedicated configuration documents in Talos 1.14 (`machine.kubelet`, `machine.nodeLabels`, `machine.features.hostDNS`, `cluster.apiServer`, `cluster.controllerManager`, `cluster.scheduler`, `cluster.proxy`, `cluster.allowSchedulingOnControlPlanes`, and the default Flannel CNI) are now emitted on their new document (`KubeletConfig`, `KubeNodeConfig`, `KubeAPIServerConfig`, `KubeControllerManagerConfig`, `KubeSchedulerConfig`, `KubeProxyConfig`, and a `KubeFlannelCNIConfig` `$patch: delete`) instead of the legacy `v1alpha1` fields when `talos_machine_config_version`/`image.version` targets `v1.14.0` or newer. Without this, targeting 1.14+ fails outright: Talos rejects a config that sets the same thing under both the old field and the new document. See [docs/talos-compatibility.md](docs/talos-compatibility.md) for the full writeup ([#270](https://github.com/isejalabs/terraform-proxmox-talos/pull/270)).

## [7.4.0] - 2026-10-13

This release finishes the first batch of `bpg/proxmox` resource-rename follow-ups tracked in [#227](https://github.com/isejalabs/terraform-proxmox-talos/issues/227) — all three are non-breaking, verified against a real non-prod cluster to produce zero plan diff (or, for the `acl` migration, an in-place update with no resource replacement).

### Changed

- Migrated `proxmox_virtual_environment_download_file` (`talos/image.tf`) to `proxmox_download_file`, following `bpg/proxmox`'s ADR-007 resource rename ([#252](https://github.com/isejalabs/terraform-proxmox-talos/issues/252), [#259](https://github.com/isejalabs/terraform-proxmox-talos/pull/259)). Existing consumer state is carried over via a `moved` block; no plan diff expected.
- Migrated `proxmox_virtual_environment_user_token` (`bootstrap/proxmox-csi-plugin/config.tf`) to `proxmox_user_token`, following `bpg/proxmox`'s ADR-007 resource rename ([#253](https://github.com/isejalabs/terraform-proxmox-talos/issues/253), [#261](https://github.com/isejalabs/terraform-proxmox-talos/pull/261)). Existing consumer state is carried over via a `moved` block; no plan diff expected.
- Replaced the inline `acl` block on `proxmox_virtual_environment_user.kubernetes-csi` (`bootstrap/proxmox-csi-plugin/config.tf`) with a dedicated `proxmox_acl` resource, following `bpg/proxmox`'s deprecation of the inline block ([#254](https://github.com/isejalabs/terraform-proxmox-talos/issues/254), [#262](https://github.com/isejalabs/terraform-proxmox-talos/pull/262)). No `moved` block applies here (an inline block isn't a separately addressable resource); verified the user resource itself only updates in-place (the nested `acl` block is dropped, nothing else changes) rather than being replaced, so the existing user and its token are unaffected — only the ACL entry itself gets recreated as a standalone resource with the same path/role/user.

## [7.3.0] - 2026-10-13

This release bumps provider versions, primarily to prepare for upcoming Talos OS upgrades (`siderolabs/talos` provider `0.12.0` bundles support up to Talos `v1.14.0`).

### Changed

- Bumped the `siderolabs/talos` provider version constraint to `0.12.0` ([#247](https://github.com/isejalabs/terraform-proxmox-talos/issues/247), [#249](https://github.com/isejalabs/terraform-proxmox-talos/pull/249)).
- Bumped the `bpg/proxmox` provider version to `0.116.0` ([#225](https://github.com/isejalabs/terraform-proxmox-talos/pull/225)). No breaking changes affect this module's usage, but three upstream deprecations do (none removed before the provider's v1.0, all still functional today) — tracked as follow-ups, not fixed in this release:
  - `proxmox_virtual_environment_download_file` (`talos/image.tf`) → `proxmox_download_file` ([#252](https://github.com/isejalabs/terraform-proxmox-talos/issues/252), [#259](https://github.com/isejalabs/terraform-proxmox-talos/pull/259)).
  - `proxmox_virtual_environment_user_token` (`bootstrap/proxmox-csi-plugin/config.tf`) → `proxmox_user_token` ([#253](https://github.com/isejalabs/terraform-proxmox-talos/issues/253), [#261](https://github.com/isejalabs/terraform-proxmox-talos/pull/261)).
  - `proxmox_virtual_environment_user`'s inline `acl` block (`bootstrap/proxmox-csi-plugin/config.tf`) → dedicated `proxmox_acl` resource ([#254](https://github.com/isejalabs/terraform-proxmox-talos/issues/254), [#262](https://github.com/isejalabs/terraform-proxmox-talos/pull/262)).
- Bumped the Cilium version installed by the bootstrap `cilium-install` job (`talos/inline-manifests/cilium-install.yaml`) from `v1.18.7` to `v1.18.14` ([#226](https://github.com/isejalabs/terraform-proxmox-talos/pull/226)). Patch-only release, no breaking changes. Note this only affects brand-new clusters bootstrapping from scratch — an already-running cluster's Cilium version is governed by whatever manages it day-2 (e.g. a Flux `HelmRelease`), not by this one-time install job.

### Dependencies

- update `terraform talos` v0.10.1 → v0.12.0 ([#247](https://github.com/isejalabs/terraform-proxmox-talos/issues/247), [#249](https://github.com/isejalabs/terraform-proxmox-talos/pull/249))
- update `terraform proxmox` v0.98.1 → v0.116.0 ([#225](https://github.com/isejalabs/terraform-proxmox-talos/pull/225))
- update `cilium/cilium` v1.18.7 → v1.18.14 ([#226](https://github.com/isejalabs/terraform-proxmox-talos/pull/226))

Component            | Version
-------------------- | -------
cilium/cilium        | 1.18.14
cilium/cilium-cli    | 0.18.9
Mastercard/restapi   | 2.0.1
terraform kubernetes | 2.38.0
terraform proxmox    | 0.116.0
terraform talos      | 0.12.0

## [7.2.3] - 2026-06-26

This quality of life release is bringing improvement for the [`cilium_config`](docs/variables.md#cilium_config) variable.

### Fixed

- Fixed an issue where the path specified in the `bootstrap_manifest_path` and `values_file_path` of the [`cilium_config`](docs/variables.md#cilium_config) variable was based on this module's root path instead of the path the module is called from ([#232](https://github.com/isejalabs/terraform-proxmox-talos/issues/232)).
- Fixed an issue where both the `bootstrap_manifest_path` and `values_file_path` of the [`cilium_config`](docs/variables.md#cilium_config) variable had to be maintained, even if only one was needed. Now, it's possible to specify only one (NEW) – in addition to the existing options to specify both or none at all ([#233](https://github.com/isejalabs/terraform-proxmox-talos/issues/233)).

## [7.2.2] - 2026-04-11

This quality of life release is fixing an issue with the `csi-proxmox` namespace spilling warning messages for pod security despite of the `privileged` label.

### Fixed

Fixed an issue [#228](https://github.com/isejalabs/terraform-proxmox-talos/issues/228) with the `csi-proxmox` namespace spilling warning messages for pod security despite of the `privileged` label ([#229](https://github.com/isejalabs/terraform-proxmox-talos/issues/229)).

## [7.2.1] - 2026-03-13

This hotfix release fixes a bug occuring due to lack of proper testing.

### Fixed

Fixed an issue with the new [`talos_config_patches`](docs/variables.md#talos_config_patches) variable being mandatory instead of allowing no usage.

## [7.2.0] - 2026-03-13

This feature release enables you specifying Talos [MachineConfig](https://docs.siderolabs.com/talos/v1.12/reference/configuration/v1alpha1/config) patches in a more flexible way.
This is especially useful, when the available configuration options given by the [`cluster`](#cluster) variable (e.g. `cluster.api_server`, `cluster.extra_manifests`, `cluster.kubelet` etc.) are not sufficient (e.g. [#121](https://github.com/isejalabs/terraform-proxmox-talos/issues/121), [#214](https://github.com/isejalabs/terraform-proxmox-talos/issues/214)). These patches are merged with the default configuration of this module and those of the [`cluster`](#cluster) variable and are applied last. Hence, you can enrich and even override the module configuration further. Typical examples are CSI solutions such as [OpenEBS](https://openebs.io/docs/Solutioning/openebs-on-kubernetes-platforms/talos) and [Longhorn](https://longhorn.io/docs/1.9.0/advanced-resources/os-distro-specific/talos-linux-support/#v2-data-engine) and also general tuning `sysctl` kernel parameters.

### Added

- The new [`talos_config_patches`](docs/variables.md#talos_config_patches) variable gives you the option to apply additional Talos [MachineConfig](https://docs.siderolabs.com/talos/v1.12/reference/configuration/v1alpha1/config) patches to controlplane, worker nodes or both ([#220](https://github.com/isejalabs/terraform-proxmox-talos/issues/220)).
- Added a node-specific [`nodes[].talos_config_patches`](docs/variables.md#definition-4) variable which provides a similar functionality as the global-scoped [`talos_config_patches`](docs/variables.md#talos_config_patches) variable ([#220](https://github.com/isejalabs/terraform-proxmox-talos/issues/220)).

### Dependencies

- update `terraform proxmox` v0.97.0 → v0.98.1 ([#205](https://github.com/isejalabs/terraform-proxmox-talos/issues/205))

Component            | Version
-------------------- | -------
cilium/cilium        | 1.18.7
cilium/cilium-cli    | 0.18.9
Mastercard/restapi   | 2.0.1
terraform kubernetes | 2.38.0
terraform proxmox    | 0.98.1
terraform talos      | 0.10.1

## [7.1.1] - 2026-03-10

This release is mainly fixing an issue with removing `disk` type volumes in Proxmox properly. It also improves documentation by moving the upgrade instructions into a separate [UPGRADE.md](UPGRADE.md) document.

### Changed

- Documentation: Renamed [docs/upgrading.md](docs/upgrade-methods.md) to [docs/upgrade-methods.md](docs/upgrade-methods.md) to reflect the following: This file describes various **methods** to "upgrade" (change) various aspects of a Kubernetes cluster, which could be, besides a terraform module version change, e.g., how to upgrade Talos OS version, Kubernetes version, or how to perform a cluster scaling. The file is not describing the upgrade instructions for each release of this terraform module, which are now documented in the new [UPGRADE.md](UPGRADE.md) file (cf. below).

### Added

- Documentation: Added a new [UPGRADE.md](UPGRADE.md) file in the project root with detailed upgrade instructions for each release, especially for handling breaking changes. It documents the actions needed to upgrade this terraform module version in your cluster. This information was kept in the CHANGELOG.md file before, but it got moved to a separate file for better structuring and readability of the CHANGELOG.md file, which is supposed to give a high-level overview of the changes in each release, while the UPGRADE.md file is supposed to give detailed instructions for each release, especially for handling breaking changes.

### Fixed

- Fixed an issue where disks did not get detached in Proxmox properly ([#197](https://github.com/isejalabs/terraform-proxmox-talos/issues/197)). While the disk now gets _detached_ from the VM properly, it still needs to get _removed_ (deleted from storage system) in Proxmox manually due to Proxmox' 2-step approach, cf. [storage documentation](docs/storage.md#disk-volumes-need-to-know).

### Dependencies

- update `terraform proxmox` v0.96.0 → v0.97.0 ([#197](https://github.com/isejalabs/terraform-proxmox-talos/issues/197))

| Component            | Version |
| -------------------- | ------- |
| cilium/cilium        | 1.18.7  |
| cilium/cilium-cli    | 0.18.9  |
| Mastercard/restapi   | 2.0.1   |
| terraform kubernetes | 2.38.0  |
| terraform proxmox    | 0.97.0  |
| terraform talos      | 0.10.1  |

## [7.1.0] - 2026-02-24

### Changed

- Stop VMs on destroy instead of shutting them down to avoid issues with dangling VMs in Proxmox VE when destroying the cluster with `terraform destroy` (cf. [#114](https://github.com/isejalabs/terraform-proxmox-talos/issues/114)).

### Added

- Added `smbios` configuration to the VM resource. This helps the Proxmox CSI Driver to identify nodes correctly, thus the plugin will work more reliably and faster (cf. [#180](https://github.com/isejalabs/terraform-proxmox-talos/issues/180)). Note: It doesn't remove the need for node labels, and it doesn't free you up guiding deployments with node selectors and affinities, which are still required for the Proxmox CSI Driver to work correctly.

## [7.0.0] - 2026-02-24

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#700) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

> [!NOTE]
> This release got published as `v6.1.0` first, but due to the breaking changes introduced in this release, it got renamed to `v7.0.0` for better reflecting the breaking changes and for following semantic versioning properly.

This module version adds support for Talos v1.12, which comes along with an incompatibility with Talos v1.11 and below, unfortunately. Besides increasing Talos compatibility, also the `directory` type for `volumes` got added, which is a new feature introduced in Talos v1.12. A new and enriched [storage documentation](docs/storage.md) explains the 3 storage options available in this terraform module and their usage.

### Changed

- **Breaking:** The compatibility changed for this module minor version. The minimum Talos version supported is now v1.12 ([#182](https://github.com/isejalabs/terraform-proxmox-talos/issues/182), [#187](https://github.com/isejalabs/terraform-proxmox-talos/issues/187)). See the _Upgrade Note_ and _Compatibility Note_ sections below for further details.

### Added

- Added functionality to apply the DNS configuration in Talos via Machine Config ([#185](https://github.com/isejalabs/terraform-proxmox-talos/issues/185)). Previously, DNS was configured via Cloud Init in Proxmox only. While this looks redundant, it ensures that Talos itself has a proper DNS configuration, too, and it prepares this module for a potential hybrid scenario.
- Added support for `directory` type [`volumes`](https://github.com/isejalabs/terraform-proxmox-talos/blob/main/docs/variables.md#volumes) ([#188](https://github.com/isejalabs/terraform-proxmox-talos/issues/188)). This is a new volume type introduced in Talos v1.12 (besides `partition` type which is not supported by this module version, yet). This allows to use storage space on the EPHEMERAL partition as volumes in Talos, which can be used for various use cases (e.g. for `hostPath` or for additional space for other CSI solutions (e.g. OpenEBS, Longhorn)). See the [`volumes` variable documentation](https://github.com/isejalabs/terraform-proxmox-talos/blob/main/docs/variables.md#volumes) for further details and examples.
- Added a dedicated [storage documentation](docs/storage.md) covering the different storage options supported by this module, including their additional configuration needed and special handling ([#194](https://github.com/isejalabs/terraform-proxmox-talos/issues/194), [#198](https://github.com/isejalabs/terraform-proxmox-talos/issues/198)).

### Compatibility Note

The module now supports Talos v1.12 and newer, and is incompatible with Talos v1.11 (and below).

| Module/Talos Version | not using `disk` feature | using `disk` feature |
| -------------------- | ------------------------ | -------------------- |
| v5.0                 | >=1.8                    | not available        |
| v6.0                 | >=1.10                   | >=1.11, <=1.12       |
| v7.0                 | >=1.12                   | >=1.12               |

### Dependencies

- update `cilium/cilium` v1.18.4 → v1.18.7 ([#201](https://github.com/isejalabs/terraform-proxmox-talos/issues/201))
- update `terraform proxmox` v0.89.1 → v0.96.0 ([#199](https://github.com/isejalabs/terraform-proxmox-talos/issues/199))
- update `terraform talos` v0.9.0 → v0.10.1 ([#185](https://github.com/isejalabs/terraform-proxmox-talos/issues/185))

| Component            | Version |
| -------------------- | ------- |
| cilium/cilium        | 1.18.7  |
| cilium/cilium-cli    | 0.18.9  |
| Mastercard/restapi   | 2.0.1   |
| terraform kubernetes | 2.38.0  |
| terraform proxmox    | 0.96.0  |
| terraform talos      | 0.10.1  |

## [6.0.2] - 2026-01-29

> [!CAUTION]
> :boom: **BREAKING CHANGE** for some cases :boom:
>
> While released as patch version, accidentially, this release is introducing breaking changes _if_ you're using `disk` type volumes. Please read the [UPGRADE.md](UPGRADE.md#602) documentation carefully before upgrading.

This release is fixing an issue with `disk` type volumes. The module is still limited to Talos v1.10 (or v1.11 when using the `disk` feature) as minimum versions and v1.11 as maximum supported version.

### Fixed

- **Breaking possibly:** Fixed an issue for `disk` type where `volumes[].datastore` was not properly defaulting to the VM's datastore (`nodes[].datastore`) if not specified explicetely ([#179](https://github.com/isejalabs/terraform-proxmox-talos/issues/179)).

### Compatibility Note

The minimum (and maximum) supported Talos versions are still the same as mentioned for the v6.0.0 major release, as patch releases do not change functionality. It will stay this way within the v6.0 minor series (as any v6.0.x patch version will not alter functionality). Only v6.1 of this Terraform Talos provider will support Talos v1.12 and newer.

## [6.0.1] - 2026-01-26

This is a patch release fixing an issue with `disk` type volumes. The module is still limited to Talos v1.10 (or v1.11 when using the `disk` feature) as minimum versions and v1.11 as maximum supported version.

### Fixed

- Fixed issue [#177](https://github.com/isejalabs/terraform-proxmox-talos/issues/177) where a `disk` type volume got interpreted as proxmox-csi volume, causing an error during `terraform plan` ([#178](https://github.com/isejalabs/terraform-proxmox-talos/issues/178)).

### Compatibility Note

The minimum (and maximum) supported Talos versions are still the same as mentioned for the v6.0.0 major release, as patch releases do not change functionality. It will stay this way within the v6.0 minor series (as any v6.0.x patch version will not alter functionality). Only v6.1 of this Terraform Talos provider will support Talos v1.12 and newer.

## [6.0.0] - 2026-01-19

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#600) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

This release introduces a major change in the VM and disk architecture by separating the Talos OS disk from the EPHEMERAL and additional data disks, among some name harmonizations of variables. While coming along with several breaking changes, this release enhances upgradeability, flexibility, maintainability and storage options.

The module is limited to Talos v1.10 (or v1.11 when using the `disk` feature) as minimum versions and v1.11 as maximum supported version. It will stay this way within the v6.0 minor series (as any v6.0.x patch version will not alter functionality). Only v6.1 of this Terraform Talos provider will support Talos v1.12 and newer. See _Compatibility Note_ section below for further details.

### Changed

- **Breaking:** Split up disk setup and VM into 2 disks and 2 VMs ([#144](https://github.com/isejalabs/terraform-proxmox-talos/issues/144)). As this change is destroying the former primary disk, please consult the **Upgrade Note** below for further instructions.

  The new VM and disk architecture is as follows (cf. [VM architecture documentation](docs/vms.md#separation-of-talos-vm-and-data-vm)):
  - Main/Talos VM is holding primary (existing) disk with Talos OS (with EFI,
    META and STATE) partitions. The disk has a fixed size of `5 GB` because
    current Talos image size is ~4 GB.
  - (NEW) 2nd disk is holding `/var` with EPHEMERAL data (with e.g. `etcd`).
    In addition, a new "data_vm" (which is offline and just acts as a
    placeholder). The VM id is the Talos VM ID suffixed by `0` and the VM name
    ia suffixed by `-data` (e.g. VM ID `123` and VM name `k8s1.example.com`
    become `1230` and `k8s1.example.com-data`, respectively).
    The data disk has a variable size which is configurable. As the new data
    disk is not holding the OS any longer, you can decrease its size by 4 GB
    for having a similar data usage setup as before.
  - The data_vm's disk is attached to the main Talos VM.

  While being a dramatic change, it has the following benefits:
  - Easier upgrades of Talos OS by just replacing the Talos VM's disk while keeping the data disks untouched (similar to a `talosctl upgrade --preserve=true`). Hence, Talos OS upgrades do not destroy `etcd` or any other data any longer.
  - No need for more than one controlplane node as `etcd` is kept in a single CP node setup.

- **Breaking:** Renamed variable `image.proxmox_datastore` to `image.datastore` ([#148](https://github.com/isejalabs/terraform-proxmox-talos/issues/148), [#153](https://github.com/isejalabs/terraform-proxmox-talos/issues/153)).
- **Breaking:** Renamed variable `nodes[].datastore_id` to `nodes[].datastore` ([#148](https://github.com/isejalabs/terraform-proxmox-talos/issues/148), [#153](https://github.com/isejalabs/terraform-proxmox-talos/issues/153)).
- **Breaking:** Renamed variable `volumes[].storage` to `volumes[].datastore` ([#154](https://github.com/isejalabs/terraform-proxmox-talos/issues/154)).

### Added

- Added possibility to define addtional **data disks** ([#175](https://github.com/isejalabs/terraform-proxmox-talos/issues/175)). An additional data disk can be be used e.g. for `hostPath` or for additional space for other CSI solutions (e.g. OpenEBS, Longhorn). This feature leverages the `User Volume` feature introduced in [Talos v1.11](https://docs.siderolabs.com/talos/v1.11/configure-your-talos-cluster/storage-and-disk-management/disk-management/user). See the enriched [`volumes` variable documentation](https://github.com/isejalabs/terraform-proxmox-talos/blob/main/docs/variables.md#volumes) – which, BTW, is indicating support for further Volume Types `directory` ([#161](https://github.com/isejalabs/terraform-proxmox-talos/issues/161)) and `partition` ([#162](https://github.com/isejalabs/terraform-proxmox-talos/issues/162)) in future releases ([#159](https://github.com/isejalabs/terraform-proxmox-talos/issues/159)) based on Talos v1.12.
- Documented [how to upgrade](docs/upgrade-methods.md) several aspects of the Talos cluster (e.g. upgrade Talos OS version, Kubernetes version, terraform module version, incl. breaking changes and resource targeting).
- Documented the new VM architecture with [separation of Talos VM and Data VM](docs/vms.md#separation-of-talos-vm-and-data-vm).

### Fixed

- Fixed definition of `volumes` variable to allow no volume getting specified ([#166](https://github.com/isejalabs/terraform-proxmox-talos/issues/166)).

### Compatibility Note

The minimum Talos version requirement changed due to the new disk management features leveraged here:

- If _not_ using `disk` feature, Talos v1.10 is required at minimum nevertheless (due to separating EPHEMERAL partition from OS disk). It appears that 6.0.x module version is supported by newer Talos versions, e.g. v1.12.
- If using `disk` feature, Talos v1.11 is required at minimum (due to leveraging `User Volume` feature). Talos v1.12 forms the _maximum_ supported version due to incompatible changes introduced in Talos v1.12.
- When requiring Talos v1.12, you have the option of not using the `disk` feature or waiting for module version v6.1 which is supposed to support Talos v1.12 and newer.

| Module/Talos Version | not using `disk` feature | using `disk` feature |
| -------------------- | ------------------------ | -------------------- |
| v5.0                 | >=1.8                    | not available        |
| v6.0                 | >=1.10                   | >=1.11, <=1.12       |
| v6.1                 | >=1.12                   | >=1.12               |

### Dependencies

- update `terraform talos` v0.82.0 → v0.89.1 ([#143](https://github.com/isejalabs/terraform-proxmox-talos/issues/143))

| Component            | Version |
| -------------------- | ------- |
| cilium/cilium        | 1.18.4  |
| cilium/cilium-cli    | 0.18.9  |
| Mastercard/restapi   | 2.0.1   |
| terraform kubernetes | 2.38.0  |
| terraform proxmox    | 0.89.1  |
| terraform talos      | 0.9.0   |

## [5.0.1] - 2025-12-11

### Fixed

- Added missing `Sys.Audit` PVE role permission, needed by `proxmox-csi-plugin`
  version `v0.16.0` (Helm chart version `v0.5.0`) onwards ([#140](https://github.com/isejalabs/terraform-proxmox-talos/issues/140))
- Added additional PVE role permissions for supporting (zfs) replication feature

### Dependencies

- update `cilium/cilium` v1.18.2 → v1.18.4 ([#132](https://github.com/isejalabs/terraform-proxmox-talos/issues/132), [#133](https://github.com/isejalabs/terraform-proxmox-talos/issues/133))
- update `cilium/cilium-cli` v0.18.7 → v0.18.9 ([#131](https://github.com/isejalabs/terraform-proxmox-talos/issues/131), [#138](https://github.com/isejalabs/terraform-proxmox-talos/issues/138))

| Component            | Version |
| -------------------- | ------- |
| cilium/cilium        | 1.18.4  |
| cilium/cilium-cli    | 0.18.9  |
| Mastercard/restapi   | 2.0.1   |
| terraform kubernetes | 2.38.0  |
| terraform proxmox    | 0.82.0  |
| terraform talos      | 0.9.0   |

## [5.0.0] - 2025-10-03

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#500) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

While this is a release with breaking changes which need your attention in configuring new variables (or just changing their name), it also brings *a lot* of new features. Most of them got ported from [vehagn/homelab](https://github.com/vehagn/homelab) where @vehagn and @karteekiitg implemented some nice things in the area of Talos machine configuration 🙏. Apart from that, there is a small subset implemented by @sebiklamar, and of course some indispensable component updates brought in by @renovate.

### Changed

- **Breaking:** Moved `proxmox.api_token` variable out of `promox` struct into
  a separate variable `proxmox_api_token` ([#95](https://github.com/isejalabs/terraform-proxmox-talos/issues/95)).
- **Breaking:** Renamed variable `cluster.talos_version` to
  `cluster.talos_machine_config_version` ([#101](https://github.com/isejalabs/terraform-proxmox-talos/issues/101)).
- **Breaking:** Renamed variable `image.schematic` to
  `image.schematic_path`.
- **Breaking:** Renamed variable `image.update_schematic` to
  `image.update_schematic_path`.
- **Breaking possibly:** Renamed variable `cilium_values` to `cilium_config`.
  As this is an _optional_ variable, it's only a breaking change for those who
  used the variable before.
  Please also see below for an additional sub-variable for governing cilium
  bootstrapping.
- **Breaking possibly:** Do not allow scheduling of workloads on control plane
  nodes, per default. Also made this configurable (cf. [#124](https://github.com/isejalabs/terraform-proxmox-talos/issues/124)).
- Changed variable `cluster.talos_machine_config_version` (former
  `cluster.talos_version`) to be _optional_ ([#94](https://github.com/isejalabs/terraform-proxmox-talos/issues/94), [#98](https://github.com/isejalabs/terraform-proxmox-talos/issues/98)).

### Added

- **Breaking:** Added _mandatory_ variable `cluster.gateway_api_version` to
  track GW API version. Previously, the GW API version was hardcoded to
  `v1.2.1`, and now, it can be set independent of the module version flexibly.
- **Breaking:** Added _mandatory_ variable `cluster.kubernetes_version` to
  track k8s version.
- Added _optional_ variable `cilium_config.bootstrap_manifest_path` allowing
  usage of a custom Cilium bootstrapping manifest ([#95](https://github.com/isejalabs/terraform-proxmox-talos/issues/95)).
- Added _optional_ variable `cluster.allow_scheduling_on_controlplane` to
  allow scheduling of workloads on control plane nodes ([#124](https://github.com/isejalabs/terraform-proxmox-talos/issues/124)).
- Added _optional_ variable `cluster.api_server` to define kube apiserver
  options (cf. [Talos apiServerConfig](https://www.talos.dev/v1.11/kubernetes-guides/configuration/inlinemanifests/#extramanifests)
  documentation)([#91](https://github.com/isejalabs/terraform-proxmox-talos/issues/91)).
- Added _optional_ variable `cluster.extra_manifests` to specify
  [`extraManifests`](https://www.talos.dev/v1.11/kubernetes-guides/configuration/inlinemanifests/#extramanifests)
  in Talos ([#96](https://github.com/isejalabs/terraform-proxmox-talos/issues/96)).
- Added _optional_ variable `cluster.kubelet` to define kubelet config values,
  cf. [Talos kubeletConfig](https://www.talos.dev/v1.11/reference/configuration/v1alpha1/config/#Config.machine.kubelet)
  documentation)([#97](https://github.com/isejalabs/terraform-proxmox-talos/issues/97)).
- Added _optional_ variable `cluster.machine_features` to adjust individual
  Talos features, cf. [Talos featuresConfig](https://www.talos.dev/v1.11/reference/configuration/v1alpha1/config/#Config.machine.features)
  documentation)([#127](https://github.com/isejalabs/terraform-proxmox-talos/issues/127)).
- Added _optional_ variable `cluster.subnet_mask` for defining the network
  subnet mask (defaulting to `24`) ([#86](https://github.com/isejalabs/terraform-proxmox-talos/issues/86)).
- Added _optional_ variable `cluster.vip` for leveraging a
  [Virtual (shared) IP](https://www.talos.dev/v1.11/talos-guides/network/vip/)
  ([#86](https://github.com/isejalabs/terraform-proxmox-talos/issues/86), [#93](https://github.com/isejalabs/terraform-proxmox-talos/issues/93)).
  This allows HA usage scenarios in providing only one IP to clients to reach
  the control planes (requires all control planes residing in the same layer 2
  subnet).
- Added _optional_ variable `sealed_secrets_config` that can be supplied with
  alternative paths to the certificate and key for the `SealedSecrets`
  bootstrapping ([#95](https://github.com/isejalabs/terraform-proxmox-talos/issues/95)). The default paths equal the present behaviour.
- Enabled kube-controller-manager, etcd, and kube-scheduler metrics ([#116](https://github.com/isejalabs/terraform-proxmox-talos/issues/116)).
- Output Talos Machine Secrets ([#102](https://github.com/isejalabs/terraform-proxmox-talos/issues/102)).
- Provide examples also for optional variables in the respective _Examples_
  sections.

### Removed

- **Breaking:** Removed the `registerWithFQDN` cluster setting from the Talos
  machine config. You need to configure this within the new `cluster.kubelet`
  variable, explicitely (cf. Examples section in the documentation).
- **Breaking possibly:** The scope of preloaded GW API manifests changed to
  only include CRDs with grade `standard`. As such, the `TLSRoute`
  experimental CRD got removed. Please leverage the new variable
  `cluster.extra_manifests` to include it as `extraManifest` in Talos
  (cf. [`cluster` variable documentation](docs/variables.md#cluster) for an
  [example](docs/variables.md#example-1)).
- Removed the `cluster.endpoint` variable. It is chosen automatically from the
  VIP or the first control plane node.

### Fixed

- Improved the way to install cilium with `inlineManifests` ([#92](https://github.com/isejalabs/terraform-proxmox-talos/issues/92)).
- Use `cilium-cli` image instead of `cilium-cli-ci` image to install cilium
  ([#103](https://github.com/isejalabs/terraform-proxmox-talos/issues/103)).
- Remove outdated `enableCiliumEndpointSlice` stanza from default cilium Helm
  configuration. This stanza got superseded by `CiliumEndpointSlice.enabled`,
  hence this should be a null-operation as it had no effect previously.
- Changing the `cluster.talos_machine_config_version` (former
  `cluster.talos_version`) variable does not destroy all VM nodes any longer
  ([#38](https://github.com/isejalabs/terraform-proxmox-talos/issues/38), [#90](https://github.com/isejalabs/terraform-proxmox-talos/issues/90)).

### Dependencies

| Component            | Version |
| -------------------- | ------- |
| cilium/cilium        | 1.18.2  |
| cilium/cilium-cli    | 0.18.7  |
| Mastercard/restapi   | 2.0.1   |
| terraform kubernetes | 2.38.0  |
| terraform proxmox    | 0.82.0  |
| terraform talos      | 0.9.0   |

## [4.0.0] - 2025-08-30

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#400) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

### Changed

- **Breaking possibly:** The `on_boot` parameter got moved from the `nodes` variable to the `cluster` variable for controlling VM startup during boot ([#115](https://github.com/isejalabs/terraform-proxmox-talos/issues/115)). It makes more sense setting it for all VMs used in a cluster.

If you used the `on_boot` parameter before, you need to move it from the `nodes` variable to the `cluster` variable.

## [3.0.0] - 2025-08-29

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#300) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

### Changed

- **Breaking:** The VM image now respects the schematic id and thus allows safe
  changes/upgrades of the schematic definition going further. While this
  fixes the workaround introduced in v0.0.1, it is a breaking change, which destroys and recreates all Talos VMs. See the upgrade notes how to apply a rolling upgrade.
- Update GW API version v1.1.0 → v1.2.1 ([#109](https://github.com/isejalabs/terraform-proxmox-talos/issues/109)).
  See also [GW API v1.2 upgrade notes](https://gateway-api.sigs.k8s.io/guides/#v12-upgrade-notes)

### Added

- Add optional `dns` configuration for cluster nodes ([#110](https://github.com/isejalabs/terraform-proxmox-talos/issues/110))
- Add optional `on_boot` variable to control VM startup during boot ([#112](https://github.com/isejalabs/terraform-proxmox-talos/issues/112))
- Created modules documentation (auto-generated) and a more elaborated documentation
  for the variables, including examples (cf. `docs/` folder).

### Dependencies

- update `cilium/cilium` v1.18.0 → v1.18.1 ([#82](https://github.com/isejalabs/terraform-proxmox-talos/issues/82))
- update `terraform proxmox` v0.81.0 → v0.82.0 ([#100](https://github.com/isejalabs/terraform-proxmox-talos/issues/100))

## [2.1.0] - 2025-08-10

> [!TIP]
> Ensure to use Talos version `v1.9.3` at minimum. This is due to a bug in the terraform talos provider which causes issues with Talos v1.9.2 and below ([GH issue #20](https://github.com/isejalabs/terraform-proxmox-talos/issues/20)). Please consult [UPGRADE.md](UPGRADE.md#210) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

### Added

- docs: documented variables incl. examples in docs/ folder

### Changed

- Disable Talos' `forwardKubeDNSToHost` setting b/c it's incompatible with the
  cilium's `bpf.masquerade` option ([#77](https://github.com/isejalabs/terraform-proxmox-talos/issues/77)).
  This change is only required for consumers who have `bpf.masquerade` option
  enabled in their cilium `values.yaml` -- which it is not in this module's
  default version supplied (which can get overriden per input variable
  `cilium_values` or when redeploying cilium after its installation).
  As this module does not allow altering the Talos machine configuration, yet,
  consumers depend on a decent default configuration of the module. Hence,
  altering the default setting in this module and planning to make the Talos
  machine configurable per module ([#79](https://github.com/isejalabs/terraform-proxmox-talos/issues/79)).

### Removed

- Removed unused `ingressController` config in cilium defaults;
  as `ingressController` was disabled anyway, this is a cosmetic change ([#48](https://github.com/isejalabs/terraform-proxmox-talos/issues/48))

### Dependencies

- update cilium/cilium v1.16.5 → v1.18.0 ([#74](https://github.com/isejalabs/terraform-proxmox-talos/issues/74) et al.)
- update terraform kubernetes v2.35.1 → v2.38.0 ([#73](https://github.com/isejalabs/terraform-proxmox-talos/issues/73) et al.)
- update terraform proxmox v0.69.0 → v0.81.0 ([#75](https://github.com/isejalabs/terraform-proxmox-talos/issues/75) et al.)

## [2.0.1] - 2025-01-16

This is a "null operation" release without any changes. It serves as a test
for any consumers who use automatic release notify or update tools (e.g.
`dependabot`, `renovate`) after the repo move and restructuring, which also
caused a change in the release tag naming scheme.

## [2.0.0] - 2025-01-16

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#200) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

### Changed

- **Breaking:** Repo ownership changed from @sebiklamar to @isejalabs.
- **Breaking:** In addition, there's a change in the repo structure by splitting up the terraform modules to multiple repos. As such, terraform module `vehagn-k8s` will change its name to `terraform-proxmox-talos`, while version tags will strip off the module name, i.e. change from `vehagn-k8s-v2.0.0` to `v2.0.0`.

No further code changes, i.e. functionality equals the `v1.0.0` version.

## [1.0.0] - 2024-12-23

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#100) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

### Changed

- **Breaking:** Proxmox volume and downloaded file (talos image) respect
  the environment (`var.env`) in the volume (e.g. `vm-9999-dev-foo`) and
  filename (e.g. `dev-talos-<schematic>-v1.8.4-nocloud-amd64.img`) if specified
  (optionally).
  This allows multiple environments (e.g. `dev`, `staging`,
  `prod`) on the same Proxmox VE host without colliding volume names or image
  filenames.

  Unfortunately, this is a breaking change as it changes the names of the
  volumes and downloaded image files and thus forces recreation of all VMs.
  See the upgrade notes how to apply a rolling upgrade.

### Dependencies

- update terraform kubernetes v2.35.0 → v2.35.1 ([#19](https://github.com/isejalabs/terraform-proxmox-talos/issues/19))
- update terraform proxmox v0.68.1 → v0.69.0 ([#17](https://github.com/isejalabs/terraform-proxmox-talos/issues/17))
- update dependency cilium/cilium v1.16.4 → v1.16.5;
  beware potential issue with DNS, see [siderolabs/talos#10002](https://redirect.github.com/siderolabs/talos/issues/10002): Cilium 1.16.5
  breaks external DNS resolution with forwardKubeDNSToHost enabled)

## [0.3.0] - 2024-12-14

### Added

- new optional `nodes[].disk_size` parameter for VM disk size (defaulted to
  vehagn's `20` GB size)
- new optional `nodes[].bridge` parameter for network bridge (defaulted to
  vehagn's `vmbr0`)

### Changed

- hosts are registered in k8s with their FQDN ([#15](https://github.com/isejalabs/terraform-proxmox-talos/issues/15))
  UPGRADE NOTICE: you will need to remove existings hosts registered with their
  short hostname from the (kubernetes) cluster manually as the FQDN host version
  will be re-added to the cluster instead of replacing its short hostname
  counterpart (per `kubectl delete node <node-short-hostname>`)
  <br>
  Otherwise you'll get a stalled
  `tofu: module.talos.data.talos_cluster_health.this: Still reading... [10m0s elapsed]`

### Dependencies

- update terraform kubernetes v2.33.0 → v2.35.0 ([#9](https://github.com/isejalabs/terraform-proxmox-talos/issues/9), [#14](https://github.com/isejalabs/terraform-proxmox-talos/issues/14))
- update terraform proxmox v0.67.1 → v0.68.1 ([#10](https://github.com/isejalabs/terraform-proxmox-talos/issues/10))

## [0.2.0] - 2024-12-08

### Added

- Introduced this [CHANGELOG](CHANGELOG.md) document which is following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) approach.
- proxmox csi role & user get env-specific prefix (per `var.env`), default is
  empty (e.g. `dev-CSI` and default `CSI`)
- CPU configurable (default CPU stays `x86-64-v2-AES`, though not hard-coded any
  longer)

### Fixed

- treat path to cilium values as file (regression, bootstrapping not working)

### Dependencies

- update dependency cilium/cilium v1.16.2 → v1.16.4 ([#13](https://github.com/isejalabs/terraform-proxmox-talos/issues/13))

## [0.1.0] - 2024-12-04

First 0.1 version which is feature-par with upstream terraform module (plus
additions)

### Added

- cilium values configurable: cilium `values.yaml` can be provided as input
  variable (`cilium_values`); otherwise an inbuilt default will be used
  (`talos/inline-manifests/cilium-values.default.yaml`), since as v0.0.1 version

## [0.0.3] - 2024-11-23

### Added

- implemented proxmox-csi volumes and sealed secrets
  (leaving remaining feature configuration of cilium values instead of
  hard-coding)

### Changed

- allow 1 controller node only instead of min. 3

### Dependencies

- update terraform talos to v0.6.1 ([#6](https://github.com/isejalabs/terraform-proxmox-talos/issues/6))
- update terraform kubernetes to v2.33.0 ([#7](https://github.com/isejalabs/terraform-proxmox-talos/issues/7))
- update terraform proxmox to v0.67.1 ([#8](https://github.com/isejalabs/terraform-proxmox-talos/issues/8))

## [0.0.2] - 2024-11-17

> [!CAUTION]
> :boom: **BREAKING CHANGE** :boom:
>
> Please consult [UPGRADE.md](UPGRADE.md#002) documentation for detailed upgrade instructions, including instructions for handling the breaking changes introduced in this release.

### Added

- use variables for node and other env.specific config

### Changed

- **Breaking:** requires definition of nodes, cluster, image as variables (or terragrunt input)
- **Breaking possibly:** change default `nodes[].datastore_id` back to `local-zfs` (was: `local-enc`)

## [0.0.1] - 2024-11-17

First implementation of
[vehagn/homelab/tofu/kubernetes](https://github.com/vehagn/homelab/commit/4e517fa18656a1d112041516b03a0d8164989123)
as dedicated terraform module

Notable changes to the upstream version are:

### Added

- optional `nodes[].vlan_id` parameter for defining VLAN ID
- install gateway api manifests before cilium deployment (cherry-picking
  [vehagn/homelab PR 78](https://redirect.github.com/vehagn/homelab/pull/78/commits))

### Changed

- `nodes[].datastore_id` defaulted to `local-enc` (was: `local-zfs`)
- `nodes[].mac_address` optional
- changed CPU model to `x86-64-v2-AES` (was: `host`)
- overwrite existing downloaded file from other module instance, hence limiting
  clashing with other module instances in the same proxmox cluster
- implemented initial workaround for `schematic_id` issue (see
  [vehagn/homelab#106](https://redirect.github.com/vehagn/homelab/issues/106)) by not depending on the `schematic_id` in the resource id
  by having 2 instances of `proxmox_virtual_environment_download_file`
  (impl. option 4, cf.
  https://redirect.github.com/vehagn/homelab/issues/106#issuecomment-2481303369)

### Removed

- removed talos extensions:
  - `siderolabs/i915-ucode`
  - `siderolabs/intel-ucode`

→ implemented in v0.0.2 to make this variable

### Known Issues

- [x] node configuration hard-coded in module; needs to be moved to input variables
      in `terragrunt.hcl`
      → implemented in v0.0.2
- [x] sealed secrets and subsequent k8s bootstrapping not working yet - though you
      get a working k8s cluster (w/ cilium even)
      → implemented in v0.0.2
- [x] cilium values not configurable
      → implemented in v0.2.0
- [x] resources in proxmox clashing with other instances of this module in the same
      proxmox cluster (due to same name used)
      → initial implementation in v0.2.0 and finalized in v1.0.0
- [x] `schematic.yaml` is hard-coded and should be definable as variable
      → implemented in v0.0.2
