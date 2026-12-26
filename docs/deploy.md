# Deploy

Chalk runs in the lab's Kubernetes cluster, reachable on the tailnet only: it has no login, and the
admin API writes. Everything, the import desk included, is at `https://chalk.llama-burbot.ts.net`,
and the read-only MCP endpoint at `/mcp` there (the repo's `.mcp.json`). One pod, one process: it
serves the app RPC, the admin API and the SPA on port 4300, with the database on a volume at
`/data`. A deploy drops MCP sessions; a client reconnects (in Claude Code, `/mcp`).

This repo makes the image. What runs, and how, is in the private repo `coldbrewwithmilk/ansible`:
`kubernetes/workloads/chalk/` and `docs/CHALK.md` (storage, backup, restore, network rules, key).

## The image

`Dockerfile`: Node runs the server's TypeScript directly, so only the SPA is built. The runtime
stage holds the server's production dependencies (no native modules: SQLite is `node:sqlite`),
`apps/server`, `packages/contracts` and `apps/web/dist`. `CHALK_HOST=0.0.0.0`,
`CHALK_DB_PATH=/data/chalk.sqlite` and `CHALK_WEB_DIST` are baked in.

- Do not switch to `pnpm deploy`: it copies workspace packages into `node_modules`, where Node
  will not strip types, and `@chalk/contracts` is TypeScript source.
- Installs run with `--ignore-scripts`: the root `prepare` installs git hooks and needs git.

Try it locally:

```bash
docker build -t chalk .
docker run --rm -p 4300:4300 -v chalk_data:/data chalk
```

Without a key the coach page says what to set; everything else works. To try the coach, add
`-e OPENROUTER_API_KEY=…` or `--env-file` with a file holding `OPENROUTER_API_KEY=…`.

## Releases

`.github/workflows/release.yml`: a published GitHub release is checked, built and published as
`ghcr.io/jandragsbaek/chalk:<tag>`. The newest five images are kept, older ones are deleted; the
releases themselves stay. The image is public: it holds this repo and its dependencies, never data
or keys.

```bash
gh release create v1.0.0 --target main --generate-notes
```

A tag is used once: for a fix, make the next version.

## Deploying

1. Publish a release, as above.
2. In the ansible repo a pull request changes the version and digest in
   `kubernetes/workloads/chalk/`. Renovate opens it about three days after the release; sooner, make
   it by hand. Merging it deploys.

The old pod stops before the new one starts, so Chalk is away for a moment. Migrations run at the
start and there is no way down: keep them additive, so that the version before still opens the
database.

**A new host that the server calls** (Garmin, bookingboard, OpenRouter) also has to go in
`networkpolicy.yaml` there. The cluster blocks every other host, which looks like a network error.

## Secrets

The one deploy secret is `OPENROUTER_API_KEY`, which turns the coach on. It is encrypted in the
ansible repo and reaches the pod as an environment variable. It is never in this repo.

The bookingboard token and the Garmin tokens are not deploy secrets: the athlete pastes them in
Settings, Connections and they live in the database (see [domain](domain.md#bookingboard-built)
and [Garmin](domain.md#garmin-connect-built)), so a copy of the database holds them. The Garmin
refresh token is a standing login to the athlete's Garmin account, and Garmin replaces it at every
use: never run a second Chalk on a copy that still has it.
