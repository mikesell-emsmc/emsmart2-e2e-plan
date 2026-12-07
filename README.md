# EMSmart 2.0 E2E — Execution Plan (GitHub Pages)

Clean readable plan page for peers, with a **Giscus** comment section (GitHub login = name on the comment).

## Why Giscus

GitHub Pages is static, so comments need *something* behind them. Giscus stores comments as **GitHub Discussions** in this repo — no Teams, no Confluence, no extra database.

## One-time setup

### 1. Create the repo and push

```bash
cd ~/Desktop/emsmart2-e2e-plan   # or your path
git init
git add .
git commit -m "Add EMSmart 2.0 E2E execution plan page"
gh repo create emsmart2-e2e-plan --public --source=. --remote=origin --push
```

Use `--private` if the org allows Pages on private repos. **Giscus works most smoothly on a public repo** (or a public discussions mirror). For a private org repo, install the [giscus app](https://github.com/apps/giscus) on that repo and confirm Discussions are allowed.

### 2. Enable GitHub Pages

Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → `main` / `/ (root)`.

Site URL will look like: `https://<user-or-org>.github.io/emsmart2-e2e-plan/`

### 3. Enable Discussions

Repo → **Settings** → **General** → Features → **Discussions**.

### 4. Wire Giscus

1. Open [giscus.app](https://giscus.app)
2. Paste the repo (`owner/emsmart2-e2e-plan`)
3. Pick mapping: **pathname** (already set in `index.html`)
4. Pick a Discussions category (e.g. General)
5. Copy the generated `<script>` values into `index.html`:
   - `data-repo`
   - `data-repo-id`
   - `data-category`
   - `data-category-id`
6. Commit and push

### 5. Install the Giscus GitHub App

[github.com/apps/giscus](https://github.com/apps/giscus) → Install → select this repo.

## Editing the plan

Edit `index.html` (or replace content later from the Desktop markdown) and open a PR. Peers comment on the live page; discussion threads also appear under the repo’s **Discussions** tab.

## Local preview

Open `index.html` in a browser, or:

```bash
npx --yes serve .
```

Comments only work on the deployed Pages URL after Giscus is configured (and the page origin must match what Giscus expects).
