# HOMEOS in each reviewer's own Hugging Face Space

This package separates model storage, computation and the user interface:
a model repository holds the complete runtime archive; the reviewer's ZeroGPU
Space runs HOMEOS; the static website connects to that Space using the reviewer's
HF OAuth identity. Signing in cannot grant ZeroGPU hardware to an ineligible Space.

## Release status

The runtime has been uploaded and verified in the private repository
sustechomeos/homeos-runtime. Existing HOMEOS websites have not been changed. Real ZeroGPU execution,
private-Space browser access, registered OAuth login and quota attribution still
require cloud acceptance testing. A health check establishes loading, not execution.

## Published model version

- Private repository: https://huggingface.co/sustechomeos/homeos-runtime
- Immutable revision: 6ac5ee5b5c25e65929c2e53c1c3546bfca378cad
- Archive: homeos-runtime.zip, 3,361,751,063 bytes; remote SHA256 verified.
- This private repository is not downloadable by arbitrary visitors. Obtain an
  authorized archive through the project, upload it to your own private model
  repository, and use that repository ID and revision. Never share the author token.

## Publisher setup

1. Create a dedicated private model repository and upload the authorized
   homeos-runtime.zip described in model-repository/README.md. Keep the full
   commit ID and SHA256. The custom HOMEOS model also needs its schema, architecture,
   tokenizer and frozen scoring assets; a renamed checkpoint alone is insufficient.
2. Give reviewers lawful access to the archive: they can upload an authorized copy
   to their own private repository or receive repository-read access. Each uses their
   own restricted read token. Do not distribute an author's token. Public release
   and redistribution rights are separate project decisions.
3. Distribute the small Space package, whose files belong at the root of a Gradio
   Space. It contains neither weights nor secrets.
4. The separate static site is published at https://aphrosa.github.io/homeos-hf-self-deploy/ . Existing sites remain unchanged.
5. The site uses HF-supported public OAuth metadata (CIMD) and PKCE, with no client secret. The metadata is oauth-client.json under the site root. Requested scopes are openid profile read-repos, needed for personal private Spaces; no write, management or billing scopes are requested.
6. If publishing under a different URL, update client_id, client_uri and redirect_uris in public/oauth-client.json, and oauthClientId in public/config.js. Rebuild and publish. The callback must exactly match the complete index.html URL.
7. Publish only website/ contents, never the runtime archive or credentials. The site includes the small Space download package. Website publication does not prove ZeroGPU execution; finish the cloud acceptance tests before reviewer use.

The publisher does not need to host ZeroGPU. Each reviewer must be eligible to
create their own ZeroGPU Space. Official free-account rules checked on 2026-12-07
include verified email, an account older than 30 days and good standing. Check the
actual hardware selector; duplicating a Space does not bypass eligibility.

## Reviewer setup

1. Ensure your HF account can select ZeroGPU. Do not select paid GPU hardware by mistake.
2. Obtain authorized model access, preferably using your own private model repository.
3. Create a Gradio Space, preferably Private, choose ZeroGPU, and upload all files
   from the Space ZIP at the repository root, including README.md.
4. Add variables HOMEOS_RUNTIME_REPO (owner/repository),
   HOMEOS_RUNTIME_REVISION (full 40-character commit), and HOMEOS_RUNTIME_SHA256:
   337978106a6dadf7608ae27d4283c3a9d73a7cb7f41d72377674683976adfe44.
5. Add secret HOMEOS_RUNTIME_READ_TOKEN with read access only to the model repository.
   Optionally add your own DEEPSEEK_API_KEY for report extraction.
6. Wait for the build, download and model startup. The Space has a small JSON test
   interface; use the publisher's static website for the full HOMEOS interface.
7. Enter your Space ID, sign in with HF, inspect the requested permissions, and
   select Connect my Space. This version accepts Spaces owned by your signed-in
   personal account.
8. Run model check first: it uses 45 fixed fictional measurements prepared into
   53 model fields, bypasses DeepSeek, and runs the real model with 37 computed
   spaces (35 displayed). This is an execution check, not a clinical validation.
9. Try a synthetic example or upload fictional CSV/TXT to exercise DeepSeek
   extraction and HOMEOS scoring. That requires your own DeepSeek key and may
   incur API charges.
10. Download any results you want to keep. Refreshing discards results and requires
    sign-in again. Signing out locally does not revoke the HF app authorization.

## Cloud acceptance

Verify a successful ZeroGPU build; actual execution.device=cuda; plausible results
against a validated deployment allowing hardware precision differences; registered
OAuth login; private Space API access; staged progress; result display; logout and
re-login. Check the authenticated caller's GPU quota before and after a run.
The code passes the visitor OAuth token; attribution must be observed on platform.
Test queues, exhaustion, startup after inactivity, and synthetic report extraction.
Free ZeroGPU is not an always-on or unlimited service. Test target domestic and
overseas networks separately; universal proxy-free reachability is not guaranteed.

## Data handling

No application report database or file history is implemented. Mapping and
inference use process memory. Browser reports and results are not written to web
storage. Only Space ID and temporary OAuth/PKCE state use sessionStorage; the access
token stays in page memory. HF/Gradio queues and providers may retain requests,
results or operational data under their own policies. This is not an end-to-end
zero-retention claim. Direct model checks bypass DeepSeek; report mode transmits
content to it. Prefer fictional data.

## Rebuild

Use Node 22 and the pinned pnpm dependencies inside reviewer/:
```bash
pnpm install --frozen-lockfile
pnpm run typecheck
pnpm run build
pnpm test
```
Build first because static-file tests need the outputs. Build creates reviewer/dist/
and space/prepare-report.mjs. Publish only dist contents. Upload the Space files to HF.
Python checks: python -B -m unittest discover -s tests -p 'test_*.py'.
The CPU validation script targets the documented isolated container layout.

Official references:
- https://huggingface.co/docs/hub/spaces-zerogpu
- https://huggingface.co/docs/hub/oauth
- https://huggingface.co/docs/hub/spaces-api-endpoints
