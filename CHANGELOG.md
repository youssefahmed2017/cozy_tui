# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Removed

- **TermQuarium left this repository.** The aquarium example, its website, and
  the tests that imported `examples.aquarium` (`tests/test_aquarium.py` and
  `tests/test_termquarium_*.py`) are gone. The game lives in
  [youssefahmed2017/TermQuarium](https://github.com/youssefahmed2017/TermQuarium).
  This package's test suite covers cozy_tui only. `RestrictedPython` and
  `miniaudio` are no longer dev extras; they existed for that example's cheat
  console and sound playback.

### Fixed

- **`cozy-tui` with no subcommand printed help instead of launching the demo.**
  The README, `python -m cozy_tui`, and the CLI itself describe a bare
  invocation as the demo. `main()` calls that demo again.

### Added

- **TermQuarium: Personality System 2.0** — fish now earn stackable
  **traits** through play, on top of (not replacing) their existing
  personality, the same relationship `Sleepy` already has with it. All six:
  **Food Lover** (extra happiness when fed, quicker to reach food — grown by
  eating a favorite treat), **Dreamer** (dreams more often — grown by
  dreaming), **Fast Swimmer** (faster at everything — grown by a close shark
  scare), **Energetic** (changes direction far more often — grown by the
  "showing off" random event), **Mischievous** (quicker to snatch food out
  from under a tankmate — grown by actually beating one to a bite, which
  also dents their relationship a little), and **Keen Explorer**
  (occasionally forages something better than plain wood — grown by a
  successful forage return). Traits show on the Fish Inspector's Personality
  line, persist through Save/Load (old saves default to none), and the Cheat
  Console's `grant_trait(fish_name, trait)` grants one without waiting on its
  natural trigger. Keen Explorer is also more eager to go explore the
  Forest in the first place — near-certain right after it's unlocked
  ("explore as soon as possible"), decaying down to a modest, settled boost
  once it's been available a while ("explore when not busy"). A small,
  hand-picked set of "personality interaction" flavor lines shows on the
  Inspector for specific personality+trait/trait+trait combinations (e.g.
  Explorer + Dreamer: "A fish that dreams about places it has never
  visited."). See [ROADMAP.md](ROADMAP.md) for the design.

- **TermQuarium: Crystal Logs and Giant Logs** — a Keen Explorer's forage
  trips can very rarely turn up something better than plain Wood. A Crystal
  Log alone sells for more; a Giant Log needs a Best Friend to help carry it
  home (no Friend at all, and it's always a Crystal Log instead) — sells for
  even more, and is a real bonding moment for both fish (a relationship
  boost, a Happiness bump, and each fish gets its own diary line about it).

- **TermQuarium: a "Together Forever" dream** — a sleeping fish whose friend
  is currently a Best Friend (not just a Friend) has a small chance
  (~1 in 10 nights) of a dream about it, instead of the ordinary
  "friendship" category's uniform pick — earned by the bond itself, not a
  personality's default.

- **`ColorPicker` widget** — three R/G/B sliders (0–255) with live HEX/RGB
  readouts, no swatch grid or palette involved. Up/Down move which channel is
  active; click/drag a row's track to jump it directly. Ctrl+E/Ctrl+R copy the
  HEX/RGB text to the clipboard (not Ctrl+H, which is indistinguishable from
  Backspace over raw terminal input). The HEX/RGB readouts render in the
  current color itself (truecolor), doubling as their own swatch. See
  [docs/widgets.md](docs/widgets.md#colorpicker).

- **Thin, auto-hiding scrollbars** — the vertical scrollbar shared by
  `ScrollView` and a capped `BarChart` is now a slim right-edge bar (`▐`/`▕`)
  instead of a full `█` column, and it auto-hides: full strength while you
  scroll, fading to a faint idle sliver ~1.7s later and brightening again on the
  next scroll (never vanishing, so it stays grabbable). Factored into a shared
  `widgets/_scrollbar.py`. `Table`'s horizontal scrollbar thumb is thinned to
  match (`━`).

- **`Table` zebra striping & hover row** — `Table(..., zebra=True)` tints every
  other data row a hair for readability; `hover=True` highlights the row under
  the mouse (washed toward `accent`). Both defer to selection and per-row
  styles, and both tint against the table's background (falling back to the
  canvas background when the table has no style of its own).

- **Overlay drop shadows & entrance motion** — every overlay (toasts, tooltips,
  menus, and the modal dialogs/palettes) now fades and slides into place when it
  opens beneath a soft drop shadow that deepens as it settles, so it reads as floating above
  the page instead of pasted onto it; a modal's backdrop scrim fades in with it,
  and a toast fades back out when dismissed. Purely cosmetic — no effect on
  hit-testing or focus — and self-terminating, so the loop returns to zero-CPU
  idle once the animation ends. On by default; the test `Harness` disables it
  (`app._overlay_fx = False`) so tests read the settled frame. Tunables live on
  `App` (`_OVERLAY_ENTER`, `_OVERLAY_SLIDE`, `_SHADOW_*`); `open_overlay` gains a
  `shadow=` toggle.

- **Layout alignment & padding** — `VBox`/`HBox` gain `align`, `justify`, and
  `padding`; `Grid` gains `padding`. All opt-in, all defaulting to the previous
  behavior exactly. See [docs/layouts.md](docs/layouts.md#alignment--padding).

  - **`align=`** — cross-axis placement of children (horizontal for `VBox`,
    vertical for `HBox`): `"start"` (default), `"center"`, `"end"`, or
    `"stretch"` (grow each child to the band, like `flex` on the cross axis).
  - **`justify=`** — how leftover *main-axis* space is spread when the box is
    docked bigger than its content: `"start"` (default), `"center"`, `"end"`,
    `"between"`, `"around"`, `"evenly"`. It's the counterpart to `flex` for
    fixed-size children, and is a no-op whenever a `flex` child is present
    (that child already absorbed the slack), so the two never fight.
  - **`padding=`** — inset from the edges: an `int` for all sides, a
    `(vertical, horizontal)` pair, or a full `(top, right, bottom, left)` tuple.

  ```python
  HBox(0, 0, gap=2, justify="end")     # push a button row to the right
  VBox(0, 0, align="center", padding=2)  # centered rows, 2-cell inset
  ```

  `align`, `justify`, and `padding` are also **readable/writable properties** —
  reassigning one re-lays-out on the next frame, the same as `gap`. Cozy
  DevTools' Elements panel shows and edits all three live.

- **`Rule` widget** — a horizontal or vertical divider line, the widget form of
  `"─" * n`. It sizes itself to its container (a `Box`'s interior, a docked
  band, or an `align="stretch"` layout child) instead of hardcoding a width, so
  it follows a resize; `length=` forces an explicit size. A horizontal rule can
  carry a `title` (`── Setup ─────`), which doubles as a lightweight section
  header. See [docs/widgets.md](docs/widgets.md#rule).

  ```python
  box.add(Rule(1, 4))                          # full-width divider in a panel
  box.add(Rule(3, 13, title="Recent Records")) # divider + header in one widget
  ```

- **`Sparkline` and `BarChart` widgets** — tiny inline charts drawn from block
  glyphs, no dependency. `Sparkline` is a one-row trend line (`▁▂▃▄▅▆▇█`) with a
  `push()` for live scrolling feeds; `BarChart` is a stack of horizontal bars at
  eighth-of-a-cell precision, taking `(label, value)` pairs, a dict, or numbers.
  Both accept a `State`. New `examples/charts/` drives both live.
  See [docs/widgets.md](docs/widgets.md#sparkline).

  ```python
  Sparkline(2, 3, [], width=48, minimum=0, maximum=100)   # push() to feed it
  BarChart(2, 3, [("apples", 42), ("pears", 18), ("plums", 63)])
  ```

- **Scrollable `BarChart`** — a `height=` cap (in cells) turns a bar chart with
  more items than rows into a self-contained scrolling viewport: it becomes
  focusable and grabs the wheel / ↑↓ / PageUp-Down / Home-End, with a scrollbar
  thumb you can drag on the right edge. No `ScrollView` wrapper needed — the
  chart knows its own item count. Bars stay normalized to `width` (nothing
  overflows horizontally), so rows are the only axis that scrolls. Uncapped
  charts are unchanged: they grow to fit every item and stay non-interactive.

  ```python
  chart = BarChart(2, 2, processes, width=52, height=10)
  app.add(chart); app.focus(chart)
  ```

- **`GlitchAnimation`, `TypewriterAnimation`, and `DecodeAnimation`** — three
  more built-in `AnimatedLabel` animations alongside `Glow`/`Rainbow`/
  `Levitate`. `GlitchAnimation` stacks random Zalgo-style combining
  diacritics on each character. `TypewriterAnimation` types through a list
  of phrases (with an optional blinking cursor and per-phrase colors),
  erasing and retyping each in turn. `DecodeAnimation` reveals text by
  decoding it from binary/hex/morse one step at a time, optionally
  re-encoding it afterward to loop. See
  [docs/widgets.md](docs/widgets.md#animatedlabel--animations).

### Changed

- **Package license metadata is an SPDX expression.** `license = "MIT"`
  replaces the deprecated `license = { text = "MIT" }` table, and the
  `License :: OSI Approved :: MIT License` classifier is dropped. setuptools
  warned on every install that the old form stops working in February 2027.

- **Examples use the new layout controls and `State`.** `calculator`'s two
  display lines are now `State`s the key handlers `.set()` (no more
  `label.text =` plumbing); `screens` centers its menu with a docked
  `align`/`justify` `VBox`; `dashboard` gains a `justify="between"` header/footer
  bar and a `State`-bound "N / N downloaded" status. `calculator`, `todo_app`,
  and `timer_app` replace their `Label("─" * n)` dividers with `Rule`.
- **Markup background syntax is now a `-bg` suffix**, not the `on` keyword:
  `"[white red-bg]"` instead of `"[white on red]"`, `"[blue-bg]"` instead of
  `"[on blue]"`. It works on every color form (`#222-bg`, `rgb(20,20,20)-bg`,
  `color(17)-bg`) and reads as one token per color rather than a two-word
  phrase. This only affects text authored with `markup=True`.

### Fixed

- **Emoji with a variation selector (`❄️`, `⚠️`, `▶️`, …) mis-measured and
  split across cells.** A base symbol followed by U+FE0F (VS16, the
  "render me as emoji" selector) is drawn two columns wide by the terminal, but
  the width layer counted the selector as zero-width and the base as one, so
  labels, boxes, and clipping desynced by a column and the diff renderer could
  emit the base and selector into separate cells. `text_width` now honors
  VS16/VS15 (emoji vs. text presentation), and `App.write` keeps each
  base+selector pair in a single cell so the whole sequence reaches the
  terminal together. New `iter_cells()` in `cozy_tui._width` is the
  presentation-aware cell iterator behind both. `Code`, `MarkdownInput`'s
  rendered view, `Markdown`, and `TracebackView` also advanced their replay
  cursor by `len(text)` (codepoint count) rather than display width, so a wide
  glyph in a comment/string/prose run overlapped the next run; they now measure
  with `text_width`.

- **A widget that removed another during its own `draw()` skipped the next
  widget for a frame.** The draw pass iterated `App.widgets` directly, so
  mutating that list mid-draw (e.g. a predator eating prey, then removing it)
  dropped the following widget from that frame. The pass now iterates a snapshot
  of the list.

- **`Grid(cols=0)` (or a negative `cols`) crashed the render loop.** `cols` is a
  divisor in the layout math and was never validated; it now raises `ValueError`
  at construction, matching how every sibling container guards its own divisors.

- **TermQuarium: a save named after a Windows reserved device** (`CON`, `NUL`,
  `COM1`, …) raised an uncaught `OSError` on write — such names are illegal even
  with a `.json` extension. `safe_filename()` now nudges them aside.

- **TermQuarium: loading a save dropped each fish's favorite foods.**
  `_load_snapshot` rebuilt fish without passing `favorite_foods`, so a restored
  fish silently lost its "their favorite" treat reaction. Now carried through.

- **TermQuarium: day/night phase and in-progress dreams didn't survive
  Save/Load.** A save/load round trip silently reset the world to midday
  with no one dreaming, regardless of when it was actually saved. Both now
  persist — day/night phase via a plain 0..1 day-fraction (reapplied to
  `session_start` on load), each fish's dream fully self-contained (not a
  variant title to re-look up later). Deliberately doesn't restore the
  nightmare-reaction sub-timers — a reloaded nightmare just lingers
  peacefully rather than forcing its own early scared-awake wake.

- **A dismissing toast (or any non-modal overlay) stole keyboard focus.**
  `close_overlay` restored the focus captured when the overlay opened — correct
  for a modal, but a non-modal overlay (toast, tooltip) never *took* focus, so
  restoring it *moved* focus to wherever it happened to be when the toast
  appeared. Symptom: pop a toast while on one button, Tab elsewhere, and a few
  seconds later the toast's auto-dismiss yanked focus back. Focus is now
  restored only when closing a modal.

- **A top/bottom/left/right-docked `VBox`/`HBox`/`Grid` could get stranded
  collapsed.** A dock band is sized `min(natural_size, remaining_space)`, so a
  layout pass made while the container was momentarily too small (a terminal
  resized tiny, or an early frame before the real size was known) clamped the
  band, and the layout then reported that clamped size as its natural size —
  so the next pass stayed clamped and it never grew back, down to zero height.
  A docked layout now reports its content size as a floor, so the band recovers
  once space frees up.

## [0.6.0] - 2026-07-22

The theme of this release is **changing a UI after it's built**. 0.5.0 was
strong at constructing one and thin at everything after: there was no way to
remove a widget, hide one, grey one out, react to focus moving, or swap between
whole views. All of that is here, at the widget level (`remove` / `visible` /
`disabled` / `on_focus` / `on_blur`) and at the whole-view level (screens).

Alongside it: inline markup for coloring *within* a line, and a `Log` widget
that puts both to work.

Nothing here is breaking — every addition is opt-in, and an app that ignores
all of it behaves exactly as it did on 0.5.0.

### Added

- **Widget lifecycle** — the operations for changing a UI after it's built.
  See [docs/concepts.md](docs/concepts.md#widget-lifecycle).

  - **`app.remove(widget)`** — remove a widget from anywhere in the tree. It
    moves focus off whatever it takes away, which a bare
    `container.children.remove(...)` cannot: a removed widget that keeps
    `app.focused` still receives every keystroke while being invisible, and
    presents as a UI that silently stopped responding. `Widget.remove(child)`
    and `Widget.clear()` are the bare container versions.
  - **`Widget.visible`** — `False` skips the widget in drawing, hit-testing,
    and the Tab order (subtree and all), and collapses it out of a `VBox` /
    `HBox` along with its surrounding `gap`.
  - **`Widget.disabled`** — `True` dims the widget and makes it inert: not
    focusable, not clickable, and it swallows a click rather than letting it
    fall through to whatever is behind it. Dimming is automatic — `widget.style`
    returns a dimmed copy — so it applies to every widget in the library.
  - **`Widget.on_focus(f)` / `Widget.on_blur(f)`** — focus lifecycle callbacks.
    `on_blur` is where field validation belongs: it fires once the user is done
    with the field rather than on every keystroke.

  ```python
  submit.disabled = not form_is_valid()
  advanced.visible = show_advanced
  email.on_blur(lambda w: mark_invalid(w) if not valid(w.value) else None)
  app.remove(old_card)
  ```

- **Screens** — `app.screen(name)` gets or creates a named set of top-level
  widgets; `app.show(name)` switches to it. No subclass to write and no routing
  table: `screen.add`/`dock`/`focus` are the App calls you already make.
  See [docs/concepts.md](docs/concepts.md#screens).

  ```python
  menu = app.screen("menu"); menu.add(title_label)
  game = app.screen("game"); game.add(board)
  app.show("menu")
  ```

  Screens **keep their widgets** — switching away and back leaves a half-typed
  form, a scroll position, and the focused widget as they were. The first
  screen created adopts whatever the app already had, so screens can be added
  to an existing app without reordering its setup. `screen.on_show(f)` /
  `screen.on_hide(f)` fire on each switch. An app that never calls `screen()`
  is unaffected.

  `screen.on_key(key, f)` registers a binding that applies only while that
  screen shows and **wins over** the app-wide binding for the same key — so Esc
  can mean "back" on one screen and "quit" on another with no dispatcher in the
  middle checking `current_screen`.

- **Inline markup** — `markup=True` on `Label`, `Text`, `AnimatedLabel`, and the
  new `Log` interprets style tags inside the text. Tags name the same
  attributes and colors `Style` already understands, so there is no separate
  markup color table. See [docs/styling.md](docs/styling.md#inline-markup).

  ```python
  Label(2, 1, "[bold red]Error[/] connecting to [cyan]db-01[/]", markup=True)
  ```

  An unrecognized bracket group is left as literal text rather than raising or
  vanishing, so `"[INFO] items[0]"` still reads correctly with markup on;
  `markup.escape()` (or a backslash) forces a literal bracket that *would* have
  parsed. `cozy_tui.markup` exposes `render`/`plain`/`escape`/`write_runs` for
  rendering tags yourself.

- **`Log` widget** — an append-only, auto-scrolling text log. A `ScrollView`
  that manages its own rows, bounded by `max_lines` (default 1000) so a
  long-running app's memory stays flat.

  ```python
  log = Log(2, 2, "600x160", markup=True)
  log.log("Server started")
  log.log("[red]connection refused[/] — retrying")
  ```

- **`Button(height=N)`** — a button can now be more than one row tall. It paints
  a solid block in its own style with the label on the middle row, and is
  clickable on every row.

  ```python
  Button(0, 0, "7", width=8, height=3)   # a key you aim at, not a line of text
  ```

- **`Tabs.remove_tab(index_or_title)`** — returns the removed panel, or `None`.
  The selection stays on the tab you were looking at wherever possible.

- **`ListView.selected_index` / `CheckList.selected_index` are settable** —
  the public way to restore the cursor after rebuilding a list (clamped, and a
  no-op on an empty list). Previously this meant reaching for `_index`.

- **`Key.SPACE`** — an alias for `" "`. Space was always bindable as a plain
  character; the constant exists so looking for it beside `Key.ENTER` finds
  something.

- **`examples/deploy/`** — a release console using `State`, `Log`, and overlays
  together. Replaces `examples/reactive/`, `examples/logs/`, and
  `examples/overlay/`, which each demonstrated one of the three in isolation.

- **`examples/screens/`** — a four-screen arcade shell demonstrating both
  state preservation across switches and `on_show`/`on_hide` pausing a timer.

### Changed

- **Examples brought up to date.** `todo_app` and `timer_app` used a hand-rolled
  `switch_screen()` that assigned `app.widgets`, `app.focused`, and
  `app._key_handlers` directly and rebuilt every screen from scratch on each
  switch; both now use `Screen`, keep what you typed, and show validation
  errors via a hidden `Label` rather than by rebuilding the form. `calculator`
  registers keys through `app.on_key` instead of poking `_key_handlers`, and its
  keypad uses 3-row-tall buttons. `dashboard`'s Activity panel is now a `Log`
  with markup instead of a hand-fed `ScrollView` of `Label`s.

## [0.5.0] - 2026-07-22

Reactive state, a public test harness, a syntax-highlighting `Code` widget, and
live widget editing in DevTools — plus three `Input` fixes, one of which had
been quietly corrupting typed text.

### ⚠ Breaking

- **`Widget.__init__(..., name=...)` and `Widget.name` are gone.** Use
  `type(widget).__name__`, which is what every internal consumer now does.
  A subclass passing `name=` up to `Widget`/`Layout` raises `TypeError`:

  ```python
  # before
  super().__init__(x, y, style, name="Fish")
  # after
  super().__init__(x, y, style)
  ```

- **`Widget.__str__` removed** (along with `MarkdownInput.__str__` and
  `CodeInput.__str__`). `str(widget)` now returns the default object repr;
  format `type(widget).__name__` instead.
- **`Layout.__init__(..., name=...)` removed** — it existed only to forward a
  name to `Widget`.

### Added

- **Reactive state** — `State` is an observable value; pass one where a widget
  property is expected and the widget follows every change. `Widget.bind(attr,
  value)` is the integration point, and holds the widget weakly so a discarded
  widget drops its own subscription. Reactive today: `Label`/`Button`/
  `Checkbox.text`, `Hyperlink.text`/`link`, `Box.text`/`title`, `Text.text`,
  `ProgressBar.progress`, `Code.code`. Explicit by design — a plain `str` is
  never reactive, and binding is one-way. See
  [docs/concepts.md](docs/concepts.md#reactive-state-cozy_tuistate).

  ```python
  title = State("Downloads")
  app.add(Label(2, 1, title))
  app.add(Box(2, 3, "400x100", title=title))
  title.value = "Downloads (3)"   # both update
  ```

- **`Code` widget** — syntax-highlighted source via Rich's `Syntax` (Pygments),
  bridged into the cell grid. Self-sizing, cached, and lenient about an
  unrecognized `lang` (renders unhighlighted rather than raising). Position is
  keyword-only so the source reads first.

  ```python
  Code('print("hello world")', lang="python")
  ```

- **`CodeInput` widget** — an editable code field that renders highlighted when
  unfocused and as plain text with a cursor while being typed in, mirroring
  `MarkdownInput`.
- **`cozy_tui.testing.Harness`** — drive an app headlessly: `ui.click(button)`,
  `ui.type("hello")`, `assert "Saved!" in ui`. Virtual time (`ui.advance(30)`
  fires a 30-second timer instantly, and carries wall-clock animations with
  it), `ui.settle()` for background workers, and no escape sequences written to
  your test output. See [docs/testing.md](docs/testing.md).
- **Live editing in DevTools** — the Elements tab renders the selected widget
  as an editable snippet; edit a value, press Apply, and the running UI updates.
  Values are parsed structurally (`ast.literal_eval`), never evaluated, so an
  edit can only ever supply plain literals.
- **Full cursor-shape support** — `ansi.CURSOR_SHAPES`, `cursor_shape_esc()`,
  and `TERMINAL_CURSOR_STYLES`, covering all six DECSCUSR shapes.
- **`ProgressBar.progress`** — a settable property matching the constructor
  argument (previously only `get()`/`set()`).
- **`examples/reactive/`** — a download manager driven entirely by `State`.
- **`on_theme_change(callback, owner=)` / `unsubscribe_theme(callback)`** — react
  to a theme switch yourself. `owner=` makes the subscription weak.

### Changed

- **`Input.flash` now reaches the terminal.** It selects the blinking or steady
  DECSCUSR shape, so the terminal blinks the cursor at the rate the user
  configured instead of the app toggling visibility on a 0.5s timer. Previously
  only the steady shapes were ever emitted and `flash` had no effect on a
  `vertical`/`block` cursor.
- **`cursor_style="underline"` is now drawn by the terminal.** It previously
  hid the real cursor and painted a fake underlined cell into the buffer, which
  also forced a full re-render twice a second.
- **Theme switching is now live.** `set_theme(...)` re-colors a running app
  instead of only affecting what's built afterwards: the canvas takes the new
  theme's colors and forces a full repaint, and anything resolved at draw time
  (`selection_style()`, the modal scrim, `Toast`, `Bindings`, the dialogs'
  accent) follows. An explicit `App(style=...)` / `Widget(style=...)` is never
  overridden. The app's base `Style` is mutated in place, so widgets built with
  `style=app.style` re-color for free.
- **Ctrl+C inside a modal** now goes through the normal handler chain, so a
  registered `on_key(Key.CTRL_C, ...)` runs instead of the app quitting
  unconditionally.

### Fixed

- **`Input.on_change` never fired.** The handler slot existed and was
  documented, but no edit path ever invoked it — so `input.on_change(state.set)`
  silently did nothing. Typing, backspace, paste, and undo/redo all fire it now;
  navigation and programmatic assignment deliberately do not.
- **Clicking into an `Input` and typing deleted the first character.** A click
  left a live selection anchor "for potential drag"; typing moves the cursor
  away from it, so the app treated the typed text as selected and the next
  keystroke replaced it. The anchor is now established only when a drag actually
  begins.
- **`State.subscribe(self.method, owner=self)` leaked its owner.** A bound
  method holds its instance strongly, so the weak `owner` reference could never
  die; that case is now stored as a `weakref.WeakMethod`.
- **A bracketed paste skipped `Input`'s bookkeeping** — it returned early from
  `on_key`, so a pasted value never marked the field as touched (and so never
  triggered validation display).

## [0.4.2] and earlier

See the [commit history](https://github.com/youssefahmed2017/cozy_tui/commits/master).
