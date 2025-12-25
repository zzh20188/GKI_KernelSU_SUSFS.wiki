# 紧急救援指南 / Emergency Recovery Guide

---

## 中文版 (Chinese Version)

### 紧急救援指南

> [!IMPORTANT]
> **触发条件**  
> 当设备因以下原因无法启动（卡屏、黑屏或无限重启）时需执行救援：  
> - 刷入错误或不兼容的内核 (Kernel)
> - 内核版本适配异常（例如：在 5.10.66 内核版本上错误刷入了 233 版本的内核）

#### 1. 进入 FASTBOOT 模式
*   **物理按键组合：** 同时按住 `电源键` + `音量下键`
*   **ADB 命令：** 在电脑端输入 `adb reboot bootloader`

#### 2. 执行刷写命令
将手机连接至电脑，并在终端/命令行工具中执行：
```bash
fastboot flash boot <boot.img文件全称>
```

#### 3. 原版镜像获取途径
*   **从现有固件提取：**
    *   **卡刷包 (Recovery ROM)：** 解压后使用 [payload-dumper 工具](https://magiskcn.com/payload-dumper-go-boot.html) 提取 `boot.img`。
    *   **线刷包 (Fastboot ROM)：** 直接解压固件包即可在根目录或 `images` 文件夹中获取 `boot.img`。
*   **外部资源获取：**
    *   **社区平台搜索：** 机型名称 + 原厂 boot (如 XDA 论坛、酷安、各机型电报群)。
    *   **在线提取工具：** [移动端在线远程获取](https://magiskcn.com/payload-dumper-compose.html)。

---

## English Version

### Emergency Recovery Guide

> [!IMPORTANT]
> **Trigger Conditions**  
> Perform this recovery when the device fails to boot (bootloop, stuck on logo, or black screen) due to:  
> - Flashing an incorrect or incompatible kernel.
> - Kernel version mismatch (e.g., flashing a v233 kernel onto a 5.10.66 system).

#### 1. Enter FASTBOOT Mode
*   **Physical Button Combo:** Press and hold `Power Button` + `Volume Down`.
*   **ADB Command:** Type `adb reboot bootloader` in your terminal.

#### 2. Execute Flashing Command
Connect your device to the computer and run the following command:
```bash
fastboot flash boot <boot_image_filename.img>
```

#### 3. How to Obtain Stock Boot Images
*   **Extract from Official Firmware:**
    *   **Recovery ROM (Zip):** Unzip the package and use the [payload-dumper tool](https://magiskcn.com/payload-dumper-go-boot.html) to extract `boot.img`.
    *   **Fastboot ROM (TGZ/Zip):** Unzip the package to find `boot.img` directly in the root or `images` folder.
*   **External Resources:**
    *   **Community Search:** Search for "Device Model + Stock Boot" on platforms like XDA-Developers or dedicated Telegram groups.
    *   **Online Extraction:** [Online Remote Extraction Tool](https://magiskcn.com/payload-dumper-compose.html).
