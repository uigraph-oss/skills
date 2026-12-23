# Designed videos

A `canvas` scene is an empty 1920×1080 stage. You place text, boxes, images and shapes on it and
say when and how each one moves, in the same YAML as any other video. Use it for a launch, an
announcement, a promo, a pitch or a docs feature worth showing off: 15 to 60 seconds, built
around one idea. For a flow drawn from the repository's diagrams and APIs, the ready-made scenes in
[walkthroughs.md](walkthroughs.md) are quicker and stay current by themselves. Its rules on facts, brand,
where the file goes and syncing hold here too.

You can't write one of these blind. Save it, look at it with the UIGraph MCP's `get_video_stills`,
fix what you see, and look again. Expect two or three rounds. Without that tool, open the watch
page in a browser and pause it at the same moments. If you can't do either, say plainly that nobody
has looked at the video yet.

## Work in this order

1. **Find the facts and the screen.** Read the page, repository or notes the video is about. Get
   the product's real screen, words and numbers. Use only facts and numbers you were given.
2. **Pick one thing to follow**, from the first frame to the last: one order, one payment, one
   bug. "Faster returns" is a slogan; "Order 4182 arrived broken" is a story.
3. **Write the beats and show them**, unless told to go ahead: 3 to 8, each caused by the one
   before. *Something happens, so the product looks, so it finds this, so it acts, so it's fixed.*
   Give each beat one line for what is seen, and one for what carries over to the next.
4. **Write the YAML**, starting from the structure of the example below, not its story.
5. **Check it** with the MCP's `validate_video` until nothing is left, then save it with
   `create_video`, or list the file under `videos:` and sync it.
6. **Look at it** with `get_video_stills`: once with no times, then at 0, just before and just after
   every cut, and wherever a lot moves. Go through the list under
   [Look for these](#look-for-these), fix the file, save it with `update_video` or sync it, and look
   again.
7. **Give them the watch link**, and say what you couldn't check.

## What makes it good

- **Open on the problem, already on screen.** The first second decides whether anyone stays. Start
  entrances before 0, like `at: -0.4`. Never open on a logo.
- **Choose the picture people see first.** Set `thumbnail: 6` to a time, in seconds, when the best
  frame is up, or design a cover: `thumbnail: { template: canvas, nodes: [...] }` with one object
  and at most six large words. It has to read at 300 pixels wide. See
  [walkthroughs.md](walkthroughs.md#choose-the-thumbnail).
- **Keep the drawing in its own file** in a repository, listed with `designPath:`, as
  [walkthroughs.md](walkthroughs.md#where-the-file-goes) shows.
- **Carry something over every cut.** The last frame of a scene and the first of the next share an
  object in the same place and size, or a colour that fills the frame. In the last half second,
  bring in the next scene's surroundings too, so the cut can't be seen. Put anything that crosses a
  cut in `components`, so both scenes draw the same thing.
- **Show the product, not a description of it.** Build its real screen from boxes and text: its
  layout, labels and order, with believable rows. A heading over a list is a slide.
- **Fill the frame.** The main thing in a scene spans at least 70% of the width. Headlines are 110
  to 200px, with `track: -0.04`. Nothing people must read is under 28px.
- **Keep one colour for the thing you follow**, and use it for nothing else. The rest is text,
  muted grey, surface and at most one more colour with one meaning, like green for done.
- **Move the camera** in about half the scenes: drift slowly on a hold, settle on the row that
  matters, or dive into a shape until its colour fills the frame.
- **Keep a rhythm.** Something changes every half second until the payoff. Entrances take 0.2 to
  0.4 seconds; things in a list come 0.05 to 0.2 seconds apart. Vary scene lengths.
- **Bring the opening back, changed**, at the end, and hold it for 2 seconds.
- Use the person's own brand. Never copy another company's video, and never use a company's logo
  or claim to speak for it without being told to.

## Writing it

Start the file with `title:`, not `walkthrough:`. A walkthrough plays a title card of its own
first, which spoils an opening you designed.

```yaml
title: One refund, one click
# idea: follow-one. Order 4182, from the customer's question to the money back.
video: { style: graphite }
style:
  colors: { background: '#f3f1ec', surface: '#ffffff', border: '#dedad1', text: '#1b1a17', muted: '#7a756a', primary: '#e8590c', onPrimary: '#ffffff', accent: '#1f9d61' }
  background: { kind: solid }
  transition: { kind: none }
  captions: { show: false }
  timing: { leadIn: 0, tail: 0 }
  logo: { show: none }
templates:
  film:
    from: canvas
    props:
      components:
        # The one thing the video follows. Nothing else is this colour.
        order:
          group:
            - { box: primary, w: 400, h: 92, radius: 46, anchor: center, shadow: soft }
            - { text: Order 4182, size: 46, weight: 700, color: onPrimary, anchor: center }
        # The screen it sits on, first as grey bars, then with its rows at `filled`.
        desk:
          group:
            - { box: surface, x: 960, y: 560, w: 1560, h: 800, radius: 36, stroke: border, shadow: soft, anchor: center }
            - { text: Refunds to approve, x: 250, y: 250, size: 52, weight: 700, color: text, anchor: left }
            - each: = vars.rows
              as: row
              nodes:
                - { box: border, x: 960, y: = 330 + i * 150, w: 1420, h: 2, anchor: center }
                - { box: border, x: 250, y: = 405 + i * 150, w: 300, h: 28, radius: 14, anchor: left, until: = filled + i * 0.12 }
                - { box: border, x: 800, y: = 405 + i * 150, w: 420, h: 28, radius: 14, anchor: left, until: = filled + i * 0.12 }
                - { text: '= row[0]', x: 270, y: = 405 + i * 150, size: 42, weight: 600, color: text, anchor: left, at: = filled + i * 0.12, opacity: '= i == 1 ? 0 : 1' }
                - { text: '= row[1]', x: 800, y: = 405 + i * 150, size: 42, color: muted, anchor: left, at: = filled + i * 0.12 }
                - { text: '= row[2]', x: 1385, y: = 405 + i * 150, size: 42, weight: 600, font: mono, color: text, anchor: right, at: = filled + i * 0.12 }
      vars:
        rows:
          - [Order 4179, Wrong size, '$31.00']
          - [Order 4182, Arrived broken, '$48.00']
          - [Order 4190, Changed my mind, '$19.50']
          - [Order 4203, Never arrived, '$72.00']
scenes:
  - template: film
    duration: 3.4
    camera: { x: 960, y: 540, zoom: { keys: [0, 2.7], values: [1.06, 1], ease: out } }
    nodes:
      - { use: desk, with: { filled: 9 }, enter: { at: 2.6, for: 0.45, from: { y: 160, opacity: 0 } } }
      - text: Where's my refund?
        x: 960
        y: 430
        size: 176
        weight: 800
        track: -0.045
        color: text
        anchor: center
        split: word
        enter: { at: -0.4, for: 0.35, stagger: 0.18, from: { y: 70, opacity: 0 } }
        exit: { at: 2.4, for: 0.2, to: { y: -120, opacity: 0 } }
      - group: [{ use: order }]
        x: { from: 960, to: 430, at: 2.6, for: 0.6 }
        y: { from: 660, to: 555, at: 2.6, for: 0.6 }
        scale: { keys: [0.6, 0.95, 2.6, 3.2], values: [0, 1.25, 1.25, 0.9], ease: out }

  - template: film
    duration: 4.05
    # Settles on the row, then dives into the button until its colour fills the frame.
    camera:
      x: { keys: [0.7, 1.4, 3.3, 3.7], values: [960, 1035, 1035, 1550] }
      y: { keys: [0.7, 1.4, 3.3, 3.7], values: [540, 555, 555, 555] }
      zoom: { keys: [0.7, 1.4, 3.3, 4.25], values: [1, 1.16, 1.16, 30], ease: in }
    nodes:
      - { use: desk, with: { filled: 0.1 } }
      - { group: [{ use: order }], x: 430, y: 555, scale: 0.9 }
      - group:
          - { box: "= t < 2.4 ? 'text' : 'accent'", w: 260, h: 84, radius: 42, anchor: center }
          - { text: Approve, size: 40, weight: 700, color: surface, anchor: center, until: 2.4 }
          - { text: Paid back, size: 40, weight: 700, color: surface, anchor: center, at: 2.4, exit: { at: 3.65, for: 0.2, to: { opacity: 0 } } }
        x: 1550
        y: 555
        scale: { keys: [0.55, 0.85, 2.25, 2.35, 2.55], values: [0, 1, 1, 0.9, 1], ease: out }
      - path: M0 0 L0 44 L11 34 L19 52 L27 48 L19 31 L34 31 Z
        fill: text
        stroke: surface
        strokeWidth: 3
        viewBox: [40, 56]
        w: 56
        h: 78
        x: { from: 1420, to: 1590, at: 1.4, for: 0.75 }
        y: { from: 900, to: 610, at: 1.4, for: 0.75 }
        opacity: { keys: [1.3, 1.5, 2.9, 3.1], values: [0, 1, 1, 0] }
        anchor: center

  - template: film
    duration: 3.8
    camera: { x: 960, y: 540, zoom: { from: 1, to: 1.04, at: 1, for: 2.8, ease: linear } }
    nodes:
      - { box: accent, x: 960, y: { from: 540, to: 250, at: 0, for: 0.5, ease: outExpo }, w: { from: 2400, to: 190, at: 0, for: 0.5, ease: outExpo }, h: { from: 2400, to: 190, at: 0, for: 0.5, ease: outExpo }, radius: { from: 0, to: 95, at: 0, for: 0.3 }, anchor: center }
      - { path: M10 32 L25 47 L52 17, viewBox: [62, 62], stroke: surface, strokeWidth: 8, w: 120, h: 120, x: 960, y: 250, anchor: center, draw: { from: 0, to: 1, at: 0.35, for: 0.3 } }
      - { text: $48.00 is back., x: 960, y: 540, size: 200, weight: 800, track: -0.045, color: text, anchor: center, split: word, enter: { at: 0.15, for: 0.35, stagger: 0.1, from: { y: 80, opacity: 0 } } }
      - { group: [{ use: order }], x: 960, y: 770, scale: { from: 0, to: 1.25, at: 0.6, for: 0.35, ease: outBack } }
```

The parts:

- **`style`** sets the brand once. Nodes name its roles (`primary`, `accent`, `text`, `muted`,
  `surface`, `border`, `onPrimary`) instead of repeating colours. `transition: { kind: none }`
  gives clean cuts, and `leadIn` and `tail` at 0 leave no pause around a scene.
- **`templates`** holds what scenes share: `components` drawn with `use:`, and `vars`. `with:`
  gives a component its values.
- **`vars`** on a scene holds the words and numbers it shows: `vars: { headline: Every fee, first }`,
  drawn with `text: = vars.headline`. Then a person can change what the video says without reading
  how it's drawn, and UIGraph keeps the two in separate files. A list works too: `each: = vars.rows`.
- **`duration`** is each scene's length in seconds. Times inside a scene count from its start.
- **`say`** adds narration. These videos usually play silent, on a page or in a feed, so the picture
  has to carry the point alone. With a voice, keep `duration` longer than the words take, about
  0.4 seconds each; the checker says when it isn't.
- Later nodes are drawn over earlier ones.
- For a portrait or square video set `video: { format: '9:16' }` or `'1:1'`, and give the template's
  `props` a matching `width` and `height`.

### Nodes

Each node is one of `text`, `box` (a colour), `image` (a link), `path` (SVG path data), `icon`,
`group` (nodes that move together), `use` (a component), `each` (nodes repeated over a list),
`table`, `bars`, `line`, `flow`, `tree`, `network` or `scatter`. Every node takes:

- `x`, `y` and `anchor`, the point of it that sits there: `center`, `left`, `top-left` and so on.
  It scales and turns around that point too, so use `center` for anything that grows in place;
- `w`, `h`, `scale`, `rotate`, `opacity`, `blur`;
- `at` and `until`, when it appears and goes;
- `enter: { at, for, from: { y: 60, opacity: 0 } }` and `exit: { at, for, to: { … } }`. From and
  to take `x`, `y`, `scale`, `rotate`, `blur` and `opacity`.

Text also takes `size`, `weight`, `color`, `font` (`heading`, `body` or `mono`), `track`,
`lineHeight`, `split: word` or `char` with `stagger` in `enter`, `type: { at, speed }` for typing,
and `strike` from 0 to 1. Boxes take `radius`, `stroke`, `strokeWidth`, `shadow: soft` and `clip`. A
`path` with a `stroke` takes `draw` from 0 to 1.

### Numbers that change

Any number can be:

- a tween: `x: { from: 0, to: 960, at: 1, for: 0.5, ease: out }`;
- keys: `y: { keys: [0, 1, 2], values: [0, 100, 40], ease: inOut }`;
- worked out: `x: = 480 + i * 480`. It can read `i` and the item's name inside `each`, `vars`, what
  `with:` gave, and `t`, the time in the scene. It has `min`, `max`, `clamp`, `floor`, `round`, `abs`,
  `sin`, `cos`, `len`, `pick`, `slice`, `fixed`, `commas`, `interp`, `ease` and `a ? b : c`.

A number that counts up: `text: "= '$' + commas(round(interp(t, [0.2, 1.2], [0, 4800])))"`.
Eases are `linear`, `in`, `out`, `inOut`, `outExpo` and `outBack`.

A world point lands on the screen at `960 + (x - camera x) * zoom` across and
`540 + (y - camera y) * zoom` down. Use that to line up the two sides of a cut. A shape fills the
frame once its width times the zoom passes 1920 and its height times the zoom passes 1080.

### Mistakes that cost time

- Quote an `=` value that contains `[`, `#`, `: ` or `? :`, like `text: '= row[0]'`. Quote plain
  text with a comma or `: ` in it inside `{ … }`.
- Inside an expression a style role needs quotes of its own: `box: "= on ? 'accent' : 'surface'"`.
- `at` and `for` can use `i` but not `t`.
- An icon name that doesn't exist draws nothing. There are `check`, `pencil`, `split`, `bolt`,
  `shield`, `search`, `info`, `alert`, `sparkle`, `arrow`, `clock`, `star`, `flag`, `user`, `lock` and
  `mail`; draw anything else as a `path` with a `viewBox`.
- A font that isn't built in needs its file, under `style.fonts.files`. Built in are Anton, DM Sans,
  Fraunces, Geist, Geist Mono, Inter, JetBrains Mono, Poppins, Source Serif 4 and Space Grotesk.

## Look for these

Every one of these passes the checker. Only the stills show them.

- An empty frame, or one flat colour, held at a cut. Shorten the scene.
- Something that jumps across a cut. Match its place, size and camera on both sides.
- Two things overlapping while one leaves and the next arrives. End the exit first.
- Text cut off at an edge, crossing a line, or touching its neighbour.
- A camera move that crops the thing it was meant to show, or a dive that lands beside its shape.
- A big area with one small thing in it. Make the thing bigger.
- A scene that ends before its last thing has settled, or text gone before it can be read. Allow
  0.3 seconds a word.
- Numbers that don't agree from scene to scene.
- `-0`, half-counted figures, or a unit that reads oddly partway through a count.

Then ask what someone would remember. If it's the motion and not the point, simplify.
