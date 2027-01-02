---
name: uigraph
description: Plans and generates UIGraph artifacts, syncs them to the local viewer, UIGraph Cloud, or a self-hosted gateway, starts, opens, stops, kills, restarts, or checks the local UIGraph viewer, and launches Lens reviews. Use for any request about UIGraph, including `.uigraph.yaml` and `.uigraph/` artifacts, walkthrough videos, pages on UIGraph Hub, the local viewer, `uigraph` or `npx uigraph` commands, syncing, and Lens.
---

## Task

Pick the task from the user's request and read its reference before acting. When the request matches no task, ask what they want to do with UIGraph.

Before creating or editing any `AGENTS.md` or `CLAUDE.md`, including `.uigraph/AGENTS.md`, follow the [Agent Instructions approval step](references/artifact-generation.md#agent-instructions). Approval to generate artifacts or select a mode does not cover these files.

- **Create or update artifacts,** such as diagrams, APIs, database schemas, docs, test packs, and maps: [references/artifact-generation.md](references/artifact-generation.md).
- **Plan, write, or change a walkthrough video,** including its brand and design:
  [references/walkthroughs.md](references/walkthroughs.md).
- **Make a launch, announcement, promo or pitch video,** or any video with designed motion:
  [references/canvas-videos.md](references/canvas-videos.md).
- **Put a public repository on UIGraph Hub,** `hub.uigraph.app`: [references/hub.md](references/hub.md), then the first task above.
- **Sync artifacts:** [references/sync.md](references/sync.md).
- **Start, stop, restart, or check the local viewer:** [references/local-viewer.md](references/local-viewer.md).
- **Run a Lens review:** [references/lens.md](references/lens.md).

## Mode

UIGraph comes as two products that read the same files. Settle which one the project uses before you create artifacts, make a video, or sync, then read that mode's file and follow it wherever another reference says "the mode's file".

- **Local:** the open source viewer on the user's machine. [references/local.md](references/local.md).
- **Enterprise:** UIGraph Cloud or a self-hosted UIGraph. [references/enterprise.md](references/enterprise.md).

A third mode is only for when the user asks for it:

- **Hub:** a public page on UIGraph Hub for an open source repository. [references/hub.md](references/hub.md). Use it only when the user names the hub. Never offer it, never ask about it, and never infer it, not even from a public repository.

When the user did not ask for the hub, take the first of these that answers it:

1. What the user says, now or earlier in the conversation.
2. The `Mode:` line in `.uigraph/AGENTS.md`.
3. The repository: a CI pipeline that runs `uigraph-cli`, or a `.uigraph.yaml` with `testPacks`, `videos`, `costTags`, `timeline`, or `ml`, means enterprise.
4. Otherwise ask the user, before you explore the repository. When the UIGraph MCP is connected, put enterprise first and recommend it.

Ask about mode at most once. When `.uigraph/AGENTS.md` exists without a `Mode:` line, or with one the user has just overruled for good, propose saving the mode through the [Agent Instructions approval step](references/artifact-generation.md#agent-instructions). Use the selected mode for the current task regardless of whether the user approves saving it. A request to open the viewer or run Lens needs no mode, and does not change it. Hub mode is never saved as the `Mode:`.

**Files that are already public.** When `.uigraph.yaml` has a `hub:` line other than `hub: false`, whatever you write goes on a public page once it is merged. In any mode, first read "What you may use" in [references/hub.md](references/hub.md#what-you-may-use) and follow it, and tell the user that the change will be public.

Never add a `hub:` line, or change one, outside hub mode, unless it is to set `hub: false` at the user's request.

## Questions

Ask the user every question through your agent's question tool, such as `AskUserQuestion` in Claude Code or `request_user_input` in Codex, whenever one is available. There is no exception. Write a question as plain text only when no such tool exists.
