# Fork 与自定义编译指南 / Forking and Custom Build Guide

## 0. 使用前说明 / Before You Start

要使用 GitHub Actions，你必须在你自己的仓库中操作，也就是你自己的仓库或你 Fork 后的仓库。  
请先确认左上角显示的是你的用户名，否则你可能无法运行工作流。

To use GitHub Actions, you must work inside your own repository, which means either your personal repository or your fork of this project.  
Please make sure the repository owner shown in the top-left corner is your username, otherwise you may not be able to run the workflow.

本页只说明两件事：如何 Fork 本仓库，以及如何使用 GitHub Actions 工作流进行构建。  
This page covers only two things: how to fork this repository, and how to build with GitHub Actions workflows.

---

## 1. Fork 仓库 / Fork the Repository

1. 登录 GitHub。  
   Sign in to GitHub.

2. 打开上游仓库：  
   Open the upstream repository:

   ```
   https://github.com/zzh20188/GKI_KernelSU_SUSFS
   ```

3. 点击右上角的 **Fork**，按提示创建你自己的副本。  
   Click **Fork** in the top-right corner and create your own copy by following the prompts.

截图 1：点击右上角的 `Fork`。  
Screenshot 1: Click `Fork` in the top-right corner.

<img alt="Fork button" src="https://github.com/user-attachments/assets/22bc588d-90be-4c21-a994-37593682db02" />

[查看原图 / View full image](https://github.com/user-attachments/assets/22bc588d-90be-4c21-a994-37593682db02)

---

截图 2：确认 Fork 目标和创建设置。  
Screenshot 2: Confirm the fork target and creation settings.

<img alt="Fork confirmation screen" src="https://github.com/user-attachments/assets/cd1efab1-7159-4643-a7a5-c0889456d4cb" />

[查看原图 / View full image](https://github.com/user-attachments/assets/cd1efab1-7159-4643-a7a5-c0889456d4cb)


---

截图 3：Fork 完成后会进入你自己的仓库页面。  
Screenshot 3: After the fork is created, you will be taken to your own repository page.

<img alt="Fork created successfully" src="https://github.com/user-attachments/assets/5a625f75-b463-4264-904b-aac2390cfffd" />

[查看原图 / View full image](https://github.com/user-attachments/assets/5a625f75-b463-4264-904b-aac2390cfffd)

---

4. Fork 完成后，可以点击左上角打开侧边栏。这里会显示你 Fork 后的仓库，之后也可以从这里快速进入。  
   After the fork is created, you can open the sidebar from the top-left corner. Your forked repository will appear there, so you can return to it anytime.

截图 4：从侧边栏快速找到你自己的 Fork。  
Screenshot 4: Use the sidebar to quickly find your fork later.

<img alt="Sidebar with forked repository" src="https://github.com/user-attachments/assets/6d5178b7-69fe-4116-bf14-6840de7a0a44" />

[查看原图 / View full image](https://github.com/user-attachments/assets/6d5178b7-69fe-4116-bf14-6840de7a0a44)

---

## 2. 启用 Actions / Enable GitHub Actions

1. 进入你 Fork 后的仓库。  
   Open your forked repository.

2. 点击顶部的 **Actions**。  
   Click **Actions** at the top of the page.

3. 如果 GitHub 提示启用工作流，按页面提示完成启用。  
   If GitHub asks you to enable workflows, follow the on-screen instructions to enable them.

截图 5：进入 `Actions` 页面。  
Screenshot 5: Open the `Actions` tab.

<img alt="Actions tab" src="https://github.com/user-attachments/assets/4a4eb0fb-3742-4146-af59-5a9c7d197ae8" />

[查看原图 / View full image](https://github.com/user-attachments/assets/4a4eb0fb-3742-4146-af59-5a9c7d197ae8)

截图 6：按提示启用工作流。  
Screenshot 6: Enable workflows if GitHub asks for confirmation.

<img alt="Enable workflows prompt" src="https://github.com/user-attachments/assets/68f5498d-bd87-400d-a39e-bbc5b9fc9d00" />

[查看原图 / View full image](https://github.com/user-attachments/assets/68f5498d-bd87-400d-a39e-bbc5b9fc9d00)

---

## 3. 选择并运行工作流 / Choose and Run a Workflow

1. 在 Actions 页面中，选择 `构建内核 - 自定义版本`。  
   On the Actions page, select `构建内核 - 自定义版本`.

截图 7：选择正确的工作流。  
Screenshot 7: Select the correct workflow.

<img alt="Select custom build workflow" src="https://github.com/user-attachments/assets/d71cee50-ee8d-477c-9bbf-1a2ca4543c93" />

[查看原图 / View full image](https://github.com/user-attachments/assets/d71cee50-ee8d-477c-9bbf-1a2ca4543c93)


2. 上图中的 4 个参数决定了你要构建的具体 GKI 内核版本。  
   The 4 parameters shown above decide exactly which GKI kernel version will be built.

3. 这些参数需要从下面这个网站中查找：  
   You can find these parameter values on the following website:

   https://zzh20188.github.io/GKI_KernelSU_SUSFS/

4. 例如，以 `6.6.66` 为例，你可以先在网站中找到对应信息，再把相关参数填写到工作流中。  
   For example, if you want to build the version for `6.6.66`, first find the matching information on the website, then fill those values into the workflow inputs.

5. 简单来说：网站告诉你该填什么，工作流按这些参数进行构建。  
   In short: the website tells you what to enter, and the workflow builds according to those values.

截图 8：先在版本页面找到目标版本。  
Screenshot 8: Find the target version on the version page first.

<img alt="Version page entry" src="https://github.com/user-attachments/assets/7b69cff6-1bd7-4fd1-a643-19fcd81c080c" />

[查看原图 / View full image](https://github.com/user-attachments/assets/7b69cff6-1bd7-4fd1-a643-19fcd81c080c)

截图 9：查看版本详情并确认参数。  
Screenshot 9: Open the version details and confirm the parameter values.

<img alt="Version details page" src="https://github.com/user-attachments/assets/0e5bdb17-045f-48a2-8be6-95b5f83de86b" />

[查看原图 / View full image](https://github.com/user-attachments/assets/0e5bdb17-045f-48a2-8be6-95b5f83de86b)

截图 10：把网站上的参数填写到工作流中。  
Screenshot 10: Fill the workflow inputs with the values from the website.

<img alt="Workflow input parameters" src="https://github.com/user-attachments/assets/28dc0698-9361-466c-9b45-5b891c3040e3" />

[查看原图 / View full image](https://github.com/user-attachments/assets/28dc0698-9361-466c-9b45-5b891c3040e3)


<img alt="Run Workflow" src="https://github.com/user-attachments/assets/e2a66363-5160-4fd2-86eb-dc2f80bf3ef2" />


***填写好参数就可以点击“Run workflow”进行自动构建了***


***After filling in the parameters, you can click “Run workflow” to initiate the automated build.***

---

## 4. 下载产物 / Download the Artifacts

构建完成后，进入这次工作流运行的详情页面，在页面底部的 **Artifacts** 区域下载产物。  
After the build is finished, open that workflow run and download the output files from the **Artifacts** section at the bottom of the page.

截图 11：在运行页面底部下载产物。  
Screenshot 11: Download the artifacts at the bottom of the workflow run page.

<img alt="Artifacts download area" src="https://github.com/user-attachments/assets/6657c803-948d-45b8-a9ec-4c46974f1d9f" />

[查看原图 / View full image](https://github.com/user-attachments/assets/6657c803-948d-45b8-a9ec-4c46974f1d9f)

## 5. 同步项目 / Synchronized updates
<img alt="Artifacts download area" src="https://github.com/user-attachments/assets/0b138f44-d046-4c6f-ac8b-ab1ce78e0fa0" />

------

一旦仓库有更新，你可以更新项目，防止进度落后无法使用

千万别点旁边的**Compare**

-----

Once the repository has updates, you can update the project to prevent falling behind and becoming unusable.
Do not click the **Compare** button next to it.