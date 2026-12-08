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

## 4. 可选：部署自己的 Space

展开 **可选：自行部署 Space 与下载文件**，点击 **部署到我的 Hugging Face**。在复制页面选择自己的账号、空间名称、**Private** 和 **ZeroGPU**，点击 **Duplicate Space**。账号需具备 ZeroGPU 托管资格。

Hugging Face 自动复制程序并构建应用。启动时自动下载固定版本的公开模型包（约 3.36 GB）、校验并加载权重，不需要模型下载令牌或手动上传权重。可在 **Logs** 查看进度。

例如账号 sustech 创建的计算 Space 是 **sustech/homeos**，这就是网页的 Your Space ID。

启动后回到 HOMEOS，用拥有该 Space 的账号登录，填写 Space ID，例如 **sustech/homeos**，再点 **连接模型**。在网页专用输入框填写自己的 DeepSeek 密钥。网页接受预设可信共享 Space 或当前登录个人账号名下的 Space。

手动部署方式：

1. 从网页部署选项中下载并解压 HOMEOS_HF_Space.zip。
2. 创建 **Gradio / Blank、ZeroGPU、Private** Space。
3. 在 **Files → Add file → Upload files** 上传以下 8 个文件到仓库根目录，再提交：

~~~text
README.md
app.py
bootstrap.py
runtime.py
bridge.py
prepare-report.mjs
requirements.txt
packages.txt
~~~

保留程序包 README.md 的配置。上传解压后的文件，不要只上传 ZIP，也不要套一层外层文件夹。

Space 的 App 中，**Run fictional model test** 使用：

~~~json
{"mode":"fixture","fixture":"forty_five_measurements"}
~~~

等待出现 `type: result`，并核对 `result.model_output.execution.device` 为 `cuda`。该测试计算 37 个模型空间，其中 35 个在完整网页展示。测量值和输出不代表真实个人。

## 5. 模型文件与配置

[下载 homeos-runtime.zip（可选本地副本）](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true)。

~~~text
Repository: sustechomeos/homeos-runtime
Revision: 6ac5ee5b5c25e65929c2e53c1c3546bfca378cad
Filename: homeos-runtime.zip
Bytes: 3361751063
SHA256: 337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
~~~

只有改用其他模型仓库时，才配置 `HOMEOS_RUNTIME_REPO`、`HOMEOS_RUNTIME_REVISION`（完整固定提交）和 `HOMEOS_RUNTIME_SHA256`。仅私有模型副本需要只读 `HOMEOS_RUNTIME_READ_TOKEN` 密文变量。模型下载凭据与访客身份、报告解析密钥相互独立。

## 网站维护者

网页使用公开 HF OAuth 元数据（CIMD）及 PKCE。更换网址时更新 `public/oauth-client.json` 和 `public/config.js` 后重新构建。不要把凭据放入前端文件，仅配置你信任其运营者和代码的共享 Space。

使用 Node.js 22，在 reviewer 中运行 `pnpm install --frozen-lockfile`、`pnpm run typecheck`、`pnpm test`、`pnpm run build`。Python 检查：`python -B -m unittest discover -s tests -p 'test_*.py'`。

参考：[Space API 身份与额度](https://huggingface.co/docs/hub/spaces-api-endpoints)、[ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu)、[OAuth](https://huggingface.co/docs/hub/oauth)。
