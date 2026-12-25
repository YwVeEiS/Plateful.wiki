# Library and Import

## Library

The library shows all uploaded models as cards with thumbnails, search and sorting (recently used, added, name, most
printed). Tapping a model opens the print flow. "Print again" takes the settings from the last print (see
[[Printing]]).

- **Favourites:** the star on a card marks a model as a favourite.
- **Filters:** the chips above the cards show All, Favourites, Printed or Never printed.
- **Search** finds models by name and also by the material and printer of earlier prints (e.g. "PETG").

With "…" you can open the history of a model, rename it (the file extension stays) or delete it. Deleted models stay
in the history. While a job with the model is queued or printing, it can't be deleted.

### History per model

"…" → History lists every print of the model, newest first: date, printer, result (finished, failed, cancelled),
settings (quality or process profile, supports, brim, own values, edited), filaments with colour and material, time,
grams and cost, and the preview image. On a phone it opens from the bottom, on a desktop on the right.

Each print has two buttons:

- **Print with these settings** opens the print setup with the settings of that print and slices again.
- **Exactly the same again** sends the same G-code once more (see "Print again" in [[Printing]]). It only shows while
  the sliced file is still there (it is cleaned up some days after the print). The settings in the history stay.

## Opening links

In the Print step, the field below the drop zone accepts a link. You can also paste it anywhere (⌘V / Ctrl+V) or drag
it in. Plateful shows the title, image, author, license and the printable files.

| Site | How |
|---|---|
| Printables | no sign-in needed (STL, 3MF, OBJ, ZIP) |
| MakerWorld | model data without sign-in; downloading the 3MF needs the token of your own Bambu account (More → Accounts). Without a token: "Open on MakerWorld", download in the browser and drop the file |
| Thingiverse | behind Cloudflare: Plateful shows the steps (see below) |
| Snapmaker Space | title, image, author and license; downloads need a signed-in browser, so Plateful shows the steps like for Thingiverse |
| MakerOnline | title and image; downloads need sign-in and a captcha, so Plateful shows the steps |
| direct link | any internet address ending in .stl, .3mf, .obj or .zip |

Titles and descriptions come in the language Plateful runs in, where the site offers it (otherwise English).

ZIP packages: a single model continues directly. If there are several, you get a choice.

### Thingiverse step by step

Thingiverse only lets browsers download. For a Thingiverse link Plateful shows three steps:

1. Tap "Open on Thingiverse".
2. Tap "Download all files" there (single files are under "Files").
3. Hand the file to Plateful:
   - **Android app:** open the download (notification or Files app) → Share → Plateful. The print page opens by
     itself. A ZIP with several models can't be shared this way: under "Print", tap the drop zone and pick the ZIP from
     "Downloads".
   - **Browser and Mac app:** drop the file on the drop zone under "Print" or tap it and choose the file.

Addresses on your home network and on the server itself are blocked for downloads.

## Model search

A search term instead of a link opens "Search models" (Printables, sorted by best match, popular or new). MakerWorld,
Thingiverse, Snapmaker Space and MakerOnline block server requests, so buttons under "Search on other sites" open their
search in the browser.

## MakerWorld account

More → Accounts: enter the token of your Bambu account. In the Android app you can sign in directly inside the app
(not with Google); the sign-in page opens in your device's language. The token gives access to your whole Bambu account. Plateful never sends it to the browser. It
expires after a few months.

## From other apps

- **Mac app:** the buttons "Open in Bambu Studio" (MakerWorld), "PrusaSlicer" (Printables), `orcaslicer://` links and
  "Open in Snapmaker Orca" (Snapmaker Space, signed in) open Plateful. Turn this on or off in the menu **Plateful → Slicer Buttons Open Plateful**. The app must be in
  `/Applications` for this.
- **Android app:** share links and files (3MF, STL, OBJ, ZIP) from other apps to Plateful. "Open in Snapmaker Orca"
  on Snapmaker Space (desktop site in Chrome) also opens Plateful. A ZIP with several models opens
  under "Print" instead (drop zone → pick the ZIP).
- **Web app:** when installed as a PWA, Plateful is a share target for links.
