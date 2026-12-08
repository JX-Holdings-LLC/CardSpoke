# Desktop & Mobile Plan

**Status:** approved direction, not yet started. Written for 0.21.3.
**Owner:** Jeffrey Guntly (JX Holdings, LLC)

CardSpoke is meant to be a **lightweight, customizable notebook for desktop and
mobile**, and both platforms matter equally. The web app was the easiest place to develop
it, and it stays available as a zero-install way to try CardSpoke and as the
development surface. But the code, docs and releases drifted into treating the
web app as the product. This plan moves CardSpoke to where it was meant to be.

It covers five workstreams:

1. [Minify the bundle](#1-minify-the-bundle)
2. [Theme tokens alongside raw CSS](#2-theme-tokens)
3. [Platform-neutral plugin UI](#3-platform-neutral-plugin-ui)
4. [Tauri shells for desktop and mobile](#4-tauri-shells)
5. [Device-to-device sync with conflict resolution](#5-device-to-device-sync)

The platform priority itself (desktop and mobile first, web supported but
secondary) is already updated across the docs; see
[First Public Scope](./FIRST_PUBLIC_SCOPE.md#platform-priority).

---

## Order of work

```text
1. Minify ─────────┐
2. Theme tokens ───┼──► 4a. Tauri desktop ──► 4b. Tauri mobile ──► 5c. Sync folder transport
3. Plugin UI v2 ───┘                                                   ▲
5a. Sync engine (pure logic, no UI) ──► 5b. Conflict UI + sync file ───┘
```

Why this order:

- **No desktop or mobile build has been published yet.** That makes now the
  cheapest time to change the shell (Electron to Tauri), the plugin UI contract
  and the theme format. Once there are installed users and third-party
  plugins, every one of these becomes a migration.
- **Workstreams 1–3 are small to medium and independent.** They can run in
  parallel and should all land before the first public desktop release, so
  that release ships the final plugin and theme contracts.
- **The sync engine (5a) is pure logic** (merge two snapshots against a base),
  so it can be built and heavily tested in parallel with everything else. Its
  transports depend on the Tauri file-system work.

Rough size, in focused working sessions: minify 1–2, tokens 2–3, plugin UI v2
4–6, Tauri desktop 4–6, Tauri mobile 4–8 (most uncertain), sync 8–12.

---

## 1. Minify the bundle

**Goal:** ship a minified `app.js` (today 485 KB unminified, `minify: false` in
`vite.config.js`) and plugin worker bootstrap, so the app starts faster and the
installers stay small.

**What blocks it today:**

- Seven test files read the text of `www/app.js` and assert on function names
  and formatting: `accessibility-api`, `app-initialization`,
  `audit-regressions`, `backlinks-related`, `menu-handlers`, `upload-menu-a11y`,
  `version-validation`.
- The `restore-source-formatting` Vite plugin rewrites the built bundle so
  those text assertions match, including replacing whole function bodies
  (`getBacklinks`, `getRelatedCards`). Retiring this coupling was already
  tracked as CS-011.
- `treeshake: false` is needed because of forward references in the flattened
  app scope.

**Steps:**

1. Move each remaining text assertion to a behavior test through
   `tests/helpers/app-layer-harness.js`, as was already done for
   `dataset-crypto.js`. A test should check what a function does, not how the
   bundle prints it.
2. Delete the `restore-source-formatting` plugin.
3. Turn on `minify: 'esbuild'` for `app.js` and the plugin worker. Keep source
   maps as separate build artifacts (useful for crash reports) but leave them
   out of the shipped desktop and mobile packages.
4. Re-check `treeshake`. If the forward-reference problem is gone after the
   flattening work, enable it; otherwise leave it off and note why.
5. Add a bundle-size budget to `npm run smoke` (raw and gzip size) so it can't
   silently grow back.

**Decision needed:** keep committing the built `www/app.js`? It exists so the
app can be opened straight from `file://` and so CI can detect bundle drift.
Once Tauri ships the app, the `file://` use case mostly disappears.
Recommendation: stop committing build output after the Tauri desktop release,
and build it in CI instead.

**Done when:** all tests pass without reading bundle text, the shipped bundle
is minified, and the size budget is enforced in CI.

---

## 2. Theme tokens

**Goal:** a theme can be described with **design tokens** (named colors, fonts,
radii and spacing) instead of raw CSS. Tokens can be applied on any platform,
including a future native UI, and are easy to validate for readability. Raw CSS
stays available as the **advanced** option.

**Today:** themes are a `css` string that overrides CSS variables and then
styles specific classes (`.card-tile`, `.card-tag`, `.header`). The app also
has two overlapping variable families (`--bg`, `--surface`, `--text`… and
`--bg-primary`, `--accent-color`, `--text-primary`…).

**Design:**

- A new optional manifest field, `tokens`, with `light` and `dark` sets:

  ```json
  "tokens": {
    "light": {
      "color.bg": "#f0f5ec", "color.surface": "#fafcf8", "color.border": "#b8cfb0",
      "color.text": "#24331f", "color.textMuted": "#5f7358",
      "color.accent": "#4a8c3f", "color.onAccent": "#ffffff",
      "radius.card": "8px", "radius.control": "6px",
      "card.shadow": "none", "card.borderWidth": "1px",
      "font.body": "Inter", "density": "comfortable"
    },
    "dark": { "color.bg": "#141f10", "...": "..." }
  }
  ```

- A fixed, documented token set of about 25 tokens: colors (background,
  surface, border, text, muted text, accent, text on accent, danger, warning,
  success, link, focus ring, tag background and text), shape (card and control
  radius, border width), elevation (`none`, `soft`, `hard`), typography (body,
  heading and mono font, from the bundled fonts or system font stacks) and
  density (`compact`, `comfortable`, `spacious`).
- Unknown tokens are rejected by the plugin validator. Values are type-checked
  (colors, lengths from a safe range, fonts from an allowlist), so a token theme
  can never inject CSS.
- **Readability check:** the validator warns when a theme's text and
  background colors fail WCAG AA contrast.
- **Accessibility wins:** high-contrast mode and the reading presets override
  theme tokens, never the other way round.
- **Precedence:** core defaults → theme tokens → theme `css` (advanced) →
  accessibility overrides.

**Steps:**

1. Consolidate the two CSS variable families in `www/styles.css` into one set
   that maps one-to-one onto the token names. Keep the old names as aliases for
   one release so existing CSS themes keep working.
2. Add `tokens` to the plugin package schema (`plugin-validator.js`,
   `types/index.d.ts`, `docs/api/PLUGIN_API.md`), with validation and the
   contrast warning.
3. Apply tokens on the web by writing them to CSS variables, using the same
   cleanup path that removes theme CSS on suspend.
4. Convert the six sample themes (Forest, Cyberpunk, Monochrome, Paper Atlas,
   Nocturne Console, Clear Harbor) to tokens first. Keep `css` only for effects
   tokens can't express, such as Cyberpunk's glow.
5. Add a token theme editor to **Plugin Manager → Create**: color pickers and a
   live preview that writes a theme package without any CSS.

**Done when:** a theme with only `tokens` fully restyles the app in light and
dark mode, the samples use tokens, and the authoring guide teaches tokens first.

---

## 3. Platform-neutral plugin UI

**Goal:** plugins describe their UI with a small **component vocabulary**
instead of HTML tags. Today the web app renders the vocabulary as HTML. A
future native app could render the same descriptions as native widgets, so
plugins would carry over unchanged.

**Today:** plugins call `h(tag, props, children)` with HTML tags from an
allowlist in `www/src/core/plugin-vnode.js`, and place UI with
`ui.inject(selector, vnode)` using CSS selectors into the app's DOM (`.header`,
`#main`, `body` in the samples). Both the tags and the selectors assume a web
page.

**Design: UI API v2.**

- **Components** (around 15, each with semantic props and no free-form styling):

  | Component | Purpose | Key props |
  | --- | --- | --- |
  | `Stack` | Vertical or horizontal layout | `direction`, `gap`, `align`, `wrap` |
  | `Text` | Any text | `variant` (`body`, `title`, `heading`, `caption`, `code`), `tone`, `weight` |
  | `Button` | Actions | `label`, `variant` (`primary`, `secondary`, `danger`, `plain`), `icon`, `onPress`, `disabled` |
  | `TextField` | Text input | `value`, `label`, `placeholder`, `multiline`, `onChange` |
  | `Toggle` / `Checkbox` | Booleans | `value`, `label`, `onChange` |
  | `Select` | Choice from a list | `options`, `value`, `onChange` |
  | `List` / `ListItem` | Rows of items | `title`, `subtitle`, `trailing`, `onPress` |
  | `Badge` | Tags and status chips | `label`, `tone` |
  | `Progress` | Progress bar | `value`, `max` |
  | `Divider` | Separator | none |
  | `CardLink` | Link to a card | `cardId` |
  | `Link` | External link, still permission-checked | `href`, `label` |
  | `Panel` | A titled container | `title`, `collapsible` |
  | `Image` | Safe images | `src` (data or allowed URLs), `alt` |

  Sizes such as `gap` take token names (`xs` to `xl`), not pixels, so the UI
  follows the active theme on every platform.
- **Named slots instead of CSS selectors:** `ui.mount(slot, node)` with a fixed
  list of slots, for example `header.actions`, `sidebar.section`,
  `card.badges`, `card.footer`, `card.detail.bottom`, `main.top`, `statusbar`.
  Full-screen experiences, such as the Kanban board or Pomodoro desk, use
  `ui.openView({ title, node })`, which each platform presents in its own way
  (a sheet on mobile, a pane or window on desktop).
- **Events:** `onPress`, `onChange(value)` and `onSubmit` carry plain values
  instead of DOM events, which also keeps the worker boundary simple.
- **Escape hatch:** an optional `web: { className }` prop, used only by the web
  renderer and ignored elsewhere, so advanced desktop plugins can still use
  their own CSS.
- **Component overrides** (`ui.registerComponent`, App layer): each overridable
  component (`Card`, `CardList`, …) gets a documented props contract, and its
  render function returns v2 nodes.

**Compatibility:**

- The manifest declares `"uiApi": 2`. Plugins without it keep working with the
  current HTML-tag API **on the web renderer only**, during a deprecation window
  of at least two minor releases. The plugin manager labels them
  "Desktop/web only".
- `ui.inject(selector, …)` and `ui.replace(selector, …)` are deprecated in favor
  of slots.

**Steps:**

1. Write the vocabulary and slot specification in `docs/api/PLUGIN_UI.md` and
   the types in `types/index.d.ts`.
2. Build the web renderer in `plugin-vnode.js`: map each component to
   accessible HTML with built-in ARIA roles, focus handling and 44 px touch
   targets. Plugins get accessibility for free instead of having to remember
   it.
3. Add slots to the app's layout and implement `ui.mount` and `ui.openView`
   in `plugin-api.js`, and on the worker side in `plugin-worker-bootstrap.js`.
4. Extend the validator to check v2 trees (known components, prop types).
5. Port all sample and advanced plugins to v2. They are the test bed: anything
   they can't express means the vocabulary is missing something.
6. Update the plugin authoring guide, API reference, sample README and the
   `cardspoke-plugin-dev` and `cardspoke-plugin-review` skills.

**Done when:** every sample plugin uses only v2 components and slots, v1
plugins still run on the web with a deprecation notice, and renderer tests
cover each component's output and accessibility attributes.

---

## 4. Tauri shells

**Goal:** replace the Electron desktop shell and the Capacitor mobile shell
with **Tauri 2**. Tauri uses the operating system's own web view, so
installers drop from roughly 100 MB to a few MB, memory use falls, and one
shell project covers Windows, macOS, Linux, iOS and Android.

### 4a. Desktop

**Map every Electron feature to Tauri:**

| Electron today (`desktop/`) | Tauri |
| --- | --- |
| `app://` custom protocol serving `www/` | Tauri's built-in asset protocol serving the production `dist/` build |
| CSP and URL policy (`lib/url-policy.js`) | CSP in `tauri.conf.json`; navigation guard, with external links opened through the opener plugin and the same allowlist |
| Preload bridge `window.cardspokeDesktop.storage` (`info`, `readAll`, `write`, `remove`, `setActive`, `chooseFolder`, `openFolder`, `onChange`) | Rust commands with the same names, behind a small JS adapter that exposes the **same** `window.cardspokeDesktop` object, so the web code doesn't change |
| `lib/data-folder.js`: key validation, 256 MB cap, `.trash/`, `storage.json` settings | Ported to a Rust module with the same rules and the same file layout |
| Folder watcher | The `notify` crate, emitting the same `changed` events |
| `lib/window-state.js` | `tauri-plugin-window-state` |
| Native menu (File → Change Data Folder…) | Tauri menu API |
| electron-builder installers | Tauri bundler: NSIS or MSI (Windows), DMG (macOS), AppImage and deb (Linux) |
| electron-updater (`latest*.yml`) | `tauri-plugin-updater` with a new signing key pair |

**Security:** Tauri 2 grants capabilities explicitly. The web view gets only
CardSpoke's own commands. No general file-system, shell or HTTP plugin is
exposed to app or plugin code, which matches the Electron preload's narrow
design.

**Data compatibility:** the data folder format and default location
(`Documents/CardSpoke`) stay the same. The shell's settings file moves from
Electron's `appData/CardSpoke/storage.json` to Tauri's app config folder, so
the CLI (`cli/cardspoke.js`) must check both locations. No Electron build was
ever published, so there are no installed users to migrate.

**Web view differences to verify** (WebView2 on Windows, WKWebView on macOS,
WebKitGTK on Linux):

- Plugin workers: creation, `postMessage` and termination.
- `crypto.subtle` for PIN encryption; the app's origin must count as a secure
  context.
- The service worker isn't needed inside Tauri; turn its registration off there.
- Fonts, drag-and-drop reordering, the clipboard and file import/export dialogs.
- WebKitGTK's minimum version on supported Linux distributions.

**Testing and CI:**

- Port `desktop/test/*` to Rust unit tests for the data-folder module.
- Keep the JS adapter under `uvu`.
- Add a `tauri-driver` WebDriver smoke test on Linux and Windows. macOS has no
  WebDriver support, so it gets a manual checklist in `.ai/qa.md`.
- Add the Rust toolchain to CI.
- Update `.release/config.json`, because the required asset names change from
  electron-builder's to Tauri's. Coordinate this with the shared release
  infrastructure pin.

**Cutover:** build Tauri next to Electron in `src-tauri/`. Remove `desktop/`
(Electron) once Tauri passes the same desktop QA checklist on all three
operating systems.

### 4b. Mobile

**Start with a spike, with a go/no-go gate.** Tauri's mobile support is newer
and has fewer plugins than Capacitor's. Before committing, build CardSpoke
with Tauri on one iPhone and one Android phone and check:

- [ ] Plugin workers, `crypto.subtle`, IndexedDB and storage persist across app restarts.
- [ ] Keyboard, viewport and safe-area behavior while editing a long card.
- [ ] Android back button and app lifecycle (pause, resume, save on background).
- [ ] Import and export through the system file picker and share sheet.
- [ ] Data saved in the app's own data folder through the same Rust data-folder module as desktop.
- [ ] Startup time and memory use compared with the current Capacitor build.

If the gate passes, Tauri replaces Capacitor (`capacitor.config.json`, the
`@capacitor/*` dependencies and `docs/guides/README.CAPACITOR.md`). If it
fails, desktop still moves to Tauri, mobile stays on Capacitor, and both
continue to share the same web bundle. The gate is re-checked each Tauri
release.

**App store review:** CardSpoke runs plugin code that users install. Before
the first App Store and Play Store submissions, review the current store
guidelines on downloaded and interpreted code, and adjust the plugin gallery
on mobile if needed. For example, it could offer only reviewed plugins there,
while sideloaded JSON plugins stay on desktop.

**Mobile is "done" for the first release when** both stores accept a signed
build, the spike checklist passes in QA, and mobile security hardening (see
[Security & Safety](../policies/SECURITY_AND_SAFETY.md)) is complete.

---

## 5. Device-to-device sync

**Goal:** a dataset used on a computer and a phone stays in step **without a
CardSpoke server**. Changes that don't touch each other merge automatically.
Changes that collide are shown to the user, who chooses how to settle them.
Nothing is ever lost silently.

### The rule

When two devices sync, CardSpoke compares each one's changes against the
**last state they agreed on** (the *base*), card by card.

- **Merged automatically:** any change on one device to a card the other
  device didn't touch. That includes new cards, edits, moves, deletions,
  bookmarks and tags. For example, a card added on desktop simply appears on
  mobile.
- **Needs the user to decide:**
  - both devices edited the same card;
  - one device edited a card and the other moved it or changed its order;
  - one device edited a card and the other deleted it, or deleted a card
    above it;
  - both devices moved the same card to different places;
  - the merged moves would put a card inside itself.

The full decision table is below. Timestamps are used only for display, never
to pick a winner, so a wrong clock on one device can't lose data.

### Data model changes (schema v5)

- **`syncId`:** a stable ID for each dataset, the same on every device that
  syncs it. It also fixes the existing import problem where an imported
  backup either overwrites a dataset or duplicates it.
- **`deviceId`:** one per installation, never synced.
- **Per-card position:** today, order lives in each parent's `children` array
  and in `rootOrder`, so adding two cards to the same parent changes the
  parent on both devices. Instead, each card stores its own placement: its
  `parentId` plus a sortable position key (fractional index). The kernel keeps
  deriving `children` and `rootOrder` from those, so the rest of the app
  doesn't change. A card's placement then belongs to that card alone, which
  makes "who moved what" exact.
- **Tombstones:** deleted cards leave a small `{ id, deletedAt }` record. It is
  kept until every known device has synced past it, or for 180 days.
- **Synced vs device-only settings:**
  - Synced: cards, tags, bookmarks, dataset name and the trash.
  - Per device: view mode, recent cards, theme choice, undo history and which
    plugins are enabled.
  - Installed plugin packages: sync the list, but a plugin must be enabled on
    each device separately, because a plugin is code and may need permissions
    there.

### Merge decision table

Per card, comparing base → this device (L) and base → other device (R):

| L \ R | unchanged | added | edited | moved/reordered | deleted |
| --- | --- | --- | --- | --- | --- |
| **unchanged** | — | add | take R | take R | delete |
| **added** | add | n/a (IDs are unique) | n/a | n/a | n/a |
| **edited** | keep L | n/a | **conflict** (identical edits merge) | **conflict** | **conflict** |
| **moved/reordered** | keep L | n/a | **conflict** | same place: keep; else **conflict** | **conflict** |
| **deleted** | delete | n/a | **conflict** | **conflict** | delete |

In addition:

- **Deleted parent:** deleting a card deletes the cards under it. If the other
  device edited or added any card in that subtree, it's a conflict.
- **Cycles:** after merging, the tree is checked. Moves that would create a
  cycle become conflicts.
- **Links and tags:** renaming a card rewrites `[[links]]` in other cards, and
  renaming or merging a tag edits every card that has it. Those rewrites are
  ordinary card edits and follow the table. The conflict screen says what
  caused them, for example "Renamed *Chapter 3* on Desktop".
- **Bookmarks:** merged as a set, by the same three-way rule.

### Settling conflicts

- Non-conflicting changes are prepared together with the conflicts and
  applied **all at once** when the user finishes, or not at all if they
  cancel. CardSpoke writes an automatic backup before applying any sync.
- The conflict screen lists each conflict with both versions side by side
  (title, text, tags, and where the card sits in the tree), labelled by device
  name ("This Mac", "Pixel 8"). Choices per conflict:
  - **Keep this device's version**
  - **Keep the other device's version**
  - **Keep both:** the other version becomes a sibling card titled "*Title*
    (from Pixel 8)". This is not offered when the conflict is a deletion.
  - For edit vs move: **Keep both changes** (apply the edit *and* the move).
- Bulk choices: "Use this device for all" and "Use the other device for all".
- Unfinished resolutions are saved, so the user can come back later. Syncing
  that dataset waits until they're done.
- The whole sync is one undo step on the device that applied it.

### Engine

- A pure module, `www/src/core/sync-merge.js`, with no DOM or storage access:
  `merge(base, local, remote) → { merged, conflicts, summary }`. The same module
  is used by the app and the CLI.
- **Property-based tests:** generate random operations on two copies of a
  dataset and check that:
  - every non-conflicting change survives;
  - the result is always a valid tree;
  - merging the same input twice gives the same result;
  - swapping the two devices gives the same merged data with mirrored
    conflicts.
- A fixture test for every cell of the decision table.

### Transports

The engine only merges snapshots, so it doesn't care how they travel. Each
step below works on its own:

1. **Sync file** (first, works on every platform including the web): **Share
   for sync** writes `<dataset>.cardspoke-sync` (snapshot, `syncId`, device,
   base reference, encrypted if the dataset has a PIN). Opening it on another
   device runs a merge instead of an import. It can travel by AirDrop, email,
   USB or a messaging app.
2. **Sync folder** (after Tauri desktop): the user points every device at a
   folder that Dropbox, iCloud Drive, OneDrive or Syncthing already syncs.
   **Each device writes only its own file**
   (`<syncId>/<deviceId>.json`) and only reads the others' files, so those
   services never see two devices editing the same file and never create
   "conflicted copy" files. Desktop syncs when its file watcher fires; mobile
   syncs on launch and when brought to the front. Mobile folder access (Android
   Storage Access Framework, iOS security-scoped bookmarks) needs native code
   and comes after the mobile shell is settled.
3. **Direct local-network sync** (optional, later): pair devices with a QR code
   and sync over Wi-Fi, with no cloud involved.

Each device stores, **for each other device**, the snapshot they last
agreed on. That's the base for the next merge, so three or more devices work.

**Encrypted datasets:** sync files and folder files use the same AES-GCM
envelope as the dataset. Every device needs the same PIN, and merging happens
only while the dataset is unlocked.

### Out of scope

Hosted sync on a CardSpoke server, real-time co-editing, and sharing a dataset
between different people remain out of scope.

---

## Open decisions

These need an answer from the owner before the affected work starts.

1. **Moving a parent:** if one device moves a card's *parent* and the other
   edits the card itself, the card's own placement doesn't change.
   Recommendation: merge automatically and don't treat it as a conflict.
2. **Two different edits to the same card:** for example, one device changes
   only the tags and the other only the text. Recommendation: still a
   conflict, as specified. Field-level auto-merge can be added later if
   conflicts turn out to be common.
3. **Committed `www/app.js`:** stop committing build output after the Tauri
   desktop release (recommended), or keep it.
4. **Mobile store policy for plugins:** decide after the guideline review in
   4b.
5. **Tombstone lifetime:** 180 days is proposed. A device that hasn't synced
   for longer must do a full compare, with every difference shown as a
   conflict.
