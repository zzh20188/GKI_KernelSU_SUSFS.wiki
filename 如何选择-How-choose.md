# 如何选择版本 / How to Choose

## 中文

1. **关于安全补丁**
   * 手机设置里的安全补丁日期与 GKI 内核**无关**，请直接无视。

2. **关于 Android 版本**
   * **不要看**手机系统的安卓版本，**只看**内核版本号里的 `android` 标识。
   * 手机系统版本与 GKI 内核版本经常不一致（例如 Android 13 的系统可能还在用 android12 的内核），**一切以内核字符串为准**。

   **举例：**
   * 假设你的内核版本显示为：`5.10.66-`**`android12`**`-9-00001-g41ff3fa8fop9-ab8161528`
   * 那么请下载文件名包含 **android12** 的文件：
     [下载链接](https://github.com/zzh20188/GKI_KernelSU_SUSFS/releases) `android12-5.10.66-2022-01-AnyKernel3.zip`

> [!TIP]
> ### 💡 内核版本兼容性说明
>
> **1. 跨子版本刷机规则**
> 只要**主版本一致** (例如都是 5.10)，通常可以刷入**更高子版本**的内核。
> * 例如：你的手机是 `5.10.168`，可以安全刷入 `5.10.198` 或更高版本。
>
> **2. 关于 LTS 版本 (长期支持版)**
> 以文件名 `android12-5.10.X-lts-AnyKernel3.zip` 为例：
> * **动态更新：** **LTS** 代表当前 GKI 源码库中最新的子版本 (例如目前可能是 5.10.238)。随着源码更新，LTS 的版本号会持续递增。
> * **固定版本：** 像 `5.10.198` 这种标明具体数字的文件，其代码是**永久固定**的，不会随时间改变。
>
> **⚠️ 警告：**
> **最新版 ≠ 最稳定**。LTS 虽然包含最新代码，但也可能引入新 Bug (例如 6.6.x 曾出现自动重启问题)。追求稳定建议选择经过验证的固定版本。

---

## English

1. **About Security Patch**
   * The security patch date in phone settings is **irrelevant** to the GKI kernel. Please ignore it.

2. **About Android Version**
   * **Do NOT** look at your System Android Version. **Only** match the `android` tag in your **Kernel Version string**.
   * System version and Kernel version are often different. Always follow the Kernel Version.

   **Example:**
   * If your Kernel Version string is: `5.10.66-`**`android12`**`-9-00001-g41ff3fa8fop9-ab8161528`
   * You must download the file containing **android12**:
     [Download Link](https://github.com/zzh20188/GKI_KernelSU_SUSFS/releases) `android12-5.10.66-2022-01-AnyKernel3.zip`

> [!TIP]
> ### 💡 Kernel Version Compatibility
>
> **1. Sub-version Upgrading**
> As long as the **Main Version matches** (e.g., both are 5.10), it is generally safe to flash a kernel with a **higher sub-version**.
> * Example: If your device is on `5.10.168`, you can safely flash `5.10.198` or higher.
>
> **2. About LTS Versions (Long Term Support)**
> Taking `android12-5.10.X-lts-AnyKernel3.zip` as an example:
> * **Dynamic Updates:** **LTS** refers to the absolute latest sub-version available in the GKI source (e.g., currently 5.10.238). It updates automatically as the source code changes.
> * **Fixed Versions:** Files labeled with specific numbers (e.g., `5.10.198`) are **static builds** and will not change over time.
>
> **⚠️ Warning:**
> **Newest ≠ Most Stable.** While LTS contains the latest code, it may introduce new bugs (e.g., the auto-reboot issue in 6.6.x). If you value stability, consider using a verified fixed version.

---

## English

1. **About Security Patch**
   * The security patch date in phone settings is **irrelevant** to the GKI kernel. Please ignore it.

2. **About Android Version**
   * **Do NOT** look at your System Android Version. **Only** match the `android` tag in your **Kernel Version string**.
   * System version and Kernel version are often different. Always follow the Kernel Version.

   **Example:**
   * If your Kernel Version string is: `5.10.66-`**`android12`**`-9-00001-g41ff3fa8fop9-ab8161528`
   * You must download the file containing **android12**:
     [Download Link](https://github.com/zzh20188/GKI_KernelSU_SUSFS/releases) `android12-5.10.66-2022-01-AnyKernel3.zip`