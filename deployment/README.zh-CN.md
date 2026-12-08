# HOMEOS：在自己的 Hugging Face Space 中运行

[HOMEOS 网页](https://aphrosa.github.io/homeos-hf-self-deploy/) · [下载 Space 程序包](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/HOMEOS_HF_Space.zip) · [下载模型包（3.36 GB）](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true) · [English](README.en.md)

本指南面向首次部署的审稿人。完成一次部署后，登录 HOMEOS 网页并连接自己的 Space 即可使用。

**验证范围：** 模型上传和 SHA256、网页发布、网页 HF 登录及本地 CPU 对照测试已验证。真实 ZeroGPU 构建与推理、私有 Space 浏览器连接、调用者额度归属仍待具备资格的账号实测。模型下载成功不代表已验证云端推理。

## 1. 两个下载包分别做什么

| 文件 | 用途 | 操作 |
|---|---|---|
| HOMEOS_HF_Space.zip | Space 运行程序 | 下载、解压，上传其中 8 个文件 |
| homeos-runtime.zip，约 3.36 GB | 训练好的模型、配套运行文件和固定评分参数 | 程序会自动下载；手动下载仅用于保存本地副本 |

两个下载入口位于网页同一区域。模型由 Hugging Face 托管，小型程序包和网页由 GitHub 托管。
**默认部署不需要你创建模型仓库、手动上传模型或填写模型下载令牌。**
模型仓库保存文件，你自己的 Space 负责计算，网页登录不会自动创建 Space。

需要自己的 HF 账号，在创建 Space 时能够选择 ZeroGPU，并能连接 GitHub、HF 及模型下载服务。
截至 2026-12-07，官方免费个人托管要求邮箱已验证、账号注册超过 30 天且状态良好；以账号实际硬件选项为准。
不能选择 ZeroGPU 时，先确认托管资格，不要改选付费 GPU。本包要求 CUDA，未启用 CPU 推理回退。

## 2. 创建计算 Space

打开 [创建 Space](https://huggingface.co/new-space)：

| 项目 | 选择 |
|---|---|
| Owner | 自己的 HF 账号 |
| Space name | homeos |
| SDK / Template | Gradio / Blank |
| Hardware | ZeroGPU |
| Visibility | Private |

例如账号 hanyaning 创建的计算 Space 是 **hanyaning/homeos**，这就是网页的 Your Space ID。
不要填写邮箱或模型仓库 sustechomeos/homeos-runtime。

## 3. 上传程序并等待模型加载

1. 下载并解压最新版 HOMEOS_HF_Space.zip。
2. 在自己的 Space 顶部点击 **Files → Add file / Upload files**。
3. 将以下 8 个文件直接上传到根目录，保留部署包的 README.md 元数据，然后提交：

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

不要仅上传 ZIP，也不要在这些文件外再套一个文件夹。**不用上传 3.36 GB 的模型包。**
程序启动时会自动下载公开模型的固定版本，校验 SHA256 和内部文件，随后加载。
首次下载较大文件需要时间；错误详情查看 Space 的构建或运行日志。

**已上传旧版的用户：** 重新下载新版程序包并替换全部 8 个文件。
如果设置过 HOMEOS_RUNTIME_REPO、HOMEOS_RUNTIME_REVISION、HOMEOS_RUNTIME_SHA256 或 HOMEOS_RUNTIME_READ_TOKEN，
删除这些旧覆盖项即可采用默认公开模型；保留你自己的 DEEPSEEK_API_KEY。

## 4. 先测试真实模型，再配置报告解析

默认模型测试无需添加 Variables 或 Secrets。

Space 运行后，在 App 页保留以下请求，点击 **Run fictional model test**：

~~~json
{"mode":"fixture","fixture":"forty_five_measurements"}
~~~

最终应返回 type 为 result，且 result.model_output.execution.device 为 cuda。
只看到模型加载正常或进度信息不算真实推理成功。
固定测试使用 45 项虚构指标，准备为 53 个模型字段，计算 37 个空间，完整网页展示 35 个。
它不调用 DeepSeek，测量和结果不代表真实个人。

如需报告解析，在 **Settings → Variables and secrets → New secret** 中添加自己的 **DEEPSEEK_API_KEY**。
不要放在普通 Variable、代码、网页输入框或聊天中。
“体验虚构示例”和报告解析需要此密钥，并可能产生 API 费用；固定模型检查不需要。

## 5. 连接完整 HOMEOS 网页

1. 打开 [HOMEOS 网页](https://aphrosa.github.io/homeos-hf-self-deploy/)。
2. 点击 Sign in with Hugging Face，使用拥有该 Space 的同一个个人账号，检查授权后确认。
3. 在 Your Space ID 输入自己的计算 Space，例如 hanyaning/homeos。
4. 点击 Connect my Space，先用 **模型测试（不调用 DeepSeek）** 检查结果展示。
5. 需要测试解析时，再使用虚构报告或虚构 CSV/TXT。
6. 需要保留结果时从页面下载。刷新后需要重新登录和连接，离开会丢失本页输入和结果。

本版本只连接当前个人账号名下的 Space。更换账号时，先退出网页，再到 HF 切换账号后重新登录。

## 6. 模型文件与高级配置

[直接下载 homeos-runtime.zip](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true)。默认配置已写入程序，无需复制：

~~~text
仓库：sustechomeos/homeos-runtime
固定提交：6ac5ee5b5c25e65929c2e53c1c3546bfca378cad
文件名：homeos-runtime.zip
字节数：3361751063
SHA256：337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
~~~

手动下载后，可用 PowerShell 的 Get-FileHash -Algorithm SHA256 .\homeos-runtime.zip，
或 Linux 的 sha256sum homeos-runtime.zip 核对。

只有希望使用自己的模型仓库副本时，才将原样 ZIP 上传到自己的模型仓库根目录，并在 Space 添加：
- Variable HOMEOS_RUNTIME_REPO：自己的模型仓库 ID。
- Variable HOMEOS_RUNTIME_REVISION：上传提交的完整 40 位 ID，不能写 main。
- Variable HOMEOS_RUNTIME_SHA256：上述完整 SHA256。
- 私有副本才需要 Secret HOMEOS_RUNTIME_READ_TOKEN：限定到该仓库的只读令牌。

下载令牌与网页登录是不同流程。默认公开下载不使用本机缓存的 HF 令牌。

## 常见问题

| 现象 | 检查 |
|---|---|
| 构建提示 spaces 版本冲突 | 使用新版 requirements.txt；不要添加 spaces==0.53.0，平台会提供兼容版本 |
| 模型下载 401 / 403 / 404 | 网络、仓库版本和旧覆盖项；默认公开下载无需令牌。私有副本再检查读取权限 |
| 配置缺失 | 确认上传了新版 bootstrap.py；删除不完整的 HOMEOS_RUNTIME_* 覆盖项 |
| 校验失败 | 文件与指定 SHA256 是否一致，不要绕过校验 |
| 找不到 app.py 或依赖 | 8 个解压后的文件是否均在 Space 根目录 |
| 登录成功但不能连接 | Space ID 是否属于当前账号，先检查 Space 内固定测试 |
| CUDA / 额度 / 排队错误 | ZeroGPU 硬件、账户额度、运行状态及队列 |
| 固定测试成功但解析不可用 | 自己的 DeepSeek Secret、API 服务状态和余额 |

反馈可包含失败步骤、脱敏错误文字、状态和时间。不要发送令牌、密钥、个人报告或未经检查的完整日志。

## 数据处理和验证边界

应用不设报告数据库或文件历史，映射与推理在内存中运行。浏览器 sessionStorage 只保存 Space 地址与短时登录校验状态，
访问令牌保存在页面内存。HF/Gradio 等服务商可能有请求暂存和运行日志；报告解析会发送内容给 DeepSeek。
不能宣称全链路零留存，评估请优先使用虚构数据。

真实 ZeroGPU、私有 Space 浏览器调用、额度归属、队列恢复及目标国内外网络仍需实测。
一次成功不代表无限额度或永不休眠。本地 Gradio 接口测试使用 SDK 替身，不等于云端构建通过。

## 网站维护者

审稿人无需创建 OAuth 应用或修改 GitHub。本站采用 HF 公共 OAuth 元数据 CIMD 与 PKCE。
复制到其他网址时，要同步 public/oauth-client.json 的 client_id、client_uri、redirect_uris，
以及 public/config.js 的 oauthClientId，再重新构建；前端不得保存密钥。

源码包使用 Node.js 22。在 reviewer 目录运行 pnpm install --frozen-lockfile、
pnpm run typecheck、pnpm run build、pnpm test。
Python 边界测试：python -B -m unittest discover -s tests -p 'test_*.py'。

参考：[ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu)、[Space 配置](https://huggingface.co/docs/hub/spaces-overview)、[令牌权限](https://huggingface.co/docs/hub/security-tokens)、[OAuth](https://huggingface.co/docs/hub/oauth)。
