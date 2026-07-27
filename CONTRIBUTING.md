# Contributing a stack

A stack is a template plus an ordered list of addons with pinned inputs —
everything `anesis new my-app --stack <id>` needs to produce a working project in
one command.

## Before you start

Open an issue first. A stack is a curation decision, not just a file.

Security problems: see [SECURITY.md](SECURITY.md).

## Layout

```
<stack-id>/
  anesis.stack.json
```

That is the whole thing. The template and every addon must already exist in
[`templates`](https://github.com/anesis-dev/templates) and
[`addons`](https://github.com/anesis-dev/addons) — `registry-lint` verifies both,
and that each named `command` actually exists on the addon it names.

## Order matters

Addons are applied top to bottom, non-interactively. If one addon `requires`
another, the required one has to come first, or the apply fails partway through.

The [stack builder](https://anesis-dev.vercel.app/builder) checks this for you
and can export a valid `anesis.stack.json`.

## Pinned inputs

`inputs` fixes an addon's answers so the stack is reproducible. Only pin what the
stack actually depends on; leave the rest to the addon's own defaults so it can
evolve.

## Before opening a PR

```bash
# From a checkout that also has ../templates and ../addons alongside:
registry-lint ../templates ../addons .

# And end to end:
anesis new /tmp/stack-check --stack ./<stack-id>/anesis.stack.json --yes
```

## License

Contributions are licensed under Apache-2.0, per [LICENSE](LICENSE).
