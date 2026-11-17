# Football (Newswire / Fantasy Research) Maintenance Notes

## Stack

Two parts:

- `docs/`, `planning/`, `PROJECT_PLAN.md` — research archive and planning prose.
- `site/` — a **Next.js** app (the only Node-built piece of this repo). It has
  `package.json`, `package-lock.json`, `.npmrc`, `tests/`, and `scripts/`.

## Critical rules

1. `site/.npmrc` pins the public npm registry. Do not delete it.
2. Daily update workflow (Newswire): screenshot + one-line decision → diff against
   `data/roster.json` → update JSON → write post → commit + push. Cap at 3 searches
   per update.
3. Voice: prose, wry humor, no invented facts, traceable claims.

## Checks

```bash
cd site && npm run test    # see site/package.json scripts
```

## Registry & provenance rule (portfolio-wide)

Personal project — completely separate from Apple work.

- `.npmrc` pins `registry=https://registry.npmjs.org`. This repo *does* have npm
  dependencies (`site/`), so the pin is load-bearing: without it, an `npm install`
  on the work Mac writes Apple-mirror (`npm.apple.com`,
  `artifacts.apple.com/artifactory/...`) `resolved` URLs into
  `package-lock.json`, and GitHub Actions fails with `ENOTFOUND`.
- Audit before pushing: `../scripts/check-registry.sh` (add `--fix` to normalize).
- No work credentials, internal hostnames, proprietary assets, or confidential
  material in this repo.
