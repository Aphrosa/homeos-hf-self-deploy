# HOMEOS personal Space interface

[Open HOMEOS](https://aphrosa.github.io/homeos-hf-self-deploy/) · [Deploy to my Hugging Face](https://huggingface.co/spaces/hanyaning/homeos-template?duplicate=true) · [Download Space package](deployment/HOMEOS_HF_Space.zip) · [Download model runtime (3.36 GB)](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true)

This repository provides the static interface and small Space application package.
The large model is hosted on Hugging Face; computation runs in your own ZeroGPU Space.

1. Download the [deployment guide (English + 中文)](deployment/HOMEOS_Deployment_Guide.zip). Extract both files and open README.md in English; its 中文指南 link opens the included Chinese guide. You can also read the [English guide](deployment/README.en.md) or [中文指南](deployment/README.zh-CN.md) online.
2. Select **Deploy to my Hugging Face** on the website. Confirm your account, Space name, Private visibility and ZeroGPU, then duplicate the template. Manual package upload remains available as an alternative.
3. The app automatically downloads the pinned public model; no model-download token or manual model upload is required.
4. Sign in on the website and connect your personal Space.

The model download link is for an optional local copy. The small Space ZIP does not contain the weights or API keys.
Local tests have passed; true ZeroGPU execution, private-Space browser access and caller quota attribution still need cloud verification.

## 中文

[下载 Space 程序包](deployment/HOMEOS_HF_Space.zip) · [下载部署指南（中英文）](deployment/HOMEOS_Deployment_Guide.zip) · [下载模型包（3.36 GB）](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true)

指南包同时包含中英文文件。解压后打开英文 README.md，点击其中的“中文指南”链接即可查看随包附带的中文版。

点击网页上的“部署到我的 Hugging Face”，确认自己的账号、空间名称、Private 和 ZeroGPU 后复制模板。程序会自动安装并下载公开模型，无需手动上传；仍保留部署包下载作为备用方式。
模型 ZIP 链接用于保存本地副本。网页登录本身不会创建 Space 或授予 ZeroGPU 托管资格。

Research demonstration only. Prefer fictional inputs and read the data-handling guide before submitting reports.
