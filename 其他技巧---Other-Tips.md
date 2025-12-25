# 其他技巧 / Other Tips

## 中文

### 1. 内核版本伪装方法
> 在 MT 管理器终端执行：
> ```bash
> uname -r | sed 's/^[^-]*//'
> ```
> 获取后直接复制，将此版本号填入 Action 编译面板即可实现内核版本伪装。

### 2. 编译优化建议
> 修改 [配置文件](.github/workflows/kernel-a12-5.10.yml)（如 `kernel-a12-5.10.yml`）：
> - ▶️ 删除/注释不需要的 GKI 版本配置（**加速编译**）

---

## English

### 1. Kernel Version Spoofing
> Run inside MT Manager terminal:
> ```bash
> uname -r | sed 's/^[^-]*//'
> ```
> Copy the result and paste it into the Action build panel to spoof the kernel version.

### 2. Compilation Optimization Tips
> Modify the [Config File](.github/workflows/kernel-a12-5.10.yml) (e.g., `kernel-a12-5.10.yml`):
> - ▶️ Delete or comment out unwanted GKI version configurations (**Speeds up compilation**)