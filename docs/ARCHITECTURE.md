# Backlinks Navigator Architecture

Backlinks Navigator adds a floating popup to Joplin's CodeMirror 6 Markdown editor. The popup has
two tabs: Backlinks for notes that link to the current note, and Outgoing Links for notes the current note
links to. Selecting an entry opens the target note.

The UI is mounted in the editor scroll container's parent, so it stays put while the document
scrolls beneath it. It does not use Joplin's panel or webview API.

## Request Flow

1. The content script reads the current note id from the editor.
2. The user opens the popup through the command, toolbar button, menu item, or indicator badge.
3. The popup asks the plugin host for backlinks and outgoing links.
4. The host searches or parses note bodies, resolves note metadata, and returns `LinkItem` rows.
5. The content script filters, groups by linked note, displays, and keyboard-navigates those rows.
6. Selecting a row asks the host to open the note. Ordinary current-window selections also try to
   scroll to the matched reference or anchor when the row has a navigation target; a group header,
   and every row in compact view, stands for its note as a whole and has none. Alternate gestures open the note without pending
   scrolling or highlighting.

## Main Pieces

### Plugin Shell

- `src/index.ts` boots the plugin and does registration only: settings, the content script and its
  message handler, commands, and toolbar/menu integration.
- `src/host/messageHandler.ts` answers content-script requests (see [Message Boundary](#message-boundary)).
- `src/host/navigation.ts` opens a requested note in the current window, a new window, or a Note
  Tabs tab, resolving each alternate gesture's configured behavior.
- `src/host/ignoredNotebooks.ts` implements the folder context-menu toggle for the ignore list.
- `src/host/toast.ts` shows host-side toast notifications.
- `src/host/settings.ts` defines user-facing settings. Notebook ids have no copy affordance in
  Joplin's UI, so the ignored-notebook list is built from a folder context-menu toggle
  (`src/host/ignoredNotebooks.ts`) rather than by typing ids.
- `src/messages.ts` defines the request and response shapes shared across the host/content-script
  boundary, as one `Protocol` map from message type to request and response.
- `src/types.ts` defines shared domain types, including `LinkItem`.
- `src/navigationTarget.ts` pairs both sides of a navigation target. The host captures each target's
  offsets, exact source text, and nearby context; the content script validates those offsets
  against the editor text and relocates shifted matches without parsing Markdown.

### Link Discovery

- `src/host/backlinksService.ts` finds notes that mention the current note id, verifies their rendered
  Markdown links, and returns one backlink row per valid link use.
- `src/host/outgoingLinksService.ts` reads the current note and returns one outgoing-link row per distinct target-note-and-anchor destination. Repeated links to the same destination are collapsed into that row.
- `src/host/joplinRepository.ts` is the host's narrow read-only Data API boundary. It owns endpoint
  paths, field selection, bounded pagination, and response normalization — including the `Untitled`
  fallback for empty note titles, so every row-building caller agrees on it; the link services own
  parsing, error policy, and request-scoped caches.
- Each service also exposes a counting entry point (`countBacklinks`, `countOutgoingLinks`) that
  shares the discovery work but stops before row enrichment. See [Indicator Counts](#indicator-counts).
- `src/markdown/markdownParser.ts` normalizes CRLF and lone CR line breaks to `\n`, then creates
  one standalone Lezer tree and line index per body. Parsed offsets therefore match CodeMirror's
  document text. The
  focused helpers in `src/markdown/` — `linkExtraction.ts`, `markdownHeadings.ts`, `htmlAnchors.ts`,
  and `snippetExtraction.ts` — share that context for links, headings, HTML anchors, sections, and
  rendered-text previews. `src/markdown/markdownDelimiters.ts` adds the `==highlight==` and
  `++insert++` inline nodes Lezer lacks, so their delimiters strip like any other Markdown mark.
- `src/markdown/markdownText.ts` centralizes logical-label extraction, CommonMark unescaping, and the
  consumer-specific visible-text policies used by headings and snippets.
- `src/host/noteMetadata.ts` resolves note and notebook metadata with per-call caching, and expands
  the ignored-notebook setting to the notebooks nested under it (`expandIgnoredFolderIds`). The
  caches hold lookup promises, so concurrent requests for the same id share one round trip.
  `resolveNoteMeta` and `resolveNoteWithBody` take separately typed caches, so a lookup made
  without the body can never be served to a caller that needs it.
- `src/host/concurrency.ts` runs a pass's per-row lookups a bounded number at a time
  (`LOOKUP_CONCURRENCY`) and keeps results in input order, so concurrency doesn't change row order.
- `src/linkSort.ts` centralizes row ordering.
- Both services accept the same `LinkFilters` (see `src/types.ts`): notes and notebooks the user
  excluded. Backlinks filter on the `parent_id` the search already returns; outgoing links filter
  once each target note is resolved, since a destination is only a target id until then. The counting entry
  points apply the same filters, so the badge can't drift from the panel. Filtering applies to
  results only — a note inside an ignored notebook still shows its own links.
- `src/host/messageHandler.ts` loads the filters and expands the ignored notebooks before handing
  them to a service. The indicator's two counters share the filters, and overlapping requests share
  one in-flight filter load. Each load lists folders only when the ignored-notebook setting is
  nonempty; that listing may span multiple Data API pages. The filter load is not cached once it
  settles.

### Editor Integration

- `src/contentScripts/backlinksNavigator.ts` is the content-script entry point and does wiring only:
  it reads the current note id, connects the two controllers, registers the editor commands, and
  routes note switches and settings updates to them.
- `src/contentScripts/panelController.ts` owns the popup for each editor view: opening and closing
  it, loading both directions with stale-response protection, forwarding navigation requests, and
  recording the pending scroll it applies once the target note loads. It tells the indicator when
  the popup opens or closes and hands it freshly loaded rows through callbacks, so the two
  controllers don't import each other.
- `src/contentScripts/indicatorController.ts` owns badge visibility, cached counts, refresh scheduling,
  and stale-response protection for each editor view.
- `src/contentScripts/editor/pendingScroll.ts` places the cursor on, scrolls to, and highlights a
  host-resolved source range, retrying briefly while the note's content settles.
- `src/contentScripts/editor/pluginSettings.ts` stores editor-side settings in a CodeMirror facet so
  UI behavior can update without rebuilding the editor extension.
- `src/contentScripts/editor/noteIdWatcher.ts` reports note changes inside the reused editor view.
- `src/contentScripts/editor/referenceHighlight.ts` briefly highlights the matched reference after
  navigation.

### UI

- `src/contentScripts/ui/backlinksPanel.ts` renders the floating two-tab popup, filter input,
  expand/collapse toggle, keyboard navigation, loading/empty/error states, and row previews.
- `src/contentScripts/ui/backlinkIndicator.ts` renders the optional editor-corner badge showing
  inbound and outbound linked-note counts.
- `src/contentScripts/linkGroups.ts` holds the grouping rules shared by the popup and the
  indicator: `buildPanelRows` turns link rows into visible panel rows, `countLinkedNotes` counts
  linked notes for the tab counts and the badge, and `linkForRow` gives the link a row opens. See
  [Grouping](#grouping).
- `src/contentScripts/ui/fuzzyFilter.ts` handles popup filtering.
- `src/contentScripts/ui/editorOverlay.ts` mounts both floating elements into the editor scroll
  container's parent, keeps them clear of the scrollbar, and injects their stylesheets. The popup
  and the badge are positioned by one implementation rather than two that happen to match.
- `src/contentScripts/ui/panelTheme.ts` generates the popup and indicator CSS using Joplin theme
  variables. Their shared anchoring is one constant, matching `editorOverlay.ts`.

## Message Boundary

Joplin gives the plugin host API access and the content script editor access. The two sides
communicate through `context.postMessage(...)`, which behaves like request/response. The content
script sends through `request` in `src/contentScripts/bridge.ts`, and the host answers from a
handlers object in `src/host/messageHandler.ts`; both are typed from `Protocol`, so each message is paired with its
response at compile time. Both sides ship in the same plugin, so responses are trusted to match the
protocol rather than re-validated; the content script only handles a missing response. Settings are
normalized once, on the host, when they are loaded.

- `getBacklinks` returns backlink rows.
- `getOutgoingLinks` returns outgoing-link rows.
- `getIndicatorState` returns `LinkCounts` for the badge, unless the indicator is disabled.
- `getContentScriptSettings` returns editor-side settings.
- `openNote` opens a target note, using the configured current-window/new-window/Note Tabs behavior.
  Ctrl-click, Ctrl-Enter, and middle-click each have an independent alternate-navigation setting.
- `openPanel` runs the host command that opens the popup.
- `setCollapseDetails` stores the popup's compact/detailed choice as a setting.

## Link Model

Both tabs use `LinkItem`, a union discriminated by `direction`. The shared fields (title,
notebook, section, snippet) are what the panel renders; each variant adds only what its direction
has:

- `Backlink` (`in`): a link from another note to the current note, with `occurrenceIndex` locating
  the occurrence in its source note.
- `OutgoingLink` (`out`): a link from the current note to another note, with the `anchor` it
  targets.

Each service returns its own variant, and `Protocol` types each link response by direction.

Backlinks are occurrence-based because the same source note can link to the current note many times.
Inline links and valid full, collapsed, or shortcut reference links each count at the rendered use;
an unused reference definition does not count. Images, raw HTML, bare destinations, code, comments,
undefined references, and malformed note destinations are not links in this model.

Outgoing links are destination-based, where a destination is a target note plus an optional
anchor: `[a](:/id)` and `[b](:/id#some-anchor)` produce separate rows, while repeats of either
collapse into one row. The row's `anchor` holds the fragment (empty for a whole-note row) and
`section` names what it resolves to, which the panel always shows for anchored rows so they can be
told apart from the note's own row.

An anchor resolves in priority order: first against the heading index (`parseMarkdownHeadings` in
`markdownHeadings.ts`), then against the HTML-anchor index (`parseHtmlAnchors` in `htmlAnchors.ts`).

The shared Lezer heading index excludes heading-like text in code blocks, recognizes ATX and Setext
headings, and records each heading's rendered text and source range. Anchor slugs use Joplin's
`fork-uslug` with the plugin's existing global duplicate policy (`intro`, `intro-2`, `intro-3`, …).
The HTML-anchor index scans only Lezer-recognized inline/block HTML regions for explicit `id`/`name`
attributes, e.g. `<a id="in3b65">The MERN stack</a>`; comments and code are excluded by syntax-tree
structure. An element's rendered text becomes the row label, falling back to the raw slug when
that text is empty. Its preview uses the first nonempty snippet from the anchor's line through the
next four lines, falling back to the note opening if none is found. An anchor that names neither a
heading nor an HTML anchor falls back to the raw slug and note opening.

Snippet extraction walks the same tree with a prose policy: Markdown/HTML markers and link
destinations are omitted, while link labels, image alt text, inline code, escapes, and entities are
rendered as visible text. Code blocks, reference definitions, and thematic breaks do not become
opening previews.

The heading index also bounds anchored-section previews, supplies backlink section labels, and gives
editor navigation the exact source range to highlight; the HTML-anchor index likewise provides the
source range editor navigation highlights for non-heading anchors.

## Grouping

Both tabs group their rows by linked note. A note with several rows — backlink occurrences, or
outgoing whole-note and anchored destinations — gets a header showing its title, notebook, and
link count, with the links nested beneath it. A note with a single link stays one ordinary row.
An outgoing whole-note destination is not nested: the header already opens the note without
scrolling, so only the note's anchored destinations appear beneath it, though the header's count
still includes it. When expanded,
an outgoing header previews the note's opening (`OutgoingLink.noteOpening`, carried on every
outgoing row because a note may be linked only through its anchors). A backlink header has no
snippet: its context is in the occurrences beneath it.
Grouping is display only: the host still returns one `LinkItem` per occurrence or destination.

One expand/collapse details choice applies to both tabs; there is no per-group state.
Collapsing hides nested rows and all context previews (snippets and headings), leaving a uniform
one-line-per-note list. Every row in it opens its note without scrolling, even a note's only
link: with no context shown, rows that look alike shouldn't land in different places. Expanding shows nested occurrences/anchors and context snippets on every
row; the `showBacklinkHeading` setting adds the nearest heading above each backlink when expanded.
The toggle (or Alt+Up / Alt+Down, which leave Alt+Left/Right to macOS word-wise caret movement in
the filter) applies the choice to the editor's own settings facet, so its next popup opens the same
way, and reports it to the host, which stores it in the hidden `collapseDetails` setting for the
next startup. That setting isn't pushed back to editors: the toggling editor already has it, and a
push could lag behind a later toggle. Other open editors pick it up with their next settings push.

Counts are linked notes rather than rows — the tab counts and the badge alike — so they don't
change when panel details are expanded or collapsed, and don't depend on any display setting.

## Indicator Counts

The badge renders two numbers, so the host counts links for it instead of resolving `LinkItem`
rows. `countBacklinks` and `countOutgoingLinks` reuse each service's discovery step and skip the
enrichment: no snippets, no section headings, no notebook titles, and — the expensive part — no
outgoing target-body fetch or parse. Discovery still reads source bodies and performs the Lezer
parse needed to distinguish rendered links from code and examples. Counting outgoing links also
costs one body-less lookup per distinct target note, shared across its whole-note and anchored
destinations. Both the panel and count drop targets whose lookup fails for any reason, including
permanent deletion or a transient API failure. A link to a _trashed_ note is not
broken: it still opens, so both the panel (which labels it "Trash") and the count keep it. Trashed
notes never appear as backlinks, because Joplin's search does not return them.

`LinkCounts` holds the number of distinct linking notes and linked notes, matching the panel's
groups (see [Grouping](#grouping)). Counting backlinks still parses each candidate to confirm it
really links here, and counts each note once.

Opening the panel still fetches full rows for both directions, deliberately: the panel must not show
results that went stale while the note sat open. Those rows also refresh the badge's cached counts
(`countLinkedNotes`), so clicking the indicator brings it up to date.

## Navigation Model

For ordinary current-window selections, both directions can carry a pending scroll, recorded by
the content script before navigation and applied after the next note id change: it places the
cursor, scrolls the target into view, and highlights it briefly. Alternate gestures and compact
view (see [Grouping](#grouping)) bypass pending scrolling and highlighting. The host opens a new window or Note Tabs tab by note id alone, ignoring
the anchor in those modes.

- Backlinks carry the host-resolved range of the exact rendered Markdown-link use in the source
  note. This also highlights reference-style uses instead of their definitions. A group header
  stands for its note rather than one occurrence, so selecting it opens the note without scrolling.
- Outgoing links to an anchor scroll to the heading that anchor names, or to the explicit HTML
  anchor (`<a id="…">`) it points at. The anchor is also passed to the host, which opens
  `:/<id>#<anchor>` so Joplin's own navigation agrees.
- Outgoing links without an anchor simply open the destination note.

Each resolved navigation target includes its exact Markdown source and up to 32 characters of
context on either side, taken from the parsed body so the offsets use the editor's `\n` line breaks.
The editor first accepts the supplied offsets when both the exact text and context match. Otherwise,
it accepts a unique exact-text match, or uses the context to distinguish repeated matches. If that
search is inconclusive, it falls back to the supplied offsets when the exact text still matches
there, even if the context changed. If none of these checks resolves the target, the note stays
open without forcing a cursor position or highlight.
The delayed scroll reassertion validates the target again in case the text changed after loading.
All Markdown parsing runs on the host; the content script does not import Lezer.

## Build

`npm run dist` typechecks, bundles with esbuild through the shared `@bwat47/joplin-plugin-scripts`
package, and creates the plugin archive in `publish/*.jpl`.

The content script entry is listed in `plugin.config.json` as an `extraScripts` entry. CodeMirror
packages are externalized because Joplin provides them at runtime. The shared configuration
also lists Lezer as external, but only the host imports it, so Lezer is bundled into `index.js`.

## Design Intent

Fallow checks runtime imports between the host (`src/index.ts` and `src/host/`), the editor
(`src/contentScripts/`), shared code (the rest of `src/`), and the Joplin API (`api/`).
Both runtimes can import shared code, and only the host can import Joplin API values.
Type-only imports can cross these boundaries. Run `npm run lint:boundaries` to check the rules.
Fallow keeps the generated API files in its import graph and filters out their dead-code and
complexity findings.

The project keeps a few boundaries clear:

- Joplin API work stays in the plugin host.
- Data API reads go through one injected repository created by the plugin entry point.
- Editor and DOM work stays in the content script.
- Link parsing stays in Joplin-free helpers used by the host.
- Display rules stay in one place so the panel and indicator agree.
- Settings are normalized before they reach editor UI code, in the units the user set them in:
  panel dimensions stay in pixels and percent from the settings screen through to the generated CSS,
  so `panelDimensions.ts` validates each one against a single range.

The result is a small loop: read note id, find links, display rows, open the selected note.
