# hello-demo

Throwaway static target for GAIA's Cloudflare Pages native-git-integration
deploy path (part (b) of the GitHub deployment task, 2026-12-24).

- Cloudflare Pages project `hello-demo` is connected to this repo (branch `main`).
- Every push to main builds and deploys on Cloudflare's side; GAIA's
  20-minute round reconciles the deployment into estate.db afterwards
  (deploy event + allocation row + commit SHA + content hash) and posts a
  `gaia/deploy`-labeled notification.
- Build command emits `public/commit.txt` from `$CF_PAGES_COMMIT_SHA` so
  GAIA can verify the live content is from the claimed commit.

## Rollback (one command)

```
gaia apply rollback-pages --target hello-demo
```

This re-publishes the **most recent earlier production deployment** (the one
before whatever is currently live), verifies the live content actually matches
that deployment (commit marker + content hash, not just HTTP 200), and records
the rollback in estate.db. It prints its own undo command:

```
gaia apply rollback-pages --target hello-demo --detail <deployment-id>
```

`--detail <deployment-id>` re-publishes a specific historical deployment
(e.g. the one named in the undo line) instead of the previous one. Rollback is
a Cloudflare re-publish of an existing artifact — it never rebuilds and never
deletes anything.
