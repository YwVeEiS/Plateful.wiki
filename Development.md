# Development

## Repository layout

| Folder | Contents |
|---|---|
| `backend/` | FastAPI (Python 3.12+), SQLite, tests; `app/engine/` slicer and scene, `app/printers/` printer drivers |
| `frontend/` | Web app (Svelte 5, Vite, three.js); texts in `src/lib/locales/` (see below), pages in `src/pages/routes.js` |
| `webapp/` | nginx config and Dockerfile for the web app container |
| `apps/tauri/` | Desktop app (Tauri 2), local mode, slicing on the device |
| `apps/android/` | Android app (Java without Gradle) with Orca and Python |
| `apps/ios/` | iPhone/iPad app (Swift shell around a WKWebView, server mode) |
| `mcp/` | MCP server |
| `.github/workflows/` | Docker images for GitHub Container Registry |

Code comments are mostly in German.

## Dev setup (Mac)

```bash
cd backend && python3.13 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
```

```bash
cd backend && DATA_DIR=../.devdata \
  ORCA_BIN="/Applications/Snapmaker Orca.app/Contents/MacOS/Snapmaker_Orca" \
  ORCA_PROFILES="/Applications/Snapmaker Orca.app/Contents/Resources/profiles" \
  .venv/bin/uvicorn app.main:app --port 8321 --reload --reload-dir app
```

```bash
cd frontend && npm install && npm run dev
```

On Linux, point `ORCA_BIN` and `ORCA_PROFILES` at an extracted Snapmaker Orca AppImage (`AppRun` and
`resources/profiles`).

Careful: a dev backend with real printers in its database connects to them. Bambu printers only accept a few MQTT
connections. For testing, use a database with test printers on an unused address.

## Tests

```bash
cd backend && .venv/bin/pytest -q
```

```bash
cd frontend && npm test
```

Lint and format (CI checks both on every pull request, together with all tests and the build):

```bash
cd backend && .venv/bin/ruff check && .venv/bin/ruff format --check
```

```bash
cd frontend && npm run lint && npm run check
```

`ruff format` and `npm run format` fix the formatting. The one-off formatting commit is listed in
`.git-blame-ignore-revs`.

One test checks that `de.js` and `en.js` (with their area files) have the same keys and placeholders.

```bash
cd frontend && npm run test:layout
```

The layout test (Playwright) builds the web app, opens every page and the main sheets in phone widths (320–412 px)
with 120-character names and a mocked API, and checks that nothing makes the page wider than the screen. It uses
Playwright's Chromium (`npx playwright install chromium`) or else the installed Chrome. The rule: the page never
scrolls sideways. Show file and model names with `components/Name.svelte` (two lines at most, one-line places cut
in the middle so the ending stays, full name in the tooltip and on tap); bars that scroll on purpose (plate bar) scroll inside
themselves. It also opens the print page in two-column widths (1024–1920 px): there the window must not scroll,
the plate stays in place and only the settings column scrolls (`Page` option `fit`).

## Adding a feature

Several features can be built in parallel without touching the same files:

- **Backend structure:** imports point one way: infrastructure ← `engine/`, `printers/` ← services ←
  routers (`printing/`, `importer`, `dispatch`, `orders`, `printers/api`). Cross-calls go through `hooks.py`
  (e.g. job ended → stats, spools); `tests/test_import_layers.py` fails on cycles or app imports inside functions.
  `printing` is a package (`files`, `slices`, `device_slices`, `jobs`, `objects`, `repeat`, `lifecycle`).
- **Async handlers:** a route is `async` only if it really awaits (printer, subprocess, upload stream); file, zip and
  heavy SQLite work goes into `asyncio.to_thread`. `tests/test_event_loop.py` fails if a step blocks the loop for
  more than 100 ms.
- **Printer features** are asked for through `capabilities` (adapter + catalog, delivered with `/api/printers` and
  `/api/catalog`), not through the protocol or model id. New printer: see
  [adding-a-printer.md](https://github.com/YwVeEiS/Plateful/blob/develop/docs/adding-a-printer.md).
  In the frontend, `lib/printer.js` turns them into plain yes/no rules for the printer pages; components never check
  the protocol (only the credential fields do).
- **Print page:** `PrintSetup.svelte` only lays out the sections in `components/printsetup/`. Its state lives in the
  `PrintDraft` class (`lib/printsetup.svelte.js`), pure rules in `lib/printsetup.js` (unit-tested), sending in
  `lib/printsetup-send.js`. New options go into the draft and one section, not into the page.

- **Database changes** go into a new file `backend/app/migrations/YYYYMMDD_<feature>.sql`. On start, after the
  built-in migrations, the backend runs these files in name order, each once in its own transaction (foreign keys
  off), and records them in `schema_migrations`. Never change a file that has already shipped.
- **Texts** of a new area go into `frontend/src/lib/locales/de/<area>.js` and `en/<area>.js` (or
  `<topic>/<area>.js`, e.g. `calib/retraction.js`), named after the topic, never numbered, with the same keys in
  both languages. `de.js`/`en.js` only collect them (`import.meta.glob`) and are the language chunk; don't edit them.
  An area may add keys but never reuse one of another area (`locales.test.js` checks this).
- **Account settings** are defined once in `backend/app/settings_schema.py` (`UserSettings`: key, type, default).
  `PUT /api/me/settings` rejects unknown keys and wrong types with 422. After a change run
  `python -m app.settings_schema` (writes `frontend/src/lib/settings.schema.json`) and add the key to
  `frontend/src/lib/settings.js`; tests on both sides compare them.
- **Pages** are registered in `frontend/src/pages/routes.js` (path, component, props, role, optional entry under
  More). Each page is its own chunk: register it with `lazy(() => import('./Page.svelte'))`, never with a static
  import, or it ends up in the main bundle again. `App.svelte` and `More.svelte` read the register. Wish accounts (role `requester`) only open pages marked
  `requester: true`.
- **API routes for wish accounts** are an allow list (`REQUESTER_ALLOWED` in `backend/app/main.py`); everything else
  answers 403 `requester_forbidden`. A new router stays closed to them unless it is added there on purpose;
  `tests/test_family.py` walks all routes and fails for an unexpected open one.

## Building the apps

**Set your own app ID first.** The source uses the placeholder `com.example.plateful`.

- **Mac:** `PLATEFUL_APP_ID=io.github.yourname.plateful apps/tauri/local/build-mac.sh` (web app + backend via
  PyInstaller, about 40 MB). The result is in `apps/tauri/src-tauri/target/release/bundle/macos/Plateful.app`. Copy
  it to `/Applications`. `ORCA_BUNDLE=1` builds Orca into the app.
- **Android:** `PLATEFUL_APP_ID=io.github.yourname.plateful apps/android/build.sh --install <device>` builds
  `build/Plateful.apk` and installs it via adb (for example over Wireless Debugging). The runtime (Orca, Python) is in
  `apps/android/build/runtime` and is only rebuilt when needed (needs Docker). Both apps install
  `backend/requirements-device.txt` (the server's pins without Web Push); keep it in line with `requirements.txt`,
  a test checks this. Back up the signing key `~/.android/plateful.keystore`;
  otherwise updates only install after uninstalling. Raise `PLATEFUL_VERSION_CODE` for every release.
- **iPhone/iPad:** `PLATEFUL_APP_ID=io.github.yourname.plateful apps/ios/build.sh --sim` builds with `xcodebuild`
  (Xcode 16 or newer) and starts the app in the simulator. For a device: sign in with your Apple ID in Xcode
  (Settings → Accounts) and run `PLATEFUL_TEAM=<team ID> … apps/ios/build.sh --device`. Details in
  `apps/ios/README.md`.
- **Icons:** The motif (a nozzle laying down the top layer) is drawn in `frontend/public/icon.svg`; `docs/icon-mac.svg`
  is the macOS version with margin and shadow. `cd apps/tauri && npm run icons` creates all sizes from
  `docs/icon-full-1024.png`; the macOS `.icns` comes from `docs/icon-mac-1024.png`. The web app's PNGs (including the
  maskable one with the motif scaled into the safe zone) are in `frontend/public`. The Android app has an adaptive icon
  as vectors in `apps/android/res` (foreground, background, monochrome); keep its motif inside the 66 dp safe zone.

## Releases

1. Update the version in `apps/tauri/package.json`, `apps/tauri/src-tauri/Cargo.toml` and
   `apps/tauri/src-tauri/tauri.conf.json`.
2. Tag `vX.Y.Z` and push the tag. GitHub Actions builds `plateful-backend` and `plateful-webapp` and pushes them to
   `ghcr.io/<owner>/…` with the tags `X.Y.Z`, `X.Y` and `latest`.
3. Build the Mac app and the APK and attach them to the GitHub release.

## Internals

### Slicing

The backend calls the Snapmaker Orca CLI as a separate program. Each job gets its own working folder in
`DATA_DIR/slices/<id>/` with the profiles, the project, the command and the log. At most `SLICE_PARALLEL` jobs run at
the same time.

- **Edited scenes:** for each object, the web app sends `{src, m}` (source and 3MF transform in bed coordinates).
  `engine/scene.py` writes a 3MF from it (STL/OBJ) or replaces the build items in the project. Orca then runs without
  `--arrange`/`--orient`.
- **Painting:** `frontend/src/lib/painter.js` keeps a state per triangle and layer (color, supports, seam). Split
  triangles are stored as Orca subdivision trees (`lib/paintTree.js`). The slice job only sends what changed,
  gzip + Base64. The backend checks every tree and writes it as `paint_color` / `paint_supports` / `paint_seam` into
  the 3MF, encoded the same way as Orca. Orca drops paint in filaments it doesn't know, so
  `files3d.grow_filaments` extends the filament lists of 3MF projects.
- **Parts and height ranges** are written to `Metadata/model_settings.config` and
  `Metadata/layer_config_ranges.xml`. Orca quirks handled by Plateful:
  - a part must not reach below the bottom of the object, or Orca crashes,
  - in Bambu projects, parts must be in the order negative → modifier → part,
  - a height range always needs a layer height.
- **Mixed colors** are written as `mixed_filament_definitions`. Orca treats them as virtual filaments after the real
  ones.
- **Cutting** runs in the browser (`frontend/src/lib/cut.js`), because the Orca CLI can't cut.
- **Layer preview:** the backend converts the G-code once into a compact binary file
  (`GET /api/slices/{id}/layers.bin`, format in `backend/app/engine/layers.py`).

### Slicing on the device

1. The server prepares the job as usual (profiles, project, command), but sets the slice to `device` instead of
   starting Orca.
2. The web app fetches the package (`GET /api/slices/{id}/device-job`), hands it to the app's built-in backend
   (`POST http://127.0.0.1:<port>/api/device/slice`) and uploads the result (`POST …/device-result`).
3. The server evaluates it like its own run. If the device doesn't answer, the web app reports it (`device-fail`);
   after 15 minutes the server gives up on its own.

The device key the web app gets is SHA-256 of `plateful-device:<start key>`, so the page from the server never sees
the key for the local login.

### Local mode

The app starts the backend (`backend/local_main.py`) with a random key on 127.0.0.1 and opens
`/api/auth/local?key=…`. The first time, Plateful creates a local admin for this. The backend rejects requests with a
foreign host name (protection against DNS rebinding) and exits when the app exits.

### Printers and cameras

- Snapmaker U1: Moonraker. Upload to `gcodes/plateful/`, start with tool mapping (`MAP_TABLE`), MJPEG stream (or still image) from
  `/server/webcams/list`.
- Bambu: MQTT 8883 and FTPS 990 with TLS. Camera on port 6000 (P1/A1, JPEG stream) or RTSPS 322 (X1C, ffmpeg turns it
  into JPEG frames).
- The backend keeps at most one connection per camera and shares the frames with all viewers
  (`backend/app/cameras.py`). The relay caps the frame rate (default 8 fps, `?fps=` asks for less) and every viewer
  only gets the newest frame. Card snapshots fetch a single image and open no stream.

### API conventions

- Every writing API request needs the header `X-Plateful: 1` (protection against forms from other sites).
- Access keys are sent as `Authorization: Bearer plf_…`. These requests don't need `X-Plateful`, and only the key
  counts, never the session cookie.

## The wiki

The wiki is its own Git repository (`Plateful.wiki.git`). Pages are Markdown files; spaces in the title become `-`
in the file name. `_Sidebar.md` is the navigation.

## Performance notes

- **Web app assets** are pre-compressed: `webapp/compress-assets.mjs` writes a gzip level 9 `.gz` next to every text
  file in `dist/assets` (run by `webapp/Dockerfile`; when you copy the web app files yourself, run it after
  `npm run build`). nginx serves them with `gzip_static`; other responses are compressed on the fly (level 5).
- **3D views render on demand** (`lib/renderOnDemand.js`): `ModelView` and `LayerView` draw only after `invalidate()`.
  Editor and painter commands trigger it automatically; anything else that changes the scene must call it, or the
  picture stays as it was. Nothing is drawn while the tab is hidden.
- **Polling** goes through `lib/every.js`, which pauses while the tab is hidden and loads at once when it comes back.
  Prefer a live event over polling where one exists (`detection`, `wish`).
- **Database:** indexes on `jobs(slice_id, status)` and `jobs(finished_at)`; connections use `synchronous=NORMAL`
  in WAL mode. The layer preview is stored as `layers.bin.gz` in the slice folder and sent as is.
- **Requests:** one ASGI middleware (`main.Gate`) looks up the session once and keeps it in `request.state.user`;
  `current_user` and `get_db` reuse it. The live channel sends to all clients at once with 2 s per client and drops
  slow ones; a dropped connection ends at its next ping or heartbeat. The web app (`lib/liveconn.js`) pings every
  15 s, opens a new socket after 35 s of silence or on the browser's `online` event, and reloads printers and jobs
  after reconnecting, so a half-open socket after a Wi-Fi drop recovers by itself.
- **Klipper/U1 status** comes over the Moonraker WebSocket (`printer.objects.subscribe`); HTTP polling only takes
  over while the socket is down (retried with backoff, 5 s to 5 min). Commands to the printer stay on HTTP.
- **Uploads** are streamed straight into the target file, the SHA-256 is computed in the same pass. STL models are
  served gzipped; 3MF not (already a ZIP).
- **Slicing on the device** skips the model download when the app already has the model (same SHA-256).
- **Text parts** use a Latin subset of the font (`frontend/scripts/subset-font.mjs`); a missing character shows a
  placeholder.
