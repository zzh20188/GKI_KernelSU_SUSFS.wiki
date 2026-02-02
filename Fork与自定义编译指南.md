# Fork 与工作流使用（简版）

本页仅说明两件事：如何 Fork 本仓库，以及如何使用 GitHub Actions 的工作流进行构建。

---

## 1. Fork 仓库

1. 登录 GitHub
2. 打开上游仓库：
   ```
   https://github.com/zzh20188/GKI_KernelSU_SUSFS
   ```
3. 点击右上角 **Fork**，完成创建

---

## 2. 启用 Actions

1. 进入你 Fork 后的仓库
2. 点击 **Actions**
3. 按页面提示启用工作流

---

## 3. 选择并运行工作流

工作流文件位于 `.github/workflows/`，常用入口如下：

- `main.yml`（显示为「构建内核」）：可一次选择多个版本或全部版本
- `kernel-a12-5-10.yml`（「内核构建 - Android 12 (5.10)」）
- `kernel-a13-5-15.yml`（「内核构建 - Android 13 (5.15)」）
- `kernel-a14-6-1.yml`（「内核构建 - Android 14 (6.1)」）
- `kernel-a15-6-6.yml`（「内核构建 - Android 15 (6.6)」）
- `kernel-custom.yml`（「内核构建 - 自定义版本」）

运行步骤：

1. 在 **Actions** 左侧选择一个工作流
2. 点击 **Run workflow**
3. 按表单填写/选择参数（如 KernelSU 变体、分支、功能开关等）
4. 点击 **Run workflow** 开始构建

---

## 4. 下载产物

构建完成后进入该次运行页面，在页面底部 **Artifacts** 中下载产物。

---

## 5. （可选）简单自定义

- 需要更改“构建哪些子版本”：编辑对应的 `kernel-aXX-YY.yml`，调整 `matrix.include` 列表并提交
- 想单次指定 Android/内核版本与子版本：直接使用 `kernel-custom.yml` 工作流
