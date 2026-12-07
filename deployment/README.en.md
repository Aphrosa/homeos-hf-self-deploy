# HOMEOS: deploy in your own Hugging Face Space

[Open HOMEOS](https://aphrosa.github.io/homeos-hf-self-deploy/) · [Download the Space package](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/HOMEOS_HF_Space.zip) · [中文](README.zh-CN.md)

This guide is for reviewers deploying HOMEOS for the first time. After setup, return to the website, sign in and connect your Space.

**Validation status:** model upload, static hosting, website HF sign-in and local CPU comparison have been verified. A real ZeroGPU build/run, browser access to a private Space and caller quota attribution still require testing with an eligible account. This is a deployment guide awaiting cloud acceptance, not a guarantee that every account can run it immediately.

## 0. Before starting

You need:

- Your own HF account with **ZeroGPU** available when creating a Space. As checked on 2026-12-07, free personal hosting requires verified email, an account older than 30 days and good standing. Check the actual hardware selector. Stop if ZeroGPU is unavailable.
- An authorized copy of the complete `homeos-runtime.zip` archive, approximately 3.36 GB.
- The small Space package linked above.
- Network access to GitHub, Hugging Face and its model download services.

**The author's model repository is currently private. A website link or an HF account alone does not grant access to the weights.** If you do not have the archive, request an authorized copy from the research team providing this demonstration. This guide does not provide a public weight download or require the author's account token.

The website displays inputs/results, the model repository stores runtime assets, and your Space performs computation. Signing into the website does not create a Space.

## 1. Prepare your model repository

Replace `your-hf-name` throughout this guide with your actual HF username.

| Purpose | Example |
|---|---|
| Model repository holding the archive | `your-hf-name/homeos-runtime` |
| Space performing computation | `your-hf-name/homeos` |
| Website's Your Space ID | `your-hf-name/homeos` |

1. Obtain the authorized archive and check its name, size and SHA256. **Keep the model archive zipped.**
2. Open [Create a model repository](https://huggingface.co/new). Select your own account as Owner, name it `homeos-runtime`, and select **Private**.
3. Use the repository file upload interface to upload `homeos-runtime.zip` at the repository root. Commit the upload and wait for completion.
4. Open the upload commit's details and copy its full **40-character commit ID**. Do not use `main` or the shortened identifier.
5. Keep your model repository ID and this commit ID for the settings below.

Expected authorized archive:

```text
Filename: homeos-runtime.zip
Bytes: 3361751063
SHA256: 337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
```

Optional local checksum commands, run from the directory containing the archive:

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

**For the author account sustechomeos only:** the existing private repository is `sustechomeos/homeos-runtime`, revision `6ac5ee5b5c25e65929c2e53c1c3546bfca378cad`. Reviewers using their own copy must use their own repository ID and upload commit, not the author's values.

## 2. Create a restricted download token

1. Open HF [Access Tokens](https://huggingface.co/settings/tokens).
2. Create a dedicated **fine-grained** token, for example named `homeos-model-download`.
3. Restrict repository access to your newly created `homeos-runtime` and allow reading its contents only.
4. Copy the generated value for the Space Secret in step 4. Do not put it in code, a README, the website input box or a chat.

This token lets the Space download your private model. Website HF sign-in is a separate flow and does not ask you to paste this token.

## 3. Create the computing Space

Open [Create a Space](https://huggingface.co/new-space) and use:

| Setting | Value |
|---|---|
| Owner | Your own HF account |
| Space name | `homeos` |
| SDK | `Gradio` |
| Hardware | `ZeroGPU` |
| Visibility | `Private` |

Do not choose a paid GPU to bypass eligibility. The package's inference endpoint requires CUDA and has no CPU fallback.

Your new Space URL should resemble:

```text
https://huggingface.co/spaces/your-hf-name/homeos
```

## 4. Add Variables and Secrets

Open the Space's **Settings → Variables and secrets**. Use these exact names:

| Type | Name | Value |
|---|---|---|
| Variable | `HOMEOS_RUNTIME_REPO` | Your model repository, e.g. `your-hf-name/homeos-runtime` |
| Variable | `HOMEOS_RUNTIME_REVISION` | The complete 40-character upload commit from step 1 |
| Variable | `HOMEOS_RUNTIME_SHA256` | The full checksum below |
| Secret | `HOMEOS_RUNTIME_READ_TOKEN` | Your restricted read token from step 2 |
| Optional Secret | `DEEPSEEK_API_KEY` | Your own DeepSeek API key, needed for report extraction |

Enter only this line as the checksum value, without quotation marks:

```text
337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
```

**You can omit DeepSeek for the initial test.** The fixed model check bypasses DeepSeek. “Try a synthetic example” and report extraction require your key and may incur API charges.

## 5. Upload the Space application

1. Download and **unzip** `HOMEOS_HF_Space.zip`.
2. Use the Space file upload interface to upload the extracted files directly at the repository root.
3. Preserve the package's `README.md` metadata. Replace corresponding placeholder files created with the Space.
4. Commit the files and wait for the build and model loading. The root file list should contain:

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

Do not upload only the Space ZIP or nest these files inside an extra folder. This small package contains the application; startup downloads the model from your private model repository.

The first model download can take time. If startup fails, inspect the build/runtime logs and the troubleshooting table below instead of repeatedly creating new Spaces.

## 6. Verify an actual model run

1. After the Space starts, open its App tab.
2. Leave the default test request in the input box:

```json
{"mode":"fixture","fixture":"forty_five_measurements"}
```

3. Click **Run fictional model test**.
4. Wait for a final JSON event with `type: "result"`. Check that `result.model_output.execution.device` is `"cuda"`. Progress or successful loading alone does not prove a model run.
5. This test prepares 45 fixed fictional measurements into 53 model fields and runs the trained model, computing 37 spaces (35 displayed in the full website). It bypasses DeepSeek and is not a real person or a clinical validation.

If this step fails, resolve the Space execution issue before investigating the GitHub interface.

## 7. Connect from the full HOMEOS website

1. Open [HOMEOS](https://aphrosa.github.io/homeos-hf-self-deploy/).
2. Select **Sign in with Hugging Face** using the same personal account that owns the Space. Review the profile and repository-read permission request and authorize it.
3. After returning, confirm **Signed in as your username**.
4. Enter `your-hf-name/homeos` in **Your Space ID** and select **Connect my Space**. This is the username/computing-Space name, not an email address, model repository ID or token.
5. Once connected, use **Run model check (no DeepSeek)** to verify browser invocation and results.
6. To test extraction, add your own DeepSeek Secret and use “Try a synthetic example” or upload fictional CSV/TXT data.
7. Download any results you want to keep. Refreshing requires sign-in and reconnection; leaving the page discards its inputs and results.

This version connects only to Spaces under the signed-in personal account. To change accounts, sign out of the website, switch accounts on HF, then sign in again.

## Troubleshooting

| Symptom | Check first |
|---|---|
| ZeroGPU unavailable | Hosting eligibility and the hardware selector; website sign-in does not grant eligibility |
| Model download 401, 403 or 404 | Private repository access, token read scope, repository ID, commit ID and the archive's root filename |
| Missing configuration | All four required Variables/Secret and exact names; keep the token as a Secret |
| Checksum mismatch | Complete authorized archive and exact SHA256; do not bypass verification |
| Build cannot find app.py or dependencies | All extracted application files at repository root; preserve README metadata |
| Signed in but cannot connect | Space belongs to the current account; its native fixed test must work first |
| CUDA, quota or queue error | Actual ZeroGPU hardware, platform quota, queue and runtime status |
| Fixed test works but report extraction does not | Your DEEPSEEK_API_KEY Secret, API service status and balance |
| Refresh asks for sign-in again | Expected: the website does not persist access tokens |

When reporting a problem, include the failed step, sanitized error text, Space status and time. Do not send tokens, API keys, personal reports or unreviewed full logs.

## Validation and data handling

Verified: private archive upload and SHA256, static website publication, HF sign-in confirmed in the user's screenshot, TypeScript checks, 45 JS tests, four Python boundary tests, and a real CPU adapter comparison. Local Gradio contract tests used an SDK stub; they do not establish a successful HF cloud build.

Still to verify: a real ZeroGPU build/CUDA run under an eligible account, private Space browser access, caller quota attribution, queue/restart behavior and access from target domestic/overseas networks. One successful run does not imply unlimited quota or no sleep.

The application has no report database or file history. Mapping and inference use memory. Browser sessionStorage holds only the Space ID and temporary login validation state; access tokens stay in page memory. HF/Gradio and other providers may retain requests or logs. Report extraction sends content to DeepSeek. This is not an end-to-end zero-retention promise; prefer fictional data.

## For website maintainers

Reviewers do not need to create an OAuth app or modify the GitHub repository. This site uses public OAuth metadata (CIMD) with PKCE. If you copy the site to another URL, update client_id, client_uri and redirect_uris in public/oauth-client.json and oauthClientId in public/config.js, then rebuild. Never embed secrets in frontend files.

To rebuild the source package, use Node.js 22 and pinned pnpm dependencies in reviewer/:

```bash
pnpm install --frozen-lockfile
pnpm run typecheck
pnpm run build
pnpm test
```

Python boundary tests: `python -B -m unittest discover -s tests -p 'test_*.py'`. The CPU validation script targets the supplied isolated container layout.

Official references: [ZeroGPU eligibility/runtime](https://huggingface.co/docs/hub/spaces-zerogpu), [Space settings and Secrets](https://huggingface.co/docs/hub/spaces-overview), [token permissions](https://huggingface.co/docs/hub/security-tokens), [repository uploads](https://huggingface.co/docs/hub/repositories-getting-started), [website OAuth](https://huggingface.co/docs/hub/oauth).
