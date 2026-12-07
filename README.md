# HOMEOS personal Space interface

[Open the website](https://aphrosa.github.io/homeos-hf-self-deploy/)

This repository hosts the static HOMEOS interface and a small deployment package.
The model runs in the visitor's own Hugging Face ZeroGPU Space; GitHub Pages does not run inference.

1. Obtain authorized access to the HOMEOS runtime archive.
2. Follow the [English deployment guide](deployment/README.en.md) or [中文部署指南](deployment/README.zh-CN.md).
3. Deploy the [Space package](deployment/HOMEOS_HF_Space.zip) under an eligible HF account.
4. Sign in on the website and connect your personal Space.

The package contains no trained weights or API keys. Model weights are distributed separately under project authorization.
Local model tests have passed; real ZeroGPU execution, private Space access and quota attribution still require verification on an eligible account.

Research demonstration only. Use fictional or de-identified inputs and read the data-handling information before submission.

## 中文

本仓库提供完整网页和小型 Space 部署包。每位使用者在自己的 Hugging Face Space 运行模型；登录网页本身不会自动获得 ZeroGPU 托管资格。
模型仓库与网页已分别发布，权重保持私有。原有 HOMEOS 网站不受影响。
