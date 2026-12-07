# HOMEOS：审稿人自行部署版

本包让审稿人在**自己的 Hugging Face ZeroGPU Space** 运行训练好的 HOMEOS。
模型仓库提供权重；Space 提供运行环境；静态网页提供完整交互界面。
登录网页只提供调用身份，不能让没有 ZeroGPU 硬件资格的 Space 自动获得 GPU。

## 本包状态

已实现完整网页、HF 公共 OAuth + PKCE、个人 Space 连接、真实模型适配及既有报告映射流程。
现有线上 HOMEOS 网站未替换。模型已上传并核验到私有仓库 sustechomeos/homeos-runtime。真实 ZeroGPU、私有 Space 跨域登录和个人额度归属仍待云端验证。
“模型已就绪”仅代表模型加载和身份检查通过；必须运行一次模型测试才能验证实际计算。

## 已发布的模型版本

- 私有仓库：https://huggingface.co/sustechomeos/homeos-runtime
- 固定提交：6ac5ee5b5c25e65929c2e53c1c3546bfca378cad
- 文件：homeos-runtime.zip，3,361,751,063 字节；远端 SHA256 已核对。
- 私有仓库不会向任意访客开放下载。审稿人应通过项目方授权渠道获得归档，在自己的私有模型仓库上传；随后填写自己仓库的 ID 和提交版本。不要把作者的访问令牌交给审稿人。

## 发布者先做

1. 在 HF 创建专用**私有模型仓库**。不要只把模型改名成 model.safetensors；HOMEOS 使用自定义模型、字段定义与冻结评分参数，需提供完整运行归档。
2. 上传现有 homeos-runtime.zip（见 model-repository/README.md）。记录仓库 ID、完整 40 位提交 ID 和 SHA256。不要上传 .env、令牌、个人报告或数据库。
3. 安排合法的模型访问：审稿人把已获授权的归档上传到自己的私有模型仓库，或获得对原仓库的读取权限。每人用自己的最小权限只读 token；不要共享作者 token。权重公开与再分发许可由项目负责人另行决定。
4. 部署包 space/ 内的文件必须位于审稿人 Space 的仓库根目录。发布者可以分发小型 Space ZIP；这个 ZIP 不含权重或密钥。
5. 独立静态网页已发布：https://aphrosa.github.io/homeos-hf-self-deploy/ 。旧网站未替换。
6. 本站使用 HF 官方支持的公共 OAuth 元数据（CIMD）与 PKCE，不需要 client secret。公开元数据地址是站点下的 oauth-client.json；请求范围仅 openid profile read-repos，用于读取个人私有 Space，不申请写入、管理或账单权限。
7. 如果复制网站到其他域名或目录，必须同时修改 public/oauth-client.json 中的 client_id、client_uri、redirect_uris，以及 public/config.js 中的 oauthClientId，再重新构建发布。回调地址必须精确匹配 index.html 的完整网址。
8. 只发布 website/ 的内容，不要上传整个运行包、模型归档或任何密钥。Space 部署包由网页内链接下载。
9. 网页上线不代表真实 ZeroGPU 已通过验证。完成下方云端验收后，再把入口交给审稿人。

无需作者账号自己托管 ZeroGPU；但每位审稿人的账号需要能够创建这种硬件的 Space。
截至 2026-12-07，官方列出的免费个人账号资格包括已验证邮箱、注册超过 30 天及账号状态良好；以创建页面为准。复制 Space 也不会绕过资格要求。

## 审稿人操作

1. 先确认自己的 HF 账号能选择 ZeroGPU。不能选择时不要误选付费 GPU。
2. 获得模型归档及使用授权，创建或选择有读取权限的模型仓库；推荐自己的私有仓库。
3. 创建 Gradio Space，推荐 Private，选 ZeroGPU。将 Space ZIP 解压后的所有文件上传到仓库根目录，保留 README.md 元数据。
4. Space 设置 → Variables and secrets：

| 类型 | 名称 | 内容 |
|---|---|---|
| Variable | HOMEOS_RUNTIME_REPO | 模型仓库 ID，例如 your-name/homeos-runtime |
| Variable | HOMEOS_RUNTIME_REVISION | 含归档的完整 40 位提交 ID |
| Variable | HOMEOS_RUNTIME_SHA256 | 337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44 |
| Secret | HOMEOS_RUNTIME_READ_TOKEN | 你自己创建、仅可读取指定模型仓库的 token |
| Secret，可选 | DEEPSEEK_API_KEY | 你自己的 DeepSeek 密钥，用于报告解析 |

5. 等待构建、下载和模型加载。Space 自带的小界面可运行固定虚构测试；它不是完整 HOMEOS 主页。
6. 打开发布者提供的完整网页，填写 your-name/space-name，点击 HF 登录并查看授权范围，再点击“连接我的 Space”。本版本仅连接登录者个人账号名下的 Space。
7. 先点击“模型测试（不调用 DeepSeek）”：45 项固定虚构测量预处理为 53 个字段，直接测试真实模型，输出 37 个计算空间（展示 35 个）。
8. 如需测试文字、图片、PDF、DOCX 解析，配置自己的 DeepSeek 密钥后，使用“体验虚构示例”或上传虚构 CSV/TXT。这一步会调用 DeepSeek 并可能产生 API 费用。
9. 按需下载结果。离开页面会丢失本页结果；刷新后需重新登录。退出网页不会自动撤销 HF 应用授权，可以在 HF 设置撤销。

## 云端验收（发布前必须完成）

- 在具备资格的账号上成功构建，硬件确实为 ZeroGPU。
- 运行固定测试：执行结果 execution.device 必须为 cuda，记录实际耗时与 GPU；不能用加载健康检查替代。
- 将结果与已验证部署比较，评估 CPU/GPU 数值精度差异，不要求不同硬件浮点逐位相同。
- 在已注册回调的网页测试登录、私有 Space 读取、上传、进度、结果、退出和重新登录。
- 使用真实调用身份检查调用前后的个人 ZeroGPU 额度。代码传入访问者 OAuth token；实际额度归属必须实测。
- 测试额度耗尽、排队和休眠后恢复。免费 ZeroGPU 不等于无排队、无限额或永不休眠。
- 用虚构报告完成 DeepSeek 映射；不适用字段仍不得由换算补回。
- 从目标国内/国外网络分别测试。无法保证所有地区无代理可达。

## 数据边界

应用不设报告数据库或文件历史，推理与报告映射在内存运行。
网页仅在 sessionStorage 保存 Space 地址和短时 OAuth 校验状态；HF 访问令牌在页面内存中，报告和结果不写入浏览器存储。
HF/Gradio 队列及服务商基础设施可能暂存请求、结果或运行日志，DeepSeek 有独立政策；不能宣称全链路零留存或没有第三方处理。
直接模型测试不调用 DeepSeek。报告模式才向 DeepSeek 发送内容。
修改此包、选择其他 Space 或更改平台设置后，应重新评估数据流。

## 本地重建

需要 Node.js 22 和 pnpm；在 reviewer/ 中安装锁定依赖并运行：
```bash
pnpm install --frozen-lockfile
pnpm run typecheck
pnpm run build
pnpm test
```
构建生成 reviewer/dist/ 和 space/prepare-report.mjs。将 dist 内容发布；Python 源码、prepare-report.mjs 及 Space 配置上传至 Space。
先 build 再 test，因为静态资源测试需要构建产物。
Python 边界测试：python -B -m unittest discover -s tests -p 'test_*.py'。
tests/validate_cpu.py 是为随附容器验证环境编写的，不是普通用户启动命令。

官方参考：
- https://huggingface.co/docs/hub/spaces-zerogpu
- https://huggingface.co/docs/hub/oauth
- https://huggingface.co/docs/hub/spaces-api-endpoints
