# Local Mode

The project uses the open source `uigraph` package. The local viewer shows its artifacts, and nothing leaves the user's machine.

## What to offer

The `service` block, APIs, dependencies, architecture diagrams, databases, queries, docs, and maps.

Do not offer test packs, walkthrough videos, cost tags, timeline, ML projects, or CI/CD pipelines: the viewer cannot show them. When the user asks for one by name, say that it needs UIGraph Cloud or a self-hosted UIGraph, and create it only if they still want it. Never ask for `UIGRAPH_TOKEN` or a gateway URL.

## Check

Run `npx --yes uigraph sync` from the repository root. It loads the artifacts exactly like the viewer and adds the project to it. Ignore its hint to run `uigraph generate`. When it fails for a reason that is not an artifact problem, such as the service being defined by another project, tell the user instead of changing artifacts.

## Finish

Open the viewer with `references/local-viewer.md` and give the user its URL.
