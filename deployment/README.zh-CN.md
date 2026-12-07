# HOMEOS：在自己的 Hugging Face Space 中运行

[打开 HOMEOS 网页](https://aphrosa.github.io/homeos-hf-self-deploy/) · [下载 Space 部署包](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/HOMEOS_HF_Space.zip) · [English](README.en.md)

本指南面向首次部署的审稿人。完成一次部署后，日常使用只需登录 HOMEOS 网页并连接自己的 Space。

**先阅读当前状态：** 模型仓库、网页发布、网页 HF 登录和本地 CPU 对照测试已通过验证。真实 ZeroGPU 构建与推理、私有 Space 的浏览器连接及个人额度归属仍待有资格的账号实测。本指南是待完成云端验收的部署教程，不能作为“所有账号都能立即运行”的保证。

## 0. 开始前需要准备什么

- 自己的 HF 账号，能在创建 Space 时选择 **ZeroGPU**。截至 2026-12-07，官方免费个人托管要求邮箱已验证、注册超过 30 天且账号状态良好；以账号实际硬件选项为准。不能选择时先停在这里。
- 研究团队授权提供的完整模型归档 `homeos-runtime.zip`，约 3.36 GB。
- 本指南上方的小型 Space 部署包。
- 能连接 GitHub、Hugging Face 及其模型下载服务的网络。

**目前的模型仓库是私有的。仅有网站链接或一个 HF 账号，不能自动获得权重。** 尚未拿到模型归档时，请向提供本演示的研究团队申请授权副本；本指南不提供公开权重下载链接，也不要求作者提供账户令牌。

网页负责输入与展示，模型仓库负责保存运行文件，你自己的 Space 负责计算。登录网页不会自动创建 Space。

## 1. 准备你自己的模型仓库

本指南统一使用以下示例，`your-hf-name` 必须替换为你的真实用户名：

| 用途 | 示例 |
|---|---|
| 保存权重的模型仓库 | `your-hf-name/homeos-runtime` |
| 执行计算的 Space | `your-hf-name/homeos` |
| 网页的 Your Space ID | `your-hf-name/homeos` |

1. 获得授权归档后，核对文件名、大小和 SHA256。**模型归档保持 ZIP，不要解压后零散上传。**
2. 打开 [创建模型仓库](https://huggingface.co/new)，Owner 选自己的账号，名称填 `homeos-runtime`，可见性选 **Private**。
3. 在模型仓库的文件页面，通过上传入口将 `homeos-runtime.zip` 放在根目录，提交并等待完成。
4. 打开这次上传的提交详情，复制完整的 **40 位提交 ID**，后面配置要用。不要填写 `main` 或页面缩写的提交编号。
5. 保留你的“模型仓库 ID”和“提交 ID”。

授权归档的校验信息：

```text
文件名：homeos-runtime.zip
字节数：3361751063
SHA256：337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
```

可选的本地校验命令，在归档所在文件夹运行：

```powershell
# Windows PowerShell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\homeos-runtime.zip).Hash
```

```bash
# Linux
sha256sum homeos-runtime.zip
# macOS
shasum -a 256 homeos-runtime.zip
```

**仅对于作者账号 sustechomeos：** 已有私有模型仓库 `sustechomeos/homeos-runtime`，固定提交为 `6ac5ee5b5c25e65929c2e53c1c3546bfca378cad`，可以直接复用。普通审稿人的独立副本使用自己的仓库和提交 ID，不能直接照抄作者配置。

## 2. 创建模型下载用的只读令牌

1. 打开 HF 的 [Access Tokens 设置](https://huggingface.co/settings/tokens)。
2. 创建专用 **fine-grained** 令牌，例如命名为 `homeos-model-download`。
3. 将仓库范围限制到刚才自己的 `homeos-runtime`，只授予读取内容的权限。
4. 复制生成的值，稍后填入 Space 的 Secret。不要将它写进代码、README、网页输入框或聊天。

这个令牌只用于 Space 下载私有模型。网页的 HF 登录是另一个流程，不需要你把这个令牌填到网页里。

## 3. 创建计算 Space

打开 [创建 Space](https://huggingface.co/new-space)，按下面填写：

| 项目 | 填写或选择 |
|---|---|
| Owner | 自己的 HF 账号 |
| Space name | `homeos` |
| SDK | `Gradio` |
| Hardware | `ZeroGPU` |
| Visibility | `Private` |

不要为了绕过资格限制而改选付费 GPU。此包的公开推理入口要求 CUDA，没有启用 CPU 回退。

创建后，你的 Space 地址应类似：

```text
https://huggingface.co/spaces/your-hf-name/homeos
```

## 4. 配置 Variables 和 Secrets

在新 Space 的 **Settings → Variables and secrets** 中逐项添加。名称必须完整一致。

| 类型 | 名称 | 应填内容 |
|---|---|---|
| Variable | `HOMEOS_RUNTIME_REPO` | 你的模型仓库 ID，例如 `your-hf-name/homeos-runtime` |
| Variable | `HOMEOS_RUNTIME_REVISION` | 步骤 1 复制的完整 40 位提交 ID |
| Variable | `HOMEOS_RUNTIME_SHA256` | 下方完整 SHA256 |
| Secret | `HOMEOS_RUNTIME_READ_TOKEN` | 步骤 2 创建的只读令牌 |
| Secret，可选 | `DEEPSEEK_API_KEY` | 你自己的 DeepSeek API 密钥，报告解析时才需要 |

SHA256 的 Value 只填写下面这一行，不加引号：

```text
337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
```

**首次测试可以不配置 DeepSeek。** 后面的固定虚构指标模型测试不调用 DeepSeek；“体验虚构示例”和报告解析需要自己的 API 密钥，并可能产生 API 费用。

## 5. 上传 Space 运行程序

1. 下载并**解压** `HOMEOS_HF_Space.zip`。
2. 在 Space 的文件页面使用上传入口，将解压后的文件直接放到仓库根目录。
3. 保留部署包的 `README.md` 元数据；如果创建时生成了占位文件，用部署包中的对应文件替换。
4. 提交后等待构建与模型加载。运行文件列表应包含：

```text
README.md
app.py
bootstrap.py
runtime.py
bridge.py
prepare-report.mjs
requirements.txt
packages.txt
```

不要只上传 Space ZIP，也不要把这些文件再套在一个同名文件夹内。这里上传的只有运行程序；模型权重由程序从步骤 1 的私有模型仓库下载。

首次下载较大模型会需要时间。若失败，打开 Space 的构建日志或运行日志，按下方排错表处理；不要反复重复创建 Space。

## 6. 先确认模型真正算过一次

1. Space 显示运行后，打开其 App 页面。
2. 测试框中保留默认请求：

```json
{"mode":"fixture","fixture":"forty_five_measurements"}
```

3. 点击 **Run fictional model test**。
4. 等待 JSON 最终出现 `type: "result"`，并检查 `result.model_output.execution.device` 为 `"cuda"`。只显示进度或模型加载正常，不算实际推理成功。
5. 该测试使用 45 项固定虚构测量，准备为 53 个模型字段，运行训练好的模型；计算 37 个空间，完整网页展示 35 个。它不调用 DeepSeek，也不代表真实个人或临床验证。

如果这一步不能成功，先保留错误状态并排查 Space，不要把失败归因于 GitHub 网页。

## 7. 回到完整 HOMEOS 网页

1. 打开 [HOMEOS 网页](https://aphrosa.github.io/homeos-hf-self-deploy/)。
2. 点击 **Sign in with Hugging Face**，使用创建 Space 的同一个个人账号。查看个人资料与仓库读取授权后确认。
3. 返回后应显示 **Signed in as 你的用户名**。
4. 在 **Your Space ID** 填写 `your-hf-name/homeos`，然后点 **Connect my Space**。这里是“用户名/计算 Space 名称”，不是邮箱、模型仓库 ID 或令牌。
5. 连接成功后，先用 **模型测试（不调用 DeepSeek）/ Run model check (no DeepSeek)** 检查网页调用与结果展示。
6. 需要测试报告解析时，再配置自己的 DeepSeek Secret，使用“体验虚构示例”或上传虚构 CSV/TXT。
7. 需要保留结果时在本页下载。刷新后需重新登录并连接；离开页面会丢失本页输入和结果。

本版本只连接登录者个人账号名下的 Space。更换 HF 账号时，先退出网页，再到 HF 退出或切换账号，最后重新登录网页。

## 常见问题

| 现象 | 优先检查 |
|---|---|
| 无法选择 ZeroGPU | 账号托管资格与创建页面的硬件选项；网页登录不能替代资格 |
| 模型下载 401、403 或 404 | 私有模型是否属于自己或已获授权；令牌读取范围、仓库 ID、提交 ID、根目录文件名 |
| 提示配置缺失 | 四个必填变量/Secret 是否齐全，名称是否准确；不要把 Secret 当成普通 Variable |
| 校验失败 | 模型归档是否完整且与给定 SHA256 相符；不要绕过校验 |
| 构建找不到 app.py 或依赖 | 是否上传了解压后的全部 Space 文件，是否位于根目录，README 元数据是否保留 |
| Signed in 成功但无法连接 | Space ID 是否为当前账号所有；先确认 Space 的固定测试可以运行 |
| CUDA、额度或排队错误 | 硬件确实为 ZeroGPU；查看平台额度、队列及运行状态 |
| 报告解析不可用，但固定测试成功 | 添加自己的 DEEPSEEK_API_KEY Secret，并检查 API 服务状态与余额 |
| 登录后刷新又要求登录 | 本网页不持久保存访问令牌，刷新后重新登录是预期行为 |

报错反馈可以包含：失败步骤、已脱敏错误文字、Space 状态和发生时间。不要发送访问令牌、DeepSeek 密钥、个人报告或未经检查的完整日志。

## 验证范围与数据处理

已验证：私有模型上传及 SHA256、静态网页发布、用户截图确认的 HF 登录、TypeScript 检查、45 项 JS 测试、4 项 Python 边界测试，以及真实 CPU 适配器对照。Gradio 接口本地测试使用了 SDK 替身，不等于 HF 云端构建通过。

仍待实测：具备资格账号上的真实 ZeroGPU 构建和 CUDA 推理、私有 Space 浏览器调用、调用者额度归属、队列与休眠后的恢复，以及目标国内/国外网络连接。获得一次结果也不代表无限额度或永不休眠。

应用不设报告数据库或文件历史，映射与推理在内存中运行。浏览器只在 sessionStorage 保存 Space 地址和短时登录校验状态，访问令牌保存在页面内存。HF/Gradio 和其他服务商可能有请求暂存或运行日志；报告解析会将内容发送给 DeepSeek，不能宣称全链路零留存。评估优先使用虚构数据。

## 供网站维护者参考

审稿人无需创建 OAuth 应用，也无需修改 GitHub 仓库。本站使用 HF 公共 OAuth 元数据（CIMD）与 PKCE。若另行复制网站到其他网址，维护者需同步修改 public/oauth-client.json 的 client_id、client_uri、redirect_uris，以及 public/config.js 的 oauthClientId，重新构建发布。不要把密钥写入前端文件。

源码包的本地重建需要 Node.js 22 与锁定的 pnpm 依赖，在 reviewer/ 中运行：

```bash
pnpm install --frozen-lockfile
pnpm run typecheck
pnpm run build
pnpm test
```

Python 边界测试：`python -B -m unittest discover -s tests -p 'test_*.py'`。CPU 验证脚本面向随附的隔离容器环境。

官方参考：[ZeroGPU 资格与运行方式](https://huggingface.co/docs/hub/spaces-zerogpu)、[Space 配置及 Secrets](https://huggingface.co/docs/hub/spaces-overview)、[令牌权限](https://huggingface.co/docs/hub/security-tokens)、[仓库上传](https://huggingface.co/docs/hub/repositories-getting-started)、[网页 OAuth](https://huggingface.co/docs/hub/oauth)。
