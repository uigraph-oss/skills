# Enterprise Mode

The project uses UIGraph Cloud or a self-hosted UIGraph. Both take artifacts from `uigraph-cli` and differ only in the address, so everything here applies to both.

## What to offer

Everything in `references/local.md`, and also test packs, walkthrough videos, cost tags, timeline, and ML projects, each under the conditions its own reference sets.

## Check

Run both from the repository root. Neither needs a token, and neither sends anything to UIGraph.

1. `npx --yes uigraph@latest check` reads every API spec, diagram, database schema, query, and map, and reports the ones that are broken. It skips SQL it cannot parse, so compare the number of tables it prints for each database with the schema file, and fix the statements it missed. If it answers `Repository not found` with a path ending in `/check`, the published version does not have the command yet: check those files by reading them, and say in your summary that this check could not run.
2. `uigraph-cli sync --dry-run` checks the sections that the first command ignores: `testPacks`, `videos`, `costTags`, `timeline`, and `ml`. Run it again with `--config .uigraph/services/<service-name>.yaml` for each other service. It does not look inside specs, diagrams, or schemas, so passing it alone proves little. When `uigraph-cli` is not installed, use its Docker image as `references/ci-cd-integration.md` shows. When Docker is missing too, do not install anything without asking: say in your summary that this check could not run.

A video has its own checks in `references/walkthroughs.md`.

Never check with `npx uigraph sync`, which adds the project to the local viewer.

## Finish

Do not start or open the local viewer. Tell the user the artifacts are ready to sync, and sync only when they ask, with `references/sync.md`.
