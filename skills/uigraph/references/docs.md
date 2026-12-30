# Documentation Artifacts

Docs are files attached to a service.

Generated docs live under `.uigraph/docs/`, one or more for each service. Write them from what the code proves: how to run and configure it, its main flows, and its operational behaviour.

Existing repository documents the user picked in `references/confirmation-workflow.md` are added under `docs` at their current path. Never copy, move, or rewrite them, and never copy one into `.uigraph/docs/`.

## Configuration in .uigraph.yaml

```yaml
docs:
  - name: API Guide
    path: .uigraph/docs/api-guide.md
    fileType: markdown
    description: Public API documentation
  - name: Runbook
    path: .uigraph/docs/runbook.pdf
    fileType: pdf
    description: Operational runbook
```

`fileType: video` is an uploaded video file, like an MP4. A narrated video the app plays is not a doc: it has its own `videos:` section, in `references/walkthroughs.md`.

## Doc Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Display name. Used for upsert matching |
| `path` | string | yes | Relative path to file |
| `fileType` | string | no | `pdf`, `html`, `markdown`, `doc`, `txt`, `image`, `video`, `audio`, `other` |
| `description` | string | no | Description |

## Showing Diagrams, Videos and APIs in a Doc

In UIGraph Cloud and self-hosted UIGraph, a Markdown doc can show artifacts of its service by name:

```markdown
A refund goes back to the card that was charged.

[[diagram: Refund Flow]]

[[video: How refunds work]]

Support agents call [[api: createRefund]] and check on it with [[api: GET /refunds/{id}]].

[[diagram: Orders / Checkout Flow]]
```

On a line of its own, an artifact is drawn in full. In a sentence, it is a link.

| Written as | Name to use |
|------------|-------------|
| `[[diagram: Name]]` | `architectureDiagrams[*].name` |
| `[[video: Name]]` | The video's `name` in `videos`, or the `title` in its YAML |
| `[[api: Name]]` | The `operationId`, or the method and path, such as `GET /refunds/{id}`. For GraphQL, the query or mutation. For gRPC, the method. When two APIs of the service have it, `API name / Name` |
| `[[diagram: Service / Name]]` | An artifact of another service, for every kind |

- Use this in docs you write under `.uigraph/docs/`. Never add it to an existing repository document unless the user asks: GitHub and editors show it as typed.
- The local viewer shows it as typed too. Use it only when the project syncs to UIGraph Cloud or a self-hosted gateway, or the user asks for it.
- When a doc describes a flow that has a diagram, show that diagram instead of drawing the flow again in a Mermaid block. Introduce it with a sentence that says what it shows.
- Copy names from `.uigraph.yaml` and the spec files. Name another service's artifact only when you have read that service's config; never guess one.
- Don't put one in a heading, a link or code. It is not shown there.
- Two artifacts of the same kind in a service need different names.

`uigraph-cli sync`, also with `--dry-run`, warns about a name that is not in the config. It cannot check names of other services.

## Content Type by Extension

When `fileType` is omitted, the CLI resolves the S3 content type from the file extension:

| Extension | Content-Type |
|-----------|-------------------|
| `.pdf` | `application/pdf` |
| `.html`, `.htm` | `text/html` |
| `.md`, `.markdown` | `text/markdown` |
| `.doc`, `.docx` | `application/msword` |
| `.txt` | `text/plain` |
| `.png` | `image/png` |
| `.jpg`, `.jpeg` | `image/jpeg` |
| `.gif` | `image/gif` |
| `.webp` | `image/webp` |
| `.svg` | `image/svg+xml` |
| `.mp4` | `video/mp4` |
| `.mov` | `video/quicktime` |
| `.webm` | `video/webm` |
| `.mp3` | `audio/mpeg` |
| `.wav` | `audio/wav` |
| `.ogg` | `audio/ogg` |
| `.m4a` | `audio/mp4` |
| anything else | `application/octet-stream` |

## Upload Behavior

1. CLI computes SHA256 of the file.
2. Calls `v1/sync/service/doc/prepare` with hash and size.
3. Gateway responds:
   - `action: skip` — file unchanged, nothing to do.
   - `action: upload` — returns presigned S3 URL and fileId.
4. CLI uploads to S3.
5. CLI calls `v1/sync/service/doc/complete` with fileId.

## Content Type Mapping for S3 Upload

The CLI resolves content type from `fileType` first, then falls back to the file extension:

| `fileType` | Content-Type |
|---------------|--------------|
| `pdf` | `application/pdf` |
| `html` | `text/html` |
| `markdown` | `text/markdown` |
| `doc` | `application/msword` |
| `txt` | `text/plain` |
| `image` | resolved from extension (default `image/png`) |
| `video` | resolved from extension (default `video/mp4`) |
| `audio` | resolved from extension (default `audio/mpeg`) |

When `fileType` is empty, the extension is used (see "Content Type by Extension" above), defaulting to `application/octet-stream`.

The content type sent to S3 must match what the gateway used when generating the presigned URL, or S3 returns `403 SignatureDoesNotMatch`.
