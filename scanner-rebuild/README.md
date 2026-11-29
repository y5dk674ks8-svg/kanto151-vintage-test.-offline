# Scanner rebuild — export for `kanto151-vintage` / `catalog-first-rebuild`

This session could read `y5dk674ks8-svg/kanto151-vintage` but could not push
to it (the Claude GitHub App has no write access to that repository). The
work is therefore stored here, on a working branch of the test repository.
Nothing here is deployed: the Pages workflow only runs on `main`.

Base commit: `d5ccb43` (tip of `catalog-first-rebuild` on 2026-11-29).

Apply in a clone of `kanto151-vintage`:

```sh
git checkout catalog-first-rebuild
git am /path/to/scanner-rebuild/patches/*.patch
# or: git pull /path/to/scanner-rebuild/catalog-first-rebuild.bundle catalog-first-rebuild
for f in tests/*.test.mjs; do node --test "$f"; done
```

- `SCANNER-REBUILD.md` — audit, architecture, measurements, limitations.
- `benchmarks/e2e-new.json`, `e2e-base.json` — per-scan rows of the browser
  end-to-end benchmark after / before the change.
- `benchmarks/bench-full.json` — 300-card synthetic benchmark.
