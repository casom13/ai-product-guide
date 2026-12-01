# Building & Managing Products with AI

**Hands-On Course Manual & Practical Operating Guide** (v1.0, December 2026)  
By [Casey Isom](https://caseyisom.com), Principal Product Consultant

This repository holds the Markdown source, Routewell case study, downloadable Lab 4 pilot dataset (`docs/case-study/pilot-outputs.csv`), and worked examples for *Building & Managing Products with AI*. It builds into a static documentation site with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and deploys automatically to GitHub Pages via GitHub Actions.

## Publish to GitHub and GitHub Pages

1. Replace `YOUR_GITHUB_USERNAME` in `mkdocs.yml` with your GitHub username (or set `site_url` to your custom domain, such as `https://guide.caseyisom.com/`).
2. Create a new public repository on GitHub named `ai-product-guide` (leave it empty, without initializing a README or license).
3. Push this folder from your terminal:

```bash
cd ai-product-guide
git init -b main
git add .
git commit -m "Initial publish: Building & Managing Products with AI (v1.0)"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/ai-product-guide.git
git push -u origin main
```

4. In your GitHub repository, open **Settings > Pages**, set **Source** to **GitHub Actions**, and wait about 60 seconds for the `Deploy Docs to GitHub Pages` workflow to finish.
5. (Optional) To serve the guide on a subdomain of `caseyisom.com` (for example, `guide.caseyisom.com`), add a `CNAME` file inside `docs/` containing `guide.caseyisom.com`, update `site_url` in `mkdocs.yml`, and point a DNS `CNAME` record from `guide` to `YOUR_GITHUB_USERNAME.github.io`.

## Preview Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Then open `http://127.0.0.1:8000` in your browser.

## Repository Layout

- `docs/index.md`: Overview, how to use the guide, and the Two Uses framework.
- `docs/part-1/` through `docs/part-4/`: All 17 modules, 4 hands-on labs, and the Monday-Morning Action Plan.
- `docs/case-study/routewell.md`: The full Routewell case study and lab inputs.
- `docs/case-study/pilot-outputs.csv`: Downloadable CSV of the 20 Lab 4 Part D pilot outputs.
- `docs/worked-examples/`: Separate pages for each lab's worked example (isolated to prevent spoilers).
- `docs/reference/`: Glossary and Sources.

## License

Licensed under [CC BY-NC-SA 4.0](LICENSE).
