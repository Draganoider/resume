# Resume

**Live:** https://draganoider.github.io/resume/ · **PDF:** https://draganoider.github.io/resume/resume.pdf

The resume is written as data in [`resume.yaml`](resume.yaml) and built with [RenderCV](https://github.com/rendercv/rendercv).
Every push to `main` rebuilds the PDF and redeploys the site through GitHub Actions.

## Updating

1. Edit `resume.yaml` (straight on github.com works too).
2. Commit and push. The site updates within a minute or two.

## Building locally

```powershell
python -m venv .venv
.venv\Scripts\pip install "rendercv[full]==2.8"
.venv\Scripts\rendercv render resume.yaml
```

The output goes to `site/resume.pdf`. Add `--watch` to re-render on every save.

## Snapshots

To tag the exact version sent with an application:

```powershell
git tag 2026-12-acme
git push --tags
```
