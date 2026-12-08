# HOMEOS in your own Hugging Face Space

[HOMEOS website](https://aphrosa.github.io/homeos-hf-self-deploy/) · [Download Space package](https://aphrosa.github.io/homeos-hf-self-deploy/deployment/HOMEOS_HF_Space.zip) · [Download model runtime (3.36 GB)](https://huggingface.co/sustechomeos/homeos-runtime/resolve/6ac5ee5b5c25e65929c2e53c1c3546bfca378cad/homeos-runtime.zip?download=true) · [中文](README.zh-CN.md)

This guide is for reviewers deploying their own computing Space. After setup, sign in to the HOMEOS website and connect your Space.

**Validation status:** model upload/SHA256, website hosting, website HF sign-in and local CPU comparison have been verified. A real ZeroGPU build/run, private-Space browser access and caller quota attribution still need testing on an eligible account. A model download is not proof of GPU execution.

## 1. What to download

| File | Purpose | Action |
|---|---|---|
| HOMEOS_HF_Space.zip | Space application | Download, unzip and upload its eight files |
| homeos-runtime.zip, approximately 3.36 GB | Trained model, supporting runtime and fixed scoring parameters | Automatic app download; manual download is optional for a local copy |

Both links appear together on the website. Hugging Face hosts the model; GitHub hosts the small app package and website.
**The default setup needs no personal model repository, manual model upload or download token.**
The model repository stores files; your Space performs computation. Website sign-in does not create a Space.

You need an HF account eligible to select ZeroGPU, plus network access to GitHub, HF and model downloads.
As of 2026-12-07, free personal hosting requires verified email, an account older than 30 days and good standing; check your actual hardware options.
Do not select paid GPU hardware to bypass eligibility. This package enforces CUDA and has no CPU inference fallback.

## 2. Create your computing Space

Open [Create Space](https://huggingface.co/new-space):

| Setting | Selection |
|---|---|
| Owner | Your HF account |
| Space name | homeos |
| SDK / template | Gradio / Blank |
| Hardware | ZeroGPU |
| Visibility | Private |

For example, a Space created as hanyaning/homeos uses **hanyaning/homeos** as the website's Your Space ID.
Do not enter an email or the model repository sustechomeos/homeos-runtime.

## 3. Upload the app and wait for model loading

1. Download and unzip the latest HOMEOS_HF_Space.zip.
2. Open your Space's **Files → Add file / Upload files** page.
3. Upload these eight files directly at the repository root, preserving the package README.md metadata, and commit:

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

Do not upload only the ZIP or wrap the files inside an extra folder. **Do not upload the 3.36 GB model to the Space.**
At startup the app automatically downloads the pinned public model, verifies archive/member hashes and loads it.
The first download takes time. Check build/runtime logs if it fails.

**Updating an older installation:** download the new package and replace all eight files.
Remove old HOMEOS_RUNTIME_REPO, HOMEOS_RUNTIME_REVISION, HOMEOS_RUNTIME_SHA256 and HOMEOS_RUNTIME_READ_TOKEN overrides to use the public defaults.
Keep your own DEEPSEEK_API_KEY.

## 4. Test real inference, then optionally enable report extraction

No Variables or Secrets are required for the default model test.

Once the Space is running, keep this request in its App and click **Run fictional model test**:

~~~json
{"mode":"fixture","fixture":"forty_five_measurements"}
~~~

Wait for type result and confirm result.model_output.execution.device is cuda.
A health response or progress event alone is not proof of actual inference.
The test uses 45 fictional measurements mapped to 53 model fields, computes 37 spaces and displays 35 in the full website.
It does not call DeepSeek and does not represent a real person.

For report extraction, add your own **DEEPSEEK_API_KEY** under **Settings → Variables and secrets → New secret**.
Do not put it in an ordinary Variable, code, the website input or chat.
The report-based synthetic example and report extraction need this key and may incur API charges; the fixed model check does not.

## 5. Connect the full website

1. Open the [HOMEOS website](https://aphrosa.github.io/homeos-hf-self-deploy/).
2. Select Sign in with Hugging Face, using the personal account owning the Space, and review the authorization.
3. Enter your computing Space ID, for example hanyaning/homeos.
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

## Troubleshooting

| Symptom | Check |
|---|---|
| Build reports conflicting spaces versions | Use the current requirements.txt; do not add spaces==0.53.0 because the builder supplies its compatible version |
| Model download 401 / 403 / 404 | Network, revision and stale overrides. Public defaults need no token; private copies need read permission |
| Missing configuration | Upload the current bootstrap.py; remove incomplete HOMEOS_RUNTIME_* overrides |
| Checksum mismatch | Exact expected archive/SHA256; do not bypass verification |
| Missing app.py or dependencies | All eight extracted app files must be at the Space root |
| Signed in but cannot connect | Own Space ID; first check the Space's native fixed test |
| CUDA / quota / queue errors | ZeroGPU hardware, account quota, status and queue |
| Fixed test works but reports fail | Your DeepSeek Secret, API service and balance |

Report the failed step, sanitized error text, status and time. Do not send tokens, keys, personal reports or unreviewed full logs.

## Data handling and validation limits

The app has no report database or file history; mapping and inference use memory. Browser sessionStorage holds the Space ID and temporary login validation state;
access tokens stay in page memory. HF/Gradio and other providers may retain temporary requests or logs. Report extraction sends content to DeepSeek.
This is not an end-to-end zero-retention guarantee. Prefer fictional data for evaluation.

Real ZeroGPU inference, private-Space browser calls, quota attribution, queue/restart behavior and target domestic/overseas networks still need testing.
One success does not imply unlimited quota or no sleep. Local Gradio contract tests use an SDK stub, not a real cloud build.

## Website maintainers

Reviewers need neither a new OAuth app nor GitHub changes. The site uses HF public OAuth metadata (CIMD) and PKCE.
When copying it to another URL, update public/oauth-client.json client_id, client_uri and redirect_uris, plus public/config.js oauthClientId, then rebuild.
Never put secrets in frontend files.

Source rebuild uses Node.js 22. In reviewer run pnpm install --frozen-lockfile, pnpm run typecheck, pnpm run build and pnpm test.
Python boundary tests: python -B -m unittest discover -s tests -p 'test_*.py'.

References: [ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu), [Space settings](https://huggingface.co/docs/hub/spaces-overview), [tokens](https://huggingface.co/docs/hub/security-tokens), [OAuth](https://huggingface.co/docs/hub/oauth).
