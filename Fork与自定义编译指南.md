# Fork 与自定义编译指南

本指南将教你如何 Fork 本仓库并使用 GitHub Actions 自动构建属于自己的 GKI 内核。

---

## 目录

- [前置知识](#前置知识)
- [第一步：Fork 仓库](#第一步fork-仓库)
- [第二步：启用 GitHub Actions](#第二步启用-github-actions)
- [第三步：触发构建](#第三步触发构建)
- [第四步：下载构建产物](#第四步下载构建产物)
- [进阶：自定义构建配置](#进阶自定义构建配置)
- [常见问题](#常见问题)

---

## 前置知识

在开始之前，你需要了解：

| 术语 | 说明 |
|:---:|:---|
| **GKI** | Generic Kernel Image，Google 的通用内核镜像 |
| **KernelSU** | Android 上基于内核的 root 解决方案 |
| **SUSFS** | 用于隐藏 root 痕迹的文件系统补丁 |
| **GitHub Actions** | GitHub 提供的免费 CI/CD 服务，用于自动编译 |

---

## 第一步：Fork 仓库

1. 确保你已登录 GitHub 账号

2. 访问仓库主页：
   ```
   https://github.com/zzh20188/GKI_KernelSU_SUSFS
   ```

3. 点击页面右上角的 **Fork** 按钮

4. 在 Fork 页面中：
   - **Repository name**：保持默认或自定义名称
   - **Copy the `dev` branch only**：**取消勾选**（需要保留所有分支）
   - 点击 **Create fork**

5. 等待 Fork 完成，你会被自动跳转到你自己的仓库副本

---

## 第二步：启用 GitHub Actions

Fork 的仓库默认会禁用 Actions，需要手动启用：

1. 在你 Fork 的仓库中，点击顶部的 **Actions** 标签

2. 你会看到一条提示信息：
   > "Workflows aren't being run on this forked repository"

3. 点击绿色的 **I understand my workflows, go ahead and enable them** 按钮

4. Actions 现已启用，你可以开始构建了

---

## 第三步：触发构建

### 3.1 选择对应的工作流

在 **Actions** 页面左侧，你会看到以下工作流：

| 工作流名称 | 说明 |
|:---|:---|
| **内核构建 - Android 12 (5.10)** | 构建 Android 12 设备使用的 5.10.x 内核 |
| **内核构建 - Android 13 (5.15)** | 构建 Android 13 设备使用的 5.15.x 内核 |
| **内核构建 - Android 14 (6.1)** | 构建 Android 14 设备使用的 6.1.x 内核 |
| **内核构建 - Android 15 (6.6)** | 构建 Android 15 设备使用的 6.6.x 内核 |

> **如何确定选择哪个版本？** 请参考 [如何选择版本](https://github.com/zzh20188/GKI_KernelSU_SUSFS/wiki/如何选择-How-choose)

### 3.2 手动触发构建

1. 点击你需要的工作流（例如 **内核构建 - Android 15 (6.6)**）

2. 点击右侧的 **Run workflow** 按钮

3. 会弹出配置面板，按需选择以下选项：

#### KernelSU 变体选择

| 变体 | 说明 | 推荐场景 |
|:---:|:---|:---|
| **SukiSU** | SukiSU Ultra 版本，内置 SUSFS | 推荐新手使用 |
| **Official** | KernelSU 官方原版 | 追求稳定性 |
| **Next** | 社区维护版，功能更新较快 | 喜欢尝鲜 |
| **MKSU** | 5ec1cff 维护的变体 | 特殊需求 |

#### KSU 分支

| 分支 | 说明 |
|:---:|:---|
| **Stable(标准)** | 使用最新 Release 标签，稳定可靠 |
| **Dev(开发)** | 使用最新提交，可能包含未发布功能 |
| **Other(其他/指定)** | 用于指定特定版本（需配合自定义版本名） |

#### 功能开关

| 选项 | 默认值 | 说明 |
|:---:|:---:|:---|
| **是否开启增加更多ZRAM算法?** | ✅ | 添加 LZ4KD、LZ4K_OPLUS 等压缩算法 |
| **是否开启BBG防格机补丁?** | ✅ | 防止恶意格式化（报错请关闭） |
| **是否开启KPM功能?** | ✅ | Kernel Patch Manager 支持 |
| **取消susfs** | ❌ | 如需纯净 KSU 可勾选 |
| **获取最新KSU管理器和SUS模块?** | ✅ | 下载对应的管理器 APK 和模块 |
| **仅上传AK3压缩包?** | ❌ | 只保留 AnyKernel3 刷机包，无 boot.img |

#### 可选配置

| 选项 | 说明 |
|:---:|:---|
| **自定义版本名** | 在内核版本号后追加自定义后缀 |

> **Android 15 (6.6) 专属选项：**
> - **是否开启一加8E处理器机型支持?** - 仅一加8E处理器机型需要勾选

4. 确认配置后，点击绿色的 **Run workflow** 按钮开始构建

### 3.3 监控构建进度

1. 点击刚才触发的工作流运行记录
2. 你可以看到各个内核版本的编译状态（并行构建多个子版本）
3. 点击任意任务可查看详细日志

---

## 第四步：下载构建产物

### 4.1 从 Actions 下载

构建完成后：

1. 进入完成的工作流运行页面
2. 滚动到页面底部的 **Artifacts** 部分
3. 点击需要的文件进行下载

**产物命名规则：**
```
[KSU变体]_kernel-[Android版本]-[内核版本]-[子版本]
例如: SukiSU_kernel-a15-6.6-77
```

**产物内容：**
- `AnyKernel3-*.zip` - 使用 TWRP/自定义 Recovery 刷入
- `boot-*.img` - 使用 fastboot 刷入

### 4.2 管理器和模块

如果勾选了"获取最新KSU管理器和SUS模块"，还会生成：
- KernelSU 管理器 APK
- SUSFS 模块

---

## 进阶：自定义构建配置

### 修改支持的内核子版本

如果你需要添加或移除特定的内核子版本，可以编辑对应的工作流文件：

| 文件 | 控制的版本 |
|:---|:---|
| `.github/workflows/kernel-a12-5-10.yml` | Android 12 (5.10.x) |
| `.github/workflows/kernel-a13-5-15.yml` | Android 13 (5.15.x) |
| `.github/workflows/kernel-a14-6-1.yml` | Android 14 (6.1.x) |
| `.github/workflows/kernel-a15-6-6.yml` | Android 15 (6.6.x) |

在文件中找到 `matrix.include` 配置，修改其中的条目：

```yaml
matrix:
  include:
    - sub_level: "77"           # 内核子版本号
      os_patch_level: "2025-03" # 对应的安全补丁级别
    - sub_level: "89"
      os_patch_level: "2025-06"
    # ... 添加或删除条目
```

- `sub_level` 代表内核子版本号（如 `6.6.77` 中的 `77`）
- `os_patch_level` 对应 Android 安全补丁级别
- `X` 代表 LTS（长期支持）版本

### 添加自定义补丁

如需添加自己的补丁：

1. 将补丁文件放入对应目录：
   - `5.10-patch/` - 5.10 内核补丁
   - `5.15-patch/` - 5.15 内核补丁
   - 或在根目录创建新的补丁目录

2. 修改 `.github/workflows/build.yml`，在补丁应用阶段添加你的补丁

### 同步上游更新

定期同步上游仓库以获取最新更新：

1. 在你 Fork 的仓库页面，点击 **Sync fork**
2. 点击 **Update branch**

或使用命令行：
```bash
# 添加上游仓库
git remote add upstream https://github.com/zzh20188/GKI_KernelSU_SUSFS.git

# 获取上游更新
git fetch upstream

# 合并到你的分支
git checkout dev
git merge upstream/dev

# 推送到你的仓库
git push origin dev
```

---

## 常见问题

### Q: 构建失败怎么办？

**A:** 检查以下几点：
1. 查看 Actions 日志中的错误信息
2. 确认选择的内核版本是否存在
3. 检查是否有补丁冲突（查看 AIO-REJ 产物）
4. 尝试关闭 BBG 防格机补丁重试
5. 尝试使用 Stable 分支而非 Dev 分支

### Q: 如何只构建特定的子版本？

**A:** 目前工作流会构建该 Android 版本下的所有子版本。如需只构建特定版本，可以编辑工作流文件的 `matrix.include`，只保留你需要的条目。

### Q: 构建产物太大无法下载？

**A:**
1. 勾选 **仅上传AK3压缩包** 减少产物体积
2. GitHub Artifacts 有 90 天保留期限，请及时下载

### Q: 如何使用特定的 KernelSU 版本？

**A:**
- 使用 Stable 分支会使用最新的 Release 版本
- 使用 Dev 分支会使用最新的开发提交
- 如需更精确控制，可修改 `build.yml` 中的版本获取逻辑

### Q: 为什么我的设备刷入后无法开机？

**A:** 请参考 [如何选择版本](https://github.com/zzh20188/GKI_KernelSU_SUSFS/wiki/如何选择-How-choose) 确认你下载的内核版本与设备匹配。常见原因：
- 选错了 Android 版本
- 选错了内核子版本
- 设备不支持 GKI 内核

### Q: "构建内核" 工作流和各版本工作流有什么区别？

**A:**
- **内核构建 - Android XX** 工作流：构建单个 Android 版本的所有子版本，推荐使用
- **构建内核** 工作流：批量入口，可同时触发多个版本的构建，适合发布使用

---

## 相关资源

- [KernelSU 官方文档](https://kernelsu.org/)
- [SukiSU 官方文档](https://sukisu.org/)
- [Google 内核构建指南](https://source.android.com/docs/setup/build/building-kernels)
- [KernelSU 作者教程 (B站)](https://www.bilibili.com/video/BV1ge4y1G7Dy)

---

> 如有问题，欢迎在 [Issues](https://github.com/zzh20188/GKI_KernelSU_SUSFS/issues) 中反馈！
