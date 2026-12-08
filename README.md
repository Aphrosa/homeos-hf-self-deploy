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

## 4. Model access

Model weights are held in a private repository and loaded by the shared HOMEOS service on the server. Website visitors receive analysis results, not the weight files or the server's model-download credential.

The public Space application code does not include the weights or grant access to them. Duplicating that code alone will not create a working copy of the private model. Independent deployment requires separate authorization from the model owner.

## For service maintainers

The shared Space uses the `HOMEOS_RUNTIME_READ_TOKEN` Secret for model loading. Use a fine-grained token restricted to read access on `sustechomeos/homeos-runtime`. Never place it in a normal Variable, the website, source code or user requests. It is separate from visitor HF identity and from each visitor's DeepSeek API key.

The model checkpoint is unchanged. The service validates its pinned archive and member checksums before loading. No public weight-download endpoint is provided by the application.

For an explicitly authorized independent deployment, an approved model source and server-side read credential are required. Do not distribute model access tokens to ordinary visitors.

The site uses public HF OAuth metadata (CIMD) and PKCE. When moving the website, update `public/oauth-client.json` and `public/config.js`, then rebuild. Never put credentials in frontend files.

References: [Space API authentication and quota](https://huggingface.co/docs/hub/spaces-api-endpoints), [repository privacy](https://huggingface.co/docs/hub/repositories-settings#repository-visibility), [restricted tokens](https://huggingface.co/docs/hub/security-tokens).
