# Changelog

All notable changes to KZKT are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v3.3.1] - 2026-12-05

### Fixed

- Settings no longer closes with a crash when the keyboard opens while the model list is shown:
  the list is kept short enough to fit above the keyboard.
- High-resolution pages need far fewer requests: large bubbles are sent as many to a request as
  fit at full size, instead of two at a time (same change as Kazeru).

## [v3.3.0] - 2026-12-04

### Added

- **Smaller exports.** Export CBZ and Export PDF first ask for the page quality (CBZ: Original,
  High, Balanced, Small; PDF: Standard, Balanced, Small), a page width limit (for example 1600 px
  for phones) and whether black-and-white pages are stored in grayscale. Kazeko remembers the
  choice. Only the exported file changes, never the translated pages. A CBZ page is kept as it
  was when re-encoding would not make it smaller, and the message after an export shows the new
  size next to the old one.
- **Kazeru's own detector.** Kazeko now finds bubbles and text with the same text-segmentation
  model as Kazeru. Kazeru Fast (8 MB) comes with the app and is the default; Kazeru Accurate
  (18 MB) is an optional download in Settings > Pipeline for dense or overlapping text. Both find
  speech bubbles and text outside bubbles in one pass, and touching bubbles are split into
  separate boxes. The earlier detector stays as Kazeru Old.
- **Detect in the editor** finds bubbles and free text together with Kazeru Fast or Accurate.
- With Kazeru Fast or Accurate the original text is erased along the lettering the detector
  found, also in coloured and jagged bubbles, and text is centred in the bubble's real shape
  (tails are left out), as in Kazeru.
- The models list on Translate shows the detector in use.
- **Batch edit Size** sets a scale of each box's own size, one size in pixels for every box, or
  Auto (each box fits its own).
- Translating without LaMa asks first each time: LaMa cleans text over artwork, screentones and
  colour much better but erases more slowly; **Continue with Telea** translates at once.

### Changed

- **Smaller app.** Kazeru Old (the earlier YOLO detector) is no longer inside the app: it is a
  52 MB download in Settings > Pipeline, like Kazeru Accurate. If Kazeru Old was picked, Kazeru
  Fast runs until it is downloaded. The old detector is also no longer loaded at start when
  another one is picked.
- **Exported PDFs store JPEG pages.** Export PDF from History now keeps each page as a JPEG
  (Standard is quality 90) instead of an uncompressed copy, and every page shows at one width.
- **Kazeru Fast and Accurate box each paragraph of text.** Touching bubbles get one box each, a
  balloon holding several sentences is shared out so no sentence is translated twice, and bubbles
  the model only half saw are found on the page itself. Text outside bubbles is always
  translated with them; the Translate Free Text setting now shows, and applies, for Kazeru Old
  only.
- **Lettering.** Lines are balanced so a bubble does not end in a single short word, whole words
  are preferred over hyphenated ones, and text sizes stay close to each other across a page
  instead of one short line filling a big bubble. Text outside bubbles over busy or gray art gets
  a stronger outline.
- **Cleaning.** LaMa works at the page's own resolution, so screentones and thin lines stay
  sharp, and sees more of the page around text outside bubbles. Letters at the edge of a text
  box are erased whole.

### Fixed

- **Cancel stops at once.** Cancel now drops a request to the AI that is still running, instead
  of waiting for its whole answer, and the page being translated is not written half done.
  Pages already finished are kept.
- **Answers land in the right bubble.** An AI answer can only fill the bubbles of the request it
  belongs to; text under a bubble number that was not sent no longer ends up in another bubble.
- **Very large bubbles stay readable.** Large bubbles and dense paragraphs are sent two at a time
  and are enlarged less, so the rest of the request is no longer shrunk until it is unreadable.

## [v3.2.0] - 2026-11-29

### Added

- **Kazeko Pro.** "Supporter" is now called Pro everywhere in the app. A crown badge at the top
  right of Settings opens the Pro dialog. Free users see the code field, Activate and Get Pro
  (three short perks and the plans). Pro users see their code, end date, renew, device ID and
  remove device.
- **Buying on the website.** Get Pro and Renew open kazeko.kouzen.my.id in the browser (a message
  shows if no browser can open it). Copy the code there and paste it in the Pro dialog. Codes you
  already have keep working.
- **Models list.** Tap the Models ready chip on Translate to see the bubble detector, LaMa and a
  loaded local AI model with their file sizes. Models that load on first use are shown as such.
- **Edit pages of a translated PDF.** The PDF reader in History has an Edit button that opens
  the touch-up editor on the current page; saving rewrites the PDF with that page redrawn. PDFs
  translated before this version stay view-only: translate them again to edit their pages.
- **Updates from the new release page.** The update check looks at the Kazeko release page first
  and then at the old one. APK files are matched by version and ABI, so both file names work.

### Changed

- **New name and look.** The app is called Kazeko in the launcher and in every visible text, with
  a new icon (a cream "kz" with a mint ".ko" tag on dark) and a mint default accent. The light
  theme is the default. The picked colour drives buttons, switches and highlights while the
  surfaces stay calm. Not renamed: the package, `KZKT-` licence codes and the Download/KZKT and
  Pictures/KZKT folders.
- **Floating navigation bar.** A frosted glass bar (a tinted one on older Android) that floats
  over the content. Tabs squish under the finger, the pill slides with a little overshoot, and
  each icon has its own move: the gear turns, the clock winds back, the Translate mark flips. The
  page drifts toward the tab you picked, with a light haptic tick.
- **Motion.** Built-in components move on springs, open waits use a shape-morphing loading
  indicator, progress bars are wavy, buttons and cards bounce when pressed, and sizes change
  smoothly. Toggles, choices and the start, cancel and end of a translation give a little haptic.
- **One look for menus and fields.** Drop-down menus share one raised, rounded list with the
  picked row on a soft pill. Fields are filled and rounded, dialogs and sheets rounder, and
  corners are squircles outside the editor and reader. Headlines use bold, tightly tracked Inter.
- **History.** A filled search pill, quiet day headers, thumbnails that shimmer and then fade in,
  and folder cards that show their first two pages as a small stack.
- **Translate.** The provider and language chips open drop-down menus. The Classic prompt is merged
  into Standard (Standard with no instructions is the old Classic prompt, same text). The chip
  says Models ready or Loading models instead of YOLO.
- **Settings.** Appearance comes first. Provider, target language, text color and sound effect
  text are drop-downs. Advanced drops Min Request Delay, Pad X / Pad Y Ratio and Min Padding from
  the list (saved values stay and Reset still clears them). The Per Minute row no longer
  overlaps its switch.

### Fixed

- **History crash.** The app closed with "Key folder_... was already used" when one translation
  run crossed midnight and its folder showed under two days.

## [v3.1.0] - 2026-11-22

### Added

- **A simpler editor for phones.** Six tools along the bottom: Select, Brush, Inpaint, Text, Bubble and Picture. Each shows only its own options in the panel above it.
- **Brush on its own layer.** Paint with a colour, size and opacity, pick a colour from the page, rub out only the paint with the eraser, or clear all paint. The page under it is not touched until Save.
- **Translate area.** Text > Translate area: circle text on the page and it is read and translated into a box. Boxes the area covers are replaced by one box.
- **Translate with a note.** Retranslate a box with a short note for the AI (for example "more casual"). Recent notes are offered again.
- **Repeat last change.** Apply the last style change to another box with one tap.
- **Formatting inside a box**, with the same tags as KZRS: `<b>`, `<i>`, `<c=red>`, `<o=white>`, `<f=Bangers>` and `<s=150%>`. A format bar under the text field tags the selected words, or the word at the cursor. `**bold**` and `*italic*` still work.
- **Drawn speech bubbles.** The Bubble tool draws a Box, Rounded, Oval, Thought or Shout bubble under the text, with a fill, an outline, room around the text and a tail. It covers lettering that is hard to erase.
- **Open with KZKT.** PDF, CBZ, ZIP and EPUB files open from a file manager: a PDF in the PDF reader, the others in the manga reader.

### Changed

- New icons in the editor (the same set as KZRS). The rest of the app keeps its icons.
- On phones with less than 5 GB of RAM the editor no longer loads the models before they are needed.
- History rows for manual pages show only Translate; Erase text stays in the folder menu.
- The Erase tool is now Inpaint, with Inpaint and Restore. The Brush keeps only Paint and Eraser.
- Drawn bubbles are kept between redraws, so editing a page with many bubbles stays smooth.
- A bubble's tail is aimed by dragging the round dot at its tip, as in KZRS, instead of picking one of eight arrows.
- The Bubble panel has Delete, and a choice of text in a box or an oval (as the KZRS text shape).
- Editor panels work like PixelLab: a row of actions on top (it scrolls sideways when it does not fit) and the options under it, which never grow taller than a set height and scroll when they are longer.
- The Add image tiles are lighter and stay one line each (Gallery, Files, Original, Edited), so they keep one height with large system fonts.
- Manual takes several images at once, from Gallery or Files (some phones' photo picker leaves folders out). They become one Manual folder in History, in name order, and the editor opens on the first.
- With several pages open, the editor shows "2 / 5" with arrows: the arrow saves this page and opens the next, without going back to History.
- Manual also takes a PDF, CBZ, ZIP or EPUB from Files: its pages become the Manual folder, named after the book. The free daily limit counts pages, and only the pages used are rendered from a PDF. Files that are not pictures are skipped.
- Fonts import from ZIP bundles (fonts in any folder, and ZIPs inside them) and WOFF files, as in KZRS. A font imported twice is skipped.
- Inpaint > Restore has Whole page: the original page comes back and its text boxes are removed, in one step that undo reverses.

### Fixed

- Dragging out a new text box sometimes made no box.
- Moving to the next page with the arrows now saves a page left empty (every box deleted, or the whole page restored).

## [v3.0.5] - 2026-11-18

### Added

- **Buy the Supporter Pass in the app.** Support Developer > Pay with QRIS: pick a plan, enter your email, and scan (or Save QR and pick it in your e-wallet). Once paid, the code activates itself; no receipt to send. The 0.7% QRIS fee is added. An open order survives closing the app.
- **A clearer Supporter screen.** It lists what Supporter adds, shows the plans with their price per month, and when active shows the code, the end date and the days left.
- **Renew in the app.** Supporter > Renew this code (or tick Renew when a code has ended): the code stays the same and its end date moves on.
- The old QRIS picture, Facebook and the Discord #license receipt step are gone; Discord is the community and the place to ask for help.
- **Erase text**: an erase-only run for typesetters. It finds the lettering on a page (speech bubbles, plus free text when that setting is on) and cleans it with LaMa or the light inpainter, with no AI provider and no translation. The editor opens with empty boxes on the bubbles, ready to fill in. History has Erase text on all pages; pages already typeset or with pasted pictures are left alone.
- **Page actions in the editor**: Detect bubbles, OCR free text, Erase text and Translate page. Translate page asks whether to translate the whole page from scratch or only the boxes found, and whether to erase the original text. Each action is undone with one undo.
- **Undo after reopening**: the editor keeps the undo and redo steps of a page after Save, so they still work when the page is opened again (up to 8 page pictures per page).
- **Comic fonts**: Comic Neue, Patrick Hand SC, Bangers, Luckiest Guy and Permanent Marker.

### Changed

- **Supporter codes**: the Supporter Pass now comes as a code (`KZKT-XXXX-XXXX-XXXX`) that you enter in Settings → Support Developer; no need to send your Device ID. The licence renews itself when you are online and keeps working 30 days without internet. Moving to a new phone: press Remove this device on the old one, or remove the old phone from the list when you activate on the new one. Keys from before still work; earlier buyers get a code by message.
- **Supporter plans**: 3 months (Rp7.500), 1 year (Rp15.000) or 3 years (Rp40.000). The Supporter dialog shows the plan's end date and reminds you 14 days before it ends.
- **Pages in number order.** Numbered pages from a folder, a ZIP/CBZ or several picked files are translated as 1, 2, 3 ... 10, 11 instead of 1, 10, 11, 2.
- **A clearer, calmer translation log.** Each group says which pages it covers ("Pages 1-6/43"), each request names its pages and ends with how many came back and how long it took, and every page line carries its page number instead of a long file name. Pages detected or cleaned in parallel are logged in page order, and lines no longer arrive shuffled. Texts the AI skips are a plain note ("3 left as is (page 6)"), not a red warning.
- **Editor progress per bubble.** Translate this bubble and Erase under the box show what they are doing in the top bar ("Reading the text...", "Translating with Google Gemini...", "Erasing the original text..."), and the erase button shows a spinner.
- **Progress with time left.** While translating, a card says what is happening and on which pages ("Translating pages 7-12", "Cleaning and lettering pages 1-6", "Waiting for the AI's limit"), how many pages are done and to go, roughly how long is left (as in KZRS) and how long it has run. The counter shows the pages actually done.
- **View in App starts at page 1.** The reader opened from the result card begins at the first page instead of the latest one translated.
- **Page numbers in History folders.** Inside a folder each page is titled "Page 12" (its place in the run, the same number as in the log), with the file name shortened in the middle below it so a long manga name no longer hides which page it is.
- **Bubble detection about three times faster.** The detector ran three times on every page for its three confidence stages; it now runs once and the result is filtered three ways. Same bubbles found.
- **Half the download for the detector.** Its weights are stored at half precision (52 MB instead of 104 MB); the bubbles found are the same.
- **Captions are translated.** Narration boxes such as "Meanwhile..." are no longer mistaken for credits and skipped.
- **Rate limits:** the wait Gemini asks for (`retryDelay`) is honoured.
- **Fewer requests for credit lines.** With Local OCR, a text the model leaves out twice (usually a copyright or scanlation credit) is kept as SKIP instead of being sent again as a picture, which cost up to four extra requests per line.
- **Model downloads continue where they stopped.** LaMa and on-device AI models keep the part already downloaded when the connection drops or the app is closed; tapping Download again fetches only the rest.
- **Welcome tour on first launch.** Shown once to new users (not to those who already set a key), shorter and in one fixed size: what KZKT does, connect an AI (provider picker with Google Gemini first, key, model, test, link to Google AI Studio's API keys page), picking pages, reading and touching up. Still available from Settings.
- **Faster, steadier OCR mode.** Text outside bubbles is read once (the text found while detecting it is reused); a deliberate "SKIP" from the AI is accepted instead of asking vision again (one request less per page); Auto runs the Japanese, Korean and Chinese models only (each also reads Latin); starred labels such as *BONK* are not merged into nearby dialogue; repeated regions from several models are kept once.
- **A run started while the app is in the background no longer fails** (Android 12+ refused the foreground notification); it continues as background work.
- **Learned names skip dialogue**: whole lines the AI listed as "names" are no longer learned or sent to the prompt.
- **Better on-device OCR.** Bubble and box crops are prepared before ML Kit reads them (white margin, small crops enlarged, light text on dark panels inverted), so lettering like "AH!" on black or "CRASH!" at a crop edge is read correctly. Erasing free text now also removes the outline around the letters. With SFX translation off, the OCR prompt skips pure sound effects, like the vision prompt.
- **Read bubbles: Auto / Vision / Local OCR** (Settings, Pipeline & Quality, replaces On-Device Local OCR). Auto checks once whether the chosen model can read images (a tiny picture of a digit) and uses vision when it can, on-device OCR when it cannot; a model that refuses an image during a run is switched to OCR for the next pages. Test API also says whether the model reads images. In the editor, a text-only model gets no pictures: boxes OCR cannot read are named so you can type their text.
- **Free tier per day**: Free now translates 5 pages a day and opens 3 manual pages a day (local day), instead of 3 pages per run. Archives, PDFs and folders are cut to the pages left today. Failed pages are not counted. The Translate screen and Settings show what is left.
- **Manual moved to the Translate screen**: a Manual button under Pick File and Pick Folder opens one image straight in the editor, without translating. The add-image button in History is gone.
- **Colored box outlines**: boxes in the editor are outlined in different colors, so neighboring boxes are easier to tell apart.

## [v3.0.0] - 2026-11-11

### Added

- **Per Minute limit** (Settings → Tweak → Per Minute): caps how many requests KZKT sends in a minute. It is on by default for Google Gemini (12 a minute, under its free plan's limit of about 15) and off for other providers. When KZKT reaches the cap it waits and says so in the log, and a dialog explains why, once, with a button to turn the limit off. A provider's "too many requests" answer now waits a full minute when the limit is on.
- **Requests at once**: up to 3 translation requests go to the AI at the same time (Settings → Tweak → Requests At Once, 1 to 8; the on-device model stays at 1). Requests still start at least the Min Request Delay apart.
- **Learn character names**: the AI reports the names, places and terms it meets; names seen in 2 translation runs are used like glossary terms in the next ones, so they are spelled the same way every chapter. The Glossary lists them with Keep (make it a rule) and Forget. Turn it off in Settings → Pipeline & Quality → Learn Character Names.
- **Light model**: an optional cheaper model of the same provider for small bubbles and short lines (Settings → provider card → Light model). The main model takes anything it misses. Saves cost, not time.
- **Test connection in the welcome guide**: the API key step has the key field (plus Base URL and Model for a Custom server) and a connection test.
- **Style presets in the editor**: a new Style tab with Dialogue, Shout, Thought, Narration and SFX, plus your own presets (Save current).
- **Line and letter spacing** sliders in the editor's Size tab.
- **Inline bold and italic**: wrap words in `**bold**`, `*italic*` or `***both***` in a bubble's text.
- **Multi-select, copy and paste**: long-press bubbles to select several, then style, copy or delete them together; paste copied bubbles on the same or another page.

### Changed

- **Faster batches**: the next group of pages is detected while the current one waits for the AI, and translated pages are cleaned and lettered two at a time.
- **Supporter Pass via Discord**: the Supporter dialog sends you to the Discord #license channel (receipt + Device ID) instead of Facebook.

## [v2.3.7] - 2026-11-05

### Changed

- **Free tier batch limit raised from 1 to 3 pages**: the queue, the file picker, manual image import and the batch-limit dialog now allow up to 3 pages at a time. ZIP/CBZ archives, PDFs and folders import their first 3 pages instead of only the first. Supporter still unlocks unlimited batches.

## [v2.3.6] - 2026-11-02

### Fixed

- **Editor Image Layer Drag & Resize (Free Tier)**: Fixed an issue where pasted image layers in the touch-up editor could not be dragged or resized via corner handles without an active Supporter license, causing touch gestures to pan the entire canvas instead.

## [v2.3.5] - 2026-11-01

### Added

- **Inpaint Box Area (1-Tap)**: Directly erase original text or sound effects underneath any selected speech bubble or free-form box in the touch-up editor using the inpaint magic wand tool.
- **Text Overflow Warning**: Real-time warning badge in the editor when manual font scaling or lengthy text exceeds the bubble boundaries.
- **QRIS Payment Dialog**: Tap "Pay with QRIS" in the Supporter dialog to display the QRIS merchant code for instant mobile banking / e-wallet payment.
- **Comic Font Presets**: Added Casual and Cursive system fonts to the editor font selector.

### Changed

- **Free Tier Full-Feature Showcase**: All features (LaMa AI inpainting, Smart Image Upscaler, SFX translation, free text translation, manual image editing, and editor layer tools) are now available in the Free tier, with queue processing limited to 1 page at a time. Importing ZIP/CBZ archives, PDFs, or folders on the Free tier imports the first page only. Supporter tier unlocks unlimited batch translation.
- **Supporter Pass Rebranding & Pricing**: Rebranded the frontend license interface to Supporter Pass with a simple Rp15.000 / year annual subscription and direct "Pay with QRIS" checkout.
- **PRO License Verification**: Background license validation verified directly at engine execution boundaries.
- **Accurate Inpainting Speed**: In Accurate mode, LaMa runs only where text sits on textured backgrounds; flat backgrounds use the faster Telea fill.

### Fixed

- **Dark Bubbles in Accurate Mode**: Light or dark background thresholds are now evaluated strictly inside the bubble bounds, so dark bubbles with white text are cleaned thoroughly without ghosting.

## [v2.3.0] - 2026-10-29

### Fixed

- **Tall Strip Detection (Webtoon / Manhwa)**:
  - Pages taller than twice their width are now split into overlapping vertical tiles before YOLO bubble detection, so bubbles on long strips are no longer shrunk to a few pixels and missed.
- **Reader Sharpness and Layout**:
  - Reader decoding now scales by page width instead of the longest edge, so tall strips stay sharp in Webtoon mode.
  - Tall strips in page mode are shown full width and scroll vertically instead of shrinking to an unreadable sliver.
  - Webtoon mode reserves each page's real height from the image header, preventing the list from jumping while pages load, and leaves room below the last page for the floating bottom bar.
- **Tall Strip Filters and OCR**:
  - Box filters that compare a bubble against the page size (too flat, too thin, SFX area) now measure against one tile on tall strips, so bubbles are no longer discarded as "flat" next to a 12000 px page.
  - Free text detection (ML Kit) now runs tile by tile on tall strips instead of downscaling the whole strip until text is unreadable.
- **Colored Bubble Erasing**: Colored or textured speech bubbles whose background matches neither the light nor the dark fixed thresholds now use an Otsu split between text and background, so their original text is erased instead of being left under the translation.
- **AI Inpainting (Accurate Mode)**: With a margin crop, the bubble interior is now chosen among background regions that do not touch the crop edge, so the white page outside a bubble can no longer be mistaken for the interior and leave the original text unerased.
- **Missing Bubbles After Retry**: Speech bubbles the model still left out after the smaller-chunk retry are now sent one per request (up to 10), so a dropped bubble is translated instead of being left in the original language.
- **Translation Memory Integrity**: Answers are only written to the translation memory when the model returned an entry for every bubble in the request, so a confused mosaic can no longer store a wrong translation that repeats on every re-run.
- **Complete JSON Answers**: Translation prompts now state that every ID must appear in the answer and that SKIP replaces omission for decoration, labels, and non-dialogue.
- **Stability**: Removed non-null assertions in the result renderer so an unmatched bubble ID is skipped instead of crashing.
- **Editor Page Stays Put**: Opening the bubble, picture or brush panel no longer resizes the page, so it no longer looks like it zooms in and out. The panel now floats over the bottom of the page, and when it would hide the selected bubble or picture the page slides up just enough to keep it visible. A handle on the panel folds it down to its first row.
- **Prompt Name**: Translate and Settings now use the same name for the active prompt. Classic is shown as "Classic"; Settings no longer shows a genre ("Standard") while Classic is active.
- **Page Count Wording**: The history detail list says "1 page" for a single page instead of "1 pages".
- **Hidden Text Is Not Selectable**: With Hide text on, bubbles are no longer selected or moved by tapping their area, and the bubble panel closes when the text is hidden.
- **Image Crop Handles**: Resizing the crop frame now follows the finger exactly. With a ratio preset (1:1, 16:9, ...) the frame no longer drifts from the finger after hitting an edge, a small frame can be enlarged again because the nearest corner is the one that moves, and the frame can no longer shrink below 48 dp on screen where the corners used to pile up.

### Added

- **Manual Image Editing (PRO)**: The + button in History adds one or more images (up to 50) and opens the first one in the editor straight away, without translating. Manual pages are kept in Download/KZKT/manual and are marked "Manual edit" in History. Use Add Box to type text and the inpaint brush to erase it. Translate can be run from the entry later, which replaces the manual entry with the translated result; manual edits are not carried into that translation.
- **Multiple Fonts**: Import several .ttf, .otf or .ttc fonts at once (up to 20 MB each). The Fonts dialog in Settings previews each font in itself, marks the one used for translated pages, and deletes fonts. Files that are too large or not valid fonts are skipped with a message, and duplicate names are kept side by side.
- **Fonts in the Editor**: Choose a font per bubble from the built-in fonts (Default, Manga Temple, Kosugi Maru, Serif, Sans-Serif, Monospace) or any imported font, each previewed in its own typeface, and import more fonts without leaving the editor. Batch Edit can apply one font to every bubble. A bubble whose font was deleted falls back to the default font.
- **Add Image in the Editor (PRO)**: Paste a picture from the gallery or a piece of the page itself onto a page. Pictures keep their original source, so they can be moved, resized, rotated, faded, re-cropped, and reordered relative to the text even after the page is saved and reopened from History. Pictures carry over when a page is translated again, and stay visible and deletable if PRO expires.
- **Verbose Logs Diagnostics**: With Verbose Logs on, every translated ID is logged with its type and result, and the mosaic image sent to the vision provider is saved to `Download/KZKT/debug` so wrong or swapped translations can be traced to the exact crop and label.

### Changed

- **Non-Dialogue Text**: Translation prompts now tell the model to answer SKIP only for copyright notices, credits, watermarks, signatures, page numbers, and small character name tags in any language, and never for speech or thought bubbles. Free text regions that exactly match a Glossary term, or that contain only symbols, are left untouched.
- Reader bottom bar actions now show a caption, and reader top bar descriptions reflect the current state.
- Editor: bubble text field grows up to 5 lines, color chips are labeled "Text" and "Outline", and the smallest PRO badges are enlarged.
- Editor tool dock: Select, Box, Lasso, Image and Retouch now carry captions, the active tool is highlighted, and Save is a labeled button. The duplicate close button at the bottom is gone (use the X at the top). Switching tools gives a light haptic tick, and Select returns to bubble editing from any mode.
- The "LaMa Manga AI Active" line is removed. The Inpaint tool only shows a short note with a Download button when the 196 MB AI model is missing; the result toast still reports which engine ran.
- Add Image source picker: the plain pop-up menu is replaced by a panel in the same style as the other editor panels, with three tiles (Gallery, Original page, Current page). The mode hints in the top bar are shorter so they no longer get cut off.
- Editor overflow menu: restyled to match the editor panels (rounded surface, same elevation). Hide text and Show original text are switches that show their state, and Batch edit sits below a divider.
- Editor top bar: Undo, Redo and a clearer Compare-with-original button stay in view; Hide text, OCR text and Batch edit moved into a menu that shows a dot while a view option is on. The subtitle explains the active mode.
- Editor bubble panel: the controls are grouped into Font, Color and Size tabs. Fonts are cards drawn in their own typeface (built-in and imported, with an Import card at the end), text and outline colors are swatches with an eyedropper, outline width is one 5-step control, and alignment is three buttons instead of a cycling icon. "BG: Keep/Inpaint" is now a clear "Inpaint BG" switch.
- Editor brush and picture panels follow the same style: labeled brush tools (Brush, Eraser, Pick, Restore, Inpaint, Snap) with PRO tags, color swatches, aligned sliders with a reset chip, and a two-choice control for placing a picture below or above the text. Every panel folds down from its handle.
- Editor page overlay: bubble boxes no longer use a rainbow of colors. The selected bubble or picture gets a thick accent outline with large handles, other bubbles are thin white lines (dimmed while one is selected), and free text such as name tags is dashed amber, each with a dark underlay so it stays readable on any artwork.
- Translation Style sheet: removed the internal prompt version from the "Classic" label, simplified the custom instructions hint, and clearing the translation cache now asks for confirmation.

## [v2.2.1] - 2026-10-22

### Fixed

- **Multi-Page Batch Translation Stability**:
  - Replaced page-prefixed bubble IDs (`1_1`, `2_3`) with sequential numeric IDs across the batch queue to prevent vision models from dropping or rewriting page prefixes.
  - Added bare-ID fallback resolution in `BatchTranslationPlanner` to guarantee dialogue matches even if a provider alters prefix formatting.
  - Constrained vision chunk size in batch mode to preserve high-resolution text legibility for lengthy speech bubbles.
- **Coverage Retry & Cache Integrity for Skipped Bubbles**:
  - `hasTranslation` now verifies that translation values are non-empty and not `"SKIP"`, allowing skipped bubbles to enter smaller chunk retries instead of being silently abandoned.
  - Excluded `"SKIP"` entries from being saved into the local translation memory cache to prevent persistent bubble skips on re-translation.
- **Inpainting Overlap & Border Protection**:
  - Masked copy-back in `ImageInpainting`: inpainting results are now pasted back strictly using `textMask`, preventing expanded margins of adjacent or merged speech bubbles from overwriting each other's cleaned text.
  - Removed aggressive `isTooWide` and `isTooThin` bounding box filters during canvas rendering so translated wide dialogue and narration boxes are properly drawn.
- **Mosaic Label Spacing**:
  - Made the mosaic left margin dynamic based on the widest label ID, preventing multi-digit or free-text labels (`ft10`, `ft11`) from overlapping crop artwork.

## [v2.2.0] - 2026-10-19

### Added

- **AI Inpainting Engine (Accurate Mode)**:
  - Added on-device deep learning inpainting engine specialized for manga and comics to seamlessly reconstruct screentones, line art, and complex background textures.
  - Hybrid inpainting routing: instant processing for solid dialogue bubbles and neural inpainting for text over artwork and freeform regions.
  - Integrated on-demand model downloader in Settings with real-time progress tracking and storage management.
- **Touch-up Editor Enhancements**:
  - Added Hide Text mode (`Subtitles` toggle) in the top bar to view pristine inpainting canvas without text or bounding box obstructions.
  - Added exit confirmation dialog on close/cancel/back to prevent accidental loss of edits or brush strokes.
  - Added Magic Inpaint Brush: cleanly erase text, sound effects, and unwanted artifacts with a single finger swipe.
  - Added History / Restore Brush: selectively paint back original artwork areas without losing edits.
  - Added Smart Contour Snap: automatically locks manual brush and eraser strokes within speech bubble borders.
  - Added Lasso Tool: easily select and box non-rectangular dialogue and sound effect regions.
  - Added Text Tilt: rotate dialogue text (-45° to +45°) to naturally fit slanted action bubbles.
  - Added Color Palette & Eyedropper: customize text fill and outline stroke colors with quick swatches or sample colors directly from the page.
  - Added Absolute Pixel Font Sizing: precise pixel slider (4px-100px) with one-tap Auto-fit reset.
  - Added background preservation option for per-bubble Auto-Translate (`Keep` by default to keep artwork intact, switchable to `Erase`).
- **Free Tier Enhancements**:
  - Unlocked Single-Page Re-translation in Reader for all Free tier users.
  - Increased Free tier batch translation limit from 8 to 10 pages per queue.
- **New Built-in Manga Font**:
  - Updated default comic font to Manga Temple for cleaner dialogue lettering.
- **Dialogue Context Memory (Cross-Page Continuity)**:
  - Carries rolling recent dialogue context across sequential pages and chunks during translation.
  - Maintains consistent character names, pronouns, gender identity, and tone throughout chapter batches.
  - Automatically seeds preceding page context when re-translating individual pages in the Reader.

### Changed

- **Settings Screen Restructuring & Simplification**:
  - Consolidated Pipeline & Quality settings into clean unified card groups with consistent leading icons and concise descriptions.
  - Replaced toggle switches with inline option chips for Bubble Inpaint (`Keep` / `Erase`).
  - Integrated OCR Script and Inpainting Engine / Bubble Inpaint into expandable accordion dropdowns under parent items.
  - Moved Text Inpainting controls into Text & Rendering.
  - Relocated KZKT License status card below Appearance to give immediate focus to translation settings.
  - Renamed editor header from "Touch-up Editor" to "Editor" for clean top bar ergonomics.

### Fixed

- Resolved issue where repeated edits failed to update files in `Download/KZKT` by adding Scoped Storage ContentResolver writing and automatic MediaScanner synchronization.
- Fixed inpaint brush bleeding into surrounding artwork by strictly scoping patches with alpha mask clamping (`blendInpaintedPatch`).
- Fixed inpaint brush inadvertently erasing prior restore brush strokes by auto-baking active strokes into the base canvas.
- Fixed free text losing thick outlines when opening in the Touch-up Editor.
- Fixed text font size unexpectedly collapsing to 8px by removing redundant down-scaling and adjusting bubble padding thresholds.
- Resolved canvas loading delay and temporary text overlap when opening the Editor.
- Fixed pan and zoom gestures inadvertently interrupting active retouching tools.
- General stability improvements, memory optimizations, and security hardening.

## [v2.1.1] - 2026-09-22

### Changed

- **KZKT Pro Annual Licensing & Pricing Update**:
  - Updated license model from lifetime to annual subscription (`Rp20.000 / $3.00 / year`).
  - Added cryptographic offline expiration date verification (`expiresAt`) in `LicenseManager` for `pro_annual` and `pro_yearly` license tiers.
  - Retained full backward compatibility for existing permanent `pro_lifetime` licenses.
  - Updated in-app price badges, descriptions, and feature dialogs across `LicenseDialog` and `SettingsSections`.
  - Updated license generation tools (`license-generator.html`, `index.html`, and `license_generator.py`) to issue 1-year annual licenses by default with ready-to-send reply templates.

### Fixed

- General bug fixes and stability improvements.

## [v2.1.0] - 2026-09-20

### Added

- **Single-Page Re-translation in Reader / Gallery (Pro)**:
  - Added "Re-translate Page" action button in the fullscreen Manga Reader bottom bar.
  - Allows re-scanning and re-translating individual pages without re-running the entire queue or touching other translated pages.
  - Configurable options dialog with toggles for Free Text (outside speech bubbles) and Sound Effects (SFX), plus a direct shortcut to the Touch-up Editor.
  - Background execution with a non-intrusive progress modal and instant live page reload upon completion.
- **Per-Bubble Auto-Translation in Touch-up Editor (Pro)**:
  - Added dedicated Auto-Translate button in `BubbleEditCard` for existing bubbles or newly drawn boxes (`Add Box`).
  - Automatically crops the box area from the original page, extracts text with Google ML Kit OCR (with vision model fallback), inpaints the underlying artwork, and translates via the active LLM provider.
  - Integrated into the editor undo/redo history for seamless adjustments.
- **Optional Outline Thickness for Free Text & Touch-up Editor**:
  - Added "Thick free-text outline" toggle in Settings -> Text & Rendering, automatically applying a protective 3.2x outline to text outside speech bubbles to cover noisy background art.
  - Added per-bubble outline thickness control (`None`, `Normal`, `Medium`, `Thick`, `Heavy`) in the Touch-up Editor bottom panel.
  - Enabled horizontal scrolling on the Touch-up Editor typography toolbar for comfortable one-handed mobile ergonomics.

### Changed

- **Pro Feature Gating & Visual Indicators**:
  - Re-translate Page and Touch-up Bubble Auto-Translation are gated to KZKT Pro with clear visual PRO badges.
  - Updated Pro feature dialog descriptions to reflect newly added capabilities.

## [v2.0.0] - 2026-09-12

### Added

- **KZKT Pro Offline Licensing System**:
  - RSA-2048 cryptographic offline digital license verification via `LicenseManager`.
  - Device-bound license keys (`KZKT-XXXX-XXXX`) protecting Pro features permanently without requiring network access.
  - License management dialog (`LicenseDialog`) in Settings with one-tap copy of Device ID and direct Facebook DM integration (@yannkiniku) to order lifetime Pro keys.
  - Free Tier limits: Maximum 8 pages per batch translation queue with `BatchLimitDialog` fallback to translate the first 8 pages or upgrade to Pro.
  - Pro features: Unlimited batch translation queues, Smart Image Upscaler, Sound Effects (SFX) translation, Free-text translation, and manual inpainting brush retouching tools.
- **Manual Canvas Inpainting & Touch-up Brush**:
  - Added freeform brush tool (`BrushStroke`, `BrushControlCard`) to the interactive bubble editor for manual inpainting, artifact erasing, and background reconstruction.
  - Full undo/redo history for brush strokes with configurable radius and mode.
- **Standalone Offline License Generator**:
  - Added single-file HTML/WebCrypto generator (`tools/license-generator.html`) with instant RSA key signing, verification, and Facebook DM reply formatting.
  - Added local development launcher script (`tools/serve.py`) for desktop and mobile browser access over LAN.

### Changed

- **Pro Settings Auto-Sanitization & Downgrade Safety**:
  - `SettingsRepository` and `KzktApplication` automatically sanitize and disable Pro-only settings (Upscaler, SFX, Free-text) on app launch and license revocation if the device is not activated with a valid Pro license.
- **Pricing & Tier Badges**:
  - Displayed lifetime Pro license price (`Rp10.000 / $0.75`) in the Free tier activation card, batch limit dialog, and Settings menu.

### Fixed

- **Batch & Single Translation State Flush**:
  - Fixed issue where "Retry Failed" action button incorrectly appeared after successful single-page translation by snapshotting `pendingStatus` during queue flushes in `MainViewModel`.
  - Fixed global `failedCount` filtering in `MainScreen` and `TranslateActionButtons` to strictly count failed pages within currently selected files.

## [v1.39.2] - 2026-09-09

### Fixed

- **Batch Bubble Drops & Partial Translations**:
  - Batch translation with 6+ pages now retries OCR vision fallbacks via `translateChunkWithCoverageRetry` (split `(n+1)/2` retry), ensuring bubbles missed by the first vision call are retried in smaller mosaics instead of being silently dropped.
  - Introduced proportional mosaic height (`max(6000, 6000*chunkSize/20)` up to 9000px for 30-bubble chunks) in `ChunkTranslator` to avoid over-shrinking large batch mosaics that made text unreadable for vision LLMs.
- **Mixed Language Output (ID/EN) — Language Enforcement**:
  - Added `LANGUAGE RULE (CRITICAL)` in `Constants.buildPrompt` and rule `0` in `buildOcrPrompt` forcing 100% output in `targetLanguage` even when input already contains English.
  - Updated `ChunkTranslator.repairJsonOutput` to keep repaired JSON in `targetLanguage` instead of falling back to English.
- **Inpainting Cleanup & Edge Text Preservation**:
  - Made `isLight` detection adaptive (`mean>128 && whiteRatio>0.35`) to correctly handle gray/cream bubbles with screentone.
  - Narrowed fallback interior inset from 10% to 3% and relaxed `isBorderOrOuterArt` thresholds (`0.35->0.50, 0.04->0.07`) so large dialogue/shout bubbles are no longer excluded as border art.
  - `ImageInpainting.inpaintTranslated` now returns `Set<inpaintedIds>` and `ResultRenderer` draws a solid `bgColor` fallback patch when inpainting fails, preventing double-text/ghost strokes. Applied to both `BatchPageTranslator` and `SinglePageTranslator`.

## [v1.39.1] - 2026-09-08

### Added

- **Classic v1.38.1 Prompt Switch**:
  - Added dedicated toggle in `CustomPromptSheet` and `QuickConfigRow` allowing users to switch between the clean, battle-tested Classic v1.38.1 prompt and custom genre directives.
  - Classic mode is enabled by default to ensure natural, consistent manga dialogue flow without unwanted genre alterations.
  - Added quick "Bersihkan Cache" button in `CustomPromptSheet` for instant translation memory reset.

### Fixed

- **Translation Memory Prompt-Aware Caching (Prompt Stagnation)**:
  - Integrated prompt configuration hash (`promptSignature`) into `TranslationCacheRepository` keys (`${hash}_${lang}_${provider}_${model}_${sig}`).
  - Resolves issue where modified prompt directives or genre switches returned stale cached translations from previous runs without invoking the LLM.
- **Contextual Meaning Disambiguation**:
  - Added explicit disambiguation rule in `Constants.buildPrompt` and `buildOcrPrompt` directing LLMs to infer context-dependent polysemous terms correctly (e.g. "full" / "いっぱい" / "満員" in cafes, shops, or queues translates to "penuh" / "ramai", not "kenyang").

## [v1.39.0] - 2026-09-07

### Added

- **History Batch Folder Renaming**:
  - Added folder renaming support for multi-page translation batches in the History menu, accessible from both the folder card overflow menu (3 dots) and the batch drill-down header.
  - Renaming synchronizes the on-disk directory (`FileUtils.renameBatchFolderOnDisk`), updates MediaStore indexes, updates touch-up metadata, and atomically persists custom folder names in `HistoryRepository`.
  - Added Material 3 `HistoryRenameFolderDialog` with real-time illegal character validation, constant layout stability, and IME Done keyboard action.
- **Manga Genre Style Presets & Custom Prompting**:
  - Added genre-specific translation directives (`Standard`, `Comedy`, `Psychological`, `Drama`, `Action`) tailored to capture distinct dialogue tones across single-page and batch pipelines.
  - Added custom prompt instructions support allowing users to inject bespoke rules, honorific rules, or tone guidelines directly into provider prompts.
  - Added dedicated `CustomPromptSheet` bottom sheet with interactive genre cards, prompt preview dialog, and persistence via DataStore.
  - Added quick `Style: <Genre>` toggle chip on the main translation screen for rapid switching.
- **Full-Screen Touch-up Editor Overhaul**:
  - Replaced floating canvas toolbar with a unified edge-to-edge top bar (`EditorToolbar`) hosting page utilities (`Close`, `Undo`, `Redo`, `Original Peek`, `Raw OCR Toggle`, `Batch Edit`).
  - Redesigned bubble edit controls into a docked, low-profile bottom bar (`EditorBubbleControls`) maximizing canvas visible height from ~340dp to ~615dp.
  - Integrated pan/drag toggle into a floating zoom controls HUD with mutually exclusive navigation and drawing modes.
- **Bubble Text Color & Contrast Customization**:
  - Added text color dropdown selector to the bubble editor with support for custom hex colors stored in `BubbleMeta.textColor`.
  - Added automatic background color luminance detection (`ImageRegion.detectBubbleBackgroundColor`) to preserve text contrast when adjusting font scale on dark/colored speech bubbles.

### Changed

- **Latin Script Vertical Box Rendering**: restricted vertical text drawing exclusively to non-Latin scripts (Japanese/CJK), ensuring Latin translations in tall vertical bubbles render horizontally with multi-line wrapping rather than single-character vertical stacking.
- **Editor Bottom Bar Ergonomics**: adopted compact icon buttons with responsive label hiding to eliminate awkward text wrapping on smaller smartphone screens.

### Fixed

- **YOLO Model Decryption & Initialization**: restored correct XOR decryption key and resilient stream-decrypted disk caching for YOLO ONNX runtime session initialization.
- **Adjacent / Double Speech Bubble Merging**: calibrated `BoxGeometry.shouldMerge` IoU threshold to `>= 0.50` (or `>= 0.85` small-box coverage) to prevent distinct adjacent or double speech bubbles from prematurely merging into a single bounding box and skipping dialogue.
- **OCR Missed Bubble Vision Fallback**: added automatic fallback to multimodal Vision in `SinglePageTranslator` and `BatchPageTranslator` for speech bubbles where local OCR detected no text, or where LLM translation returned `SKIP` or empty, preventing dropped Japanese/English dialogue.
- **Inpainting Border Leak Prevention**: removed aggressive `interiorDilate` operation in `ImageInpainting` that breached thin speech bubble contours into manga artwork, enhanced outer edge art detection, and protected outer panel borders with inset masking on fallback paths.
- **History Rename Keyboard & Layout Jitter**: stabilized Compose `keyboardOptions` with a constant `ImeAction.Done` action and fixed 1-line supporting text height in `HistoryRenameFolderDialog`, eliminating soft keyboard flickering/restarts (`InputMethodManager.restartInput`) and layout shifts while typing.

## [v1.38.1] - 2026-09-04

### Fixed

- **Model Download Dialog Crash (Duplicate Keys)**: resolved `IllegalArgumentException: Key was already used` in Jetpack Compose `LazyColumn` when downloading LiteRT models by namespacing item keys across active downloads, installed models, and recommended presets.

## [v1.38.0] - 2026-08-26

### Added

- **On-Device LiteRT Provider (Offline AI Engine & GPU Acceleration)**:
  - Integrated Google AI Edge LiteRT-LM (`0.16.0`) runtime with native Qualcomm Adreno OpenCL GPU hardware acceleration and XNNPACK CPU fallback.
  - Catalog of 5 optimized preset models: `Gemma 4 E2B IT`, `Gemma 4 E4B IT`, `Qwen 3 1.7B`, `Qwen 3 0.6B`, and `Gemma 3 1B IT` with speed tier badges (`Ultra Fast`, `Balanced`, `High Accuracy`, `Pro Quality`) and minimum RAM indicators.
  - `ModelDownloadService` background downloader with foreground notification progress, cancellation support, Hugging Face access token support for gated repositories, and custom `.litertlm` file import via SAF.
  - **Inference Benchmark & Speed Metrics**: run sample inference tests from the Parameters tab to verify GPU shaders, compute latency, and measure generation speed in tokens per second (`tok/s`).
  - **Device Hardware & RAM Monitor**: real-time display of device model, SoC chipset, CPU core count/architecture, and available vs total RAM in settings.
  - **Smart Preset Tuning**: one-tap auto configuration of recommended temperature, top-K, max tokens, and micro-batch size tailored for the active LiteRT model.
  - **Shader Cache Maintenance**: clear compiled OpenCL GPU binaries and temporary inference buffers without removing model files.
  - **LiteRT Engine Logs Bottom Sheet**: dedicated telemetry log viewer with performance metrics, prompt preview, memory usage, and GPU-to-CPU fallback events.
- **Intelligent Hyphenation & Diamond Text Wrapping**:
  - Added dedicated `Hyphenator` engine supporting Indonesian phonotactic rules and English syllable hyphenation.
  - Implemented elliptical line-width calculation (`getEllipticalLineWidth`) to naturally shape multi-line dialogue into comic diamond/inscribed oval curves.
  - Tuned hyphenation threshold (10+ characters) to strictly reserve syllable breaking for true overflow words while keeping common dialogue words intact.
- **Conversational Scanlation Prompt & Font Aliases**:
  - Calibrated comic translation prompt in `Constants.buildOcrPrompt` for natural conversational Indonesian dialogue with smart OCR typo correction.
  - Added Wild Words font preset aliases in `TextRenderer`.

### Changed

- **Optical Vertical Centering & Baseline Typography**:
  - Measured exact font cap-height via `Paint.getTextBounds` for uppercase comic dialogue.
  - Calculated vertical baseline placement using symmetric 50/50 optical centering.
  - Dynamic line gap expansion (18%–22%) on tall bubbles to prevent tight text clumping.
  - Calibrated default font scaling (0.84x–0.88x) and bubble margins (0.72x–0.78x) for clean, non-crowded initial text rendering.
- **Clean & High-Contrast Translation Logs**:
  - Simplified log outputs by removing verbose absolute file paths in favor of clean file names (`Saved: filename.jpg`).
  - Cleaned up tree indentation characters across single-page, chunk, and worker log pipelines.
  - Added smart color-coding and highlight tags for page headers, OCR detection, inference metrics, and error states in Translation Logs.
- **Core Pipeline & UI Architecture Modularization**:
  - Extracted `BatchPageTranslator` and `SinglePageTranslator` from monolithic `TranslationPipeline`.
  - Extracted `WorkerNotificationManager` from `TranslationWorker`.
  - Modularized `InteractiveEditorDialog` into `EditorToolbar`, `EditorCanvasArea`, and `EditorBottomBar`.
  - Modularized `MangaReaderDialog` into `ReaderTopBar`, `ReaderBottomBar`, and `WebtoonScroller`.
  - Extracted UI delegate handlers (`LocalAiUiDelegate`, `ProviderUiDelegate`, `UpdateUiDelegate`) from `MainViewModel`.
  - Extracted provider instantiation and failover resolution into `WorkerProviderHelper`.

### Fixed

- **Model Download Cancellation**: resolved issue where cancelling a download did not stop the background network stream promptly and produced false error alerts.
- **Direct Public Model URLs**: updated preset endpoints for `Qwen 3 1.7B` and `Gemma 3 1B IT` to public direct download links requiring no Hugging Face authentication tokens or gated agreements.
- **Model Downloader Foreground Notification Crash**: fixed immediate force close when starting model downloads caused by invalid `<adaptive-icon>` XML resource in `setSmallIcon`, replacing it with standard monochrome system drawables.
- **LiteRT Active Model Validation**: resolved issue where switching LiteRT models failed pre-translation check with `Model not found on endpoint` due to missing provider mapping in `modelFor` and stale defaults.
- **Worker Fallback Mapping**: added missing Anthropic API key resolution in `WorkerProviderHelper` failover chain.

## [v1.37.1] - 2026-08-18

### Added

- **Multi-Image Parallel Batching**: selecting multiple images (`files.size > 1`) now runs through the batched translation pipeline in groups of up to 6 pages in parallel, combining YOLO bubble detection and making unified single-request LLM calls instead of sequential one-by-one translation, matching PDF speed (3x–5x faster).
- **Touch-up Metadata Persistence for Batch Pages**: batch and PDF translated pages now save full edit metadata (`EditMetadataRepository`), allowing the interactive bubble editor to be used on all batch results.

### Fixed

- **File Card Progress Spinner on Re-Translation**: fixed an issue where the circular loading animation on file cards stopped spinning or failed to appear when translating again or re-running batches by refining the state check (`state != "done" && state != "failed"`) and resetting `isCancelled` state properly.

## [v1.37.0] - 2026-08-18

### Added

- **First-Run Onboarding Tutorial & Guide**: interactive 4-step walkthrough modal upon first launch highlighting core features, crucial API Key configuration with one-tap shortcut to Settings, import workflows, and History touch-up editor. Can also be reopened anytime from Settings → Data & Updates → App Tutorial & Quick Guide.
- **History Multi-Select & Select All**: modernized selection mode with a dedicated checklist icon in the header, dynamic select all / deselect all action, and back-button handling to exit selection mode.
- **Interactive Quick Config Badges**: tap the Target Language (`→ [Language]`) or Provider badge on the main Translate screen to open a modal bottom sheet picker and switch preferences instantly without going to Settings.
- **Modern Stepped Progress UI**: 3-phase translation progress tracker (`Scan` → `Translate` → `Render`) with active step highlighting and continuous progress indicator.
- **Modal Bottom Sheet System Logs**: tap the System Logs button to view live logs in a slide-up modal bottom sheet with category color tags, log counter, and one-tap copy button.
- **Integrated Inter UI Font**: bundled the Inter font family (Regular, Medium, SemiBold, Bold) across all Material 3 typography tokens for a crisp, modern UI.
- **Top Jump Chips in Settings**: horizontal quick navigation bar to jump directly to any settings category.
- **Back Navigation in Glossary**: integrated top navigation bar with back arrow in the Custom Glossary screen.
- **Streaming (SSE) Responses**: all providers (OpenAI-compatible, Gemini, Anthropic) now stream responses over SSE with automatic fallback to plain requests when streaming is unsupported; a new *Streaming (SSE)* toggle in Settings disables streaming entirely, and stalled streams fall back after a 120-second deadline instead of hanging.
- **Native Anthropic Provider**: dedicated Anthropic provider using the Messages API with `x-api-key` auth, vision + text support, and `content_block_delta` SSE parsing — no longer needs the Custom-endpoint workaround.
- **Clean Render Style**: new flat render preset (solid patch, no stroke/uppercase) alongside the default manga style, selectable from the Render Style setting.
- **Multi-Script Local OCR**: OCR script options for English, Japanese, Korean, Chinese and Auto — ML Kit loads the matching recognizer, so bubble and free-text OCR works on Korean/Chinese comics too.
- **Auto-Detect & Verify Provider Models**: switching providers in Settings automatically fetches the endpoint's model list (no manual Detect needed); before a run starts, the saved model is checked against that list — an unknown model aborts fast with a clear log message instead of hanging for minutes, and is flagged under the model dropdown.
- **In-App System Error Logs**: background failures (OpenCV init, YOLO model load, corrupted history, backup/restore, PDF MediaStore, API-key encryption) are no longer silent — Settings → Advanced → **System Logs** opens a bottom-sheet viewer with copy and clear buttons. The entry only appears while *Verbose Developer Logs* is enabled.

### Changed

- **Settings & Editor Modularization**: extracted large components from `InteractiveEditorDialog` (`BubbleEditCard`, `BatchEditDialog`) and `SettingsScreen` (`SettingsSections`, `SettingsDialogs`) into focused modular files.
- **Translation Logs UI**: renamed System Logs to Translation Logs on the main translation screen and added a one-tap clear logs button.
- **Lock-Free Multi-Core OpenCV Inpainting**: parallelized bubble inpainting across all CPU cores without global mutex locks for significantly faster rendering.
- **Mask-Aware Free Text Detection**: speech bubbles detected by YOLO are masked out before ML Kit OCR scans the full page, eliminating redundant recognition work.
- **Adaptive Rate Limiting**: reduced default minimum request delay from 2.0s to 0.5s for faster multi-chunk and batch transitions while preserving exponential backoff on HTTP 429.
- **Pre-Allocated Base64 JPEG Buffer**: pre-sized compression stream buffer to minimize memory re-allocations and GC pressure during vision payload preparation.
- **Internal stability improvements**: refactored the monolithic image-processing and History UI modules into smaller focused units for easier maintenance — no behavior change.
- **Settings Screen Reorganization**: streamlined settings into 5 structured categories (*AI & Provider*, *Detection & Engine*, *Text & Rendering*, *Appearance*, *Data & Updates*) with dedicated section icons and card containers.
- **Full English Localization**: unified all UI labels, action buttons, descriptions, and empty state placeholders into standard English.
- **History Screen Visual Upgrade**: pill-shaped search bar with clear button, pill sort chips, and updated folder/item card styling.
- **Result Preview Card**: modernized result container with pill action buttons (*View in App*, *Gallery*, *Edit*, *Share*).
- **History Folder View**: translation batches now render as folder cards with drill-down, two-level selection (folder selects all pages, page-level selection inside), and search result counts; single-image runs save directly to Downloads/KZKT.
- **Numeric-Aware Sorting in History**: sorting by name now orders pages naturally (1, 2, 10) inside each batch instead of lexicographically.
- **Coverage-Checked Vision Retry**: when a vision batch still misses bubbles after translation, the failed mosaic is split in half and retried for better coverage.

### Fixed

- **OpenCV Native Use-After-Free**: resolved fatal SIGSEGV crash in `PagePreparer` caused by releasing `cropMat` before bitmap conversion.
- **Bitmap Allocation Overhead**: removed redundant OpenCV Mat allocations for dimension checks and non-inpainting renders in `TranslationPipeline`.
- **Delicate GlobalScope API**: switched `PdfReaderDialog` lifecycle disposal to structured `CoroutineScope`.
- **Exception Logging**: standardized raw `printStackTrace()` calls to structured Android log outputs.
- **History Selection Action Bar Placement**: fixed floating ZIP/PDF/Delete action bar appearing at the top of the screen overlapping header controls; positioned at the bottom with animated slide transition and adjusted list content padding.
- **Theme Mode Auto Persistence**: resolved issue where selecting `Auto` (system theme) was immediately overwritten with `dark` or `light` in DataStore.
- **Appearance Spacing & Squeezed Labels**: resolved cramped layout in Theme Mode and Accent Color settings by moving selectors into full-width card description rows.
- **Free Text Not Rendered in PDF Batches**: free-text crops in the batch path used page-prefixed ids that vision models dropped from their responses — they now use globally unique bare `ftN` ids (matching the working single-image format) with key normalization before render.
- **"Immutable bitmap passed to Canvas" Crash**: the non-inpainting batch render path crashed with this error on translated pages — the bitmap is now copied before drawing.
- **Silently Dropped OCR Batches**: when the LLM did not echo crop ids in its JSON, a batch was marked successful but pages were saved without translations — batches now detect missing ids and automatically fall back to the vision path (only for ids actually sent, so no-text bubbles no longer trigger pointless fallbacks or cancel/retry loops).
- **Vision Fallback Crash Aborted the Whole Run**: an error inside the vision fallback (mosaic build) killed the run and forced a manual retry — it is now caught and logged, and the remaining batches continue.

## [v1.36.7] - 2026-08-16

### Added

- **Per-batch output folders**: every translation run (folder, multi-select, ZIP/CBZ or PDF) now saves its translated pages into its own folder under `Downloads/KZKT`, named with the date, time and page count (e.g. `2026-08-16 14-32 (4 pages)`). Translated PDFs and ZIP/PDF exports stay in the main `Downloads/KZKT` folder.
- **Batch separators in History**: translation runs are now visually separated in the History tab with a divider and a label showing page count, finish time, and any failed pages (e.g. `4 pages · 14:32`).
- **By Time / By Name sorting in History**: sort the list by translation time or by file name, with a direction toggle — ascending flips pages within each batch so page 1 is always on top. The reader (gallery view) follows the same order.

### Changed

- **Reader opens on the tapped page**: opening a result from History or from a batch preview now starts the reader on the exact page you tapped, instead of jumping to a previously saved reading position.
- **History filters simplified**: provider, language and date-range filters were removed; the search box and the new sort controls remain.
- **History grouping is now per run**: entries are grouped by their translation run (batch ID) instead of by file-name heuristics, so pages stay together even when the source file names differ. Legacy entries fall back to the old name-based grouping.

### Fixed

- **History reader showed only "1/1"**: pages of a batch with unrelated file names no longer get split into one-page groups, so swiping and webtoon view work across the whole run.
- **Reader pages appeared in random order**: pages are now ordered by translation time (oldest = page 1) rather than by file name, and the order matches the sort chosen in History.
- **Progress UI stuck at "3/4"**: when a batch finished, the progress bar could stay at 3/4 with the Cancel button still visible — coalesced completion events are now drained, so the UI always settles on the final count and hides Cancel.

## [v1.35.0] - 2026-08-11

### Added

- **Retry failed pages from History**: failed translations are now recorded in the History tab with a "Failed" badge and a Retry button. Tapping it re-runs only that source file, and a successful retry replaces the failed entry instead of duplicating it. (The same cleanup applies to retried PDFs.)
- **Retry failed pages from the Translate tab**: after a batch finishes, a "Retry Failed (n)" button appears when any file failed and re-enqueues only the failed pages, leaving the successful ones untouched.
- **Per-file batch status**: every selected file in the Translate tab now shows a live status icon (processing / done / failed) as the batch runs.
- **Reading-position bookmark**: the reader remembers the last-read page per book (grouped chapter/folder). Reopening a book from History or from a batch result resumes where you left off instead of always starting at page 1.
- **Rendered text settings**: choose the translated bubble text color (Auto / White / Black) and a global font scale slider (80%–150%) in Settings — applied to all new translations.
- **JPEG output quality setting**: a new slider in Advanced settings (70–100) controls the compression quality of saved .jpg/.jpeg translations, trading file size against image quality.
- **Multi-select in History with ZIP/PDF export**: the History tab gains a Select mode. Pick several entries, then export them as a single ZIP or PDF (images only, ordered by page name) or delete them in bulk with one Undo action.
- **Immersive fullscreen in the reader**: a new fullscreen toggle hides the system status/navigation bars for distraction-free reading (swipe from an edge to bring them back).

### Changed

- **Real pinch-to-zoom in the reader**: pinch gestures now zoom in/out from any level, not just double-tap — the previous gesture handler only enabled zoom after a double-tap had already zoomed in.
- **More responsive panning while zoomed**: single-finger drags move the page 1.8x faster than the finger, and the pan is clamped so the page can never be pushed fully off-screen.
- **History export saves straight to Downloads/KZKT**: exporting selected pages as ZIP or PDF copies the file into the public Downloads/KZKT folder and shows a confirmation toast — no share sheet anymore (ZIP/CBZ files now get the correct `application/zip` MIME type in MediaStore).
- **Better selection-mode icons**: the History action bar now shows a proper folder-zip icon for ZIP export and an outline delete icon, matching the PDF/file icons used elsewhere.
- Failed History entries now keep their source input path so they can always be retried later.

## [v1.30.4] - 2026-08-11

### Changed

- **4x faster image saving**: translated `.jpg`/`.jpeg` pages are now encoded as JPEG at quality 92 instead of lossless PNG, cutting encode time from ~1.4 s to ~0.33 s on upscaled 2x pages and shrinking output files about 4x (16.6 MB -> 4.3 MB) — measured with a dedicated encode benchmark. `.png`/`.webp` and other extensions keep lossless PNG so the filename extension and gallery MIME type always match.
- **Lower peak memory in batch translation**: the batch pipeline no longer makes a redundant full-resolution copy of every page before rendering — pages are rendered directly from the loaded bitmap, freeing roughly 23-93 MB per page (up to ~280 MB across the 3 concurrent pages) while a batch runs.
- **Local OCR batches are ~50% larger**: the on-device OCR chunk size is raised from 6 to 12 bubbles per LLM request, halving the number of text-translation API calls for OCR mode (the request pacing from the rate limiter is unchanged).
- **No more dead 500 ms wait between OCR batches**: the extra fixed delay after every OCR batch was removed; the rate limiter already enforces the minimum request interval.

### Fixed

- **Unscaled crop bitmaps are now recycled**: the single-image translation path freed the scaled crop copy but let the original-size crop become garbage — it now recycles it immediately, matching the batch path and keeping the memory spike flat on bubble-heavy pages.
- **Potential OpenCV Mat double-release**: when outside-bubble masking is disabled, the same Mat could be released twice (corrupting its reference count). A guard now releases the mask Mat only when it is a separate object.

## [v1.30.3] - 2026-08-11

### Added

- **Instant in-app PDF reader**: translated PDFs now open in a new lazy reader that renders only the pages on screen via Android's built-in `PdfRenderer` — no more waiting for the whole document to be rasterized to disk first. Includes pinch-to-zoom (1x–4x), webtoon mode, a page counter, and sharing the PDF. Wired into both the History tab and the Translate result preview.
- **Save feedback in the touch-up editor**: the Save button now shows a "Saving…" spinner and blocks dismissal while edits are being written, then confirms with a toast — and reports failure honestly instead of silently closing.
- **Persistent theme**: dark mode, pure black, and the accent color are now saved to settings and restored on the next launch (previously they reset at every app start).

### Changed

- **Smart Image Upscaler no longer distorts pages**: PDF page rasterization now caps resolution with one uniform scale factor so the page aspect ratio is always preserved. Previously the 2048px cap was applied to width and height independently, which stretched or squished large pages — most visible when the upscaler doubled translated PDF pages.
- **Saved edits show up immediately**: the reader reloads the edited page from disk right after saving, instead of showing the stale cached image until the page was swiped away and back.
- **Touch-up editing for auto-split (landscape) pages**: bubble metadata from every split part is merged into the recombined page, so the editor works on wide images too. Intermediate bitmaps are now recycled (small memory leak fixed).
- **Local OCR falls back to the vision LLM**: when ML Kit recognizes no text in a chunk, that chunk is sent to the image-capable provider chain instead of being dropped — a page no longer fails outright just because OCR found nothing.

### Fixed

- **Reader crash on app exit during a background translation**: the ViewModel no longer recycles bitmaps the background worker may still be using — the retry cache is now owned and cleared by the worker itself.
- **Webtoon mode stuck (unable to scroll)**: tapping the toolbar no longer hijacks the drag gesture, and each page reserves its aspect-ratio space while decoding so the list scrolls smoothly.
- **History reader showing a single page**: sibling pages with pure-numbered names (`001`, `002`, …) or ` (1)` name collisions are now grouped into one reader session instead of opening one isolated page.
- **Glossary UI jank and lost terms**: glossary file I/O moved off the main thread and mutations are serialized, so rapid add/remove can no longer drop or overwrite existing terms.

## [v1.30.2] - 2026-08-09

### Added

- **Foreground-service download**: the update download now runs in a dedicated foreground service (`dataSync` type, same pattern as the translation worker), so it survives app backgrounding / swipe-from-recents and no longer aborts mid-way. Progress keeps streaming to the notification shade and the dialog reflects the live state when the app is reopened.
- **Speed + ETA in the UI**: the update dialog and notification now show the transferred amount, download speed, and estimated time remaining (e.g. `12.3 / 110 MB · 0.3 MB/s · ~5 min`), reported every 1% or every 500 ms — so slow downloads never look frozen.

### Changed

- **Resumable downloads (HTTP Range)**: partial files are stored under a stable name (`kzkt-update-<version>.apk`) and resumed from the last byte via the `Range` header (server replies `206 Partial Content`). If a transfer is interrupted, the next attempt continues where it left off instead of restarting from zero.
- **Separate download timeout**: the download client now uses a 120-second read timeout instead of the 15-second API timeout, so short network stalls no longer kill the transfer.
- **Automatic retry**: interrupted downloads retry up to 3 times with escalating backoff (2 s / 4 s), each attempt resuming from the partial file. User cancellations are respected and never retried.

## [v1.30.1] - 2026-08-09

### Fixed

- **Startup update check no longer pops up a dialog**: the launch-time auto-check now runs fully in the background and only shows the update dialog when a newer version is actually available (previously a "Checking for updates…" dialog appeared at every app launch). Manual checks from Settings keep their spinner + feedback.
- **Stuck "Checking for updates…" dialog**: when the background check found nothing new (or failed), its state was never reset and the spinner dialog stayed on screen indefinitely — it now clears silently. A dedicated concurrency guard also prevents overlapping auto/manual checks.

## [v1.30.0] - 2026-08-08

### Added

- **Update download notification**: the in-app self-update now mirrors its download progress (percent + progress bar) in the notification shade via a dedicated low-importance channel, so progress stays visible even if the app is backgrounded. No-ops cleanly when notification permission is off.

### Changed

- **Release descriptions now come from `CHANGELOG.md`**: the CI release workflow extracts this version's section from this file as the release body (instead of auto-generating notes from commit history), so every release page reads exactly like the changelog.

### Fixed

- **White update dialog**: the update popup ignored the app theme (rendered with the default light scheme) because it was composed outside `KzktTheme` — it now follows dark/light mode and dynamic Material You colors.
- **Raw markdown in release notes**: the update dialog now renders release-note markdown properly (headers, bullet lists, bold, inline code, links) via a lightweight in-app renderer instead of showing literal `##` text.

## [v1.25.1] - 2026-08-08

### Added

- **Self-Update via GitHub Releases**: `UpdateManager` checks the public `releases/latest` endpoint on app launch (toggle in Settings, ON by default) and via a "Check for Updates" button. It picks the APK matching the device ABI (arm64-v8a → armeabi-v7a → x86_64 → x86, universal fallback), downloads it with live progress, and opens the system installer through FileProvider (`REQUEST_INSTALL_PACKAGES`).
- **Auto Version Bump**: CI release workflow now takes a version input (e.g. `1.25.2`) and passes `-PversionName`/`-PversionCode` to Gradle — `versionCode` is derived automatically from the name (`1.25.2` → `12502000`), so releases no longer require editing `build.gradle.kts`.
- **Per-ABI Release APKs (ala Komikku)**: `assembleRelease` now splits output into one APK per ABI (arm64-v8a, armeabi-v7a, x86, x86_64) plus a universal APK; `-PabiFilter=<abi>` builds just one variant.
- **Multi-Job CI Matrix**: `.github/workflows/kzkt.yml` restructures the release pipeline into `prepare → build (5 parallel ABI jobs) → create release` — with the arrow flowchart on the Actions page and a Telegram notification containing clickable links.
- **AGENTS.md**: AI-agent instruction file so external AI tools follow the same build/verify/sign/send workflow as this project's maintainers.

### Changed

- **CI artifact naming**: debug APK artifact path fixed after per-ABI splits (`app-arm64-v8a-debug.apk` / `app-universal-debug.apk`).
- **GitHub Release flow**: releases are published immediately (no draft), with APK assets + `sha256sums.txt`.

### Fixed

- **WorkManager 10 KB limit crash**: importing a folder with many images threw `IllegalStateException: Data cannot occupy more than 10240 bytes when serialized` because the whole file list was passed as WorkManager input data. The list is now written to a JSON file in `cacheDir` and only its path is passed; the worker reads + deletes it, with a size-safe fallback and a stale-file sweep for orphans.
- **Telegram notification newlines**: `\n` was sent as literal text — now built with `printf` so links render on their own clickable lines.

## [v1.25.1.22] - 2026-08-07

### Added

- **Batch Edit in Touch-up Editor**: New palette-icon button opens a Batch Edit dialog — Find & Replace text across every bubble, and apply Bold / Italic / Alignment / Font Size to all bubbles at once.
- **In-Provider Model Failover**: New `ProviderFactory` builds the fallback chain — if the primary model fails or is rate-limited, alternate models of the *same* provider are tried first, then the other configured providers.
- **CBZ Export Preserves Folder Structure**: `createCbz` now writes entries relative to the deepest common parent directory, keeping chapter/folder layout intact inside the archive.
- **Share Multiple Images**: `ACTION_SEND_MULTIPLE` intent-filter + `ClipData` fallback in `MainActivity`, so the app accepts multi-image shares from galleries/file managers.
- **"Test API Key & Connection" Button**: Settings health-check that sends one tiny request through the selected provider and reports latency/error inline — validates what you are *typing*, not the debounced saved value.
- **Pick Folder Input**: SAF tree picker that recursively imports every image inside a folder (sorted), opening whole manga chapters in one tap.
- **Themed App Icon**: Adaptive icon + `anydpi-v33` monochrome layer (Material You themed icon on Android 13+).
- **Translate Sound Effects (SFX) Mode**: Settings toggle that instructs the LLM to translate onomatopoeia (ドドド → "DOKO DOKO") instead of skipping them — applied to both vision-LLM and Local OCR paths.
- **Full Backup & Restore**: New `BackupManager` exports settings, glossary, history and the translation cache into one JSON file, shareable via KDE Connect / cloud; restore overwrites everything with a confirmation dialog.
- **Auto-Detect Local OCR Script**: Removed the Latin/Japanese script selector — a single bundled ML Kit model (`gocrjapanese_and_latin`) now reads **both** Japanese and Latin text automatically.

### Changed

- **Release Signing Setup**: `app/build.gradle.kts` reads a git-ignored `keystore.properties` for a per-developer custom keystore, falling back to the local debug keystore when absent. `assembleRelease` now outputs a directly-signed `app-release.apk`.
- **Build Guide**: New `BUILD_RELEASE.md` (English) covering debug builds, release builds with custom keystores, signature verification and troubleshooting; `keystore.properties.example` added.
- **Repository Hygiene**: `.gitignore` rewritten (build outputs, keystores, IDE and local files); removed ~104 MB of unneeded tracked files (OpenCV test binaries, OpenCV javadoc, one-shot icon script, Python venv ignored).
- **Repository History Rewrite**: dropped the pre-Android Python desktop era (105 commits) so the repository starts at the native Kotlin/Compose Android port (2026-07-30) — a solo Android repo. Desktop-era tags were removed, `v1.1-beta` was re-pointed, and the commit hashes cited in this changelog were updated to their rewritten equivalents. The original full history is preserved in a local backup bundle.

### Fixed

- **Release crash — R8 + WorkManager**: `NoSuchMethodException: WorkDatabase_Impl.<init>` on every launch (v1.25.1.15). Fixed with Room `-keep <init>()` rules.
- **Release crash — Android 16 FGS**: `InvalidForegroundServiceTypeException: Starting FGS with type none` when pressing Translate (v1.25.1.17–18). Root cause was WorkManager 2.10.0 forwarding a `type=0` from the 2-arg `ForegroundInfo` — fixed with an explicit `FOREGROUND_SERVICE_TYPE_DATA_SYNC` in `ForegroundInfo` plus the manifest declaration.
- **Release crash — ML Kit two-client NPE**: `NullPointerException` inside `com.google.mlkit.vision.text.internal` (de-obfuscated via R8 mapping) when a second recognizer type was created. Now only ONE ML Kit client (Japanese + Latin model) is ever created, plus ML Kit keep rules in ProGuard.
- **History date-range filter did nothing**: The "Custom Date" button set state but never rendered a picker — a `DateRangePicker` dialog now opens (wrapped in a `Dialog`+`Card`, since `DateRangePickerDialog` no longer exists in material3 1.5.0-alpha25).
- **Filename collisions in `copyUriToCache`**: Two sources with the same display name (e.g. `001.jpg` from different folders during folder import / multi-share) silently overwrote each other — now deduplicated with numeric suffixes (`001_1.jpg`, …).
- **Translation memory ignored PDF/batch runs**: `processImageBatch` never checked nor saved the local cache — identical bubbles across pages (and PDFs) are now served free from the cache, mirroring the single-image path.
- **Custom provider had no failover**: `createFallbackProviders` now includes the Custom provider (when a base URL is configured).
- **History could point at deleted files**: when MediaStore does not expose a real `_data` path, the output is parked in app-external storage instead of returning the cache path that is deleted right after.
- **OCR all-bubbles-empty confusion**: ML Kit errors are now surfaced in the log (`ML Kit error: …`) instead of a misleading "(No text recognized)".

## [v1.25.1.14] - 2026-08-07

### Added

- **Custom Font Importer**: Integrated a custom font selection dialog supporting `.ttf` and `.otf` font imports with persistent state across translations.
- **EPUB Support**: Added support for selecting `.epub` comic/manga archives alongside CBZ and ZIP files directly from the UI.
- **CBZ Filename Retention**: The Manga Reader CBZ exporter now perfectly retains the original directory structures and CJK filenames instead of flattening into sequential numbers.
- **Webtoon Reader Mode**: Added vertical scrolling mode toggle (`LazyColumn`) in `MangaReaderDialog` for seamless Webtoon and Manhwa reading.
- **Smart Image Upscaler**: OpenCV Bicubic interpolation + Unsharp Masking enhancement filter to double resolution and sharpen low-res scan text before OCR/LLM detection.
- **Provider Cache Invalidation**: Automatic translation cache invalidation when switching LLM models or providers to prevent stale translations.
- **Undo/Redo in Editor**: Added state history stack to the Interactive Touch-up Editor, allowing users to Undo and Redo bubble edits seamlessly.
- **History Filters**: Added Language and Date Range filters to the History Screen for easier translation management.
- **Side-by-side View**: Introduced a toggleable split-screen mode in MangaReaderDialog to compare the original comic and the translated version side-by-side.

### Changed

- **Background Translation Resilience**: Migrated translation service from ForegroundService to WorkManager (`TranslationWorker`) to persist translation jobs and prevent OS from killing them prematurely.
- **Redesigned KZKT Icon**: Cleaned up the app icon to feature a large 'K' on the left and stacked 'z' and 't' on the right, maintaining a minimalistic white-on-transparent design.
- **Refined Reset Settings**: Relocated the "Reset Advanced Settings" action into the Advanced card with a proper confirmation dialog, explicitly excluding sensitive API credentials.
- **Long Filename UI**: Implemented text truncation (ellipsis) for selected filenames in the MainScreen to prevent UI push-down on lengthy manga titles.

### Fixed

- **Android Archive Extraction Bug**: Swapped `ZipInputStream` for `ZipFile` to bypass a core Android extraction bug affecting Data Descriptors, permanently fixing 0-byte extracted images.
- **CJK Filename Destruction**: Removed aggressive regex sanitization that was corrupting Japanese, Chinese, and Korean filenames during extraction and causing page overwrites.

## [v1.25.1.13] - 2026-08-01 → 2026-08-06

### Major UI Overhaul (2026-08-02)

Directly following the documentation commit that outlined the app's key features — **PDF support, 3-stage YOLO cascade, and zero memory leaks** (`4d13002`) — the whole interface was rebuilt around modern Material 3 (`1ba321f`, +2556/−671 lines across 20 files):

- **Modern Material 3 theme**: Material You seed-color theming (MaterialKolor) + M3 typography (`Theme.kt`/`Type.kt`), replacing the old custom theme.
- **Bottom navigation with History tab**: `MainScreen` rebuilt as a 3-tab bottom nav — **Translate / History / Settings** — using `navigation-compose`.
- **New History screen**: `HistoryRepository` (DataStore-backed JSON) + `HistoryScreen` with search, provider filter, and tap-to-preview bottom sheet.
- **Rebuilt component library**: `BottomSheet`, `Material3SettingsGroup`, `EmptyPlaceholder`, `Menu`, `IconButton`, `ChipsRow` — reused across all screens.
- **Settings redesigned**: `Material3SettingsGroup` cards with expandable sections and accent-color presets.
- **Fixed translation lag**: all snapshot-state writes marshaled to the main thread, non-animated `scrollToItem`, `derivedStateOf` scoping, keyed list items — eliminating jank while a translation runs in the background.
- **All UI strings translated to English**.

### Added

- **Full KZKT Rebrand**: Complete application rebranding to **KZKT** (`com.kzkt.app`), redesigned README layout, and aligned UI theme across all screens.
- **KZKT App Launcher Icon Redesign**: Updated app launcher icon across all screen densities (`mdpi` to `xxxhdpi`) featuring stylized handwritten ink-brush `kzkt` lettermark on a clean white background.
- **Consolidated Provider Configuration Card**: Dedicated per-provider card that isolates API Key, Base URL, Model Selection, and Model Detection for the selected provider.
- **Per-Provider Base URL Customization**: Individual Base URL settings for Gemini, OpenAI, OpenRouter, Zen, OpenCode Go, and Custom providers with a one-click reset button to default official endpoints.
- **Dynamic API Model Detection for All Providers**: Integrated "Detect Models from API" across all supported providers to dynamically query `/v1/models` and populate available models without fixed hardcoded lists.
- **In-App Manga & PDF Reader**: Fullscreen reader with `HorizontalPager`, pinch-to-zoom, pan, *Original vs. Translated* toggle switch, and live text touch-up editor.
- **Interactive Touch-up Editor**: Live text editing dialog directly accessible from the main translation card and History screen.
- **Verbose Developer Logs Toggle**: Settings switch to toggle between clean progress logging and detailed telemetry mode for technical debugging.
- **"Copy All Logs" Button**: Dedicated copy button on the `LogCard` header to instantly copy full execution logs to the clipboard.
- **Custom API Timeout Slider**: User-adjustable API timeout slider added to Settings.
- **On-Device Local OCR (Google ML Kit)**: Integrated local OCR (Japanese & Latin) to pre-extract text before sending to non-vision LLM endpoints.
- **Reasoning LLMs Support (DeepSeek-R1)**: Automatic stripping of `<think>...</think>` tags and extended 90s read timeout for reasoning models.
- **Expanded Multi-Provider Support**: Standalone text translation API support for `ZenProvider`, `OpenCodeGoProvider`, and `OpenRouterProvider`.
- **Smart OCR Typo Correction**: Prompt instructs the LLM to auto-correct OCR noise/typos using context before translating Local OCR text.
- **Pencil Edit on Every Reader Page**: Touch-up editing enabled on all in-app reader pages (Main preview + History), not just fresh results.
- **Android CI Workflow**: Added GitHub Actions CI configuration (`JDK 17`, `assembleDebug`).
- **Git LFS**: YOLO ONNX model (`kzkt.dat`) tracked via Git LFS with README prerequisites.

### Changed

- **Optimized Default Settings**: Updated application default configuration to 30 bubbles/request (`maxBubblesPerRequest = 30`), 2.0s minimum delay (`minRequestDelay = 2.0s`), and 30s request timeout (`customTimeoutSec = 30s`).
- **Clean Settings UI Layout**: Removed redundant stacked API Key lists and duplicate Base URL sections for a streamlined, clutter-free configuration screen.
- **Background Translation Service**: Runs the translation pipeline inside a Foreground Service with dynamic status bar progress notifications and automatic retry timers.
- **PDF Memory Optimization (6-Page Grouping)**: PDF page extraction and processing grouped into 6-page chunks with eager bitmap recycling to cap peak RAM consumption.
- **HTTP Connection Pooling & Fast Request Delay**: Enabled persistent HTTP connection pooling and reduced inter-request delay to 0.1s for ultra-fast text translation.
- **Scoped Storage & MediaStore**: Direct output routing to the public `/Download/KZKT/` folder via MediaStore API for Android 10+ compatibility.
- **Core Audit Cleanup**: Removed dead code, unified the OpenAI-compatible providers, fixed the retry cache, and corrected the Gemini base URL handling.
- **History/Settings Performance**: Eliminated recomposition storms and main-thread disk I/O that caused frame drops while scrolling.

### Fixed & Performance

- **PDF Fault Tolerance**: PDF processing continues through subsequent pages even if individual batches or pages encounter network/API errors.
- **Local OCR Early Abort**: Automatically aborts remaining local OCR batches early if 2 consecutive batches fail across all configured providers.
- **Local OCR Micro-Batching**: Text requests chunked to max 6 bubbles per batch to prevent LLM token timeouts in PDF mode.
- **Custom Provider Endpoint Fixes**: Eliminated duplicate `/v1/v1` path bug and aligned CustomProvider payload structure with standard OpenAI Chat API specs.
- **Unblocked Reader Gestures**: Replaced `pointerInput` with `combinedClickable` in the image viewer to allow unblocked `HorizontalPager` swipes.
- **120 FPS Scrolling Optimization**: Hoisted History state into `StateFlow` and cached `SimpleDateFormat` instances to eliminate scroll frame drops.
- **Tolerant Streaming JSON Parser**: Fallback `JsonReader` streaming parser to handle duplicate keys in LLM JSON responses without failing the batch.
- **Background YOLO Initialization**: Offloaded ONNX model decryption and loading to `Dispatchers.IO` to keep the UI main thread responsive at startup.
- **YOLO Header Validation**: Corrected ONNX header validation so the bundled model actually loads on release builds.
- **MediaStore Output Fixes**: Resolved `IllegalArgumentException` when saving standalone image outputs on Android 10+ (plus an ENOENT fallback resolution).

## [v1.0.0] - 2026-07-xx

### Added

- **In-App Fullscreen Image Viewer** with pinch-to-zoom & pan gestures (`96dd00c`).
- **Quick Action buttons** to open translated results in the System Gallery or share via social media (`96dd00c`).
- **Official app launcher icon** at every Android screen density (mdpi to xxxhdpi) (`1f39e00`).

### Fixed

- **Translation cancellation delay**: pressing Cancel now stops the coroutine and network request instantly — no longer waits for the batch to finish (`37df21b`).
- **Custom LLM remote endpoint compatibility**: forced `stream: false` and added dynamic JSON parsing for Ollama, LM Studio, vLLM, and Cloudflare/Ngrok tunnels (`343619a`).
- **PhotoPicker synthetic-path crash on Android 13+**: output files routed directly to public `/Download/` (`5f5fb24`).
- **OpenCV JNI `JNIEnv` library loading on release builds**: uses uncompressed legacy packaging (`5f5fb24`).
- **JSON parsing errors on non-standard LLM responses**: lenient Gson parsing (`b35de92`).
- **Released native Mat/ONNX resources**, 3-stage YOLO cascade, bubble-sized overlay (`d3be474`).
- **PDF input/output** via built-in `PdfRenderer`/`PdfDocument`, shared render path (`4d3ff98`).
- **Theme color** changed from purple to a modern Light Blue (Sky Blue) (`ad8dae0`).

---

*Full history: see `git log --oneline`.*
