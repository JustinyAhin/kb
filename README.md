# Knowledge base

Short runbooks and notes for everyday engineering work.

All names, hosts, IDs, and paths in this knowledge base are placeholders. Replace them before use.
A `Checked: YYYY-MM-DD against <versions>` line under a title gives the date of the last check of the facts in that doc.
"Not tested" marks a step that nobody ran in the written form.

## Engineering

- [Engineering workflow](engineering/workflow.md): read this first. Secrets, checks, comments, and tests.
- [Code conventions](engineering/code-conventions.md): comments, TypeScript style, and file names.
- [Change and pull-request review](engineering/reviewing.md): review a change against its contract.
- [Documentation ownership](engineering/documentation.md): where a fact goes and how to write it.
- [Git workflow](engineering/git.md): commit authorization and messages.
- [Beads workflow](engineering/beads.md): daily `bd` commands and first setup.
- [Issue tracking](engineering/issue-tracking.md): select the project tracker and find Beads guides.

## Stacks

### SvelteKit

- [SvelteKit conventions](stacks/sveltekit/conventions.md): routes, remote functions, and auth boundaries.
- [New SvelteKit project on Cloudflare Workers](stacks/sveltekit/new-project.md): start a new app.
- [SvelteKit environment variables with Varlock and 1Password](stacks/sveltekit/environment-variables-with-varlock-and-1password.md): project scripts and env access.
- [PostHog in a SvelteKit app](stacks/sveltekit/posthog.md): add analytics to an app.

### Cloudflare Workers

- [Cloudflare Workers conventions](stacks/cloudflare-workers/conventions.md): bindings and secrets in a Worker.
- [Deploy a SvelteKit app to Cloudflare Workers](stacks/cloudflare-workers/deploy.md): builds, secrets, and domains.
- [D1 + Drizzle + Atlas](stacks/cloudflare-workers/d1-drizzle-atlas.md): database schema and migrations.

### Statamic

- [Statamic as a headless CMS for SvelteKit](stacks/statamic/headless-cms.md): the CMS, its image, and the first user.

## Operations

### Secrets

- [Secret loading: shared rules](operations/secret-loading-rules.md): rules for each secret loader.
- [Environment variables with Infisical](operations/environment-variables-with-infisical.md): projects, servers, and Workers.
- [Environment variables with Varlock and 1Password](operations/environment-variables-with-varlock-and-1password.md): Mac desktop path and CLI launchers.
- [1Password conventions for tokens](operations/1password-conventions.md): item type, title, tags, and references.

### Servers

- [Ubuntu VPS setup with Tailscale SSH](operations/vps-tailscale-setup.md): private SSH and UFW on a new server.
- [Provider firewalls](operations/provider-firewalls.md): Hetzner, netcup, and a Cloudflare Tunnel plan.
- [New machine bootstrap](operations/new-machine-bootstrap.md): tools and CLI logins on a new machine.
- [instabox development box](operations/instabox-dev-box.md): a short-lived remote box.

### Dokploy

- [Deploy an app to Dokploy](operations/dokploy-deploy.md): deploy models, API access, and upgrades.
- [Dokploy private services](operations/dokploy-private-services.md): close public database ports.
- [Dokploy volume backups](operations/dokploy-volume-backups.md): back up named volumes to S3.
- [Statamic on Dokploy](operations/statamic-dokploy.md): deploy a Statamic CMS.
- [Statamic on Dokploy: Infisical variant](operations/statamic-infisical-dokploy.md): the same CMS with secrets in Infisical.

### Observability

- [Cloudflare Workers logs](operations/cloudflare-workers-logs.md): past Worker errors and traffic.
- [PostHog MCP](operations/posthog-mcp.md): query product analytics.
- [Google Search Console](operations/search-console.md): add a site.

### Agent work

- [Unattended agent runs](operations/unattended-agent-runs.md): prepare a long run with no person present.
- [AI pictures with Codex](operations/ai-pictures-with-codex.md): make site pictures with Codex.

### Beads

- [Beads backup and recovery](operations/beads-backup-recovery.md): back up, upgrade, and repair a Beads database.

## Tools

- [Codex subagents and model routing](tools/codex.md): agent roles and models.
- [Annotating product screenshots and recordings](tools/product-demo-annotations.md): overlays and Remotion callouts.
- [Tailwind IntelliSense diagnostics in Zed](tools/tailwind-intellisense.md): run the Tailwind language server check.
