# AI SaaS Infra Original Source Baseline

This public repository is an immutable baseline attestation for the private
`aisaasinfra/aisaasinfra` development repository.

It intentionally does **not** contain commercial brand work, private environment
files, customer data, credentials, or future proprietary source changes.

## What This Repository Proves

The private integration repository reached an original-source deployment
baseline at:

```text
aisaasinfra/aisaasinfra
commit: 3c09959660f45ba547fb2bb1c7d42559d9c550a1
subject: chore: add source baseline deployment
```

That baseline means the blue-box application components were deployable from
locked original upstream source, without brand customization:

- HotGo
- HotGo Web
- Vben Admin
- NewAPI
- Pi Agent
- LobeHub
- LibreChat
- CoAI

Infrastructure dependencies such as MySQL, Redis, PostgreSQL, MongoDB,
Meilisearch, RustFS, SearXNG, and LibreChat RAG API remain pinned runtime
dependencies rather than brand-owned application source.

## Protected Refs

This repository uses GitHub public-repository rulesets to protect:

```text
branch: baseline/original-source-deploy
tag:    original-source-deploy-2026-06-01
```

The rulesets block deletion and non-fast-forward updates for those refs.

## Why This Is Public

GitHub Free does not provide branch protection or repository rulesets for
private repositories. Public repositories can use those protections for free.

Therefore this repository stores only public-safe baseline evidence, while
private development continues in `aisaasinfra/aisaasinfra`.

## Files

- `baseline-manifest.json`: machine-readable baseline record.
- `source-lock-summary.md`: human-readable upstream lock summary.
- `VERIFY.md`: verification commands for maintainers with access to the private
  integration repository.

