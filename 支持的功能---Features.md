# 支持的功能 / Features

## 中文
本仓库构建的内核主要包含以下功能。关于 ZRAM 相关补丁，我主要负责在不同 GKI 版本间进行移植适配。

| 功能 | 说明 |
| :--- | :--- |
| **[KernelSU](https://kernelsu.org/zh_CN/)** | 集成多个变体：[原版](https://github.com/tiann/KernelSU)、[MKSU](https://github.com/5ec1cff/KernelSU)、[SUKISU](https://github.com/SukiSU-Ultra/SukiSU-Ultra)、[NEXT](https://github.com/KernelSU-Next/KernelSU-Next) |
| **[SUSFS4](https://gitlab.com/simonpunk/susfs4ksu)** | 内核层面的 KSU 隐藏辅助补丁 |
| **[LZ4KD](https://github.com/ShirkNeko/SukiSU_patch/tree/main/other)** | 源自 HUAWEI 的 ZRAM 压缩算法，由 [云彩之枫](http://www.coolapk.com/u/24963680) 移植 |
| **[LZ4 1.10.0](https://github.com/lz4/lz4/releases)** | 升级 GKI 内核默认的 LZ4 算法版本 |

> **注意：**
> 目前除 **SUKISU** 外，其他变体暂时无法兼容 SUSFS（仅编译为标准 GKI）。
> 未来计划可能会移除 SUSFS 支持，转而探索并提供更多其他的内核功能。

---

## English
The following features are included in the kernels built by this repository. Regarding ZRAM patches, my primary role is adapting them for various GKI versions.

| Feature | Description |
| :--- | :--- |
| **[KernelSU](https://kernelsu.org/zh_CN/)** | Includes variants: [Official](https://github.com/tiann/KernelSU), [MKSU](https://github.com/5ec1cff/KernelSU), [SUKISU](https://github.com/SukiSU-Ultra/SukiSU-Ultra), [NEXT](https://github.com/KernelSU-Next/KernelSU-Next) |
| **[SUSFS4](https://gitlab.com/simonpunk/susfs4ksu)** | Kernel-level patch to assist KernelSU hiding mechanisms |
| **[LZ4KD](https://github.com/ShirkNeko/SukiSU_patch/tree/main/other)** | ZRAM algorithm derived from HUAWEI sources, ported by [云彩之枫](http://www.coolapk.com/u/24963680) |
| **[LZ4 1.10.0](https://github.com/lz4/lz4/releases)** | Upgraded the default LZ4 algorithm in the GKI kernel |

> **Note:**
> Currently, aside from **SUKISU**, other variants may not support SUSFS (compiled as standard GKI).
> Future plans may involve removing SUSFS support to focus on implementing other kernel features.