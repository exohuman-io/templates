# ExoHuman Templates

Agent and system templates for [ExoHuman](https://exohuman.cc) users.

## Structure (growing)

```
agent-templates/    # ready-to-instantiate agent definitions
system-templates/   # system manifests and starter stacks
```

## Use a template

Templates are installable from your instance's Library. This repository is the public, community-facing mirror: browse, fork, improve, and open a PR.

## Contribute

1. Fork → branch → change → PR
2. Templates must be self-contained (no secrets, no absolute paths)
3. English ids/keys; human copy can be localized

## Registry

`registry.yaml` lists the published starter templates (one repo each, `template.yaml` at the root). Instances on the product default fetch it from the vendor registry feed; this copy is the community-visible source of truth.

| Template | What it does |
|---|---|
| [Sage](https://github.com/exohuman-io/template-sage) | Strategic advisor — synthesis, recommendations, frameworks |
| [Scout](https://github.com/exohuman-io/template-scout) | Market research analyst — trends, competitors, opportunities |
| [Scribe](https://github.com/exohuman-io/template-scribe) | Content writer — reports, proposals, deliverables |
| [Personal assistant](https://github.com/exohuman-io/template-personal-assistant) | Everyday point of contact for work and specialists |
