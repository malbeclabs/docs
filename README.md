# Malbec Labs Docs

## Local development

Install the required plugin so `mkdocs serve` works:

```bash
pip install mkdocs-static-i18n
pip install pymdown-extensions
pip install mkdocs-material
```

Then run:

```bash
mkdocs serve
```
## Translations

The `Auto-translate docs` workflow translates English pages under `docs/` into every locale in `mkdocs.yml`. `translations.json` records the git hash of the English source each translation was made from. A translation is redone when it is missing or its recorded hash no longer matches the source.

- On a pull request it only previews, in the job summary, what its merge would translate. It holds no key.
- On `main` it translates after each merge that changes a page, then pushes the result to a `chore/auto-translate-<run id>-<attempt>` branch. Nobody is notified: whoever merged the page change opens the pull request from the link in the run's summary, reviews it and squash-merges it, and deletes the branch if they don't open one.
- The Anthropic key lives in AWS Secrets Manager (`dz-ci/docs/anthropic-api-key`) and is read over OIDC by a role that trusts only this workflow on `main`; see malbeclabs/infra-baseline's `terraform/plans/dz-ci`. The repository holds no secret.
- `requirements-translate.txt` pins the translator's packages with hashes. Regenerate it from `requirements-translate.in` with the command in the workflow.
- Preview what would be translated: `python scripts/translate.py --dry-run` (add `--changed origin/main` to limit it to your branch's pages).
- Force a page to be redone, for example to repair a bad translation: run the workflow on `main` from the Actions tab with that page in `files`, or delete its entries from `translations.json`.

## CI

`docs` (`.github/workflows/mkdocs.yml`) builds the site on every pull request and push to `main`, and publishes `main` to GitHub Pages. `actions-lint` checks the workflows.

Vercel serves docs.doublezero.xyz and builds it from `main` itself, through its GitHub app: `vercel.json` runs `scripts/vercel-build.sh`, which is the same build with the same pinned packages. No Vercel token is stored in this repository, and branches do not build on Vercel. Preview locally with `mkdocs serve`.
