# HOMEOS in your own Hugging Face Space

[HOMEOS website](https://aphrosa.github.io/homeos-hf-self-deploy/) · [Deploy to my Hugging Face](https://huggingface.co/spaces/hanyaning/homeos-template?duplicate=true) · [Download Space package](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/HOMEOS_HF_Space.zip) · [Download model runtime (3.36 GB)](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true) · [中文指南](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/README.zh-CN.md)

After setup, sign in to the HOMEOS website and connect your Space.

**Validation status:** the public template has been built and tested on ZeroGPU with the real HOMEOS model and 45 fictional measurements. Model-file checks, website hosting and HF sign-in have also been verified. Test your own Space after deployment; quota attribution and access on each target network need separate verification.

## 1. Deploy the template to your account

Select **Deploy to my Hugging Face** on the HOMEOS website, or open the
[HOMEOS template duplication page](https://huggingface.co/spaces/hanyaning/homeos-template?duplicate=true).

Sign in to your own Hugging Face account. On **Duplicate Space**, confirm:

| Setting | Selection |
|---|---|
| Owner | Your HF account |
| Space name | homeos, or a name you choose |
| Visibility | Private |
| Hardware | ZeroGPU |

Select **Duplicate Space**. Hugging Face copies the application and builds it automatically.
**You do not need to download, unzip or upload application files.**
Your account must be eligible to host ZeroGPU; duplicating does not change that eligibility.

For example, the account sustech creates a computing Space named **sustech/homeos**. This is the website's Your Space ID.

## 2. Wait for the model to download and start

Open your new Space's **App** and wait for the build and first startup. The application
fetches the pinned public `homeos-runtime.zip`, verifies the files and loads the model.
The initial download is approximately 3.36 GB and can take time. Use **Logs** to view
build and startup progress.

**No separate model repository, manual weight upload or model-download token is needed.**
The model repository supplies files; your Space computes results. Secret values are
not copied from the template. Report extraction uses your own DeepSeek key.

## 3. Manual deployment (alternative)

If you prefer manual upload, expand **Manual deployment and model download** on the website:

1. Download and unzip HOMEOS_HF_Space.zip.
2. Create a **Gradio / Blank, ZeroGPU, Private** Space.
3. Under **Files → Add file / Upload files**, upload these eight files at the repository root and commit:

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

Keep the package README.md configuration. Do not upload only the ZIP or add an outer folder.
The model still downloads automatically. The separate model ZIP link is only for an optional local copy.

## 4. Test real inference, then optionally enable report extraction

No Variables or Secrets are required for the default model test.

Once the Space is running, keep this request in its App and click **Run fictional model test**:

~~~json
{"mode":"fixture","fixture":"forty_five_measurements"}
~~~

Wait for type result and confirm result.model_output.execution.device is cuda.
A health response or progress event alone is not proof of actual inference.
The test uses 45 fictional measurements, computes 37 spaces and displays 35 in the full website.
It does not call DeepSeek and does not represent a real person.

For report extraction, add your own **DEEPSEEK_API_KEY** under **Settings → Variables and secrets → New secret**.
Do not put it in an ordinary Variable, code, the website input or chat.
The report-based synthetic example and report extraction need this key and may incur API charges; the fixed model check does not.

## 5. Connect the full website

1. Open the [HOMEOS website](https://aphrosa.github.io/homeos-hf-self-deploy/).
2. Select Sign in with Hugging Face, using the personal account owning the Space, and review the authorization.
3. Enter your computing Space ID, for example sustech/homeos.
4. Select Connect my Space, then **Run model check (no DeepSeek)** to check the browser/results path.
5. Test extraction using fictional text or CSV/TXT files after configuring your own key.
6. Download any results you want to keep. Refresh requires sign-in/reconnection; leaving loses page inputs/results.

This version connects only a Space owned by the signed-in personal account. To switch accounts, sign out of the website, switch HF accounts, then sign in again.

## 6. Model file and advanced configuration

[Download homeos-runtime.zip directly](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true). These defaults are already built into the application:

~~~text
Repository: sustechomeos/homeos-runtime
Revision: 6ac5ee5b5c25e65929c2e53c1c3546bfca378cad
Filename: homeos-runtime.zip
Bytes: 3361751063
SHA256: 337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44
~~~

For a manual copy, verify with PowerShell Get-FileHash -Algorithm SHA256 .\homeos-runtime.zip,
or Linux sha256sum homeos-runtime.zip.

Only if using your own model repository copy, upload the unchanged ZIP at that model repository root and configure:
- Variable HOMEOS_RUNTIME_REPO: your model repository ID.
- Variable HOMEOS_RUNTIME_REVISION: the full 40-character upload commit, not main.
- Variable HOMEOS_RUNTIME_SHA256: the full archive SHA256 above.
- Private copies only: Secret HOMEOS_RUNTIME_READ_TOKEN, restricted to read access on that repository.

The download token is separate from website sign-in. Public defaults do not use ambient cached HF credentials.

## Data handling and validation limits

The app has no report database or file history; mapping and inference use memory. Browser sessionStorage holds the Space ID and temporary login validation state;
access tokens stay in page memory. HF/Gradio and other providers may retain temporary requests or logs. Report extraction sends content to DeepSeek.
This is not an end-to-end zero-retention guarantee. Prefer fictional data for evaluation.

The public template passed a real ZeroGPU synthetic inference test on 2026-12-08. This does not establish private-Space browser access, quota attribution, queue/restart behavior or availability on every domestic/overseas network.
One successful run does not imply unlimited quota or no sleep.

## Website maintainers

Reviewers need neither a new OAuth app nor GitHub changes. The site uses HF public OAuth metadata (CIMD) and PKCE.
When copying it to another URL, update public/oauth-client.json client_id, client_uri and redirect_uris, plus public/config.js oauthClientId, then rebuild.
Never put secrets in frontend files.

Source rebuild uses Node.js 22. In reviewer run pnpm install --frozen-lockfile, pnpm run typecheck, pnpm run build and pnpm test.
Python boundary tests: python -B -m unittest discover -s tests -p 'test_*.py'.

References: [ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu), [Space settings](https://huggingface.co/docs/hub/spaces-overview), [tokens](https://huggingface.co/docs/hub/security-tokens), [OAuth](https://huggingface.co/docs/hub/oauth).
