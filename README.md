# 使用 OpenRouter 中转将 DeepSeek 模型接入 CodeX CLI（Windows，也可使用此方法替换其他模型）

在我配置CodeX的过程中，发现新版本CodeX接入deepseek以及其他模型的教程比较少，OpenAI Codex 更新之后，传统的 Chat Completion 接口已无法直接兼容，特定的 Response API 握手逻辑会导致api配置失败。本次整合了主配置时的经验和遇到的问题，分享如何通过 OpenRouter 的协议桥接能力，将 DeepSeek 重新接入 CodeX CLI 环境，在保留全自动 Agent 能力的同时，大幅降低 Token 消耗成本。此外，利用OpenRouter中转，也可以轻松实现仅修改配置文件就可以无缝更换其他模型，希望这篇文档可以帮助到有需要的各位。

---

## 1. 环境准备

操作系统：Windows 10 / 11  
运行环境：Node.js 22.0 以上版本  
包管理器：npm 10.0 以上版本  

（powershell输入 node --version 和 npm --version可检查自己是否安装，版本是否符合）


---

## 2. CodeX 的安装与初始化

打开PowerShell，运行：

```bash
npm install -g @openai/codex
```

打开PowerShell，再运行以下指令验证安装：

```bash
codex --version
```

## 3. 使用OpenRouter配置API

访问网址：https://openrouter.ai/，进行注册；

注册完成后，点击“Get API KEY”，进入此页面：
<img width="2324" height="1133" alt="image" src="https://github.com/user-attachments/assets/e6bfef5c-1f18-43d4-8aab-55fc03f0d987" />



点击“Create”，设置名字，按需设置 credit limit、expiration；

创建后，立即复制这个 Key（sk-or-... 开头），妥善保存；

在右侧选项栏中，选择“Credits”，进入到支付界面：

<img width="1280" height="373" alt="image" src="https://github.com/user-attachments/assets/f335439d-9e15-4241-bb63-811c8ff78901" />

确保“Use crypto”关闭，点击“Add Credits”，在弹窗最下方开启 “Use one-time payment methods”，支持支付宝、微信支付；

## 4. 配置文件修改

进入到当前用户的 .codex 文件夹中，这个样子：

<img width="127" height="43" alt="image" src="https://github.com/user-attachments/assets/b8b8fe1f-98c0-4998-8bc1-18e0bcf239a8" />


进入.codex文件夹后，打开 config.toml 配置文件，修改为这个样子：

```toml
model_provider = "openrouter"
model_reasoning_effort = "high"
model = "deepseek-v3.2"

[model_providers.openrouter]
name = "openrouter"
base_url = "https://openrouter.ai/api/v1"
env_key = "OPENROUTER_API_KEY"
```

（家人们如果有其他需求，只需修改 "model" 一行中的 "deepseek-v3.2" 为其他模型名称，即可更换模型，OpenRouter中支持的模型可通过官网主页中的“Models”页面查看）

## 5. 配置环境变量

打开我们的PowerShell，输入以下指令：

```powershell
[System.Environment]::SetEnvironmentVariable('OPENROUTER_API_KEY', 'sk-or-...', 'User')
```

（sk-or-... 记得更换为你自己刚才在OpenRouter保存下来的那个Key！如果想在VScode中的codex测试，必须先重启一下VScode，此环境变量才能够生效！）

之后可以输入：

```powershell
$env:OPENROUTER_API_KEY
```

验证环境变量是否配置成功，如果成功将会返回你的Key

## 6. 功能验证

重启你的powershell，在终端输入

```bash
codex
```

输入对话内容，看看是否有回复：   
<img width="1280" height="403" alt="image" src="https://github.com/user-attachments/assets/c34984e6-0064-4d81-9b36-337ddc3eeff6" />

