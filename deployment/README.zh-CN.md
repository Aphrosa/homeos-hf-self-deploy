# 稳康·HOMEOS — 连接与部署指南

[打开 HOMEOS](https://aphrosa.github.io/homeos-hf-self-deploy/) · [English guide](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/README.en.md)

## 1. 连接共享模型

网页已预设 `hanyaning/homeos-template`。使用共享服务无需部署 Space、下载程序或下载权重。

1. 点击 **使用 Hugging Face 登录**，查看授权并确认，返回网页后自动连接。
2. 也可展开 **或使用个人 HF Token**，填写具有所需最小读取权限的专用 Token，点击 **使用 Token 连接**。在 [HF 设置](https://huggingface.co/settings/tokens) 创建 Token。
3. 等待显示模型就绪。经过身份验证的 API 请求使用调用者的 HF GPU 额度和排队优先级。这是共享服务，个人登录不等于私有计算环境。
4. 点击 **模型测试（不调用 DeepSeek）**，用 45 项虚构数值运行训练好的 HOMEOS 模型，不需要 DeepSeek 密钥。

仍受 ZeroGPU 分配、队列、启动等待及额度影响。仅显示模型就绪不代表一次推理已完成。

## 2. 填写自己的 DeepSeek API Key

在网页独立的 **你的 DeepSeek API Key** 输入框填写密钥。可以在 [DeepSeek 平台](https://platform.deepseek.com/api_keys) 创建或管理密钥。

**体验虚构示例**和报告分析需要此密钥，费用使用你自己的 DeepSeek 余额。共享服务不使用运营者的密钥，本版本也不读取共享的 `DEEPSEEK_API_KEY` Space 密文变量。

密钥保留在当前页面内存，仅在开始报告分析时经 HTTPS 发送到所选 Space，由该请求的解析进程调用 DeepSeek 官方 API。HOMEOS 不把密钥保存到浏览器存储、Space 设置、文件或结果下载中。Gradio 队列及平台可能依各自政策暂时保留请求，这不等于全链路零留存。

不要把凭据填进报告框或发到聊天中。**清除 DeepSeek 密钥**移除该输入值；**退出并清除密钥**清除两项凭据。刷新或离开网页后，需要重新连接并填写密钥。

## 3. 先用虚构报告测试

- **体验虚构示例**：将虚构报告交给 DeepSeek 提取，再调用 HOMEOS 推理。
- **模型测试（不调用 DeepSeek）**：将固定的虚构数值直接交给 HOMEOS。
- CSV/TXT 下载提供虚构示例，单纯下载不调用任何模型。

一次提交一个人的测量信息，包括项目名、数值、单位和测量条件。请自行移除身份信息及带有身份信息的文件名。支持文字、图片、PDF、DOCX、TXT、CSV；最多 6 个文件、合计 3 MiB、12 页 PDF。

对照原文核对输入映射。缺失和不适用字段保持排除。离开网页前可下载需要保留的结果。本工具用于研究演示，不用于临床诊断。

每个 Space 同时处理 1 个分析，每进程每小时允许 12 次报告请求，由访客共享。使用个人密钥不会取消这些容量限制。

## 4. 模型访问

模型权重存放在私有仓库，由共享 HOMEOS 服务在服务器端加载。网页访客获得分析结果，不会获得权重文件或服务器的模型下载凭据。

公开的 Space 应用代码不包含模型权重，也不会授予权重访问权限。仅复制这些代码无法建立可运行的私有模型副本。独立部署需要模型所有者另行授权。

## 服务维护者

共享 Space 通过 `HOMEOS_RUNTIME_READ_TOKEN` 密文变量加载模型。应使用仅能读取 `sustechomeos/homeos-runtime` 的 Fine-grained Token。不要放入普通 Variable、网页、源代码或用户请求。它与访客 HF 身份、访客个人 DeepSeek API Key 分别管理。

模型检查点保持不变，服务加载前校验固定版本模型包及包内文件的哈希。应用不提供公开权重下载接口。

只有经明确授权的独立部署，才应配置获准的模型来源和服务器端读取凭据。不要向普通访客分发模型访问令牌。

网页使用公开 HF OAuth 元数据（CIMD）及 PKCE。更换网址时更新 `public/oauth-client.json` 和 `public/config.js` 后重新构建。不要把凭据放入前端文件。

参考：[Space API 身份与额度](https://huggingface.co/docs/hub/spaces-api-endpoints)、[仓库私有设置](https://huggingface.co/docs/hub/repositories-settings#repository-visibility)、[受限访问令牌](https://huggingface.co/docs/hub/security-tokens)。
