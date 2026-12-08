# HOMEOS：在自己的 Hugging Face Space 中运行

[HOMEOS 网页](https://aphrosa.github.io/homeos-hf-self-deploy/) · [部署到我的 Hugging Face](https://huggingface.co/spaces/hanyaning/homeos-template?duplicate=true) · [下载 Space 程序包](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/HOMEOS_HF_Space.zip) · [下载模型包（3.36 GB）](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true) · [English](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/README.en.md)

完成一次部署后，登录 HOMEOS 网页并连接自己的 Space 即可使用。

**验证范围：** 公开模板已在 ZeroGPU 完成构建，并使用真实 HOMEOS 模型和 45 项虚构指标通过推理测试。模型文件校验、网页发布及 HF 登录也已验证。部署后请测试自己的 Space；额度归属与各地网络访问需分别验证。

## 1. 从模板部署到自己的账号

点击 HOMEOS 网页上的 **部署到我的 Hugging Face**，或打开
[HOMEOS 模板的复制页面](https://huggingface.co/spaces/hanyaning/homeos-template?duplicate=true)。

登录自己的 Hugging Face 账号，在 **Duplicate Space** 页面确认：

| 项目 | 选择 |
|---|---|
| Owner | 自己的 HF 账号 |
| Space name | homeos，或自己选择的名称 |
| Visibility | Private |
| Hardware | ZeroGPU |

确认后点击 **Duplicate Space**。平台会复制运行程序并自动构建，**无需下载、解压或上传文件**。
账号仍需具备 ZeroGPU 托管资格，复制模板不会改变账号资格。

例如账号 sustech 创建的计算 Space 是 **sustech/homeos**，这就是网页的 Your Space ID。

## 2. 等待模型自动下载与启动

打开新空间的 **App**，等待构建和首次启动完成。程序自动从公开模型仓库下载固定版本的
`homeos-runtime.zip`，校验文件后加载模型。首次下载约 3.36 GB，需要一些时间。
可以在 **Logs** 查看构建和运行进度。

**不用另建模型仓库、上传权重或配置模型下载令牌。** 模型仓库提供文件，你自己的 Space 负责计算。
模板中的密钥不会随复制转移；报告解析使用你自己设置的 DeepSeek 密钥。

## 3. 手动部署（备用方式）

如果选择手动上传，可在网页展开 **手动部署与模型下载**：

1. 下载并解压 HOMEOS_HF_Space.zip。
2. 创建 **Gradio / Blank、ZeroGPU、Private** Space。
3. 在 **Files → Add file / Upload files** 将下面的 8 个文件上传到根目录，然后提交：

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

保留包内 README.md 的配置，不要只上传 ZIP 或多套一层文件夹。模型仍会自动下载。
网页上的模型 ZIP 下载链接仅供需要本地副本时使用。

## 4. 先测试真实模型，再配置报告解析

默认模型测试无需添加 Variables 或 Secrets。

Space 运行后，在 App 页保留以下请求，点击 **Run fictional model test**：

~~~json
{"mode":"fixture","fixture":"forty_five_measurements"}
~~~

最终应返回 type 为 result，且 result.model_output.execution.device 为 cuda。
只看到模型加载正常或进度信息不算真实推理成功。
固定测试使用 45 项虚构指标，计算 37 个空间，完整网页展示 35 个。
它不调用 DeepSeek，测量和结果不代表真实个人。

如需报告解析，在 **Settings → Variables and secrets → New secret** 中添加自己的 **DEEPSEEK_API_KEY**。
不要放在普通 Variable、代码、网页输入框或聊天中。
“体验虚构示例”和报告解析需要此密钥，并可能产生 API 费用；固定模型检查不需要。

## 5. 连接完整 HOMEOS 网页

1. 打开 [HOMEOS 网页](https://aphrosa.github.io/homeos-hf-self-deploy/)。
2. 点击 Sign in with Hugging Face，使用拥有该 Space 的同一个个人账号，检查授权后确认。
3. 在 Your Space ID 输入自己的计算 Space，例如 sustech/homeos。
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

## 数据处理和验证边界

应用不设报告数据库或文件历史，映射与推理在内存中运行。浏览器 sessionStorage 只保存 Space 地址与短时登录校验状态，
访问令牌保存在页面内存。HF/Gradio 等服务商可能有请求暂存和运行日志；报告解析会发送内容给 DeepSeek。
不能宣称全链路零留存，评估请优先使用虚构数据。

公开模板已于 2026-12-08 通过真实 ZeroGPU 虚构数据推理测试。这项测试不等于验证了私有 Space 的浏览器访问、额度归属、队列恢复及所有国内外网络。
一次成功不代表无限额度或永不休眠。

## 网站维护者

审稿人无需创建 OAuth 应用或修改 GitHub。本站采用 HF 公共 OAuth 元数据 CIMD 与 PKCE。
复制到其他网址时，要同步 public/oauth-client.json 的 client_id、client_uri、redirect_uris，
以及 public/config.js 的 oauthClientId，再重新构建；前端不得保存密钥。

源码包使用 Node.js 22。在 reviewer 目录运行 pnpm install --frozen-lockfile、
pnpm run typecheck、pnpm run build、pnpm test。
Python 边界测试：python -B -m unittest discover -s tests -p 'test_*.py'。

参考：[ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu)、[Space 配置](https://huggingface.co/docs/hub/spaces-overview)、[令牌权限](https://huggingface.co/docs/hub/security-tokens)、[OAuth](https://huggingface.co/docs/hub/oauth)。
