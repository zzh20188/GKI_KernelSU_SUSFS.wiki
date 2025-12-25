# BUG反馈 / BUG Report

## 中文

**在提交反馈之前，请先了解本仓库的定位：**

1.  **仓库性质：**
    本仓库仅提供 GKI 内核的**自动化编译服务**。我们的核心工作是将 KernelSU (及其变体驱动，如 SUSFS) 的代码合并到内核镜像中，并不直接开发内核功能。

2.  **更新机制：**
    工作流程是自动化的（通常每两天更新一次）。一旦上游的 KSU 或 SUSFS 仓库更新了代码，本仓库就会尝试编译包含最新功能的内核供用户下载。

3.  **风险提示 (Bootloop)：**
    由于是自动构建，**Release 推送的内核可能会导致无法开机 (Bootloop)**。
    * 内核是否可用，完全取决于上游源代码 (KernelSU/SUSFS) 是否稳定且无错误代码。
    * 如果上游代码存在严重错误，可能会导致构建直接失败（Release 列表没有任何更新），或者生成损坏的内核。

4.  **反馈建议：**
    提交 Bug 之前请三思：**是构建流程的问题，还是内核功能的问题？**
    * 如果是功能性错误或代码逻辑问题，请直接向专业的上游团队 (KernelSU/SUSFS Team) 反馈。
    * 作为构建者，我无法解决代码层面的 Bug，上游开发者比我更专业。

---

## English

**Before reporting a bug, please understand the scope of this repository:**

1.  **Scope of Work:**
    This repository strictly provides **automated GKI kernel compilation workflows**. Our main function is to merge KernelSU (and variant drivers like SUSFS) into kernel binaries. We do not develop the kernel features ourselves.

2.  **Update Mechanism:**
    The process is automated (updates run approximately every two days). When the upstream KSU or SUSFS repositories update their code, this repo automatically builds the latest kernel for users to download.

3.  **Risk Warning (Bootloops):**
    Because releases are automated, **kernels pushed to Releases may cause bootloops.**
    * The usability of the kernel depends entirely on whether the upstream source code (KernelSU/SUSFS) is stable and error-free.
    * Critical errors in upstream code may cause the build process to fail entirely (resulting in no new updates in Releases) or produce a broken kernel.

4.  **Reporting Advice:**
    Please evaluate the nature of your issue before reporting: **Is it a build failure or a code defect?**
    * If you encounter functional bugs or code-level issues, please report them directly to the upstream experts (KernelSU/SUSFS Teams).
    * As a maintainer of this build script, I cannot fix source code errors. The upstream developers are the professionals in this regard.