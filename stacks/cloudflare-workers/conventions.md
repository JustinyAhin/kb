# Cloudflare Workers conventions

Reusable runtime and binding patterns for SvelteKit applications deployed to
Cloudflare Workers.

## Runtime and bindings

- Use `@sveltejs/adapter-cloudflare` and Wrangler for Worker preview, types,
  and deployment when the project targets Workers.
- The Worker runtime is the source of truth for production bindings and secrets.
- SvelteKit 3: the adapter does not set `event.platform`. Import `env` and `waitUntil` from `cloudflare:workers`. Declare plain variables in `src/env.ts`. See [New SvelteKit project](../sveltekit/new-project.md#5-declare-environment-variables-in-srcenvts-sveltekit-3).
- SvelteKit 2: read bindings from `event.platform.env`. Do not use `$env/static/private` or `$env/dynamic/private` for bindings.
- Follow an existing explicit environment wrapper if the project has one.
- Do not assume that Node-only globals, file system access, long-lived process state, or module-level mutable singletons are available in a Worker.
- Declare D1, KV, R2, Hyperdrive, and other bindings in `wrangler.toml`.
- After changing bindings, run the repository’s type-generation command,
  commonly `bun gen` / `wrangler types`.
- Never edit generated `worker-configuration.d.ts` by hand.

## Secrets

Keep secrets out of source and version control. Use Wrangler/project tooling to
configure production secrets; document the variable name and expected purpose
without printing its value.

Do not read `.env` or `.env.keys` while working. Describe required changes and
let the user set the values.

## Related runbooks

- [New SvelteKit project on Cloudflare Workers](../sveltekit/new-project.md)
- [Deploy a SvelteKit app to Cloudflare Workers](deploy.md)
- [Optional environment setup with Varlock and 1Password](../../operations/environment-variables-with-varlock-and-1password.md)
- [Infisical Worker sync and build setup](../../operations/environment-variables-with-infisical.md#cloudflare-workers-and-hosted-builds)
- [D1 + Drizzle + Atlas](d1-drizzle-atlas.md)
- [Cloudflare Workers logs](../../operations/cloudflare-workers-logs.md)
