# Fortisx API Docs

Local documentation repository for Fortisx: GitBook pages + modular OpenAPI spec and its bundled artifact.

## Repository structure

```
/docs/                       - GitBook Markdown pages
  README.md                  - "Getting Started"
  SUMMARY.md                 - table of contents (includes the OpenAPI block)
  introduction/*.md          - SDK pages (JS, Python, PHP, Go)
  api-reference/errors.md    - API error descriptions

/openapi/                    - modular OpenAPI 3.0.3
  index.yml                  - entry point (root) for bundling
  paths/*.yml                - endpoints
  components/schemas/*.yml   - schemas
  components/responses/*.yml - reusable responses (e.g., 400/401/404/500/503)
  openapi.yaml               - bundled file (artifact for GitBook)

package.json                 - dev dependencies and build scripts
README.md                    - short note (local preview)
```

> **Important:** `openapi/openapi.yaml` is a **generated** file. Edit sources in `openapi/index.yml`, `openapi/paths/*`, `openapi/components/*`, then re-bundle.

---

## Requirements

- Node.js 18+ and npm
- GitHub account and a GitBook Space if you publish to GitBook

---

## Quick start (local)

1) Install dependencies:
```bash
npm install
```

2) Bundle the modular spec into a single file:
```bash
npm run build
```

3) OpenAPI preview (option):
- **Redocly (built-in server):**
  ```bash
  npx redocly preview-docs openapi/openapi.yaml
  ```

4) View GitBook pages: edit files in `docs/` and use GitBook (see the section below).

---

## Publishing to GitBook

### 1. Repository sync
- Connect the repository to your GitBook Space via **Git Sync**.
- Set `docs/` as the content root.
- After commits, GitBook will pull Markdown pages automatically.

### 2. Attach OpenAPI to GitBook
`docs/SUMMARY.md` already uses the built-in OpenAPI block:
```yaml
props:
  models: false
  downloadLink: false
type: builtin:openapi
dependencies:
  spec:
    ref:
      kind: openapi
      spec: fortisx-api
```

For this to work:
1. In GitBook settings add an **OpenAPI Spec** with **ID `fortisx-api`**.
2. Point the spec source to the **raw URL** of the bundled file from your branch (e.g., GitHub Raw):  
   `https://raw.githubusercontent.com/<org>/<repo>/<branch>/openapi/openapi.yaml`
3. After each spec change, **re-bundle** (`npm run build`) and **push** the changes.

### 3. Pages & navigation
- Home page - `docs/README.md` ("Getting Started").
- Table of contents and menu structure - `docs/SUMMARY.md`.
- To add new pages/sections - create a `.md` file and add it to `SUMMARY.md`.

---

## How to add/modify endpoints

1) Create a file in `openapi/paths/*.yml` (use existing ones as reference).  
2) Provide `summary`, `description`, parameters, responses, and examples.  
3) Register the path in `openapi/index.yml` under the `paths:` section:
```yaml
paths:
  /my/new/route:
    $ref: ./paths/my-new-route.yml
```
4) If needed, add/modify schemas under `openapi/components/schemas/*.yml`.  
5) Bundle and commit:
```bash
npm run build
git add openapi/openapi.yaml openapi/**/*.yml
git commit -m "feat(api): add /my/new/route"
git push
```

---

## FAQ / Troubleshooting

- **GitBook shows an "old" spec.**  
  Make sure you:  
  1) re-bundled (`openapi/openapi.yaml` is up to date),  
  2) the OpenAPI source in GitBook points exactly to that file/branch,  
  3) triggered a manual site/content rebuild in the GitBook UI.

- **A new endpoint is missing from the left menu.**  
  Check that the endpoint is registered in `openapi/index.yml` (`paths:` section) and the bundle is refreshed.

- **Where to store examples and long descriptions?**  
  Inside the respective `paths/*.yml` and `components/schemas/*.yml`. For reusable JSON examples you may add `components/examples` (optional).

---

## License

This repository is **dual-licensed**:

- **Code (SDKs and code samples):** MIT — see the root `LICENSE`.
- **Documentation (text and images in `/docs`):** Creative Commons Attribution 4.0 International (CC BY 4.0) — see `docs/LICENSE`.

When reusing documentation, please attribute **Fortisx** and link back to the original page or this repository. Using the docs does not grant any trademark rights.