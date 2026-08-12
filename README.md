# soleur-marketplace

The distribution channel for the [Soleur](https://soleur.ai) plugin for Claude Code.

## Install

```bash
claude plugin marketplace add jikig-ai/soleur-marketplace
claude plugin install soleur@soleur-marketplace
```

## Why this repo exists

The plugin's source of truth is [`jikig-ai/soleur`](https://github.com/jikig-ai/soleur),
under `plugins/soleur`. That repository is a monorepo — large enough that adding it directly
as a marketplace exceeds the Claude Code CLI's default 120 s git clone timeout, and a failed
refresh can leave the local checkout unusable.

This repository holds only a marketplace manifest. Its plugin entry uses a `git-subdir`
source, so installing materialises **the plugin subtree alone** — measured at ~10 MiB in
~37 s, against ~181 MiB of history for the full repository.

## Editing `.claude-plugin/marketplace.json`

This file is hand-maintained and load-bearing. It is not generated, and a release publishes
nothing here — releases and distribution are deliberately decoupled.

**Do not add a `version` key to the plugin entry.** Its absence is a functional requirement,
not a stylistic one. `claude plugin update` compares **version strings**. With no `version`
key the CLI records the plugin's **commit SHA** as its version, so the string changes with
every commit and the comparison detects the update. Add a constant `version` and the string
never changes, so the comparison always comes back equal — the update short-circuits, reports
"already at the latest version", and exits 0 having delivered nothing. That is the exact
defect this channel was created to fix
([jikig-ai/soleur#7471](https://github.com/jikig-ai/soleur/issues/7471)).

The entry is also deliberately **unpinned** — no `ref`, no `sha`. A constant pin is a frozen
sentinel wearing different clothes.

Treat any edit here as a deliberate change to the plugin's shape, not routine maintenance.
This repository has no CI and no review; a scheduled drift check in `jikig-ai/soleur` is the
only guard, with up to 24 h detection latency.

## License

Business Source License 1.1 — see [LICENSE](./LICENSE). The plugin itself is licensed in its
source repository.
