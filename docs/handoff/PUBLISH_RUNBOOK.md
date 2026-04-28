# PUBLISH_RUNBOOK

Use this runbook to publish your fork's GitHub Pages site after a successful cycle build.

GitHub Pages serves the generated site from `docs/`. The source files that create
those pages live outside `docs/` too, so a release commit should include both the
rendered HTML outputs and any changed pipeline/template files.

## 1) Remote Strategy (Fork-Friendly)
Expected remotes:
- `origin`: your fork
- `upstream`: original project repository

Check current remotes:

```bash
git remote -v
```

If `upstream` is missing, add it once:

```bash
git remote add upstream <UPSTREAM_REPO_URL>
```

## 2) Sync Branch Before Release

```bash
git checkout main
git pull --ff-only origin main
```

If this repository has an `upstream` remote and you need to sync from the original
project repository before publishing, run this first:

```bash
git fetch upstream
git pull --ff-only upstream main
```

## 3) Generate Release Artifacts
From `lacn2026/`:

```bash
Rscript code/run_cycle.R --cycle=YY
Rscript code/validate_cycle_outputs.R --cycle=YY
LACN_CYCLE_ID=YY Rscript code/validate_stolaf_report.R
```

Then run all gates in `VALIDATION_GATES.md`.

## 4) Verify Publish Paths
Required publish files:
- `docs/index.html`
- `docs/GeneralReport.html`
- `docs/custom/*.html`

Quick checks:

```bash
test -f docs/index.html
test -f docs/GeneralReport.html
ls docs/custom/*.html >/dev/null
```

## 5) Commit and Push

```bash
git status --short
git add code/ config/cycles.csv data/ README.md index.Rmd _site.yml \
  docs/GeneralReport.Rmd docs/custom_template.Rmd docs/handoff/ \
  docs/index.html docs/GeneralReport.html docs/custom/ lacn.RData
git status --short
git commit -m "Cycle YY: regenerate reports and validations"
git push origin main
```

Do not stage local system files such as `.DS_Store`. If `git status --short` shows
unexpected files, inspect them before committing.

If your workflow requires PRs, push a feature branch and open PR to `main`.

## 6) GitHub Pages Verification
In your fork settings, ensure Pages serves from:
- Branch: `main`
- Folder: `/docs`

After push, verify site URLs:
- `https://<your-username>.github.io/<repo>/`
- `https://<your-username>.github.io/<repo>/GeneralReport.html`
- `https://<your-username>.github.io/<repo>/custom/<SchoolFile>.html`

## 7) Publish Gate for Stale Artifacts
Do not publish if stale custom files exist from another cycle. Always run publish artifact gate in `VALIDATION_GATES.md` before pushing.
