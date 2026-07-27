# Anesis stacks

The official stack registry for [**Anesis**](https://anesis-dev.vercel.app).

A stack is a named combination of one
[template](https://github.com/anesis-dev/templates) and a curated set of
[addons](https://github.com/anesis-dev/addons), applied in order. It turns
"scaffold a NestJS app, then add Prisma, then auth, then Swagger, then
validation" into a single command.

## Use a stack

```bash
anesis new my-api --stack nest-saas
```

That scaffolds the stack's template and applies each addon command in sequence.
Browse them all at
[anesis-dev.vercel.app/stacks](https://anesis-dev.vercel.app/stacks), or build
one interactively in the [stack builder](https://anesis-dev.vercel.app/builder).

## Available stacks

| Stack | Template | Addons |
| --- | --- | --- |
| `react-spa` | `react-vite-ts` | `tailwind`, `react-router`, `tanstack-query`, `prettier` |
| `next-web` | `next` | `tailwind`, `tanstack-query`, `zustand`, `prettier` |
| `nest-saas` | `nest-express` | `nest-prisma-v7`, `nest-auth-jwt`, `nest-swagger`, `nest-validation` |
| `rust-api` | `axum` | `axum-error`, `axum-tracing`, `axum-sqlx` |

**React SPA** — React + Vite + TypeScript with Tailwind CSS v4, React Router,
TanStack Query and Prettier.

**Next.js Web App** — Next.js App Router with Tailwind, TanStack Query behind a
client `Providers` component, Zustand and Prettier. No router addon: Next brings
its own.

**NestJS SaaS Starter** — a NestJS backend with Prisma, JWT auth, Swagger docs
and request validation.

**Rust API** — Axum with a shared `AppError`, request tracing, and a SQLx
PostgreSQL pool whose migrations run at startup. Needs a reachable
`DATABASE_URL` to boot.

## What a stack is

One directory, one manifest: `stacks/{stack-id}/anesis.stack.json`.

```jsonc
{
  "$schema": "https://anesis-server.onrender.com/schema/anesis.stack.schema.json",
  "schema_version": "1",
  "id": "nest-saas",              // must match the directory name
  "name": "NestJS SaaS Starter",
  "description": "...",
  "version": "1.0.0",
  "author": { "name": "Maksym Zhuk", "github": "anesis-dev" },
  "template": "nest-express",     // a template name from the registry
  "addons": [
    { "id": "nest-prisma-v7", "command": "install" },
    { "id": "nest-auth-jwt",  "command": "install" },
    { "id": "nest-swagger",   "command": "install" },
    { "id": "nest-validation", "command": "install" }
  ]
}
```

Each entry in `addons` names an addon and one of its commands. Order matters —
addons are applied top to bottom, so anything with a `requires` dependency must
come after what it depends on. An optional `inputs` object per entry supplies
answers to that addon's prompts so the whole stack can run unattended.

Stacks are versioned: publishing a new `version` adds a release rather than
replacing the old one, and listings show the latest with a version count.

## Applying a stack is non-interactive

`--stack` implies `--yes`, so prompts take their defaults: an addon that would
have asked before overwriting a file you already have keeps your file instead.

Shell execution is the exception. `--yes` does **not** cover an addon's `run`
steps — those need an explicit `--allow-run` (or `ANESIS_ALLOW_RUN=1`), because
consenting to defaults is not the same as consenting to run code from a registry
entry. A stack containing a `run` step therefore stops and says so rather than
executing it quietly. Review a stack's addons before applying one you did not
write.

## Contributing a stack

You do not need write access here. Publish from your own repository, which must
have `anesis.stack.json` at its root:

```bash
anesis stack publish https://github.com/<you>/<repo>
```

To add one to this registry, open a pull request. CI validates every manifest
against the published JSON Schema — including that the template exists and that
each `addons[].command` is a real command on that addon.

Full guide:
[Creating stacks](https://anesis-dev.vercel.app/docs/stacks/creating).

## License

The contents of this repository are licensed under the
[Apache License 2.0](./LICENSE).

The Anesis CLI itself is licensed separately, under the
[PolyForm Noncommercial License 1.0.0](https://github.com/anesis-dev/anesis-cli/blob/main/LICENSE.md).
That license covers the tool, not what you build with it.
