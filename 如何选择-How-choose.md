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