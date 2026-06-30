# Achal Abhishek — Technical Writer Portfolio

Live portfolio and an interactive Help-system demo, built **docs-as-code** and
published to **GitHub Pages** through a **GitHub Actions** workflow.

**Live site (recommended):** `https://achalabhishek.github.io/` — name the repo `achalabhishek.github.io`

_Or any repo name → `https://achalabhishek.github.io/<repo-name>/`_

----

## What's inside

| File | Purpose |
|------|---------|
| `index.html` | Portfolio — overview, documentation lifecycle, AI SDLC, work samples, experience, services, contact |
| `help-demo.html` | "Verza" demo product with an embedded, searchable Help system and a doc-grounded AI assistant |
| `.github/workflows/deploy.yml` | CI/CD pipeline that builds and deploys the site on every push to `main` |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (no Jekyll processing) |

Both HTML files are fully self-contained — no external build step, no
dependencies. They link to each other, so the demo is reachable from the
portfolio and vice-versa.

---

## Deploy (GitHub Actions — recommended)

1. Create a new repository and push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Add portfolio site"
   git branch -M main
   git remote add origin https://github.com/achalabhishek/achalabhishek.github.io.git
   git push -u origin main
   ```
2. In the repo, go to **Settings → Pages → Build and deployment**.
3. Under **Source**, choose **GitHub Actions**.
4. The workflow runs automatically on each push to `main` and publishes the site.
   Watch progress under the **Actions** tab.

### Manual alternative (no Actions)

**Settings → Pages → Deploy from a branch → `main` / `/ (root)`.**
GitHub serves `index.html` directly.

---

## Custom domain (optional)

Add a `CNAME` file at the repo root containing your domain (e.g.
`docs.achalabhishek.com`), then point a DNS `CNAME` record at
`achalabhishek.github.io`.

---

## Note on content

Product names ("Verza"), metrics, and sample documents are **fictional**,
created to demonstrate documentation craft — not real client deliverables.
