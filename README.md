# alphapaxccwww

The alphapax.cc static site: `public/`, served as a Cloudflare Worker with static
assets (`wrangler.jsonc`).

## Deploy

- **Merging into `main` is the deploy.** Cloudflare Workers Builds (the *Cloudflare
  Workers and Pages* GitHub App) builds and deploys every push to `main`. Its status
  shows as the check *Workers Builds: alphapaxccwww* on the commit.
- **Only the owner can update `main`.** Ruleset *main: only the owner* (Settings →
  Rules): restrict updates, no deletion, no force push; only org admins bypass it.
  Claude's App `jpa-claude-bot` can open PRs but can't push or merge to `main`.
  The repo is public, so GitHub Free allows rulesets here (not on the private repos).
- **Public repo:** no secrets in GitHub (Workers Builds holds its own Cloudflare
  credentials), and no self-hosted runners: the org's `Default` runner group is
  closed to public repos.
