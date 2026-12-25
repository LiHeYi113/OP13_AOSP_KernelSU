# OnePlus 13 AOSP KernelSU + SUSFS

**简体中文** | [English](README.en.md)

面向 **一加 13（OnePlus 13，设备代号 `dodge`，平台 `SM8750`）** 的 LineageOS 24 / Android 17 AOSP 内核自动构建项目。项目以 LineageOS 官方内核源码为基础，提供多种内置 Root 方案、SUSFS 集成、可选内核补丁、多 ROM KMI/CRC 兼容性验证，以及 AnyKernel3 刷机包自动打包与 GitHub Release 发布。

本仓库是在 [hot-YUser/OP13_AOSP_KernelSU_SUSFS](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS) 上游项目基础上进行的二次修改与功能整合，并非从零独立开发。仓库保留并调整上游的构建框架，同时针对 OnePlus 13 的内核构建、Root 方案、SUSFS、补丁集成和多 ROM 兼容性验证进行持续修改。项目研发过程中，维护者使用 ChatGPT 辅助进行资料梳理、方案讨论、代码解释、文档归纳及脚本编写。**ChatGPT 仅作为研发辅助工具，不是本项目的代码上游、软件作者或官方支持方；最终实现由仓库维护者审查、整合并负责。** 所有功能是否有效，仍应以源码审查、GitHub Actions 构建结果和实际设备测试为准。

> **适用范围**：主要面向基于 LineageOS `lineage-24.0` / Linux 6.6 内核的 OnePlus 13 Android 17 AOSP ROM。是否兼容其他 ROM，必须以对应内核版本、KMI/CRC 验证结果和实际测试为准。不能据此推断兼容原厂 OxygenOS / ColorOS。

---

## 项目定位

- 设备：OnePlus 13（`dodge` / `SM8750`）。
- 内核基线：`LineageOS/android_kernel_oneplus_sm8750`，默认跟随 LineageOS 对应分支。
- 系统基线：LineageOS 24 / Android 17 AOSP。
- 构建方式：GitHub Actions 自动化构建。
- Root 方案：BakaSU、KernelSU、KernelSU-Next、SukiSU-Nova，按工作流参数选择。
- 隐藏方案：SUSFS；部分 Lineage_Hide 补丁仅对 BakaSU 提供可选集成。
- 输出：内核构建产物、验证报告，以及可选的 AnyKernel3 ZIP / GitHub Release。

## 支持的 Root 方案

| 方案 | 代码上游 | 分支 / 集成方式 |
| --- | --- | --- |
| BakaSU | [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) | `main` |
| KernelSU | [tiann/KernelSU](https://github.com/tiann/KernelSU) | `main`，集成 SUSFS 兼容补丁 |
| KernelSU-Next | [pershoot/KernelSU-Next](https://github.com/pershoot/KernelSU-Next) | `dev-susfs` |
| SukiSU-Nova | [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) | `builtin-new`，构建版本固定到经审查的 Commit |

以上项目由各自维护者开发。本仓库负责将其适配到目标内核并自动构建，不代表这些项目的官方版本或官方支持。

## 主要功能

### 自动构建与发布
- 使用 LineageOS 官方 OnePlus 13 内核、模块和设备树源码。
- 支持四种 Root 方案的并行构建或单方案构建。
- 支持 ThinLTO 和无 LTO 构建模式。
- 构建完成后可生成 AnyKernel3 ZIP，并按工作流设置发布 GitHub Release。

### SUSFS 与 Lineage_Hide 相关补丁
- 按所选 Root 方案集成 SUSFS。
- 提供可选的 Lineage_Hide procfs 路径隐藏补丁。
- 提供可选的 SELinux hide 扩展补丁。
- 本项目直接使用 [3515615107/Lineage_Hide](https://github.com/3515615107/Lineage_Hide) 提供的补丁，并将其纳入当前构建流程；相关补丁来源应以该上游仓库及其许可证为准。本仓库对补丁的集成、调用和构建适配不代表 Lineage_Hide 官方维护或背书。
- 两项补丁可分别控制，当前工作流将其限制为 BakaSU 构建分支。

### 可选内核功能
- **NoMount**：可选集成 NoMount VFS 后端。
- **Hybrid Mount**：可选集成 Hybrid Mount VFS 后端。
- **Droidspaces**：可选集成容器相关内核支持及相应 kABI 检查。
- NoMount 与 Hybrid Mount 互斥，不能同时启用。
- 本项目不集成额外的 TCP Brutal、FQ 或其他网络优化功能；网络配置遵循内核基线默认设置。

### 多 ROM KMI / CRC 验证
- 对目标 ROM 内核版本进行核对。
- 检查驱动模块的 `vermagic` 与符号 CRC。
- 当前验证流程覆盖 LineageOS、Evolution X 和 crDroid 对应构建。
- 同一内核版本的验证未通过时，工作流应阻止发布；尚未跟进相同内核版本的 ROM 会在报告中单独标记。
- 验证结果仅代表对应构建和测试样本，不构成对所有 ROM 版本的兼容保证。

## 上游与参考项目

本仓库基于 [hot-YUser/OP13_AOSP_KernelSU_SUSFS](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS) 进行二次修改。该项目是本仓库的直接代码上游；本仓库在其基础上继续调整构建工作流、功能集成和文档。内核源码、Root 实现、SUSFS、Lineage_Hide 补丁及打包工具另有各自的原始上游，具体版本以每次构建记录为准。

### 内核与设备源码
- [LineageOS/android_kernel_oneplus_sm8750](https://github.com/LineageOS/android_kernel_oneplus_sm8750)
- [LineageOS/android_kernel_oneplus_sm8750-modules](https://github.com/LineageOS/android_kernel_oneplus_sm8750-modules)
- [LineageOS/android_kernel_oneplus_sm8750-devicetrees](https://github.com/LineageOS/android_kernel_oneplus_sm8750-devicetrees)

### Root、SUSFS、隐藏补丁与打包依赖
- [BakaSU](https://github.com/Baka-SU/BakaSU)
- [KernelSU](https://github.com/tiann/KernelSU)
- [KernelSU-Next](https://github.com/pershoot/KernelSU-Next)
- [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu)
- [Lineage_Hide（直接使用其补丁）](https://github.com/3515615107/Lineage_Hide)
- [WildKernels/GKI_KernelSU_SUSFS（构建与集成参考）](https://github.com/WildKernels/GKI_KernelSU_SUSFS)
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3)
- [Hybrid Mount](https://github.com/Hybrid-Mount/meta-hybrid_mount)

本仓库与直接代码上游的关系为二次修改与再集成，不代表上游官方发布。Lineage_Hide 补丁按其上游来源直接使用；使用、修改和再分发应遵循对应仓库的许可证及声明。其他上游和依赖项目可能持续变化；具体构建使用的分支、Commit SHA、补丁版本及工具链，以每次 GitHub Actions 日志和 Release 元数据为准。

## ChatGPT 辅助说明

本项目在研发和维护过程中使用 ChatGPT 作为辅助工具，主要用于：
- 汇总公开技术资料、梳理不同内核补丁和 Root 方案之间的关系；
- 将维护者提出的需求整理为构建流程、检查清单和技术文档；
- 协助分析构建日志、定位潜在问题、编写或审阅辅助脚本；
- 对功能边界、兼容性验证方式和风险提示进行归纳。

ChatGPT 生成的建议、解释或代码不自动代表正确结论，也不构成上游项目的官方说明。提交到本仓库的内容由维护者结合源码和构建环境进行取舍与调整；未经构建验证或设备测试的功能，不应视为已验证可用。项目贡献和责任归属以实际代码提交及对应上游许可证为准。

## 使用方法

### 1. 获取预编译版本

如果本仓库已发布适用于你当前内核版本的构建产物：

1. 在设备上执行 `adb shell uname -r`，确认当前内核版本。
2. 打开本仓库的 [Releases](https://github.com/LiHeYi113/OP13_AOSP_KernelSU/releases)。
3. 选择内核版本和 Root 方案均匹配的 AnyKernel3 ZIP。
4. 刷入前备份当前 boot 镜像，并确认刷机包明确支持你的 ROM 和内核版本。

不要仅凭设备型号相同就跨内核版本刷入。刷机失败可能导致无法启动，请提前准备原始 boot 镜像和恢复方式。

### 2. 手动触发构建

在仓库的 **Actions** 页面选择 `Build Universal OP13 LineageOS Kernel & Auto Release` 工作流，点击 **Run workflow**，按需设置参数。

也可以使用 GitHub CLI：

```bash
# 默认配置：跟随内核上游并构建全部 Root 方案
gh workflow run build_universal.yml --repo LiHeYi113/OP13_AOSP_KernelSU

# 仅构建一种 Root 方案
gh workflow run build_universal.yml --repo LiHeYi113/OP13_AOSP_KernelSU \
  -f root_flavors="sukisu-nova"

# 指定内核分支或 40 位 Commit SHA
gh workflow run build_universal.yml --repo LiHeYi113/OP13_AOSP_KernelSU \
  -f kernel_ref="<BRANCH_OR_40_CHAR_SHA>" -f lto_mode="thin"
```

### 3. 常用工作流参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `kernel_ref` | `default` | 自动跟随内核上游默认分支，也可指定分支或 Commit SHA |
| `modules_branch` | `default` | 指定模块和设备树源码分支 |
| `root_flavors` | `all` | `all` 或 `bakasu` / `kernelsu` / `next` / `sukisu-nova` |
| `lto_mode` | `thin` | `thin` 或 `none` |
| `clang_url` | 工作流默认值 | 自定义 AOSP Clang 工具链下载地址 |
| `enable_susfs` | `true` | 是否集成 SUSFS |
| `enable_lineage_procfs_hide` | `false` | BakaSU 专用：是否启用 Lineage_Hide procfs 补丁 |
| `enable_selinux_hide_expand` | `false` | BakaSU 专用：是否启用 SELinux hide 扩展补丁 |
| `enable_nomount` | `false` | 是否集成 NoMount；与 Hybrid Mount 互斥 |
| `enable_hybridmount` | `false` | 是否集成 Hybrid Mount；与 NoMount 互斥 |
| `enable_droidspaces` | `false` | 是否启用 Droidspaces 相关内核支持 |
| `build_clean_baseline` | `false` | 构建不含 Root / SUSFS 的基准内核，用于 CRC 问题定位 |
| `publish_release` | `true` | 验证通过后是否发布 GitHub Release |
| `custom_rom_url` | 空 | 额外纳入验证的 ROM ZIP 地址 |
| `trigger_note` | 空 | 写入本次构建说明的备注 |

参数以工作流文件实际定义为准；如文档与工作流不一致，应以 `.github/workflows/build_universal.yml` 为准。

## 目录结构

```text
.github/
├── patches/lineage_hide/       # Lineage_Hide 可选补丁
├── scripts/
│   ├── susfs_helpers.py         # SUSFS / Root 集成辅助脚本
│   ├── extract_rom_target.py    # ROM 内核配置和模块信息提取
│   ├── verify_crc.py            # 离线符号 CRC 验证
│   └── verify_multi_rom.py      # 多 ROM KMI / CRC 验证
└── workflows/
    └── build_universal.yml      # 自动构建、验证与发布
AGENTS.md                        # 自动化维护与排错说明
README.md                        # 简体中文项目说明
README.en.md                     # English documentation
```

## 致谢

感谢以下项目及其维护者的公开工作和技术分享：

- [LineageOS](https://github.com/LineageOS)
- [WildKernels](https://github.com/WildKernels/GKI_KernelSU_SUSFS)
- [Lineage_Hide](https://github.com/3515615107/Lineage_Hide)
- [BakaSU](https://github.com/Baka-SU/BakaSU)、[KernelSU](https://github.com/tiann/KernelSU)、[KernelSU-Next](https://github.com/pershoot/KernelSU-Next)、[SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu)、[AnyKernel3](https://github.com/osm0sis/AnyKernel3)、[Hybrid Mount](https://github.com/Hybrid-Mount/meta-hybrid_mount)

## 免责声明

本项目仅用于学习、研究和个人设备测试。刷入自定义内核存在无法启动、数据丢失或设备损坏等风险。请在操作前备份重要数据和原始 boot 镜像，并确保你理解恢复流程。

本仓库维护者不对因使用本项目造成的设备故障、数据损失或其他后果承担责任。请自行判断兼容性并承担使用风险。
