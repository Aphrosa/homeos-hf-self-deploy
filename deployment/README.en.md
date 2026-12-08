# 稳康·HOMEOS — connection and deployment guide

[Open HOMEOS](https://aphrosa.github.io/homeos-hf-self-deploy/) · [中文指南](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/README.zh-CN.md)

## 1. Connect to the shared model

The website presets `hanyaning/homeos-template`. No deployment, application download or weight download is needed for shared use.

1. Select **Sign in with Hugging Face** and review the authorization. After returning, the website connects automatically.
2. Alternatively, expand **Or use a personal HF Token**, enter a dedicated token with the minimum required read access, and select **Connect with Token**. Create tokens in [HF settings](https://huggingface.co/settings/tokens).
3. Wait for the model-ready status. Authenticated API requests use the caller's HF GPU quota and queue priority. This is a shared service, not a private computing environment.
4. Select **Run model check (no DeepSeek)**. This runs 45 fictional measurements through the trained HOMEOS model without a DeepSeek key or call.

ZeroGPU allocation, queues, startup delays and quotas still apply. A model-ready health check is not proof that an inference has finished.

## 2. Enter your own DeepSeek API Key

Enter your key in the website's separate **Your DeepSeek API Key** field. You can create or manage it on the [DeepSeek platform](https://platform.deepseek.com/api_keys).

The key is required for **Try a synthetic example** and report analysis. Charges use your own DeepSeek balance. The shared service does not use the operator's key, and this version does not read a shared `DEEPSEEK_API_KEY` Space secret.

The key stays in current-page memory and is sent over HTTPS to the selected Space only when report analysis starts. The request's parser process uses it with the official DeepSeek API. HOMEOS does not save it to browser storage, Space settings, files or result downloads. Gradio queues and providers may temporarily retain requests according to their policies; this is not an end-to-end zero-retention guarantee.

Do not enter credentials in the report box or send them in chat. **Clear DeepSeek key** clears that field; **Sign out & clear keys** clears both credentials. Refreshing or leaving the page requires reconnecting and entering the key again.

## 3. Analyse fictional reports first

- **Try a synthetic example**: sends the supplied fictional report through DeepSeek extraction and HOMEOS inference.
- **Run model check (no DeepSeek)**: runs fixed fictional numerical inputs directly through HOMEOS.
- CSV/TXT downloads are fictional examples; downloading alone does not call either model.

Submit one person's measurements at a time, including names of measurements, values, units and relevant conditions. Remove identifying information and filenames yourself. Supported inputs: text, images, PDF, DOCX, TXT and CSV; up to 6 files, 3 MiB in total and 12 PDF pages.

Check the input mapping against the source. Missing and inapplicable fields remain excluded. Download any results you want to keep before leaving. This is a research demonstration, not a clinical diagnosis.

Each Space runs one analysis at a time and allows 12 report requests per process per hour shared across visitors. Your own API key does not remove these capacity limits.

## 4. Optional: deploy your own Space

Expand **Optional: deploy your own Space and download files** and select **Deploy to my Hugging Face**. In the duplication form, choose your own account, a Space name, **Private** visibility and **ZeroGPU** hardware, then select **Duplicate Space**. Your account must be eligible to host ZeroGPU.

Hugging Face copies the program and builds the app. Startup automatically downloads the pinned public model archive (approximately 3.36 GB), verifies it and loads the weights. No model-download token or manual weight upload is required. Use **Logs** to check progress.

For example, the account sustech creates a computing Space named **sustech/homeos**. This is the website's Your Space ID.

After startup, return to HOMEOS, sign in with the account owning the Space, enter its ID (for example **sustech/homeos**) and select **Connect model**. Enter your DeepSeek key in the website's dedicated field. The website accepts the preset trusted shared Space or a Space belonging to the signed-in personal account.

For manual deployment:

1. Download and unzip HOMEOS_HF_Space.zip from the website's deployment section.
2. Create a **Gradio / Blank, ZeroGPU, Private** Space.
3. Under **Files → Add file → Upload files**, upload all eight files at the repository root and commit:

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

Keep the package's README.md configuration. Upload the extracted files, not only the ZIP or an outer folder.

In the Space App, **Run fictional model test** uses:

~~~json
{"mode":"fixture","fixture":"forty_five_measurements"}
~~~

Wait for `type: result` and confirm `result.model_output.execution.device` is `cuda`. The test computes 37 model spaces, of which 35 appear in the full website. Measurements and outputs do not describe a real person.

## 5. Model files and configuration

[Download homeos-runtime.zip (optional local copy)](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true).

~~~text
Repository: sustechomeos/homeos-runtime
Revision: 6ac5ee5b5c25e65929c2e53c1c3546bfca378cad
Filename: homeos-runtime.zip
Bytes: 3361751063
SHA256: 337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
~~~

For a different model repository, configure `HOMEOS_RUNTIME_REPO`, `HOMEOS_RUNTIME_REVISION` (full fixed commit) and `HOMEOS_RUNTIME_SHA256`. For private copies only, use a restricted read-only `HOMEOS_RUNTIME_READ_TOKEN` Secret. This download credential is separate from visitor identity and report-parsing credentials.

## Website maintainers

The site uses public HF OAuth metadata (CIMD) and PKCE. When moving the website, update `public/oauth-client.json` and `public/config.js`, then rebuild. Never put credentials in frontend files. Only configure a shared Space whose operator and code you trust.

Rebuild under Node.js 22: in reviewer, run `pnpm install --frozen-lockfile`, `pnpm run typecheck`, `pnpm test` and `pnpm run build`. Python checks: `python -B -m unittest discover -s tests -p 'test_*.py'`.

References: [Space API authentication and quota](https://huggingface.co/docs/hub/spaces-api-endpoints), [ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu), [OAuth](https://huggingface.co/docs/hub/oauth).
