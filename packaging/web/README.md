# Hosting GridCraft Viewer for the web

On the `office-viewer` branch the web app is GridCraft Viewer, which shows workbooks read-only
(`docs/viewer.md`).

`gridcraft-web-<version>.zip` (from the GitHub release, or `packaging/web/package.sh`) holds a
static site in `gridcraft-web-<version>/`:

| File | What it is |
|---|---|
| `index.html` | The page. It loads everything through relative URLs. |
| `gridcraft-web-<hash>.js` | wasm-bindgen glue (generated, ES module) |
| `gridcraft-web-<hash>_bg.wasm` | The app (compresses to roughly a third with gzip/Brotli) |
| `*.wasm.br`, `*.wasm.gz`, `*.js.br`, … | Precompressed copies (Brotli quality 11, gzip -9) for servers that send them as they are |
| `_headers`, `.htaccess` | Sample header rules for Netlify/Cloudflare Pages and Apache |

There is no server-side code. Upload the folder's contents anywhere that serves static files.

## Download size

`trunk build --release` builds with `[profile.web]` in the root `Cargo.toml` (`opt-level = "z"`,
fat LTO, one codegen unit, `strip`, `panic = "abort"`), runs `wasm-opt -Oz`, and builds
`gridcraft-ui-egui` without its `editor` feature and `gridcraft-engine` without its `editing` and
`macros` features. Measured on 2026-11-03 (wasm-opt 120, trunk
0.22.1):

| Build | wasm raw | wasm gzip -9 | wasm Brotli 11 | js raw / gzip / Brotli |
|---|---:|---:|---:|---:|
| `main` (release profile: opt-level 3, thin LTO, 16 codegen units) | 23.94 MB | 8.73 MB | 5.73 MB | 162 / 24 / 20 KB |
| + `[profile.web]` | 14.43 MB | 5.62 MB | 4.16 MB | 170 / 24 / 20 KB |
| + without the `editor` feature (no ribbon, title bar, keytips or formula bar) | 13.97 MB | 5.44 MB | 4.05 MB | 170 / 24 / 20 KB |
| + only the viewer's dialogs and File pages | 13.72 MB | 5.35 MB | 3.99 MB | 170 / 24 / 20 KB |
| + no macro editor, code editor or cell editor, and no macro runtime | 13.42 MB | 5.21 MB | 3.89 MB | 170 / 24 / 20 KB |
| + no editing commands in the engine (this branch) | **12.25 MB** | **4.73 MB** | **3.59 MB** | 170 / 24 / 20 KB |

After the 0.20.0 merge (measured on 2026-11-30, wasm-opt 131, trunk 0.22.1, Rust 1.100.1) the same
viewer build is 19.55 MB raw, 7.86 MB gzip and **5.99 MB Brotli** (js 187 / 26 / 21 KB). The
0.19.1 viewer measures 13.60 MB raw and 3.99 MB Brotli with the same toolchain, so the growth is
upstream's: the window now runs on the shared craft-libs UI (`craft-ui`, with resvg/usvg SVG
icons, `craft-i18n` with ICU date and collation data, print, settings and cloud panels) and
reads ODS and more PDF image codecs.

Trimmed for the viewer after the merge (same toolchain):

| Build | wasm raw | wasm gzip -9 | wasm Brotli 11 |
|---|---:|---:|---:|
| 0.20.0 merge (`1eb473fb`) | 19.55 MB | 7.86 MB | 5.99 MB |
| + one copy of egui's faces (`egui-fonts` off) and no printer controls | 16.46 MB | 6.67 MB | 5.13 MB |
| + zip without zopfli | 16.41 MB | 6.65 MB | 5.12 MB |
| + WebGL2 through glow instead of wgpu (JS 103 KB / 12 KB Brotli) | 14.69 MB | 5.96 MB | 4.61 MB |
| + English-only interface (no `all-languages`; this branch) | **13.78 MB** | **5.69 MB** | **4.39 MB** |

The printer controls pulled in most of craft-ui's widget code; a browser has no printer queues, so
they never showed. The last two are behaviour changes (no WebGPU; no interface language but English). What remains
is mostly the craft-ui runtime itself (input and focus
routing, its font stack with the Inter faces, and resvg/usvg/tiny-skia for its pointer art) and a
second and third copy of the font parsers (read-fonts/skrifa/harfrust versions craft-libs pins).

Brotli is what a browser downloads from a host that serves the `.br` copies: 3.59 MB in place of
5.73 MB (−37%). That is −49% raw and −46% gzip. No fonts are duplicated. The 1.4 MB of
embedded faces are egui's defaults and its monochrome emoji, which the UI needs for its symbols.

## Any path works

All URLs in `index.html` are relative (`public_url = "./"` in `apps/gridcraft-web/Trunk.toml`),
so the site works at a domain root (`https://example.com/`), under a prefix
(`https://example.com/tools/gridcraft/`) and from a CDN bucket. The asset names carry a content
hash, so they can be cached forever. Only `index.html` needs revalidation.

## Required server settings

- **MIME type:** serve `.wasm` as `application/wasm`. Browsers refuse to stream-compile it under
  any other type, and the app then loads slowly or not at all. Serve `.js` as `text/javascript`.
  Most hosts already do both. For nginx, check that `mime.types` has `application/wasm wasm;`.
- **Compression:** turn on gzip or Brotli for `.wasm`, `.js` and `.html`. That cuts the
  download to roughly a third. The package already holds precompressed `.br` and `.gz` copies.
  Serve them with nginx `gzip_static on;` (and `brotli_static on;` with the Brotli module), or use
  the `.htaccess` rewrite rules on Apache. Either way the server sends `Content-Encoding: br`
  or `gzip` and `Vary: Accept-Encoding`. Netlify and Cloudflare Pages compress on their own.
- **Caching:** `Cache-Control: public, max-age=31536000, immutable` on the hashed `.wasm` and
  `.js` files, and `no-cache` on `index.html`.
- **HTTPS:** the clipboard only works in a secure context, which means `https://` or
  `http://localhost`. The app itself (WebGL2) also runs over plain HTTP.
- **No special isolation headers:** GridCraft doesn't use `SharedArrayBuffer`, so it doesn't
  need `Cross-Origin-Opener-Policy` or `Cross-Origin-Embedder-Policy`. If your site already sends
  COEP `require-corp`, also send `Cross-Origin-Resource-Policy: same-origin` (or `cross-origin`
  when the files live on a CDN) on the app's files.

nginx example:

```nginx
location /gridcraft/ {
    types { application/wasm wasm; text/javascript js; text/html html; }
    gzip on;
    gzip_static on;   # sends the package's .gz copies (brotli_static on; with ngx_brotli for .br)
    gzip_types application/wasm text/javascript text/html;
    location ~* \.(wasm|js)$ { add_header Cache-Control "public, max-age=31536000, immutable"; }
    location ~* index\.html$ { add_header Cache-Control "no-cache"; }
}
```

Local test: `python3 -m http.server 8765` inside the folder, then open http://localhost:8765/.

## Opening a workbook from an address

`?url=` (or its alias `?src=`; `?url=` wins if both are given) opens a workbook when the page
starts, read-only, as if it had been picked in File › Open:

```
https://example.com/gridcraft/?url=/files/budget.xlsx
https://example.com/gridcraft/?url=https%3A%2F%2Ffiles.example.org%2Fq3.ods&name=Q3.ods
<iframe src="https://example.com/gridcraft/?src=../reports/sales.xlsx" ...>
```

- **Addresses.** Relative addresses are resolved against the viewer page; absolute ones are
  fetched as they are. Only `http:`, `https:` and `blob:` are fetched; `javascript:`, `data:`,
  `file:` and the rest are refused. Percent-encode an address that has its own `?` or `&`
  (`encodeURIComponent`), or its query becomes the viewer's.
- **Formats.** Whatever File › Open reads: `.xlsx`, `.xlsm`, `.xls`, `.xlsb`, `.ods`, `.csv`,
  `.tsv`, `.txt`, GridCraft `.json`. The engine tells xlsx, xls, xlsb and ods apart by their
  content, so an address without an extension (`/download?id=5`) works for those; a text file
  needs a `.csv`/`.tsv` name or a `text/csv` type.
- **Name.** `?name=` if given, else the `Content-Disposition` file name, else the address's last
  path segment (decoded, without its query), else `workbook.xlsx`. Only a file name is kept. A
  name without a spreadsheet extension gets one from `Content-Type` when it is a spreadsheet type.
- **Cookies** go only to the viewer's own origin (`credentials: same-origin`); a file behind
  another site's login can't be opened this way.
- **CORS.** A file on another origin can be read only if its server sends
  `Access-Control-Allow-Origin` with the viewer's origin (or `*`). The viewer makes a plain `GET`,
  so no preflight is needed. To use that server's `Content-Disposition` name, also send
  `Access-Control-Expose-Headers: Content-Disposition`. For example, in nginx on the file server:

  ```nginx
  location /files/ {
      add_header Access-Control-Allow-Origin "https://example.com" always;
      add_header Access-Control-Expose-Headers "Content-Disposition, Content-Length" always;
  }
  ```

  or in Apache (`.htaccess` next to the files, `mod_headers`):

  ```apache
  Header always set Access-Control-Allow-Origin "https://example.com"
  Header always set Access-Control-Expose-Headers "Content-Disposition, Content-Length"
  ```

  Without it the browser blocks the download and the viewer says so. Files on the viewer's own
  server need none of this.
- **While it downloads** the sheet shows *Opening <name>…*. A bad address, a network or CORS
  failure, an HTTP error (404, 403, …), an empty file, one larger than 512 MB or one GridCraft
  can't read shows a message box (*Couldn't open name: why*; for an address that isn't valid or
  can't be fetched, *Couldn't open the workbook: why*, or the `?name=` given) and is logged to the
  console; the viewer stays usable.
- `?url=` takes precedence over `?sample`, and is ignored in host mode (`?host=parent` in a
  same-origin iframe, or `data-host="page"` on the canvas): the host page sends the workbook then.

## Embedding in a page (iframe)

```html
<iframe
  src="https://example.com/gridcraft/"
  title="GridCraft spreadsheet"
  style="width: 100%; height: 720px; border: 0;"
  allow="fullscreen; clipboard-read; clipboard-write"
  allowfullscreen>
</iframe>
```

- The app fills the iframe and follows its size, so size the iframe and not the app.
- Keyboard shortcuts go to the iframe after the user clicks into it, as with any embedded app.
- **Cross-origin embeds** work. Preferences are kept in the iframe's `localStorage`. Browsers
  that partition or block third-party storage may forget them between visits, and the app
  then starts with defaults.
- **Sandboxed iframes** need at least
  `sandbox="allow-scripts allow-same-origin allow-downloads allow-popups"`. Without
  `allow-same-origin` there's no storage. Without `allow-downloads`, Save and Export (browser
  downloads) are blocked.
- Don't send `X-Frame-Options: DENY` or a `frame-ancestors` CSP that excludes the embedding page.
- **Window chrome:** `?chrome=none` on the iframe `src` leaves out the title bar and the File tab
  (whose Backstage view then never opens); `?chrome=notitlebar` or `?chrome=nofiletab` leave out just
  one. Use them when the host window already shows the file name and owns the files, so the sheet's
  own Open or Save As cannot replace what the host thinks is open. Everything stays on by default.
- **Hiding or disabling features:** `?hide=open,export,print&disable=pdf` leaves the named features
  out (*hide*) or greys them out (*disable*); their shortcuts, menu items and dialogs are off too, and
  `?hide=drop` stops dropped files from opening. Names are comma-separated and case-insensitive; a
  feature in both lists is hidden; unknown names are ignored with a warning in the browser console.
  The names are `file`, `open`, `drop`, `samples`, `export`, `pdf`, `print`, `find`, `goto`, `copy`,
  `view`, `zoom`, `options`, `theme` and `language` (`open` includes `drop`, `export` includes
  `pdf`, `options` includes `theme` and `language`; the web viewer's interface is English only,
  so it shows no language picker anyway); `docs/viewer.md` in the source says what
  each covers. There is no `spelling`: the viewer has no spelling or grammar checking. This is
  presentation, not security: a user with the page's address can drop the parameters.
- **Host page (`?host=parent`):** a same-origin parent can change the features at any time with
  `iframe.contentWindow.postMessage({ type: "gridcraft:config", hide: "open,print", disable: ["pdf"] }, location.origin)`
  (each list a comma-separated string or an array of names). A message replaces the lists the page
  started with; a list left out shows those features again.

### The parent bridge (`?host=parent`)

A page framing GridCraft in a **same-origin** iframe can add `?host=parent` to the iframe's URL
(`https://example.com/gridcraft/?host=parent`) and have GridCraft hand its files over instead of
downloading them. The two sides talk `postMessage` with plain window messages that carry a
`type`:

| Message | Direction | Fields |
|---|---|---|
| `gridcraft:ready` | app → page | `version`, `appVersion`: the app is listening; send a file now |
| `gridcraft:open` | page → app | `name`, `bytes` (an `ArrayBuffer` or `Uint8Array`): open like File › Open |
| `gridcraft:save` | app → page | `name`, `bytes` (a transferred `ArrayBuffer`): every file the app would otherwise download (Save, Save As, Export as PDF). The page stores it and reports failures itself. |
| `gridcraft:dirty` | app → page | `dirty`: unsaved changes appeared or went away |
| `gridcraft:failed` | app → page | `error`: the app couldn't start |

In host mode the app starts with an empty workbook instead of a sample, so the framing page
should guard leaving the page while changes are unsaved. In GridCraft Viewer there is no Save or
Save As and the workbook is never edited (view adjustments such as AutoFit or freezing don't
count as changes), so `gridcraft:save` only carries exports (Export as PDF, a copy as .xlsx, CSV
or HTML) and `gridcraft:dirty` stays `false`. `gridcraft:config` (above) is the viewer's own
message, heard only in this iframe mode. `&author=` names the user for the
notes and comments the app creates. Opening `?host=parent` outside an iframe gives the normal
app with downloads.

### Embedding without an iframe (page host mode)

A page that loads the GridCraft module into its own document — its own `<canvas
id="gridcraft_canvas">` inside a component, sized to a box beside the page's own header and
controls — opts in with `data-host="page"` on that canvas. The behaviour is the same as the
parent bridge, except the transport is DOM `CustomEvent`s on the canvas instead of
`postMessage`: the app dispatches `gridcraft:ready`, `gridcraft:save`, `gridcraft:dirty` and
`gridcraft:failed` on the canvas with the message fields above as the event's `detail`, and the
page dispatches `gridcraft:open` on the canvas with `detail: { name, bytes }` to open a
workbook. Events don't bubble, so two editors on one page can't hear each other; listen on the
canvas itself.

```html
<canvas id="gridcraft_canvas" data-host="page" style="width: 100%; height: 600px; border: 0;"></canvas>
```

```js
import init from "./gridcraft-web-<hash>.js"; // the wasm-bindgen glue shipped with the app

// Listen first: the app announces itself while `init` runs.
const canvas = document.getElementById("gridcraft_canvas");

canvas.addEventListener("gridcraft:ready", async () => {
  // Open a workbook of the page's own, as with File › Open.
  const bytes = await workbookBytes(); // an ArrayBuffer or Uint8Array
  canvas.dispatchEvent(new CustomEvent("gridcraft:open", {
    detail: { name: "Budget.xlsx", bytes },
  }));
});

// Every file GridCraft would otherwise download (Save, Save As, Export as PDF) arrives here.
canvas.addEventListener("gridcraft:save", (event) => {
  const { name, bytes } = event.detail; // bytes is an ArrayBuffer
  storeFile(name, bytes);
});

canvas.addEventListener("gridcraft:dirty", (event) => {
  warnBeforeLeaving(event.detail.dirty);
});
canvas.addEventListener("gridcraft:failed", (event) => {
  showError(event.detail.error);
});

await init({ module_or_path: "./gridcraft-web-<hash>_bg.wasm" });
```

As with the parent bridge, the app starts with an empty workbook instead of a sample, and
`?author=` on the page's URL names the user for new notes and comments. The `data-host` value
must be exactly `page`; anything else is ignored, and the app runs as a standalone page with
downloads.

The messages and both transports are the shared contract of [`craft-web-host`](https://github.com/storytold/craft-libs/tree/main/crates/web-host) (storytold/craft-libs#420), the same for every Craft app: its README lists every message, including `saved`, with the compatibility notes. In `gridcraft:ready`, `version` is the contract's (`"1"`) and `appVersion` is this app's release. GridCraft reads bytes, so a host sends `bytes`, not a `File`.

### Trust and limits

- **Who is trusted.** In page host mode the page and GridCraft share one document, so any script on the page can drive the app: open files in it and receive what it saves. Use this mode only for a page you control. The iframe mode (`?host=parent`) answers only the parent window, on the page's own origin.
- **Files from the host are untrusted input.** An opened file goes through the same reading as one picked with File ▸ Open or dropped on the window, with the same format limits; before it is copied into the app's memory, its size is checked against the host open limit (512 MiB) and a larger file is refused, and a name is cut to 255 characters.
- **The event and message names are the interface.** `gridcraft:ready`, `gridcraft:open`, `gridcraft:save`, `gridcraft:dirty` and `gridcraft:failed`, and the fields they carry (the same as the `?host=parent` messages), stay stable; changing one is a breaking change.

### Driving it from the page (`window.gridcraft`)

Every GridCraft web build puts `window.gridcraft` on the page, from [`craft-web-api`](https://github.com/storytold/craft-libs/tree/main/crates/web-api) (storytold/craft-libs#413), the same shape in every Craft app. `gridcraft.request(method, params)` calls any method of the control channel the desktop app serves (`docs/control-protocol.md`), and `execute(command, params)`, `commands()`, `docInspect(params)`, `uiInspect(params)` and `screenshot(params)` are shortcuts for the common ones. Each returns a Promise that resolves with the method's result and rejects with an `Error`; a call the app does not answer within 30 seconds rejects, and the app skips it if it has not started it; a call the app has already taken still finishes, so a retry after a timeout can apply a command twice.

```js
const book = await gridcraft.docInspect();               // sheets, used ranges, tables, charts, names, selection
await gridcraft.execute("view.zoom", { percent: 150 });  // a view command; one that edits is refused
const { data } = await gridcraft.screenshot();          // the canvas as PNG (base64)
```

The API is there in every mode, with or without a host. In GridCraft Viewer it is read-only like
the rest of the app: a command that edits (`cell.set`, `home.deleteRows`…) is refused with
*GridCraft Viewer only views workbooks (editing is turned off)*. Like `?url=` and `gridcraft:open`
it is a programmatic caller, so `?hide=`/`?disable=` don't limit it: they shape the interface
the user sees, and the page that embeds the viewer already controls what it calls. Opening a workbook, handing a saved or exported file to the page, the file name and the unsaved flag stay with the host messages above.

## Renderer selection

GridCraft's web build is the same egui app as the desktop one, compiled to wasm
(`apps/gridcraft-web`). It renders with WebGL2, through eframe's glow renderer: the viewer draws
flat 2D shapes, and glow leaves wgpu and its shader compiler out of the wasm (about 0.5 MB
Brotli). There is no WebGPU backend and no flag to choose one; the earlier `?webgl` flag is gone
(it is ignored).

A browser without WebGL2 gets a message in place of the app.

## Query parameters

| Parameter | Effect |
|---|---|
| `?sample=sales\|budget\|grades` | Open a built-in sample |
| `?url=ADDRESS` / `?src=ADDRESS` (`&name=NAME`) | Open the workbook at that address (*Opening a workbook from an address*) |
| `?chrome=none\|notitlebar\|nofiletab` | Leave out the title bar and/or the File tab |
| `?host=parent` (`&author=`) | Same-origin host page sends the workbook and stores saves |
| `?hide=NAMES` / `?disable=NAMES` | Leave out or grey out features (`open,export,print`…; see *Embedding in a page*) |
