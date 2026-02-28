# Fork 与工作流使用（简版）
## 0. 注意，要使用github action必须使用自己或者fork的仓库，看左上角是否为你的用户名取决于你能不能使用
本页仅说明两件事：如何 Fork 本仓库，以及如何使用 GitHub Actions 的工作流进行构建。

---

## 1. Fork 仓库

1. 登录 GitHub
2. 打开上游仓库：
   ```
   https://github.com/zzh20188/GKI_KernelSU_SUSFS
   ```
3. 点击右上角 **Fork**，完成创建
<img width="1623" height="248" alt="image" src="https://github.com/user-attachments/assets/22bc588d-90be-4c21-a994-37593682db02" />

---

<img width="856" height="641" alt="image" src="https://github.com/user-attachments/assets/cd1efab1-7159-4643-a7a5-c0889456d4cb" />


---

<img width="675" height="208" alt="image" src="https://github.com/user-attachments/assets/5a625f75-b463-4264-904b-aac2390cfffd" />

---
4. 之后可点击左上角打开侧边栏，这里面是你fork的仓库，可随时在这里找到
<img width="339" height="660" alt="image" src="https://github.com/user-attachments/assets/6d5178b7-69fe-4116-bf14-6840de7a0a44" />

## 2. 启用 Actions

1. 进入你 Fork 后的仓库
2. 点击 **Actions**
3. 按页面提示启用工作流
<img width="467" height="107" alt="image" src="https://github.com/user-attachments/assets/4a4eb0fb-3742-4146-af59-5a9c7d197ae8" />
<img width="512" height="215" alt="image" src="https://github.com/user-attachments/assets/68f5498d-bd87-400d-a39e-bbc5b9fc9d00" />

---

## 3. 选择并运行工作流
1. 选择 构建内核 - 自定义版本
<img width="1264" height="505" alt="image" src="https://github.com/user-attachments/assets/d71cee50-ee8d-477c-9bbf-1a2ca4543c93" />


2. 上图的四个参数，决定了你构建的具体是什么GKI内核，参数从 https://zzh20188.github.io/GKI_KernelSU_SUSFS/ 这个网站找到，比如以6.6.66为例子


<img width="726" height="164" alt="image" src="https://github.com/user-attachments/assets/7b69cff6-1bd7-4fd1-a643-19fcd81c080c" />
<img width="579" height="361" alt="image" src="https://github.com/user-attachments/assets/0e5bdb17-045f-48a2-8be6-95b5f83de86b" />
<img width="432" height="519" alt="image" src="https://github.com/user-attachments/assets/28dc0698-9361-466c-9b45-5b891c3040e3" />


---

## 4. 下载产物

构建完成后进入该次运行页面，在页面底部 **Artifacts** 中下载产物。
<img width="1920" height="856" alt="image" src="https://github.com/user-attachments/assets/6657c803-948d-45b8-a9ec-4c46974f1d9f" />

