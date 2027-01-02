# Walkthrough Videos

For a video on UIGraph Hub, read "Videos and tutorials" in `references/hub.md` first. Images, looks, and brand work differently there.

A walkthrough is a narrated video that explains one flow, mostly with the repository's own
artifacts. A scene that names a diagram, an endpoint or a table holds no picture: it is drawn from
that artifact every time the video is made. Rename a component and the next
render shows the new name.

Write one when the user asks for a video, a walkthrough, a narrated explanation, or a tour of a
flow. Offer one unasked only for a flow with a diagram. When asked for one where the flow has no
artifacts, build it from template scenes with what the repository and the user state.

For a launch, an announcement, a promo, a pitch, or a page worth showing off, make a designed video
instead, with free-form motion: read [canvas-videos.md](canvas-videos.md).

When priorities pull apart, facts and what the user asked come first, then the brand, then the
design defaults below.

## Ask, then show a plan

1. Read the flow in the repository, and the artifacts a video could show.
2. Ask only for what the video can't be made well without and you couldn't find, like numbers,
   screenshots, who it's for when that's unclear, or a brand asset they want. One question at a
   time, two at most, each with 2 to 4 short choices.
3. Find the idea (see [Find the idea](#find-the-idea)) before choosing any template.
4. Show the plan and wait for a yes: the title, the idea in a sentence, the brand it will use,
   and one line per scene saying what it shows and covers.
5. Write the file, check it, and list it in `.uigraph.yaml`, along with any artifact it shows
   that isn't listed there yet.

When the user has already authorized creation and supplied enough detail, proceed with the
brief and state any assumptions. A small change to an existing video needs no separate plan.

## Where the file goes

Anywhere in the repo; `.uigraph/videos/<name>.yaml`, beside the artifacts it explains, is a good
default. List its path under the top-level `videos:` section of `.uigraph.yaml`, like a diagram or a
doc:

```yaml
videos:
  - .uigraph/videos/login-and-sso.yaml
```

The CLI names the video by its `title:`. Videos are not `docs:` entries, and a file that is not
listed reaches nothing.

Keep a video in one file. When its scenes are drawn by hand, with `canvas` or templates of its own,
keep the drawing in a second file, listed the way a diagram's context is, so the story stays
readable:

```yaml
videos:
  - path: .uigraph/videos/refund/video.yaml
    designPath: .uigraph/videos/refund/design.yaml
```

`video.yaml` has the story. Every word and number people see goes in the scene's `vars:`, and each of
those scenes has an `id`:

```text
title: One refund, one click
thumbnail: 6
scenes:
  - id: arrives
    template: canvas
    say: "A refund request arrives."
    vars:
      headline: A refund, asked for
```

`design.yaml` has only the look: `style:`, `templates:`, and under `scenes:` what each scene draws,
by that `id`. It reads the words from the video, and has none of its own:

```text
scenes:
  arrives:
    camera: { zoom: 1.1 }
    nodes:
      - { text: = vars.headline, x: 960, y: 540, anchor: center, size: 120 }
```

A canvas scene with nothing in the design file is an error, and so is a field written in both.

One video explains one flow. Checkout, sign-in, a deploy. A user who needs the whole system needs
a map, not a film.

## The file

```yaml
walkthrough: login-and-sso          # required. lowercase, numbers, dashes
title: How login and single sign-on work   # required
description: What happens between "Sign in" and a session.
uses:                               # the artifacts, by their names in the repo
  diagram: login-and-sso
  api: uigraph-api
  db: uigraph
  services: [UIGraph Gateway]       # only for a flow that crosses services; see below
scenes:                             # required, at least one
  - diagram: { focus: [User, Session handler, Postgres] }
    say: Three parts are involved when someone signs in with a password.
```

An opening card is always generated, from `intro`, else `description`, else `title`, so don't
start with a `title` scene. A closing card is optional: `recap:` (up to 6 short lines) or `outro:`
(what is said over them) adds one. Use it when the points are worth repeating, and leave both out
when the last scene already lands the ending.

`uses:` names the default artifact for every scene. A scene that needs a different one sets `api:`
or `db:` on itself.

## A flow that crosses services

Only artifacts from this repo's own service are available by default, because that is the service
the video is saved under. A flow that crosses a boundary -- a request arriving at the gateway and
ending in this service's database -- names the other services it needs:

```yaml
uses:
  services: [UIGraph Gateway]
  diagram: request-lifecycle
```

Use the service's name as the workspace has it (`service.name` in its own `.uigraph.yaml`); a slug
like `uigraph-gateway` is matched too. This service is always loaded and always comes first, so you
never list it, and a name two services share -- a `users` table in both -- resolves to this
service's. Artifact names stay plain: there is no `service/artifact` form.

One thing you cannot check from here: whether those names exist. They are in another repo, so
`uses.services` is the one place a name you cannot verify is allowed. Name a service you have seen
in the workspace, and keep the list to the services the flow genuinely passes through.

Diagrams follow the same rule: the player has only the diagrams linked to these services. A
diagram of this service can draw another service's components without `uses.services`, but a
diagram, endpoint or table that belongs to another service needs it.

## Scene kinds

**One scene shows one thing.** A scene with two kinds is an error that says to split it.

| Key | Reads | Write it as |
|---|---|---|
| `diagram` | a synced architecture or sequence diagram | a name, or `{ name?, focus?, highlight?, trace?, messages?, draw? }` |
| `endpoint` | the OpenAPI, GraphQL or proto spec | `POST /api/v1/orders`, `mutation createOrder`, `OrderService/CreateOrder` |
| `table` | the database schema | the table name, with `highlight: [col, col]` |
| `template` | nothing — a built-in or workspace template | see [Templates](#templates) |

Don't use the map kinds `frame`, `journey` and `changes`: the workspace player doesn't load maps,
so they play as placeholder cards. Show screens with the `screenshot`, `demo` or `gallery`
templates.

### Where screenshots come from

An `image` is an https link, a base64 `data:` URL, or `asset:<id>`: an image already uploaded to
the workspace, which the API serves to the player and the render worker. Prefer `asset:`. A link
the user gave works too, and `data:` URLs make the file large.

The repository's own screenshots become assets by syncing them as map frames: every frame image is
stored as the asset `frame_<frameId>`. So, to show the app's screens in a video:

1. Add the screenshots as frames of a map in `.uigraph.yaml` (see
   `references/maps-frames-focalpoints.md`) and sync them.
2. Get each frame's ID with the MCP's `list_maps` and `get_map`.
3. Reference it in the scene as `image: asset:frame_<frameId>`.

`steps` boxes on a `screenshot` scene (`zoom`, `highlight`, `marker`) are fractions of the image,
from 0 to 1, as `[x, y, width, height]`.

Every scene also takes `say`, and optionally `id`, `title`, `transition`, `layout`, `style`.

### Moving the camera on a diagram

This is what makes a diagram scene worth watching. Without one of these the whole diagram sits
still on screen while the voice talks past it.

```yaml
- diagram: { focus: [User, Session handler, Postgres] }   # zoom to these nodes
- diagram: { messages: 1-5 }        # a sequence diagram's messages, 3 or 2-5
- diagram: { highlight: [Postgres] }                      # point at them in place
- diagram: { trace: [Browser, API, Postgres] }            # follow a path, 2+ nodes
- diagram: { draw: page }           # as the Diagrams page draws it, not animated
```

Use several scenes on one diagram, each moving somewhere new, rather than one scene with a long
`say`.

### Pointing at fields

`highlight` on an `endpoint` or `table` scene names the columns, parameters or fields to pick out:

```yaml
- table: user_sessions
  highlight: [token_hash, expires_at]
  say: Each session is a row here. Only a hash of the token is stored.
```

### Showing a real call

`example:` on an endpoint scene names a synced API test case by its title, and the scene shows that
call's real request and response instead of the spec's shape.

## Writing the narration

`say:` is spoken, not read. This is where first attempts go wrong, because the habits of good
written documentation work against you.

- **Short sentences.** One clause where you would write two.
- **No bullet grammar.** A list read aloud sounds like a list read aloud.
- **No "as you can see".** The viewer can see. Say the thing.
- **Spell out what a voice would stumble on.** "a four-oh-one", not "a 401".
- **Never narrate the artifact.** "This diagram shows the login flow" wastes the scene. Say what
  the flow does.

**Narration sets the pace.** A scene is as long as its line takes to speak: roughly
`0.5s + words ÷ 160 × 60 + 0.9s`. So 25 words is about 11 seconds, and the way to lengthen a scene
is to say more, not to set `duration`.

Aim for **20 to 35 words a scene**. Over 45 is a warning ("a lot for one scene"); split it. A whole
walkthrough of **6 to 8 scenes** lands around 90 seconds, the right length unless the user wants another.

Setting `duration` by hand is almost always wrong: too short and the compiler warns that the voice
will be cut off, too long and the screen sits silent.

## Brand and style

Start from the workspace's default style, which a video gets by setting nothing. When the user
wants another brand or look, use the first of these that fits:

1. A saved workspace style, by its ID (`video: { style: <id> }`, or `<id>:<variation>`).
   Resolve the ID with `list_video_styles` or the Catalog.
2. A built-in look in Studio or Cloud (`video: { style: blueprint }`). Built-in choices are
   `graphite`, `clean`, `aurora`, `blueprint`, `minimal`, `cinema` and `bright`.
3. A one-off brand in the video file, using the supplied colours, fonts and logo. Select a built-in
   style with `video.style` as the base so the workspace's default kit stays out of this video.

For standalone rendering, select a built-in look with `video.look` or apply a local brand
file with `uigraph-video lint --workspace <brand.yaml> <video.yaml>` when linting. The app
and updated MCP validator resolve workspace references under `video.style`.

For a reusable kit, use the approved logo and opening image. In the updated Studio, upload
the logo or choose **Use workspace logo** when it is appropriate. Add approved cover art
under **Title card image** and choose **Beside text** for a separate headline surface. If
there is no approved logo, leave the logo position clear.

The CLI syncs no style or template file, so a brand that many videos share belongs in
**Catalog → Video templates** as a style, and a brand for this video belongs in this file. The
cascade, later winning:

```
engine defaults → built-in look → workspace style → variation → this file → template → scene
```

Brand goes at the top of the file. Don't put colours on single scenes; UIGraph's checker flags
them. A logo needs its image, as a direct https link or a data URL, and where it shows; `show: all`
puts it on every scene, the opening card included. It has to read on each background it lands on,
so leave out `layout: bold` when the logo is the brand colour.

To mix dark and light scenes, give the video one tone and make templates for the other from
built-in ones with `from:`. Switch tone where the story turns, and set every colour role shown
here so text stays readable:

```yaml
brand:
  name: Acme
  logo: https://example.com/logo.svg
style:
  logo: { show: all, position: top-left, height: 56 }
  background: { kind: solid }
  colors:
    { background: '#101418', surface: '#1b2128', border: '#2c343d', text: '#f7f7f7', muted: '#aab2bd', primary: '#f97316', onPrimary: '#101418' }
templates:
  light-flow:                 # use as `template: light-flow`, with flow's fields
    from: flow
    style: &light
      background: { kind: solid }
      colors:
        { background: '#ffffff', surface: '#f4f5f7', border: '#dfe3e8', text: '#14181d', muted: '#59636e', primary: '#c2410c', onPrimary: '#ffffff' }
  light-line:                 # a big line of text: `title` is its field
    from: title
    style: *light
```

`from:` takes built-in templates only, so diagram, endpoint and table scenes and the seven moments
stay in the video's tone. For a moment in the other tone, use `from: title` for a line or
`from: delta` for a number that moved. Darken a pale brand colour where it's text on white. The
colours above only show the syntax.

## Direct the video for its audience

Choose the audience, what they should know or do afterward, and the evidence that proves it.
Give each scene one focal point. For a series, start from an approved example, carry over its
style and pacing, and verify each fact against the new source.

- **Executive:** show the evidence for the decision, then name the decision and owner.
- **Brand lead:** review the logo and opening, plus one dense scene for legibility and contrast.
- **Launch marketer:** show the buyer-visible change with `compare` and two actual screenshots.
- **Educator or support lead:** show the controls and the success state with `screenshot` or
  an explicit `template: journey` using supplied images.
- **Engineer or technical writer:** follow the handoff with a synced diagram, an `endpoint`,
  a `sequence`, or a `record` connected to the relevant schema.

## Find the idea

Videos come out alike when each is written from the same outline: a bold line, a diagram, a list,
a bold line. An idea is what makes this one worth watching, and it decides the scenes.

1. **Pick one real case** from the repository or the user: a request, an order, a ticket, a
   release. Follow that rather than describing the system in general.
2. **Name the obvious version** in a sentence, the one any video on this subject would be. Don't
   make that one.
3. **See what's been done.** Read the newest files in `.uigraph/videos/`, and with the MCP
   connected the workspace's three newest videos (`list_videos` puts the newest first, `get_video`
   gives the YAML). Note each `# idea:` line, how it opens and how it ends.
4. **Think of three ideas that work differently**, each from another row here, and say what the
   viewer would see in each:

   | Approach | What the video does |
   |---|---|
   | `follow-one` | Stays with one thing from start to finish. Each scene is where it is now and what changed about it. |
   | `mystery` | Opens on a symptom or a question. Each scene adds a clue or rules something out, and the answer comes late. |
   | `clock` | Tells one event in order of time, each scene a moment in it. Needs real times. |
   | `two-sides` | Shows the same moment from two sides, like the customer's and the system's. |
   | `without-it` | Shows the case going wrong, then the same case again with the fix in place. |
   | `zoom` | Starts wide and moves closer until one row, field or line explains everything, or the reverse. |
   | `adds-up` | Builds one thing, scene by scene, until it's complete: a record, a total, a checklist. |
   | `one-decision` | Leads to a single fork, then shows where each way goes. |

5. **Choose the one this subject suits best** that the newest videos didn't use. If your first
   thought won, check it's the best and not only the first.
6. **Write it down** under the first line of the file, so the next video can be different:

   ```yaml
   walkthrough: login-and-sso
   # idea: zoom. From two ways in, down to the one row they both end at.
   ```

The idea arranges facts; it never adds any. Without real times there's no `clock`, and without a
real incident there's no story about one.

## Shape the scenes

- **Join the scenes with "so", "but" or "then".** Say one of them between each scene and the next.
  Where only "and also" fits, it's a list: cut a scene, or reorder them until one causes the next.
- **Give it one turn**, the scene where something changes or is settled, and make that the
  strongest scene. `layout: bold`, a new tone or a `zoom` belongs there and in few other places.
- **Open inside the case**: the request arriving, the error, the number, the diagram already
  moving. An opening card made from `intro` comes first, so a `statement` right after it repeats
  what the card just said. Don't open on a list.
- **End where it began, changed**: the same thing the first scene showed, now finished, fixed or
  understood. Opening and closing on a `statement` is the shape most videos have already. With a
  `recap`, no `summary` scene as well.
- **One lead per scene.** Decide what the eye should land on. The rest supports it or goes: point
  with `highlight`, `focus` or `when:`, and leave out items nobody needs to read.
- **Pick the scene that acts out the point.** Cover the words: would the shape alone still say
  what happens? If not, use another. Requests, redirects, callbacks, tokens and events passing
  between parties are a `sequence`, not a `flow`. Moments are for real ones: `stat` for a number
  that matters, `before-after` for a change, `quote` for someone's words.
- **Show something in at least half the scenes**: a diagram, endpoint, table, code, sequence or
  data scene, whenever the repository has one.
- **Show numbers as data**: `dashboard` for several, `chart` over time, `breakdown` for parts of
  a whole, `funnel` for stages, `goals` against targets, `delta` for one that moved. `delta` works
  out the change and prints it ("3× faster"), so give it the same measure twice, never two
  different things.
- **Change the pace.** Follow a dense scene with a quiet one. Avoid the same template twice in a
  row (walking one diagram across several scenes is fine, as are a how-to's consecutive steps) and
  use `bullets` at most twice. Never drop or merge real content for variety.
- **Move for a reason.** `zoom` goes into a detail, `slide` goes to the next step, `fade` changes
  the subject. Leave the rest as they are.
- **Choose the thumbnail**, as [below](#choose-the-thumbnail). It decides whether anyone presses
  play.
- **Only use facts and numbers the repository or the user states**, exactly. Never estimate, fill
  in a value or make up a quote.

By purpose: an explainer should leave the viewer able to explain it to someone else. A how-to
gives each step its own scene, in order, with a `callout` where there's a real warning. A pitch
opens on the problem or the result and shows the product doing the work.

A `step` scene acts its step out, and fills what you leave empty with its own claims, like "All
checks passed" or "Proof attached to the record". So use one only with the true detail its kind
draws: `collect` a `field` with its value, `decide` its `choices`, `check` its `evidence`, `action`
its `result` (it also says the viewer runs it), `verify` its `result` (it also says verified). For
any other step use a `statement`, or a `from: title` line, with `eyebrow: Step 2 of 4`.

These vary a single scene without touching the brand:

| Key | Values | Use it for |
|---|---|---|
| `layout:` | another of the template's layouts | `stat`, `quote`, `announce` and `statement` each take `left` and `bold`; `checklist` takes `split` |
| `style: { layout: { step: … } }` | `left`, `right`, `center`, `stacked` | moving the visual on step and image scenes; alternate sides |
| `style: { motion: { enter: … } }` | `slide`, `rise`, `scale`, `fade` | changing how things come in |
| `style: { background: { kind: … } }` | `grid`, `dots`, `aurora`, `gradient` | setting one or two moment scenes apart |
| `transition:` | `zoom`, `slide`, `fade` | the start of a new part: zoom into a diagram or a key number |

```yaml
- template: statement
  text: Every session expires after thirty days.
  layout: bold
  transition: zoom
  style: { background: { kind: grid } }
  say: One rule covers both paths, and it is the thing to remember.
```

`layout: bold` turns a scene onto the brand colour. Keep it for one or two moments in a video.
A layout a template does not have is a warning that lists the ones it does.

## Choose the thumbnail

The Library, link previews and the player show one picture until someone presses play. Without
`thumbnail:` it's picked from the scenes. Choose it yourself, in one of these ways:

```yaml
thumbnail: 21 # the video's own frame at 21 seconds
```

```yaml
thumbnail: # a cover, drawn in the video's style. Any template works, `canvas` too
  template: title
  title: Refunded in minutes
```

```yaml
thumbnail: ./cover.png # a picture beside the video. 1280 × 720 is a good size
```

- **A strong frame is best** when the video has one: the scene that shows the idea, once everything
  in it has arrived. `uigraph-video timeline <video.yaml>` prints when each scene starts.
- **Design a cover** when no frame says what the video is about. Show the result, the number or the
  screen it's about, with at most six large words that don't repeat the title: the title is already
  written next to it.
- **Judge it small.** In the Library it's about 300 pixels wide. The MCP's `get_video_stills` shows
  it for a saved video. If you couldn't read it at that size, change it.

## Templates

Where an artifact can carry the scene, show the artifact: its picture is real. Templates carry the
rest, and the moments that make a video worth watching.

The seven moments, with their fields (`?` is optional):

| Template | Fields | For |
|---|---|---|
| `statement` | `text`, `eyebrow?` | the idea to open on or to remember |
| `stat` | `label`, `value`, `change?` | a number that matters |
| `before-after` | `title`, `before: [...]`, `after: [...]` | a change |
| `quote` | `text`, `by?` | someone's real words |
| `announce` | `title`, `text?` | something new |
| `checklist` | `title`, `items: [...]` | things to have or check |
| `pair` | `title`, `left`, `left_text`, `right`, `right_text` | two options or sides |

```yaml
- template: sequence
  title: Signing in
  actors: [Browser, API, Postgres]
  messages:
    - { from: Browser, to: API, text: Sends the password, when: browser sends }
    - { from: API, to: Postgres, text: Looks the user up, when: looks the user }
  say: The browser sends the password, and the API looks the user up before it trusts anything.
```

A `when:` is a few words from that scene's `say`, so the item lands as they are spoken.

The other built-ins include `flow`, `step`, `bullets`, `callout`, `code`, `terminal`,
`screenshot`, `decision`, `chart`, `delta`, `incident`, `trace`, `states`, `access` and
`error-budget`. With the UIGraph MCP connected, `video_authoring_guide` has each one's fields and
an example. The updated renderer supports `request-path`, `service`, `impact`, and `api-change`
as explicit `template:` scenes in walkthroughs. If an older renderer rejects the scene
because fields collide with artifact shorthand, use a supported scene such as `diagram` or
`sequence`.

With the updated MCP connected, call `list_video_templates` with the selected `style_ref` to
discover custom scene IDs, required fields, and layouts from the workspace and kit.

A workspace can add six packs of templates: `onboarding`, `releases`, `incidents`, `security`,
`sales`, `support`.

For a shape none of these has, a template built from blocks must be made in **Catalog → Video
templates → New template**, or with the MCP's `create_video_template`. Inside a video file only
`from:` templates work.

## When an artifact is missing

A scene naming something that does not exist becomes a plain card carrying a warning with the file
and line, and the rest of the video still plays. Such names are warnings, so linting still exits 0
with them. The messages say what to fix:

- `There's no diagram called "checkout". Check .uigraph/diagrams.`
- `"users" has no column called "ghost".`

Treat every one as a mistake in the file, not an acceptable gap. Only name artifacts you have read
in `.uigraph.yaml` and under `.uigraph/`.

## Check it before you finish

`uigraph-cli sync` doesn't check what is in a video, and the local viewer (`npx uigraph`) doesn't
play videos, so a broken file syncs clean and fails when someone plays it. Run the linter from
`@uigraph-oss/video-cli` (on GitHub Packages) on it:

```sh
uigraph-video lint .uigraph/videos/<name>.yaml
```

The CLI checks the file and the artifact names it can load from the repository. Verify
references reached through `uses.services` against the other synced services.

With the UIGraph MCP connected, pass the walkthrough YAML to `validate_video` before saving.
When the tool schema exposes `service_id` and `doc_id`, give the owning service ID for a new
video or the video document ID for an existing one. This lets the workspace-aware validator
check synced diagrams, endpoints and tables. With the earlier validator, check synced artifact
names separately. Attach a new video to its owning service using `create_video` with
`service_id`.

Then look at it: the opening, the turn, a dense scene and the ending. The MCP's `get_video_stills`
gives you a picture of each scene of a saved video, or of any times you name; without it, use the
UIGraph watch page.
Confirm that the logo reads clearly, the visuals direct attention to the right detail, and the
narration lands with that detail. Find the weakest scene and fix it. If you can't do either,
say so and name the scene the user should check first.

Check these details even when a tool passes:

1. **Every name resolves.** For each scene, find the diagram under `.uigraph/diagrams/`, the
   endpoint in the API spec `.uigraph.yaml` points at, and the table in the schema file.
2. **Node and message names match the diagram exactly.** `focus:` and `trace:` take node labels as
   written in the `.mmd`; `messages:` are message numbers, counted in order from 1.
3. **Word counts.** 20 to 35 words per `say:`, nothing over 45.
4. **Valid YAML.** Quote any text containing `: `, and `walkthrough:` is lowercase letters,
   numbers and dashes.

Either way, the file must be listed under `videos:` in `.uigraph.yaml`. Then show the user the file
and say what each scene shows, so they can correct a wrong choice before it is rendered.

## Syncing

```sh
uigraph-cli sync --enterprise      # UIGraph Cloud
uigraph-cli sync --api-url <url>   # self-hosted
```

The video appears in Library, where it is narrated and rendered. Narration audio is cached by what
it says, so re-syncing an unchanged file re-records nothing.

**The file's path is the sync key.** Once synced, a video keeps its file, so its title can change on
either side. The first sync finds a video already in UIGraph by its title: to move one made through
the MCP or in Studio into the repository, commit a file with the identical title.

**Edits in both places.** A synced video can be edited in Studio, which sends the edits back as a
pull request when the repository is connected, or gives the files to commit. A sync skips a video
whose files haven't changed since the last one. When they have, the repository's version becomes the
video, and edits nobody published are kept in its version history.

The one-line description on the Library card is set when the video is first created. Neither a
sync nor `update_video` changes it; edit it in Studio.

## A complete example

Where the repository has these artifacts and states the thirty days. The obvious version introduces
both ways of signing in, one after the other. This one starts at the two doors and moves closer
until a single row explains both:

```yaml
walkthrough: login-and-sso
# idea: zoom. From two ways in, down to the one row they both end at.
title: How login and single sign-on work
description: What happens between "Sign in" and a session, for passwords and for SSO.
thumbnail: 46 # the row, once the camera is on it
uses:
  diagram: login-and-sso
  api: uigraph-api
  db: uigraph

scenes:
  - diagram: { focus: [User, OIDC or SAML provider] }
    say: "Two people are signing in right now. One types a password. The other is sent to their company's provider and never types one here."

  - endpoint: POST /api/v1/auth/login
    transition: slide
    say: "The first one's browser posts an email and a password. The right pair gets a session token back, and a wrong password gets a four-oh-one."

  - diagram: { focus: [OIDC or SAML provider, Session handler] }
    say: "But the second one brings an answer from someone else. So the session handler checks that answer itself before it trusts anything the answer claims."

  - table: user_sessions
    highlight: [token_hash, expires_at]
    transition: zoom
    say: "Then both of them become the same thing, one row in this table. It keeps only a hash of the token, and the moment the session ends."

  - template: stat
    layout: bold
    label: Every session lasts
    value: 30 days
    say: "That moment is thirty days away, for both of them. The row doesn't get longer because someone came through their company."

  - diagram: { focus: [User, Session handler, Postgres] }
    transition: zoom
    say: "So go back to those two people. When one of them can't get in, look for the row first, because how they signed in stopped mattering once it was written."
```

## Common mistakes

| Mistake | Instead |
|---|---|
| Inventing colours, a logo or a brand | The workspace style, or the brand the user or repository gives. |
| Dropping the brand the user asked for | Set it at the top of this file. |
| Choosing templates before there's an idea | [Find the idea](#find-the-idea), then pick the scenes that act it out. |
| Opening and closing on a `statement` | Open inside the case; end on the same thing, changed. |
| Seven cards of words | Show an artifact, sequence or data scene in at least half of them. |
| One diagram scene with a 60-word `say` | Several scenes, each moving the camera somewhere new. |
| Setting `duration` to pace the video | Write more or fewer words; the voice sets the length. |
| Writing the file but not listing it under `videos:` | Only listed files sync. Do not add it under `docs:`. |
| Explaining the whole system | One flow per video. |
| Naming an artifact you did not read | Only diagrams, endpoints and tables that exist. |
| Naming another service's artifact without `uses.services` | List the service, or the scene is a warning card. |
