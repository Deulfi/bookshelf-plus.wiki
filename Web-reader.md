# Web reader

*Read in Browser* on a book page (or the cover in *Continue reading*) opens the built-in reader. It
reads EPUB, MOBI, AZW3, FB2 and CBZ files; scripts inside a book are blocked.

Tap near the top or bottom edge to show the bars; they hide again after a few seconds. In scroll
mode, keep scrolling past the end of a chapter to load the next one (and past the start to go back).
On the last page of a book, a label says *Last chapter*. In comics (CBZ), the page counter counts
the comic's pages and the chapter buttons turn the page.

Your settings are saved to your account. One of them, *Keep the screen on while reading*, is off by
default. It only appears over HTTPS and in browsers that support it.

## Reading position

The reader shares the KOReader progress sync record with KOReader and Readest. EPUB positions are
stored as KOReader XPointers (`/body/DocFragment[12]/body/p[3]`), so each app opens where another
left off. When another device read on since you last read in this browser, the reader asks where to
continue. *Reader settings → Sync* can switch that to always use the latest position.

A book's page shows the chapter and its number, such as 151/1,100. The pencil next to it lets you
set the position yourself, by percentage or by chapter. *Chapter list* shows which number belongs to
which chapter: Bookshelf+ counts the entries in the table of contents, so its numbers can differ
from the ones in the titles.

In KOReader, *Progress sync → Document matching method* can stay on *Binary*. *Filename* works too,
if the file on the e-reader has the name shown on the book's page.

## Reading sessions

*Reading sessions* on a book's page lists when and how long you read, in the web reader, KOReader
and Readest. KOReader's sessions come from its statistics, so they need the statistics sync. Press a
session to continue where it ended.

The web reader shows up with its browser and system, such as *Web reader (Brave PWA, Android)*. You
can give it another name under *Reader settings → This device*. Every browser keeps its own name.

## Arranging the bars

*Settings → Web reader* shows a small preview of both bars; *Edit bars* opens the bar editor: drag
elements from *Available elements* into the top or bottom bar, drag them to reorder, or use the
arrow buttons (handy on a phone). The gear on an element shows its options, for example the text of
the chapter counter. *Behaviour* sets how the bars hide and how far to scroll past a chapter end.

The same editor is in the reader itself (*Reader settings → Arrange the bars*, or the *Bar editor*
element), and saving there changes the bars right away. While the *Scroll distance* field has
focus, scrolling fills a meter that shows how far that is. Administrators get a second editor,
*Web reader: server-wide defaults*, for the bars, themes and fonts everyone starts from.

The default bottom bar has a **progress button**: it shows the percentage and opens the progress
slider. For web novels with thousands of chapters, try the **chapter progress bar** from the palette:
it only moves within the current chapter, so a slip never jumps hundreds of chapters.

The two **status lines** are small text at the top and bottom edge that stays when the bars hide. By
default they show the chapter title and clock, and the page counter and progress. Set them to show
only in full screen, or empty them, in the same editor.

## Offline reading

Installed as an app (PWA, needs HTTPS), Bookshelf+ keeps the last five books you opened and those
marked with *Send to reader* on the device, up to 1 GB. When the server can't be reached, the app
opens the book you read last. Reading time and position are sent later; if another device read on in
the meantime, its position stays. Signing out removes the saved books.

## Tap areas (page mode)

*Reader settings → Tap areas* picks which part of the screen turns pages or shows the bars; the
*Preview* button next to it shows the areas over the page (the settings step aside) until you click,
and they show briefly when you switch to page mode.

Patterns are small text grids that are stretched over the screen: one line per row, one character
per column, `L` previous page, `R` next page. Empty space (a space or a `.`, which editors show)
shows or hides the bars; `T` does the same explicitly. Add your own as files in
`<data dir>/reader/taps/`; the file name (without extension) is the pattern's name. More rows and
columns give finer control:

```
LL  RR
LL  RR
LL  RR
```

Keep some empty space in a pattern, or the bars can't be reached in page mode. Built in: Thirds,
Kindle, Edges, Halves, L-shape and Fine grid.

## Configuration files

Everything around the book is JSON in three layers, each merged on top of the previous one:

1. **Built-in defaults:**
   [`bookshelf/reader/defaults/`](https://github.com/Deulfi/bookshelf-plus/tree/main/bookshelf/reader/defaults)
   (`layout.json`, `settings.json`, `themes.json`). *Settings → Web reader → current defaults* shows
   the result.
2. **Server-wide overrides:** files with the same names in `<data dir>/reader/` (`/data/reader/` in
   Docker). They apply to every user. A file with a syntax error is skipped and logged.
3. **Per-user file:** `<data dir>/reader/users/<username>.json`. The bar editor writes its `layout`
   part; *Settings → Web reader → Advanced* shows and edits the whole file, and you can also edit it
   on disk or drop in one you got from someone else. A broken file is ignored (the settings page
   says why) instead of breaking the reader.

Merge rules: objects merge key by key, and `layout.top`, `bottom`, `statusTop` and
`statusBottom` replace the default list.
`themes`, `settings.fonts`, `settings.sections` (by `id`) and each section's `controls` (by `key`)
merge entry by entry, so you only list what you add or change. `"hidden": true` removes an entry.

```json
{
  "layout": {
    "top": ["exit", "chapter-title", "spacer", "toc", "settings"],
    "bottom": ["prev-chapter", {"id": "progress-text", "format": "both"}, "spacer", "next-chapter"],
    "autohide": {"delayMs": 5000}
  },
  "themes": [
    {"id": "night", "label": "Night", "scheme": "dark", "bg": "#101418", "fg": "#c9d1d9", "link": "#58a6ff"},
    {"id": "gray", "hidden": true}
  ],
  "settings": {
    "fonts": [{"id": "literata", "label": "Literata", "file": "Literata.woff2", "stack": "serif"}],
    "sections": [
      {"id": "text", "controls": [
        {"key": "fontSize", "max": 48},
        {"key": "wordSpacing", "type": "range", "label": "Word spacing", "min": 0, "max": 0.5,
         "step": 0.05, "default": 0, "unit": "em", "css": "p { word-spacing: {value}em !important; }"}
      ]}
    ]
  }
}
```

- **Bar elements:** `exit`, `title`, `chapter-title`, `spacer` (flexible), `space` (fixed width),
  `toc`, `search`, `settings`, `bar-editor`, `theme-toggle`, `fullscreen`, `orientation-lock`
  (Android, in full screen), `time`, `battery`, `progress-popover`, `prev-chapter`,
  `next-chapter`, `prev-page`, `next-page`, `go-back`, `go-forward`, `progress-bar`, `progress-text`,
  `chapter-progress`, `chapter-counter`, `page-counter`, plus any plugin. Their options are the ones
  the bar editor shows (e.g. `{"id": "chapter-counter", "format": "Ch. {current}"}`).
- **Themes:** `id`, `label`, `scheme` (`light`/`dark`), `bg`, `fg`, optional `link`, `accent` and
  extra `css` for the book.
- **Fonts:** `id`, `label`, `stack` (a CSS font list); put font files in `<data dir>/reader/fonts/`
  and reference them with `file`.
- **Controls:** `range`, `select`, `segmented`, `toggle`, `color` and `themes`. A control with a
  `css` template (`{value}` is replaced) adds its own setting; select and segmented options can carry
  their own `css`. The built-in keys `theme`, `fontFamily`, `flow`, `tapPattern`, `autoAdvance`,
  `keepAwake`, `maxWidth`, `margin`, `columns` and `syncConflict` drive the reader itself.
- **Chapter auto-advance:** `layout.chapterFlow` sets `overscrollPx` (how far to keep scrolling),
  `settleMs` (how long to rest at the end before overscroll counts, so a fast fling stops at the
  chapter end), `resetMs` and `cooldownMs`. The numbers are detailed in
  [Tuning](Tuning).

## Writing a bar element (plugin)

Bar elements are small JavaScript modules. Put a `.js` file in `<data dir>/reader/plugins/` and it
appears in the bar editor for every user; nothing else to configure. Only whoever runs the server
can add plugins, since they run in the reader with the user's login.

Since 0.4.13 the reader blocks inline scripts. Use `addEventListener` instead of `onclick="…"` in
HTML, and no `eval`.

```js
export default {
  id: 'clock',                                   // name used in the layout
  label: 'Clock',                                // shown in the bar editor
  options: [{ key: 'seconds', type: 'toggle', label: 'Show seconds', default: false }],
  create(ctx, options) {
    const el = ctx.ui.text()
    const tick = () => { el.textContent = new Date().toLocaleTimeString([], options.seconds ? {} : { timeStyle: 'short' }) }
    const timer = setInterval(tick, 1000)
    tick()
    return { el, update(location) {}, destroy() { clearInterval(timer) } }
  },
}
```

[`docs/reader-plugin-example.js`](https://github.com/Deulfi/bookshelf-plus/blob/main/docs/reader-plugin-example.js)
is a complete, commented example (a clock with the reading time left in the chapter) that documents
`ctx` (book, navigation, settings, UI helpers) and the `location` passed to `update()`. The built-in
elements in
[`bookshelf/static/js/reader/elements/`](https://github.com/Deulfi/bookshelf-plus/tree/main/bookshelf/static/js/reader/elements)
use the same format.
