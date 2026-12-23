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
- Rollback: `gaia apply rollback-pages --target hello-demo` (one command).
