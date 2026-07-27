# Security Policy

This repository holds the stacks the Anesis CLI scaffolds from: a template plus an ordered list of addons.

## Reporting a problem

**Do not open a public issue.** Use GitHub's private vulnerability reporting:
[Security → Report a vulnerability](https://github.com/anesis-dev/stack/security/advisories/new).

## What is in scope

- A stack that lists an addon its description does not mention. A stack applies
  every addon it names non-interactively, so an unexpected entry is the main way
  this repository could be abused.
- A stack whose pinned `inputs` change what an addon does in a way its own
  description does not cover.
- A stack whose `anesis.stack.json` claims to be something it is not.

## What is not

- **Vulnerable dependencies in a scaffolded project.** Report those to the
  dependency's own maintainers.
- **What the referenced addons do.** Report those against
  [anesis-dev/addons](https://github.com/anesis-dev/addons/security/advisories/new).

## Related

- CLI, including the addon `run`-step trust model:
  [anesis-cli/SECURITY.md](https://github.com/anesis-dev/anesis-cli/blob/main/SECURITY.md)
- Registry API: [anesis-server](https://github.com/anesis-dev/anesis-server/blob/main/SECURITY.md)
