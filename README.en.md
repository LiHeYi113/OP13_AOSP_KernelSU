# OnePlus 13 AOSP KernelSU + SUSFS

[简体中文](README.md) | **English**

An automated kernel build project for **OnePlus 13 (`dodge`, platform `SM8750`) running LineageOS 24 / Android 17 AOSP**. This repository is a downstream modification of [hot-YUser/OP13_AOSP_KernelSU_SUSFS](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS), not an implementation developed independently from scratch. It retains and modifies the upstream build framework while further integrating Root variants, SUSFS, patches, multi-ROM KMI/CRC checks, and optional AnyKernel3 packaging and GitHub Releases.

During development and maintenance of this downstream repository, the maintainer uses ChatGPT as an assistant for organizing public technical information, discussing implementation approaches, explaining code and build logs, structuring documentation, and drafting helper scripts. **ChatGPT is an auxiliary tool, not the project's code upstream, software author, or official support provider.** The maintainer reviews and integrates the resulting work. Correctness and functionality must be established through source review, successful CI builds, and device testing.

> **Scope**: Primarily intended for OnePlus 13 Android 17 AOSP ROMs based on LineageOS `lineage-24.0` / Linux 6.6. Compatibility with other ROMs must be evaluated against their kernel version, KMI/CRC results, and actual tests. Compatibility with stock OxygenOS / ColorOS is not implied.

---

## Project Overview

- Device: OnePlus 13 (`dodge` / `SM8750`).
- Kernel baseline: `LineageOS/android_kernel_oneplus_sm8750`, following the corresponding LineageOS branch by default.
- Build system: GitHub Actions.
- Root variants: BakaSU, KernelSU, KernelSU-Next, and SukiSU-Nova.
- Hiding support: SUSFS; selected Lineage_Hide-inspired patches are optionally available for BakaSU.
- Outputs: kernel artifacts, verification reports, and optional AnyKernel3 ZIP / GitHub Release.

## Supported Root Variants

| Variant | Code upstream | Branch / integration |
| --- | --- | --- |
| BakaSU | [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) | `main` |
| KernelSU | [tiann/KernelSU](https://github.com/tiann/KernelSU) | `main`, with SUSFS compatibility patch |
| KernelSU-Next | [pershoot/KernelSU-Next](https://github.com/pershoot/KernelSU-Next) | `dev-susfs` |
| SukiSU-Nova | [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) | `builtin-new`, pinned to a reviewed commit |

These projects are maintained by their respective authors. This repository integrates them with the target kernel and does not represent an official build or support channel for those projects.

## Main Features

### Build and release automation
- Uses official LineageOS OnePlus 13 kernel, modules, and device-tree sources.
- Supports parallel builds of all four Root variants or a selected variant.
- Supports ThinLTO and no-LTO build modes.
- Can package AnyKernel3 ZIPs and publish GitHub Releases after the configured checks.

### SUSFS and Lineage_Hide-inspired patches
- Integrates SUSFS for the selected Root variant.
- Offers an optional Lineage_Hide-inspired procfs path-hiding patch.
- Offers an optional SELinux hide expansion patch.
- This repository directly uses patches provided by [3515615107/Lineage_Hide](https://github.com/3515615107/Lineage_Hide) and integrates them into its build workflow. Patch provenance is attributed to that upstream repository and remains subject to its license. This integration does not imply official maintenance or endorsement by the Lineage_Hide project.
- The two patches can be enabled independently; the current workflow limits them to the BakaSU build lane.

### Optional kernel features
- **NoMount**: optional NoMount VFS backend.
- **Hybrid Mount**: optional Hybrid Mount VFS backend.
- **Droidspaces**: optional container-related kernel support and corresponding kABI checks.
- NoMount and Hybrid Mount are mutually exclusive.
- This project does not add TCP Brutal, FQ, or other extra network optimizations; network behavior follows the kernel baseline defaults.

### Multi-ROM KMI / CRC verification
- Checks target ROM kernel versions.
- Verifies module `vermagic` and symbol CRCs.
- Current checks cover LineageOS, Evolution X, and crDroid builds.
- A failed check for a matching kernel sublevel should block release; ROMs not yet updated to that sublevel are reported separately.
- Results apply only to the tested builds and samples and do not guarantee compatibility with every ROM release.

## Upstreams and References

This repository is a downstream modification of [hot-YUser/OP13_AOSP_KernelSU_SUSFS](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS), which is its direct code upstream. This repository further modifies and integrates that project's build workflow and features. The kernel sources, Root implementations, SUSFS, Lineage_Hide patches, and packaging tools also retain their respective original upstreams; exact revisions are recorded in each build.

### Kernel and device sources
- [LineageOS/android_kernel_oneplus_sm8750](https://github.com/LineageOS/android_kernel_oneplus_sm8750)
- [LineageOS/android_kernel_oneplus_sm8750-modules](https://github.com/LineageOS/android_kernel_oneplus_sm8750-modules)
- [LineageOS/android_kernel_oneplus_sm8750-devicetrees](https://github.com/LineageOS/android_kernel_oneplus_sm8750-devicetrees)

### Root, SUSFS, hiding, and packaging dependencies
- [BakaSU](https://github.com/Baka-SU/BakaSU)
- [KernelSU](https://github.com/tiann/KernelSU)
- [KernelSU-Next](https://github.com/pershoot/KernelSU-Next)
- [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu)
- [Lineage_Hide (patches used directly)](https://github.com/3515615107/Lineage_Hide)
- [WildKernels/GKI_KernelSU_SUSFS (build and integration reference)](https://github.com/WildKernels/GKI_KernelSU_SUSFS)
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3)
- [Hybrid Mount](https://github.com/Hybrid-Mount/meta-hybrid_mount)

This repository is a downstream derivative of its direct code upstream, not an official upstream release. Lineage_Hide patches are used directly from their upstream source; their use, modification, and redistribution remain subject to the applicable license and notices. Other upstream branches, commits, patches, and toolchains may change; consult the relevant GitHub Actions log and Release metadata for exact build versions.

## ChatGPT-Assisted Development

ChatGPT has been used as a development aid to:
- summarize public technical documentation and map relationships between kernel patches and Root implementations;
- turn maintainer requirements into build steps, validation checklists, and technical documentation;
- help analyze build logs, investigate possible issues, and draft or review helper scripts;
- organize feature boundaries, compatibility checks, and risk notes.

ChatGPT-generated suggestions, explanations, and code are not automatically correct and are not official statements from upstream projects. The maintainer evaluates and adapts material before incorporating it. Features that have not passed builds or device tests must not be considered verified. Authorship, contributions, and applicable licensing are determined by the actual code and its respective upstream licenses.

## Usage

### 1. Prebuilt releases

1. Check the current kernel version with `adb shell uname -r`.
2. Open this repository's [Releases](https://github.com/LiHeYi113/OP13_AOSP_KernelSU/releases).
3. Select an AnyKernel3 ZIP matching both your kernel version and preferred Root variant.
4. Back up the current boot image and confirm that the package explicitly supports your ROM and kernel version before flashing.

Do not flash across kernel versions based on device model alone. A failed flash may prevent booting; prepare the original boot image and a recovery method first.

### 2. Manually dispatch a build

Use **Actions** → **Build Universal OP13 LineageOS Kernel & Auto Release** → **Run workflow**, then configure the inputs.

Or use GitHub CLI:

```bash
# Follow the kernel upstream and build all Root variants
gh workflow run build_universal.yml --repo LiHeYi113/OP13_AOSP_KernelSU

# Build one Root variant
gh workflow run build_universal.yml --repo LiHeYi113/OP13_AOSP_KernelSU \
  -f root_flavors="sukisu-nova"

# Select a kernel branch or 40-character commit SHA
gh workflow run build_universal.yml --repo LiHeYi113/OP13_AOSP_KernelSU \
  -f kernel_ref="<BRANCH_OR_40_CHAR_SHA>" -f lto_mode="thin"
```

### 3. Workflow inputs

| Input | Default | Description |
| --- | --- | --- |
| `kernel_ref` | `default` | Follow the upstream default branch, or specify a branch / commit SHA |
| `modules_branch` | `default` | Select modules and device-tree source branch |
| `root_flavors` | `all` | `all` or `bakasu` / `kernelsu` / `next` / `sukisu-nova` |
| `lto_mode` | `thin` | `thin` or `none` |
| `clang_url` | Workflow default | Custom AOSP Clang toolchain URL |
| `enable_susfs` | `true` | Integrate SUSFS |
| `enable_lineage_procfs_hide` | `false` | BakaSU only: enable the Lineage_Hide-inspired procfs patch |
| `enable_selinux_hide_expand` | `false` | BakaSU only: enable the SELinux hide expansion patch |
| `enable_nomount` | `false` | Integrate NoMount; mutually exclusive with Hybrid Mount |
| `enable_hybridmount` | `false` | Integrate Hybrid Mount; mutually exclusive with NoMount |
| `enable_droidspaces` | `false` | Enable Droidspaces kernel support |
| `build_clean_baseline` | `false` | Build a baseline without Root / SUSFS for CRC diagnosis |
| `publish_release` | `true` | Publish a GitHub Release when validation passes |
| `custom_rom_url` | empty | Additional ROM ZIP URL for verification |
| `trigger_note` | empty | Note included in the build summary |

The workflow file `.github/workflows/build_universal.yml` is authoritative if documentation and implementation differ.

## Repository Layout

```text
.github/
├── patches/lineage_hide/       # Optional Lineage_Hide-inspired patches
├── scripts/
│   ├── susfs_helpers.py         # SUSFS / Root integration helpers
│   ├── extract_rom_target.py    # ROM kernel config and module extraction
│   ├── verify_crc.py            # Offline symbol CRC verification
│   └── verify_multi_rom.py      # Multi-ROM KMI / CRC verification
└── workflows/
    └── build_universal.yml      # Automated build, validation, and release
AGENTS.md                        # Maintenance and troubleshooting notes
README.md                        # Simplified Chinese documentation
README.en.md                     # English documentation
```

## Acknowledgements

Thanks to the maintainers and contributors of:
- [LineageOS](https://github.com/LineageOS)
- [WildKernels](https://github.com/WildKernels/GKI_KernelSU_SUSFS)
- [Lineage_Hide](https://github.com/3515615107/Lineage_Hide)
- [BakaSU](https://github.com/Baka-SU/BakaSU), [KernelSU](https://github.com/tiann/KernelSU), [KernelSU-Next](https://github.com/pershoot/KernelSU-Next), and [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu), [AnyKernel3](https://github.com/osm0sis/AnyKernel3), and [Hybrid Mount](https://github.com/Hybrid-Mount/meta-hybrid_mount)

## Disclaimer

This project is intended for learning, research, and personal-device testing. Custom kernels may cause boot failures, data loss, or device damage. Back up important data and the original boot image, and make sure you understand the recovery procedure before use.

The maintainer assumes no responsibility for device failures, data loss, or other consequences arising from use of this project. Evaluate compatibility and use it at your own risk.
