# 无限重启/bootloop
## Chinese / 中文
### 常见无法开机 (Bootloop) 解决方案

1. **OnePlus / Realme / OPPO：**
   进入系统 Recovery 模式，执行清除数据 (Format Data) 操作后再次重启。

2. **小米 (Xiaomi)：**
   少数机型因为启动引导受 AVB 验证限制导致无法启动分区，需要关闭 [AVB 验证](https://magiskcn.com/disable-avb)。

3. **ZRAM 问题：**
   一些机型或系统在使用带有 ZRAM 补丁的内核时可能会导致无法开机。
   * **方案 A：** 刷入 [Release](https://github.com/zzh20188/GKI_KernelSU_SUSFS/releases) 中不带 ZRAM 的内核。
   * **方案 B：** 在编译选项中**不勾选** `[增加更多ZRAM算法]` 以编译无 ZRAM 的内核。

4. **其他原因：**
   * KSU 驱动导致的 Bootloop。
   * 构建内核时存在未修复的错误代码，导致镜像损坏。

5. **安卓防回滚机制 (Anti-Rollback)：**
   刷入的内核子版本**低于**官方原厂版本，通常会导致启动失败。
   > **举例说明：**
   > 假设你一直使用 `5.10.168` 版本且一切正常；某天手机 OEM 推送更新，你的系统内核版本升级到了 `5.10.198`。
   > 此时，如果你尝试刷回旧的 `5.10.168` 版本内核，就会触发防回滚机制，导致无法开机。

---

## English
### Bootloop Troubleshooting Guide

1. **OnePlus / Realme / OPPO:**
   Boot into system **Recovery**, perform a **Format Data** operation, and then reboot.

2. **Xiaomi:**
   Some models fail to boot due to **AVB (Android Verified Boot)** verification. You may need to disable it. Refer to this guide: [Disable AVB](https://magiskcn.com/disable-avb).

3. **ZRAM Issues:**
   Certain devices or ROMs may encounter bootloops when using kernels with ZRAM patches.
   * **Solution A:** Flash a kernel marked as "No-ZRAM" from the [Release](https://github.com/zzh20188/GKI_KernelSU_SUSFS/releases) page.
   * **Solution B:** If compiling manually, **uncheck** the `[增加更多ZRAM算法]` option to compile a kernel without ZRAM extensions.

4. **Other Causes:**
   * Bootloops caused by **KernelSU driver** conflicts.
   * Corrupted kernel images built with unresolved source code errors.

5. **Android Anti-Rollback (ARB) Protection:**
   Boot failure may occur if the kernel version you are flashing is **lower (older)** than the version currently installed by the official OEM firmware.
   > **Example:**
   > Your device received an OEM update and the system kernel version is now **`5.10.198`**.
   > If you attempt to flash a custom kernel built on an older version (e.g., **`5.10.168`**), the Anti-Rollback mechanism will prevent the device from booting.