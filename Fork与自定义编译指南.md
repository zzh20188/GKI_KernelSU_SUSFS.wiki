# Fork 与自定义编译指南 / Forking and Custom Build Guide

## 0. 使用前说明 / Before You Start

请先确认一件事：**GitHub Actions 只能在你自己的仓库中运行**。  
如果你当前打开的是上游仓库，而不是你自己的仓库或你 Fork 出来的仓库，那么你将无法直接使用这里的工作流进行构建。

Please confirm one important requirement first: **GitHub Actions can only run in your own repository**.  
If you are viewing the upstream repository instead of your own repository or fork, you will not be able to run the workflows there.

本页只讲两件事：

This page focuses on only two things:

1. 如何 Fork 本仓库  
   How to fork this repository
2. 如何使用 GitHub Actions 工作流进行自定义构建  
   How to use GitHub Actions workflows for a custom build

---

## 1. Fork 仓库 / Fork the Repository

1. 登录你的 GitHub 账号。  
   Sign in to your GitHub account.
2. 打开上游仓库：  
   Open the upstream repository:

   ```
   https://github.com/zzh20188/GKI_KernelSU_SUSFS
   ```

3. 点击右上角的 **Fork**，按提示创建你自己的副本。  
   Click **Fork** in the top-right corner and create your own copy of the repository.

<img width="1623" height="248" alt="image" src="https://github.com/user-attachments/assets/22bc588d-90be-4c21-a994-37593682db02" />

---

<img width="856" height="641" alt="image" src="https://github.com/user-attachments/assets/cd1efab1-7159-4643-a7a5-c0889456d4cb" />

---

<img width="675" height="208" alt="image" src="https://github.com/user-attachments/assets/5a625f75-b463-4264-904b-aac2390cfffd" />

---

4. Fork 完成后，你可以点击左上角打开侧边栏。这里会显示你自己的仓库，之后也可以从这里快速进入。  
   After the fork is created, you can open the sidebar from the top-left corner. Your forked repository will appear there, and you can return to it anytime from this list.

<img width="339" height="660" alt="image" src="https://github.com/user-attachments/assets/6d5178b7-69fe-4116-bf14-6840de7a0a44" />

---

## 2. 启用 Actions / Enable GitHub Actions

1. 进入你自己的 Fork 仓库。  
   Open your own forked repository.
2. 点击页面顶部的 **Actions**。  
   Click **Actions** at the top of the page.
3. 如果 GitHub 提示你启用工作流，按页面提示完成启用。  
   If GitHub asks you to enable workflows, follow the on-screen prompt to enable them.

<img width="467" height="107" alt="image" src="https://github.com/user-attachments/assets/4a4eb0fb-3742-4146-af59-5a9c7d197ae8" />
<img width="512" height="215" alt="image" src="https://github.com/user-attachments/assets/68f5498d-bd87-400d-a39e-bbc5b9fc9d00" />

---

## 3. 选择并运行工作流 / Choose and Run a Workflow

1. 在 Actions 页面中，选择 `构建内核 - 自定义版本` 工作流。  
   On the Actions page, select the `构建内核 - 自定义版本` workflow.

<img width="1264" height="505" alt="image" src="https://github.com/user-attachments/assets/d71cee50-ee8d-477c-9bbf-1a2ca4543c93" />

2. 运行工作流时，你会看到 4 个参数。  
   These 4 parameters determine exactly which GKI kernel will be built.

3. 这些参数需要到下面这个页面中查找：  
   You can find the required parameter values on this page:

   ```
   https://zzh20188.github.io/GKI_KernelSU_SUSFS/
   ```

4. 例如，如果你想构建 `6.6.66` 对应的版本，可以先在网站中找到该版本信息，再把对应参数填入工作流。  
   For example, if you want to build the version related to `6.6.66`, first look it up on the website, then copy the matching values into the workflow inputs.

5. 简单理解就是：**网页负责告诉你该填什么，工作流负责按照这些参数进行构建。**  
   In simple terms: **the webpage tells you what to enter, and the workflow uses those values to build the kernel.**

<img width="726" height="164" alt="image" src="https://github.com/user-attachments/assets/7b69cff6-1bd7-4fd1-a643-19fcd81c080c" />
<img width="579" height="361" alt="image" src="https://github.com/user-attachments/assets/0e5bdb17-045f-48a2-8be6-95b5f83de86b" />
<img width="432" height="519" alt="image" src="https://github.com/user-attachments/assets/28dc0698-9361-466c-9b45-5b891c3040e3" />

---

## 4. 下载构建产物 / Download the Build Artifacts

构建完成后，打开这次工作流运行的详情页面，在页面底部的 **Artifacts** 区域下载产物。  
After the build finishes, open that workflow run and scroll to the bottom. Download the output files from the **Artifacts** section.

<img width="1920" height="856" alt="image" src="https://github.com/user-attachments/assets/6657c803-948d-45b8-a9ec-4c46974f1d9f" />

---

## 5. 补充说明 / Extra Notes

- 如果你看不到运行按钮，通常是因为你当前不在自己的仓库里，或者 Actions 还没有启用。  
  If you cannot see the run button, it usually means you are not inside your own repository, or Actions has not been enabled yet.

- 如果参数填写错误，工作流可能会失败，或者构建出与你预期不一致的内核版本。  
  If the parameters are incorrect, the workflow may fail or build a kernel version different from what you expected.

- 第一次操作时，建议先严格照着网页参数示例填写，不要急着改动额外配置。  
  For your first build, it is best to follow the parameter examples exactly before trying any extra customization.
